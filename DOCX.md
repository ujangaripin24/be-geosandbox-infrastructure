# Laporan Arsitektur, Keamanan & Operasional Sistem
## GeoSandbox Microservices Platform (`be-geosandbox-service`)

**Tanggal Dokumen:** 12 Desember 2026  
**Lingkungan Target:** Multi-VM Multipass (Ubuntu 22.04 LTS) + K3s Lightweight Kubernetes + Docker Compose  
**Namespace Kubernetes:** `be-geosandbox-service`  
**Container Registry:** Docker Hub (`ujangaripin24/*`)

---

## 1. Ringkasan Sistem & Arsitektur Umum (System Overview & Architecture)

### 1.1 Tujuan & Latar Belakang Sistem
**GeoSandbox** adalah platform backend geospasial dan manajemen proyek berbasis lokasi (*Location-Based & Spatial Management Platform*) yang dirancang dengan pola **Event-Driven Microservices**, **API Gateway Pattern**, **Database-per-Service**, dan **Multi-Tenant Company Isolation**.

Platform ini memisahkan seluruh domain bisnis ke dalam **4 microservices Express.js independen** (di dalam klaster K3s `be-geosandbox-service`) yang ditopang oleh lapisan **Infrastructure** dan **Database & Object Storage**:

| No | Microservice | Port Internal | NodePort K3s | Tanggung Jawab Domain (Bounded Context) |
| :-: | :--- | :-: | :-: | :--- |
| 1 | **`be-geosandbox-auth-service`** | `3610` | `30610` | Registrasi, aktivasi email (OTP/token Redis), login/logout, penerbitan & refresh JWT, reset password, dan proyeksi ringan data company. |
| 2 | **`be-geosandbox-gis-service`** | `3620` | `30620` | Pengolahan data spasial PostGIS (Provinsi, Kabupaten/Wilayah), pencarian *full-text* & *Did-You-Mean* via Elasticsearch, Point of Interest (POI) + RustFS S3, routing OSRM/Nominatim, serta manajemen Folder/Project/Geometry berbasis isolasi Company. |
| 3 | **`be-geosandbox-user-service`** | `3630` | `30630` | Master profil pengguna (`DetailUsers`), alamat, riwayat login (`TblUserLoginHistory`), unggah foto profil/sampul ke RustFS S3, master CRUD Company (`TblCompany`), serta manajemen `role` & `uuid_company` oleh `SUPERADMIN`. |
| 4 | **`be-geosandbox-notification-service`** | `3640` | `30640` | Konsumsi event asinkron dari RabbitMQ (`point_places_queue`), penyimpanan log notifikasi (`NotifPointPlaces`), dan pengiriman *real-time push notification* ke klien via WebSocket (**Socket.IO**). |

### 1.2 Alasan Pemilihan Arsitektur
1. **Efisiensi Resource pada Lingkungan Terbatas**:
   - Menggunakan **K3s** (distribusi Kubernetes ringan bersertifikasi CNCF berbasis SQLite) dengan menonaktifkan komponen bawaan yang tidak diperlukan (`--disable traefik --disable servicelb`) serta memindahkan proses `docker build` ke **GitHub Actions Cloud (`ubuntu-latest`)**. VM aplikasi K3s tidak perlu memasang Docker Engine sama sekali, sehingga total 3 VM penuh hanya menghabiskan **~5 GB RAM**.
2. **Isolasi Keamanan & Kegagalan (*Security & Fault Isolation*)**:
   - Menerapkan pola **Database-per-Service** (3 PostgreSQL 17 + 1 PostGIS 17 terpisah) sehingga beban komputasi spasial berat di PostGIS tidak memengaruhi autentikasi login.
   - Menerapkan **Single Entry Point** melalui **Kong API Gateway (`:8000`)** yang dipadukan dengan isolasi firewall (`UFW` + `iptables raw PREROUTING`) untuk menutup akses langsung dari luar ke NodePort K3s (`30610–30640`), database, dan message broker.
3. **Kemudahan Scaling & Independent Deployment**:
   - Setiap microservice berada di repository terpisah (*polyrepo*) dengan pipeline CI/CD dan manifest Kubernetes mandiri (`k8s/deployment.prod.yaml`). Layanan *stateless* (`auth`, `user`, `gis`) dapat di-scale secara horizontal (`replicas: 2` dengan *Zero-Downtime Rolling Update*) tanpa mengganggu layanan lainnya.

---

### 1.3 Diagram Arsitektur Tingkat Tinggi (High-Level Architecture Diagram)

Diagram berikut menggambarkan topologi jaringan antar-VM, alamat IP, port komunikasi, serta batasan keamanan (*Trust Boundaries*):

```mermaid
flowchart TB
    Client(["Client / Web / Mobile / Postman"])

    subgraph Boundary_Public ["DMZ / Ingress Zone - VM 1: server-geosanbox-infra (IP: 10.97.0.173)"]
        Kong["Kong API Gateway - Port :8000 Proxy / :8001 Admin Internal"]
        RMQ[("RabbitMQ 4.0 Broker - AMQP :5672 / UI :15672 / Metrics :15692")]
        ES[("Elasticsearch 9.5.5 - HTTP :9200")]
        Swagger["Swagger UI OpenAPI - Port :8080"]
    end

    subgraph Boundary_App ["Private App Zone - VM 3: server-geosandbox-service (IP: 10.97.0.x / Host Lokal 10.211.189.31)"]
        FW["Firewall Layer: UFW + iptables raw PREROUTING (Hanya izinkan IP Kong ke :30610-30640)"]
        subgraph K3s ["K3s Cluster - Namespace: be-geosandbox-service (Pod CIDR 10.42.0.0/16 | Svc CIDR 10.43.0.0/16)"]
            AuthSvc["Service auth-service (NodePort :30610 -> :3610) | 2 Replicas"]
            GisSvc["Service gis-service (NodePort :30620 -> :3620) | 2 Replicas"]
            UserSvc["Service user-service (NodePort :30630 -> :3630) | 2 Replicas"]
            NotifSvc["Service notif-service (NodePort :30640 -> :3640) | 1 Replica (Socket.IO)"]
        end
    end

    subgraph Boundary_Data ["Private Data Zone - VM 2: server-geosanbox-database (IP: 10.97.0.187)"]
        DB_Auth[("PostgreSQL 17 Auth - :5432")]
        DB_GIS[("PostGIS 17 GIS - :5433")]
        DB_User[("PostgreSQL 17 User - :5434")]
        DB_Notif[("PostgreSQL 17 Notif - :5436")]
        Redis[("Redis Cache & Session - :6381")]
        RustFS[("RustFS S3 Storage - API :8980 / Console :9710")]
    end

    subgraph Boundary_Mon ["Observability Stack (VM Infra / VM Monitoring Terpisah)"]
        Prom["Prometheus (:9090)"]
        Grafana["Grafana Dashboard (:3000)"]
        NodeExp["node_exporter (:9100 pada setiap VM)"]
    end

    %% North-South Traffic
    Client -->|"HTTP/HTTPS :8000 (Satu-satunya Pintu Publik)"| Kong
    Kong -->|"Allowed by iptables raw :30610-30640"| FW
    FW --> AuthSvc
    FW --> GisSvc
    FW --> UserSvc
    FW --> NotifSvc

    %% East-West Data & Messaging
    AuthSvc --> DB_Auth
    AuthSvc --> Redis
    UserSvc --> DB_User
    UserSvc --> RustFS
    GisSvc --> DB_GIS
    GisSvc --> Redis
    GisSvc --> RustFS
    GisSvc -->|"Full-Text & Did-You-Mean :9200"| ES
    NotifSvc --> DB_Notif

    AuthSvc <-->|"AMQP :5672"| RMQ
    UserSvc <-->|"AMQP :5672"| RMQ
    GisSvc <-->|"AMQP :5672"| RMQ
    NotifSvc <-->|"AMQP :5672"| RMQ

    %% Monitoring
    NodeExp -->|"Scrape :9100"| Prom
    RMQ -.->|"Metrics :15692"| Prom
    Kong -.->|"Metrics :8001"| Prom
    Prom --> Grafana
```

