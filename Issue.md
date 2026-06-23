# Project Setup: Bun + ElysiaJS + Drizzle + MySQL

## Objektif
Membuat kerangka proyek backend baru di direktori ini menggunakan Bun sebagai *runtime*, ElysiaJS sebagai web framework, dan Drizzle ORM untuk berinteraksi dengan database MySQL.

## Langkah-langkah Implementasi (High Level)

### 1. Inisialisasi Proyek
- Inisialisasi proyek Node/Bun baru di dalam folder ini (misalnya menggunakan `bun init`).
- Pastikan konfigurasi dasar seperti `package.json` dan `tsconfig.json` sudah terbentuk dengan baik.

### 2. Instalasi Dependensi Utama
- **Web Framework:** Tambahkan `elysia` ke dalam proyek.
- **ORM & Database Driver:** Tambahkan `drizzle-orm` beserta driver koneksi MySQL yang sesuai (contoh: `mysql2`).
- **Dev Dependencies:** Tambahkan `drizzle-kit` untuk keperluan manajemen migrasi dan definisi skema.

### 3. Konfigurasi Database & ORM
- Siapkan konfigurasi koneksi database (URL koneksi dari environment variables `.env`).
- Buat file skema awal (misal `schema.ts`) yang berisi satu tabel contoh dasar (contoh: tabel `users`).
- Buat file `drizzle.config.ts` pada root proyek agar `drizzle-kit` dapat menemukan skema dan mengelola database MySQL.

### 4. Setup Server (ElysiaJS)
- Buat file entry point aplikasi (misal `src/index.ts`).
- Lakukan instansiasi aplikasi Elysia.
- Tambahkan sebuah endpoint dasar (misal `GET /`) untuk memastikan server berjalan dengan normal.
- Hubungkan instance Drizzle ORM sehingga dapat digunakan di dalam route/handler Elysia.

### 5. Penyesuaian Scripts
- Tambahkan perintah-perintah script penting di dalam `package.json` untuk mempermudah pengembangan:
  - Script untuk menjalankan server di mode *development* (watch mode).
  - Script untuk menjalankan perintah migrasi Drizzle (seperti `generate` atau `push` ke MySQL).

## Kriteria Penerimaan (Acceptance Criteria)
- Proyek dapat dijalankan secara lokal dan endpoint utama merespon request dengan baik.
- Koneksi ORM ke MySQL sudah terkonfigurasi dan siap dihubungkan ke server database nyata.
- Struktur folder disiapkan agar mudah untuk pengembangan (misalnya folder `src`, folder untuk database/skema).
