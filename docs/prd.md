# Product Requirements Document (PRD)
# GoTask — Sistem Manajemen Proyek & Tugas Terdistribusi

---

## 1. Dokumen Kontrol & Metadata

| Atribut | Informasi |
|---|---|
| **Nama Produk** | GoTask API |
| **Versi Dokumen** | 1.0.0 |
| **Status** | Approved / Production Baseline |
| **Target Rilis** | Semester Ganjil 2026/2027 |
| **Tech Stack Utama** | Go 1.22, Gin Framework, MongoDB 7, JWT, Docker |
| **Arsitektur** | Clean Architecture (Entity → Repository → Service → DTO) |
| **Authors** | Tim Pengembang GoTask (Raihan Zulfa Kamal, Ody Dzakwan Berwin, Muhammad Fadhil Ilyas) |

---

## 2. Ringkasan Eksekutif (Executive Summary)

**GoTask** adalah platform backend API berbasis RESTful untuk sistem manajemen proyek dan tugas (task management) kolaboratif. Dibangun menggunakan bahasa pemrograman Go dengan prinsip *Clean Architecture* dan basis data NoSQL MongoDB, GoTask dirancang untuk memfasilitasi tim dalam merencanakan, mendistribusikan, melacak, serta mengevaluasi progres pekerjaan secara terstruktur, terisolasi, dan aman melalui *Role-Based Access Control* (RBAC).

---

## 3. Latar Belakang & Masalah (Problem Statement)

Dalam kolaborasi pengembangan perangkat lunak maupun manajemen kerja tim:
1. **Kurangnya Visibilitas Progres**: Anggota tim seringkali kesulitan melacak tugas mana yang sedang berjalan (*in_progress*), tertunda (*todo*), atau telah rampung (*done*).
2. **Ketiadaan Batasan Akses yang Jelas**: Sistem tanpa kontrol hak akses rentan terhadap modifikasi atau penghapusan proyek/tugas oleh anggota yang tidak berwenang.
3. **Kebutuhan Boilerplate Backend yang Efisien & Scalable**: Banyak sistem manajemen tugas membutuhkan arsitektur backend yang cepat, ringan, bebas dependensi kompleks, serta mudah di-deploy menggunakan containerisasi modern.

---

## 4. Tujuan Produk & Metrik Keberhasilan (Goals & Success Metrics)

### 4.1 Tujuan Produk
- Menyediakan API backend berkinerja tinggi untuk pengelolaan pengguna, proyek, anggota, dan tugas.
- Mengimplementasikan pemisahan hak akses yang ketat antara **Admin**, **Manager**, dan **Member**.
- Menyediakan metrik ringkasan kerja real-time melalui endpoint Dashboard.

### 4.2 Key Performance Indicators (KPIs)
- **Response Time**: Rata-rata latensi API $\le 100\text{ ms}$ untuk operasi baca (read) dan tulis (write).
- **Keamanan**: Zero plain-text password storage (100% menggunakan *Bcrypt hashing*) dan stateless JWT auth dengan validasi masa berlaku.
- **Ketersediaan & Reliabilitas**: API siap dijalankan dalam container Docker dengan mekanisme *healthcheck* otomatis terhadap koneksi MongoDB.

---

## 5. Persona Pengguna & Role Sistem (User Personas & RBAC)

GoTask mendefinisikan 3 peran (*roles*) dengan matriks hak akses berikut:

| Modul / Kemampuan | Admin | Manager | Member |
|---|:---:|:---:|:---:|
| Register & Login | ✅ | ✅ | ✅ |
| Kelola Semua User (List, Update Role, Delete) | ✅ | ❌ | ❌ |
| Update Profil Sendiri | ✅ | ✅ | ✅ |
| Buat Proyek Baru | ✅ | ✅ | ❌ |
| Kelola/Edit/Hapus Proyek Milik Sendiri | ✅ | ✅ | ❌ |
| Kelola/Edit/Hapus Semua Proyek | ✅ | ❌ | ❌ |
| Tambah/Hapus Member ke Proyek | ✅ (Semua) | ✅ (Proyek Sendiri) | ❌ |
| Lihat Daftar Proyek & Anggota | ✅ (Semua) | ✅ (Terkait) | ✅ (Terkait) |
| Buat Tugas Baru dalam Proyek | ✅ | ✅ (Proyek Sendiri) | ❌ |
| Edit & Hapus Tugas | ✅ | ✅ (Pembuat/Owner) | ❌ |
| Perbarui Status Tugas (`todo` $\to$ `in_progress` $\to$ `done`) | ✅ | ✅ | ✅ (Tugas yang Di-assign) |
| Akses Dashboard Metrik | ✅ (Global) | ✅ (Personal) | ✅ (Personal) |

