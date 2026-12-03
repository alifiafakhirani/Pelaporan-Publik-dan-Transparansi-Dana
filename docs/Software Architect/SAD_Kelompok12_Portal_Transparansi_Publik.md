# Software Architecture Document (SAD)

## Kelompok 12: Portal Transparansi Publik (Modul K10, Gelombang Go-Live 3)

Proyek Terintegrasi Baitulmal Tazkia (BMTZ), mengacu pada Berita Acara BMT-KKS-001

| Item | Isi |
| --- | --- |
| Dokumen | Software Architecture Document (SAD) |
| Kelompok | 12 (bobot ringkas 3 orang) |
| Mata kuliah | Analisis dan Perancangan Sistem Informasi (MISI.506) |
| Tim pendamping | Tim 4 Pendamping Semester 5 (Portofolio Penerima Manfaat dan Transparansi) |
| PIC arsitektur | Rahmawati — Lead Software Architect Tim 4 Pendamping |
| Versi | 0.1 (draf untuk audit RC-1) |
| Tanggal | 3 Desember 2026 |
| Status | DRAF. Keputusan bertanda **[PERLU KONFIRMASI]** belum disepakati dengan pihak terkait (lihat Bab 11) |
| Lokasi simpan | `[SA]_Software Architect File` dan `/docs` pada repositori GitHub Kelompok 12 |

### Legenda sumber

Setiap butir pada dokumen ini diberi penanda asal agar mudah ditelusuri saat audit.

| Penanda | Arti |
| --- | --- |
| **[BRIEF]** | Berasal dari brief tugas BMT-KKS-001 (Tim 4 Pendamping) |
| **[SRS]** | Berasal dari SRS Pelaporan Publik dan Transparansi Dana v1.2 yang dilampirkan |
| **[SAD]** | Keputusan arsitektur yang diusulkan dokumen ini |
| **[PERLU KONFIRMASI]** | Belum disepakati, atau bertentangan antara brief dan SRS |

---

## Daftar Isi

0. Catatan Sumber dan Rekonsiliasi Brief-SRS
1. Pendahuluan
2. Identitas dan Posisi Subsistem dalam Ekosistem BMTZ
3. Arsitektur Sistem Tingkat Tinggi
4. Pemetaan Tech Stack dan Rasionalisasi
5. Pemetaan Kebutuhan Fungsional ke Komponen Arsitektur
6. Keamanan, Autentikasi, dan Kepatuhan UU PDP
7. Desain Data Logis (PostgreSQL 17)
8. Kontrak Integrasi REST
9. Konfigurasi Deployment (Docker dan Docker Compose)
10. Strategi Verifikasi dan Kesiapan Audit RC-1 dan RC-2
11. Keputusan Arsitektur (ADR), Risiko, dan Pertanyaan Terbuka
12. Riwayat Revisi

---

## 0. Catatan Sumber dan Rekonsiliasi Brief-SRS

Dokumen ini disusun dari dua sumber: brief BMT-KKS-001 dan SRS yang dilampirkan. Keduanya tidak sepenuhnya selaras. Tabel berikut mencatat selisihnya dan cara SAD ini menanganinya. Selisih ini sebaiknya diselesaikan dengan Tim 4 Pendamping dan dosen sebelum RC-1.

| No. | Topik | Brief BMT-KKS-001 [BRIEF] | SRS terlampir v1.2 [SRS] | Penanganan di SAD |
| --- | --- | --- | --- | --- |
| R-01 | Identitas proyek | Kelompok 12, Modul K10, Gelombang Go-Live 3 | Proyek 10, Kelompok 10, "aplikasi pengelolaan donasi" | Brief dipakai sebagai identitas dokumen. Penomoran kelompok perlu dikonfirmasi karena SRS memakai Kelompok 10 untuk proyek yang sama. **[PERLU KONFIRMASI]** |
| R-02 | Pembagian data penerima | Kelompok 12 menarik rekap agregat dari Kelompok 9 dan 10 | Subsistem ini mengelola data penerima sendiri (M6, F-06.1), dengan batas data dibahas di Q-16 | SAD memakai pola ingest agregat (Bab 8). M6 dibatasi hanya untuk penerima yang sudah disamarkan. **[PERLU KONFIRMASI]** |
| R-03 | Kategori penerima | Rekap per golongan 8 asnaf dan per wilayah Kode Wilayah Kemendagri | Kategori bebas (String), wilayah tingkat umum; Q-17 dan Q-08 belum dijawab | Delapan asnaf dijadikan tabel referensi terkelola (KATEGORI_ASNAF). Kode wilayah memakai referensi Kemendagri. **[PERLU KONFIRMASI]** |
| R-04 | Autentikasi staf | Login Akun Google (OAuth2/OIDC) yang dicocokkan dengan tabel peran | Username dan kata sandi ter-hash (NFR-S2), pengunci akun setelah gagal berulang (F-01.3), sesi 30 menit (NFR-S4) | Brief diikuti. F-01.3 dan NFR-S2 tidak berlaku langsung untuk akun Google dan perlu disesuaikan. **[PERLU KONFIRMASI]** |
| R-05 | Tech stack | Spring Boot, Thymeleaf, PostgreSQL 17, Maven, Docker | Bahasa, kerangka kerja, dan basis data belum ditetapkan (DC-07, Q-14) | Tech stack dari brief dipakai sebagai keputusan ADR-001 sampai ADR-003. Keputusan ini perlu dicatat di Riwayat Revisi SRS. **[PERLU KONFIRMASI]** |
| R-06 | Pelaporan publik | Laporan berkala PDF dengan tanggal penyusunan dan waktu pembaruan terakhir | Format keluaran minimal PDF, sisanya menunggu Q-13 | PDF dan metadata waktu sesuai brief. CSV bersifat opsional. |
| R-07 | Integrasi | REST Maturity Level 2 dan header `X-Correlation-ID` | Kontrak antarsubsistem belum ditetapkan (IF-06, IF-07, AS-10) | Kontrak awal ditetapkan di Bab 8 sebagai usulan. Kontrak ini mengikat setelah disepakati pemilik subsistem hulu. |
| R-08 | Pengaduan publik | Tidak disebut | M10 berstatus TENTATIF (kandidat CR-01, Could) | Tidak dibangun pada Go-Live 3 kecuali lingkupnya disepakati (AS-01). |
| R-09 | Posisi dana per peruntukan | Kelompok 4 menyediakan posisi dana per peruntukan | Dana per program dihitung dari transaksi terverifikasi (BR-03); integrasi dengan Kelompok 4 tidak disebut | SAD menyediakan tabel REKAP_PERUNTUKAN sebagai penampung data Kelompok 4. Sumber data resmi harus dipilih: transaksi terverifikasi lokal atau rekap Kelompok 4. **[PERLU KONFIRMASI]** |

---

## 1. Pendahuluan

### 1.1 Tujuan Dokumen

Dokumen ini mendeskripsikan arsitektur perangkat lunak untuk Portal Transparansi Publik (Kelompok 12). Dokumen ini menjadi acuan untuk:

1. Tinjauan arsitektur RC-1 dan RC-2 oleh dosen dan Tim 4 Pendamping.
2. Pengembang anggota Kelompok 12 saat merancang dan membangun modul.
3. Dokumentasi repositori GitHub, sehingga pihak yang masuk kemudian dapat memahami keputusan teknis.
4. Dasar pengujian integrasi dengan Kelompok 4, 9, 10, dan 11.

### 1.2 Lingkup

Subsistem ini menyajikan informasi dana secara transparan kepada publik tanpa login. Lingkupnya meliputi:

- **Penyajian publik** [BRIEF][SRS]: dashboard penghimpunan, posisi dan penggunaan dana per peruntukan (zakat, infak, sedekah, dan program), riwayat transaksi terverifikasi, bukti publik yang sudah disamarkan, serta unduhan laporan PDF.
- **Rekapitulasi penerima manfaat** [BRIEF]: agregat per golongan 8 asnaf dan per wilayah Kode Wilayah Kemendagri, tanpa identitas perseorangan.
- **Alur persetujuan sekretariat** [BRIEF][SRS]: pemeriksaan dan persetujuan sebelum angka baru tampil ke publik (BR-02).
- **Portal internal sekretariat** [SRS]: pencatatan pemasukan dan pengeluaran, verifikasi transaksi, penyusunan dan persetujuan laporan, serta log audit.
- **Autentikasi staf** [BRIEF]: Login Akun Google dengan OAuth2/OIDC.
- **Integrasi REST** [BRIEF]: penerimaan rekap agregat dari subsistem hulu.