---

## 2. Spesifikasi Infrastruktur & Topologi VM (Infrastructure & Topology)

### 2.1 Daftar Server / VM (Provisioned via Terraform Multipass)
Seluruh node virtual dikelola secara deklaratif menggunakan **Terraform** dengan provider `todoroff/multipass` pada sistem operasi **Ubuntu 22.04 LTS**:

| Nama VM / Node | OS | vCPU | RAM | Disk | Swap | Peran & Beban Kerja Utama |
| :--- | :--- | :-: | :-: | :-: | :-: | :--- |
| **`server-geosanbox-infra`** | Ubuntu 22.04 LTS | `2` | `2 GB` | `10 GB` | `2 GB` | **VM Gateway & Infra**: Kong API Gateway (`:8000/:8001`), RabbitMQ 4.0 (`:5672/:15672`), Elasticsearch 9.5.5 (`:9200`, Heap `512m`), Swagger UI (`:8080`), Nginx Reverse Proxy. |
| **`server-geosanbox-database`** | Ubuntu 22.04 LTS | `1` | `1 GB` | `8 GB` | `2 GB` | **VM Data & Storage**: 4 instance database terisolasi (`auth_service_db :5432`, `gis_service_db :5433`, `user_service_db :5434`, `notif_service_db :5436`), Redis (`:6381`, maxmemory `64mb`), RustFS S3 (`:8980/:9710`). |
| **`server-geosandbox-service`** | Ubuntu 22.04 LTS | `2` | `2 GB` | `10 GB` | `2 GB` | **VM K3s App Services**: Klaster K3s single-node (`containerd`, **tanpa Docker Engine**), menjalankan 4 microservices GeoSandbox (7 Pods total) + GitHub Self-Hosted Runner. |
| **`server-geosandbox-monitoring`** *(Opsional / Terintegrasi)* | Ubuntu 22.04 LTS | `1` | `1 GB` | `8 GB` | `1 GB` | **VM Monitoring**: Prometheus (`:9090`) & Grafana (`:3000`) untuk mengumpulkan metrik dari `node_exporter` (`:9100`) pada ketiga VM utama, Kong (`:8001`), dan RabbitMQ (`:15692`). |

> **Catatan Efisiensi Host:** Total alokasi RAM untuk 3 VM inti hanya **5 GB** (dengan `disk` bersifat *thin-provisioned* dan `vCPU` bersifat *shared*), sehingga sangat stabil dijalankan di mesin host berkapasitas 16 GB RAM.

### 2.2 Konfigurasi Klaster K3s & Runtime
- **Distribusi Kubernetes:** **K3s** (Control Plane + Kubelet + `containerd` terintegrasi dalam satu binary ringan ~70 MB menggunakan datastore SQLite).
- **Flag Penghematan RAM saat Instalasi:**
  ```bash
  curl -sfL https://get.k3s.io | sh -s - --disable traefik --disable servicelb --write-kubeconfig-mode 644
  ```
  - `--disable traefik`: Menonaktifkan Ingress Controller bawaan karena routing ingress sudah ditangani oleh **Kong API Gateway** (menghemat ~120 MB RAM).
  - `--disable servicelb`: Menonaktifkan Klipper LoadBalancer karena layanan diekspos secara terkontrol via `NodePort` (menghemat ~30 MB RAM).
  - **Tanpa Docker Engine di VM K3s:** `containerd` bawaan K3s langsung menarik image produksi dari Docker Hub, menghilangkan duplikasi storage dan beban daemon Docker.

### 2.3 Container Registry & Strategi Penamaan Versi Image
- **Registry:** Docker Hub (`https://hub.docker.com/r/ujangaripin24`).
- **Aturan Tagging (Tanpa `:latest` untuk Produksi):** Tag image disinkronkan secara otomatis (*Single Source of Truth*) dari field `"version"` pada `package.json` masing-masing repository menggunakan `Dockerfile.prod` (`node:24.16.0-alpine`, non-root `USER node`, `CMD ["node", "src/app.js"]`):
  - `ujangaripin24/be-geosandbox-auth-service:1.5.9`
  - `ujangaripin24/be-geosandbox-gis-service:2.8.5`
  - `ujangaripin24/be-geosandbox-user-service:1.10.6`
  - `ujangaripin24/be-geosandbox-notification-service:1.1.11`

> **Catatan Konsistensi Namespace & Manifest:** Seluruh manifest standar menggunakan namespace `be-geosandbox-service`. Pastikan tidak mencampur namespace (misal `geosandbox` vs `be-geosandbox-service`) saat menjalankan `kubectl apply` agar `ConfigMap`, `Secret`, `Deployment`, dan `Service` berada pada satu ruang lingkup yang sama.

### 2.4 Manajemen Resource & Replicas per Deployment (`be-geosandbox-service`)
Seluruh Deployment menggunakan strategi **`RollingUpdate` (`maxUnavailable: 0`, `maxSurge: 1`)** untuk menjamin *Zero-Downtime Deployment*, serta dilengkapi `readinessProbe` dan `livenessProbe`:

| Deployment | Replicas | CPU Request / Limit | RAM Request / Limit | Health Probe Path |
| :--- | :-: | :-: | :-: | :--- |
| `auth-service` | `2` | `50m` / `300m` | `64Mi` / `256Mi` | `GET /api/v1/auth/health` (`:3610`) |
| `gis-service` | `2` | `50m` / `400m` | `96Mi` / `384Mi` | `GET /api/v1/gis/health` (`:3620`) |
| `user-service` | `2` | `50m` / `300m` | `64Mi` / `256Mi` | `GET /api/v1/users/health` (`:3630`) |
| `notif-service` | `1`* | `50m` / `300m` | `64Mi` / `256Mi` | `GET /api/v1/notif/health` (`:3640`) |

*\*Catatan: `notif-service` dipertahankan pada `1 replica` agar koneksi WebSocket (Socket.IO) tetap konsisten dalam satu memori proses hingga `@socket.io/redis-adapter` diaktifkan.*

---

## 3. Aliran Data & Komunikasi Antar-Layanan (Data Flow & Routing)

### 3.1 Alur Request Eksternal (North-South Traffic)
Seluruh request dari pengguna wajib melewati satu pintu **Kong API Gateway (`:8000`)**:

1. **Client $\rightarrow$ Kong API Gateway (`:8000`)**:
   - Klien mengirim request HTTP/HTTPS (misal `POST http://<IP_INFRA>:8000/api/v1/auth/login`).
   - Kong memvalidasi kebijakan global (**CORS**, **Rate Limiting: 50 req/menit & 500 req/jam**, serta mencatat metrik **Prometheus**).
2. **Kong $\rightarrow$ Routing ke NodePort K3s (`30610–30640`)**:
   - Berdasarkan konfigurasi deklaratif di `api-gateway/kong.yml`:
     - `/api/v1/auth` $\rightarrow$ `<IP_VM_SERVICE>:30610`
     - `/api/v1/gis` $\rightarrow$ `<IP_VM_SERVICE>:30620`
     - `/api/v1/user` & `/api/v1/users` $\rightarrow$ `<IP_VM_SERVICE>:30630`
     - `/api/v1/notif` $\rightarrow$ `<IP_VM_SERVICE>:30640`
3. **NodePort $\rightarrow$ Service (`ClusterIP`) $\rightarrow$ Pod Aplikasi**:
   - `kube-proxy` pada VM K3s menerima trafik di NodePort (yang telah diloloskan oleh `iptables` karena berasal dari IP Kong), meneruskannya ke Service internal (`ClusterIP 10.43.x.x`), lalu melakukan *load balancing* secara merata ke Pod yang berstatus `Ready` (`10.42.x.x:3610–3640`).
   - Verifikasi autentikasi dilakukan secara **Stateless JWT** langsung di masing-masing service menggunakan `ACCESS_TOKEN` secret yang sama tanpa memanggil `auth-service` via HTTP.