---

## 6. Arsitektur Sistem & Aliran Data

GoTask mengimplementasikan **Clean Architecture** murni tanpa layer handler/controller perantara, menghubungkan routing HTTP langsung ke usecase/service layer:

```mermaid
flowchart TD
    Client["Client / Bruno / Web App"] -->|HTTP Request + JWT| Router["Gin Router & CORS (main.go)"]
    Router -->|Validasi Token & Role| Middleware["Middleware (Auth & AuthorizeRoles)"]
    Middleware -->|Request DTO| Service["Service Layer (Business Logic)"]
    Service -->|Validasi & Transformasi| DTO["DTO (Data Transfer Objects)"]
    Service -->|Operasi Domain| Entity["Entity Layer (Domain Model)"]
    Service -->|Query Interface| Repository["Repository Layer (Data Access Interface)"]
    Repository -->|Driver MongoDB| MongoDB[("MongoDB Database")]
    MongoDB -->|BSON Documents| Repository
    Repository -->|Entity Structs| Service
    Service -->|WebResponse JSON| Client
```

---

## 7. Kebutuhan Fungsional (Functional Requirements)

### FR-1: Autentikasi & Autorisasi Pengguna
- **FR-1.1**: Sistem harus menyediakan endpoint registrasi akun baru (`POST /api/register`) dengan validasi format email unik dan panjang password minimal 6 karakter.
- **FR-1.2**: Sistem harus melakukan enkripsi satu arah terhadap password menggunakan algoritma Bcrypt sebelum disimpan ke basis data.
- **FR-1.3**: Sistem harus menyediakan endpoint login (`POST /api/login`) yang memvalidasi kredensial dan menerbitkan JSON Web Token (JWT) dengan masa kedaluwarsa 24 jam.
- **FR-1.4**: Sistem harus memverifikasi header `Authorization: Bearer <token>` pada seluruh endpoint terlindungi.

### FR-2: Manajemen Pengguna (User Management)
- **FR-2.1**: Admin berhak melihat seluruh data pengguna (`GET /api/users`) dan menghapus pengguna (`DELETE /api/users/:id`).
- **FR-2.2**: Pengguna terautentikasi dapat melihat detail profil pengguna (`GET /api/users/:id`).
- **FR-2.3**: Pengguna dapat memperbarui nama, email, dan password miliknya (`PUT /api/users/:id`). Pengubahan role pengguna hanya diizinkan bagi pengguna dengan peran Admin.

### FR-3: Manajemen Proyek (Project Management)
- **FR-3.1**: Pengguna dengan role Admin atau Manager dapat membuat proyek baru (`POST /api/projects`).
- **FR-3.2**: Pengguna yang membuat proyek otomatis tercatat sebagai pemilik (`created_by`) dan didaftarkan sebagai anggota pertama proyek tersebut secara otomatis.
- **FR-3.3**: Pengguna dapat mengambil daftar proyek yang mereka buat atau proyek tempat mereka terdaftar sebagai anggota (`GET /api/projects`). Admin dapat melihat seluruh proyek.
- **FR-3.4**: Pemilik proyek atau Admin dapat memperbarui metadata proyek (`PUT /api/projects/:id`).
- **FR-3.5**: Pemilik proyek atau Admin dapat menghapus proyek (`DELETE /api/projects/:id`). Penghapusan proyek secara otomatis menghapus seluruh tugas (*cascade delete*) dan relasi keanggotaan terkait.

### FR-4: Manajemen Keanggotaan Proyek (Project Membership)
- **FR-4.1**: Pemilik proyek atau Admin dapat menambahkan pengguna lain yang sah ke dalam proyek (`POST /api/projects/:id/members`).
- **FR-4.2**: Sistem harus memvalidasi agar satu pengguna tidak dapat ditambahkan ganda ke dalam proyek yang sama (*compound unique validation*).
- **FR-4.3**: Seluruh anggota proyek terdaftar dapat melihat daftar sesama anggota proyek (`GET /api/projects/:id/members`).
- **FR-4.4**: Pemilik proyek atau Admin dapat mencabut keanggotaan pengguna dari proyek (`DELETE /api/projects/:id/members/:user_id`).

