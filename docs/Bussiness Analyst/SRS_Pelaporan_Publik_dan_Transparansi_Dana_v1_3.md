| Item | Isi |
|----|----|
| Proyek | Proyek 10, Pelaporan Publik dan Transparansi Dana (subsistem aplikasi pengelolaan donasi; modul Keuangan dan Transparansi) |
| Kelompok | 10 |
| Mata kuliah | Analisis dan Perancangan Sistem Informasi |
| Standar struktur | ISO/IEC/IEEE 29148:2018, klausul 9.6 (isi SRS); pemetaan bab di 5.5 |
| Versi | 1.3 (draf; login dikeluarkan dari lingkup, penomoran FR diselaraskan dengan dokumen Functional Requirements v1.1 dan repository, serta perapian isi) |
| Tanggal dokumen | 12 Desember 2026 |
| Penulis | Alifiya Fakhirani Hermawan |
| Status | DRAF. Belum divalidasi pemangku kepentingan. Butir bertanda **\[USULAN\]** adalah usulan tim; butir bertanda **\[DUGAAN\]** didasarkan pada topik proyek dan belum dikonfirmasi; butir bertanda **\[TENTATIF\]** baru dikerjakan bila lingkupnya disepakati |
| Sign-off pemangku kepentingan | Belum (lihat 5.8) |

# Daftar Isi 

**1. Pendahuluan 3**

> 1.1 Purpose (Tujuan) 3
>
> 1.2 Scope (Ruang Lingkup) 3
>
> 1.3 Product perspective (Perspektif Produk) 4
>
> 1.3.1 Proses bisnis usulan (to-be) \[USULAN\] 4
>
> 1.3.2 Posisi di antara subsistem lain 6
>
> 1.4 Product functions (Fungsi Produk) 6
>
> 1.5 User characteristics (Karakteristik Pengguna) 8
>
> 1.6 Limitations (Batasan) 8
>
> 1.7 Assumptions and dependencies (Asumsi dan Ketergantungan) 8
>
> 1.8 Apportioning of requirements (Prioritas Kebutuhan) 9

**2. References (Referensi) 9**

**3. Specific requirements (Persyaratan Spesifik) 10**

> 3.1 External interfaces (Antarmuka Eksternal) 10
>
> 3.1.1 Antarmuka pengguna 10
>
> 3.1.2 Antarmuka perangkat keras 11
>
> 3.1.3 Antarmuka perangkat lunak (antarsubsistem) 11
>
> 3.1.4 Antarmuka komunikasi 12
>
> 3.2 Functions (Persyaratan Fungsional) 13
>
> 3.2.1 Model use case 13
>
> 3.2.2 Kebutuhan fungsional per modul 16
>
> FR umum (dipakai bersama seluruh proyek) 16
>
> Modul M1: Autentikasi dan hak akses (di luar lingkup) 17
>
> Modul M2: Pengelolaan pemasukan 17
>
> Modul M3: Pengelolaan pengeluaran 19
>
> Modul M4: Pengelolaan program 20
>
> Modul M5: Penyaluran dana 20
>
> Modul M6: Penerima manfaat 21
>
> Modul M7: Verifikasi transaksi 22
>
> Modul M8: Pelaporan 24
>
> Modul M9: Portal dan dashboard publik 25
>
> Modul M10: Pengaduan publik \[TENTATIF\] 28
>
> Modul M11: Audit trail 29
>
> Modul M12: Pengelolaan bukti transaksi 30
>
> 3.2.3 Aturan bisnis 30
>
> 3.2.4 Daftar fungsi 30
>
> 3.3 Usability requirements (Persyaratan Kegunaan) 31
>
> 3.4 Performance requirements (Persyaratan Kinerja) 31
>
> 3.5 Logical database requirements (Persyaratan Basis Data Logis) 32
>
> 3.5.1 Entitas dan hubungan antarentitas 32
>
> 3.5.2 Kamus data awal 33
>
> 3.6 Design constraints (Batasan Desain) 35
>
> 3.7 Standards compliance (Kepatuhan pada Standar) 36
>
> 3.8 Software system attributes (Atribut Sistem Perangkat Lunak) 36
>
> 3.9 Supporting information (Informasi Pendukung) 37
>
> 3.9.1 Contoh dokumen dan laporan organisasi 37
>
> 3.9.2 Status transaksi \[USULAN\] 37
>
> 3.9.3 Status laporan \[USULAN\] 38

**4. Verification (Verifikasi) 38**

> 4.1 Metode verifikasi per kebutuhan 38
>
> 4.2 Kriteria penerimaan sistem 39
>
> 4.3 Test scenario lengkap 40

**5. Appendices (Lampiran) 44**

> 5.1 Glosarium istilah domain 44
>
> 5.2 Akronim dan singkatan 45
>
> 5.3 Requirements Traceability Matrix (RTM) 45
>
> 5.4 Kandidat change request 47
>
> 5.5 Pemetaan ke ISO/IEC/IEEE 29148 47
>
> 5.6 Analisis pemangku kepentingan 47
>
> 5.6.1 Identifikasi dan stakeholder register 47
>
> 5.6.2 Power/interest grid 48
>
> 5.6.3 Matriks RACI 49
>
> 5.6.4 Strategi komunikasi dan engagement 49
>
> 5.7 Daftar pertanyaan untuk pemangku kepentingan 49
>
> 5.8 Persetujuan 50

# 1. Pendahuluan

## 1.1 Purpose (Tujuan)

Dokumen ini menetapkan kebutuhan perangkat lunak untuk subsistem
**Pelaporan Publik dan Transparansi Dana**, bagian dari aplikasi
pengelolaan donasi. Subsistem ini mengubah data keuangan internal
(pemasukan, pengeluaran, program, dan penyaluran) menjadi informasi
publik yang terverifikasi, mudah ditelusuri, dan tetap melindungi data
pribadi. Dokumen menjadi acuan bersama bagi anggota kelompok, dosen
pembimbing, dan pihak yang berkepentingan dalam perancangan,
pengembangan, pengujian, dan penerimaan sistem.

Sasaran pembaca dan bagian yang paling perlu dibaca:

| Pembaca | Bagian utama |
|----|----|
| Dosen pembimbing | 1.1, 1.2, 1.3, 1.5, 3.2.1, 5.8 |
| Pemangku kepentingan organisasi | 1.2, 1.3, 1.5, 5.6, 5.7 |
| Anggota kelompok (perancang dan pengembang) | 3.1, 3.2, 3.5, 3.6, 3.8 |
| Penguji | *Acceptance criteria* di 3.2.2, Bab 4, 5.3 (RTM) |

## 1.2 Scope (Ruang Lingkup)

Nama produk: Subsistem Pelaporan Publik dan Transparansi Dana (Proyek
10).

**Konteks keseluruhan.** Subsistem ini menyajikan informasi dana yang
transparan kepada publik, mencakup pemasukan, pengeluaran, saldo
berjalan, program yang didanai, penyaluran dana, penerima manfaat, bukti
transaksi, dan laporan yang dapat diakses publik. Subsistem ini berada
pada aplikasi pengelolaan donasi dan bertukar data dengan subsistem lain
(1.3.2).

**Dalam lingkup proyek ini:**

- T-01 sampai T-04: pengelolaan data pemasukan, pengeluaran, program,
  dan penyaluran dana, termasuk data penerima manfaat sesuai kebutuhan
  (**Q-16**: batas dengan subsistem pendataan penerima).
- T-05: verifikasi transaksi.
- T-06 sampai T-09: penyusunan laporan, peninjauan, persetujuan, dan
  publikasi laporan.
- T-10: dashboard transparansi, riwayat transaksi, bukti transaksi,
  serta pencarian dan filter laporan untuk publik.
- Jejak audit perubahan data (login, logout, akun, dan peran dikerjakan
  modul autentikasi oleh kelompok lain).
- **\[TENTATIF\]** T-11: pengaduan atau pertanyaan publik (**AS-01**:
  dimasukkan sebagai fitur tentatif, menunggu kesepakatan lingkup, lihat
  **Q-01**).

**Dalam lingkup subsistem lain pada aplikasi pengelolaan donasi.**
Pembayaran dan pengumpulan donasi oleh donatur menjadi tanggung jawab
modul donasi. Subsistem ini hanya menerima data pemasukan dari modul
tersebut lewat impor atau antarmuka yang akan ditentukan (**Q-03**).

**Di luar lingkup:**

- Pembayaran dan pengumpulan donasi oleh donatur.
- Login, logout, serta pengelolaan akun dan peran (modul autentikasi,
  dikerjakan kelompok lain).
- Penghitungan zakat.
- Pembuatan akuntansi lengkap (jurnal, neraca).
- Fitur lain yang tidak disebutkan pada bagian ini.

**Manfaat yang diharapkan:** donatur dan publik dapat memantau
penggunaan dana secara berkala, laporan hanya memuat data terverifikasi
dan disetujui, serta data pribadi penerima manfaat terlindungi.

## 1.3 Product perspective (Perspektif Produk)

### 1.3.1 Proses bisnis usulan (to-be) \[USULAN\]

Kondisi sekarang (*as-is*) organisasi belum dipetakan. Proses berikut
adalah **rancangan usulan** berdasarkan lingkup proyek dan perlu
divalidasi pemangku kepentingan (**Q-05**). ID *task* (T-01 sampai T-11)
dipakai di RTM (5.3) dan dipertahankan stabil.

<figure>
<img
src="media/SRS_Pelaporan_Publik_dan_Transparansi_Dana_v1_3/media/image1.png"
style="width:4in;height:6.60758in"
alt="Alur proses bisnis end-to-end (usulan)" />
<figcaption aria-hidden="true"><p>Alur proses bisnis end-to-end
(usulan)</p></figcaption>
</figure>

| ID | Task | Pelaksana | Uraian langkah (usulan) | Batas sistem |
|----|----|----|----|----|
| T-01 | Mencatat dana masuk | Staf keuangan | Menerima data dana masuk (impor dari modul donasi atau input manual); melengkapi tanggal, sumber, nominal, kategori, dan bukti; sistem memvalidasi dan menyimpan berstatus Menunggu Verifikasi | Didukung; impor tentatif (**Q-03**) |
| T-02 | Mencatat pengeluaran | Staf keuangan | Mencatat tanggal, nominal, kategori, penerima pembayaran, program terkait, dan bukti; sistem memvalidasi dan menyimpan berstatus Menunggu Verifikasi | Didukung |
| T-03 | Mengelola program | Staf program | Membuat program (nama, deskripsi, periode, target dana, status); mengubah, menonaktifkan, atau menyelesaikan program; perubahan penting tercatat pada *audit trail* | Didukung |
| T-04 | Mencatat penyaluran dana | Staf program | Memilih program dan penerima manfaat (bila relevan); mencatat nominal, tanggal, dan bukti; sistem mencatat penyaluran sebagai pengeluaran program berstatus Menunggu Verifikasi | Didukung |
| T-05 | Memverifikasi transaksi | Verifikator | Memeriksa data dan bukti; memilih Terverifikasi atau Ditolak (disertai alasan); transaksi ditolak dikembalikan kepada pencatat untuk diperbaiki | Didukung |
| T-06 | Menyusun draf laporan | Staf keuangan | Menentukan periode dan lingkup (keseluruhan atau per program); sistem menyusun draf hanya dari transaksi terverifikasi dan menghitung saldo | Didukung |
| T-07 | Meninjau draf laporan | Verifikator | Meninjau draf yang diajukan sebelum persetujuan | Didukung |
| T-08 | Menyetujui laporan | Pihak berwenang | Menyetujui atau menolak draf laporan | Didukung (pencatatan keputusan); keputusan tetap oleh pihak berwenang |
| T-09 | Memublikasikan laporan | Pihak berwenang, administrator, sistem | Setelah disetujui, laporan dipublikasikan ke dashboard publik | Didukung |
| T-10 | Mengakses, mencari, dan mengunduh laporan | Publik, donatur | Membuka dashboard, riwayat transaksi, dan bukti publik; mencari dan menyaring laporan; mengunduh laporan | Didukung |
| T-11 | Mengirim dan menanggapi pengaduan **\[TENTATIF\]** | Publik, staf program | Publik mengirim pertanyaan atau pengaduan; staf menanggapi dan memperbarui status | Didukung bila lingkup disepakati (**Q-01**) |

### 1.3.2 Posisi di antara subsistem lain

Subsistem ini adalah salah satu bagian dari aplikasi pengelolaan donasi.
Pemetaan berikut mengacu pada SRS Proyek 8 (Pendataan dan Verifikasi
Penerima Manfaat) versi 1.0 yang membagi 12 proyek ke dalam empat modul;
pemetaan ini belum dikonfirmasi tim penggabung SRS (**AS-10**).

| Modul | Proyek |
|----|----|
| 1\. Penghimpunan | 1\. Penerimaan Donasi dan Akun; 2. Manajemen Kampanye; 3. Kalkulator Zakat dan Kepatuhan Syariah |
| 2\. Kanal dan Operasional | 4\. Donasi Berulang dan Kanal Pembayaran Digital; 6. Penerimaan Donasi Luring; 12. Relawan dan Operasional Acara |
| 3\. Keuangan dan Transparansi | 5\. Rekonsiliasi dan Settlement; 7. Pengelolaan Dana per Peruntukan; 10. Pelaporan Publik dan Transparansi Dana (SRS ini) |
| 4\. Penyaluran dan Donatur | 8\. Pendataan dan Verifikasi Penerima Manfaat; 9. Penyaluran Bantuan dan Pemantauan Program; 11. Hubungan Donatur dan Komunikasi |

Arah pertukaran data yang sudah diketahui atau diusulkan (kontrak
antarsubsistem belum ditetapkan):

| Arah | Subsistem | Data |
|----|----|----|
| Hulu | Modul donasi (Proyek 1) | Data pemasukan donasi (impor atau antarmuka, **Q-03**) |
| Hulu | Pendataan dan Verifikasi Penerima Manfaat (Proyek 8) | Rekap jumlah penerima tanpa identitas (sesuai SRS Proyek 8); batas dengan FR-PPTD-06 dibahas pada **Q-16** |
| Hulu | Penyaluran Bantuan dan Pemantauan Program (Proyek 9) | Data penyaluran dan program, bila dikelola di subsistem tersebut (**Q-16**) |
| Hilir | Publik dan donatur | Dashboard, laporan, riwayat transaksi, dan bukti publik |

## 1.4 Product functions (Fungsi Produk)

Subsistem dibagi menjadi dua belas modul fungsional (M1 sampai M12). M1
(autentikasi dan hak akses) dikerjakan kelompok lain dan hanya menjadi
ketergantungan; kebutuhan fungsional kelompok ini berada pada M2 sampai
M11, sedangkan M12 dipenuhi melalui FR lain. Fungsi tiap modul dirinci
lewat use case pada 3.2.1 dan daftar fungsi pada 3.2.4.

<figure>
<img
src="media/SRS_Pelaporan_Publik_dan_Transparansi_Dana_v1_3/media/image2.png"
style="width:5.6in;height:3.96506in" alt="Peta modul" />
<figcaption aria-hidden="true"><p>Peta modul</p></figcaption>
</figure>

| ID | Modul | Ringkasan fungsi | Use case | Kebutuhan |
|----|----|----|----|----|
| M1 | Autentikasi dan Hak Akses (dikerjakan kelompok lain) | Login, logout, akun, peran, dan hak akses; menjadi ketergantungan | UC-01 | Di luar lingkup (FR-PPTD-01 tidak dipakai) |
| M2 | Pengelolaan Pemasukan | Pencatatan dan pengelolaan data dana masuk | UC-02 | FR-PPTD-02 |
| M3 | Pengelolaan Pengeluaran | Pencatatan dan pengelolaan data dana keluar | UC-03 | FR-PPTD-03 |
| M4 | Pengelolaan Program | Data program, periode, target, dan status | UC-04 | FR-PPTD-04 |
| M5 | Penyaluran Dana | Pencatatan penyaluran dana ke program dan penerima manfaat | UC-05 | FR-PPTD-05 |
| M6 | Penerima Manfaat | Data penerima manfaat seminimal mungkin dan pengaturan tampilan publik | UC-06 | FR-PPTD-06 |
| M7 | Verifikasi Transaksi | Antrean dan keputusan verifikasi transaksi | UC-07 | FR-PPTD-07 |
| M8 | Pelaporan | Penyusunan, perhitungan saldo, tinjauan, persetujuan, publikasi, revisi, dan penarikan laporan | UC-08, UC-09 | FR-PPTD-08, FR-PPTD-09 |
| M9 | Portal dan Dashboard Publik | Dashboard, riwayat transaksi, bukti publik, serta pencarian dan filter laporan | UC-10, UC-11, UC-12 | FR-PPTD-10, FR-PPTD-11, FR-PPTD-12 |
| M10 | Pengaduan Publik **\[TENTATIF\]** | Pengiriman dan tanggapan pengaduan atau pertanyaan | UC-13 | FR-PPTD-13 |
| M11 | Audit Trail | Pencatatan dan penelusuran perubahan data | UC-14 | FR-PPTD-14 |
| M12 | Pengelolaan Bukti Transaksi | Unggah, validasi, penyimpanan terproteksi, dan penyamaran bukti | UC-02, UC-03, UC-05, UC-11 | FR-PPTD-02, FR-PPTD-03, FR-PPTD-05, FR-PPTD-11 |

## 1.5 User characteristics (Karakteristik Pengguna)

Disusun dari analisis pemangku kepentingan (5.6). Nama peran konkret dan
jumlah akun diisi setelah wawancara; seluruh baris berstatus
**\[USULAN\]**.