### 3.2 Alur Komunikasi Internal (East-West Traffic)
Untuk menjaga *loose coupling* dan mencegah *cascade failure*, antar-service **tidak saling memanggil HTTP secara langsung**, melainkan melalui **Asynchronous Event-Driven Messaging (RabbitMQ)** dengan pola **Data Projection + Auto DLQ Replay**:

| Producer | Queue RabbitMQ (`:5672`) | Consumer | Fungsi Sinkronisasi Data |
| :--- | :--- | :--- | :--- |
| `auth-service` | `user_activated`, `gis_user_activated` | `user-service`, `gis-service` | Membuat profil awal (`DetailUsers`) di DB User & proyeksi user di DB GIS saat akun diaktifkan. |
| `auth-service` | `user_login_history` | `user-service` | Mencatat log login (IP, browser, OS, GeoIP, status) ke `TblUserLoginHistory`. |
| `user-service` | `user_update`, `gis_user_update` | `auth-service`, `gis-service` | Menyinkronkan perubahan `username`, `email`, `role`, dan `uuid_company` (termasuk dari `PUT /api/v1/users/manage/:uuid` oleh `SUPERADMIN`). |
| `user-service` | `auth_company_{created,updated,deleted}_queue`<br/>`gis_company_{created,updated,deleted}_queue` | `auth-service`, `gis-service` | Menyinkronkan master data perusahaan (`TblCompany`) untuk kebutuhan otorisasi & *Multi-Tenant Company Scoping* pada proyek GIS. |
| `gis-service` | `point_places_queue` | `notification-service` | Menyimpan notifikasi titik lokasi baru lalu memancarkan event Socket.IO `pushPointPlacesNotification`. |

**Koneksi ke Database, Cache, S3, & Search Engine:**
- **Database-per-Service**: Tiap service hanya terhubung ke port database miliknya di VM Database (`5432`, `5433`, `5434`, `5436`).
- **Redis (`:6381`)**: Digunakan oleh `auth-service` (token aktivasi TTL 300s, reset password TTL 900s, dan `refresh_token:{uuid}`) serta `gis-service` (*response caching* `cache:point-places:*` TTL 300s).
- **Hybrid Search (`gis-service`)**: Pencarian wilayah (`provinsi`, `kabupaten`, `point-places`) mengutamakan **Elasticsearch (`:9200`)** dengan *custom edge_ngram analyzer* dan *Did-You-Mean Suggester*; apabila Elasticsearch tidak terjangkau (timeout 3000ms), sistem otomatis melakukan *fallback* ke **PostgreSQL/PostGIS (`Op.iLike`)**.
- **DNS Internal K3s**: Jika suatu saat komunikasi sinkron antar-Pod dibutuhkan di dalam namespace yang sama, K3s menyediakan CoreDNS internal dengan format `<service-name>.be-geosandbox-service.svc.cluster.local`.

### 3.3 Alur CI/CD & Deployment (Build-to-Deploy Flow)

```mermaid
flowchart LR
    Dev["1. Push ke Branch development (Update version di package.json)"] --> GHA["2. GitHub Actions Cloud Runner (ubuntu-latest)"]
    GHA -->|"Baca version dari package.json + Build Dockerfile.prod"| Build["3. Docker Buildx + GHA Cache"]
    Build -->|"Login via GitHub Environment 'development' Secrets"| Hub[("4. Push ke Docker Hub (ujangaripin24/be-geosandbox-*:version)")]
    Hub --> Deploy["5. Deployment di VM K3s (Pull Manifest & Update Secret)"]
    Deploy -->|"kubectl apply -f k8s/deployment.prod.yaml -f k8s/service.yaml"| K3s["6. K3s Containerd Pull Image Baru & Rolling Update"]
    K3s -->|"Verifikasi kubectl rollout status"| Healthy{"Pod Ready 1/1?"}
    Healthy -->|"Ya"| Done(["Deployment Sukses - Zero Downtime"])
    Healthy -->|"Gagal"| Rollback["kubectl rollout undo deployment/..."]
```

**Langkah Ringkas Build-to-Deploy:**
1. Developer memperbarui kode dan menaikkan `"version"` di `package.json`, lalu `git push origin development`.
2. Workflow `.github/workflows/ci-cd.yml` berjalan di **`ubuntu-latest`** (Cloud GitHub), membaca versi dari `package.json`, membangun image dari `./Dockerfile.prod`, dan mem-push ke Docker Hub (tanpa tag `:latest`).
3. Pada VM K3s `server-geosandbox-service`, manifest `k8s/deployment.prod.yaml` & `k8s/service.yaml` diterapkan melalui `kubectl apply` (atau `kubectl set image` untuk memperbarui tag versi).
4. K3s (`containerd`) mengunduh image baru dari Docker Hub dan menjalankan *Rolling Update* bertahap (`maxUnavailable: 0`). Jika gagal, pemulihan dilakukan instan dengan `kubectl rollout undo`.

---

## 4. Desain Keamanan & Isolasi Jaringan (Security & Network Isolation)

### 4.1 Aturan Firewall & Kernel (`UFW` & `iptables`)

#### Matriks Port VM `server-geosandbox-service` (K3s) & `server-geosanbox-infra` (Kong)

| Port | Protokol | Sumber yang Diizinkan | Status Publik | Keterangan |
| :-: | :-: | :--- | :-: | :--- |
| `22` | TCP | Admin / Host Lokal | Terbatas | Akses SSH administrasi |
| `80` / `443` / `8000` | TCP | Publik / Klien | **DIBUKA** | Pintu tunggal Kong API Gateway & Nginx |
| `8001` | TCP | Lokal / Prometheus saja | **DIBLOKIR** | Kong Admin API (tidak boleh diakses luar) |
| `30610–30640` | TCP | **HANYA IP VM Kong (`<IP_VM_INFRA>`)** / Subnet Docker Kong (`172.16.0.0/12`) & Loopback `lo` | **DIBLOKIR (`DROP`)** | NodePort 4 microservices K3s |
| `5432–5436`, `6381`, `8980` | TCP | Hanya IP VM K3s App Services | **DIBLOKIR** | PostgreSQL, PostGIS, Redis, RustFS S3 |
| `5672`, `9200` | TCP | Hanya IP VM K3s App Services | **DIBLOKIR** | RabbitMQ AMQP & Elasticsearch |
| `9100` | TCP | Hanya IP Prometheus Monitoring | **DIBLOKIR** | `node_exporter` metrics |

#### Analisis Teknis Perilaku `iptables` (`PREROUTING` & `FORWARD`) pada K3s & Docker
Pada sistem operasi Linux yang menjalankan K3s (`kube-proxy`) bersamaan dengan `UFW`, perintah standar `sudo ufw deny 30610:30640/tcp` maupun `sudo ufw route deny` **dapat ditembus (*bypassed*) oleh trafik eksternal** karena urutan evaluasi rantai (*chain*) Netfilter:
1. Ketika paket luar menuju NodePort `:30610` masuk, `kube-proxy` menangkapnya di tabel `nat` rantai **`PREROUTING`** (`KUBE-NODEPORTS`), menandai paket dengan mark `0x4000/0x4000`, dan langsung melakukan **DNAT** ke IP Pod `10.42.x.x:3610`.
2. Karena tujuan berubah menjadi IP Pod, paket melompat ke rantai **`FORWARD`** (melewati rantai `INPUT` milik UFW).
3. Pada bagian paling atas rantai `FORWARD`, K3s menyisipkan chain **`KUBE-FORWARD`** yang langsung melakukan **`ACCEPT`** untuk semua paket bertanda `0x4000/0x4000` **sebelum** paket sempat menyentuh chain `ufw-user-forward`.

**Mitigasi Final (Blokir di Tabel `raw PREROUTING` sebelum `kube-proxy`):**
Tabel `raw` rantai `PREROUTING` dieksekusi oleh kernel Linux **paling pertama** (bahkan sebelum `nat PREROUTING` milik K3s/Docker):

