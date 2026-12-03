# Portal Transparansi Publik — Kelompok 12 (Modul K10)

Repositori resmi pengembangan subsistem **Portal Transparansi Publik** (Kelompok 12, Modul K10, Gelombang Go-Live 3) pada **Proyek Terintegrasi Baitulmal Tazkia (BMTZ)** Semester Gasal 2026/2027, mengacu pada Berita Acara **BMT-KKS-001**.

---

## Informasi Proyek & Tata Kelola

| Atribut | Keterangan |
| :--- | :--- |
| **Subsistem** | Portal Transparansi Publik (Kelompok 12) |
| **Modul Induk** | K10 — Pelaporan Publik dan Transparansi Dana |
| **Tim Pendamping** | Tim 4 — Portofolio Penerima Manfaat dan Transparansi |
| **Kapabilitas Platform** | Keamanan & Kepatuhan UU PDP |
| **Acuan Kebutuhan** | Berita Acara BMT-KKS-001 (12 November 2026) |

---

## Tim Pengembang & Pendamping

### Pendamping Semester 5 (Tim 4)
* **Rahmawati** — Project Manager (PM), Software Architect (SA), & DevOps Engineer (MISI.506)

### Anggota Kelompok 12 (Semester 3 — MISI.302–305)
1. **Alifiya Fakhirani Hermawan**
2. **Rian Fahmi**
3. **Ahmad Nurul**
4. **Abdurahman**

---

## Lingkup Fungsional Utama

1. **Halaman Laporan Publik:** Menyajikan ringkasan penghimpunan serta posisi dan penggunaan dana per peruntukan (zakat, infak, sedekah, dan program terikat) tanpa memerlukan login publik.
2. **Rekapitulasi Penerima Manfaat:** Menampilkan agregasi jumlah penerima manfaat per golongan **8 Asnaf** dan per wilayah menggunakan standar **Kode Wilayah Administrasi Kemendagri** tanpa memuat identitas perseorangan (kepatuhan UU PDP).
3. **Alur Persetujuan Sekretariat:** Mekanisme pemeriksaan dan persetujuan oleh staf sekretariat (login via Akun Google OAuth2) sebelum pembaruan data dipublikasikan.
4. **Unduhan Laporan PDF & Metadata Waktu:** Ekspor laporan berkala dalam format PDF beserta tanggal penyusunan dan penanda waktu pembaruan terakhir pada setiap angka.

---

## Tech Stack & Arsitektur

* **Gaya Arsitektur:** Layered Monolith Web Application (Spring MVC + SSR) & Integration REST API
* **Backend:** Java 21, Spring Boot, Spring Security (Google OAuth2 / OIDC)
* **Frontend:** HTML5, CSS, JavaScript, Thymeleaf (Server-Side Rendering)
* **Database:** PostgreSQL 17 (dengan migrasi Flyway)
* **Build & Container:** Apache Maven, Docker & Docker Compose

---

## Struktur Dokumentasi (`/docs`)

Seluruh artefak analisis, manajemen proyek, dan desain perangkat lunak tersimpan terpusat pada direktori `/docs`:

* **Project Management:**
  * [`docs/Project Management/`](docs/Project%20Management/) — Notulensi rapat koordinasi dan pelacakan progres Kelompok 12.
* **Software Architect:**
  * [`docs/Software Architect/SAD_Kelompok12_Portal_Transparansi_Publik.md`](docs/Software%20Architect/SAD_Kelompok12_Portal_Transparansi_Publik.md) — Dokumen Desain Arsitektur Perangkat Lunak (SAD v0.1).
* **Business Analyst:**
  * [`docs/Bussiness Analyst/`](docs/Bussiness%20Analyst/) — Dokumen Analisis Proses As-Is, Diagram Alur, dan Functional Requirements.

---

## Panduan Menjalankan Secara Lokal (Pratinjau)

*(Akan dilengkapi pada fase implementasi kode sumber `/src`)*

```bash
# 1. Salin berkas konfigurasi lingkungan
cp .env.example .env

# 2. Jalankan kontainer aplikasi dan PostgreSQL 17
docker compose up -d --build