| Peran | Tugas | Data yang boleh dibuka | Keahlian teknis |
|----|----|----|----|
| Administrator sistem | Mengelola konfigurasi, memublikasikan laporan secara teknis, dan melihat audit trail; akun dan peran dikelola modul autentikasi | Konfigurasi dan log audit | Menengah sampai tinggi |
| Staf keuangan | Mencatat pemasukan dan pengeluaran; menyusun laporan | Pemasukan, pengeluaran, laporan | Menengah |
| Staf program | Mengelola program, penyaluran, penerima manfaat, dan tanggapan pengaduan | Program, penyaluran, penerima manfaat, pengaduan | Menengah |
| Verifikator | Memeriksa transaksi dan bukti; meninjau draf laporan | Transaksi, bukti, dan draf laporan | Menengah |
| Pihak berwenang | Menyetujui laporan untuk dipublikasikan | Draf laporan untuk persetujuan | Dasar sampai menengah |
| Auditor atau pengawas eksternal (bila ada, **Q-04**) | Menelusuri perubahan data | Log audit (baca saja) | Menengah |
| Publik dan donatur | Membaca laporan, tanpa login; mengirim pertanyaan (tentatif) | Laporan terpublikasi dan dashboard tanpa data pribadi | Dasar |

## 1.6 Limitations (Batasan)

- Sistem tidak memproses pembayaran dan tidak menghitung zakat.
- Sistem tidak menggantikan akuntansi lengkap (jurnal dan neraca).
- Data pribadi penerima manfaat dilindungi menurut Undang-Undang Nomor
  27 Tahun 2022 dan tidak ditampilkan kepada publik tanpa dasar dan
  otorisasi (BR-04).
- Selama kebijakan privasi dan prosedur pelindungan data pribadi belum
  ditetapkan (**Q-10**), pengembangan dan pengujian memakai data
  sintetis.
- Kebijakan organisasi (tingkat persetujuan, batas nominal, kebijakan
  privasi) mengikuti hasil konfirmasi pemangku kepentingan; kebutuhan
  terkaitnya berstatus **\[DUGAAN\]**.
- Angka target pada kebutuhan fungsional dan nonfungsional adalah usulan
  awal tim (**AS-07**).

## 1.7 Assumptions and dependencies (Asumsi dan Ketergantungan)

| ID | Asumsi atau ketergantungan | Pemilik | Tindakan bila tidak terpenuhi |
|----|----|----|----|
| AS-01 | Fitur pengaduan atau pertanyaan publik dimasukkan sebagai fitur tentatif | Penyusun, dosen pembimbing | FR-PPTD-13, UC-13, dan M10 dikeluarkan dari lingkup (kandidat CR-01) |
| AS-02 | Latar belakang masalah disusun dari topik proyek, bukan dari hasil wawancara | Penyusun | Bagian 1.1 dan 1.2 direvisi setelah wawancara |
| AS-03 | Sistem berbasis web | Penyusun | IF-05, IF-06, dan NFR-S7 ditinjau ulang |
| AS-04 | Antarmuka berbahasa Indonesia | Penyusun | IF-01 dan NFR-U1 ditinjau ulang |
| AS-05 | Penilaian kepentingan dan pengaruh pemangku kepentingan adalah estimasi awal tim | Penyusun | Bagian 5.6 direvisi setelah validasi |
| AS-06 | Pembagian RACI adalah usulan awal | Penyusun | Bagian 5.6.3 direvisi setelah validasi |
| AS-07 | Angka target (ukuran berkas, waktu respons, ketersediaan, panjang teks) adalah usulan awal | Penyusun, dosen pembimbing | Angka disesuaikan dan disetujui secara tertulis |
| AS-08 | Laporan final berjenis sama tidak boleh memiliki periode yang tumpang tindih untuk lingkup yang sama | Penyusun | Aturan validasi FR-PPTD-08 diubah |
| AS-09 | Sistem dihosting pada server atau layanan hosting yang ditentukan pada tahap perancangan; tidak ada perangkat keras khusus pada sisi pengguna | Penyusun | IF-04 direvisi |
| AS-10 | Subsistem dikembangkan sebagai bagian aplikasi pengelolaan donasi; pemetaan proyek pada 1.3.2 mengikuti SRS Proyek 8 dan kontrak pertukaran data antarsubsistem belum ditetapkan | Penyusun, tim subsistem lain | Bagian 1.3.2 dan IF-07 ditinjau ulang; impor pemasukan (F-02.5) ditahan |
| AS-11 | Login, sesi, akun, dan peran disediakan modul autentikasi yang dikerjakan kelompok lain; subsistem ini hanya memakai sesi dan peran yang dihasilkannya (administrator sistem, staf keuangan, staf program, verifikator, pihak berwenang) | Penyusun, tim modul autentikasi | Bila peran atau mekanisme sesi berbeda, bagian 1.5, 3.1.1, dan RACI (5.6.3) disesuaikan |

## 1.8 Apportioning of requirements (Prioritas Kebutuhan)

Prioritas memakai MoSCoW dan merupakan usulan awal tim yang perlu
disepakati.

| Prioritas | Kebutuhan |
|----|----|
| Must | FR Umum 3 dan 4; FR-PPTD-02 sampai FR-PPTD-11 dan FR-PPTD-14; NFR-S1 sampai NFR-S7, NFR-S9, NFR-S10; BR-01 sampai BR-05 |
| Should | FR-PPTD-12; NFR-P1, NFR-P2, NFR-U1, NFR-U2, NFR-S8; BR-06, BR-07 |
| Could | FR-PPTD-13 (tentatif, kandidat CR-01) |
| Won’t (semester ini) | Pembayaran dan pengumpulan donasi; penghitungan zakat; akuntansi lengkap (jurnal, neraca) |

**Kebutuhan yang mengubah lingkup.** Kebutuhan yang menambah atau
mengubah lingkup (fitur tentatif, integrasi, notifikasi tambahan) tidak
dimasukkan ke SRS sebagai kebutuhan wajib; dicatat sebagai kandidat
*change request* di 5.4.

# 2. References (Referensi)

| No. | Rujukan | Keterangan |
|----|----|----|
| 1 | ISO/IEC/IEEE 29148:2018, *Systems and software engineering, Life cycle processes, Requirements engineering* | Kerangka isi SRS (pemetaan di 5.5) |
| 2 | Undang-Undang Nomor 27 Tahun 2022 tentang Pelindungan Data Pribadi | Kepatuhan 3.7 |
| 3 | SRS Pendataan dan Verifikasi Penerima Manfaat (Proyek 8), versi 1.0, Kelompok 7 | Acuan struktur dokumen dan pemetaan proyek (1.3.2) |
| 4 | Dokumen proyek aplikasi pengelolaan donasi (induk) | **Belum tersedia** |
| 5 | Catatan perkuliahan dan arahan dosen pembimbing | **Belum dilampirkan** |
| 6 | Proses bisnis usulan (1.3.1) | **Draf**; belum divalidasi pemilik proses (**Q-05**) |
| 7 | *Stakeholder register* (5.6.1) | **Draf**; estimasi awal tim (**AS-05**) |

# 3. Specific requirements (Persyaratan Spesifik)

Kolom **Status** menunjukkan asal butir: **USULAN** (usulan tim),
**DUGAAN** (berdasarkan topik proyek, belum dikonfirmasi), atau
**MENUNGGU DATA** (menunggu keputusan pihak lain).

## 3.1 External interfaces (Antarmuka Eksternal)

### 3.1.1 Antarmuka pengguna

Aplikasi web responsif berbahasa Indonesia dengan dua area: area publik
tanpa login dan area internal dengan login. Mockup tersedia untuk tiga
layar (FR-PPTD-02, FR-PPTD-07, dan FR-PPTD-10; lihat 3.1.1.1); layar
lainnya mengikuti FR umum dan dirancang pada tahap perancangan
antarmuka. Kebutuhan antarmuka pengguna:

| ID | Kebutuhan antarmuka | Keterkaitan | Status |
|----|----|----|----|
| IF-01 | Sistem menyediakan dua area berbahasa Indonesia: area publik tanpa login (dashboard, laporan, riwayat transaksi, pencarian) dan area internal dengan login (pengelolaan data, verifikasi, laporan) | FR-PPTD-10, NFR-U1 | USULAN |
| IF-02 | Tampilan responsif dan dapat dipakai pada layar ponsel hingga desktop | NFR-S7 | USULAN |
| IF-03 | Area publik hanya memuat kontrol baca (lihat, cari, filter, unduh) dan tidak memuat kontrol tambah, ubah, atau hapus data | FR-PPTD-10, FR-PPTD-11, BR-04 | USULAN |

Layar utama per peran:

| Peran | Layar utama | Isi |
|----|----|----|
| Administrator sistem | Kelola akun dan peran, log audit | Akun, peran, riwayat perubahan data |
| Staf keuangan | Daftar pemasukan, daftar pengeluaran, penyusunan laporan | Transaksi dan draf laporan |
| Staf program | Daftar program, penyaluran, penerima manfaat, tanggapan pengaduan | Program, penyaluran, penerima, tiket |
| Verifikator | Antrean verifikasi, tinjauan draf laporan | Transaksi, bukti, dan draf laporan |
| Pihak berwenang | Antrean persetujuan laporan | Draf laporan dan tombol putusan |
| Auditor (bila ada) | Log audit | Riwayat perubahan data (baca saja) |
| Publik dan donatur | Dashboard, laporan, riwayat transaksi, pencarian, formulir pengaduan (tentatif) | Informasi terverifikasi tanpa data pribadi |

#### 3.1.1.1 Tema dan tampilan bersama **\[USULAN\]**

Mockup memakai kerangka tampilan yang sama pada area internal: menu
samping berisi menu sesuai peran, judul halaman dengan keterangan
singkat, kartu isi, dan kaki menu yang menampilkan akun yang sedang
masuk. Area publik memakai bilah atas dengan menu Dashboard, Laporan,
Riwayat Transaksi, dan Pengaduan (menu Pengaduan hanya tampil bila
FR-PPTD-13 masuk lingkup). Seluruh gambar adalah wireframe usulan dengan
data fiktif, belum divalidasi pemangku kepentingan. Warna, logo, dan
identitas visual final mengikuti tema bersama aplikasi terpadu
(**Q-18**).

Mockup yang tersedia pada versi ini:

| Mockup                    | FR         | Area     | Letak pada dokumen |
|---------------------------|------------|----------|--------------------|
| Formulir tambah pemasukan | FR-PPTD-02 | Internal | 3.2.2, Modul M2    |
| Antrean verifikasi        | FR-PPTD-07 | Internal | 3.2.2, Modul M7    |
| Dashboard publik          | FR-PPTD-10 | Publik   | 3.2.2, Modul M9    |

FR lain memakai pola FR umum (tabel dan formulir input, 3.2.2) dan
mockupnya dibuat pada tahap perancangan antarmuka.

#### 3.1.1.2 Informasi pada dashboard publik **\[USULAN\]**

1.  Total pemasukan, total pengeluaran, dan saldo berjalan pada periode
    terpilih.
2.  Daftar program beserta status, target, dana masuk, dan dana
    tersalurkan.
3.  Grafik tren pemasukan dan pengeluaran per periode.
4.  Ringkasan penyaluran per program dan kategori (tanpa data pribadi).
5.  Daftar laporan terpublikasi beserta tombol unduh.
6.  Riwayat transaksi terverifikasi dan bukti publik.
7.  Waktu pembaruan terakhir dan keterangan bahwa data bersumber dari
    transaksi terverifikasi.

#### 3.1.1.3 Daftar laporan yang dihasilkan **\[USULAN\]**

| Kode | Laporan | Pengguna | Visibilitas |
|----|----|----|----|
| LAP-01 | Laporan pemasukan per periode | Staf, publik | Publik setelah publikasi |
| LAP-02 | Laporan pengeluaran per periode | Staf, publik | Publik setelah publikasi |
| LAP-03 | Laporan saldo berjalan dan ringkasan dana | Staf, publik | Publik setelah publikasi |
| LAP-04 | Laporan per program (dana masuk, dana tersalurkan, sisa) | Staf, publik | Publik setelah publikasi |
| LAP-05 | Laporan penyaluran dana dan ringkasan penerima manfaat (disamarkan) | Staf, publik | Publik setelah publikasi |
| LAP-06 | Daftar transaksi menunggu dan hasil verifikasi | Verifikator | Internal |
| LAP-07 | Log audit perubahan data | Administrator, auditor | Internal |

Format keluaran (misalnya PDF dan CSV) mengikuti kesepakatan (**Q-13**).

### 3.1.2 Antarmuka perangkat keras

| ID | Kebutuhan antarmuka | Keterkaitan | Status |
|----|----|----|----|
| IF-04 | Tidak ada perangkat keras khusus pada sisi pengguna; sistem berjalan pada server atau layanan hosting yang spesifikasinya ditetapkan pada tahap perancangan (**AS-09**) | NFR-S8 | USULAN |

### 3.1.3 Antarmuka perangkat lunak (antarsubsistem)

Kontrak rinci pertukaran data (format, parameter, kode status)
ditetapkan pada tahap perancangan dan tidak disalin ke SRS. Kebutuhan
antarmuka:

| ID | Pihak | Arah | Kebutuhan antarmuka | Keterkaitan | Status |
|----|----|----|----|----|----|
| IF-05 | Peramban web | Dua arah | Sistem diakses melalui peramban modern versi terbaru (Chrome, Firefox, Edge, Safari) | NFR-S7 | USULAN |
| IF-06 | Basis data relasional | Dua arah | Sistem menyimpan data pada basis data relasional; produk dan versinya belum ditetapkan (**Q-14**) | NFR-S9 | MENUNGGU DATA |
| IF-07 | Modul donasi | Masuk | Sistem menerima data pemasukan dari modul donasi melalui impor berkas atau antarmuka layanan; mekanisme belum ditetapkan (**Q-03**) | FR-PPTD-02, UC-02 | MENUNGGU DATA |

### 3.1.4 Antarmuka komunikasi

| ID | Kebutuhan antarmuka | Keterkaitan | Status |
|----|----|----|----|
| IF-08 | Seluruh pertukaran data antara peramban dan server menggunakan HTTPS/TLS | NFR-S1 | USULAN |
| IF-09 | Laporan dapat diunduh dalam format yang disepakati, minimal PDF (**Q-13**) | FR-PPTD-09, FR-PPTD-12 | MENUNGGU DATA |
| IF-10 | Notifikasi kepada pengguna internal (misalnya transaksi ditolak) disampaikan pada aplikasi; notifikasi surel bersifat opsional (**Q-15**) | FR-PPTD-07 | MENUNGGU DATA |

## 3.2 Functions (Persyaratan Fungsional)

### 3.2.1 Model use case

<figure>
<img
src="media/SRS_Pelaporan_Publik_dan_Transparansi_Dana_v1_3/media/image3.png"
style="width:4.9in;height:6.56674in" alt="Use case diagram" />
<figcaption aria-hidden="true"><p>Use case diagram</p></figcaption>
</figure>

| ID | Use case | Aktor | FR | Task |
|----|----|----|----|----|
| UC-01 | Login dan kelola hak akses (modul autentikasi, di luar lingkup) | Semua pengguna internal, administrator | \- | Semua |
| UC-02 | Kelola data pemasukan | Staf keuangan; modul donasi (tentatif) | FR-PPTD-02 | T-01 |
| UC-03 | Kelola data pengeluaran | Staf keuangan | FR-PPTD-03 | T-02 |
| UC-04 | Kelola data program | Staf program | FR-PPTD-04 | T-03 |
| UC-05 | Kelola penyaluran dana | Staf program | FR-PPTD-05 | T-04 |
| UC-06 | Kelola data penerima manfaat | Staf program | FR-PPTD-06 | T-04 |
| UC-07 | Verifikasi transaksi | Verifikator | FR-PPTD-07 | T-05 |
| UC-08 | Susun laporan | Staf keuangan | FR-PPTD-08 | T-06 |
| UC-09 | Setujui dan publikasikan laporan | Verifikator, pihak berwenang, administrator | FR-PPTD-09 | T-07, T-08, T-09 |
| UC-10 | Lihat dashboard transparansi | Publik, donatur | FR-PPTD-10 | T-10 |
| UC-11 | Lihat riwayat dan bukti transaksi | Publik, donatur, staf | FR-PPTD-11 | T-10 |
| UC-12 | Cari dan filter laporan | Publik, donatur, staf | FR-PPTD-12 | T-10 |
| UC-13 | Kirim dan tanggapi pengaduan **\[TENTATIF\]** | Publik, staf program | FR-PPTD-13 | T-11 |
| UC-14 | Lihat jejak audit | Administrator, auditor | FR-PPTD-14 | Semua |

**Use case rinci** (alur utama, alternatif, kegagalan; seluruh alur
**\[USULAN\]** sampai divalidasi, **Q-05**).

**UC-01 Login dan kelola hak akses (dikerjakan modul autentikasi)**

- Catatan: UC-01 dikerjakan modul autentikasi oleh kelompok lain.
  Subsistem ini hanya memakai sesi dan peran yang dihasilkannya (AS-11).

**UC-02 Kelola data pemasukan**

- Prakondisi: pengguna login sebagai staf keuangan.
- Alur utama: (1) staf memilih tambah pemasukan; (2) mengisi data dan
  mengunggah bukti; (3) sistem memvalidasi; (4) sistem menyimpan
  berstatus Menunggu Verifikasi.
- Alur alternatif: validasi gagal, sistem menampilkan pesan kesalahan;
  ubah data terverifikasi, staf diarahkan ke mekanisme koreksi.
- Pascakondisi: pemasukan tersimpan dan tercatat di *audit trail*.

**UC-03 Kelola data pengeluaran**