Di luar lingkup:

- Pembayaran dan pengumpulan donasi, perhitungan zakat, dan akuntansi lengkap [SRS 1.2].
- Pengaduan publik (M10) bila tidak disepakati sebagai lingkup [SRS AS-01].

### 1.3 Pembaca

| Pembaca | Bagian utama |
| --- | --- |
| Dosen pembimbing dan Tim 4 Pendamping | Bab 0, 2, 3, 6, 11 |
| Anggota Kelompok 12 (perancang dan pengembang) | Bab 3 sampai 9 |
| Penguji RC-1 dan RC-2 | Bab 5, 7, 10, 11 |
| Pemilik subsistem hulu (Kelompok 4, 9, 10, 11) | Bab 2, 8 |

### 1.4 Definisi Singkat

| Istilah | Arti |
| --- | --- |
| SSR | Server-Side Rendering. Halaman HTML dibentuk di server oleh Thymeleaf sebelum dikirim ke peramban |
| Agregat | Angka rekap yang tidak memuat identitas perseorangan |
| Angka terverifikasi | Angka yang berasal dari transaksi berstatus Terverifikasi |
| Asnaf | Delapan golongan penerima zakat sesuai ketentuan syariah |
| Kode Wilayah | Kode administrasi wilayah sesuai referensi Kemendagri |
| Ambang kerahasiaan | Batas jumlah minimal sebuah sel agregat boleh ditampilkan (lihat 6.5) |
| Peruntukan | Tujuan penggunaan dana: zakat, infak, sedekah, atau program |

---

## 2. Identitas dan Posisi Subsistem dalam Ekosistem BMTZ

### 2.1 Fokus Kelompok 12

Kelompok 12 bertanggung jawab atas Modul K10 sebagai penyaji informasi transparansi dana dan penerima manfaat kepada publik. Sisi publik tidak memerlukan login. Sisi internal dipakai oleh sekretariat untuk mengelola data, memverifikasi, dan menyetujui laporan sebelum tampil ke publik. [BRIEF]

### 2.2 Konteks Kolaborasi dalam Tim 4

Tim 4 Pendamping terdiri atas Portofolio Penerima Manfaat dan Transparansi. Kelompok 12 berinteraksi dengan kelompok berikut:

| Kelompok | Peran terhadap Kelompok 12 | Arah | Bentuk data | Status |
| --- | --- | --- | --- | --- |
| Kelompok 9 (Pendataan Penerima Manfaat) | Mengirim rekap agregat penerima | Masuk | Rekap per periode, asnaf, dan kode wilayah tanpa identitas | [BRIEF] Kontrak PERLU DISEPAKATI |
| Kelompok 10 (Verifikasi Kelayakan Penerima Manfaat) | Mengirim rekap penerima yang sudah diverifikasi | Masuk | Rekap per periode, asnaf, dan kode wilayah tanpa identitas | [BRIEF] Kontrak PERLU DISEPAKATI. Lihat R-01 |
| Kelompok 4 (Posisi Dana per Peruntukan) | Mengirim posisi dana per peruntukan | Masuk | Rekap per periode dan peruntukan | [BRIEF] Sumber resmi PERLU DIPUTUSKAN (R-09) |
| Kelompok 11 (Pasangan Modul K10: Laporan Penghimpunan dan Tutup Periode) | Menerima dan memberi laporan tutup periode | Dua arah | Status periode dan ringkasan penghimpunan | [BRIEF] Kontrak PERLU DISEPAKATI |
| Modul donasi (Proyek 1 pada SRS) | Sumber data pemasukan | Masuk | Impor berkas atau antarmuka layanan | [SRS] Q-03, IF-07 MENUNGGU DATA |

Kelompok 12 hanya menerima data agregat dari kelompok lain. Kelompok 12 tidak membaca langsung basis data subsistem lain (DC-03 pada SRS).

### 2.3 Atribut Mutu Prioritas

Urutan prioritas ini dipakai untuk menyelesaikan trade-off desain.

| Prioritas | Atribut | Alasan |
| --- | --- | --- |
| 1 | Privasi (pelindungan data pribadi) | Dasar hukum UU PDP dan kepercayaan publik |
| 2 | Integritas dan konsistensi angka | Setiap angka publik harus berasal dari satu sumber terverifikasi (NFR-S10) |
| 3 | Auditabilitas | Setiap perubahan data penting tercatat (BR-05) |
| 4 | Ketersediaan halaman publik | Dashboard publik minimal 99% per bulan (NFR-S8, angka usulan AS-07) |
| 5 | Kemudahan pemeliharaan | Tim mahasiswa dengan ukuran kecil dan waktu terbatas |

---

## 3. Arsitektur Sistem Tingkat Tinggi

### 3.1 Gaya Arsitektur

**Keputusan [SAD] ADR-001:** Layered Monolith dengan Spring MVC dan Thymeleaf (SSR), ditambah Integration REST API pada REST Maturity Level 2.

Alasan pemilihan:

1. **Kesesuaian dengan kebutuhan.** Halaman publik didominasi tampilan baca dan perlu indeks mesin pencari. SSR menghasilkan HTML utuh tanpa ketergantungan pada JavaScript untuk konten utama.
2. **Sederhana untuk tim kecil.** Satu artefak deployable mengurangi biaya koordinasi, pengujian, dan deployment pada waktu Go-Live 3.
3. **Batas lapisan yang jelas.** Pola Controller, Service, Repository sesuai sketsa arsitektur web tradisional yang dipakai pada mata kuliah.
4. **Integrasi tetap terbuka.** Subsistem lain tetap dapat mengirim data melalui REST tanpa membuka basis data.

Alternatif yang dipertimbangkan:

| Alternatif | Alasan tidak dipilih |
| --- | --- |
| SPA (React atau Vue) dengan API terpisah | Menambah dua artefak build, dua pipeline, dan kompleksitas SEO serta rendering di sisi klien. Tidak sesuai dengan tech stack brief |
| Microservices | Ukuran tim dan waktu tidak memadai. Batas layanan belum stabil karena kontrak antarsubsistem belum ditetapkan |
| Serverless | Tidak sesuai dengan tech stack brief dan menyulitkan pengujian lokal dengan Docker Compose |

### 3.2 Pola Lapisan dari Sketsa Arsitektur

Sketsa tangan yang dilampirkan menunjukkan dua model: (1) web app dengan controller, model, view, service, dan DAO; (2) traditional web app dengan browser yang meminta HTML dan CSS. Pola tersebut dipetakan ke Spring sebagai berikut:

| Sketsa | Padanan di Spring Boot | Tanggung jawab |
| --- | --- | --- |
| Controller | `@Controller` dan `@RestController` | Menerima permintaan HTTP, memvalidasi input, memilih view |
| Model | `Model` atau record DTO tampilan | Membawa data dari Service ke View |
| View | Template Thymeleaf (`.html`) | Merender HTML di server |
| Service | `@Service` | Aturan bisnis, workflow persetujuan, dan agregasi |
| DAO | Spring Data JPA `Repository` | Akses basis data PostgreSQL |

```mermaid
flowchart LR
    subgraph WEBAPP["Web app Spring Boot"]
        CTRL["Controller<br/>(@Controller)"] --> MODEL["Model<br/>(data untuk view)"]
        CTRL --> SVC["Service<br/>(aturan bisnis dan workflow)"]
        MODEL --> VIEW["View<br/>(Thymeleaf)"]
        SVC --> DAO["DAO atau Repository<br/>(Spring Data JPA)"]
    end
    BR["Browser<br/>HTML dan CSS"] -->|"HTTP request"| CTRL
    DAO -->|"SQL"| PG[("PostgreSQL 17")]
    PG -->|"ResultSet"| DAO
    VIEW -->|"HTML dan CSS"| BR
```

### 3.3 Diagram Arsitektur Sistem

Diagram berikut memperlihatkan alur SSR, integrasi REST, PostgreSQL 17, dan Docker Compose.

