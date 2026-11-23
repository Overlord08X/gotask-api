# GoTask - Sistem Manajemen Tugas

Sistem manajemen tugas berbasis web backend yang dibangun dengan Go menggunakan Clean Architecture.

## Tech Stack
- **Go** - Bahasa pemrograman
- **Gin** - HTTP framework
- **MongoDB Go Driver** - Database driver
- **MongoDB** - Database
- **JWT** - Autentikasi
- **ObjectID** - Primary key (MongoDB `_id`)

## Struktur Project (Clean Architecture)
```
├── entity/          # Model/entitas database
├── repository/      # Interface & implementasi akses data
├── service/         # Business logic
├── dto/             # Data Transfer Object (request/response)
├── config/          # Konfigurasi database
├── middleware/      # JWT auth middleware
├── docs/            # Dokumentasi rancangan sistem
└── main.go          # Entry point & routing
```

## Entity Relationship Diagram (ERD)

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

Untuk penjelasan detail relasi database, lihat [docs/rancangan_sistem.md](docs/rancangan_sistem.md).

## Setup (Docker)
```bash
docker compose up --build
```
Server jalan di `http://localhost:8080`, MongoDB di port `27017`.

### Tanpa Docker
1. Copy `.env.example` ke `.env` dan sesuaikan konfigurasi
2. Jalankan MongoDB lokal (atau `docker compose up mongo`)
3. Jalankan:
```bash
go mod tidy
go run main.go
```

### Variabel Lingkungan
| Variabel | Default | Keterangan |
|---|---|---|
| `MONGO_URI` | `mongodb://localhost:27017` | Connection string MongoDB |
| `MONGO_DB` | `gotask` | Nama database |
| `JWT_SECRET` | `your-secret-key` | Kunci penandatangan JWT |
| `APP_PORT` | `8080` | Port server |

## Testing dengan Bruno

Collection Bruno tersedia di folder `bruno/`.

1. Buka aplikasi Bruno → **Open Collection**
2. Pilih folder `bruno/` di repo ini
3. Pilih environment **Local** (pojok kanan atas)
4. Jalankan berurutan: `Auth > Register` → `Auth > Login` → sisanya

Token, `userId`, `projectId`, dan `taskId` tersimpan otomatis ke environment setelah request tertentu berhasil. Isi `memberId` manual dengan id user lain (hasil `Register` kedua).

Atau lewat CLI:

```bash
cd bruno
bru run --env Local
```

## API Endpoints

Semua endpoint terproteksi memerlukan header:
```
Authorization: Bearer <token>
```

### Role
| Role | Hak Akses |
|---|---|
| `admin` | Seluruh data sistem |
| `manager` | Proyek dan task miliknya, kelola member |
| `member` | Proyek yang diikuti, update status task sendiri |

### Public
| Method | Endpoint | Deskripsi |
|--------|----------|-----------|
| POST | `/api/register` | Register user baru |
| POST | `/api/login` | Login, mengembalikan token JWT |
| GET | `/api/health` | Cek status service |

### User (Auth required)
| Method | Endpoint | Role | Deskripsi |
|--------|----------|------|-----------|
| GET | `/api/users` | Admin | List semua user |
| GET | `/api/users/:id` | All | Detail user |
| PUT | `/api/users/:id` | All | Update user |
| DELETE | `/api/users/:id` | Admin | Hapus user |

### Project (Auth required)
| Method | Endpoint | Role | Deskripsi |
|--------|----------|------|-----------|
| POST | `/api/projects` | Admin, Manager | Buat project |
| GET | `/api/projects` | All | List project |
| GET | `/api/projects/:id` | All | Detail project |
| PUT | `/api/projects/:id` | Admin, Manager | Update project |
| DELETE | `/api/projects/:id` | Admin, Manager | Hapus project |
| POST | `/api/projects/:id/members` | Admin, Manager | Tambah member |
| GET | `/api/projects/:id/members` | All | List member |
| DELETE | `/api/projects/:id/members/:user_id` | Admin, Manager | Hapus member |

### Task (Auth required)
| Method | Endpoint | Role | Deskripsi |
|--------|----------|------|-----------|
| POST | `/api/projects/:id/tasks` | Admin, Manager | Buat task |
| GET | `/api/projects/:id/tasks` | All | List task per project |
| GET | `/api/tasks/me` | All | Task saya |
| GET | `/api/tasks/:id` | All | Detail task |
| PUT | `/api/tasks/:id` | Admin, Manager | Update task |
| PATCH | `/api/tasks/:id/status` | All | Update status task |
| DELETE | `/api/tasks/:id` | Admin, Manager | Hapus task |

### Dashboard (Auth required)
| Method | Endpoint | Role | Deskripsi |
|--------|----------|------|-----------|
| GET | `/api/dashboard` | All | Ringkasan project & task |