- Prakondisi: staf keuangan sudah login.
- Alur utama: (1) staf memilih tambah pengeluaran; (2) mengisi data dan
  bukti; (3) sistem memvalidasi; (4) sistem menyimpan berstatus Menunggu
  Verifikasi.
- Alur alternatif: bukti tidak ada, penyimpanan ditolak.
- Pascakondisi: pengeluaran tersimpan.

**UC-04 Kelola data program**

- Prakondisi: staf program sudah login.
- Alur utama: (1) staf mengisi data program; (2) sistem memvalidasi nama
  unik dan periode; (3) staf menyimpan; (4) staf mengubah status bila
  diperlukan.
- Alur alternatif: program yang sudah memiliki transaksi tidak dapat
  dihapus, hanya dinonaktifkan.
- Pascakondisi: program tersimpan dan tampil di daftar.

**UC-05 Kelola penyaluran dana**

- Prakondisi: tersedia program aktif.
- Alur utama: (1) staf memilih program dan penerima manfaat
  (opsional); (2) mengisi nominal, tanggal, dan bukti; (3) sistem
  memvalidasi; (4) sistem menyimpan berstatus Menunggu Verifikasi.
- Alur alternatif: nominal melebihi saldo tersedia, penyaluran ditolak
  sesuai kebijakan (**Q-07**).
- Pascakondisi: penyaluran tercatat dan tertaut ke program.

**UC-06 Kelola data penerima manfaat**

- Prakondisi: staf program sudah login.
- Alur utama: (1) staf mengisi data minimum; (2) menetapkan atribut yang
  boleh tampil di publik; (3) menyimpan.
- Alur alternatif: data yang tidak diizinkan untuk publik tetap
  disamarkan.
- Pascakondisi: data tersimpan; tampilan publik disamarkan.

**UC-07 Verifikasi transaksi**

- Prakondisi: ada transaksi berstatus Menunggu Verifikasi.
- Alur utama: (1) verifikator membuka transaksi dan bukti; (2) memilih
  Terverifikasi; (3) sistem memperbarui status dan mencatat log.
- Alur alternatif: memilih Ditolak, alasan wajib diisi dan transaksi
  dikembalikan kepada pencatat. Pencatat sama dengan verifikator, sistem
  menolak verifikasi.
- Pascakondisi: status transaksi diperbarui.

**UC-08 Susun laporan**

- Prakondisi: ada transaksi berstatus Terverifikasi.
- Alur utama: (1) staf memilih jenis, periode, dan program; (2) sistem
  menghitung total dan saldo; (3) sistem membuat draf; (4) staf
  mengajukan draf ke tinjauan.
- Alur alternatif: tidak ada transaksi terverifikasi, draf tidak dapat
  diajukan. Periode tumpang tindih, sistem menolak.
- Pascakondisi: draf laporan berstatus Diajukan.

**UC-09 Setujui dan publikasikan laporan**

- Prakondisi: draf laporan berstatus Diajukan.
- Alur utama: (1) verifikator meninjau draf; (2) pihak berwenang
  menyetujui; (3) laporan dipublikasikan; (4) dashboard diperbarui.
- Alur alternatif: laporan ditolak, kembali ke status Draf dengan
  catatan. Penarikan laporan wajib disertai alasan.
- Pascakondisi: laporan tampil di publik.

**UC-10 Lihat dashboard transparansi**

- Prakondisi: ada laporan terpublikasi.
- Alur utama: (1) publik membuka dashboard; (2) sistem menampilkan
  ringkasan dan grafik; (3) publik memilih periode atau program.
- Alur alternatif: belum ada laporan, sistem menampilkan pesan
  informatif.
- Pascakondisi: ringkasan sesuai filter tampil.

**UC-11 Lihat riwayat dan bukti transaksi**

- Prakondisi: tersedia transaksi terverifikasi.
- Alur utama: (1) pengguna membuka riwayat; (2) memilih transaksi; (3)
  melihat bukti publik yang sudah disamarkan.
- Alur alternatif: bukti tidak boleh ditampilkan kepada publik, hanya
  keterangan transaksi yang tampil.
- Pascakondisi: riwayat dan bukti tampil.

**UC-12 Cari dan filter laporan**

- Prakondisi: tersedia laporan terpublikasi.
- Alur utama: (1) pengguna mengisi kata kunci dan filter; (2) sistem
  menampilkan hasil; (3) pengguna mengunduh laporan.
- Alur alternatif: hasil kosong, sistem menampilkan pesan informatif.
- Pascakondisi: daftar laporan sesuai kriteria tampil.

**UC-13 Kirim dan tanggapi pengaduan \[TENTATIF\]**

- Prakondisi: lingkup fitur disepakati (**Q-01**).
- Alur utama: (1) publik mengisi formulir; (2) sistem memberi nomor
  tiket; (3) staf menanggapi dan mengubah status.
- Alur alternatif: isi kosong atau melebihi batas karakter, pengiriman
  ditolak.
- Pascakondisi: tiket tercatat dan tertanggapi.

**UC-14 Lihat jejak audit**

- Prakondisi: pengguna login sebagai administrator atau auditor.
- Alur utama: (1) pengguna membuka log; (2) menyaring berdasarkan
  pengguna, objek, dan waktu; (3) melihat nilai lama dan nilai baru.
- Alur alternatif: tidak ada data, sistem menampilkan pesan informatif.
- Pascakondisi: log dapat ditelusuri tanpa dapat diubah.

### 3.2.2 Kebutuhan fungsional per modul

Status **\[USULAN\]** pada tiap kebutuhan berarti usulan tim yang belum
dikonfirmasi pemangku kepentingan; **\[TENTATIF\]** berarti baru
dikerjakan bila lingkup disepakati. Setiap FR dilengkapi atribut,
*acceptance criteria* (Given, When, Then), dan *test scenario* ringkas;
FR-PPTD-02, FR-PPTD-07, dan FR-PPTD-10 juga dilengkapi mockup beserta
elemen layarnya. *Test scenario* lengkap ada di 4.3. Angka pada aturan
validasi adalah usulan awal (**AS-07**).

### FR umum (dipakai bersama seluruh proyek)

Aplikasi pengelolaan donasi memuat FR umum yang dipakai bersama seluruh
proyek. Login dan beranda setelah login (FR Umum 1 dan 2) dikerjakan
modul autentikasi oleh kelompok lain, sehingga bagian ini hanya memuat
FR Umum 3 (tampilan tabel) dan FR Umum 4 (tampilan formulir input). FR
umum tidak memakai kode proyek. Spesifikasi dan mockup tampilan bersama
yang berlaku untuk seluruh proyek ada pada SRS Proyek 8 (bagian 3.2.2);
bagian ini merangkum penerapannya pada subsistem ini. Pemilik tampilan
bersama belum ditetapkan (AS-10, Q-18).

#### FR Umum 3: Tampilan tabel **\[USULAN\]**

| Atribut | Isi |
|----|----|
| Prioritas | Must |
| Aktor | Semua pengguna |
| Deskripsi | Tampilan standar untuk daftar data: pencarian, saring, tambah data, tabel, status, dan paginasi. |
| Penerapan | Daftar pemasukan, pengeluaran, program, penyaluran, penerima manfaat, antrean verifikasi, laporan, tiket pengaduan, dan log audit |

| Elemen | Jenis | Perilaku |
|----|----|----|
| Cari, Status, Periode | Kolom dan pilihan | Menyaring tabel |
| Tambah Data | Tombol | Membuka formulir; hanya untuk peran yang berhak |
| Tabel | Tabel | Kolom menyesuaikan modul; tampil “Tidak ada data.” bila kosong |
| Lihat, Ubah | Tautan | Hanya untuk peran yang berhak |
| Paginasi | Navigasi | Berpindah halaman data |

Pesan galat: “Tidak ada data.”

**Acceptance criteria**

- **Given** terdapat 48 data, **When** pengguna membuka tabel, **Then**
  sistem menampilkan enam data per halaman beserta jumlah total.
- **Given** filter tidak cocok dengan data, **When** pengguna menyaring,
  **Then** sistem menampilkan “Tidak ada data.”

#### FR Umum 4: Tampilan formulir input **\[USULAN\]**

| Atribut | Isi |
|----|----|
| Prioritas | Must |
| Aktor | Semua pengguna internal |
| Deskripsi | Tampilan standar untuk mengisi data: kolom wajib bertanda bintang, pesan galat di bawah kolom, tombol Simpan dan Batal. |
| Penerapan | Formulir pemasukan, pengeluaran, program, penyaluran, penerima manfaat, keputusan verifikasi, dan pengaduan |

| Elemen | Jenis | Perilaku |
|----|----|----|
| Kolom isian | Teks, pilihan, tanggal | Kolom wajib bertanda \*; pesan galat tampil di bawah kolom |
| Keterangan, Lampiran | Teks, berkas | Opsional |
| Simpan, Batal | Tombol | Simpan memeriksa kolom wajib; Batal kembali ke tabel |

Pesan galat: “Kolom wajib diisi.”

**Acceptance criteria**

- **Given** kolom wajib kosong, **When** pengguna menekan Simpan,
  **Then** sistem menolak dan menyebut kolom yang kurang.
- **Given** seluruh kolom valid, **When** pengguna menekan Simpan,
  **Then** sistem menyimpan data dan kembali ke tabel.

### Modul M1: Autentikasi dan hak akses (di luar lingkup)

Modul M1 (login, logout, akun, peran, dan hak akses) dikerjakan kelompok
lain dan tidak termasuk kebutuhan fungsional subsistem ini; nomor
FR-PPTD-01 sengaja tidak dipakai agar nomor FR tetap selaras dengan
repository. Subsistem ini hanya memakai sesi dan peran yang dihasilkan
modul tersebut (AS-11).

### Modul M2: Pengelolaan pemasukan

#### FR-PPTD-02 Pengelolaan data pemasukan **\[USULAN\]**

| Atribut | Isi |
|----|----|
| Prioritas | Must |
| Sumber | Topik proyek |
| Aktor | Staf keuangan |
| Deskripsi | Mencatat, melihat, mengubah, dan membatalkan data dana masuk |
| Input | Tanggal, sumber dana, nominal, kategori, keterangan, berkas bukti, program tujuan (opsional) |
| Proses | Validasi data, simpan dengan status Menunggu Verifikasi, catat pada *audit trail* |
| Output | Data pemasukan tersimpan dan tampil pada daftar pemasukan |
| Aturan validasi | Nominal lebih dari nol; tanggal tidak melebihi tanggal hari ini; bukti berformat PDF, JPG, atau PNG dengan ukuran maksimum 5 MB (**AS-07**); data berstatus Terverifikasi tidak dapat diubah langsung |
| Task proses, use case, modul | T-01; UC-02; M2, M12 |

**Acceptance criteria**

- **Given** staf keuangan sudah login, **When** staf menyimpan pemasukan
  bertanggal hari ini, sumber “Donasi daring (sintetis)”, nominal
  500.000, kategori “Umum”, dan bukti PDF berukuran 1 MB, **Then**
  sistem menyimpan data berstatus Menunggu Verifikasi dan menampilkannya
  pada daftar pemasukan.
- **Given** formulir berisi nominal 0 atau bukti berformat selain PDF,
  JPG, dan PNG, **When** staf menyimpan, **Then** sistem menolak dengan
  pesan yang menyebut kolom dan alasannya dan tidak menyimpan data.
- **Given** pemasukan berstatus Terverifikasi, **When** staf mengubah
  nominal secara langsung, **Then** sistem mengarahkan ke mekanisme
  koreksi dan mencatat koreksi pada *audit trail*.

**Mockup**

<figure>
<img
src="media/SRS_Pelaporan_Publik_dan_Transparansi_Dana_v1_3/media/image4.png"
style="width:5.83333in;height:3.73657in"
alt="Formulir tambah pemasukan (keadaan nominal tidak valid)" />
<figcaption aria-hidden="true"><p>Formulir tambah pemasukan (keadaan
nominal tidak valid)</p></figcaption>
</figure>

| Elemen | Jenis | Perilaku |
|----|----|----|
| Menu samping | Navigasi | Pemasukan, Pengeluaran, Program, Penyaluran dana, Penerima manfaat, Susun laporan; menyesuaikan peran |
| Tanggal | Tanggal | Wajib; tidak boleh setelah hari ini |
| Sumber dana | Kolom teks | Wajib |
| Nominal (Rp) | Kolom angka | Wajib; lebih dari nol; kolom ditandai dan pesan galat tampil di bawahnya |
| Kategori | Pilihan | Wajib; mengikuti daftar kategori |
| Program tujuan (opsional) | Pilihan | Opsional; “Tidak ada” bila tidak diisi |
| Keterangan | Kolom teks | Opsional |
| Unggah bukti | Pemilih berkas | PDF, JPG, atau PNG; maksimum 5 MB |
| Simpan, Batal | Tombol | Simpan memeriksa isian dan menyimpan dengan status Menunggu Verifikasi; Batal kembali ke daftar pemasukan |

Pesan galat: “Nominal harus lebih dari nol.”; “Tanggal tidak boleh
setelah hari ini.”; “Berkas harus PDF, JPG, atau PNG dan tidak lebih
dari 5 MB.”

Catatan mockup: akun contoh pada kaki menu (verifikator01) hanya
ilustrasi; pencatatan pemasukan dilakukan staf keuangan.

**Test Scenario ringkas** (TS-PPTD-02)

| Teknik | Skenario | Hasil diharapkan |
|----|----|----|
| Benar (Right) | Menyimpan pemasukan dengan data valid | Tersimpan berstatus Menunggu Verifikasi |
| Batas (Boundary) | Nominal 0 | Ditolak |
| Batas (Boundary) | Nominal 1 | Diterima |
| Batas (Boundary) | Tanggal besok | Ditolak |
| Batas (Boundary) | Berkas bukti 5 MB | Diterima |
| Batas (Boundary) | Berkas bukti 5,1 MB atau berformat DOCX | Ditolak |
| Kebalikan (Inverse) | Pemasukan disimpan, lalu detailnya dibuka | Data yang tampil sama dengan yang dimasukkan |
| Silang (Cross-check) | Jumlah baris pada daftar dibandingkan dengan jumlah data yang dicatat pada hari yang sama | Sama |

### Modul M3: Pengelolaan pengeluaran

#### FR-PPTD-03 Pengelolaan data pengeluaran **\[USULAN\]**

| Atribut | Isi |
|----|----|
| Prioritas | Must |
| Sumber | Topik proyek |
| Aktor | Staf keuangan |
| Deskripsi | Mencatat, melihat, mengubah, dan membatalkan data dana keluar (program maupun operasional) |
| Input | Tanggal, nominal, kategori, pihak penerima pembayaran, program terkait (opsional), keterangan, berkas bukti |
| Proses | Validasi data, simpan dengan status Menunggu Verifikasi, catat pada *audit trail* |
| Output | Data pengeluaran tersimpan dan tampil pada daftar pengeluaran |
| Aturan validasi | Nominal lebih dari nol; bukti wajib dilampirkan; program terkait harus berstatus aktif; aturan ubah data seperti FR-PPTD-02 |
| Task proses, use case, modul | T-02; UC-03; M3, M12 |

**Acceptance criteria**

- **Given** staf keuangan sudah login, **When** staf menyimpan
  pengeluaran bernominal 250.000, kategori “Operasional”, penerima
  pembayaran “CV Contoh (sintetis)”, dan bukti JPG, **Then** sistem
  menyimpan data berstatus Menunggu Verifikasi dan menampilkannya pada
  daftar pengeluaran.
- **Given** formulir pengeluaran tanpa berkas bukti, **When** staf
  menyimpan, **Then** sistem menolak dan tidak menyimpan data.
- **Given** program terkait berstatus Nonaktif, **When** staf memilih
  program tersebut, **Then** sistem menolak penyimpanan.

**Test Scenario ringkas** (TS-PPTD-03)

| Teknik | Skenario | Hasil diharapkan |
|----|----|----|
| Benar (Right) | Menyimpan pengeluaran dengan data valid | Tersimpan berstatus Menunggu Verifikasi |
| Benar (Right) | Menyimpan pengeluaran tanpa bukti | Ditolak |
| Batas (Boundary) | Nominal 0 | Ditolak |
| Batas (Boundary) | Nominal 1 | Diterima |
| Silang (Cross-check) | Program Nonaktif dipilih sebagai program terkait | Ditolak |
| Silang (Cross-check) | Jumlah baris pada daftar dibandingkan dengan jumlah data yang dicatat | Sama |

### Modul M4: Pengelolaan program

#### FR-PPTD-04 Pengelolaan data program **\[USULAN\]**

| Atribut | Isi |
|----|----|
| Prioritas | Must |
| Sumber | Topik proyek |
| Aktor | Staf program; pihak berwenang (persetujuan, apabila disyaratkan, **Q-06**) |
| Deskripsi | Mengelola program yang didanai beserta statusnya |
| Input | Nama program, deskripsi, periode, target dana, status |
| Proses | Validasi, simpan, ubah status (Aktif, Selesai, Nonaktif), catat pada *audit trail* |
| Output | Daftar dan detail program |
| Aturan validasi | Nama program unik; tanggal selesai tidak lebih awal dari tanggal mulai; program yang sudah memiliki transaksi tidak dapat dihapus, hanya dinonaktifkan |
| Task proses, use case, modul | T-03; UC-04; M4 |

**Acceptance criteria**

- **Given** staf program sudah login, **When** staf menyimpan program
  “Bantuan Pendidikan 2026 (sintetis)” dengan periode 1 Januari sampai
  31 Desember 2026 dan target dana 50.000.000, **Then** sistem menyimpan
  program dan menampilkannya pada daftar program.
