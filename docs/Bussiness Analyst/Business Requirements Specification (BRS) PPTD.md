# Business Requirements Specification (BRS)

Pelaporan Publik dan Transparansi Dana · Subsistem Aplikasi Pengelolaan
Donasi

Disusun oleh Alifiya Fakhirani Hermawan · Kelompok 10 · 25 November 2026

| Item | Isi |
|----|----|
| Proyek | Proyek 10, Pelaporan Publik dan Transparansi Dana (modul Keuangan dan Transparansi) |
| Kelompok | 10 |
| Mata kuliah | Analisis dan Perancangan Sistem Informasi |
| Versi | 1.0 (draf) |
| Tanggal dokumen | 25 November 2026 |
| Penulis | Alifiya Fakhirani Hermawan |
| Dokumen turunan | SRS Pelaporan Publik dan Transparansi Dana versi 1.2 (kode kebutuhan, aturan bisnis, asumsi, dan pertanyaan terbuka dipertahankan agar dapat ditelusuri) |
| Status | DRAF. Belum divalidasi pemangku kepentingan. Butir bertanda **\[USULAN\]** adalah usulan tim; **\[DUGAAN\]** didasarkan pada topik proyek dan belum dikonfirmasi; **\[TENTATIF\]** baru dikerjakan bila lingkupnya disepakati |
| Sign-off | Belum (lihat bagian 12) |

## 1. Pendahuluan

### 1.1 Tujuan dokumen

Dokumen ini menetapkan **kebutuhan bisnis** untuk subsistem Pelaporan
Publik dan Transparansi Dana: apa yang organisasi butuhkan, mengapa, dan
bagaimana keberhasilannya diukur. Dokumen ini tidak membahas cara sistem
dibangun; kebutuhan perangkat lunak yang rinci (fungsi, antarmuka, basis
data, pengujian) ada di SRS. BRS menjadi dasar kesepakatan antara tim,
dosen pembimbing, dan pemangku kepentingan sebelum kebutuhan dirinci
lebih jauh.

| Pembaca                                  | Bagian yang paling relevan |
|------------------------------------------|----------------------------|
| Pimpinan atau pihak berwenang            | 1, 2, 4, 9, 10, 12         |
| Staf keuangan, staf program, verifikator | 2, 3, 4, 5                 |
| Dosen pembimbing                         | Seluruh dokumen            |
| Perancang dan pengembang                 | 4, 5, 6, 11 (lalu SRS)     |

### 1.2 Latar belakang dan masalah bisnis

Organisasi pengelola donasi dituntut akuntabel kepada donatur dan
masyarakat. Data keuangan (pemasukan, pengeluaran, program, dan
penyaluran) umumnya dikelola secara internal sehingga publik sulit
memastikan ke mana dana digunakan. Subsistem ini mengubah data internal
tersebut menjadi informasi publik yang terverifikasi, mudah ditelusuri,
dan tetap melindungi data pribadi penerima manfaat.

**Catatan:** latar belakang ini disusun dari topik proyek, bukan dari
hasil wawancara (**AS-02**), dan akan direvisi setelah wawancara dengan
pemangku kepentingan.

| No. | Masalah bisnis (dugaan) | Dampak bila tidak ditangani |
|----|----|----|
| P-1 | Publik dan donatur tidak punya sarana untuk memantau penggunaan dana secara berkala | Kepercayaan donatur dan reputasi organisasi menurun |
| P-2 | Laporan dapat memuat data yang belum diperiksa kebenarannya | Laporan tidak dapat dipercaya; risiko kesalahan publikasi |
| P-3 | Data pribadi penerima manfaat berisiko terbuka bila dipublikasikan tanpa kendali | Pelanggaran privasi dan ketentuan perlindungan data pribadi |
| P-4 | Perubahan data keuangan tidak selalu dapat ditelusuri | Sulit diaudit; sulit menentukan pertanggungjawaban |

### 1.3 Tujuan dan sasaran bisnis

Angka sasaran adalah usulan awal tim (**AS-07**) dan perlu disepakati
secara tertulis.