```bash
# 1. Izinkan interface loopback internal OS sendiri
sudo iptables -t raw -A PREROUTING -i lo -p tcp --dport 30610:30640 -j RETURN

# 2. Izinkan HANYA trafik yang berasal dari Kong API Gateway
#    - Lokal Docker Kong : -s 172.16.0.0/12
#    - Multi-VM Multipass: -s <IP_VM_INFRA> (contoh: 10.97.0.173)
sudo iptables -t raw -A PREROUTING -s 10.97.0.173 -p tcp --dport 30610:30640 -j RETURN

# 3. DROP seluruh trafik lain yang menembak NodePort K3s secara langsung
sudo iptables -t raw -A PREROUTING -p tcp --dport 30610:30640 -j DROP

# 4. Simpan aturan secara permanen agar bertahan saat reboot
sudo apt-get install -y iptables-persistent
sudo netfilter-persistent save
```

### 4.2 Keamanan Lapisan Aplikasi (*Zero-Trust Gateway* — Defense-in-Depth)
Selain isolasi jaringan (*Network Isolation*) sebagai pertahanan utama agar kode service tetap independen (*Separation of Concerns*), arsitektur ini mendukung opsi lapisan tambahan **Zero-Trust Gateway (`X-Gateway-Secret`)** jika suatu saat layanan dideploy pada lingkungan tanpa VPC/firewall penuh:
- **Di Kong (`kong.yml`)**: Memasang plugin `request-transformer` per-service internal (tidak pada upstream eksternal) untuk menghapus header spoofing klien (`remove: [X-Gateway-Secret]`) lalu menyuntikkan header rahasia (`add: [X-Gateway-Secret:<secret>]`).
- **Di Microservices (Opsional)**: Middleware memverifikasi header `x-gateway-secret` menggunakan perbandingan *constant-time* (`crypto.timingSafeEqual`) terhadap `process.env.GATEWAY_SECRET`, dengan mengecualikan path `/health` dan method `OPTIONS` agar *health probe* K3s tetap berjalan.
- **Keamanan Level Bisnis & Otorisasi**:
  - RBAC ketat: CRUD Company dibatasi untuk `SUPERADMIN` & `ADMIN`; penetapan `role` & `uuid_company` (`PUT /api/v1/users/manage/:uuid`) khusus `SUPERADMIN`; register publik dipaksa `role: "GUEST"` & `isActive: false`.
  - Isolasi Multi-Tenant Company (`src/pkg/company-access.pkg.js`): Akses `folder-project`, `project-geo`, dan `geometry-project` divalidasi berdasarkan kepemilikan atau kesamaan `uuid_company`.

### 4.3 Manajemen Konfigurasi & Rahasia (`ConfigMap` & `Secret`)
1. **Pemisahan Variabel Non-Rahasia vs Rahasia**:
   - **Non-Rahasia (`k8s/configmap.yaml`)**: Berisi `APP_PORT`, `NODE_ENV`, `BASE_URL`, `DB_HOST`, `DB_PORT`, `DB_NAME`, `DATA_CACHE_HOST`, `DATA_CACHE_PORT`, `RABBITMQ_HOST`, `RABBITMQ_PORT`, `S3_ENDPOINT`, `S3_REGION`, `ELASTICSEARCH_URL`, dan konfigurasi SMTP non-sensitif. **Aman disimpan di Git.**
   - **Rahasia (`Secret` K8s dari `.env.k8s` / `.env` sensitif)**: Berisi `DB_USER`, `DB_PASSWORD`, `DATA_CACHE_PASSWORD`, `REGISTER_TOKEN`, `ACCESS_TOKEN`, `REFRESH_TOKEN`, `RESET_PASSWORD_TOKEN`, `SMTP_USER`, `SMTP_PASS`, `RABBITMQ_USER`, `RABBITMQ_PASSWORD`, `S3_ACCESS_KEY`, `S3_SECRET_KEY`. **Dilarang keras masuk Git.**
2. **Kebijakan `.gitignore` & `.dockerignore`**:
   - Seluruh repository wajib mencantumkan `.env` dan `.env.*` pada `.gitignore` serta `**/.env` dan `**/.env.*` pada `.dockerignore` agar kredensial tidak pernah masuk riwayat Git maupun lapisan Docker image.
3. **Prosedur Pengiriman Aman & Pembersihan File Mentah di Server**:
   Saat menyiapkan Secret secara manual ke VM Multipass/Production:
   ```bash
   # 1. Kirim file env rahasia melalui jalur terenkripsi SCP
   scp .env.k8s ubuntu@<IP_VM_SERVICE>:/tmp/auth.env

   # 2. Kunci hak akses file di VM (hanya owner yang bisa membaca)
   ssh ubuntu@<IP_VM_SERVICE> "chmod 600 /tmp/auth.env"

   # 3. Suntikkan isi file ke dalam Kubernetes Secret di namespace be-geosandbox-service
   ssh ubuntu@<IP_VM_SERVICE> "kubectl create secret generic auth-service-secret \
     --from-env-file=/tmp/auth.env \
     -n be-geosandbox-service \
     --dry-run=client -o yaml | kubectl apply -f -"

   # 4. HAPUS file .env mentah dari disk server segera setelah Secret terbentuk
   ssh ubuntu@<IP_VM_SERVICE> "shred -u /tmp/auth.env || rm -f /tmp/auth.env"
   ```

---

## 5. Panduan Operasional & Pemulihan (Runbook & Operations)

### 5.1 Prosedur Deployment Awal (Fresh Setup Runbook — VM K3s)
Jalankan urutan perintah berikut di dalam VM baru `server-geosandbox-service` (Ubuntu 22.04 LTS):

```bash
# 1. Aktifkan Swap 2GB sebagai bantalan pengaman memori (mencegah OOMKilled)
sudo fallocate -l 2G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab

# 2. Pastikan DNS Resolver Stabil (Mencegah gagal lookup auth.docker.io saat pull image)
sudo mkdir -p /etc/systemd/resolved.conf.d
sudo tee /etc/systemd/resolved.conf.d/dns.conf >/dev/null <<EOF
[Resolve]
DNS=8.8.8.8 1.1.1.1
FallbackDNS=8.8.4.4
EOF
sudo systemctl restart systemd-resolved
resolvectl status

# 3. Install K3s (Ringan: tanpa Traefik & ServiceLB, langsung memakai containerd)
curl -sfL https://get.k3s.io | sh -s - \
  --disable traefik \
  --disable servicelb \
  --write-kubeconfig-mode 644

# Verifikasi node K3s sudah Ready
kubectl get nodes

# 4. Buat Namespace Aplikasi
kubectl create namespace be-geosandbox-service

# 5. Terapkan ConfigMap, Secret, Deployment (Prod), & Service untuk tiap microservice
# (Contoh untuk auth-service; ulangi pola yang sama untuk user, gis, dan notification)
kubectl apply -f k8s/configmap.yaml
kubectl create secret generic auth-service-secret \
  --from-env-file=/tmp/auth.env \
  -n be-geosandbox-service \
  --dry-run=client -o yaml | kubectl apply -f -
shred -u /tmp/auth.env
kubectl apply -f k8s/deployment.prod.yaml -f k8s/service.yaml

# 6. Verifikasi Status Rollout, Pod, dan NodePort
kubectl rollout status deployment/auth-service -n be-geosandbox-service --timeout=120s
kubectl get pods,svc -n be-geosandbox-service

# 7. Terapkan Aturan Isolasi Jaringan (hanya izinkan IP VM Kong ke :30610-30640)
sudo iptables -t raw -A PREROUTING -i lo -p tcp --dport 30610:30640 -j RETURN
sudo iptables -t raw -A PREROUTING -s <IP_VM_INFRA> -p tcp --dport 30610:30640 -j RETURN
sudo iptables -t raw -A PREROUTING -p tcp --dport 30610:30640 -j DROP
sudo apt-get install -y iptables-persistent && sudo netfilter-persistent save
```