- **Given** nama program yang sama sudah ada, **When** staf menyimpan
  program dengan nama tersebut, **Then** sistem menolak karena nama
  harus unik.
- **Given** program sudah memiliki transaksi, **When** staf menghapus
  program, **Then** sistem menolak penghapusan, hanya menyediakan
  pilihan menonaktifkan, dan mencatat perubahan status pada *audit
  trail*.

**Test Scenario ringkas** (TS-PPTD-04)

| Teknik | Skenario | Hasil diharapkan |
|----|----|----|
| Benar (Right) | Menyimpan program dengan data valid | Tersimpan dan tampil pada daftar |
| Batas (Boundary) | Tanggal selesai sama dengan tanggal mulai | Diterima |
| Batas (Boundary) | Tanggal selesai satu hari sebelum tanggal mulai | Ditolak |
| Benar (Right) | Menghapus program yang sudah memiliki transaksi | Ditolak; hanya dapat dinonaktifkan |
| Kebalikan (Inverse) | Program dinonaktifkan, lalu detailnya dibuka | Status tampil Nonaktif |

### Modul M5: Penyaluran dana

#### FR-PPTD-05 Pengelolaan data penyaluran dana **\[USULAN\]**

| Atribut | Isi |
|----|----|
| Prioritas | Must |
| Sumber | Topik proyek |
| Aktor | Staf program |
| Deskripsi | Mencatat penyaluran dana kepada program dan/atau penerima manfaat |
| Input | Program, penerima manfaat (opsional), tanggal, nominal, bentuk penyaluran, berkas bukti |
| Proses | Validasi, simpan sebagai transaksi pengeluaran berstatus Menunggu Verifikasi, tautkan ke program |
| Output | Data penyaluran tersimpan |
| Aturan validasi | Program wajib dipilih; nominal lebih dari nol; bukti wajib; nominal tidak melebihi saldo terverifikasi program atau dana yang tersedia (**Q-07**: kebijakan saldo minus) |
| Task proses, use case, modul | T-04; UC-05; M5, M12 |

**Acceptance criteria**

- **Given** program aktif dengan saldo terverifikasi 5.000.000, **When**
  staf program menyimpan penyaluran 1.000.000 beserta bukti, **Then**
  sistem menyimpan penyaluran yang terhubung ke program dan mencatatnya
  sebagai pengeluaran berstatus Menunggu Verifikasi.
- **Given** program dengan saldo terverifikasi 5.000.000, **When** staf
  menyimpan penyaluran 5.000.001, **Then** sistem menolak sesuai
  kebijakan saldo.
- **Given** formulir penyaluran tanpa program, **When** staf menyimpan,
  **Then** sistem menolak dengan pesan bahwa program wajib dipilih.

**Test Scenario ringkas** (TS-PPTD-05)

| Teknik | Skenario | Hasil diharapkan |
|----|----|----|
| Benar (Right) | Menyimpan penyaluran dengan data valid | Tersimpan dan terhubung ke program |
| Batas (Boundary) | Nominal sama dengan saldo tersedia | Diterima |
| Batas (Boundary) | Nominal melebihi saldo tersedia sebesar 1 | Ditolak sesuai kebijakan |
| Benar (Right) | Menyimpan tanpa bukti atau tanpa program | Ditolak |
| Silang (Cross-check) | Total tersalur per program dibandingkan dengan jumlah penyaluran terverifikasi pada program tersebut | Sama |

### Modul M6: Penerima manfaat

#### FR-PPTD-06 Pengelolaan data penerima manfaat (sesuai kebutuhan) **\[USULAN\]**

| Atribut | Isi |
|----|----|
| Prioritas | Must |
| Sumber | Topik proyek; batas dengan subsistem pendataan penerima pada **Q-16** |
| Aktor | Staf program |
| Deskripsi | Mengelola data penerima manfaat seminimal mungkin untuk keperluan pertanggungjawaban penyaluran |
| Input | Kode penerima, nama atau inisial, kategori, wilayah (tingkat umum), status persetujuan publikasi |
| Proses | Validasi, simpan, tetapkan atribut yang boleh dipublikasikan |
| Output | Daftar penerima manfaat (internal) dan versi disamarkan (publik) |
| Aturan validasi | Hanya data yang diperlukan yang dikumpulkan (prinsip minimisasi); data pribadi tampil publik hanya bila ada dasar dan otorisasi (BR-04); kebutuhan data konkret mengikuti hasil konfirmasi (**Q-08**) |
| Task proses, use case, modul | T-04; UC-06; M6 |

**Acceptance criteria**

- **Given** staf program menyimpan penerima kode “PM-001 (sintetis)”,
  inisial “S.A.”, kategori “Pendidikan”, tanpa persetujuan publikasi,
  **When** publik membuka tampilan publik penyaluran, **Then** tampilan
  tidak memuat inisial maupun wilayah rinci penerima tersebut.
- **Given** pengguna publik tanpa login, **When** pengguna mencoba
  membuka daftar internal penerima manfaat, **Then** sistem menolak
  akses.

**Test Scenario ringkas** (TS-PPTD-06)

| Teknik | Skenario | Hasil diharapkan |
|----|----|----|
| Benar (Right) | Menyimpan penerima dengan data minimum | Tersimpan pada daftar internal |
| Kebalikan (Inverse) | Penerima disimpan, lalu dicari pada daftar internal | Data yang tampil sama dengan yang dimasukkan |
| Silang (Cross-check) | Tampilan publik dibandingkan dengan data internal untuk penerima tanpa persetujuan publikasi | Tidak ada data pribadi yang tampil |
| Silang (Cross-check) | Pengguna publik mengakses daftar internal | Ditolak |

### Modul M7: Verifikasi transaksi

#### FR-PPTD-07 Verifikasi transaksi **\[USULAN\]**

| Atribut | Isi |
|----|----|
| Prioritas | Must |
| Sumber | Topik proyek |
| Aktor | Verifikator |
| Deskripsi | Memeriksa kebenaran dan kelengkapan transaksi sebelum masuk laporan final |
| Input | Pilihan transaksi, keputusan (Terverifikasi atau Ditolak), catatan atau alasan |
| Proses | Menampilkan data dan bukti, menyimpan keputusan, memperbarui status, mencatat pelaku dan waktu |
| Output | Status transaksi diperbarui; notifikasi kepada pencatat apabila ditolak |
| Aturan validasi | Alasan wajib diisi saat menolak; verifikator tidak dapat memverifikasi transaksi yang ia catat sendiri (BR-06, **Q-11**); status Terverifikasi hanya dapat dibatalkan melalui koreksi tercatat |
| Task proses, use case, modul | T-05; UC-07; M7 |

**Acceptance criteria**

- **Given** transaksi berstatus Menunggu Verifikasi yang dicatat staf
  keuangan, **When** verifikator memilih Terverifikasi, **Then** status
  menjadi Terverifikasi, pelaku dan waktu tercatat, dan transaksi
  tersedia untuk laporan.
- **Given** verifikator memilih Ditolak tanpa mengisi alasan, **When**
  verifikator menyimpan keputusan, **Then** sistem menolak dan status
  transaksi tetap Menunggu Verifikasi.
- **Given** transaksi yang dicatat oleh pengguna yang sama dengan
  verifikator, **When** pengguna tersebut mencoba memverifikasi,
  **Then** sistem menolak.

**Mockup**

<figure>
<img
src="media/SRS_Pelaporan_Publik_dan_Transparansi_Dana_v1_3/media/image5.png"
style="width:5.83333in;height:3.73657in" alt="Antrean verifikasi" />
<figcaption aria-hidden="true"><p>Antrean verifikasi</p></figcaption>
</figure>

| Elemen | Jenis | Perilaku |
|----|----|----|
| Menu samping | Navigasi | Antrean verifikasi, Tinjau draf laporan, Riwayat keputusan |
| Tabel antrean | Tabel | ID, tanggal, jenis, nominal, pencatat, dan status transaksi Menunggu Verifikasi (pemasukan, pengeluaran, penyaluran); memilih baris membuka panel keputusan |
| Pratinjau bukti | Panel | Menampilkan berkas bukti transaksi terpilih |
| Keputusan | Pilihan | Terverifikasi atau Ditolak |
| Alasan | Kolom teks | Wajib bila Ditolak |
| Pesan pemisahan tugas | Teks | Menyatakan pengguna tidak dapat memverifikasi transaksi yang ia catat sendiri (BR-06) |
| Simpan keputusan, Lewati | Tombol | Simpan keputusan mencatat keputusan, pelaku, dan waktu; Lewati kembali ke antrean tanpa mengubah status |

Pesan galat: “Alasan wajib diisi bila transaksi ditolak.”; “Anda tidak
dapat memverifikasi transaksi yang Anda catat sendiri.”

Catatan mockup: kolom Status pada tabel terpotong dan dirapikan pada
perancangan antarmuka. Menu Riwayat keputusan belum diuraikan pada
kebutuhan mana pun dan dibahas pada perancangan.

**Test Scenario ringkas** (TS-PPTD-07)

| Teknik | Skenario | Hasil diharapkan |
|----|----|----|
| Benar (Right) | Memverifikasi transaksi dengan keputusan Terverifikasi | Status Terverifikasi; log tercatat |
| Benar (Right) | Menolak transaksi tanpa alasan | Ditolak; status tidak berubah |
| Kebalikan (Inverse) | Transaksi ditolak, diperbaiki pencatat, lalu diajukan lagi | Status kembali Menunggu Verifikasi |
| Silang (Cross-check) | Pencatat dan verifikator adalah pengguna yang sama | Verifikasi ditolak |
| Silang (Cross-check) | Jumlah transaksi menunggu, terverifikasi, dan ditolak dibandingkan dengan seluruh transaksi | Sama |

### Modul M8: Pelaporan

#### FR-PPTD-08 Penyusunan laporan **\[USULAN\]**

| Atribut | Isi |
|----|----|
| Prioritas | Must |
| Sumber | Topik proyek |
| Aktor | Staf keuangan |
| Deskripsi | Menyusun draf laporan per periode dan/atau per program, lalu mengajukannya untuk tinjauan |
| Input | Jenis laporan, periode, program (opsional), catatan |
| Proses | Mengambil transaksi Terverifikasi pada periode, menghitung total masuk, total keluar, dan saldo (BR-03), membentuk draf, mengajukan draf |
| Output | Draf laporan berstatus Draf; berstatus Diajukan setelah diajukan untuk tinjauan |
| Aturan validasi | Tanggal akhir tidak lebih awal dari tanggal awal; periode tidak boleh tumpang tindih dengan laporan final berjenis sama untuk lingkup yang sama (**AS-08**); draf kosong tidak dapat diajukan |
| Task proses, use case, modul | T-06; UC-08; M8 |

**Acceptance criteria**

- **Given** periode Oktober 2026 memiliki transaksi terverifikasi berupa
  pemasukan 1.000.000 dan 500.000 serta pengeluaran 400.000, **When**
  staf keuangan menyusun laporan periode tersebut, **Then** draf
  menampilkan total masuk 1.500.000, total keluar 400.000, dan saldo
  1.100.000.
- **Given** periode yang sama memiliki transaksi berstatus Menunggu
  Verifikasi, **When** draf disusun, **Then** transaksi tersebut tidak
  ikut terhitung.
- **Given** tanggal awal 31 Oktober 2026 dan tanggal akhir 1 Oktober
  2026, **When** staf menyusun laporan, **Then** sistem menolak.
- **Given** draf tidak memuat transaksi, **When** staf mengajukan draf,
  **Then** sistem menolak.

**Test Scenario ringkas** (TS-PPTD-08)

| Teknik | Skenario | Hasil diharapkan |
|----|----|----|
| Benar (Right) | Menyusun laporan satu periode | Total masuk, total keluar, dan saldo sesuai |
| Silang (Cross-check) | Total pada draf dibandingkan dengan hitung manual dari transaksi terverifikasi | Sama |
| Silang (Cross-check) | Transaksi Menunggu Verifikasi pada periode yang sama | Tidak terhitung |
| Batas (Boundary) | Tanggal akhir sama dengan tanggal awal | Diterima |
| Batas (Boundary) | Tanggal akhir satu hari sebelum tanggal awal | Ditolak |
| Benar (Right) | Mengajukan draf kosong | Ditolak |

#### FR-PPTD-09 Verifikasi dan publikasi laporan **\[USULAN\]**

| Atribut | Isi |
|----|----|
| Prioritas | Must |
| Sumber | Topik proyek |
| Aktor | Verifikator, pihak berwenang, administrator sistem |
| Deskripsi | Meninjau, menyetujui, dan memublikasikan laporan, serta menarik laporan bila diperlukan |
| Input | Draf laporan, keputusan (Setuju atau Tolak), catatan |
| Proses | Peninjauan oleh verifikator; persetujuan pihak berwenang; publikasi; penarikan (*unpublish*) dengan alasan; revisi sebagai versi baru |
| Output | Laporan berstatus Disetujui, Dipublikasikan, atau Ditarik; versi laporan tersimpan |
| Aturan validasi | Laporan hanya dapat dipublikasikan setelah disetujui pihak berwenang (BR-02); penolakan wajib beralasan; laporan terpublikasi tidak dapat diubah, hanya direvisi sebagai versi baru (BR-07, **Q-12**) |
| Task proses, use case, modul | T-07, T-08, T-09; UC-09; M8 |

**Acceptance criteria**

- **Given** laporan berstatus Diajukan yang belum disetujui, **When**
  publik membuka dashboard, **Then** laporan tidak tampil.
- **Given** laporan yang sudah disetujui pihak berwenang, **When**
  laporan dipublikasikan, **Then** laporan tampil di dashboard dalam
  waktu maksimal 1 menit (**AS-07**).
- **Given** pihak berwenang menolak draf tanpa alasan, **When**
  keputusan disimpan, **Then** sistem menolak dan draf tetap berstatus
  Diajukan.
- **Given** laporan terpublikasi, **When** pihak berwenang menarik
  laporan dengan alasan, **Then** laporan tidak lagi tampil di publik
  dan penarikan tercatat; revisi dibuat sebagai versi baru dan versi
  lama diarsipkan.

**Test Scenario ringkas** (TS-PPTD-09)

| Teknik | Skenario | Hasil diharapkan |
|----|----|----|
| Benar (Right) | Menyetujui dan memublikasikan laporan | Laporan Dipublikasikan dan tampil di dashboard |
| Benar (Right) | Membuka dashboard saat laporan belum disetujui | Laporan tidak tampil |
| Batas (Boundary) | Waktu tampil setelah publikasi | Tidak lebih dari 60 detik |
| Benar (Right) | Menolak draf tanpa alasan | Ditolak |
| Kebalikan (Inverse) | Laporan ditarik dengan alasan | Tidak tampil di publik; penarikan tercatat |
| Silang (Cross-check) | Laporan direvisi setelah terpublikasi | Versi baru terbentuk; versi lama diarsipkan |

### Modul M9: Portal dan dashboard publik

#### FR-PPTD-10 Dashboard transparansi dana **\[USULAN\]**

| Atribut | Isi |
|----|----|
| Prioritas | Must |
| Sumber | Topik proyek |
| Aktor | Publik, donatur |
| Deskripsi | Halaman publik berisi ringkasan dana berdasarkan data laporan yang telah dipublikasikan |
| Input | Pilihan periode atau program (opsional) |
| Proses | Mengambil ringkasan dari laporan terpublikasi dan menampilkan total, saldo, dan grafik |
| Output | Total pemasukan, total pengeluaran, saldo, daftar program, grafik tren, waktu pembaruan terakhir |
| Aturan validasi | Hanya data terverifikasi dan terpublikasi yang tampil; tanpa data pribadi |
| Task proses, use case, modul | T-10; UC-10; M9 |

**Acceptance criteria**

- **Given** terdapat laporan terpublikasi, **When** pengguna membuka
  dashboard tanpa login, **Then** sistem menampilkan total pemasukan,
  total pengeluaran, saldo, daftar program, grafik tren, dan waktu
  pembaruan terakhir.
- **Given** angka pada laporan terpublikasi, **When** pengguna membuka
  dashboard untuk periode yang sama, **Then** angka dashboard sama
  dengan angka laporan.
- **Given** belum ada laporan terpublikasi pada periode terpilih,
  **When** pengguna memilih periode tersebut, **Then** sistem
  menampilkan pesan informatif.

**Mockup**

<figure>
<img
src="media/SRS_Pelaporan_Publik_dan_Transparansi_Dana_v1_3/media/image6.png"
style="width:5.83333in;height:3.73657in" alt="Dashboard publik" />
<figcaption aria-hidden="true"><p>Dashboard publik</p></figcaption>
</figure>

| Elemen | Jenis | Perilaku |
|----|----|----|
| Bilah atas | Navigasi | Dashboard, Laporan, Riwayat Transaksi, Pengaduan (Pengaduan hanya bila FR-PPTD-13 masuk lingkup) |
| Periode, Program | Pilihan | Menyaring seluruh ringkasan pada halaman |
| Kartu ringkasan | Kartu angka | Total pemasukan, total pengeluaran, dan saldo berjalan; dihitung dari transaksi terverifikasi pada laporan terpublikasi (BR-03) |
| Grafik tren | Grafik batang | Pemasukan dan pengeluaran per bulan pada periode terpilih |
| Laporan terpublikasi | Daftar | Laporan yang sudah disetujui; tautan Unduh PDF |
| Program | Tabel | Nama program, status, dana masuk, dan dana tersalurkan |
| Keterangan pembaruan | Teks | Waktu pembaruan terakhir dan penegasan bahwa data fiktif (hanya pada mockup) |

Pesan galat: “Belum ada laporan terpublikasi pada periode yang dipilih.”