| ID | Tujuan bisnis | Sasaran terukur | Status |
|----|----|----|----|
| BO-1 | Donatur dan publik dapat memantau penggunaan dana secara berkala | Dashboard publik memuat saldo berjalan, program, dan laporan terpublikasi; tersedia minimal 99% per bulan; dimuat maksimal 3 detik untuk 100 pengguna bersamaan | USULAN |
| BO-2 | Informasi publik hanya berasal dari data yang benar dan sah | 100% transaksi pada laporan final berstatus Terverifikasi; 100% laporan terpublikasi telah disetujui pihak berwenang | USULAN |
| BO-3 | Data pribadi penerima manfaat terlindungi | 0 data pribadi penerima manfaat terbuka di area publik tanpa dasar dan otorisasi | USULAN |
| BO-4 | Setiap perubahan data penting dapat dipertanggungjawabkan | 100% perubahan data penting tercatat (pelaku, waktu, nilai lama, nilai baru) | USULAN |
| BO-5 | Penyusunan laporan lebih efisien dan konsisten | Draf laporan satu periode dihasilkan maksimal 10 detik; angka dashboard, laporan, dan riwayat transaksi konsisten | USULAN |

### 1.4 Ruang lingkup

**Dalam lingkup:**

- Pencatatan dan pengelolaan pemasukan, pengeluaran, program, dan
  penyaluran dana (T-01 sampai T-04), termasuk data penerima manfaat
  seminimal mungkin (batas dengan Proyek 8 pada **Q-16**).

- Verifikasi transaksi (T-05).

- Penyusunan, peninjauan, persetujuan, dan publikasi laporan (T-06
  sampai T-09).

- Dashboard transparansi, riwayat transaksi, bukti transaksi, serta
  pencarian dan unduhan laporan untuk publik (T-10).

- Autentikasi dan hak akses pengguna internal serta jejak audit.

- **\[TENTATIF\]** Pengaduan atau pertanyaan publik (T-11), menunggu
  kesepakatan lingkup (**Q-01**).

**Di luar lingkup:**

- Pembayaran dan pengumpulan donasi oleh donatur (tanggung jawab modul
  donasi).

- Penghitungan zakat.

- Akuntansi lengkap (jurnal dan neraca).

- Fitur lain yang tidak disebutkan di atas.

### 1.5 Istilah penting

| Istilah | Arti |
|----|----|
| Transaksi | Pemasukan, pengeluaran, atau penyaluran yang dicatat pada sistem |
| Verifikasi | Pemeriksaan kelengkapan dan kebenaran transaksi sebelum dipakai dalam laporan final |
| Saldo berjalan | Total dana masuk terverifikasi dikurangi total dana keluar terverifikasi pada lingkup dan periode tertentu |
| Penyamaran | Pengaburan data sensitif (misalnya nomor rekening dan identitas) pada tampilan atau bukti publik |
| Pihak berwenang | Pihak yang berhak menyetujui publikasi laporan; jabatan konkret belum dikonfirmasi (**Q-02**) |
| Laporan terpublikasi | Laporan yang sudah disetujui pihak berwenang dan tampil pada dashboard publik |
| Audit trail | Catatan penelusuran perubahan data: pelaku, waktu, objek, nilai lama, nilai baru, dan alasan |

Glosarium lengkap tersedia pada SRS bagian 5.1.

### 1.6 Referensi

| No. | Rujukan | Keterangan |
|----|----|----|
| 1 | SRS Pelaporan Publik dan Transparansi Dana, versi 1.2 | Dokumen sumber BRS ini |
| 2 | Undang-Undang Nomor 27 Tahun 2022 tentang Pelindungan Data Pribadi | Dasar kebutuhan privasi |
| 3 | SRS Pendataan dan Verifikasi Penerima Manfaat (Proyek 8), versi 1.0 | Acuan pemetaan proyek |
| 4 | Dokumen proyek aplikasi pengelolaan donasi (induk) | **Belum tersedia** |
| 5 | Kebijakan organisasi tentang pelaporan dan persetujuan publikasi | **Belum diterima** (**Q-02**, **Q-10**) |

## 2. Gambaran proses bisnis

### 2.1 Kondisi saat ini dan usulan

Kondisi saat ini (*as-is*) organisasi belum dipetakan. Proses berikut
adalah **rancangan usulan (to-be)** berdasarkan lingkup proyek dan perlu
divalidasi oleh pelaksana proses (**Q-05**). ID task dipertahankan
stabil karena dipakai pada penelusuran ke SRS.