> **Checklist Koneksi Antar-VM (Khusus VM Infra & Database):**
> - Di VM Infra (`server-geosanbox-infra`): pastikan `vm.max_map_count=262144` aktif untuk Elasticsearch dan `api-gateway/kong.yml` mengarah ke `<IP_VM_SERVICE>:30610–30640`.
> - Di VM Database (`server-geosanbox-database`): pastikan file secret `db/password.txt` memiliki permission `chmod 644` agar UID `999` (`postgres`) di dalam container dapat membaca `/run/secrets/db-password`.

---

### 5.2 Pemantauan & Observabilitas (Monitoring 3 VM)
Arsitektur observabilitas menggunakan **Prometheus (`:9090`)**, **Grafana (`:3000`)**, dan **`node_exporter` (`:9100`)** yang dipasang pada masing-masing VM:

```yaml
# Contoh penambahan target 3 VM pada monitoring/prometheus/prometheus.yml
scrape_configs:
  - job_name: "prometheus"
    static_configs:
      - targets: ["localhost:9090"]

  - job_name: "node-vms"
    static_configs:
      - targets:
          - "10.97.0.173:9100" # VM 1: server-geosanbox-infra
          - "10.97.0.187:9100" # VM 2: server-geosanbox-database
          - "<IP_VM_SERVICE>:9100" # VM 3: server-geosandbox-service

  - job_name: "rabbitmq"
    static_configs:
      - targets: ["global-rabbitmq:15692"]

  - job_name: "kong"
    static_configs:
      - targets: ["global-kong-gateway:8001"]
```

**Metrik Utama yang Wajib Dipantau di Grafana (Dashboard ID `1860` - Node Exporter Full):**

| Metrik | Sumber / PromQL Indikator | Ambang Batas Peringatan (Alert) |
| :--- | :--- | :--- |
| **Target Availability** | `up{job=~"node-vms\|kong\|rabbitmq"}` | Nilai `== 0` selama > 1 menit (VM/Service Down) |
| **CPU Utilization** | `100 - (avg by(instance)(rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)` | > 85% terus-menerus selama 5 menit |
| **RAM Usage** | `(1 - (node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)) * 100` | > 85% (risiko *OOMKilled* pada K3s / Elasticsearch) |
| **Swap Usage** | `(1 - (node_memory_SwapFree_bytes / node_memory_SwapTotal_bytes)) * 100` | > 50% (indikasi kekurangan RAM fisik) |
| **Disk Usage** | `(1 - (node_filesystem_avail_bytes{mountpoint="/"} / node_filesystem_size_bytes{mountpoint="/"})) * 100` | **> 80%** (kritis! K3s `DiskPressure` & ES *read-only* aktif di 85%) |
| **Kong & RabbitMQ** | `kong_http_requests_total`, `rabbitmq_queue_messages_ready` | Lonjakan HTTP 5xx atau penumpukan pesan di queue `dlq_*` |

---

### 5.3 Troubleshooting & Prosedur Rollback

#### Matriks Penyelesaian Masalah Umum

| Gejala / Error | Akar Masalah (Root Cause) | Solusi Cepat |
| :--- | :--- | :--- |
| **`ImagePullBackOff`** (`lookup auth.docker.io: i/o timeout` atau image lokal tidak ditemukan) | 1. DNS VM Multipass (`systemd-resolved`) gagal me-resolve `auth.docker.io`, ATAU<br/>2. Tag versi di `deployment.prod.yaml` tidak cocok dengan Docker Hub, ATAU<br/>3. Di lokal, image Docker belum di-import ke `containerd` K3s / `imagePullPolicy: Always`. | 1. Set DNS `8.8.8.8` di `/etc/systemd/resolved.conf.d/dns.conf` lalu `sudo systemctl restart systemd-resolved && sudo systemctl restart k3s`.<br/>2. Cek tag di Docker Hub vs `deployment.prod.yaml`.<br/>3. Di lokal Linux: pastikan `imagePullPolicy: Never` & jalankan `docker save <img:tag> \| sudo k3s ctr images import -`. |
| **`OOMKilled` (Exit Code `137`)** | Container melebihi batas `resources.limits.memory` (misal import GeoJSON besar di `gis-service` > `384Mi` atau VM kehabisan RAM). | Cek `kubectl describe pod <pod> -n be-geosandbox-service`. Naikkan `limits.memory` pada deployment terkait atau pastikan Swap 2GB aktif (`free -h`). |
| **`CreateContainerConfigError`** (`configmap/secret not found`) | Nama `ConfigMap`/`Secret` atau `namespace` di `deployment.yaml` belum di-apply di namespace `be-geosandbox-service`. | Jalankan `kubectl get cm,secret -n be-geosandbox-service`, apply ulang `k8s/configmap.yaml`, buat ulang Secret, lalu `kubectl rollout restart`. |
| **Request Hang `~60s` / `RustFS Error: Invalid URL`** | 1. Key lama (IP VM lama) masih tertinggal di Secret K8s (`secretRef` menimpa `configMapRef`), ATAU<br/>2. `S3_ENDPOINT` / `ELASTICSEARCH_URL` lupa diawali `http://` atau salah port host (`8980`, `5433/5434/5436`). | Hapus Secret lama agar bersih total (`kubectl delete secret <name> -n be-geosandbox-service`), buat ulang Secret dari `.env.k8s`, apply `k8s/configmap.yaml`, lalu `kubectl rollout restart`. |
| **PostgreSQL `Permission denied: /run/secrets/db-password`** | File `db/password.txt` di host ber-permission `600` (UID `1000`), tidak terbaca oleh user `postgres` (UID `999`) di container. | Ubah permission menjadi `chmod 644 /opt/geosandbox-database-s3/db/password.txt` lalu restart container database. |
| **NodePort `:30610` Masih Bisa Diakses dari Luar** | `KUBE-FORWARD` milik K3s memotong di atas aturan `UFW`. | Terapkan 3 baris `iptables -t raw -A PREROUTING` (Bagian 4.1) lalu simpan via `sudo netfilter-persistent save`. |

#### Prosedur Cepat Rollback Versi di K3s
Apabila deployment versi terbaru menyebabkan error atau crash di produksi, kembalikan ke versi stabil sebelumnya dalam hitungan detik:

```bash
# 1. Lihat riwayat revisi deployment
kubectl rollout history deployment/auth-service -n be-geosandbox-service

# 2. Rollback instan ke revisi stabil sebelumnya
kubectl rollout undo deployment/auth-service -n be-geosandbox-service

# (Opsional) Rollback ke nomor revisi spesifik, misal revisi 2
kubectl rollout undo deployment/auth-service --to-revision=2 -n be-geosandbox-service

# 3. Pantau status pemulihan hingga semua replica kembali 1/1 Ready
kubectl rollout status deployment/auth-service -n be-geosandbox-service
kubectl get pods -n be-geosandbox-service
```

#### Perintah Diagnostik Harian (Quick Reference)
```bash
# Cek kondisi seluruh pod, service, dan penggunaan CPU/RAM
kubectl get pods,svc -n be-geosandbox-service -o wide
kubectl top nodes
kubectl top pods -n be-geosandbox-service

# Cek log error secara live
kubectl logs -l app=auth-service -n be-geosandbox-service --tail=50 -f

# Verifikasi variabel env aktual yang diterima container
kubectl exec deployment/auth-service -n be-geosandbox-service -- env | sort

# Verifikasi firewall raw PREROUTING (pastikan counter DROP naik untuk akses ilegal)
sudo iptables -t raw -L PREROUTING -n -v --line-numbers
```

---

## 6. Peta Repository, Tech Stack & Panduan Pengembangan Lokal (Developer Onboarding)

Bab ini dirancang khusus untuk *engineer* baru agar dapat memahami struktur kode di seluruh ekosistem **6 repository (*polyrepo*)** dan menjalankan seluruh stack di mesin lokal dari nol tanpa hambatan.