Catatan mockup: halaman tidak memuat kontrol tambah, ubah, atau hapus
(IF-03); ringkasan penyaluran per kategori dan riwayat transaksi
(3.1.1.2) tersedia melalui menu Laporan dan Riwayat Transaksi.

**Test Scenario ringkas** (TS-PPTD-10)

| Teknik | Skenario | Hasil diharapkan |
|----|----|----|
| Benar (Right) | Membuka dashboard tanpa login | Dashboard tampil |
| Silang (Cross-check) | Angka dashboard dibandingkan dengan laporan terpublikasi | Sama |
| Benar (Right) | Memilih periode atau program tertentu | Ringkasan menyesuaikan pilihan |
| Batas (Boundary) | Memilih periode tanpa laporan terpublikasi | Pesan informatif |

#### FR-PPTD-11 Riwayat transaksi dan bukti transaksi **\[USULAN\]**

| Atribut | Isi |
|----|----|
| Prioritas | Must |
| Sumber | Topik proyek |
| Aktor | Publik; staf internal (tampilan lengkap sesuai peran) |
| Deskripsi | Menampilkan daftar transaksi terverifikasi beserta bukti yang boleh dilihat publik |
| Input | Pilihan transaksi, filter periode atau program |
| Proses | Mengambil transaksi terverifikasi, menerapkan penyamaran data sensitif pada bukti publik |
| Output | Daftar riwayat; bukti (setelah penyamaran) dapat dilihat atau diunduh |
| Aturan validasi | Bukti publik tidak memuat data pribadi (nomor rekening, identitas) tanpa otorisasi; kebijakan tampilan bukti mengikuti **Q-09** |
| Task proses, use case, modul | T-10; UC-11; M9, M12 |

**Acceptance criteria**

- **Given** terdapat transaksi Menunggu Verifikasi dan Terverifikasi,
  **When** publik membuka riwayat transaksi, **Then** hanya transaksi
  Terverifikasi yang tampil.
- **Given** bukti transfer yang memuat nomor rekening “1234567890
  (sintetis)”, **When** publik membuka bukti, **Then** nomor rekening
  dan identitas pada bukti tersamarkan.
- **Given** bukti yang tidak boleh ditampilkan kepada publik, **When**
  publik membuka transaksi tersebut, **Then** hanya keterangan transaksi
  yang tampil.
- **Given** staf internal yang berhak, **When** staf membuka riwayat
  transaksi, **Then** riwayat perubahan transaksi tampil.

**Test Scenario ringkas** (TS-PPTD-11)

| Teknik | Skenario | Hasil diharapkan |
|----|----|----|
| Benar (Right) | Publik membuka riwayat transaksi | Hanya transaksi terverifikasi tampil |
| Benar (Right) | Publik membuka bukti yang memuat nomor rekening | Nomor rekening tersamarkan |
| Silang (Cross-check) | Bukti publik diperiksa untuk data pribadi | Tidak ada data sensitif |
| Benar (Right) | Staf internal membuka riwayat perubahan | Riwayat perubahan tampil |

#### FR-PPTD-12 Pencarian dan filter laporan **\[USULAN\]**

| Atribut | Isi |
|----|----|
| Prioritas | Should |
| Sumber | Topik proyek |
| Aktor | Publik, staf internal |
| Deskripsi | Mencari dan menyaring laporan berdasarkan periode, program, dan jenis |
| Input | Kata kunci, rentang periode, program, jenis laporan |
| Proses | Menyaring laporan terpublikasi (publik) atau semua status (internal) |
| Output | Daftar laporan sesuai kriteria dan tombol unduh |
| Aturan validasi | Rentang tanggal valid; hasil kosong menampilkan pesan informatif |
| Task proses, use case, modul | T-10; UC-12; M9 |

**Acceptance criteria**

- **Given** terdapat laporan terpublikasi untuk beberapa periode dan
  program, **When** pengguna mengisi filter periode dan program,
  **Then** hasil hanya memuat laporan yang sesuai seluruh filter.
- **Given** laporan berstatus Draf, **When** publik mencari laporan
  tersebut, **Then** laporan tidak ditemukan.
- **Given** filter yang tidak cocok dengan laporan mana pun, **When**
  pengguna mencari, **Then** sistem menampilkan pesan informatif.

**Test Scenario ringkas** (TS-PPTD-12)

| Teknik | Skenario | Hasil diharapkan |
|----|----|----|
| Benar (Right) | Filter periode dan program | Hanya laporan yang sesuai tampil |
| Benar (Right) | Publik mencari laporan yang belum dipublikasikan | Tidak ditemukan |
| Batas (Boundary) | Tanggal akhir sebelum tanggal awal | Ditolak dengan pesan kesalahan |
| Batas (Boundary) | Filter tanpa hasil | Pesan informatif |

### Modul M10: Pengaduan publik \[TENTATIF\]

#### FR-PPTD-13 Pengaduan atau pertanyaan publik **\[TENTATIF\]**

| Atribut | Isi |
|----|----|
| Prioritas | Could |
| Sumber | Usulan tim (**AS-01**) |
| Aktor | Publik, staf program (penanggap), pihak berwenang (eskalasi) |
| Deskripsi | Publik mengirim pertanyaan atau pengaduan terkait laporan; staf menanggapi |
| Input | Nama (opsional), surel atau kontak (opsional), isi pesan, tautan laporan terkait (opsional) |
| Proses | Validasi, simpan dengan nomor tiket, penugasan, tanggapan, perubahan status |
| Output | Nomor tiket dan status tanggapan |
| Aturan validasi | Isi pesan wajib dan maksimum 1.000 karakter (**AS-07**); perlindungan dari pengiriman otomatis (CAPTCHA atau pembatasan frekuensi) |
| Task proses, use case, modul | T-11; UC-13; M10 |

**Acceptance criteria**

- **Given** fitur pengaduan disepakati dan aktif, **When** publik
  mengirim pesan berisi 200 karakter tanpa mengisi nama, **Then** sistem
  menyimpan pesan dan menampilkan nomor tiket.
- **Given** isi pesan kosong atau lebih dari 1.000 karakter, **When**
  publik mengirim, **Then** sistem menolak.
- **Given** tiket pengaduan yang sudah terbit, **When** staf program
  menanggapi dan memperbarui status, **Then** status dan tanggapan
  tersimpan dan dapat dilihat pengirim melalui nomor tiket.

Fitur ini diimplementasikan hanya bila lingkup disepakati (**Q-01**).

**Test Scenario ringkas** (TS-PPTD-13)

| Teknik | Skenario | Hasil diharapkan |
|----|----|----|
| Benar (Right) | Mengirim pengaduan valid | Nomor tiket terbit |
| Batas (Boundary) | Isi pesan 0 karakter | Ditolak |
| Batas (Boundary) | Isi pesan 1.000 karakter | Diterima |
| Batas (Boundary) | Isi pesan 1.001 karakter | Ditolak |
| Benar (Right) | Staf memperbarui status tiket | Status dan tanggapan tersimpan |

### Modul M11: Audit trail

#### FR-PPTD-14 Jejak audit perubahan data **\[USULAN\]**

| Atribut | Isi |
|----|----|
| Prioritas | Must |
| Sumber | Topik proyek |
| Aktor | Sistem (otomatis); administrator sistem dan auditor (melihat) |
| Deskripsi | Mencatat setiap perubahan data penting agar dapat ditelusuri (BR-05) |
| Input | Peristiwa perubahan (tambah, ubah, hapus, verifikasi, persetujuan, publikasi) |
| Proses | Menyimpan pelaku, waktu, objek, nilai lama, nilai baru, alasan |
| Output | Daftar log yang dapat dicari dan disaring |
| Aturan validasi | Log tidak dapat diubah atau dihapus oleh pengguna aplikasi |
| Task proses, use case, modul | Semua; UC-14; M11 |

**Acceptance criteria**

- **Given** staf keuangan mengubah nominal pemasukan dari 500.000
  menjadi 600.000 melalui koreksi beralasan, **When** administrator
  membuka log, **Then** log memuat pelaku, waktu, objek, nilai lama
  500.000, nilai baru 600.000, dan alasan.
- **Given** perubahan pada pemasukan, pengeluaran, program, penyaluran,
  dan laporan, **When** administrator menyaring log berdasarkan objek,
  **Then** setiap perubahan tersebut menghasilkan satu atau lebih entri
  log lengkap.
- **Given** pengguna aplikasi mencoba mengubah atau menghapus entri log,
  **When** pengguna menyimpan perubahan, **Then** sistem menolak.

**Test Scenario ringkas** (TS-PPTD-14)

| Teknik | Skenario | Hasil diharapkan |
|----|----|----|
| Benar (Right) | Mengubah data pemasukan, lalu membuka log | Entri log lengkap (pelaku, waktu, nilai lama dan baru) |
| Silang (Cross-check) | Perubahan pada tiap objek (pemasukan, pengeluaran, program, penyaluran, laporan) | Setiap perubahan tercatat |
| Benar (Right) | Pengguna aplikasi mengubah atau menghapus entri log | Ditolak |
| Kebalikan (Inverse) | Menyaring log berdasarkan pengguna, objek, dan waktu | Hanya entri yang sesuai tampil |

### Modul M12: Pengelolaan bukti transaksi

Modul M12 tidak memiliki FR tersendiri. Fungsinya (unggah dan validasi
tipe serta ukuran berkas, penyimpanan terproteksi, dan penyamaran data
sensitif pada bukti publik) dipenuhi melalui FR-PPTD-02, FR-PPTD-03,
FR-PPTD-05, dan FR-PPTD-11 (lihat fungsi F-12.1 sampai F-12.3 pada
3.2.4).

### 3.2.3 Aturan bisnis

Aturan bisnis BR-01 sampai BR-05 berasal dari ketentuan proyek; BR-06
dan BR-07 adalah usulan tim. Rincian kebijakan lainnya menunggu
konfirmasi pemangku kepentingan.

| ID | Aturan bisnis | Keterkaitan | Status |
|----|----|----|----|
| BR-01 | Hanya transaksi yang sudah diverifikasi yang dapat dimasukkan ke laporan final. | FR-PPTD-07, FR-PPTD-08 | Topik proyek |
| BR-02 | Laporan harus melalui persetujuan pihak berwenang sebelum dipublikasikan. | FR-PPTD-09 | Topik proyek |
| BR-03 | Saldo dihitung dari total dana masuk dikurangi total dana keluar sesuai ruang lingkup dan periode yang ditentukan. | FR-PPTD-08, FR-PPTD-10 | Topik proyek |
| BR-04 | Data pribadi penerima manfaat tidak boleh ditampilkan kepada publik tanpa dasar dan otorisasi yang sesuai. | FR-PPTD-06, FR-PPTD-11, NFR-S5 | Topik proyek |
| BR-05 | Setiap perubahan data penting harus dapat ditelusuri. | FR-PPTD-14 | Topik proyek |
| BR-06 | Verifikator tidak boleh memverifikasi transaksi yang ia catat sendiri (pemisahan tugas); perlu konfirmasi (**Q-11**). | FR-PPTD-07 | USULAN |
| BR-07 | Laporan yang telah dipublikasikan tidak diubah; koreksi dilakukan melalui revisi dengan nomor versi baru; perlu konfirmasi (**Q-12**). | FR-PPTD-09 | USULAN |

### 3.2.4 Daftar fungsi

Daftar fungsi menjabarkan setiap modul menjadi fungsi yang dapat
dirancang dan diuji. Daftar modul (1.4) dan daftar fungsi bukan klausul
wajib ISO/IEC/IEEE 29148; keduanya ditambahkan untuk menjembatani SRS ke
perancangan sistem.

| Modul | Fungsi | FR |
|----|----|----|
| M1 Autentikasi dan hak akses (kelompok lain) | **F-01.1** Login pengguna; **F-01.2** Logout dan pengakhiran sesi otomatis; **F-01.3** Penguncian akun setelah percobaan gagal berulang; **F-01.4** Kelola akun pengguna; **F-01.5** Tetapkan peran dan hak akses | \- |
| M2 Pengelolaan pemasukan | **F-02.1** Tambah data pemasukan; **F-02.2** Lihat daftar dan detail pemasukan; **F-02.3** Ubah data pemasukan (sesuai status); **F-02.4** Batalkan data pemasukan; **F-02.5** Impor pemasukan dari modul donasi (tentatif, **Q-03**) | FR-PPTD-02 |
| M3 Pengelolaan pengeluaran | **F-03.1** Tambah data pengeluaran; **F-03.2** Lihat daftar dan detail pengeluaran; **F-03.3** Ubah data pengeluaran (sesuai status); **F-03.4** Batalkan data pengeluaran | FR-PPTD-03 |
| M4 Pengelolaan program | **F-04.1** Tambah program; **F-04.2** Ubah data program; **F-04.3** Ubah status program (Aktif, Selesai, Nonaktif); **F-04.4** Lihat daftar dan detail program | FR-PPTD-04 |
| M5 Penyaluran dana | **F-05.1** Catat penyaluran dana; **F-05.2** Periksa batas dana tersedia pada program; **F-05.3** Lihat riwayat penyaluran | FR-PPTD-05 |
| M6 Penerima manfaat | **F-06.1** Tambah dan ubah data penerima manfaat; **F-06.2** Tetapkan atribut yang boleh tampil di publik; **F-06.3** Samarkan data penerima untuk tampilan publik | FR-PPTD-06 |
| M7 Verifikasi transaksi | **F-07.1** Tampilkan antrean transaksi Menunggu Verifikasi; **F-07.2** Periksa data dan bukti transaksi; **F-07.3** Setujui atau tolak transaksi (dengan alasan); **F-07.4** Cegah verifikasi oleh pencatat yang sama | FR-PPTD-07 |
| M8 Pelaporan | **F-08.1** Buat draf laporan per periode atau program; **F-08.2** Hitung total masuk, total keluar, dan saldo; **F-08.3** Ajukan draf untuk tinjauan; **F-08.4** Tinjau laporan; **F-08.5** Setujui atau tolak laporan; **F-08.6** Publikasikan laporan; **F-08.7** Buat revisi (versi baru) dan arsipkan versi lama; **F-08.8** Tarik laporan dari publik | FR-PPTD-08, FR-PPTD-09 |
| M9 Portal dan dashboard publik | **F-09.1** Tampilkan ringkasan dana dan grafik tren; **F-09.2** Tampilkan daftar program dan ringkasannya; **F-09.3** Tampilkan dan unduh laporan terpublikasi; **F-09.4** Tampilkan riwayat transaksi terverifikasi; **F-09.5** Tampilkan bukti publik (disamarkan); **F-09.6** Cari dan filter laporan menurut periode, program, jenis | FR-PPTD-10, FR-PPTD-11, FR-PPTD-12 |
| M10 Pengaduan publik \[TENTATIF\] | **F-10.1** Kirim pengaduan atau pertanyaan dan terbitkan nomor tiket; **F-10.2** Tanggapi dan ubah status tiket | FR-PPTD-13 |
| M11 Audit trail | **F-11.1** Catat log perubahan data secara otomatis; **F-11.2** Cari dan saring log audit | FR-PPTD-14 |
| M12 Pengelolaan bukti transaksi | **F-12.1** Unggah bukti dan validasi tipe serta ukuran; **F-12.2** Simpan bukti pada penyimpanan terproteksi; **F-12.3** Samarkan data sensitif pada bukti untuk publik | FR-PPTD-02, FR-PPTD-03, FR-PPTD-11 |

## 3.3 Usability requirements (Persyaratan Kegunaan)

Angka diisi bersama pemangku kepentingan dan merupakan usulan awal
(**AS-07**).

| ID | Kebutuhan | Ukuran | Status |
|----|----|----|----|
| NFR-U1 | Pengguna baru dapat melihat saldo dan laporan tanpa pelatihan; antarmuka berbahasa Indonesia dengan istilah yang konsisten | Uji kegunaan dengan minimal 5 responden | USULAN |
| NFR-U2 | Pesan kesalahan menjelaskan penyebab dan cara perbaikan; tampilan mengikuti pedoman aksesibilitas dasar (kontras, label formulir) | Tinjauan antarmuka | USULAN |

## 3.4 Performance requirements (Persyaratan Kinerja)

Angka diisi bersama pemangku kepentingan; tidak memakai kata “cepat”
tanpa ukuran.

| ID | Kebutuhan | Ukuran | Status |
|----|----|----|----|
| NFR-P1 | Halaman dashboard publik dimuat dalam waktu singkat pada koneksi normal | Maksimal 3 detik untuk 100 pengguna bersamaan; diuji dengan uji beban | USULAN |
| NFR-P2 | Pencarian dan filter laporan serta pembuatan draf laporan memberi hasil dalam waktu terukur | Pencarian dan filter maksimal 3 detik; pembuatan draf laporan satu periode maksimal 10 detik; diuji dengan uji kinerja | USULAN |

## 3.5 Logical database requirements (Persyaratan Basis Data Logis)

### 3.5.1 Entitas dan hubungan antarentitas

Entitas utama dan hubungannya digambarkan pada ERD berikut. Rancangan
skema ditetapkan pada dokumen perancangan basis data.

<figure>
<img
src="media/SRS_Pelaporan_Publik_dan_Transparansi_Dana_v1_3/media/image7.png"
style="width:4.8in;height:2.34822in" alt="ERD logis (usulan)" />
<figcaption aria-hidden="true"><p>ERD logis (usulan)</p></figcaption>
</figure>