| ID | Proses bisnis | Pelaksana | Hasil bisnis |
|----|----|----|----|
| T-01 | Mencatat dana masuk | Staf keuangan | Pemasukan tercatat lengkap dengan bukti, berstatus Menunggu Verifikasi |
| T-02 | Mencatat pengeluaran | Staf keuangan | Pengeluaran tercatat dengan bukti, berstatus Menunggu Verifikasi |
| T-03 | Mengelola program | Staf program | Program tercatat dengan periode, target dana, dan status |
| T-04 | Mencatat penyaluran dana | Staf program | Penyaluran tertaut ke program dan tercatat sebagai pengeluaran program |
| T-05 | Memverifikasi transaksi | Verifikator | Transaksi Terverifikasi, atau Ditolak disertai alasan |
| T-06 | Menyusun draf laporan | Staf keuangan | Draf berisi total masuk, total keluar, dan saldo dari transaksi terverifikasi |
| T-07 | Meninjau draf laporan | Verifikator | Draf siap untuk persetujuan |
| T-08 | Menyetujui laporan | Pihak berwenang | Keputusan setuju atau tolak tercatat |
| T-09 | Memublikasikan laporan | Pihak berwenang, administrator | Laporan tampil di dashboard publik |
| T-10 | Mengakses, mencari, dan mengunduh laporan | Publik, donatur | Informasi dana dapat dipantau tanpa login |
| T-11 | Mengirim dan menanggapi pengaduan **\[TENTATIF\]** | Publik, staf program | Pertanyaan publik tertanggapi |

### 2.2 Alur nilai ringkas

**Catat** (T-01 sampai T-04) → **Verifikasi** (T-05) → **Susun laporan**
(T-06) → **Tinjau dan setujui** (T-07, T-08) → **Publikasi** (T-09) →
**Akses publik** (T-10). Perubahan data penting pada seluruh tahap
dicatat pada audit trail.

### 2.3 Posisi di antara subsistem lain

Subsistem ini berada pada modul Keuangan dan Transparansi bersama Proyek
5 (Rekonsiliasi dan Settlement) dan Proyek 7 (Pengelolaan Dana per
Peruntukan). Pemetaan ini mengikuti SRS Proyek 8 dan belum dikonfirmasi
tim penggabung (**AS-10**).

| Arah | Pihak | Data | Status |
|----|----|----|----|
| Hulu | Modul donasi (Proyek 1) | Data pemasukan donasi | Mekanisme belum ditetapkan (**Q-03**) |
| Hulu | Pendataan dan Verifikasi Penerima Manfaat (Proyek 8) | Rekap jumlah penerima tanpa identitas | Batas belum ditetapkan (**Q-16**) |
| Hulu | Penyaluran Bantuan dan Pemantauan Program (Proyek 9) | Data penyaluran dan program | Batas belum ditetapkan (**Q-16**) |
| Hilir | Publik dan donatur | Dashboard, laporan, riwayat transaksi, bukti publik | Dalam lingkup |

## 3. Pemangku kepentingan

Nama ditulis sebagai peran karena nama individu belum tersedia. Skor
kepentingan dan pengaruh (skala 0 sampai 1) adalah estimasi awal tim
(**AS-05**).

### 3.1 Daftar pemangku kepentingan

| ID | Peran | Kepentingan utama | Kepentingan | Pengaruh | Strategi |
|----|----|----|----|----|----|
| SH-01 | Pimpinan atau pihak berwenang | Akuntabilitas dan reputasi organisasi | 0,90 | 0,90 | Manage Closely |
| SH-02 | Staf keuangan | Kemudahan dan akurasi pencatatan | 0,80 | 0,60 | Manage Closely |
| SH-03 | Staf program | Pelaporan program yang sederhana | 0,70 | 0,55 | Manage Closely |
| SH-04 | Verifikator | Kejelasan kriteria verifikasi | 0,75 | 0,60 | Manage Closely |
| SH-05 | Administrator sistem | Stabilitas dan keamanan sistem | 0,60 | 0,55 | Manage Closely |
| SH-06 | Donatur | Transparansi penggunaan donasi | 0,80 | 0,40 | Keep Informed |
| SH-07 | Masyarakat umum | Informasi mudah dipahami | 0,40 | 0,20 | Monitor |
| SH-08 | Penerima manfaat | Privasi dan pelindungan data | 0,70 | 0,20 | Keep Informed |
| SH-09 | Auditor atau pengawas eksternal (bila ada, **Q-04**) | Keterlacakan data | 0,50 | 0,65 | Keep Satisfied |
| SH-10 | Pengembang modul donasi | Kompatibilitas integrasi | 0,45 | 0,60 | Keep Satisfied |