### 6.1 Peta 6 Repository & Konvensi Struktur Folder

| No | Repository | Versi Aktual | Peran Utama | Struktur & Konvensi Penting |
| :-: | :--- | :-: | :--- | :--- |
| 1 | **`be-geosandbox-database-s3`** | Infra | Database, Cache, Object Storage | `compose.yaml` (4 Postgres/PostGIS, Redis, RustFS), `db/password.txt`, `main.tf` (Terraform Multipass). |
| 2 | **`be-geosandbox-infrastructure`** | Infra | API Gateway, Broker, Search, Docs, Monitoring | `compose.yaml` (orchestrator), `api-gateway/kong.yml`, `message-broker/`, `search-enginee/`, `collection-endpoint/swagger.yaml`, `monitoring/`, `routing-machine/`, `nominatim/`, `cicd-workflow/`. |
| 3 | **`be-geosandbox-auth-service`** | `1.5.9` | Autentikasi & JWT Issuer | Pola MVC/Service **jamak**: `src/{config,controllers,html,middlewares,migrations,models,pkg,routes,services,validations}`, `__tests__/`, `k8s/`, `Postman/`. |
| 4 | **`be-geosandbox-user-service`** | `1.10.6` | Profil, Alamat, Login History, Master Company | Pola MVC/Service **jamak**: `src/{config,controllers,middlewares,migrations,models,pkg,routes,services,validations}`, `__tests__/`, `k8s/`, `Postman/`. |
| 5 | **`be-geosandbox-gis-service`** | `2.8.5` | Spasial PostGIS, ES Search, POI S3, Project Isolation | **Perhatian konvensi penamaan tunggal**: `src/{config,controller,middlewares,migrations,models,pkg,routes,service,validation}`, `k8s/`, `Postman/`. |
| 6 | **`be-geosandbox-notification-service`** | `1.1.11` | Consumer RabbitMQ + Real-Time Push WebSocket | **Worker + Socket.IO murni** (tanpa `routes`/`controllers`): `src/{app.js,config,migrations,models,pkg}`, `k8s/`, `Postman/`. |

### 6.2 Ringkasan Tech Stack & Runtime

| Lapisan | Teknologi & Versi Utama | Keterangan |
| :--- | :--- | :--- |
| **Runtime & Framework** | Node.js `24.16.0-alpine` (CommonJS), Express `^5.2.1` / `^5.3.0` | Entry point seragam di `src/app.js` |
| **ORM & Database** | Sequelize `^6.37.8`, `pg ^8.23.x`, `sequelize-cli ^6.6.5`, PostgreSQL 17, PostGIS 17 | Path migrasi & model dikonfigurasi di `.sequelizerc` tiap service |
| **Validasi & Keamanan** | `express-validator ^7.3.2`, `helmet ^8.3.0`, `cors`, `bcrypt ^6.0.0`, `jsonwebtoken ^9.0.3` | Validasi input dipisahkan di layer `validations/` / `validation/` |
| **Messaging & Real-Time** | RabbitMQ 4.0 (`amqplib ^2.0.1`), Socket.IO `^4.8.4` | Manual ACK, retry terbatas, DLQ, dan push real-time |
| **Cache, Search & Storage** | Redis (`redis ^6.2.1`/`^6.3.0`), Elasticsearch 9.5.5, RustFS S3 (`@aws-sdk/client-s3`, `multer`) | Pencarian hybrid ES $\rightarrow$ fallback PostgreSQL; unggah gambar via `multer` ke S3 |
| **Utilitas & Testing** | `nodemailer`, `ua-parser-js`, `geoip-lite`, `jest ^30.5.2`, `supertest ^7.3.1` | Email aktivasi/reset password & audit perangkat login |

### 6.3 Urutan Booting Pengembangan Lokal (Day-1 Setup)

Seluruh stack lokal bergantung pada urutan inisialisasi berikut agar tidak terjadi error koneksi:

```bash
# 1. Buat external Docker network (WAJIB, dirujuk oleh database-s3 & infrastructure)
docker network create global-network-geosandbox

# 2. Siapkan password database & nyalakan stack Database + Redis + RustFS S3
cd be-geosandbox-database-s3
mkdir -p db
echo "password_postgres_lokal" > db/password.txt
chmod 644 db/password.txt
docker compose up -d

# 3. Nyalakan stack Infrastruktur (Kong, RabbitMQ, Swagger UI, Elasticsearch)
cd ../be-geosandbox-infrastructure
sudo sysctl -w vm.max_map_count=262144
docker compose up -d
```

> **Catatan Modul di `be-geosandbox-infrastructure/compose.yaml`:**
> - **Aktif secara default:** `api-gateway` (Kong), `message-broker` (RabbitMQ), `collection-endpoint` (Swagger UI `:8080`), dan `search-enginee` (Elasticsearch `:9200`).
> - **Opsional / ter-comment secara default (hemat RAM):** `routing-machine` (OSRM lokal), `nominatim` (Geocoding lokal), `monitoring` (Prometheus/Grafana), dan `cicd-workflow` (Jenkins). Jika OSRM/Nominatim lokal tidak dinyalakan, arahkan `OSRM_URL` / `NOMINATIM_URL` di `.env` GIS ke endpoint publik atau aktifkan baris terkait di `compose.yaml`.

```bash
# 4. Buat Bucket RustFS S3 melalui Console (http://localhost:9710)
#    sesuai nama S3_BUCKET pada .env user-service & gis-service

# 5. Install dependency & jalankan migrasi Sequelize pada tiap service (auth, user, gis, notification)
cd ../be-geosandbox-auth-service
npm install
npx sequelize-cli db:migrate
npm run dev
# Ulangi langkah 5 pada user-service, gis-service, dan notification-service
```

#### Bootstrap Akun `SUPERADMIN` Pertama Kali
Karena endpoint registrasi publik (`POST /api/v1/auth/register`) secara sengaja mengunci pengguna baru pada `role = 'GUEST'` dan `isActive = false`, developer perlu mempromosikan akun pertama secara manual satu kali saat setup awal:
1. Lakukan registrasi dan aktivasi akun normal melalui endpoint `/api/v1/auth/register` dan link aktivasi email (sehingga proyeksi user otomatis terbuat di `db_auth_geosandbox`, `db_user_geosandbox`, dan `db_gis_geosandbox`).
2. Promosikan akun tersebut ke `SUPERADMIN` di `db_auth_geosandbox` (agar JWT login membawa `role: "SUPERADMIN"`) dan `db_user_geosandbox`:
   ```sql
   -- Jalankan di db_auth_geosandbox (:5432) & db_user_geosandbox (:5434)
   UPDATE tbl_users SET role = 'SUPERADMIN' WHERE email = 'admin@domain.com';
   ```
3. Login ulang untuk mendapatkan `accessToken` baru dengan klaim `role: "SUPERADMIN"`. Setelah itu, seluruh pengelolaan Company dan penetapan `role`/`uuid_company` pengguna lain dapat dilakukan penuh lewat API `PUT /api/v1/users/manage/:uuid`.

---

## 7. Skema Database, Relasi Lintas Layanan & Aturan Migrasi

### 7.1 Matriks Database-per-Service (Master vs Proyeksi) & Resource Tuning

Setiap microservice memiliki database sendiri yang terisolasi pada `be-geosandbox-database-s3/compose.yaml` dengan tuning memori rendah agar stabil berjalan di VM 1 GB RAM:

