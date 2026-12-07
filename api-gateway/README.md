Edited app.js
Edited app.js
Edited .env.k8s
Edited kong.yml

Semua perubahan kode `X-Gateway-Secret` sudah dibersihkan kembali:
- [be-geosandbox-auth-service/src/app.js](file:///home/pratiwi2401/Documents/Project%20App/Express.js/be-geosandbox-auth-service/src/app.js) $\rightarrow$ kembali bersih tanpa `verifyGatewaySecret`.
- [be-geosandbox-auth-service/.env.k8s](file:///home/pratiwi2401/Documents/Project%20App/Express.js/be-geosandbox-auth-service/.env.k8s) $\rightarrow$ `GATEWAY_SECRET` dihapus.
- [be-geosandbox-infrastructure/api-gateway/kong.yml](file:///home/pratiwi2401/Documents/Project%20App/Express.js/be-geosandbox-infrastructure/api-gateway/kong.yml#L24-L79) $\rightarrow$ plugin `request-transformer` dihapus, namun routing ke NodePort K3s (`10.211.189.31:30610`, `:30630`, `:30620`, `:30640`) tetap dipertahankan.

---

### Daftar Perintah yang Perlu Anda Jalankan di Terminal

#### 1. Hapus File `gateway.middleware.js` yang Tidak Dipakai & Restart Kong
```bash
# Hapus file middleware lama
rm "/home/pratiwi2401/Documents/Project App/Express.js/be-geosandbox-auth-service/src/middlewares/gateway.middleware.js"

# Restart Kong API Gateway agar memuat kong.yml terbaru
cd "/home/pratiwi2401/Documents/Project App/Express.js/be-geosandbox-infrastructure"
docker compose -f api-gateway/docker-compose.yml up -d --force-recreate
```

#### 2. Terapkan Network Isolation (`UFW`) di Lokal Linux (Sekarang)
*(Urutan `allow` sebelum `deny` sangat penting agar Kong di Docker dan jaringan internal K3s tidak ikut terblokir!)*
```bash
# 1. Izinkan SSH (pengaman agar tidak terkunci) & pintu utama Kong (:8000)
sudo ufw allow 22/tcp
sudo ufw allow 8000/tcp

# 2. Izinkan jaringan internal K3s (Pod CIDR & Service CIDR)
sudo ufw allow from 10.42.0.0/16
sudo ufw allow from 10.43.0.0/16

# 3. Izinkan HANYA container Docker (termasuk Kong) mengakses NodePort K3s (30610-30640)
sudo ufw allow from 172.16.0.0/12 to any port 30610:30640 proto tcp

# 4. Blokir semua akses luar ke NodePort 30610-30640
sudo ufw deny 30610:30640/tcp

# 5. Aktifkan / reload UFW & cek daftar aturannya
sudo ufw --force enable
sudo ufw reload
sudo ufw status numbered
```

> **Catatan**: Aturan di atas memblokir seluruh perangkat luar/jaringan LAN mengakses `10.211.189.31:30610–30640` secara langsung (wajib lewat Kong `:8000`). Khusus di 1 laptop lokal, trafik internal `localhost`/`127.0.0.1` memang selalu diizinkan oleh interface loopback Linux (`lo`).

#### 3. (Untuk Nanti) Aturan `UFW` di VM Multipass `server-geosandbox-service`
Saat nanti Anda sudah memindahkan K3s ke VM Multipass terpisah, jalankan persis aturan ini di dalam VM `server-geosandbox-service` (ganti `<IP_VM_INFRA_KONG>` dengan IP `server-geosanbox-infra`):
```bash
sudo ufw allow 22/tcp
sudo ufw allow from 10.42.0.0/16
sudo ufw allow from 10.43.0.0/16
sudo ufw allow from <IP_VM_INFRA_KONG> to any port 30610:30640 proto tcp
sudo ufw deny 30610:30640/tcp
sudo ufw --force enable
sudo ufw status numbered
```
Di skenario Multi-VM Multipass itu, bahkan dari laptop Anda sendiri pun port `30610–30640` di VM Service **100% tertutup (timeout)** dan hanya bisa diakses melalui Kong (`http://<IP_VM_INFRA_KONG>:8000`)!

#### 4. Uji Coba 1 Pintu Lewat Kong (`:8000`)
```bash
curl http://localhost:8000/api/v1/auth/health
curl http://localhost:8000/api/v1/users/health
curl http://localhost:8000/api/v1/gis/health
curl http://localhost:8000/api/v1/notif/health
```

Silakan dijalankan di terminal, dan kabari jika ada output atau kendala!