| Entitas | Isi utama | Memuat data pribadi | Masa simpan |
|----|----|----|----|
| Pengguna | Akun, kata sandi (hash), peran, status aktif | Ya (nama, nama pengguna) | Selama akun aktif |
| Peran | Nama peran | Tidak | Tetap |
| Pemasukan | Tanggal, sumber, nominal, kategori, status, pencatat, verifikator | Tidak langsung (sumber dana) | Menunggu keputusan (**Q-17**) |
| Pengeluaran | Tanggal, penerima pembayaran, nominal, kategori, status, pencatat, verifikator | Tidak langsung (penerima pembayaran) | Menunggu keputusan (**Q-17**) |
| Program | Nama, deskripsi, periode, target dana, status | Tidak | Menunggu keputusan (**Q-17**) |
| Penyaluran | Program, penerima, pengeluaran, tanggal, nominal, bentuk | Tidak langsung | Menunggu keputusan (**Q-17**) |
| Penerima manfaat | Kode, nama, kategori, wilayah, izin publikasi | Ya | Menunggu keputusan (**Q-17**) |
| Bukti transaksi | Berkas bukti dan atribut tampil publik | Ya (dapat memuat nomor rekening dan identitas) | Menunggu keputusan (**Q-17**) |
| Laporan | Jenis, periode, total, saldo, status, versi, persetujuan | Tidak | Seluruh versi disimpan |
| Pengaduan **\[TENTATIF\]** | Nomor tiket, isi, kontak opsional, status, tanggapan | Ya, bila kontak diisi | Menunggu keputusan (**Q-17**) |
| Log audit | Pelaku, waktu, aksi, objek, nilai lama dan baru, alasan | Tidak langsung | Tidak dapat diubah; masa simpan menunggu keputusan (**Q-17**) |

Aturan: hubungan dengan subsistem lain (modul donasi) hanya melalui
impor atau antarmuka (IF-07), bukan akses langsung ke basis data
subsistem lain **\[USULAN\]**.

### 3.5.2 Kamus data awal

Tipe data bersifat awal dan dapat disesuaikan pada tahap perancangan
basis data. PK adalah kunci utama dan FK adalah kunci asing.

**Pengguna**

| Atribut          | Tipe    | Keterangan                                       |
|------------------|---------|--------------------------------------------------|
| id_pengguna (PK) | Integer |                                                  |
| nama             | String  |                                                  |
| nama_pengguna    | String  | Unik                                             |
| kata_sandi_hash  | String  | Tidak pernah disimpan dalam bentuk asli (NFR-S2) |
| id_peran (FK)    | Integer | Mengacu ke Peran                                 |
| status_aktif     | Boolean |                                                  |

**Peran**

| Atribut | Tipe | Keterangan |
|----|----|----|
| id_peran (PK) | Integer |  |
| nama_peran | String | Contoh: admin, keuangan, program, verifikator, berwenang |

**Pemasukan**

| Atribut | Tipe | Keterangan |
|----|----|----|
| id_pemasukan (PK) | Integer |  |
| tanggal | Date | Tidak melebihi tanggal hari ini |
| sumber | String |  |
| nominal | Decimal | Lebih dari nol |
| kategori | String |  |
| id_program (FK) | Integer | Opsional |
| keterangan | Text |  |
| status | Enum | Menunggu Verifikasi, Terverifikasi, Ditolak, Dibatalkan |
| dicatat_oleh (FK) | Integer | Mengacu ke Pengguna |
| diverifikasi_oleh (FK) | Integer | Mengacu ke Pengguna |

**Pengeluaran**

| Atribut | Tipe | Keterangan |
|----|----|----|
| id_pengeluaran (PK) | Integer |  |
| tanggal | Date |  |
| penerima_pembayaran | String |  |
| nominal | Decimal | Lebih dari nol |
| kategori | String |  |
| id_program (FK) | Integer | Opsional; program harus aktif |
| keterangan | Text |  |
| status | Enum | Menunggu Verifikasi, Terverifikasi, Ditolak, Dibatalkan |
| dicatat_oleh (FK) | Integer | Mengacu ke Pengguna |
| diverifikasi_oleh (FK) | Integer | Mengacu ke Pengguna |

**Program**

| Atribut         | Tipe    | Keterangan                          |
|-----------------|---------|-------------------------------------|
| id_program (PK) | Integer |                                     |
| nama            | String  | Unik                                |
| deskripsi       | Text    |                                     |
| tanggal_mulai   | Date    |                                     |
| tanggal_selesai | Date    | Tidak lebih awal dari tanggal mulai |
| target_dana     | Decimal |                                     |
| status          | Enum    | Aktif, Selesai, Nonaktif            |

**Penyaluran**

| Atribut             | Tipe    | Keterangan             |
|---------------------|---------|------------------------|
| id_penyaluran (PK)  | Integer |                        |
| id_program (FK)     | Integer | Wajib                  |
| id_penerima (FK)    | Integer | Opsional               |
| id_pengeluaran (FK) | Integer | Tertaut ke pengeluaran |
| tanggal             | Date    |                        |
| nominal             | Decimal |                        |
| bentuk              | String  |                        |

**Penerima manfaat**

| Atribut              | Tipe    | Keterangan                               |
|----------------------|---------|------------------------------------------|
| id_penerima (PK)     | Integer |                                          |
| kode_penerima        | String  |                                          |
| nama                 | String  | Data pribadi dilindungi (BR-04)          |
| kategori             | String  |                                          |
| wilayah              | String  | Tingkat umum                             |
| boleh_dipublikasikan | Boolean | Menentukan atribut yang tampil di publik |

**Bukti transaksi**

| Atribut | Tipe | Keterangan |
|----|----|----|
| id_bukti (PK) | Integer |  |
| jenis_transaksi | Enum | Pemasukan atau pengeluaran |
| id_transaksi | Integer | Mengacu ke transaksi sesuai jenis |
| nama_berkas | String |  |
| tipe_berkas | String | PDF, JPG, PNG |
| ukuran | Integer | Maksimum 5 MB (AS-07); berkas disimpan pada penyimpanan aman |
| tampil_publik | Boolean |  |

**Laporan**

| Atribut | Tipe | Keterangan |
|----|----|----|
| id_laporan (PK) | Integer |  |
| jenis | String |  |
| periode_awal | Date |  |
| periode_akhir | Date |  |
| id_program (FK) | Integer | Opsional |
| total_masuk | Decimal |  |
| total_keluar | Decimal |  |
| saldo | Decimal | Total masuk dikurangi total keluar (BR-03) |
| status | Enum | Draf, Diajukan, Disetujui, Dipublikasikan, Ditarik |
| versi | Integer | Naik pada setiap revisi (BR-07) |
| disetujui_oleh (FK) | Integer | Mengacu ke Pengguna |
| tanggal_publikasi | DateTime |  |

**Pengaduan \[TENTATIF\]**

| Atribut           | Tipe    | Keterangan                               |
|-------------------|---------|------------------------------------------|
| id_pengaduan (PK) | Integer |                                          |
| nomor_tiket       | String  |                                          |
| isi               | Text    | Maksimum 1.000 karakter (AS-07)          |
| kontak_opsional   | String  |                                          |
| id_laporan (FK)   | Integer | Opsional                                 |
| status            | Enum    | Nilai status ditetapkan pada perancangan |
| tanggapan         | Text    |                                          |

**Log audit**

| Atribut          | Tipe     | Keterangan                      |
|------------------|----------|---------------------------------|
| id_log (PK)      | Integer  |                                 |
| id_pengguna (FK) | Integer  | Pelaku                          |
| waktu            | DateTime |                                 |
| jenis_aksi       | String   |                                 |
| objek            | String   |                                 |
| id_objek         | Integer  |                                 |
| nilai_lama       | Text     |                                 |
| nilai_baru       | Text     |                                 |
| alasan           | Text     | Tidak dapat diubah (FR-PPTD-14) |

## 3.6 Design constraints (Batasan Desain)

| ID | Batasan | Status |
|----|----|----|
| DC-01 | Sistem berbasis web (**AS-03**) | USULAN |
| DC-02 | Antarmuka berbahasa Indonesia (**AS-04**) | USULAN |
| DC-03 | Data pemasukan dari modul donasi hanya diterima melalui impor atau antarmuka yang ditetapkan (**Q-03**), bukan akses langsung ke basis data modul lain | USULAN |
| DC-04 | Sistem tidak memproses pembayaran dan tidak menghitung zakat | Topik proyek |
| DC-05 | Kebijakan organisasi (tingkat persetujuan, batas nominal, kebijakan privasi) mengikuti hasil konfirmasi pemangku kepentingan | MENUNGGU DATA |
| DC-06 | Pengembangan dan pengujian memakai data sintetis sampai kebijakan privasi ditetapkan (**Q-10**) | USULAN |
| DC-07 | Bahasa pemrograman, kerangka kerja, dan basis data belum ditentukan (**Q-14**) | MENUNGGU DATA |

## 3.7 Standards compliance (Kepatuhan pada Standar)

| ID | Standar atau ketentuan | Dampak | Status |
|----|----|----|----|
| STD-01 | ISO/IEC/IEEE 29148:2018 | Dasar struktur dan isi dokumen SRS (5.5) | Berlaku |
| STD-02 | Undang-Undang Nomor 27 Tahun 2022 tentang Pelindungan Data Pribadi | Dasar NFR-S5, NFR-S6, dan BR-04: minimisasi data, pembatasan tampilan publik, dan pemberitahuan privasi | Berlaku; kepatuhan ditinjau bersama pemangku kepentingan (**Q-10**) |
| STD-03 | Ketentuan internal organisasi tentang pelaporan dan persetujuan publikasi (tingkat persetujuan, batas nominal, kebijakan privasi) | Dasar BR-02 dan DC-05 | **Belum diterima** (**Q-02**, **Q-10**) |

## 3.8 Software system attributes (Atribut Sistem Perangkat Lunak)

Angka target pada bagian ini adalah **asumsi awal tim (AS-07)** yang
perlu disepakati dengan pemangku kepentingan dan dosen pembimbing.

| ID | Atribut | Kebutuhan | Ukuran | Status |
|----|----|----|----|----|
| NFR-S1 | Keamanan | Seluruh komunikasi menggunakan HTTPS/TLS | Pemeriksaan konfigurasi dan pemindaian situs | USULAN |
| NFR-S2 | Keamanan | Kata sandi disimpan dalam bentuk *hash* dengan algoritma yang kuat dan *salt* | Tinjauan kode dan basis data | USULAN |
| NFR-S3 | Keamanan | Akses fitur internal wajib melalui autentikasi dan otorisasi berbasis peran | Uji akses lintas peran | USULAN |
| NFR-S4 | Keamanan | Sesi pengguna kedaluwarsa setelah 30 menit tanpa aktivitas; sistem terlindung dari serangan umum (injeksi SQL, XSS, CSRF) | Uji sesi dan uji keamanan dasar | USULAN |
| NFR-S5 | Privasi | Data pribadi penerima manfaat tidak tampil di antarmuka publik tanpa dasar dan otorisasi (BR-04), serta dikumpulkan seminimal mungkin | Uji tampilan publik dan tinjauan data | USULAN |
| NFR-S6 | Privasi | Sistem menyediakan pemberitahuan kebijakan privasi bagi pengguna publik dan pengunggah data; kepatuhan pada UU PDP ditinjau bersama pemangku kepentingan (**Q-10**) | Tinjauan dokumen kebijakan | USULAN |
| NFR-S7 | Kompatibilitas | Sistem berjalan pada peramban modern versi terbaru (Chrome, Firefox, Edge, Safari) dan responsif pada layar ponsel hingga desktop | Uji lintas peramban dan perangkat | USULAN |
| NFR-S8 | Ketersediaan | Dashboard publik tersedia minimal 99% per bulan di luar pemeliharaan terjadwal; cadangan basis data dibuat setiap hari | Pemantauan dan uji pemulihan | USULAN |
| NFR-S9 | Integritas data | Basis data menerapkan batasan integritas (kunci unik, kunci asing, tipe data) dan transaksi atomik | Tinjauan skema dan uji basis data | USULAN |
| NFR-S10 | Integritas data | Angka pada dashboard, laporan, dan riwayat transaksi harus konsisten dan berasal dari satu sumber data terverifikasi | Uji rekonsiliasi | USULAN |

## 3.9 Supporting information (Informasi Pendukung)

### 3.9.1 Contoh dokumen dan laporan organisasi

**Belum tersedia.** Contoh laporan keuangan, bukti transaksi, dan format
laporan organisasi belum diterima. Setelah diterima, hanya versi yang
telah dibersihkan dari data pribadi yang dilampirkan di sini.

### 3.9.2 Status transaksi \[USULAN\]

<figure>
<img
src="media/SRS_Pelaporan_Publik_dan_Transparansi_Dana_v1_3/media/image8.png"
style="width:4.6in;height:3.33805in"
alt="Status transaksi (pemasukan dan pengeluaran)" />
<figcaption aria-hidden="true"><p>Status transaksi (pemasukan dan
pengeluaran)</p></figcaption>
</figure>

Transaksi berstatus Dibatalkan tidak ikut laporan (BR-01). Pembatalan
transaksi Terverifikasi hanya melalui koreksi tercatat (FR-PPTD-07).

### 3.9.3 Status laporan \[USULAN\]

<figure>
<img
src="media/SRS_Pelaporan_Publik_dan_Transparansi_Dana_v1_3/media/image9.png"
style="width:3.6in;height:4.56461in" alt="Status laporan" />
<figcaption aria-hidden="true"><p>Status laporan</p></figcaption>
</figure>

# 4. Verification (Verifikasi)

Metode: **T** = uji, **I** = inspeksi dokumen atau kode, **D** =
demonstrasi bersama pemangku kepentingan, **A** = analisis. Setiap baris
terhubung ke RTM (5.3). *Test scenario* ringkas per FR ada pada 3.2.2
(TS-PPTD-02 sampai TS-PPTD-14) dan memakai teknik Benar (*Right*), Batas
(*Boundary*), Kebalikan (*Inverse*), dan Silang (*Cross-check*); versi
lengkap ada di 4.3. Prioritas dan metode adalah usulan awal tim yang
perlu disepakati.

## 4.1 Metode verifikasi per kebutuhan

| ID | Prioritas | Metode | Cara verifikasi |
|----|----|----|----|
| FR Umum | Must | T, D | Uji tampilan dan perilaku pada dua tampilan bersama (tabel dan formulir input); demonstrasi mockup |
| FR-PPTD-02 | Must | T | TS-PPTD-02: uji tambah pemasukan, validasi nominal, tanggal, dan bukti |
| FR-PPTD-03 | Must | T | TS-PPTD-03: uji tambah pengeluaran; pengeluaran tanpa bukti ditolak |
| FR-PPTD-04 | Must | T | TS-PPTD-04: uji tambah dan ubah program; penghapusan program bertransaksi ditolak |
| FR-PPTD-05 | Must | T | TS-PPTD-05: uji pencatatan penyaluran dan penyaluran melebihi saldo |
| FR-PPTD-06 | Must | T, I | TS-PPTD-06: uji penyimpanan data dan penyamaran tampilan publik; inspeksi tampilan publik |
| FR-PPTD-07 | Must | T | TS-PPTD-07: uji verifikasi, penolakan tanpa alasan, dan pemisahan tugas |
| FR-PPTD-08 | Must | T, A | TS-PPTD-08: uji hitung saldo dan hanya transaksi terverifikasi; analisis rumus saldo |
| FR-PPTD-09 | Must | T, D | TS-PPTD-09: uji persetujuan dan publikasi, laporan belum disetujui tidak tampil, revisi dan penarikan; demonstrasi alur persetujuan |
| FR-PPTD-10 | Must | T, D | TS-PPTD-10: uji konsistensi angka dan akses tanpa login; demonstrasi dashboard |
| FR-PPTD-11 | Must | T, I | TS-PPTD-11: uji riwayat publik dan bukti tanpa data sensitif; inspeksi bukti publik |
| FR-PPTD-12 | Should | T | TS-PPTD-12: uji filter periode dan program, serta hasil kosong |
| FR-PPTD-13 | Could | T | TS-PPTD-13: uji kirim pengaduan dan tanggapan; hanya diuji bila **Q-01** menetapkan fitur masuk lingkup |
| FR-PPTD-14 | Must | T, I | TS-PPTD-14: uji log perubahan dan log tidak dapat diubah; inspeksi isi log |
| NFR-S1 | Must | I, T | Pemeriksaan konfigurasi dan pemindaian situs |
| NFR-S2 | Must | I | Tinjauan kode dan basis data |
| NFR-S3 | Must | T | Uji akses lintas peran |
| NFR-S4 | Must | T | Uji sesi dan uji keamanan dasar |
| NFR-S5 | Must | T, I | Uji tampilan publik tanpa data pribadi; tinjauan data yang dikumpulkan |
| NFR-S6 | Must | I | Tinjauan dokumen kebijakan privasi |
| NFR-S7 | Must | T | Uji lintas peramban dan perangkat |
| NFR-S8 | Should | A, T | Pemantauan ketersediaan dan uji pemulihan cadangan |
| NFR-S9 | Must | I, T | Tinjauan skema dan uji batasan basis data |
| NFR-S10 | Must | T, A | Rekonsiliasi angka dashboard, laporan, dan transaksi terverifikasi |
| NFR-P1 | Should | T | Uji beban dashboard publik setelah angka disepakati |
| NFR-P2 | Should | T | Uji waktu pencarian dan pembuatan draf laporan |
| NFR-U1 | Should | T, D | Uji kegunaan dengan minimal 5 responden; demonstrasi |
| NFR-U2 | Should | I | Tinjauan pesan kesalahan dan aksesibilitas dasar |
| BR-01 | Must | T | TS-PPTD-07 dan TS-PPTD-08 |
| BR-02 | Must | T | TS-PPTD-09 |
| BR-03 | Must | T, A | TS-PPTD-08 dan TS-PPTD-10; analisis rumus saldo |
| BR-04 | Must | T, I | TS-PPTD-06 dan TS-PPTD-11; inspeksi tampilan publik |
| BR-05 | Must | T | TS-PPTD-14 |
| BR-06 | Should | T | TS-PPTD-07; bergantung pada **Q-11** |
| BR-07 | Should | T | TS-PPTD-09; bergantung pada **Q-12** |