```mermaid
flowchart TB
    subgraph CLIENT["Sisi klien"]
        PUB["Publik dan donatur<br/>(peramban, tanpa login)"]
        STF["Staf internal dan pihak berwenang<br/>(peramban, login Google)"]
    end

    GOOGLE["Google OpenID Connect<br/>(accounts.google.com)"]

    subgraph DC["Docker Compose, jaringan backend"]
        subgraph APP["Container app: Spring Boot 3 di Java 21"]
            CORR["Filter X-Correlation-ID"]
            SEC["Spring Security<br/>OAuth2 Client, CSRF, header keamanan"]
            CTRL["Controller MVC<br/>(publik dan internal)"]
            INTG["Controller REST integrasi<br/>/api/v1/integrasi"]
            VIEW["Thymeleaf views<br/>(SSR)"]
            SVC["Service layer<br/>(aturan bisnis, workflow, agregasi)"]
            REPO["Repository<br/>(Spring Data JPA)"]
            PDF["Generator PDF<br/>(HTML ke PDF)"]
        end
        DB[("PostgreSQL 17<br/>volume pgdata")]
        VOL[/"Volume laporan<br/>/app/data/laporan"/]
    end

    UP["Subsistem hulu<br/>Kelompok 4, 9, 10, 11, modul donasi"]

    PUB -->|"HTTPS"| CORR
    STF -->|"HTTPS"| CORR
    STF -.->|"redirect OIDC"| GOOGLE
    GOOGLE -.->|"callback"| SEC
    CORR --> SEC
    SEC --> CTRL
    CTRL --> VIEW
    VIEW -->|"HTML"| PUB
    CTRL --> SVC
    INTG --> SVC
    SVC --> REPO
    REPO -->|"JDBC"| DB
    SVC --> PDF
    PDF --> VOL
    CTRL -.->|"unduh arsip"| VOL
    UP -->|"REST JSON, X-Correlation-ID"| INTG
```

### 3.4 Struktur Paket Kode

Konvensi paket berikut diusulkan. Nama domain `id.ac.tazkia` dipakai sebagai asumsi dan perlu disesuaikan dengan ketentuan repositori.

```text
src/main/java/id/ac/tazkia/bmtz/transparansi/
├── TransparansiApplication.java
├── config/            SecurityConfig, CorrelationIdFilter, PdfConfig, ProblemDetailsAdvice
├── publik/            PublicDashboardController, PublicLaporanController, PublicBuktiController
├── internal/          Controller area internal (pemasukan, pengeluaran, program, penyaluran, laporan)
├── integrasi/         IntegrasiRekapController (REST), DTO kontrak, validator skema
├── service/           LaporanWorkflowService, DashboardService, AgregasiPenerimaService, TransaksiService, AuditService
├── domain/            Entity JPA, enum status, value object
├── repository/        Interface Spring Data JPA
├── pdf/               Renderer PDF dan penyimpanan arsip
└── security/          OidcUserMapper, PeranMapper, kebijakan akses per URL
src/main/resources/
├── templates/         Thymeleaf: publik/, internal/, fragments/
├── static/            CSS, JavaScript, Chart.js yang di-host sendiri
├── db/migration/      Skrip Flyway V1__, V2__, ...
└── application.yml
```

---

## 4. Pemetaan Tech Stack dan Rasionalisasi

| Komponen | Versi usulan | Peran dalam sistem | Rasionalisasi |
| --- | --- | --- | --- |
| Java | 21 (LTS) | Bahasa dan runtime | Versi LTS yang didukung Spring Boot 3. Nyaman untuk record dan pattern matching |
| Spring Boot | 3.x (versi stabil terbaru saat implementasi) | Kerangka aplikasi | Konfigurasi standar, auto-configuration, dan ekosistem keamanan dan data yang matang |
| Spring MVC | Bagian dari Spring Boot | Controller dan rendering view | Memetakan langsung ke pola sketsa Controller, Model, View |
| Thymeleaf | Bagian dari Spring Boot | Template SSR | Menghasilkan HTML utuh di server, cocok untuk halaman publik yang perlu indeks mesin pencari. Pemrosesan natural template memudahkan pratinjau desain |
| Spring Security | Bagian dari Spring Boot | Autentikasi dan otorisasi | Mendukung OAuth2 Client dan OIDC untuk Login Google, CSRF untuk form SSR, dan header keamanan |
| Spring Data JPA (Hibernate) | Bagian dari Spring Boot | Repository (DAO) | Mengurangi kode SQL berulang. Query kompleks tetap dapat ditulis dengan JPQL atau native query |
| PostgreSQL | 17 | Basis data relasional | Mendukung kunci asing, batasan integritas, transaksi atomik (NFR-S9), dan tipe `jsonb` untuk jejak audit. Sesuai brief |
| Flyway | Versi mengikuti Spring Boot | Migrasi skema | Skema dikelola sebagai kode dan dapat direproduksi di setiap lingkungan |
| Apache Maven | 3.9.x | Build tool | Sesuai brief. Manajemen dependensi dan siklus build standar |
| OpenHTMLToPDF (atau pustaka HTML ke PDF lain) | Dipilih di ADR-005 | Pembuatan laporan PDF | Merender template Thymeleaf menjadi PDF tanpa menulis tata letak dua kali. Lisensi perlu ditinjau sebelum dipakai |
| Chart.js | Versi dipin, di-host sendiri | Grafik tren dashboard | Ringan. Di-host di `static/` agar halaman publik tidak memuat skrip pihak ketiga |
| Testcontainers | Versi mengikuti Spring Boot | Uji integrasi dengan PostgreSQL 17 sungguhan | Pengujian mendekati produksi tanpa instalasi manual |
| Docker dan Docker Compose | Versi terbaru stabil | Containerisasi dan orkestrasi lokal | Sesuai brief. Lingkungan dev dan demo identik |
| Eclipse Temurin | 21 (JRE dan JDK) | Base image | Build image JDK dan runtime JRE yang ringan |

---

## 5. Pemetaan Kebutuhan Fungsional ke Komponen Arsitektur

### 5.1 Halaman Laporan Publik

Penyajian penghimpunan, posisi dana, dan penggunaan dana per peruntukan (zakat, infak, sedekah, program). [BRIEF]

| Kebutuhan | Controller | Service | Repository | Catatan |
| --- | --- | --- | --- | --- |
| FR-PPTD-10 (dashboard publik, F-09.1, F-09.2) | `PublicDashboardController` | `DashboardService` | `ProgramRepository`, `PemasukanRepository` (status Terverifikasi), `PengeluaranRepository` | Hanya angka terverifikasi (BR-01, BR-03) |
| Posisi dana per peruntukan | `PublicDashboardController` | `DashboardService.posisiPerPeruntukan()` | `RekapPeruntukanRepository` (data Kelompok 4) atau agregasi lokal | Sumber menunggu R-09 |
| Daftar dan unduhan laporan (FR-PPTD-12, F-09.3, F-09.6) | `PublicLaporanController` | `LaporanQueryService` | `LaporanRepository`, `ArsipPdfRepository` | Hanya status Dipublikasikan |
| Riwayat transaksi publik (F-09.4) | `PublicDashboardController` | `TransaksiQueryService` | `PemasukanRepository`, `PengeluaranRepository` | Paginasi wajib |
| Bukti publik disamarkan (FR-PPTD-11, F-09.5, F-12.3) | `PublicBuktiController` | `BuktiPublikService` | `BuktiTransaksiRepository` | Hanya berkas dengan `tampil_publik = true` |

Penjelasan dan kontrak data untuk setiap angka di halaman publik:

- Setiap angka menampilkan metadata **waktu pembaruan terakhir** (diambil dari `diperbarui_at` pada laporan atau pada cache agregat) dan keterangan bahwa angka bersumber dari transaksi terverifikasi [BRIEF][SRS 3.1.1.2].
- Setiap laporan PDF memuat **tanggal penyusunan** dan **versi** pada footer dan halaman pertama.

### 5.2 Rekapitulasi Penerima Manfaat per Asnaf dan Wilayah

Rekap penerima manfaat per golongan 8 asnaf dan per wilayah menggunakan Kode Wilayah Kemendagri, tanpa identitas perseorangan. [BRIEF]