| Database & Port | Engine & Tuning (`compose.yaml`) | Model / Tabel Utama | Status Kepemilikan Data |
| :--- | :--- | :--- | :--- |
| **`db_auth_geosandbox`** (`:5432`) | PostgreSQL 17 (`max_connections=20`, `shared_buffers=32MB`, RAM limit `128M`) | `tblauth` (`tbl_users`)<br/>`tblcompany` | **Master:** kredensial & status aktivasi user.<br/>**Proyeksi (RabbitMQ):** `tblcompany` dari `user-service`. |
| **`db_user_geosandbox`** (`:5434`) | PostgreSQL 17 (`max_connections=20`, `shared_buffers=32MB`, RAM limit `128M`) | `detailusers`<br/>`tbladdressusers`<br/>`tbluserloginhistory`<br/>`tblcompany` | **Master:** profil user, alamat, riwayat login, dan **Master Data Company (`TblCompany`)**. |
| **`db_gis_geosandbox`** (`:5433`) | PostGIS 17 (`max_connections=20`, `shared_buffers=64MB`, RAM limit `256M`) | `geoprovinsi`, `geowilayah`<br/>`tblpointplace`, `tblgeopointplaceimage`<br/>`tblfolderproject`, `tblprojectgeo`, `tblgeometryproject`, `tblmultigeom`<br/>`detailusers`, `create_table_company` | **Master:** seluruh data spasial, POI, folder, project, & geometri.<br/>**Proyeksi (RabbitMQ):** `detailusers` (`uuid`, `uuid_company`, `role`) & `TblCompany` untuk otorisasi Multi-Tenant. |
| **`db_notif_geosandbox`** (`:5436`) | PostgreSQL 17 (`max_connections=20`, `shared_buffers=32MB`, RAM limit `128M`) | `notif_point_places` (`NotifPointPlaces`) | **Master:** log notifikasi POI (`event_type`, `uuid_places`, `username`, `name_places`, `nama_provinsi`, `is_read`). |
| **Redis** (`:6381`) | `redis:latest` (`maxmemory 64mb`, `allkeys-lru`, RAM limit `128M`) | Key-value sementara | OTP aktivasi (300s), reset password (900s), `refresh_token:{uuid}`, cache `cache:point-places:*` (300s). |
| **RustFS S3** (`:8980` / `:9710`) | `rustfs/rustfs:latest` (RAM limit `192M`) | Object Storage Bucket | Foto profil/sampul (`user-service`) & gambar titik lokasi POI (`gis-service`). |

### 7.2 Konvensi & Aturan Penulisan Migrasi Sequelize
Karena sistem menggunakan PostgreSQL/PostGIS dan sering di-deploy ulang antar lingkungan, setiap file migrasi baru di `src/migrations/` **wajib mengikuti 3 aturan berikut**:
1. **Wajib Idempotent (`describeTable`)**: Sebelum menjalankan `addColumn` / `removeColumn`, cek dulu kolom eksisting dengan `const tableInfo = await queryInterface.describeTable("nama_tabel")` agar re-run migrasi tidak gagal dengan error `column already exists`.
2. **Bersihkan ENUM PostgreSQL di fungsi `down()`**: Saat rollback tabel yang memiliki kolom tipe `ENUM`, selalu jalankan `await queryInterface.sequelize.query('DROP TYPE IF EXISTS "enum_nama_tabel_kolom";')` setelah `dropTable`.
3. **Jangan Mengubah Migrasi yang Sudah Tercatat di `SequelizeMeta`**: Jika ada perubahan kolom/constraint baru, selalu buat file migrasi baru (`npx sequelize-cli migration:generate --name ...`) agar konsisten di semua environment.

---

## 8. Kontrak API, Autentikasi JWT, RBAC, Multi-Tenancy & Event-Driven

### 8.1 Struktur Token JWT & Matriks RBAC

Sistem menerapkan **Stateless JWT** (diterbitkan oleh `be-geosandbox-auth-service/src/pkg/jwt/jwt.pkg.js` dan diverifikasi secara mandiri di `user-service` & `gis-service`):

| Jenis Token | Env Secret | Masa Berlaku | Payload Claims |
| :--- | :--- | :-: | :--- |
| **Register Token** | `REGISTER_TOKEN` | `5m` | Data registrasi user sementara (dipasangkan dengan verifikasi Redis) |
| **Access Token** | `ACCESS_TOKEN` | `15m` | `{ uuid, email, role }` |
| **Refresh Token** | `REFRESH_TOKEN` | `7d` | `{ uuid, email, role }` (disimpan di Redis `refresh_token:{uuid}` untuk rotasi & revoke saat logout) |
| **Reset Password Token** | `RESET_PASSWORD_TOKEN` | `15m` | `{ uuid }` |

**Matriks Hak Akses Role (RBAC):**

| Role | Hak Akses Utama |
| :--- | :--- |
| **`GUEST`** | Role default otomatis saat registrasi publik (`isActive: false` sampai aktivasi email). Hanya dapat mengakses profil sendiri dan resource pribadi yang dibuat sendiri. |
| **`USER`** | Pengguna terverifikasi dalam sebuah Company. Dapat melakukan CRUD data spasial/proyek (`folder-project`, `project-geo`, `geometry-project`) dalam ruang lingkup Company miliknya. |
| **`ADMIN`** | Memiliki seluruh hak `USER` ditambah akses CRUD master data Company (`POST/PUT/DELETE /api/v1/companies`). |
| **`SUPERADMIN`** | Akses penuh sistem, termasuk satu-satunya role yang diizinkan menetapkan `role` & `uuid_company` user lain melalui `PUT /api/v1/users/manage/:uuid` (otomatis memicu sinkronisasi RabbitMQ ke `auth-service` & `gis-service`). |

### 8.2 Isolasi Multi-Tenant Company & Referensi Dokumentasi API
- **Aturan Multi-Tenant (`be-geosandbox-gis-service/src/pkg/company-access.pkg.js`)**:
  Setiap operasi baca/ubah/hapus pada `folder-project`, `project-geo`, dan `geometry-project` divalidasi oleh fungsi `hasSameCompanyAccess(ownerUuid, requesterUuid)`:
  1. **Diizinkan** jika `requesterUuid === ownerUuid` (pemilik langsung), **ATAU**
  2. **Diizinkan** jika pemilik dan *requester* sama-sama memiliki `uuid_company` non-null yang **identik** (apapun role-nya dalam 1 perusahaan yang sama).
  3. **Ditolak (`403 Forbidden`)** jika berasal dari perusahaan berbeda atau belum tergabung dalam perusahaan mana pun.
- **Dokumentasi Endpoint Lengkap (75+ Endpoint)**:
  - **OpenAPI 3.0.3 / Swagger UI**: Tersedia secara interaktif di `http://<IP_INFRA>:8080` yang bersumber dari `be-geosandbox-infrastructure/collection-endpoint/swagger.yaml`.
  - **Postman Collection**: Tersedia pada direktori `Postman/` di masing-masing repository microservice.

### 8.3 Kontrak Event-Driven RabbitMQ (Payload, Retry & DLQ)

Seluruh komunikasi asinkron menggunakan helper terstandar `src/pkg/message-broker/message-broker.pkg.js` pada tiap service dengan karakteristik:
- **Durable & Persistent**: Queue dan pesan diset `durable: true` & `persistent: true`, `prefetch(10)`, `noAck: false` (Manual ACK).
- **Bounded Auto-Retry**: Jika pemrosesan gagal, pesan di-retry maksimal **`MAX_RETRIES = 3`** dengan jeda **`3000 ms`** menggunakan header `x-retry-count` dan `x-last-error`.
- **Dead Letter Queue (DLQ) & Poison Message Guard**: Setelah melewati 3 kali retry, pesan di-`nack(msg, false, false)` ke Dead Letter Exchange `dlx_<queue>` $\rightarrow$ `dlq_<queue>`. Saat consumer startup/reconnect, `reprocessDLQMessages` otomatis memutar ulang isi DLQ hingga maksimal **`MAX_DLQ_REPLAYS = 2`** (header `x-dlq-replay-count`); jika tetap gagal, pesan dibuang (*poison message guard*) agar tidak memicu *infinite loop*.

**Contoh Struktur JSON Payload Utama:**