## 4.2 Kriteria penerimaan sistem

1.  Seluruh FR berprioritas Must (FR-PPTD-02 sampai FR-PPTD-11 dan
    FR-PPTD-14) lulus pengujian penerimaan. FR-PPTD-12 (Should) tetap
    diuji dan kegagalannya diputuskan bersama pemangku kepentingan.
    FR-PPTD-13 (Could) diuji bila lingkupnya disepakati (Q-01).
2.  Tidak ada cacat berkategori kritis atau tinggi yang belum
    diselesaikan.
3.  Seluruh aturan bisnis BR-01 sampai BR-07 terbukti terpenuhi melalui
    *test scenario* pada 4.1.
4.  Angka dashboard, laporan, dan data transaksi terverifikasi konsisten
    pada uji rekonsiliasi (NFR-S10).
5.  Uji tampilan publik membuktikan tidak ada data pribadi penerima
    manfaat yang terbuka tanpa otorisasi (BR-04, NFR-S5).
6.  Target kinerja, kegunaan, dan atribut sistem pada NFR-U1 sampai
    NFR-S10 terpenuhi atau disesuaikan secara tertulis bila angkanya
    diubah.
7.  Pemangku kepentingan utama (pihak berwenang dan dosen pembimbing)
    menyetujui hasil demonstrasi.

## 4.3 Test scenario lengkap

Bagian ini menjabarkan *test scenario* ringkas pada 3.2.2 menjadi kasus
uji yang dapat dijalankan. Kolom Teknik memakai Benar (*Right*), Batas
(*Boundary*), Kebalikan (*Inverse*), dan Silang (*Cross-check*). Seluruh
data adalah data sintetis. Angka dan kebijakan yang masih menunggu
konfirmasi (misalnya **Q-07**) mengikuti hasil konfirmasi.

**TC-UM FR Umum 3 dan 4 (tampilan bersama)**

| ID | Teknik | Skenario | Hasil diharapkan |
|----|----|----|----|
| TC-UM.1 | Batas | Tabel: 48 data | Enam data per halaman beserta jumlah total |
| TC-UM.2 | Benar | Tabel: filter tidak cocok dengan data | Tampil “Tidak ada data.” |
| TC-UM.3 | Benar | Formulir: kolom wajib dikosongkan, tekan Simpan | Ditolak; kolom yang kurang disebut |
| TC-UM.4 | Benar | Formulir: seluruh kolom valid, tekan Simpan | Data tersimpan; kembali ke tabel |

**TC-02 FR-PPTD-02 Pengelolaan data pemasukan**

| ID | Teknik | Skenario | Hasil diharapkan |
|----|----|----|----|
| TC-02.1 | Benar | Simpan pemasukan bertanggal hari ini, sumber “Donasi daring (sintetis)”, nominal 500.000, kategori “Umum”, bukti PDF 1 MB | Tersimpan berstatus Menunggu Verifikasi; tampil di daftar pemasukan |
| TC-02.2 | Batas | Nominal 0 | Ditolak; pesan “Nominal harus lebih dari nol.” tampil di bawah kolom |
| TC-02.3 | Batas | Nominal 1 | Diterima |
| TC-02.4 | Batas | Tanggal hari ini / tanggal besok | Hari ini diterima; besok ditolak |
| TC-02.5 | Batas | Berkas bukti 5 MB / 5,1 MB / berformat DOCX | 5 MB diterima; 5,1 MB dan DOCX ditolak |
| TC-02.6 | Benar | Ubah nominal pemasukan berstatus Terverifikasi secara langsung | Diarahkan ke mekanisme koreksi; koreksi tercatat pada audit trail |
| TC-02.7 | Kebalikan | Pemasukan disimpan, lalu detailnya dibuka | Data yang tampil sama dengan yang dimasukkan |
| TC-02.8 | Silang | Jumlah baris pada daftar dibandingkan dengan jumlah data yang dicatat pada hari yang sama | Sama |

**TC-03 FR-PPTD-03 Pengelolaan data pengeluaran**

| ID | Teknik | Skenario | Hasil diharapkan |
|----|----|----|----|
| TC-03.1 | Benar | Simpan pengeluaran 250.000, kategori “Operasional”, penerima “CV Contoh (sintetis)”, bukti JPG | Tersimpan berstatus Menunggu Verifikasi |
| TC-03.2 | Benar | Simpan pengeluaran tanpa bukti | Ditolak; data tidak tersimpan |
| TC-03.3 | Batas | Nominal 0 / nominal 1 | 0 ditolak; 1 diterima |
| TC-03.4 | Silang | Pilih program berstatus Nonaktif sebagai program terkait | Penyimpanan ditolak |
| TC-03.5 | Benar | Ubah pengeluaran berstatus Terverifikasi secara langsung | Diarahkan ke mekanisme koreksi (aturan seperti FR-PPTD-02) |
| TC-03.6 | Silang | Jumlah baris pada daftar dibandingkan dengan jumlah data yang dicatat | Sama |

**TC-04 FR-PPTD-04 Pengelolaan data program**

| ID | Teknik | Skenario | Hasil diharapkan |
|----|----|----|----|
| TC-04.1 | Benar | Simpan program “Bantuan Pendidikan 2026 (sintetis)”, periode 1 Januari sampai 31 Desember 2026, target 50.000.000 | Tersimpan; tampil di daftar program |
| TC-04.2 | Benar | Simpan program dengan nama yang sudah ada | Ditolak karena nama harus unik |
| TC-04.3 | Batas | Tanggal selesai sama dengan tanggal mulai | Diterima |
| TC-04.4 | Batas | Tanggal selesai satu hari sebelum tanggal mulai | Ditolak |
| TC-04.5 | Benar | Hapus program yang sudah memiliki transaksi | Ditolak; hanya tersedia pilihan menonaktifkan |
| TC-04.6 | Kebalikan | Nonaktifkan program, lalu buka detailnya | Status tampil Nonaktif; perubahan tercatat pada audit trail |

**TC-05 FR-PPTD-05 Pengelolaan data penyaluran dana**

| ID | Teknik | Skenario | Hasil diharapkan |
|----|----|----|----|
| TC-05.1 | Benar | Program aktif bersaldo terverifikasi 5.000.000; simpan penyaluran 1.000.000 beserta bukti | Tersimpan sebagai pengeluaran berstatus Menunggu Verifikasi; tertaut ke program |
| TC-05.2 | Batas | Nominal sama dengan saldo tersedia (5.000.000) | Diterima |
| TC-05.3 | Batas | Nominal melebihi saldo sebesar 1 (5.000.001) | Ditolak sesuai kebijakan saldo (Q-07) |
| TC-05.4 | Benar | Simpan penyaluran tanpa program | Ditolak; pesan bahwa program wajib dipilih |
| TC-05.5 | Benar | Simpan penyaluran tanpa bukti | Ditolak |
| TC-05.6 | Silang | Total tersalur per program dibandingkan dengan jumlah penyaluran terverifikasi program itu | Sama |

**TC-06 FR-PPTD-06 Pengelolaan data penerima manfaat**

| ID | Teknik | Skenario | Hasil diharapkan |
|----|----|----|----|
| TC-06.1 | Benar | Simpan penerima kode “PM-001 (sintetis)”, inisial “S.A.”, kategori “Pendidikan”, tanpa izin publikasi | Tersimpan pada daftar internal |
| TC-06.2 | Silang | Publik membuka tampilan publik penyaluran untuk penerima tanpa izin publikasi | Inisial dan wilayah rinci tidak tampil |
| TC-06.3 | Benar | Publik tanpa login membuka daftar internal penerima manfaat | Akses ditolak |
| TC-06.4 | Kebalikan | Penerima disimpan, lalu dicari pada daftar internal | Data yang tampil sama dengan yang dimasukkan |

**TC-07 FR-PPTD-07 Verifikasi transaksi**

| ID | Teknik | Skenario | Hasil diharapkan |
|----|----|----|----|
| TC-07.1 | Benar | Verifikator memilih Terverifikasi untuk transaksi PM-014 yang dicatat keuangan01 | Status Terverifikasi; pelaku dan waktu tercatat; transaksi tersedia untuk laporan |
| TC-07.2 | Benar | Verifikator memilih Ditolak tanpa alasan | Ditolak; status tetap Menunggu Verifikasi |
| TC-07.3 | Benar | Verifikator memilih Ditolak dengan alasan | Status Ditolak; transaksi kembali ke pencatat dan notifikasi dikirim |
| TC-07.4 | Silang | Pencatat dan verifikator adalah pengguna yang sama | Verifikasi ditolak; pesan pemisahan tugas tampil |
| TC-07.5 | Kebalikan | Transaksi ditolak, diperbaiki pencatat, lalu diajukan lagi | Status kembali Menunggu Verifikasi |
| TC-07.6 | Benar | Pilih baris pada tabel antrean | Panel keputusan dan pratinjau bukti transaksi terpilih tampil |
| TC-07.7 | Benar | Tekan Lewati pada transaksi terpilih | Kembali ke antrean; status transaksi tidak berubah |
| TC-07.8 | Silang | Jumlah transaksi menunggu, terverifikasi, dan ditolak dibandingkan dengan seluruh transaksi | Sama |

**TC-08 FR-PPTD-08 Penyusunan laporan**

| ID | Teknik | Skenario | Hasil diharapkan |
|----|----|----|----|
| TC-08.1 | Benar | Periode Oktober 2026: pemasukan terverifikasi 1.000.000 dan 500.000, pengeluaran terverifikasi 400.000 | Draf menampilkan total masuk 1.500.000, total keluar 400.000, saldo 1.100.000 |
| TC-08.2 | Silang | Periode yang sama memiliki transaksi Menunggu Verifikasi | Transaksi itu tidak terhitung |
| TC-08.3 | Silang | Total pada draf dibandingkan dengan hitung manual dari transaksi terverifikasi | Sama |
| TC-08.4 | Batas | Tanggal akhir sama dengan tanggal awal | Diterima |
| TC-08.5 | Batas | Tanggal awal 31 Oktober 2026 dan tanggal akhir 1 Oktober 2026 | Ditolak |
| TC-08.6 | Benar | Ajukan draf yang tidak memuat transaksi | Ditolak |
| TC-08.7 | Benar | Susun laporan yang periodenya tumpang tindih dengan laporan final sejenis pada lingkup yang sama | Ditolak (AS-08) |
| TC-08.8 | Benar | Ajukan draf yang valid | Status menjadi Diajukan |

**TC-09 FR-PPTD-09 Verifikasi dan publikasi laporan**

| ID | Teknik | Skenario | Hasil diharapkan |
|----|----|----|----|
| TC-09.1 | Benar | Publik membuka dashboard saat laporan masih Diajukan | Laporan tidak tampil |
| TC-09.2 | Benar | Pihak berwenang menyetujui lalu memublikasikan laporan | Status Dipublikasikan; laporan tampil di dashboard |
| TC-09.3 | Batas | Waktu tampil setelah publikasi | Tidak lebih dari 60 detik |
| TC-09.4 | Benar | Pihak berwenang menolak draf tanpa alasan | Ditolak; draf tetap Diajukan |
| TC-09.5 | Benar | Pihak berwenang menolak draf dengan alasan | Draf kembali berstatus Draf dengan catatan |
| TC-09.6 | Benar | Publikasikan laporan yang belum disetujui | Ditolak (BR-02) |
| TC-09.7 | Kebalikan | Tarik laporan terpublikasi dengan alasan | Tidak tampil di publik; penarikan tercatat |
| TC-09.8 | Silang | Revisi laporan setelah terpublikasi | Versi baru terbentuk; versi lama diarsipkan |

**TC-10 FR-PPTD-10 Dashboard transparansi dana**

| ID | Teknik | Skenario | Hasil diharapkan |
|----|----|----|----|
| TC-10.1 | Benar | Buka dashboard tanpa login saat ada laporan terpublikasi | Tampil total pemasukan, total pengeluaran, saldo, daftar program, grafik tren, dan waktu pembaruan terakhir |
| TC-10.2 | Silang | Angka dashboard dibandingkan dengan laporan terpublikasi pada periode yang sama | Sama |
| TC-10.3 | Benar | Pilih periode atau program tertentu | Seluruh ringkasan menyesuaikan pilihan |
| TC-10.4 | Batas | Pilih periode tanpa laporan terpublikasi | Pesan informatif tampil |
| TC-10.5 | Benar | Periksa halaman dashboard untuk kontrol tambah, ubah, atau hapus | Tidak ada kontrol tersebut (IF-03) |
| TC-10.6 | Benar | Tekan Unduh PDF pada laporan terpublikasi | Laporan terunduh |

**TC-11 FR-PPTD-11 Riwayat dan bukti transaksi**

| ID | Teknik | Skenario | Hasil diharapkan |
|----|----|----|----|
| TC-11.1 | Benar | Publik membuka riwayat saat ada transaksi Menunggu Verifikasi dan Terverifikasi | Hanya transaksi Terverifikasi tampil |
| TC-11.2 | Benar | Publik membuka bukti transfer yang memuat nomor rekening “1234567890 (sintetis)” | Nomor rekening dan identitas tersamarkan |
| TC-11.3 | Benar | Publik membuka transaksi yang buktinya tidak boleh tampil di publik | Hanya keterangan transaksi yang tampil |
| TC-11.4 | Silang | Periksa bukti publik untuk data pribadi | Tidak ada data sensitif |
| TC-11.5 | Benar | Staf internal yang berhak membuka riwayat perubahan transaksi | Riwayat perubahan tampil |

**TC-12 FR-PPTD-12 Pencarian dan filter laporan**

| ID | Teknik | Skenario | Hasil diharapkan |
|----|----|----|----|
| TC-12.1 | Benar | Isi filter periode dan program | Hanya laporan yang sesuai seluruh filter tampil |
| TC-12.2 | Benar | Publik mencari laporan berstatus Draf | Tidak ditemukan |
| TC-12.3 | Batas | Tanggal akhir sebelum tanggal awal | Ditolak dengan pesan kesalahan |
| TC-12.4 | Batas | Filter tanpa hasil | Pesan informatif tampil |
| TC-12.5 | Benar | Unduh laporan dari hasil pencarian | Laporan terunduh |

**TC-13 FR-PPTD-13 Pengaduan atau pertanyaan publik**
\[TENTATIF\]\*\*\*\*

| ID | Teknik | Skenario | Hasil diharapkan |
|----|----|----|----|
| TC-13.1 | Benar | Publik mengirim pesan 200 karakter tanpa nama (fitur aktif) | Tersimpan; nomor tiket tampil |
| TC-13.2 | Batas | Isi pesan 0 karakter | Ditolak |
| TC-13.3 | Batas | Isi pesan 1.000 karakter / 1.001 karakter | 1.000 diterima; 1.001 ditolak |
| TC-13.4 | Benar | Staf program menanggapi dan memperbarui status tiket | Status dan tanggapan tersimpan; pengirim dapat melihatnya lewat nomor tiket |
| TC-13.5 | Benar | Kirim pesan berulang dalam waktu singkat | Dibatasi oleh perlindungan pengiriman otomatis |

**TC-14 FR-PPTD-14 Jejak audit perubahan data**

| ID | Teknik | Skenario | Hasil diharapkan |
|----|----|----|----|
| TC-14.1 | Benar | Ubah nominal pemasukan 500.000 menjadi 600.000 lewat koreksi beralasan, lalu buka log | Entri memuat pelaku, waktu, objek, nilai lama 500.000, nilai baru 600.000, dan alasan |
| TC-14.2 | Silang | Ubah pemasukan, pengeluaran, program, penyaluran, dan laporan | Setiap perubahan menghasilkan entri log lengkap |
| TC-14.3 | Benar | Pengguna aplikasi mengubah atau menghapus entri log | Ditolak |
| TC-14.4 | Kebalikan | Saring log berdasarkan pengguna, objek, dan waktu | Hanya entri yang sesuai tampil |

# 5. Appendices (Lampiran)

## 5.1 Glosarium istilah domain

| Istilah | Arti |
|----|----|
| Pemasukan | Dana yang diterima organisasi, termasuk donasi |
| Pengeluaran | Dana yang dikeluarkan organisasi, baik untuk program maupun operasional |
| Penyaluran | Pengeluaran dana yang diberikan kepada program atau penerima manfaat |
| Penerima manfaat | Individu atau kelompok yang menerima bantuan dari program |
| Program | Kegiatan atau kampanye yang didanai, dengan periode, target dana, dan status |
| Transaksi | Pemasukan, pengeluaran, atau penyaluran yang dicatat pada sistem |
| Verifikasi | Pemeriksaan kelengkapan dan kebenaran transaksi sebelum dipakai dalam laporan final |
| Saldo berjalan | Total dana masuk terverifikasi dikurangi total dana keluar terverifikasi pada lingkup dan periode tertentu |
| Bukti transaksi | Berkas pendukung transaksi, misalnya bukti transfer atau kuitansi |
| Penyamaran | Penghilangan atau pengaburan data sensitif (misalnya nomor rekening dan identitas) pada tampilan atau bukti publik |
| Pihak berwenang | Pihak yang berhak menyetujui publikasi laporan; jabatan konkret perlu dikonfirmasi (**Q-02**) |
| Laporan terpublikasi | Laporan yang sudah disetujui pihak berwenang dan tampil pada dashboard publik |
| Dashboard | Halaman publik yang meringkas dana berdasarkan laporan terpublikasi |
| *Audit trail* | Catatan penelusuran perubahan data penting: pelaku, waktu, objek, nilai lama, nilai baru, dan alasan |
| Pemangku kepentingan | Pihak yang memengaruhi atau terpengaruh oleh sistem (*stakeholder*) |
| Data sintetis | Data fiktif yang dipakai untuk contoh, pengembangan, dan pengujian |
| Modul donasi | Subsistem pada aplikasi pengelolaan donasi yang menangani pembayaran dan pengumpulan donasi |