### FR-5: Manajemen Tugas (Task Management)
- **FR-5.1**: Pemilik proyek atau Admin dapat membuat tugas baru dalam lingkup proyek (`POST /api/projects/:id/tasks`).
- **FR-5.2**: Atribut tugas wajib mencakup: judul, deskripsi, prioritas (`low`, `medium`, `high`), status awal (`todo`), tenggat waktu opsional (*deadline*), dan pengguna yang ditugaskan opsional (*assigned_to*).
- **FR-5.3**: Sistem wajib memvalidasi bahwa pengguna yang ditugaskan (*assigned_to*) adalah anggota resmi dari proyek bersangkutan.
- **FR-5.4**: Pengguna dapat mengambil daftar tugas dalam proyek (`GET /api/projects/:id/tasks`) serta melihat daftar tugas spesifik yang didelegasikan kepada dirinya sendiri (`GET /api/tasks/me`).
- **FR-5.5**: Pembuat tugas, pemilik proyek, atau Admin berhak mengubah rincian tugas (`PUT /api/tasks/:id`) atau menghapusnya (`DELETE /api/tasks/:id`).

### FR-6: Pelacakan Status Tugas (Status Workflow)
- **FR-6.1**: Sistem harus menyediakan endpoint khusus untuk pembaruan status tugas secara cepat (`PATCH /api/tasks/:id/status`).
- **FR-6.2**: Pembaruan status diizinkan bagi: pengguna yang ditugaskan (*assignee*), pembuat tugas, pemilik proyek, atau Admin.
- **FR-6.3**: Status hanya boleh bernilai salah satu dari enum yang valid: `todo`, `in_progress`, atau `done`.

### FR-7: Dashboard & Analisis Metrik
- **FR-7.1**: Sistem menyediakan endpoint ringkasan kerja (`GET /api/dashboard`).
- **FR-7.2**: Payload dashboard mencakup agregasi total proyek, total tugas, serta rincian jumlah tugas per status (`tasks_todo`, `tasks_in_progress`, `tasks_done`).

---

## 8. Kebutuhan Non-Fungsional (Non-Functional Requirements)

| Kategori | Spesifikasi Kebutuhan |
|---|---|
| **Performa** | Mampu melayani sedikitnya 500 *requests per second* (RPS) pada beban kerja simultan dengan pemanfaatan goroutine ringan Go. |
| **Keamanan** | - Enkripsi kata sandi menggunakan Bcrypt cost default (10).<br>- Tanda tangan token JWT menggunakan algoritma HMAC-SHA256 (HS256).<br>- Validasi input ketat pada setiap payload request DTO menggunakan package `validator/v10`. |
| **Portabilitas & Deployment** | Multi-stage Docker build menghasilkan image binary berbasis Alpine Linux berukuran mini (< 25 MB). Orkestrasi terpadu via `docker-compose.yml` dengan healthcheck dependensi. |
| **Konfigurabilitas** | Menggunakan variabel lingkungan (`APP_PORT`, `MONGO_URI`, `MONGO_DB`, `JWT_SECRET`) dengan nilai fallback yang aman untuk pengembangan lokal. |
| **Penyimpanan Data** | Menggunakan MongoDB 7 dengan dokumen terstruktur BSON dan index pada field pencarian utama (`email` unik, `(project_id, user_id)` compound). |

---

## 9. Struktur Data & Relasi Entitas (Data Architecture)

```mermaid
erDiagram
    users {
        ObjectID _id PK
        string name
        string email UK
        string password
        string role "admin | manager | member"
        datetime created_at
        datetime updated_at
    }

    projects {
        ObjectID _id PK
        string name
        string description
        ObjectID created_by FK "ref users._id"
        datetime created_at
        datetime updated_at
    }

    project_members {
        ObjectID _id PK
        ObjectID project_id FK "ref projects._id"
        ObjectID user_id FK "ref users._id"
        datetime joined_at
    }

    tasks {
        ObjectID _id PK
        ObjectID project_id FK "ref projects._id"
        string title
        string description
        string status "todo | in_progress | done"
        string priority "low | medium | high"
        ObjectID assigned_to FK "ref users._id (nullable)"
        datetime deadline "nullable"
        ObjectID created_by FK "ref users._id"
        datetime created_at
        datetime updated_at
    }

    users ||--o{ projects : "creates (created_by)"
    users ||--o{ project_members : "joins"
    projects ||--o{ project_members : "has members"
    projects ||--o{ tasks : "contains"
    users ||--o{ tasks : "creates (created_by)"
    users |o--o{ tasks : "assigned to (assigned_to)"
```