| Kebutuhan | Controller | Service | Repository | Catatan |
| --- | --- | --- | --- | --- |
| Terima rekap agregat (Kelompok 9 dan 10) | `IntegrasiRekapController` (`PUT /api/v1/integrasi/rekap-penerima/{periode}/{sumber}`) | `AgregasiPenerimaService` | `RekapPenerimaAgregatRepository`, `KodeWilayahRepository`, `KategoriAsnafRepository` | Validasi skema ketat, tolak field identitas (6.4) |
| Tampilkan rekap per asnaf dan wilayah | `PublicDashboardController` | `AgregasiPenerimaService.tampilkan()` | `RekapPenerimaAgregatRepository` | Menerapkan ambang kerahasiaan (6.5) |
| Data internal penerima (M6, F-06.1 sampai F-06.3) | `internal/PenerimaController` | `PenerimaService` | `PenerimaManfaatRepository` | Hanya kode, inisial, kategori, kode wilayah, dan izin publikasi (Q-08, Q-16) |

Delapan asnaf disimpan sebagai tabel referensi `KATEGORI_ASNAF` dan tidak di-hardcode, sehingga perubahan nama atau kode tidak memerlukan rilis ulang. Kode wilayah disimpan sebagai tabel hierarkis `KODE_WILAYAH` dengan kolom `parent_kode`.

### 5.3 Pemeriksaan dan Persetujuan Sekretariat (Approval Workflow)

Angka baru tidak tampil ke publik sebelum disetujui. [BRIEF][SRS BR-02, FR-PPTD-08, FR-PPTD-09]

| Kebutuhan | Controller | Service | Repository | Catatan |
| --- | --- | --- | --- | --- |
| Buat dan ajukan draf (F-08.1 sampai F-08.3) | `internal/LaporanController` | `LaporanWorkflowService.ajukan()` | `LaporanRepository` | Hanya dari transaksi Terverifikasi (BR-01) |
| Tinjau draf (F-08.4) | `internal/LaporanController` | `LaporanWorkflowService.tinjau()` | `LaporanRepository`, `PersetujuanLaporanRepository` | Peninjau bukan penyusun (BR-06, Q-11) |
| Setujui atau tolak (F-08.5) | `internal/LaporanController` | `LaporanWorkflowService.putuskan()` | `LaporanRepository`, `PersetujuanLaporanRepository` | Tolak wajib disertai catatan |
| Publikasikan (F-08.6) | `internal/LaporanController` | `LaporanWorkflowService.publikasikan()` | `LaporanRepository`, `ArsipPdfRepository` | Membangkitkan PDF dan arsip sekaligus |
| Revisi dan tarik (F-08.7, F-08.8) | `internal/LaporanController` | `LaporanWorkflowService.revisi()`, `tarik()` | `LaporanRepository` | Revisi membuat versi baru dan tidak mengubah versi terbit (BR-07) |

Aturan transisi status dan implementasinya dijelaskan di Bab 7.4. Seluruh transisi dicatat di `PERSETUJUAN_LAPORAN` dan `AUDIT_LOG`.

### 5.4 Pembuatan Laporan Berkala PDF

[BRIEF] PDF dengan tanggal penyusunan dan metadata waktu pembaruan terakhir.

| Langkah | Komponen | Keterangan |
| --- | --- | --- |
| 1. Ambil data terverifikasi | `LaporanWorkflowService` | Query hanya transaksi Terverifikasi pada periode dan lingkup |
| 2. Render template | `pdf/LaporanPdfRenderer` | Thymeleaf template `templates/pdf/laporan.html` (tanpa JavaScript) |
| 3. Konversi ke PDF | `pdf/` (OpenHTMLToPDF) | Output biner di memori |
| 4. Hitung checksum dan simpan | `pdf/ArsipPdfStorage` | Berkas ke volume `/app/data/laporan/{tahun}/{laporanId}-v{versi}.pdf`. SHA-256 dicatat di `ARSIP_PDF_LAPORAN` |
| 5. Tautkan ke publik | `LaporanWorkflowService.publikasikan()` | Status berubah menjadi Dipublikasikan dalam satu transaksi |

Berkas PDF yang sudah terbit tidak ditimpa. Revisi selalu menghasilkan berkas baru dengan nomor versi baru.

### 5.5 Autentikasi Staf dan Otorisasi

Dijelaskan lengkap di Bab 6.1 dan 6.2.

### 5.6 Audit Trail

| Kebutuhan | Komponen | Keterangan |
| --- | --- | --- |
| F-11.1 (catat perubahan otomatis) | `AuditService` dipanggil dari Service layer | Mencatat nilai sebelum dan sesudah dalam `jsonb`, pengguna, waktu, dan `correlation_id` |
| F-11.2 (cari dan saring) | `internal/AuditController` | Hanya dapat diakses peran `auditor` dan `admin` (baca saja) |
| Append-only | Basis data | Peran aplikasi tidak memiliki hak `UPDATE` dan `DELETE` pada tabel `audit_log` |

---

## 6. Keamanan, Autentikasi, dan Kepatuhan UU PDP

### 6.1 Autentikasi Staf dengan Login Akun Google

**Keputusan [BRIEF] dan [SAD] ADR-003:** staf dan sekretariat masuk menggunakan Login Akun Google (OAuth2 dan OIDC) dengan `spring-boot-starter-oauth2-client`.

Alur:

1. Staf membuka halaman internal. Spring Security mengarahkan ke Google.
2. Google mengembalikan kode otorisasi ke `/login/oauth2/code/google`.
3. Spring Security memverifikasi ID Token (issuer, audiens, masa berlaku, dan tanda tangan).
4. `OidcUserMapper` mencocokkan klaim `sub` dan `email` (dengan `email_verified = true`) ke tabel `PENGGUNA`.
5. Jika akun tidak terdaftar atau `aktif = false`, akses ditolak. Tidak ada registrasi mandiri.
6. Peran diambil dari `PENGGUNA.peran_id` dan dipetakan menjadi `GrantedAuthority`.

Konfigurasi (potongan `application.yml`):

```yaml
spring:
  security:
    oauth2:
      client:
        registration:
          google:
            client-id: ${GOOGLE_CLIENT_ID}
            client-secret: ${GOOGLE_CLIENT_SECRET}
            scope: openid, profile, email
  servlet:
    session:
      timeout: 30m
```

Catatan dampak terhadap SRS:

- **NFR-S2 (kata sandi ter-hash)** tidak berlaku untuk akun internal karena kata sandi dikelola Google. Kolom `kata_sandi_hash` tidak dibuat. **[PERLU KONFIRMASI]**
- **F-01.3 (penguncian setelah gagal berulang)** didelegasikan ke Google. Subsistem mencatat percobaan login gagal di log audit. **[PERLU KONFIRMASI]**
- **NFR-S4 (sesi kedaluwarsa 30 menit)** tetap dipenuhi melalui `server.servlet.session.timeout`.

### 6.2 Otorisasi Berbasis Peran

| Peran | Akses |
| --- | --- |
| `admin` | Kelola akun dan peran, lihat audit trail |
| `keuangan` | Pemasukan, pengeluaran, penyusunan draf laporan |
| `program` | Program, penyaluran, penerima manfaat, tanggapan pengaduan (bila ada) |
| `verifikator` | Verifikasi transaksi, tinjauan draf |
| `berwenang` | Persetujuan, publikasi, penarikan laporan |
| `auditor` | Audit trail baca saja |
| Publik (tanpa login) | Hanya rute `/`, `/laporan/**`, `/transparansi/**` yang bersifat baca |

Penegakan akses dilakukan di dua tempat: pada `SecurityFilterChain` per pola URL, dan pada method dengan `@PreAuthorize`. Pengujian akses lintas peran menjadi bagian dari uji NFR-S3.

Pemisahan tugas (BR-06): pada `TransaksiService.verifikasi()`, jika `dicatat_oleh_id` sama dengan `diverifikasi_oleh_id`, operasi ditolak dengan HTTP 403.

### 6.3 Konfigurasi Keamanan HTTP

| Kontrol | Implementasi |
| --- | --- |
| HTTPS | Terminasi TLS di reverse proxy atau layanan hosting (IF-08). Aplikasi menerima `X-Forwarded-Proto` dengan `server.forward-headers-strategy=framework` |
| CSRF | Aktif untuk seluruh form SSR. Token diisi otomatis oleh `th:action` |
| Header keamanan | `Content-Security-Policy` ketat (`default-src 'self'`), `Strict-Transport-Security`, `X-Content-Type-Options: nosniff`, `Referrer-Policy: strict-origin-when-cross-origin` |
| XSS | Thymeleaf meng-escape output secara default. Dilarang memakai `th:utext` untuk data pengguna |
| Injeksi SQL | Hanya Spring Data JPA dengan parameter terikat. Native query wajib memakai `:param` |
| Unggah berkas | Validasi tipe MIME dan magic bytes, batas ukuran (AS-07), nama berkas dibangkitkan sistem, disimpan di luar web root |