Batas kuadran adalah 0,5 pada kedua sumbu; nilai tepat 0,5 dimasukkan ke
sisi rendah.

### 3.2 Kepemilikan keputusan (RACI ringkas) **\[USULAN\]**

R = Responsible, A = Accountable, C = Consulted, I = Informed. Setiap
aktivitas memiliki satu A (**AS-06**).

| Aktivitas | Pimpinan | Keuangan | Program | Verifikator | Admin sistem | Publik |
|----|----|----|----|----|----|----|
| Mencatat pemasukan | I | R/A | I | C | \- | \- |
| Mencatat pengeluaran | I | R/A | C | C | \- | \- |
| Mengelola program | A | C | R | I | \- | \- |
| Mencatat penyaluran dana | I | C | R/A | C | \- | \- |
| Verifikasi transaksi | I | C | C | R/A | \- | \- |
| Menyusun laporan | I | R/A | C | C | \- | \- |
| Menyetujui dan memublikasikan laporan | A/R | C | I | C | R (teknis) | I |
| Mengelola akun dan hak akses | A | I | I | I | R | \- |
| Menanggapi pengaduan (tentatif) | A | C | R | C | \- | I |

### 3.3 Strategi keterlibatan

| Pemangku kepentingan | Strategi | Media | Frekuensi |
|----|----|----|----|
| Pimpinan | Validasi kebijakan dan lingkup | Rapat, demo | Setiap tahap atau iterasi |
| Staf keuangan, staf program, verifikator | Wawancara kebutuhan, uji coba prototipe | Wawancara, workshop | Awal dan tiap iterasi |
| Administrator sistem | Konsultasi teknis dan keamanan | Diskusi teknis | Sesuai kebutuhan |
| Pengembang modul donasi | Koordinasi format dan antarmuka data | Dokumen antarmuka | Awal proyek |
| Donatur dan masyarakat | Pemberitahuan publikasi, kanal umpan balik | Dashboard, pengumuman | Setiap publikasi laporan |
| Penerima manfaat | Penjelasan kebijakan privasi | Informasi tertulis | Saat pendataan |

## 4. Kebutuhan bisnis

Prioritas memakai MoSCoW dan merupakan usulan awal tim. Kolom SRS
menunjukkan kebutuhan perangkat lunak yang menjabarkan tiap kebutuhan
bisnis.