```json
// 1. Queue: user_activated & gis_user_activated (Producer: auth-service)
{
  "uuid": "550e8400-e29b-41d4-a716-446655440000",
  "username": "budi_gis",
  "email": "budi@company.com",
  "role": "GUEST",
  "event_type": "EVENT_ACTIVATION_USER"
}

// 2. Queue: user_update & gis_user_update (Producer: user-service)
{
  "uuid": "550e8400-e29b-41d4-a716-446655440000",
  "username": "budi_gis",
  "email": "budi@company.com",
  "role": "USER",
  "uuid_company": "9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d",
  "event_type": "EVENT_UPDATE_USER_SERVICE"
}

// 3. Queue: auth_company_{created,updated,deleted}_queue & gis_company_* (Producer: user-service)
{
  "uuid": "9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d",
  "name": "PT Geospasial Nusantara",
  "event_type": "EVENT_CREATE_COMPANY_USER_SERVICE"
}

// 4. Queue: point_places_queue (Producer: gis-service -> Consumer: notification-service)
{
  "event_type": "CREATE_POINT_PLACES",
  "uuid_places": "123e4567-e89b-12d3-a456-426614174000",
  "username": "budi_gis",
  "name_place": "Stasiun Gambir",
  "provinsi": "DKI Jakarta",
  "is_read": "unread"
}
```

### 8.4 Kontrak WebSocket Real-Time (`notification-service` — Socket.IO)
Untuk integrasi klien Frontend (React/Vue/Next.js) terhadap notifikasi real-time:
- **Endpoint & Custom Path**: `http://<IP_INFRA>:8000` (via Kong) atau `:30640` (internal) dengan opsi **`path: "/api/v1/notif/socket.io"`**.
- **CORS Allowed Origins (default di `src/app.js`)**: `http://localhost:5173`, `http://localhost:3000` *(sesuaikan untuk domain produksi)*.
- **Event yang Dipancarkan Server (`io.emit`)**: **`pushPointPlacesNotification`**
- **Format Payload yang Diterima Frontend**:
  ```json
  {
    "uuid": "a1b2c3d4-...",
    "event_type": "CREATE_POINT_PLACES",
    "uuid_places": "123e4567-...",
    "username": "budi_gis",
    "name_place": "Stasiun Gambir",
    "nama_provinsi": "DKI Jakarta",
    "is_read": "unread",
    "createdAt": "2026-12-12T09:00:00.000Z"
  }
  ```

---

## 9. Matriks Environment Variables, Panduan Testing & Technical Debt Backlog

### 9.1 Matriks Environment Variables Wajib per Microservice

| Kategori | Variabel | `auth` | `user` | `gis` | `notif` | Keterangan |
| :--- | :--- | :-: | :-: | :-: | :-: | :--- |
| **App** | `APP_PORT`, `NODE_ENV` | Wajib | Wajib | Wajib | Wajib | Port: `3610`, `3630`, `3620`, `3640` |
| **App URL** | `BASE_URL` | Wajib | - | - | Opsional | Base URL untuk link aktivasi & reset password email |
| **Database** | `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD`, `DB_NAME` | Wajib (`5432`) | Wajib (`5434`) | Wajib (`5433`) | Wajib (`5436`) | Mengarah ke IP VM Database (`10.97.0.187` / host lokal) |
| **Redis** | `DATA_CACHE_HOST`, `DATA_CACHE_PORT`, `DATA_CACHE_PASSWORD` | Wajib | - | Wajib | - | Port `6381` |
| **RabbitMQ** | `RABBITMQ_HOST`, `RABBITMQ_PORT`, `RABBITMQ_USER`, `RABBITMQ_PASSWORD` | Wajib | Wajib | Wajib | Wajib | Port `5672` di VM Infra (`10.97.0.173`) |
| **JWT & Crypto** | `ACCESS_TOKEN`, `REFRESH_TOKEN`, `REGISTER_TOKEN`, `BCRYPT_SALT_ROUNDS` | Wajib | Wajib | Wajib | - | **`ACCESS_TOKEN` wajib 100% identik di `auth`, `user`, & `gis`!** |
| **Reset Token** | `RESET_PASSWORD_TOKEN` | Wajib | - | - | - | Khusus alur lupa password di `auth-service` |
| **SMTP Email** | `SMTP_HOST`, `SMTP_SERVICE`, `SMTP_PORT`, `SMTP_SECURE`, `SMTP_USER`, `SMTP_PASS` | Wajib | - | - | - | Pengiriman email aktivasi & reset password |
| **RustFS S3** | `S3_ENDPOINT`, `S3_REGION`, `S3_ACCESS_KEY`, `S3_SECRET_KEY`, `S3_BUCKET` | - | Wajib | Wajib | - | **`S3_ENDPOINT` wajib diawali `http://`** (contoh: `http://10.97.0.187:8980`) |
| **GIS & Search** | `ELASTICSEARCH_URL`, `ELASTICSEARCH_TIMEOUT_MS`, `OSRM_URL`, `NOMINATIM_URL` | - | - | Wajib | - | **Semua URL wajib diawali `http://` atau `https://`** |

### 9.2 Panduan Automated Testing
Unit & integration test menggunakan **Jest** dan **Supertest** pada folder `__tests__/`:

```bash
# Menjalankan seluruh test suite (tersedia pada auth-service & user-service)
npm test

# Menjalankan dengan mode watch atau laporan coverage
npm run test:watch
npm run test:coverage
```
> *Catatan: `be-geosandbox-gis-service` dan `be-geosandbox-notification-service` belum memiliki suite test Jest yang aktif di `package.json` — menjadi bagian dari backlog peningkatan kualitas di bawah.*

### 9.3 Known Gaps, Security Hardening & Technical Debt Backlog
Daftar terbuka berikut menjadi prioritas pengembangan lanjutan bagi tim *engineering*:

| Area | Item / Temuan | Rekomendasi Tindakan |
| :--- | :--- | :--- |
| **K8s Manifest Prod** | Tag image di `user-service/k8s/deployment.prod.yaml` (`:1.5.9` vs aktual `:1.10.6`, probe `/api/v1/user/health` kurang `s`) dan `gis-service/k8s/deployment.prod.yaml` (`:latest` vs aktual `:2.8.5`), serta `configMapRef` belum terpasang di beberapa `deployment.prod.yaml`. | Sinkronkan tag versi mengikuti `package.json`, perbaiki path health probe `user-service` menjadi `/api/v1/users/health`, dan pastikan `configMapRef` + `secretRef` seragam di keempat `deployment.prod.yaml`. |
| **CI/CD Automation** | Workflow `.github/workflows/ci-cd.yml` saat ini baru menjalankan **Job 1 (`build-and-push` ke Docker Hub)**. | Tambahkan **Job 2 (`deploy`)** via Self-Hosted Runner di VM K3s untuk otomatis menjalankan `kubectl set image` + `kubectl rollout status`. |
| **Security Hardening** | 1. Endpoint `GET /api/v1/users/get-all` belum diproteksi `authenticateTokenGuard`.<br/>2. Handshake Socket.IO di `notification-service` belum memverifikasi token JWT.<br/>3. Parameter `profile` pada `DirectionOSRMBackendService` (`gis-service`) diinterpolasi langsung ke URL.<br/>4. Upload gambar di `user-service` baru memvalidasi `mimetype` (belum memeriksa *magic bytes*). | 1. Pasang middleware autentikasi + RBAC pada `GET /api/v1/users/get-all`.<br/>2. Tambahkan `io.use(...)` verifikasi JWT pada `notification-service`.<br/>3. Terapkan whitelist `["driving", "walking", "cycling"]` untuk `profile` OSRM.<br/>4. Validasi *magic bytes* file upload (misal via `file-type`). |
| **Skalabilitas & Test** | 1. `notification-service` terbatas di `1 replica` karena state Socket.IO in-memory.<br/>2. `gis-service` & `notification-service` belum memiliki automated test Jest.<br/>3. File usang `gis-service/src/pkg/elasticsearch/wilayah-search.pkg.js` (kosong). | 1. Integrasikan `@socket.io/redis-adapter` saat perlu scale > 1 replica.<br/>2. Tambahkan Jest + Supertest pada `gis` & `notification`.<br/>3. Hapus file placeholder `wilayah-search.pkg.js`. |