### 6.4 Pelindungan Data Pribadi (UU PDP No. 27 Tahun 2022)

Prinsip yang diterapkan:

1. **Minimisasi.** Subsistem ini tidak menyimpan nama lengkap, NIK, nomor telepon, atau alamat penerima. Data penerima hanya memuat kode, inisial, kategori asnaf, kode wilayah, dan izin publikasi [SRS 3.5.2, Q-08, Q-16].
2. **Pembatasan tampilan publik.** Hanya agregat yang tampil di halaman publik. Data internal tidak pernah dikirim ke template publik. Ini diuji dengan TC-06.2 dari SRS.
3. **Penolakan field identitas pada integrasi.** Validator skema pada `IntegrasiRekapController` menggunakan daftar putih (whitelist) field. Setiap field di luar daftar ditolak dengan `400 Bad Request`. Field seperti `nik`, `nama`, `telepon`, `alamat`, dan `email` secara eksplisit masuk daftar tolak.
4. **Data sintetis.** Selama Q-10 (kebijakan privasi) belum ditetapkan, seluruh pengembangan dan pengujian memakai data sintetis [SRS DC-06]. Profil Spring `synthetic` mengaktifkan seeder data sintetis. Profil `prod` menonaktifkan seeder dan menolak startup bila `app.data.mode` tidak diset.
5. **Pemberitahuan privasi.** Halaman `/privasi` ditampilkan di seluruh area publik (NFR-S6).
6. **Retensi.** Masa simpan mengikuti Q-17. Sampai diputuskan, data tidak dihapus otomatis.
7. **Tanpa pelacakan pihak ketiga** di halaman publik. Chart.js dan aset lain di-host di server sendiri.

### 6.5 Ambang Kerahasiaan Agregat

Agregat per asnaf dan wilayah dapat menunjuk satu orang bila jumlahnya kecil. Subsistem menerapkan ambang kerahasiaan:

- Sel dengan jumlah **kurang dari 5** ditampilkan sebagai `< 5` atau digabung ke tingkat wilayah yang lebih tinggi. **[PERLU KONFIRMASI]** Angka 5 adalah usulan awal dan perlu disepakati.
- Penggabungan dilakukan di `AgregasiPenerimaService.tampilkan()` sebelum data dikirim ke view.
- Penggabungan yang sama berlaku pada laporan PDF LAP-05.

### 6.6 Pengelolaan Rahasia

| Rahasia | Lokasi | Aturan |
| --- | --- | --- |
| `GOOGLE_CLIENT_ID` dan `GOOGLE_CLIENT_SECRET` | `.env` pada lingkungan lokal. Variabel environment atau Docker secret pada lingkungan demo | Tidak pernah masuk repositori |
| Kredensial PostgreSQL | `.env` | Tidak pernah masuk repositori |
| Kunci API integrasi (bila dipakai) | Tabel `PENGGUNA` tipe sistem, disimpan sebagai hash | Diterbitkan per subsistem |

Berkas `.gitignore` wajib memuat:

```gitignore
.env
*.env.local
/data/
/target/
*.pem
*.key
```

Repositori menyertakan `.env.example` berisi nama variabel tanpa nilai rahasia.

### 6.7 Observabilitas dan X-Correlation-ID

Setiap permintaan masuk dan keluar membawa header `X-Correlation-ID`:

- Jika permintaan masuk memiliki header tersebut, nilainya dipakai. Jika tidak, filter membangkitkan UUID v4.
- Nilai disimpan di MDC (`correlationId`) sehingga setiap baris log memuatnya.
- Respons selalu menyertakan header yang sama.
- Klien REST keluar (`RestClient`) menambahkan header dari MDC secara otomatis.
- Kolom `correlation_id` di `AUDIT_LOG` diisi dari nilai yang sama.

```java
@Component
@Order(Ordered.HIGHEST_PRECEDENCE)
public class CorrelationIdFilter extends OncePerRequestFilter {

    public static final String HEADER = "X-Correlation-ID";
    public static final String MDC_KEY = "correlationId";

    @Override
    protected void doFilterInternal(HttpServletRequest req, HttpServletResponse res,
                                    FilterChain chain) throws ServletException, IOException {
        String id = req.getHeader(HEADER);
        if (id == null || !id.matches("[A-Za-z0-9-]{8,64}")) {
            id = UUID.randomUUID().toString();
        }
        MDC.put(MDC_KEY, id);
        res.setHeader(HEADER, id);
        try {
            chain.doFilter(req, res);
        } finally {
            MDC.remove(MDC_KEY);
        }
    }
}
```

Validasi pola pada `id` mencegah injeksi karakter ke log (log injection).

---

## 7. Desain Data Logis (PostgreSQL 17)

### 7.1 Diagram ERD

```mermaid
erDiagram
    PERAN ||--o{ PENGGUNA : "diberikan kepada"
    PENGGUNA ||--o{ PEMASUKAN : "mencatat"
    PENGGUNA ||--o{ PENGELUARAN : "mencatat"
    PENGGUNA ||--o{ PERSETUJUAN_LAPORAN : "memutuskan"
    PENGGUNA ||--o{ AUDIT_LOG : "melakukan"
    PENGGUNA ||--o{ BUKTI_TRANSAKSI : "mengunggah"
    KODE_WILAYAH ||--o{ KODE_WILAYAH : "induk dari"
    KODE_WILAYAH ||--o{ PENERIMA_MANFAAT : "wilayah"
    KODE_WILAYAH ||--o{ REKAP_PENERIMA_AGREGAT : "wilayah"
    KATEGORI_ASNAF ||--o{ PENERIMA_MANFAAT : "golongan"
    KATEGORI_ASNAF ||--o{ REKAP_PENERIMA_AGREGAT : "golongan"
    PROGRAM ||--o{ PENYALURAN : "disalurkan melalui"
    PENERIMA_MANFAAT ||--o{ PENYALURAN : "menerima"
    PENGELUARAN ||--o| PENYALURAN : "dicatat sebagai"
    PEMASUKAN ||--o{ BUKTI_TRANSAKSI : "didukung"
    PENGELUARAN ||--o{ BUKTI_TRANSAKSI : "didukung"
    LAPORAN ||--o{ PERSETUJUAN_LAPORAN : "memiliki riwayat"
    LAPORAN ||--o{ ARSIP_PDF_LAPORAN : "menghasilkan"
    PROGRAM ||--o{ LAPORAN : "lingkup"

    PERAN {
        bigint id PK
        varchar nama_peran UK "admin, keuangan, program, verifikator, berwenang, auditor"
    }

    PENGGUNA {
        bigint id PK
        varchar google_sub UK "klaim sub dari Google OIDC"
        varchar email UK
        varchar nama
        bigint peran_id FK
        boolean aktif
        timestamptz terakhir_masuk
    }

    KODE_WILAYAH {
        varchar kode PK "kode digit tanpa titik, contoh 3201012001"
        varchar parent_kode FK
        smallint tingkat "1 provinsi, 2 kab/kota, 3 kecamatan, 4 kelurahan"
        varchar nama
    }

    KATEGORI_ASNAF {
        smallint id PK
        varchar kode UK
        varchar nama "fakir, miskin, amil, muallaf, riqab, gharimin, fisabilillah, ibnu sabil"
        boolean aktif
    }

    PROGRAM {
        bigint id PK
        varchar kode UK
        varchar nama
        text deskripsi
        varchar peruntukan "ZAKAT, INFAK, SEDEKAH, PROGRAM"
        date periode_mulai
        date periode_selesai
        numeric target_dana
        varchar status "Aktif, Selesai, Nonaktif"
    }

    PEMASUKAN {
        bigint id PK
        date tanggal
        varchar sumber
        numeric nominal
        varchar peruntukan
        varchar kategori
        varchar status "Menunggu Verifikasi, Terverifikasi, Ditolak, Dibatalkan"
        bigint dicatat_oleh FK
        bigint diverifikasi_oleh FK
        varchar ref_modul_donasi UK
    }

    PENGELUARAN {
        bigint id PK
        date tanggal
        varchar penerima_pembayaran
        numeric nominal
        varchar kategori
        bigint program_id FK
        varchar status "Menunggu Verifikasi, Terverifikasi, Ditolak, Dibatalkan"
        bigint dicatat_oleh FK
        bigint diverifikasi_oleh FK
    }

    PENYALURAN {
        bigint id PK
        bigint program_id FK
        bigint penerima_id FK
        bigint pengeluaran_id FK
        date tanggal
        numeric nominal
        varchar bentuk
    }

    PENERIMA_MANFAAT {
        bigint id PK
        varchar kode UK "kode sintetis atau kode internal"
        varchar inisial
        smallint kategori_asnaf_id FK
        varchar kode_wilayah FK
        boolean izin_publikasi
    }

    BUKTI_TRANSAKSI {
        bigint id PK
        varchar tipe_transaksi
        bigint transaksi_id
        varchar berkas_path
        char sha256 "64 karakter hex"
        varchar mime
        boolean tampil_publik
        bigint diunggah_oleh FK
    }

    LAPORAN {
        bigint id PK
        varchar jenis "LAP-01 sampai LAP-05"
        date periode_mulai
        date periode_selesai
        bigint program_id FK "nullable, untuk laporan per program"
        int versi
        varchar status "Draf, Diajukan, Disetujui, Dipublikasikan, Ditarik"
        bigint dibuat_oleh FK
        timestamptz diperbarui_at
        timestamptz diterbitkan_at
    }

    PERSETUJUAN_LAPORAN {
        bigint id PK
        bigint laporan_id FK
        bigint pengguna_id FK
        varchar aksi "AJUKAN, SETUJUI, TOLAK, PUBLIKASI, TARIK"
        text catatan
        timestamptz waktu
    }

    ARSIP_PDF_LAPORAN {
        bigint id PK
        bigint laporan_id FK
        int versi
        varchar berkas_path
        char sha256 "64 karakter hex"
        bigint ukuran_byte
        timestamptz dihasilkan_at
    }

    REKAP_PENERIMA_AGREGAT {
        bigint id PK
        varchar periode "format YYYY-MM"
        varchar kode_wilayah FK
        smallint kategori_asnaf_id FK
        int jumlah
        varchar sumber "kode subsistem pengirim"
        timestamptz diterima_at
    }

    REKAP_PERUNTUKAN {
        bigint id PK
        varchar periode
        varchar peruntukan
        numeric dana_masuk
        numeric dana_tersalurkan
        numeric saldo
        varchar sumber
        timestamptz diterima_at
    }

    AUDIT_LOG {
        bigint id PK
        timestamptz waktu
        bigint pengguna_id FK "nullable untuk aksi sistem"
        varchar aksi
        varchar entitas
        varchar entitas_id
        jsonb nilai_sebelum
        jsonb nilai_sesudah
        varchar correlation_id
    }
```