| ID | Kebutuhan bisnis | Pemangku kepentingan | Tujuan | Proses | Prioritas | SRS | Status |
|----|----|----|----|----|----|----|----|
| BRQ-01 | Organisasi dapat mencatat seluruh dana masuk beserta bukti secara lengkap | SH-02 | BO-2, BO-4 | T-01 | Must | FR-PPTD-02 | USULAN |
| BRQ-02 | Organisasi dapat mencatat seluruh dana keluar beserta bukti secara lengkap | SH-02 | BO-2, BO-4 | T-02 | Must | FR-PPTD-03 | USULAN |
| BRQ-03 | Organisasi dapat mengelola program yang didanai (periode, target, status) | SH-03 | BO-1 | T-03 | Must | FR-PPTD-04 | USULAN |
| BRQ-04 | Organisasi dapat mencatat penyaluran dana ke program dan penerima manfaat | SH-03 | BO-1, BO-2 | T-04 | Must | FR-PPTD-05 | USULAN |
| BRQ-05 | Data penerima manfaat dikumpulkan seminimal mungkin dan hanya tampil di publik dalam bentuk disamarkan | SH-03, SH-08 | BO-3 | T-04 | Must | FR-PPTD-06 | USULAN |
| BRQ-06 | Setiap transaksi diperiksa oleh pihak lain sebelum dipakai dalam laporan | SH-04 | BO-2 | T-05 | Must | FR-PPTD-07 | USULAN |
| BRQ-07 | Laporan periodik dan per program dapat disusun otomatis dari transaksi terverifikasi, lengkap dengan saldo | SH-02 | BO-2, BO-5 | T-06 | Must | FR-PPTD-08 | USULAN |
| BRQ-08 | Laporan hanya dipublikasikan setelah ditinjau dan disetujui pihak berwenang; laporan dapat direvisi atau ditarik dengan alasan | SH-01, SH-04 | BO-2 | T-07, T-08, T-09 | Must | FR-PPTD-09 | USULAN |
| BRQ-09 | Publik dan donatur dapat melihat ringkasan dana, program, dan tren tanpa login | SH-06, SH-07 | BO-1 | T-10 | Must | FR-PPTD-10 | USULAN |
| BRQ-10 | Publik dapat menelusuri riwayat transaksi terverifikasi dan melihat bukti yang sudah disamarkan | SH-06, SH-07 | BO-1, BO-3 | T-10 | Must | FR-PPTD-11 | USULAN |
| BRQ-11 | Publik dapat mencari, menyaring, dan mengunduh laporan terpublikasi | SH-06, SH-07 | BO-1 | T-10 | Should | FR-PPTD-12 | USULAN |
| BRQ-12 | Fitur internal hanya dapat diakses pengguna yang berwenang sesuai perannya | SH-05 | BO-3, BO-4 | Semua | Must | FR-PPTD-01, FR Umum 1 sampai 4 | USULAN |
| BRQ-13 | Setiap perubahan data penting dapat ditelusuri oleh administrator dan auditor | SH-05, SH-09 | BO-4 | Semua | Must | FR-PPTD-14 | USULAN |
| BRQ-14 | Publik dapat mengirim pertanyaan atau pengaduan dan memperoleh tanggapan | SH-07, SH-03 | BO-1 | T-11 | Could | FR-PPTD-13 | TENTATIF |
| BRQ-15 | Data pemasukan donasi dapat diterima dari modul donasi tanpa pencatatan ulang manual | SH-02, SH-10 | BO-5 | T-01 | Could | F-02.5, IF-07 (CR-02) | MENUNGGU DATA |

BRQ-14 dan BRQ-15 menambah atau mengubah lingkup sehingga tidak menjadi
kebutuhan wajib sebelum disepakati (lihat bagian 8 dan kandidat change
request CR-01, CR-02, CR-03 pada SRS 5.4).

## 5. Aturan bisnis

BR-01 sampai BR-05 berasal dari ketentuan proyek; BR-06 dan BR-07 adalah
usulan tim.

| ID | Aturan bisnis | Terkait | Prioritas | Status |
|----|----|----|----|----|
| BR-01 | Hanya transaksi yang sudah diverifikasi yang dapat dimasukkan ke laporan final. | BRQ-06, BRQ-07 | Must | Topik proyek |
| BR-02 | Laporan harus melalui persetujuan pihak berwenang sebelum dipublikasikan. | BRQ-08 | Must | Topik proyek |
| BR-03 | Saldo dihitung dari total dana masuk dikurangi total dana keluar sesuai ruang lingkup dan periode yang ditentukan. | BRQ-07, BRQ-09 | Must | Topik proyek |
| BR-04 | Data pribadi penerima manfaat tidak boleh ditampilkan kepada publik tanpa dasar dan otorisasi yang sesuai. | BRQ-05, BRQ-10 | Must | Topik proyek |
| BR-05 | Setiap perubahan data penting harus dapat ditelusuri. | BRQ-13 | Must | Topik proyek |
| BR-06 | Verifikator tidak boleh memverifikasi transaksi yang ia catat sendiri (pemisahan tugas); perlu konfirmasi (**Q-11**). | BRQ-06 | Should | USULAN |
| BR-07 | Laporan yang telah dipublikasikan tidak diubah; koreksi melalui revisi dengan nomor versi baru; perlu konfirmasi (**Q-12**). | BRQ-08 | Should | USULAN |

## 6. Kebutuhan nonfungsional tingkat bisnis