---

## 10. Spesifikasi API Endpoint (API Registry)

Format standar response seluruh endpoint dibungkus dalam schema `WebResponse`:
```json
{
  "success": true,
  "message": "deskripsi status",
  "data": {}
}
```

### 10.1 Endpoint Publik
- `GET /api/health` — Memeriksa status kesehatan server backend.
- `POST /api/register` — Registrasi akun pengguna baru.
- `POST /api/login` — Autentikasi pengguna dan penerbitan token JWT.

### 10.2 Endpoint Pengguna (Auth Required)
- `GET /api/users` — [*Admin*] Menampilkan daftar seluruh pengguna.
- `GET /api/users/:id` — [*Authenticated*] Menampilkan profil pengguna berdasarkan ID.
- `PUT /api/users/:id` — [*Self / Admin*] Memperbarui informasi profil pengguna.
- `DELETE /api/users/:id` — [*Admin*] Menghapus pengguna dari sistem.

### 10.3 Endpoint Proyek & Keanggotaan (Auth Required)
- `POST /api/projects` — [*Admin, Manager*] Membuat proyek baru.
- `GET /api/projects` — [*Authenticated*] Menampilkan proyek yang dapat diakses pengguna.
- `GET /api/projects/:id` — [*Authenticated*] Mengambil detail spesifik proyek.
- `PUT /api/projects/:id` — [*Owner, Admin*] Memperbarui nama dan deskripsi proyek.
- `DELETE /api/projects/:id` — [*Owner, Admin*] Menghapus proyek beserta tugas & anggotanya.
- `POST /api/projects/:id/members` — [*Owner, Admin*] Mendaftarkan member baru ke proyek.
- `GET /api/projects/:id/members` — [*Authenticated*] Menampilkan seluruh member dalam proyek.
- `DELETE /api/projects/:id/members/:user_id` — [*Owner, Admin*] Menghapus member dari proyek.

### 10.4 Endpoint Tugas & Dashboard (Auth Required)
- `POST /api/projects/:id/tasks` — [*Owner, Admin*] Membuat tugas baru dalam proyek.
- `GET /api/projects/:id/tasks` — [*Authenticated*] Menampilkan seluruh tugas dalam proyek.
- `GET /api/tasks/me` — [*Authenticated*] Menampilkan daftar tugas milik pengguna yang sedang login.
- `GET /api/tasks/:id` — [*Authenticated*] Menampilkan detail satu tugas.
- `PUT /api/tasks/:id` — [*Creator, Admin*] Memperbarui seluruh informasi tugas.
- `PATCH /api/tasks/:id/status` — [*Assignee, Creator, Admin*] Memperbarui status alur kerja tugas.
- `DELETE /api/tasks/:id` — [*Creator, Admin*] Menghapus tugas.
- `GET /api/dashboard` — [*Authenticated*] Menampilkan ringkasan metrik proyek dan tugas.

---

## 11. Pengujian & Validasi

Proyek ini dilengkapi dengan suite pengujian API otomatis menggunakan **Bruno API Client** yang tersimpan pada direktori `bruno/`:
- Environment: `Local.bru` (`baseUrl: http://localhost:8080`)
- Skenario pengujian mencakup:
  1. *Authentication Flow*: Register $\to$ Login $\to$ Ekstraksi Token otomatis.
  2. *Project Lifecycle*: Create $\to$ Add Member $\to$ List $\to$ Update $\to$ Delete.
  3. *Task Lifecycle*: Create $\to$ Assignment $\to$ Status Transition $\to$ Filter Me.
  4. *Dashboard Verification*: Validasi integritas kalkulasi agregasi tugas.

Dapat dijalankan melalui CLI Bruno:
```bash
cd bruno && bru run --env Local
```

---

## 12. Rencana Pengembangan Lanjutan (Future Roadmap)

| Fase | Fitur | Deskripsi |
|---|---|---|
| **Fase 2** | *Real-time Notifications* | Integrasi WebSocket untuk update status tugas secara instan tanpa polling. |
| **Fase 3** | *File Attachments* | Dukungan upload dokumen/gambar bukti penyelesaian tugas (integrasi AWS S3 / MinIO). |
| **Fase 4** | *Activity Log & Audit Trail* | Pencatatan riwayat perubahan setiap tugas (siapa yang mengubah dan kapan). |
| **Fase 5** | *Kanban Board UI* | Frontend Single Page Application (SPA) berbasis React / Next.js. |