Catatan desain skema:

- **Kunci unik agregat.** `REKAP_PENERIMA_AGREGAT` memiliki kunci unik `(periode, kode_wilayah, kategori_asnaf_id, sumber)`. Pengiriman ulang dari sumber yang sama mengganti data lama (idempotensi PUT).
- **Kunci unik laporan.** `LAPORAN` memiliki kunci unik `(jenis, program_id, periode_mulai, periode_selesai, versi)`. Batasan AS-08 (tidak tumpang tindih) diterapkan dengan exclusion constraint `EXCLUDE USING gist` pada rentang periode untuk status final. **[PERLU KONFIRMASI]** Batasan ini dapat dijalankan di tahap Service bila ekstensi `btree_gist` tidak tersedia.
- **Atomisitas.** Setiap operasi workflow (misalnya publikasi) berjalan dalam satu transaksi `@Transactional` yang mencakup perubahan status, pencatatan persetujuan, dan audit (NFR-S9).
- **Tipe uang.** Seluruh nominal memakai `numeric(18,2)`. Tipe `float` dan `double` dilarang.
- **Audit tidak dapat diubah.** `REVOKE UPDATE, DELETE ON audit_log FROM app_user;`

### 7.2 Migrasi Skema

Skema dikelola dengan Flyway. Urutan awal:

| Versi | Isi |
| --- | --- |
| V1 | Tabel PERAN, PENGGUNA, KODE_WILAYAH, KATEGORI_ASNAF |
| V2 | Tabel PROGRAM, PEMASUKAN, PENGELUARAN, PENYALURAN, PENERIMA_MANFAAT, BUKTI_TRANSAKSI |
| V3 | Tabel LAPORAN, PERSETUJUAN_LAPORAN, ARSIP_PDF_LAPORAN |
| V4 | Tabel REKAP_PENERIMA_AGREGAT, REKAP_PERUNTUKAN, AUDIT_LOG, hak akses audit |
| V5 | Data referensi: delapan asnaf dan peran dasar |
| R__seed_sintetis | Data sintetis (hanya dijalankan pada profil `synthetic`) |

### 7.3 Kode Wilayah Kemendagri

- Kode disimpan dalam bentuk digit tanpa titik. Tampilan memakai format bertitik (misalnya `32.01.01.2001`).
- Data kode wilayah diimpor dari referensi resmi Kemendagri pada migrasi awal. Pembaruan dilakukan melalui berkas impor terpisah, bukan edit manual.
- Pada halaman publik, agregat paling rinci ditampilkan pada tingkat kabupaten atau kota. Tingkat kelurahan atau desa hanya tersedia pada data internal.

### 7.4 Status dan Transisi Laporan

Status laporan berasal dari SRS F-08.x dan dilengkapi transisi penarikan dan revisi:

```mermaid
stateDiagram-v2
    [*] --> Draf
    Draf --> Diajukan : ajukan setelah draf tidak kosong
    Diajukan --> Draf : tolak dengan catatan
    Diajukan --> Disetujui : setujui oleh pihak berwenang
    Disetujui --> Dipublikasikan : publikasi dan bangkitkan PDF
    Dipublikasikan --> Ditarik : tarik dengan alasan wajib
    Ditarik --> [*]
```

Revisi laporan yang sudah terbit membuat baris `LAPORAN` baru dengan `versi + 1` dan status Draf. Baris lama tidak diubah (BR-07).

Aturan transisi diimplementasikan sebagai tabel transisi yang eksplisit di `LaporanWorkflowService`. Transisi di luar tabel melempar `IllegalStateException` yang diterjemahkan menjadi `409 Conflict`.

### 7.5 Status Transaksi

Status transaksi pemasukan dan pengeluaran: Menunggu Verifikasi, Terverifikasi, Ditolak, dan Dibatalkan. Transaksi Dibatalkan tidak ikut laporan (BR-01). Pembatalan transaksi Terverifikasi hanya dilakukan melalui koreksi tercatat (F-07, FR-PPTD-07). Transaksi Ditolak dikembalikan kepada pencatat untuk diperbaiki.

---

## 8. Kontrak Integrasi REST

### 8.1 Prinsip

- **REST Maturity Level 2.** Resource diidentifikasi dengan URI. Metode HTTP dipakai sesuai semantiknya. Status HTTP dipakai dengan benar. HATEOAS tidak diterapkan.
- **Idempotensi.** Pengiriman rekap memakai `PUT` pada URI yang memuat periode dan sumber. Pengiriman ulang tidak menggandakan data.
- **Header wajib.** Setiap permintaan membawa `X-Correlation-ID`. Respons mengembalikan header yang sama.
- **Autentikasi layanan.** Setiap subsistem pengirim memiliki kunci API yang disimpan sebagai hash. Kunci dikirim melalui header `Authorization: Bearer <kunci>` dan dicocokkan dengan tabel `PENGGUNA` tipe sistem. **[PERLU KONFIRMASI]** Alternatif OAuth2 client credentials dapat dipertimbangkan bila seluruh subsistem sepakat.
- **Kesalahan.** Format RFC 7807 Problem Details (`application/problem+json`) melalui `ProblemDetail` Spring.
- **Transport.** HTTPS wajib (IF-08).

### 8.2 Daftar Endpoint