Angka berikut adalah usulan awal (**AS-07**); rincian pengukuran ada
pada SRS bagian 3.3, 3.4, dan 3.8.

| ID | Kategori | Kebutuhan bisnis | Ukuran usulan | Prioritas |
|----|----|----|----|----|
| NFR-S1 sampai S4 | Keamanan | Data dan akses internal terlindungi (HTTPS/TLS, kata sandi ter-hash, akses berbasis peran, sesi kedaluwarsa) | Sesi berakhir setelah 30 menit tanpa aktivitas | Must |
| NFR-S5, S6 | Privasi | Data pribadi penerima manfaat tidak terbuka tanpa dasar dan otorisasi; tersedia pemberitahuan kebijakan privasi | 0 kebocoran pada uji tampilan publik | Must |
| NFR-S9, S10 | Integritas data | Angka pada dashboard, laporan, dan riwayat transaksi konsisten dan berasal dari satu sumber terverifikasi | Lulus uji rekonsiliasi | Must |
| NFR-S7 | Kompatibilitas | Dapat diakses dari peramban modern dan layar ponsel hingga desktop | Chrome, Firefox, Edge, Safari | Must |
| NFR-S8 | Ketersediaan | Dashboard publik dapat diakses secara andal | Minimal 99% per bulan; cadangan harian | Should |
| NFR-P1, P2 | Kinerja | Dashboard, pencarian, dan penyusunan laporan berjalan dalam waktu wajar | Dashboard 3 detik (100 pengguna); pencarian 3 detik; draf laporan 10 detik | Should |
| NFR-U1, U2 | Kegunaan | Pengguna baru dapat membaca saldo dan laporan tanpa pelatihan; pesan galat jelas | Uji kegunaan minimal 5 responden | Should |

## 7. Pengguna dan hak akses (tingkat bisnis)

| Peran | Tugas bisnis | Data yang boleh dibuka | Status |
|----|----|----|----|
| Administrator sistem | Mengelola akun, peran, dan konfigurasi; melihat audit trail | Akun, peran, log audit | USULAN |
| Staf keuangan | Mencatat pemasukan dan pengeluaran; menyusun laporan | Pemasukan, pengeluaran, laporan | USULAN |
| Staf program | Mengelola program, penyaluran, penerima manfaat, dan tanggapan pengaduan | Program, penyaluran, penerima manfaat, pengaduan | USULAN |
| Verifikator | Memeriksa transaksi dan bukti; meninjau draf laporan | Transaksi, bukti, draf laporan | USULAN |
| Pihak berwenang | Menyetujui laporan untuk dipublikasikan | Draf laporan untuk persetujuan | USULAN |
| Auditor atau pengawas eksternal (bila ada) | Menelusuri perubahan data | Log audit (baca saja) | USULAN |
| Publik dan donatur | Membaca laporan tanpa login; mengirim pertanyaan (tentatif) | Laporan terpublikasi dan dashboard tanpa data pribadi | USULAN |

## 8. Asumsi, batasan, dan ketergantungan

### 8.1 Asumsi

| ID | Asumsi | Tindakan bila tidak terpenuhi |
|----|----|----|
| AS-01 | Fitur pengaduan publik dimasukkan sebagai fitur tentatif | BRQ-14 dikeluarkan dari lingkup (kandidat CR-01) |
| AS-02 | Latar belakang masalah disusun dari topik proyek, bukan dari wawancara | Bagian 1.2 direvisi setelah wawancara |
| AS-03 | Sistem berbasis web | Kebutuhan kompatibilitas ditinjau ulang |
| AS-04 | Antarmuka berbahasa Indonesia | Kebutuhan kegunaan ditinjau ulang |
| AS-05 | Skor kepentingan dan pengaruh adalah estimasi awal tim | Bagian 3 direvisi setelah validasi |
| AS-06 | Pembagian RACI adalah usulan awal | Bagian 3.2 direvisi setelah validasi |
| AS-07 | Angka target adalah usulan awal | Angka disesuaikan dan disetujui secara tertulis |
| AS-08 | Laporan final berjenis sama tidak boleh memiliki periode tumpang tindih untuk lingkup yang sama | Aturan validasi penyusunan laporan diubah |
| AS-10 | Pemetaan proyek mengikuti SRS Proyek 8 dan kontrak pertukaran data antarsubsistem belum ditetapkan | Bagian 2.3 ditinjau ulang; impor pemasukan ditahan |

