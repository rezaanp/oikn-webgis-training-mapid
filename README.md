# Spatial Assets GeoPortal

Platform terpusat untuk pengelolaan dan visualisasi **aset spasial** seperti CCTV, access point, sensor, dan infrastruktur lainnya.
Sistem ini memungkinkan data disimpan secara terpusat dan dapat diakses oleh berbagai tim untuk mendukung **perencanaan, analisis spasial, dan pengambilan keputusan**.

---

# Arsitektur Sistem

Platform ini dibangun menggunakan stack open-source berbasis Docker.

```
        User Browser
             │
             ▼
           Nginx
             │
     ┌───────┼────────┐
     │       │        │
     ▼       ▼        ▼
 Frontend  GeoServer  GeoNetwork
     │        │           │
     │        ▼           ▼
     │     PostGIS    Elasticsearch
     │
     ▼
 MapLibre
 (Visualisasi Layer)
```

---

# Teknologi yang Digunakan

| Komponen      | Fungsi                              |
| ------------- | ----------------------------------- |
| React + Vite  | Frontend aplikasi                   |
| MapLibre GL   | Visualisasi peta                    |
| GeoServer     | Publikasi data geospasial (WMS/WFS) |
| PostGIS       | Database spasial                    |
| GeoNetwork    | Manajemen metadata dataset          |
| Elasticsearch | Indexing metadata                   |
| Nginx         | Reverse proxy gateway               |
| Docker        | Container orchestration             |

---

# Struktur Project

```
spatial-assets
│
├── docker-compose.yml
├── .env
│
├── frontend
│   ├── Dockerfile
│   ├── vite.config.js
│   └── src
│
├── nginx
│   └── nginx.conf
│
├── data
│   ├── postgis
│   └── geoserver_data
│
└── init-scripts
```

---

# Persyaratan Sistem

Pastikan software berikut sudah terinstall:

- Docker
- Docker Compose
- Git

Cek versi:

```
docker --version
docker compose version
```

---

# Cara Menjalankan Project

## 1. Clone Repository

```
git clone <repository-url>
cd spatial-assets
```

---

## 2. Konfigurasi Environment

Edit file `.env` jika diperlukan.

Contoh:

```
POSTGRES_DB=spatial_assets
POSTGRES_USER=geoadmin
POSTGRES_PASSWORD=geoadmin

POSTGRES_PORT=5432
GEOSERVER_PORT=8080
GEONETWORK_PORT=8081
FRONTEND_PORT=5173
NGINX_PORT=80
ES_PORT=9200
```

---

## 3. Jalankan Container

```
docker compose up -d
```

Untuk melihat log:

```
docker compose logs -f
```

---

## 4. Cek Container Berjalan

```
docker ps
```

Pastikan container berikut aktif:

- postgis
- geoserver
- geonetwork
- elasticsearch
- frontend
- nginx

---

# Akses Service

| Service       | URL                         |
| ------------- | --------------------------- |
| Frontend      | http://localhost            |
| GeoServer     | http://localhost/geoserver  |
| GeoNetwork    | http://localhost/geonetwork |
| Elasticsearch | http://localhost:9200       |
| PostGIS       | localhost:5432              |

---

# Login Default

## GeoServer

```
Username: admin
Password: geoserver
```

## GeoNetwork

```
Username: admin
Password: admin
```

Disarankan untuk segera mengganti password setelah instalasi.

---

# Workflow Penggunaan

### 1. Tambah Data Spasial

1. Import data ke **PostGIS**
2. Publish layer di **GeoServer**
3. Tambahkan metadata dataset di **GeoNetwork**

---

### 2. Visualisasi Data

Frontend menggunakan **MapLibre** untuk menampilkan layer dari:

- WMS
- WFS
- Vector Tile

---

# Development

Untuk development frontend:

```
cd frontend
npm install
npm run dev
```

Akses:

```
http://localhost:5173
```

---

# Menghentikan Project

```
docker compose down
```

Jika ingin menghapus volume:

```
docker compose down -v
```

---

# Tujuan Sistem

Platform ini dikembangkan untuk:

- Sentralisasi data aset kota
- Mendukung analisis spasial
- Mempermudah perencanaan infrastruktur
- Integrasi data lintas unit kerja

---

# Lisensi

Open-source stack digunakan sesuai lisensi masing-masing proyek.

- GeoServer
- GeoNetwork
- PostGIS
- MapLibre
- React

---