| Metode | URI | Pengirim | Fungsi | Respons sukses |
| --- | --- | --- | --- | --- |
| PUT | `/api/v1/integrasi/rekap-penerima/{periode}/{sumber}` | Kelompok 9 dan 10 | Mengganti seluruh rekap penerima pada periode dan sumber tersebut | 204 No Content (diperbarui) atau 201 Created (baru) |
| GET | `/api/v1/integrasi/rekap-penerima/{periode}` | Kelompok 11 dan pemantau | Membaca rekap yang sudah diterima untuk pemeriksaan | 200 OK |
| PUT | `/api/v1/integrasi/rekap-peruntukan/{periode}/{sumber}` | Kelompok 4 | Mengganti posisi dana per peruntukan | 204 atau 201 |
| GET | `/api/v1/integrasi/status-sinkronisasi` | Pemantau | Waktu terima terakhir per sumber | 200 OK |

Tidak ada endpoint JSON publik pada Go-Live 3. Halaman publik sepenuhnya SSR.

### 8.3 Contoh Permintaan

```http
PUT /api/v1/integrasi/rekap-penerima/2026-11/K9 HTTP/1.1
Host: transparansi.example.ac.id
Authorization: Bearer <kunci-api-kelompok-9>
Content-Type: application/json
X-Correlation-ID: 4f2c9e1a-7b3d-4a8e-9c10-2d6b5e8f1a77

{
  "periode": "2026-11",
  "baris": [
    { "kode_wilayah": "3201012001", "kategori_asnaf": "fakir", "jumlah": 12 },
    { "kode_wilayah": "3201012001", "kategori_asnaf": "miskin", "jumlah": 7 },
    { "kode_wilayah": "3201012002", "kategori_asnaf": "gharimin", "jumlah": 3 }
  ]
}
```

Respons jika ada field terlarang:

```http
HTTP/1.1 400 Bad Request
Content-Type: application/problem+json
X-Correlation-ID: 4f2c9e1a-7b3d-4a8e-9c10-2d6b5e8f1a77

{
  "type": "https://transparansi.example.ac.id/problems/field-tidak-diizinkan",
  "title": "Field identitas tidak diizinkan",
  "status": 400,
  "detail": "Field 'nik' tidak termasuk skema rekap agregat.",
  "instance": "/api/v1/integrasi/rekap-penerima/2026-11/K9"
}
```

### 8.4 Validasi Skema

| Aturan | Hasil bila gagal |
| --- | --- |
| Field di luar whitelist, termasuk `nik`, `nama`, `telepon`, `alamat`, `email` | 400 |
| `kode_wilayah` tidak ada di `KODE_WILAYAH` | 422 Unprocessable Content |
| `kategori_asnaf` tidak aktif di `KATEGORI_ASNAF` | 422 |
| `jumlah` negatif atau bukan bilangan bulat | 422 |
| Format `periode` bukan `YYYY-MM` | 400 |
| Kunci API tidak valid atau tidak dikenal | 401 |
| Kunci valid tetapi sumber tidak diizinkan untuk endpoint tersebut | 403 |

Seluruh penerimaan diproses dalam satu transaksi. Jika satu baris gagal validasi, seluruh berkas ditolak (atomik, NFR-S9).

### 8.5 Tindakan Kelompok 12 Terhadap Data Masuk

- Data yang diterima tercatat di `REKAP_PENERIMA_AGREGAT` dengan waktu terima.
- Data tidak langsung tampil di halaman publik. Rekap yang baru diterima masuk ke antrean pemeriksaan sekretariat dan baru tampil setelah tercakup dalam laporan yang disetujui atau setelah tombol publikasi rekap disetujui. **[PERLU KONFIRMASI]** Alur ini mengikuti BR-02 dan memenuhi persyaratan approval sebelum angka baru tampil.

---

## 9. Konfigurasi Deployment (Docker dan Docker Compose)

### 9.1 Dockerfile Multi-Stage

```dockerfile
# Tahap build
FROM maven:3.9-eclipse-temurin-21 AS build
WORKDIR /build
COPY pom.xml .
RUN mvn -q -B dependency:go-offline
COPY src ./src
RUN mvn -q -B -DskipTests package

# Tahap runtime
FROM eclipse-temurin:21-jre
WORKDIR /app
RUN groupadd --system app \
 && useradd --system --gid app --uid 10001 app \
 && mkdir -p /app/data/laporan \
 && chown -R app:app /app/data
COPY --from=build /build/target/*.jar /app/app.jar
USER app
EXPOSE 8080
ENTRYPOINT ["java", "-XX:MaxRAMPercentage=75", "-jar", "/app/app.jar"]
```

### 9.2 docker-compose.yml

```yaml
name: bmtz-k12-transparansi

services:
  app:
    build:
      context: .
      dockerfile: Dockerfile
    image: bmtz/k12-portal-transparansi:0.1.0
    container_name: k12-app
    env_file:
      - .env
    environment:
      SPRING_PROFILES_ACTIVE: ${SPRING_PROFILES_ACTIVE:-prod}
      SPRING_DATASOURCE_URL: jdbc:postgresql://db:5432/${POSTGRES_DB}
      SPRING_DATASOURCE_USERNAME: ${POSTGRES_USER}
      SPRING_DATASOURCE_PASSWORD: ${POSTGRES_PASSWORD}
      APP_LAPORAN_STORAGE_PATH: /app/data/laporan
    ports:
      - "8080:8080"
    volumes:
      - laporan_pdf:/app/data/laporan
    depends_on:
      db:
        condition: service_healthy
    restart: unless-stopped
    networks:
      - backend

  db:
    image: postgres:17
    container_name: k12-db
    environment:
      POSTGRES_DB: ${POSTGRES_DB}
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U $${POSTGRES_USER} -d $${POSTGRES_DB}"]
      interval: 10s
      timeout: 5s
      retries: 5
    restart: unless-stopped
    networks:
      - backend

volumes:
  pgdata:
  laporan_pdf:

networks:
  backend:
```

Catatan:

- Port PostgreSQL tidak dipublikasikan ke host. Basis data hanya dapat diakses dari jaringan `backend`.
- Volume `laporan_pdf` menyimpan arsip PDF agar tetap ada saat container dibuat ulang.
- Dalam lingkungan demo, `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, dan kredensial PostgreSQL dibaca dari `.env`. Pada lingkungan produksi, gunakan Docker secret atau manajer rahasia hosting.
- Versi PostgreSQL dipin ke `17` sesuai brief. Gunakan tag minor yang lebih spesifik (misalnya `17.x`) setelah tim memutuskan kebijakan pembaruan.

### 9.3 Berkas Pendukung

`.env.example` (dikomit):

```dotenv
SPRING_PROFILES_ACTIVE=prod
POSTGRES_DB=transparansi
POSTGRES_USER=transparansi_app
POSTGRES_PASSWORD=ganti-dengan-kata-sandi-kuat
GOOGLE_CLIENT_ID=ganti-dengan-client-id
GOOGLE_CLIENT_SECRET=ganti-dengan-client-secret
APP_DATA_MODE=real
```

Potongan `application.yml` terkait:

```yaml
spring:
  jpa:
    hibernate:
      ddl-auto: validate
  flyway:
    enabled: true
    locations: classpath:db/migration
server:
  forward-headers-strategy: framework
  servlet:
    session:
      timeout: 30m
app:
  data:
    mode: ${APP_DATA_MODE:synthetic}
  laporan:
    storage-path: ${APP_LAPORAN_STORAGE_PATH:./data/laporan}
    ambang-kerahasiaan: 5
```

### 9.4 Menjalankan Sistem

```bash
cp .env.example .env          # lalu isi nilai rahasia
docker compose up -d --build
docker compose ps
docker compose logs -f app
```

Akses:

- Halaman publik: `http://localhost:8080/`
- Login internal: `http://localhost:8080/internal` (diarahkan ke Google)

---

## 10. Strategi Verifikasi dan Kesiapan Audit RC-1 dan RC-2

### 10.1 Jenis Pengujian

| Jenis | Alat | Cakupan |
| --- | --- | --- |
| Unit test | JUnit 5, Mockito | Service workflow, validator, mapper agregat, pemeriksaan ambang kerahasiaan |
| Integrasi repository | Testcontainers dengan `postgres:17` | Migrasi Flyway, constraint, exclusion constraint, audit append-only |
| Integrasi web | Spring MockMvc | Rute publik dan internal, CSRF, otorisasi per peran |
| Integrasi REST | MockMvc dan JSON Schema | Validasi skema, kode 400, 401, 403, 404, 422, idempotensi PUT |
| Arsitektur | ArchUnit | Controller tidak boleh mengakses Repository secara langsung. Paket `publik` tidak boleh mengimpor `internal` |
| Privasi | Pengujian otomatis pada template publik | Memastikan tidak ada field pribadi pada model yang dikirim ke view publik (TC-06.2) |
| Keamanan dasar | OWASP ZAP baseline (dijalankan manual) dan pemeriksaan header | NFR-S1 sampai NFR-S4 |
| Kinerja | JMeter atau k6, skenario beban dashboard | NFR-P1 dan NFR-P2 |
| Lintas peramban | Uji manual | Chrome, Firefox, Edge, Safari (NFR-S7) |