### 8.2 Batasan

- Sistem tidak memproses pembayaran dan tidak menghitung zakat.

- Sistem tidak menggantikan akuntansi lengkap (jurnal dan neraca).

- Data pribadi dilindungi menurut Undang-Undang Nomor 27 Tahun 2022
  (BR-04).

- Selama kebijakan privasi belum ditetapkan (**Q-10**), pengembangan dan
  pengujian memakai data sintetis.

- Kebijakan organisasi (tingkat persetujuan, batas nominal, kebijakan
  privasi) mengikuti hasil konfirmasi pemangku kepentingan; kebutuhan
  terkaitnya berstatus **\[DUGAAN\]**.

### 8.3 Ketergantungan

| Ketergantungan | Pemilik | Dampak bila terlambat |
|----|----|----|
| Mekanisme penyediaan data pemasukan dari modul donasi (**Q-03**) | Tim modul donasi | Pemasukan dicatat manual; BRQ-15 ditahan |
| Pembagian batas data penerima, program, dan penyaluran dengan Proyek 8 dan 9 (**Q-16**) | Tim penggabung SRS | Risiko data ganda atau tumpang tindih fungsi |
| Penetapan pihak berwenang dan tingkat persetujuan (**Q-02**) | Pimpinan | Alur persetujuan laporan belum dapat dikunci |
| Kebijakan privasi dan pelindungan data pribadi (**Q-10**) | Pimpinan | Aturan penyamaran dan tampilan publik belum final |
| Contoh laporan dan bukti organisasi yang sudah dibersihkan dari data pribadi | Pimpinan, staf keuangan | Format laporan belum dapat dipastikan |

## 9. Risiko bisnis **\[USULAN\]**

Risiko berikut disimpulkan dari butir yang masih terbuka pada SRS;
penilaian tingkat risiko dilakukan bersama pemangku kepentingan.

| ID | Risiko | Dampak | Mitigasi |
|----|----|----|----|
| RS-1 | Kebijakan privasi belum ada sehingga data pribadi tampil keliru di publik | Pelanggaran privasi; reputasi organisasi | Data sintetis selama pengembangan; uji tampilan publik wajib lulus sebelum rilis; keputusan **Q-10** diprioritaskan |
| RS-2 | Pihak berwenang dan alur persetujuan belum jelas | Publikasi laporan tertunda atau tidak sah | Konfirmasi **Q-02** pada wawancara pertama |
| RS-3 | Jumlah staf terbatas sehingga pemisahan pencatat dan verifikator sulit diterapkan | BR-06 tidak dapat dijalankan | Konfirmasi **Q-11**; siapkan alternatif kebijakan tertulis |
| RS-4 | Kontrak data antarsubsistem belum ditetapkan | Data ganda; integrasi gagal | Putuskan **Q-16** dan **Q-03** bersama tim penggabung; impor ditahan sampai jelas |
| RS-5 | Kebutuhan disusun tanpa wawancara | Kebutuhan tidak sesuai praktik organisasi | Validasi proses (**Q-05**) dan sign-off sebelum perancangan rinci |
| RS-6 | Lingkup melebar (pengaduan, impor, notifikasi surel) | Jadwal terlampaui | Kelola sebagai change request (CR-01 sampai CR-03) |
| RS-7 | Angka target tidak realistis bagi infrastruktur yang tersedia | Target kinerja tidak tercapai | Setujui angka secara tertulis (**AS-07**); tentukan hosting (**Q-14**) |

## 10. Kriteria keberhasilan dan penerimaan

Sistem diterima secara bisnis bila seluruh butir berikut terpenuhi:

- Seluruh kebutuhan bisnis berprioritas Must (BRQ-01 sampai BRQ-10,
  BRQ-12, dan BRQ-13) lulus pengujian penerimaan; BRQ-11 (Should) tetap
  diuji dan kegagalannya diputuskan bersama pemangku kepentingan; BRQ-14
  diuji bila lingkupnya disepakati (**Q-01**).

- Tidak ada cacat berkategori kritis atau tinggi yang belum
  diselesaikan.