## 5.2 Akronim dan singkatan

SRS (*Software Requirements Specification*), FR (*Functional
Requirement*), NFR (*Non-Functional Requirement*), BR (*Business Rule*),
UC (*Use Case*), RTM (*Requirements Traceability Matrix*), RACI
(*Responsible, Accountable, Consulted, Informed*), MoSCoW (*Must,
Should, Could, Won’t*), CR (*change request*), AS (asumsi), Q
(pertanyaan untuk pemangku kepentingan), TS (*test scenario*), IF
(antarmuka), DC (batasan desain), STD (standar), M (modul), F (fungsi),
T (*task* proses), LAP (laporan), SH (*stakeholder*), PK (*primary
key*), FK (*foreign key*), ERD (*Entity Relationship Diagram*), UU PDP
(Undang-Undang Pelindungan Data Pribadi), HTTPS (*Hypertext Transfer
Protocol Secure*), TLS (*Transport Layer Security*), XSS (*cross-site
scripting*), CSRF (*cross-site request forgery*), CSV (*comma-separated
values*), PDF (*Portable Document Format*), CAPTCHA (*Completely
Automated Public Turing test to tell Computers and Humans Apart*).

## 5.3 Requirements Traceability Matrix (RTM)

Penelusuran dua arah: kebutuhan, *task* proses, use case, dan kasus uji.
*Task* proses memakai ID T-xx pada 1.3.1. Sumber **Topik proyek**
berarti disusun dari topik proyek tanpa wawancara (**AS-02**).

| ID | Modul | MoSCoW | Sumber | Task proses | Use case | Kasus uji | Status |
|----|----|----|----|----|----|----|----|
| FR Umum 3 dan 4 | Umum | Must | SRS Proyek 8 | Semua | Semua | AC FR Umum (2 sampai 3 per tampilan); TC-UM.1 sampai TC-UM.4 | Usulan |
| FR-PPTD-02 | M2, M12 | Must | Topik proyek | T-01 | UC-02 | TS-PPTD-02 | Usulan |
| FR-PPTD-03 | M3, M12 | Must | Topik proyek | T-02 | UC-03 | TS-PPTD-03 | Usulan |
| FR-PPTD-04 | M4 | Must | Topik proyek | T-03 | UC-04 | TS-PPTD-04 | Usulan |
| FR-PPTD-05 | M5, M12 | Must | Topik proyek | T-04 | UC-05 | TS-PPTD-05 | Usulan |
| FR-PPTD-06 | M6 | Must | Topik proyek; **Q-16** | T-04 | UC-06 | TS-PPTD-06 | Usulan |
| FR-PPTD-07 | M7 | Must | Topik proyek | T-05 | UC-07 | TS-PPTD-07 | Usulan |
| FR-PPTD-08 | M8 | Must | Topik proyek | T-06 | UC-08 | TS-PPTD-08 | Usulan |
| FR-PPTD-09 | M8 | Must | Topik proyek | T-07, T-08, T-09 | UC-09 | TS-PPTD-09 | Usulan |
| FR-PPTD-10 | M9 | Must | Topik proyek | T-10 | UC-10 | TS-PPTD-10 | Usulan |
| FR-PPTD-11 | M9, M12 | Must | Topik proyek | T-10 | UC-11 | TS-PPTD-11 | Usulan |
| FR-PPTD-12 | M9 | Should | Topik proyek | T-10 | UC-12 | TS-PPTD-12 | Usulan |
| FR-PPTD-13 | M10 | Could | Usulan tim (**AS-01**) | T-11 | UC-13 | TS-PPTD-13 | Tentatif |
| FR-PPTD-14 | M11 | Must | Topik proyek | Semua | UC-14 | TS-PPTD-14 | Usulan |
| NFR-S1 sampai NFR-S4 | Lintas modul | Must | Topik proyek; **AS-07** | Semua | Semua | Uji keamanan (4.1) | Usulan |
| NFR-S5, NFR-S6 | M6, M9 | Must | Topik proyek; **Q-10** | T-04, T-10 | UC-06, UC-11 | TS-PPTD-06, TS-PPTD-11; tinjauan kebijakan (4.1) | Usulan |
| NFR-S7 | Lintas modul | Must | Topik proyek; **AS-03** | Semua | Semua | Uji lintas peramban (4.1) | Usulan |
| NFR-S8 | Lintas modul | Should | Topik proyek; **AS-07** | Semua | Semua | Pemantauan dan uji pemulihan (4.1) | Usulan |
| NFR-S9, NFR-S10 | Lintas modul | Must | Topik proyek | T-01, T-02, T-06, T-10 | UC-02, UC-03, UC-08, UC-10 | Uji basis data dan rekonsiliasi (4.1) | Usulan |
| NFR-P1, NFR-P2 | M9, M8 | Should | Topik proyek; **AS-07** | T-06, T-10 | UC-08, UC-10, UC-12 | Uji beban dan uji kinerja (4.1) | Usulan |
| NFR-U1, NFR-U2 | Lintas modul | Should | Topik proyek; **AS-07** | Semua | Semua | Uji kegunaan dan tinjauan antarmuka (4.1) | Usulan |
| BR-01 | M7, M8 | Must | Topik proyek | T-05, T-06 | UC-07, UC-08 | TS-PPTD-07, TS-PPTD-08 | Usulan |
| BR-02 | M8 | Must | Topik proyek | T-08, T-09 | UC-09 | TS-PPTD-09 | Usulan |
| BR-03 | M8, M9 | Must | Topik proyek | T-06, T-10 | UC-08, UC-10 | TS-PPTD-08, TS-PPTD-10 | Usulan |
| BR-04 | M6, M9 | Must | Topik proyek | T-04, T-10 | UC-06, UC-11 | TS-PPTD-06, TS-PPTD-11 | Usulan |
| BR-05 | M11 | Must | Topik proyek | Semua | UC-14 | TS-PPTD-14 | Usulan |
| BR-06 | M7 | Should | Usulan tim; **Q-11** | T-05 | UC-07 | TS-PPTD-07 | Usulan |
| BR-07 | M8 | Should | Usulan tim; **Q-12** | T-09 | UC-09 | TS-PPTD-09 | Usulan |

## 5.4 Kandidat change request

Kebutuhan yang menambah atau mengubah lingkup tidak masuk SRS sebagai
kebutuhan wajib sebelum disepakati bersama pemangku kepentingan dan
dosen pembimbing.

| ID | Usulan | Task terdampak | Perubahan | Bottleneck atau *waste* yang dihilangkan | Status |
|----|----|----|----|----|----|
| CR-01 | Pengaduan atau pertanyaan publik (FR-PPTD-13, M10) | T-11 | Menambah *task* baru: publik mengirim pesan dan staf menanggapi | Belum terukur; menunggu wawancara (**Q-01**) | Diusulkan |
| CR-02 | Impor pemasukan dari modul donasi (F-02.5, IF-07) | T-01 | Mengubah cara pencatatan pemasukan dari input manual menjadi impor atau antarmuka | Belum terukur; menunggu mekanisme pertukaran data (**Q-03**) | Ditahan |
| CR-03 | Notifikasi surel untuk pengguna internal (IF-10) | T-05 | Menambah kanal pemberitahuan transaksi ditolak di luar aplikasi | Belum terukur; menunggu keputusan (**Q-15**) | Diusulkan |

## 5.5 Pemetaan ke ISO/IEC/IEEE 29148

| Klausul 29148 (isi SRS, klausul 9.6) | Bab pada SRS ini |
|----|----|
| 9.6.1 Pendahuluan (tujuan, ruang lingkup, perspektif produk, fungsi produk, karakteristik pengguna, batasan, asumsi) | Bab 1 |
| 9.6.2 Rujukan | Bab 2 |
| 9.6.3 Persyaratan spesifik (antarmuka eksternal, fungsi, kegunaan, kinerja, basis data logis, batasan desain, kepatuhan standar, atribut sistem) | Bab 3 |
| 9.6.4 Verifikasi | Bab 4 |
| 9.6.5 Lampiran | Bab 5 |

Tambahan di luar kerangka standar: FR umum dan mockup (3.1.1, 3.2.2),
daftar modul (1.4), daftar fungsi (3.2.4), aturan bisnis (3.2.3),
*acceptance criteria* dan *test scenario* ringkas per FR (3.2.2), serta
analisis pemangku kepentingan (5.6).

## 5.6 Analisis pemangku kepentingan

### 5.6.1 Identifikasi dan *stakeholder register*

**Internal:** pimpinan organisasi, staf keuangan, staf program,
verifikator, dan administrator sistem. **Eksternal:** donatur,
masyarakat umum, penerima manfaat, auditor atau pengawas eksternal
(**Q-04**: apakah ada), dan pengembang modul donasi (sistem induk).

Nama pemangku kepentingan ditulis sebagai peran karena nama individu
belum tersedia. Skor kepentingan dan pengaruh (skala 0 sampai 1) adalah
**estimasi awal tim** (**AS-05**) yang perlu divalidasi.

| ID | Peran | Peran dalam sistem | Kepentingan utama | Skor kepentingan | Skor pengaruh |
|----|----|----|----|----|----|
| SH-01 | Pimpinan atau pihak berwenang | Menyetujui laporan dan kebijakan publikasi | Akuntabilitas dan reputasi organisasi | 0,90 | 0,90 |
| SH-02 | Staf keuangan | Mencatat pemasukan dan pengeluaran; menyusun laporan | Kemudahan dan akurasi pencatatan | 0,80 | 0,60 |
| SH-03 | Staf program | Mengelola program dan penyaluran | Pelaporan program yang sederhana | 0,70 | 0,55 |
| SH-04 | Verifikator | Memverifikasi transaksi dan meninjau draf laporan | Kejelasan kriteria verifikasi | 0,75 | 0,60 |
| SH-05 | Administrator sistem | Mengelola akun dan keamanan | Stabilitas dan keamanan sistem | 0,60 | 0,55 |
| SH-06 | Donatur | Memantau penggunaan dana | Transparansi penggunaan donasi | 0,80 | 0,40 |
| SH-07 | Masyarakat umum | Mengakses informasi publik | Informasi mudah dipahami | 0,40 | 0,20 |
| SH-08 | Penerima manfaat | Subjek data program | Privasi dan pelindungan data | 0,70 | 0,20 |
| SH-09 | Auditor atau pengawas eksternal | Memeriksa kepatuhan | Keterlacakan data | 0,50 | 0,65 |
| SH-10 | Pengembang modul donasi | Penyedia data pemasukan | Kompatibilitas integrasi | 0,45 | 0,60 |

### 5.6.2 *Power/interest grid*

<figure>
<img
src="media/SRS_Pelaporan_Publik_dan_Transparansi_Dana_v1_3/media/image10.png"
style="width:5.2in;height:3.9in" alt="Power/interest grid" />
<figcaption aria-hidden="true"><p>Power/interest grid</p></figcaption>
</figure>

Batas kuadran adalah 0,5 pada kedua sumbu; nilai tepat 0,5 dimasukkan ke
sisi rendah.

| Kuadran | Pemangku kepentingan | Pendekatan |
|----|----|----|
| *Manage Closely* (pengaruh dan kepentingan tinggi) | SH-01, SH-02, SH-03, SH-04, SH-05 | Libatkan aktif dalam pengambilan keputusan |
| *Keep Satisfied* (pengaruh tinggi, kepentingan rendah) | SH-09, SH-10 | Konsultasi dan jaga kepuasan |
| *Keep Informed* (kepentingan tinggi, pengaruh rendah) | SH-06, SH-08 | Informasikan secara berkala |
| *Monitor* (pengaruh dan kepentingan rendah) | SH-07 | Pantau umpan balik |

### 5.6.3 Matriks RACI

R = *Responsible*, A = *Accountable*, C = *Consulted*, I = *Informed*.
Pembagian ini merupakan **usulan awal** (**AS-06**). Setiap aktivitas
memiliki satu A.

| Aktivitas | Pimpinan | Keuangan | Program | Verifikator | Admin sistem | Publik |
|----|----|----|----|----|----|----|
| Mencatat pemasukan | I | R/A | I | C | \- | \- |
| Mencatat pengeluaran | I | R/A | C | C | \- | \- |
| Mengelola program | A | C | R | I | \- | \- |
| Mencatat penyaluran dana | I | C | R/A | C | \- | \- |
| Verifikasi transaksi | I | C | C | R/A | \- | \- |
| Menyusun laporan | I | R/A | C | C | \- | \- |
| Menyetujui dan memublikasikan laporan | A/R | C | I | C | R (teknis) | I |
| Menanggapi pengaduan publik (tentatif) | A | C | R | C | \- | I |

### 5.6.4 Strategi komunikasi dan *engagement*

| Pemangku kepentingan | Strategi | Media | Frekuensi |
|----|----|----|----|
| Pimpinan | Pelibatan aktif, validasi kebijakan dan lingkup | Rapat, demo | Setiap tahap atau iterasi |
| Staf keuangan, staf program, verifikator | Wawancara kebutuhan, uji coba prototipe | Wawancara, *workshop* | Awal dan tiap iterasi |
| Administrator sistem | Konsultasi teknis dan keamanan | Diskusi teknis | Sesuai kebutuhan |
| Pengembang modul donasi | Koordinasi format dan antarmuka data | Dokumen antarmuka | Awal proyek |
| Donatur dan masyarakat | Pemberitahuan publikasi, kanal umpan balik | Dashboard, pengumuman | Setiap publikasi laporan |
| Penerima manfaat | Penjelasan kebijakan privasi | Informasi tertulis | Saat pendataan |

## 5.7 Daftar pertanyaan untuk pemangku kepentingan

Pertanyaan berikut menjadi dasar wawancara berikutnya. Jawaban dicatat
pada Riwayat Revisi dan memengaruhi butir yang menyebut kodenya.

| Kode | Pertanyaan | Ditujukan kepada |
|----|----|----|
| Q-01 | Apakah fitur pengaduan atau pertanyaan publik termasuk lingkup yang disepakati? | Pimpinan, dosen pembimbing |
| Q-02 | Siapa jabatan yang berwenang menyetujui laporan, dan apakah perlu lebih dari satu tingkat persetujuan? | Pimpinan |
| Q-03 | Bagaimana data pemasukan diperoleh dari modul donasi (impor, antarmuka, atau input manual)? | Tim modul donasi |
| Q-04 | Apakah ada auditor atau pengawas eksternal yang memerlukan akses khusus? | Pimpinan |
| Q-05 | Apakah alur proses bisnis pada 1.3.1 sesuai praktik organisasi? | Staf keuangan, staf program, verifikator |
| Q-06 | Apakah pembuatan atau perubahan program memerlukan persetujuan pihak berwenang? | Pimpinan |
| Q-07 | Bagaimana kebijakan bila penyaluran melebihi saldo tersedia? | Pimpinan, staf keuangan |
| Q-08 | Data penerima manfaat apa saja yang dikumpulkan, dan data apa yang boleh dipublikasikan? | Staf program, pimpinan |
| Q-09 | Jenis bukti apa yang boleh ditampilkan kepada publik dan bagaimana penyamarannya? | Pimpinan |
| Q-10 | Apakah organisasi sudah memiliki kebijakan privasi dan prosedur pelindungan data pribadi? | Pimpinan |
| Q-11 | Apakah prinsip pemisahan tugas pencatat dan verifikator dapat diterapkan dengan jumlah staf yang ada? | Pimpinan, staf keuangan |
| Q-12 | Bagaimana kebijakan koreksi atau penarikan laporan yang sudah dipublikasikan? | Pimpinan |
| Q-13 | Format keluaran laporan apa yang dibutuhkan (PDF, CSV, atau lainnya)? | Pimpinan, pengguna publik |
| Q-14 | Basis data dan lingkungan hosting apa yang akan dipakai atau tersedia di organisasi? | Pimpinan, dosen pembimbing |
| Q-15 | Apakah notifikasi surel diperlukan selain notifikasi pada aplikasi? | Pimpinan, pengguna internal |
| Q-16 | Apakah pencatatan data penerima manfaat, program, dan penyaluran dilakukan di subsistem ini, atau diambil dari subsistem Pendataan dan Verifikasi Penerima Manfaat (Proyek 8) serta Penyaluran Bantuan dan Pemantauan Program (Proyek 9)? | Tim penggabung SRS, kelompok Proyek 8 dan Proyek 9 |
| Q-17 | Berapa lama masa simpan data transaksi, bukti, pengaduan, dan log audit? | Pimpinan |
| Q-18 | Siapa pemilik tampilan bersama (FR umum: tabel dan formulir input; login dan beranda dikerjakan modul autentikasi) pada aplikasi terpadu? | Tim penggabung SRS |

## 5.8 Persetujuan

Setelah ditandatangani, perubahan SRS dicatat pada Riwayat Revisi dan
disepakati secara tertulis.

| Peran | Nama | Tanda tangan | Tanggal |
|----|----|----|----|
| Pihak berwenang organisasi (narasumber) |  |  |  |
| Dosen pembimbing |  |  |  |
| Penyusun | Alifiya Fakhirani Hermawan |  |  |