### 10.2 Pemetaan ke Kriteria Penerimaan

| Kriteria | Bukti yang disiapkan |
| --- | --- |
| Angka publik berasal dari transaksi terverifikasi | Uji integrasi yang menyisipkan transaksi berbagai status dan memverifikasi hanya Terverifikasi yang dihitung |
| Laporan tidak tampil sebelum disetujui | Uji workflow: status Diajukan dan Disetujui tidak boleh terlihat di rute publik |
| Tidak ada identitas perseorangan di publik | Uji privasi pada template dan respons REST, serta tinjauan data sintetis |
| Setiap angka memiliki waktu pembaruan terakhir | Uji tampilan dashboard dan laporan PDF |
| Perubahan data tercatat | Uji audit: setiap aksi menghasilkan baris `AUDIT_LOG` dengan `correlation_id` |
| Akses sesuai peran | Matriks uji peran lawan rute |

### 10.3 Daftar Periksa RC-1 (Tinjauan Arsitektur)

- [ ] Identitas dan posisi subsistem (Bab 2) disepakati dengan Tim 4 Pendamping
- [ ] Selisih brief dan SRS (Bab 0) diberi keputusan atau tindak lanjut
- [ ] Diagram arsitektur Mermaid valid dan dirender di GitHub
- [ ] Tech stack dan rasionalisasi (Bab 4) tercatat sebagai ADR
- [ ] Pemetaan kebutuhan ke Controller, Service, Repository (Bab 5) lengkap untuk seluruh FR yang Must
- [ ] Desain ERD (Bab 7) mencakup seluruh entitas dari SRS 3.5.1 dan entitas tambahan dari brief
- [ ] Batasan privasi dan UU PDP (Bab 6.4) disetujui

### 10.4 Daftar Periksa RC-2 (Bukti Implementasi)

- [ ] `docker compose up` berhasil dari repositori bersih
- [ ] Migrasi Flyway berjalan tanpa error pada PostgreSQL 17
- [ ] Hasil uji otomatis tersimpan di repositori (laporan Surefire dan JaCoCo)
- [ ] Login Google berfungsi pada akun terdaftar dan ditolak pada akun tidak terdaftar
- [ ] Uji kontrak REST lolos dengan Kelompok 9 atau 10 (data sintetis)
- [ ] Berkas `.env` tidak ada di riwayat Git (diperiksa dengan `git log --all -- .env`)
- [ ] README berisi langkah menjalankan, variabel lingkungan, dan akun uji sintetis

---

## 11. Keputusan Arsitektur (ADR), Risiko, dan Pertanyaan Terbuka

### 11.1 Ringkasan ADR

| ID | Keputusan | Status | Alasan singkat |
| --- | --- | --- | --- |
| ADR-001 | Layered monolith SSR dengan Spring MVC dan Thymeleaf | Diusulkan | Sesuai brief, sederhana, dan SEO-friendly |
| ADR-002 | PostgreSQL 17 dengan migrasi Flyway | Diusulkan | Sesuai brief, integritas data kuat |
| ADR-003 | Autentikasi staf dengan Google OIDC dan tabel peran lokal | Diusulkan, perlu konfirmasi (R-04) | Sesuai brief |
| ADR-004 | Halaman publik hanya memuat agregat dan data terverifikasi, dengan ambang kerahasiaan | Diusulkan, perlu konfirmasi (6.5) | Pelindungan data pribadi |
| ADR-005 | PDF dibangkitkan sinkron saat publikasi dan diarsipkan di volume | Diusulkan | Angka PDF dan status terbit selalu konsisten |
| ADR-006 | Integrasi REST pada Richardson Maturity Level 2 dengan PUT idempotens | Diusulkan, perlu kontrak tertulis | Sederhana dan mudah diuji |
| ADR-007 | Workflow laporan sebagai tabel transisi eksplisit di Service layer | Diusulkan | Aturan persetujuan mudah diaudit |
| ADR-008 | Seluruh pengembangan memakai data sintetis sampai kebijakan privasi ditetapkan | Diusulkan, sesuai SRS DC-06 | UU PDP dan kehati-hatian |

### 11.2 Risiko

| No. | Risiko | Dampak | Kemungkinan | Mitigasi |
| --- | --- | --- | --- | --- |
| K-01 | Kontrak dengan Kelompok 9, 10, 4, dan 11 belum disepakati | Integrasi tertunda, pengujian tidak lengkap | Tinggi | Kontrak tertulis versi 0.1 di Bab 8 dikirim lebih awal. Gunakan stub data sintetis |
| K-02 | Penomoran kelompok dan proyek tidak selaras (R-01) | Kebingungan dalam audit dan integrasi | Sedang | Konfirmasi ke Tim 4 Pendamping sebelum RC-1 |
| K-03 | Ambang kerahasiaan terlalu longgar atau terlalu ketat | Privasi bocor atau angka publik tidak berguna | Sedang | Disepakati dengan pimpinan. Uji dengan data sintetis |
| K-04 | Akun Google di luar organisasi mencoba masuk | Akses tidak sah | Rendah | Whitelist akun, peran per akun, dan log audit percobaan gagal |
| K-05 | Konfigurasi OAuth salah saat deployment | Login gagal | Sedang | Dokumentasikan redirect URI. Uji di lingkungan demo sebelum RC-2 |
| K-06 | Lisensi pustaka PDF tidak sesuai | Masalah hukum atau pembatalan pemakaian | Rendah | Tinjau lisensi di ADR-005 sebelum dipakai |
| K-07 | Kapasitas tim 3 orang tidak cukup untuk seluruh modul | Go-Live 3 terlambat | Tinggi | Prioritaskan Must. M10 (pengaduan) tidak dikerjakan kecuali disepakati |
| K-08 | Kebijakan persetujuan belum ada (Q-02) | Workflow tidak sesuai organisasi | Sedang | Tabel transisi dibuat konfigurasi, bukan hardcode |

### 11.3 Pertanyaan Terbuka untuk Keputusan

| Kode | Pertanyaan | Ditujukan kepada | Dampak ke SAD |
| --- | --- | --- | --- |
| Q-SAD-01 | Apakah penomoran kelompok (12 atau 10) dan nama proyek final? | Tim 4 Pendamping | Bab 0, identitas dokumen |
| Q-SAD-02 | Apakah data penerima dikirim oleh Kelompok 9 dan 10 melalui REST, atau dikelola di subsistem ini? | Tim 4 Pendamping, Kelompok 9, 10 | Bab 5.2, Bab 8 |
| Q-SAD-03 | Apakah delapan asnaf dan kode wilayah Kemendagri disepakati sebagai standar kategori? | Pimpinan | Bab 5.2, Bab 7.3 |
| Q-SAD-04 | Apakah akun Google diterima sebagai satu-satunya mekanisme login staf? | Pimpinan, dosen | Bab 6.1, R-04 |
| Q-SAD-05 | Berapa ambang kerahasiaan agregat? | Pimpinan, dosen | Bab 6.5 |
| Q-SAD-06 | Apakah posisi dana per peruntukan diambil dari Kelompok 4 atau dihitung dari transaksi lokal? | Kelompok 4, Tim 4 | Bab 5.1, R-09 |
| Q-SAD-07 | Format kontrak REST final: PUT dengan skema JSON yang diusulkan atau format lain? | Semua subsistem hulu | Bab 8 |
| Q-SAD-08 | Apakah autentikasi layanan memakai kunci API atau OAuth2 client credentials? | Tim 4 Pendamping | Bab 8.1 |

---

## 12. Riwayat Revisi

| Versi | Tanggal | Perubahan | Penulis |
| --- | --- | --- | --- |
| 0.1 | 3 Desember 2026 | Draf awal untuk RC-1. Mencakup Bab 0 sampai 12 | Rahmawati |