- Aturan bisnis BR-01 sampai BR-07 terbukti terpenuhi melalui skenario
  uji.

- Angka dashboard, laporan, dan transaksi terverifikasi konsisten pada
  uji rekonsiliasi.

- Uji tampilan publik membuktikan tidak ada data pribadi penerima
  manfaat yang terbuka tanpa otorisasi.

- Target kinerja, kegunaan, dan atribut sistem terpenuhi atau
  disesuaikan secara tertulis.

- Pihak berwenang dan dosen pembimbing menyetujui hasil demonstrasi.

## 11. Pertanyaan terbuka untuk pemangku kepentingan

Jawaban dicatat pada riwayat revisi dan memengaruhi butir yang menyebut
kodenya.

| Kode | Pertanyaan | Ditujukan kepada | Memengaruhi |
|----|----|----|----|
| Q-01 | Apakah fitur pengaduan publik termasuk lingkup yang disepakati? | Pimpinan, dosen pembimbing | BRQ-14 |
| Q-02 | Siapa jabatan yang berwenang menyetujui laporan, dan perlu berapa tingkat persetujuan? | Pimpinan | BRQ-08, BR-02 |
| Q-03 | Bagaimana data pemasukan diperoleh dari modul donasi? | Tim modul donasi | BRQ-15 |
| Q-04 | Apakah ada auditor atau pengawas eksternal yang memerlukan akses khusus? | Pimpinan | BRQ-13 |
| Q-05 | Apakah alur proses bisnis pada bagian 2.1 sesuai praktik organisasi? | Staf keuangan, staf program, verifikator | Bagian 2 |
| Q-06 | Apakah pembuatan atau perubahan program memerlukan persetujuan pihak berwenang? | Pimpinan | BRQ-03 |
| Q-07 | Bagaimana kebijakan bila penyaluran melebihi saldo tersedia? | Pimpinan, staf keuangan | BRQ-04 |
| Q-08 | Data penerima manfaat apa yang dikumpulkan, dan apa yang boleh dipublikasikan? | Staf program, pimpinan | BRQ-05 |
| Q-09 | Jenis bukti apa yang boleh tampil di publik dan bagaimana penyamarannya? | Pimpinan | BRQ-10 |
| Q-10 | Apakah organisasi sudah memiliki kebijakan privasi dan prosedur pelindungan data pribadi? | Pimpinan | BO-3, BR-04 |
| Q-11 | Apakah pemisahan tugas pencatat dan verifikator dapat diterapkan dengan jumlah staf yang ada? | Pimpinan, staf keuangan | BR-06 |
| Q-12 | Bagaimana kebijakan koreksi atau penarikan laporan yang sudah dipublikasikan? | Pimpinan | BR-07 |
| Q-13 | Format keluaran laporan apa yang dibutuhkan (PDF, CSV, atau lainnya)? | Pimpinan, pengguna publik | BRQ-11 |
| Q-14 | Basis data dan lingkungan hosting apa yang tersedia di organisasi? | Pimpinan, dosen pembimbing | Bagian 6 |
| Q-15 | Apakah notifikasi surel diperlukan selain notifikasi pada aplikasi? | Pimpinan, pengguna internal | CR-03 |
| Q-16 | Apakah data penerima, program, dan penyaluran dicatat di subsistem ini atau diambil dari Proyek 8 dan 9? | Tim penggabung SRS, Proyek 8 dan 9 | BRQ-03, BRQ-04, BRQ-05 |
| Q-17 | Berapa lama masa simpan data transaksi, bukti, pengaduan, dan log audit? | Pimpinan | Bagian 6 |
| Q-18 | Siapa pemilik tampilan bersama (login, beranda, tabel, formulir) pada aplikasi terpadu? | Tim penggabung SRS | BRQ-12 |

## 12. Persetujuan

Setelah ditandatangani, perubahan BRS dicatat pada riwayat revisi dan
disepakati secara tertulis.

| Peran | Nama | Tanda tangan | Tanggal |
|----|----|----|----|
| Pihak berwenang organisasi (narasumber) |  |  |  |
| Dosen pembimbing |  |  |  |
| Penyusun | Alifiya Fakhirani Hermawan |  |  |
