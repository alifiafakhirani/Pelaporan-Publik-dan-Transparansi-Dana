|  |  |
|----|----|
| **Sistem** | Sistem Informasi Pelaporan Publik dan Transparansi Dana |
| **Versi** | 1.1 (Draf) |
| **Penyusun** | Alifiya Fakhirani Hermawan (Kelompok 10, Business Analyst) |
| **Mata kuliah** | Analisis dan Perancangan Sistem Informasi |
| **Tanggal** | 12 Desember 2026 |

# 1. Pendahuluan

## 1.1 Tujuan

Dokumen ini memuat kebutuhan fungsional (Functional Requirements) sistem
Pelaporan Publik dan Transparansi Dana. Ruang lingkupnya: pencatatan
pemasukan dan pengeluaran, pengelolaan program yang didanai, pencatatan
penyaluran dana, verifikasi transaksi, penyusunan laporan, dan publikasi
informasi keuangan kepada publik.

## 1.2 Konvensi Penyajian

- Karena 12 kolom terlalu lebar untuk satu tabel pada halaman Word,
  setiap FR disajikan sebagai tabel vertikal (atribut → uraian). Bagian
  3 memuat tabel ringkasan seluruh FR.

- Prioritas memakai skala MoSCoW: **Must Have**, **Should Have**,
  **Could Have**.

- Hal yang belum dikonfirmasi ditandai sebagai asumsi **AS-xx** (lihat
  Lampiran) dan dikonfirmasi kepada stakeholder pada tahap elicitation
  (wawancara).

## 1.3 Prinsip yang Berlaku pada Seluruh FR

1.  Publik hanya dapat membaca informasi; publik tidak dapat menambah,
    mengubah, atau menghapus data keuangan.

2.  Data internal dan data publik dipisahkan secara tegas (Bagian 2).

3.  Data pribadi dan dokumen sensitif penerima manfaat tidak ditampilkan
    kepada publik.

4.  Laporan tidak otomatis dipublikasikan; laporan baru tampil di publik
    setelah diverifikasi dan disetujui.

5.  Hanya transaksi berstatus Terverifikasi yang dapat masuk laporan
    final.

# 2. Klasifikasi Data Internal dan Data Publik

| **Data** | **Internal** | **Publik** | **Keterangan** |
|:---|:--:|:--:|:---|
| Transaksi berstatus Menunggu Verifikasi atau Ditolak | Ya | Tidak | Tidak masuk laporan final dan dashboard |
| Transaksi Terverifikasi dalam laporan terpublikasi (tanggal, kategori, program, nominal, keterangan umum) | Ya | Ya | Melalui rincian transaksi aman publik (FR-011) |
| Bukti transaksi asli | Ya | Tidak | Versi publik hanya bila disamarkan dan disetujui (AS-11) |
| Data pribadi dan dokumen penerima manfaat | Ya, sesuai role | Tidak | Publik hanya melihat ringkasan teranonimkan |
| Nama donatur | Ya | Tidak | Publik hanya bila donatur menyetujui (AS-12) |
| Draf laporan, laporan Diajukan atau Ditolak | Ya | Tidak | Hanya laporan Dipublikasikan yang tampil |
| Laporan Dipublikasikan | Ya | Ya | Versi terbaru ditandai |
| Riwayat perubahan data, akun pengguna, hak akses | Ya, sesuai role | Tidak | Hanya baca bagi yang berhak |

# 3. Ringkasan Daftar Functional Requirements

| **ID FR** | **Nama fitur** | **Aktor utama** | **Prioritas** |
|:---|:---|:---|:---|
| FR-002 | Pencatatan pemasukan | Staf keuangan | Must Have |
| FR-003 | Pencatatan pengeluaran | Staf keuangan | Must Have |
| FR-004 | Pengelolaan program | Staf program; pihak berwenang (persetujuan, apabila disyaratkan) | Must Have |
| FR-005 | Pencatatan penyaluran dana | Staf program | Must Have |
| FR-006 | Pengelolaan data penerima manfaat | Staf program | Must Have |
| FR-007 | Verifikasi transaksi | Verifikator | Must Have |
| FR-008 | Penyusunan laporan | Staf keuangan | Must Have |
| FR-009 | Persetujuan dan publikasi laporan | Verifikator, pihak berwenang, administrator sistem | Must Have |
| FR-010 | Dashboard transparansi dana | Publik, donatur | Must Have |
| FR-011 | Riwayat dan bukti transaksi | Publik; staf internal (tampilan lengkap sesuai peran) | Must Have |
| FR-012 | Pencarian dan filter laporan | Publik, staf internal | Should Have |
| FR-013 | Pengaduan publik (tentatif) | Publik, staf program (penanggap), pihak berwenang (eskalasi) | Could Have |
| FR-014 | Jejak audit perubahan data | Sistem (otomatis); administrator sistem dan auditor (melihat) | Must Have |

# 4. Spesifikasi Functional Requirements

Peran pada dokumen ini: Administrator Sistem, Staf Keuangan, Staf
Program, Verifikator, Pihak Berwenang, Auditor (bila ada), dan Publik
(AS-01). Autentikasi (login, logout) dan pengelolaan akun dikerjakan
modul autentikasi oleh kelompok lain dan tidak termasuk dokumen ini;
FR-001 sengaja tidak dipakai.

## A. Pengelolaan Data Keuangan

### FR-002 Pencatatan pemasukan

<table>
<colgroup>
<col style="width: 25%" />
<col style="width: 74%" />
</colgroup>
<thead>
<tr>
<th><p><strong>Atribut</strong></p></th>
<th><p><strong>Uraian</strong></p></th>
</tr>
<tr>
<th><p><strong>ID FR</strong></p></th>
<th><p>FR-002</p></th>
</tr>
<tr>
<th><p><strong>Nama fitur</strong></p></th>
<th><p>Pencatatan pemasukan</p></th>
</tr>
<tr>
<th><p><strong>Deskripsi kebutuhan</strong></p></th>
<th><p>Mencatat, melihat, mengubah, dan membatalkan data dana
masuk</p></th>
</tr>
<tr>
<th><p><strong>Aktor/role</strong></p></th>
<th><p>Staf keuangan</p></th>
</tr>
<tr>
<th><p><strong>Data input</strong></p></th>
<th><p>Tanggal, sumber dana, nominal, kategori, keterangan, berkas
bukti, program tujuan (opsional)</p></th>
</tr>
<tr>
<th><p><strong>Proses sistem</strong></p></th>
<th><p>Validasi data, simpan dengan status Menunggu Verifikasi, catat
pada audit trail</p></th>
</tr>
<tr>
<th><p><strong>Output</strong></p></th>
<th><p>Data pemasukan tersimpan dan tampil pada daftar
pemasukan</p></th>
</tr>
<tr>
<th><p><strong>Aturan validasi</strong></p></th>
<th><p>Nominal lebih dari nol; tanggal tidak melebihi tanggal hari ini;
bukti berformat PDF, JPG, atau PNG dengan ukuran maksimum 5 MB; data
berstatus Terverifikasi tidak dapat diubah langsung</p></th>
</tr>
<tr>
<th><p><strong>Kondisi awal</strong></p></th>
<th><p>Pengguna login sebagai staf keuangan.</p></th>
</tr>
<tr>
<th><p><strong>Kondisi akhir</strong></p></th>
<th><p>Pemasukan tersimpan dan tercatat di audit trail.</p></th>
</tr>
<tr>
<th><p><strong>Prioritas</strong></p></th>
<th><p>Must Have</p></th>
</tr>
<tr>
<th><p><strong>Acceptance criteria</strong></p></th>
<th><p><strong>1. Given</strong> staf keuangan sudah login,
<strong>When</strong> staf menyimpan pemasukan bertanggal hari ini,
sumber “Donasi daring (sintetis)”, nominal 500.000, kategori “Umum”, dan
bukti PDF berukuran 1 MB, <strong>Then</strong> sistem menyimpan data
berstatus Menunggu Verifikasi dan menampilkannya pada daftar
pemasukan.</p>
<p><strong>2. Given</strong> formulir berisi nominal 0 atau bukti
berformat selain PDF, JPG, dan PNG, <strong>When</strong> staf
menyimpan, <strong>Then</strong> sistem menolak dengan pesan yang
menyebut kolom dan alasannya dan tidak menyimpan data.</p>
<p><strong>3. Given</strong> pemasukan berstatus Terverifikasi,
<strong>When</strong> staf mengubah nominal secara langsung,
<strong>Then</strong> sistem mengarahkan ke mekanisme koreksi dan
mencatat koreksi pada audit trail.</p></th>
</tr>
</thead>
<tbody>
</tbody>
</table>

### FR-003 Pencatatan pengeluaran

<table>
<colgroup>
<col style="width: 25%" />
<col style="width: 74%" />
</colgroup>
<thead>
<tr>
<th><p><strong>Atribut</strong></p></th>
<th><p><strong>Uraian</strong></p></th>
</tr>
<tr>
<th><p><strong>ID FR</strong></p></th>
<th><p>FR-003</p></th>
</tr>
<tr>
<th><p><strong>Nama fitur</strong></p></th>
<th><p>Pencatatan pengeluaran</p></th>
</tr>
<tr>
<th><p><strong>Deskripsi kebutuhan</strong></p></th>
<th><p>Mencatat, melihat, mengubah, dan membatalkan data dana keluar
(program maupun operasional)</p></th>
</tr>
<tr>
<th><p><strong>Aktor/role</strong></p></th>
<th><p>Staf keuangan</p></th>
</tr>
<tr>
<th><p><strong>Data input</strong></p></th>
<th><p>Tanggal, nominal, kategori, pihak penerima pembayaran, program
terkait (opsional), keterangan, berkas bukti</p></th>
</tr>
<tr>
<th><p><strong>Proses sistem</strong></p></th>
<th><p>Validasi data, simpan dengan status Menunggu Verifikasi, catat
pada audit trail</p></th>
</tr>
<tr>
<th><p><strong>Output</strong></p></th>
<th><p>Data pengeluaran tersimpan dan tampil pada daftar
pengeluaran</p></th>
</tr>
<tr>
<th><p><strong>Aturan validasi</strong></p></th>
<th><p>Nominal lebih dari nol; bukti wajib dilampirkan; program terkait
harus berstatus aktif; aturan ubah data seperti FR-002</p></th>
</tr>
<tr>
<th><p><strong>Kondisi awal</strong></p></th>
<th><p>Staf keuangan sudah login.</p></th>
</tr>
<tr>
<th><p><strong>Kondisi akhir</strong></p></th>
<th><p>Pengeluaran tersimpan.</p></th>
</tr>
<tr>
<th><p><strong>Prioritas</strong></p></th>
<th><p>Must Have</p></th>
</tr>
<tr>
<th><p><strong>Acceptance criteria</strong></p></th>
<th><p><strong>1. Given</strong> staf keuangan sudah login,
<strong>When</strong> staf menyimpan pengeluaran bernominal 250.000,
kategori “Operasional”, penerima pembayaran “CV Contoh (sintetis)”, dan
bukti JPG, <strong>Then</strong> sistem menyimpan data berstatus
Menunggu Verifikasi dan menampilkannya pada daftar pengeluaran.</p>
<p><strong>2. Given</strong> formulir pengeluaran tanpa berkas bukti,
<strong>When</strong> staf menyimpan, <strong>Then</strong> sistem
menolak dan tidak menyimpan data.</p>
<p><strong>3. Given</strong> program terkait berstatus Nonaktif,
<strong>When</strong> staf memilih program tersebut,
<strong>Then</strong> sistem menolak penyimpanan.</p></th>
</tr>
</thead>
<tbody>
</tbody>
</table>

## B. Program, Penyaluran Dana, dan Penerima Manfaat

### FR-004 Pengelolaan program

<table>
<colgroup>
<col style="width: 25%" />
<col style="width: 74%" />
</colgroup>
<thead>
<tr>
<th><p><strong>Atribut</strong></p></th>
<th><p><strong>Uraian</strong></p></th>
</tr>
<tr>
<th><p><strong>ID FR</strong></p></th>
<th><p>FR-004</p></th>
</tr>
<tr>
<th><p><strong>Nama fitur</strong></p></th>
<th><p>Pengelolaan program</p></th>
</tr>
<tr>
<th><p><strong>Deskripsi kebutuhan</strong></p></th>
<th><p>Mengelola program yang didanai beserta statusnya</p></th>
</tr>
<tr>
<th><p><strong>Aktor/role</strong></p></th>
<th><p>Staf program; pihak berwenang (persetujuan, apabila
disyaratkan)</p></th>
</tr>
<tr>
<th><p><strong>Data input</strong></p></th>
<th><p>Nama program, deskripsi, periode, target dana, status</p></th>
</tr>
<tr>
<th><p><strong>Proses sistem</strong></p></th>
<th><p>Validasi, simpan, ubah status (Aktif, Selesai, Nonaktif), catat
pada audit trail</p></th>
</tr>
<tr>
<th><p><strong>Output</strong></p></th>
<th><p>Daftar dan detail program</p></th>
</tr>
<tr>
<th><p><strong>Aturan validasi</strong></p></th>
<th><p>Nama program unik; tanggal selesai tidak lebih awal dari tanggal
mulai; program yang sudah memiliki transaksi tidak dapat dihapus, hanya
dinonaktifkan</p></th>
</tr>
<tr>
<th><p><strong>Kondisi awal</strong></p></th>
<th><p>Staf program sudah login.</p></th>
</tr>
<tr>
<th><p><strong>Kondisi akhir</strong></p></th>
<th><p>Program tersimpan dan tampil di daftar.</p></th>
</tr>
<tr>
<th><p><strong>Prioritas</strong></p></th>
<th><p>Must Have</p></th>
</tr>
<tr>
<th><p><strong>Acceptance criteria</strong></p></th>
<th><p><strong>1. Given</strong> staf program sudah login,
<strong>When</strong> staf menyimpan program “Bantuan Pendidikan 2026
(sintetis)” dengan periode 1 Januari sampai 31 Desember 2026 dan target
dana 50.000.000, <strong>Then</strong> sistem menyimpan program dan
menampilkannya pada daftar program.</p>
<p><strong>2. Given</strong> nama program yang sama sudah ada,
<strong>When</strong> staf menyimpan program dengan nama tersebut,
<strong>Then</strong> sistem menolak karena nama harus unik.</p>
<p><strong>3. Given</strong> program sudah memiliki transaksi,
<strong>When</strong> staf menghapus program, <strong>Then</strong>
sistem menolak penghapusan, hanya menyediakan pilihan menonaktifkan, dan
mencatat perubahan status pada audit trail.</p></th>
</tr>
</thead>
<tbody>
</tbody>
</table>

### FR-005 Pencatatan penyaluran dana

<table>
<colgroup>
<col style="width: 25%" />
<col style="width: 74%" />
</colgroup>
<thead>
<tr>
<th><p><strong>Atribut</strong></p></th>
<th><p><strong>Uraian</strong></p></th>
</tr>
<tr>
<th><p><strong>ID FR</strong></p></th>
<th><p>FR-005</p></th>
</tr>
<tr>
<th><p><strong>Nama fitur</strong></p></th>
<th><p>Pencatatan penyaluran dana</p></th>
</tr>
<tr>
<th><p><strong>Deskripsi kebutuhan</strong></p></th>
<th><p>Mencatat penyaluran dana kepada program dan/atau penerima
manfaat</p></th>
</tr>
<tr>
<th><p><strong>Aktor/role</strong></p></th>
<th><p>Staf program</p></th>
</tr>
<tr>
<th><p><strong>Data input</strong></p></th>
<th><p>Program, penerima manfaat (opsional), tanggal, nominal, bentuk
penyaluran, berkas bukti</p></th>
</tr>
<tr>
<th><p><strong>Proses sistem</strong></p></th>
<th><p>Validasi, simpan sebagai transaksi pengeluaran berstatus Menunggu
Verifikasi, tautkan ke program</p></th>
</tr>
<tr>
<th><p><strong>Output</strong></p></th>
<th><p>Data penyaluran tersimpan</p></th>
</tr>
<tr>
<th><p><strong>Aturan validasi</strong></p></th>
<th><p>Program wajib dipilih; nominal lebih dari nol; bukti wajib;
nominal tidak melebihi saldo terverifikasi program atau dana yang
tersedia (: kebijakan saldo minus)</p></th>
</tr>
<tr>
<th><p><strong>Kondisi awal</strong></p></th>
<th><p>Tersedia program aktif.</p></th>
</tr>
<tr>
<th><p><strong>Kondisi akhir</strong></p></th>
<th><p>Penyaluran tercatat dan tertaut ke program.</p></th>
</tr>
<tr>
<th><p><strong>Prioritas</strong></p></th>
<th><p>Must Have</p></th>
</tr>
<tr>
<th><p><strong>Acceptance criteria</strong></p></th>
<th><p><strong>1. Given</strong> program aktif dengan saldo
terverifikasi 5.000.000, <strong>When</strong> staf program menyimpan
penyaluran 1.000.000 beserta bukti, <strong>Then</strong> sistem
menyimpan penyaluran yang terhubung ke program dan mencatatnya sebagai
pengeluaran berstatus Menunggu Verifikasi.</p>
<p><strong>2. Given</strong> program dengan saldo terverifikasi
5.000.000, <strong>When</strong> staf menyimpan penyaluran 5.000.001,
<strong>Then</strong> sistem menolak sesuai kebijakan saldo.</p>
<p><strong>3. Given</strong> formulir penyaluran tanpa program,
<strong>When</strong> staf menyimpan, <strong>Then</strong> sistem
menolak dengan pesan bahwa program wajib dipilih.</p></th>
</tr>
</thead>
<tbody>
</tbody>
</table>

### FR-006 Pengelolaan data penerima manfaat

<table>
<colgroup>
<col style="width: 25%" />
<col style="width: 74%" />
</colgroup>
<thead>
<tr>
<th><p><strong>Atribut</strong></p></th>
<th><p><strong>Uraian</strong></p></th>
</tr>
<tr>
<th><p><strong>ID FR</strong></p></th>
<th><p>FR-006</p></th>
</tr>
<tr>
<th><p><strong>Nama fitur</strong></p></th>
<th><p>Pengelolaan data penerima manfaat</p></th>
</tr>
<tr>
<th><p><strong>Deskripsi kebutuhan</strong></p></th>
<th><p>Mengelola data penerima manfaat seminimal mungkin untuk keperluan
pertanggungjawaban penyaluran</p></th>
</tr>
<tr>
<th><p><strong>Aktor/role</strong></p></th>
<th><p>Staf program</p></th>
</tr>
<tr>
<th><p><strong>Data input</strong></p></th>
<th><p>Kode penerima, nama atau inisial, kategori, wilayah (tingkat
umum), status persetujuan publikasi</p></th>
</tr>
<tr>
<th><p><strong>Proses sistem</strong></p></th>
<th><p>Validasi, simpan, tetapkan atribut yang boleh
dipublikasikan</p></th>
</tr>
<tr>
<th><p><strong>Output</strong></p></th>
<th><p>Daftar penerima manfaat (internal) dan versi disamarkan
(publik)</p></th>
</tr>
<tr>
<th><p><strong>Aturan validasi</strong></p></th>
<th><p>Hanya data yang diperlukan yang dikumpulkan (prinsip minimisasi);
data pribadi tampil publik hanya bila ada dasar dan otorisasi (BR-04);
kebutuhan data konkret mengikuti hasil konfirmasi</p></th>
</tr>
<tr>
<th><p><strong>Kondisi awal</strong></p></th>
<th><p>Staf program sudah login.</p></th>
</tr>
<tr>
<th><p><strong>Kondisi akhir</strong></p></th>
<th><p>Data tersimpan; tampilan publik disamarkan.</p></th>
</tr>
<tr>
<th><p><strong>Prioritas</strong></p></th>
<th><p>Must Have</p></th>
</tr>
<tr>
<th><p><strong>Acceptance criteria</strong></p></th>
<th><p><strong>1. Given</strong> staf program menyimpan penerima kode
“PM-001 (sintetis)”, inisial “S.A.”, kategori “Pendidikan”, tanpa
persetujuan publikasi, <strong>When</strong> publik membuka tampilan
publik penyaluran, <strong>Then</strong> tampilan tidak memuat inisial
maupun wilayah rinci penerima tersebut.</p>
<p><strong>2. Given</strong> pengguna publik tanpa login,
<strong>When</strong> pengguna mencoba membuka daftar internal penerima
manfaat, <strong>Then</strong> sistem menolak akses.</p></th>
</tr>
</thead>
<tbody>
</tbody>
</table>

## C. Verifikasi dan Pelaporan

### FR-007 Verifikasi transaksi

<table>
<colgroup>
<col style="width: 25%" />
<col style="width: 74%" />
</colgroup>
<thead>
<tr>
<th><p><strong>Atribut</strong></p></th>
<th><p><strong>Uraian</strong></p></th>
</tr>
<tr>
<th><p><strong>ID FR</strong></p></th>
<th><p>FR-007</p></th>
</tr>
<tr>
<th><p><strong>Nama fitur</strong></p></th>
<th><p>Verifikasi transaksi</p></th>
</tr>
<tr>
<th><p><strong>Deskripsi kebutuhan</strong></p></th>
<th><p>Memeriksa kebenaran dan kelengkapan transaksi sebelum masuk
laporan final</p></th>
</tr>
<tr>
<th><p><strong>Aktor/role</strong></p></th>
<th><p>Verifikator</p></th>
</tr>
<tr>
<th><p><strong>Data input</strong></p></th>
<th><p>Pilihan transaksi, keputusan (Terverifikasi atau Ditolak),
catatan atau alasan</p></th>
</tr>
<tr>
<th><p><strong>Proses sistem</strong></p></th>
<th><p>Menampilkan data dan bukti, menyimpan keputusan, memperbarui
status, mencatat pelaku dan waktu</p></th>
</tr>
<tr>
<th><p><strong>Output</strong></p></th>
<th><p>Status transaksi diperbarui; notifikasi kepada pencatat apabila
ditolak</p></th>
</tr>
<tr>
<th><p><strong>Aturan validasi</strong></p></th>
<th><p>Alasan wajib diisi saat menolak; verifikator tidak dapat
memverifikasi transaksi yang ia catat sendiri (BR-06); status
Terverifikasi hanya dapat dibatalkan melalui koreksi tercatat</p></th>
</tr>
<tr>
<th><p><strong>Kondisi awal</strong></p></th>
<th><p>Ada transaksi berstatus menunggu verifikasi.</p></th>
</tr>
<tr>
<th><p><strong>Kondisi akhir</strong></p></th>
<th><p>Status transaksi diperbarui.</p></th>
</tr>
<tr>
<th><p><strong>Prioritas</strong></p></th>
<th><p>Must Have</p></th>
</tr>
<tr>
<th><p><strong>Acceptance criteria</strong></p></th>
<th><p><strong>1. Given</strong> transaksi berstatus Menunggu Verifikasi
yang dicatat staf keuangan, <strong>When</strong> verifikator memilih
Terverifikasi, <strong>Then</strong> status menjadi Terverifikasi,
pelaku dan waktu tercatat, dan transaksi tersedia untuk laporan.</p>
<p><strong>2. Given</strong> verifikator memilih Ditolak tanpa mengisi
alasan, <strong>When</strong> verifikator menyimpan keputusan,
<strong>Then</strong> sistem menolak dan status transaksi tetap Menunggu
Verifikasi.</p>
<p><strong>3. Given</strong> transaksi yang dicatat oleh pengguna yang
sama dengan verifikator, <strong>When</strong> pengguna tersebut mencoba
memverifikasi, <strong>Then</strong> sistem menolak.</p></th>
</tr>
</thead>
<tbody>
</tbody>
</table>

### FR-008 Penyusunan laporan

<table>
<colgroup>
<col style="width: 25%" />
<col style="width: 74%" />
</colgroup>
<thead>
<tr>
<th><p><strong>Atribut</strong></p></th>
<th><p><strong>Uraian</strong></p></th>
</tr>
<tr>
<th><p><strong>ID FR</strong></p></th>
<th><p>FR-008</p></th>
</tr>
<tr>
<th><p><strong>Nama fitur</strong></p></th>
<th><p>Penyusunan laporan</p></th>
</tr>
<tr>
<th><p><strong>Deskripsi kebutuhan</strong></p></th>
<th><p>Menyusun draf laporan per periode dan/atau per program, lalu
mengajukannya untuk tinjauan</p></th>
</tr>
<tr>
<th><p><strong>Aktor/role</strong></p></th>
<th><p>Staf keuangan</p></th>
</tr>
<tr>
<th><p><strong>Data input</strong></p></th>
<th><p>Jenis laporan, periode, program (opsional), catatan</p></th>
</tr>
<tr>
<th><p><strong>Proses sistem</strong></p></th>
<th><p>Mengambil transaksi Terverifikasi pada periode, menghitung total
masuk, total keluar, dan saldo (BR-03), membentuk draf, mengajukan
draf</p></th>
</tr>
<tr>
<th><p><strong>Output</strong></p></th>
<th><p>Draf laporan berstatus Draf; berstatus Diajukan setelah diajukan
untuk tinjauan</p></th>
</tr>
<tr>
<th><p><strong>Aturan validasi</strong></p></th>
<th><p>Tanggal akhir tidak lebih awal dari tanggal awal; periode tidak
boleh tumpang tindih dengan laporan final berjenis sama untuk lingkup
yang sama; draf kosong tidak dapat diajukan</p></th>
</tr>
<tr>
<th><p><strong>Kondisi awal</strong></p></th>
<th><p>Ada transaksi berstatus terverifikasi.</p></th>
</tr>
<tr>
<th><p><strong>Kondisi akhir</strong></p></th>
<th><p>Draf laporan berstatus diajukan.</p></th>
</tr>
<tr>
<th><p><strong>Prioritas</strong></p></th>
<th><p>Must Have</p></th>
</tr>
<tr>
<th><p><strong>Acceptance criteria</strong></p></th>
<th><p><strong>1. Given</strong> periode Oktober 2026 memiliki transaksi
terverifikasi berupa pemasukan 1.000.000 dan 500.000 serta pengeluaran
400.000, <strong>When</strong> staf keuangan menyusun laporan periode
tersebut, <strong>Then</strong> draf menampilkan total masuk 1.500.000,
total keluar 400.000, dan saldo 1.100.000.</p>
<p><strong>2. Given</strong> periode yang sama memiliki transaksi
berstatus Menunggu Verifikasi, <strong>When</strong> draf disusun,
<strong>Then</strong> transaksi tersebut tidak ikut terhitung.</p>
<p><strong>3. Given</strong> tanggal awal 31 Oktober 2026 dan tanggal
akhir 1 Oktober 2026, <strong>When</strong> staf menyusun laporan,
<strong>Then</strong> sistem menolak.</p>
<p><strong>4. Given</strong> draf tidak memuat transaksi,
<strong>When</strong> staf mengajukan draf, <strong>Then</strong> sistem
menolak.</p></th>
</tr>
</thead>
<tbody>
</tbody>
</table>

### FR-009 Persetujuan dan publikasi laporan

<table>
<colgroup>
<col style="width: 25%" />
<col style="width: 74%" />
</colgroup>
<thead>
<tr>
<th><p><strong>Atribut</strong></p></th>
<th><p><strong>Uraian</strong></p></th>
</tr>
<tr>
<th><p><strong>ID FR</strong></p></th>
<th><p>FR-009</p></th>
</tr>
<tr>
<th><p><strong>Nama fitur</strong></p></th>
<th><p>Persetujuan dan publikasi laporan</p></th>
</tr>
<tr>
<th><p><strong>Deskripsi kebutuhan</strong></p></th>
<th><p>Meninjau, menyetujui, dan memublikasikan laporan, serta menarik
laporan bila diperlukan</p></th>
</tr>
<tr>
<th><p><strong>Aktor/role</strong></p></th>
<th><p>Verifikator, pihak berwenang, administrator sistem</p></th>
</tr>
<tr>
<th><p><strong>Data input</strong></p></th>
<th><p>Draf laporan, keputusan (Setuju atau Tolak), catatan</p></th>
</tr>
<tr>
<th><p><strong>Proses sistem</strong></p></th>
<th><p>Peninjauan oleh verifikator; persetujuan pihak berwenang;
publikasi; penarikan (unpublish) dengan alasan; revisi sebagai versi
baru</p></th>
</tr>
<tr>
<th><p><strong>Output</strong></p></th>
<th><p>Laporan berstatus Disetujui, Dipublikasikan, atau Ditarik; versi
laporan tersimpan</p></th>
</tr>
<tr>
<th><p><strong>Aturan validasi</strong></p></th>
<th><p>Laporan hanya dapat dipublikasikan setelah disetujui pihak
berwenang (BR-02); penolakan wajib beralasan; laporan terpublikasi tidak
dapat diubah, hanya direvisi sebagai versi baru (BR-07)</p></th>
</tr>
<tr>
<th><p><strong>Kondisi awal</strong></p></th>
<th><p>Draf laporan berstatus diajukan.</p></th>
</tr>
<tr>
<th><p><strong>Kondisi akhir</strong></p></th>
<th><p>Laporan tampil di publik.</p></th>
</tr>
<tr>
<th><p><strong>Prioritas</strong></p></th>
<th><p>Must Have</p></th>
</tr>
<tr>
<th><p><strong>Acceptance criteria</strong></p></th>
<th><p><strong>1. Given</strong> laporan berstatus Diajukan yang belum
disetujui, <strong>When</strong> publik membuka dashboard,
<strong>Then</strong> laporan tidak tampil.</p>
<p><strong>2. Given</strong> laporan yang sudah disetujui pihak
berwenang, <strong>When</strong> laporan dipublikasikan,
<strong>Then</strong> laporan tampil di dashboard dalam waktu maksimal 1
menit.</p>
<p><strong>3. Given</strong> pihak berwenang menolak draf tanpa alasan,
<strong>When</strong> keputusan disimpan, <strong>Then</strong> sistem
menolak dan draf tetap berstatus Diajukan.</p>
<p><strong>4. Given</strong> laporan terpublikasi, <strong>When</strong>
pihak berwenang menarik laporan dengan alasan, <strong>Then</strong>
laporan tidak lagi tampil di publik dan penarikan tercatat; revisi
dibuat sebagai versi baru dan versi lama diarsipkan.</p></th>
</tr>
</thead>
<tbody>
</tbody>
</table>

## D. Dashboard dan Layanan Publik

FR-010 sampai FR-012 bersifat hanya baca dan tidak memerlukan login.
FR-013 (tentatif) hanya memungkinkan publik mengirim pesan dan tidak
mengubah data keuangan.

### FR-010 Dashboard transparansi dana

<table>
<colgroup>
<col style="width: 25%" />
<col style="width: 74%" />
</colgroup>
<thead>
<tr>
<th><p><strong>Atribut</strong></p></th>
<th><p><strong>Uraian</strong></p></th>
</tr>
<tr>
<th><p><strong>ID FR</strong></p></th>
<th><p>FR-010</p></th>
</tr>
<tr>
<th><p><strong>Nama fitur</strong></p></th>
<th><p>Dashboard transparansi dana</p></th>
</tr>
<tr>
<th><p><strong>Deskripsi kebutuhan</strong></p></th>
<th><p>Halaman publik berisi ringkasan dana berdasarkan data laporan
yang telah dipublikasikan</p></th>
</tr>
<tr>
<th><p><strong>Aktor/role</strong></p></th>
<th><p>Publik, donatur</p></th>
</tr>
<tr>
<th><p><strong>Data input</strong></p></th>
<th><p>Pilihan periode atau program (opsional)</p></th>
</tr>
<tr>
<th><p><strong>Proses sistem</strong></p></th>
<th><p>Mengambil ringkasan dari laporan terpublikasi dan menampilkan
total, saldo, dan grafik</p></th>
</tr>
<tr>
<th><p><strong>Output</strong></p></th>
<th><p>Total pemasukan, total pengeluaran, saldo, daftar program, grafik
tren, waktu pembaruan terakhir</p></th>
</tr>
<tr>
<th><p><strong>Aturan validasi</strong></p></th>
<th><p>Hanya data terverifikasi dan terpublikasi yang tampil; tanpa data
pribadi</p></th>
</tr>
<tr>
<th><p><strong>Kondisi awal</strong></p></th>
<th><p>Ada laporan terpublikasi.</p></th>
</tr>
<tr>
<th><p><strong>Kondisi akhir</strong></p></th>
<th><p>Ringkasan sesuai filter tampil.</p></th>
</tr>
<tr>
<th><p><strong>Prioritas</strong></p></th>
<th><p>Must Have</p></th>
</tr>
<tr>
<th><p><strong>Acceptance criteria</strong></p></th>
<th><p><strong>1. Given</strong> terdapat laporan terpublikasi,
<strong>When</strong> pengguna membuka dashboard tanpa login,
<strong>Then</strong> sistem menampilkan total pemasukan, total
pengeluaran, saldo, daftar program, grafik tren, dan waktu pembaruan
terakhir.</p>
<p><strong>2. Given</strong> angka pada laporan terpublikasi,
<strong>When</strong> pengguna membuka dashboard untuk periode yang
sama, <strong>Then</strong> angka dashboard sama dengan angka
laporan.</p>
<p><strong>3. Given</strong> belum ada laporan terpublikasi pada periode
terpilih, <strong>When</strong> pengguna memilih periode tersebut,
<strong>Then</strong> sistem menampilkan pesan informatif.</p></th>
</tr>
</thead>
<tbody>
</tbody>
</table>

### FR-011 Riwayat dan bukti transaksi

<table>
<colgroup>
<col style="width: 25%" />
<col style="width: 74%" />
</colgroup>
<thead>
<tr>
<th><p><strong>Atribut</strong></p></th>
<th><p><strong>Uraian</strong></p></th>
</tr>
<tr>
<th><p><strong>ID FR</strong></p></th>
<th><p>FR-011</p></th>
</tr>
<tr>
<th><p><strong>Nama fitur</strong></p></th>
<th><p>Riwayat dan bukti transaksi</p></th>
</tr>
<tr>
<th><p><strong>Deskripsi kebutuhan</strong></p></th>
<th><p>Menampilkan daftar transaksi terverifikasi beserta bukti yang
boleh dilihat publik</p></th>
</tr>
<tr>
<th><p><strong>Aktor/role</strong></p></th>
<th><p>Publik; staf internal (tampilan lengkap sesuai peran)</p></th>
</tr>
<tr>
<th><p><strong>Data input</strong></p></th>
<th><p>Pilihan transaksi, filter periode atau program</p></th>
</tr>
<tr>
<th><p><strong>Proses sistem</strong></p></th>
<th><p>Mengambil transaksi terverifikasi, menerapkan penyamaran data
sensitif pada bukti publik</p></th>
</tr>
<tr>
<th><p><strong>Output</strong></p></th>
<th><p>Daftar riwayat; bukti (setelah penyamaran) dapat dilihat atau
diunduh</p></th>
</tr>
<tr>
<th><p><strong>Aturan validasi</strong></p></th>
<th><p>Bukti publik tidak memuat data pribadi (nomor rekening,
identitas) tanpa otorisasi; kebijakan tampilan bukti mengikuti</p></th>
</tr>
<tr>
<th><p><strong>Kondisi awal</strong></p></th>
<th><p>Tersedia transaksi terverifikasi.</p></th>
</tr>
<tr>
<th><p><strong>Kondisi akhir</strong></p></th>
<th><p>Riwayat dan bukti tampil.</p></th>
</tr>
<tr>
<th><p><strong>Prioritas</strong></p></th>
<th><p>Must Have</p></th>
</tr>
<tr>
<th><p><strong>Acceptance criteria</strong></p></th>
<th><p><strong>1. Given</strong> terdapat transaksi Menunggu Verifikasi
dan Terverifikasi, <strong>When</strong> publik membuka riwayat
transaksi, <strong>Then</strong> hanya transaksi Terverifikasi yang
tampil.</p>
<p><strong>2. Given</strong> bukti transfer yang memuat nomor rekening
“1234567890 (sintetis)”, <strong>When</strong> publik membuka bukti,
<strong>Then</strong> nomor rekening dan identitas pada bukti
tersamarkan.</p>
<p><strong>3. Given</strong> bukti yang tidak boleh ditampilkan kepada
publik, <strong>When</strong> publik membuka transaksi tersebut,
<strong>Then</strong> hanya keterangan transaksi yang tampil.</p>
<p><strong>4. Given</strong> staf internal yang berhak,
<strong>When</strong> staf membuka riwayat transaksi,
<strong>Then</strong> riwayat perubahan transaksi tampil.</p></th>
</tr>
</thead>
<tbody>
</tbody>
</table>

### FR-012 Pencarian dan filter laporan

<table>
<colgroup>
<col style="width: 25%" />
<col style="width: 74%" />
</colgroup>
<thead>
<tr>
<th><p><strong>Atribut</strong></p></th>
<th><p><strong>Uraian</strong></p></th>
</tr>
<tr>
<th><p><strong>ID FR</strong></p></th>
<th><p>FR-012</p></th>
</tr>
<tr>
<th><p><strong>Nama fitur</strong></p></th>
<th><p>Pencarian dan filter laporan</p></th>
</tr>
<tr>
<th><p><strong>Deskripsi kebutuhan</strong></p></th>
<th><p>Mencari dan menyaring laporan berdasarkan periode, program, dan
jenis</p></th>
</tr>
<tr>
<th><p><strong>Aktor/role</strong></p></th>
<th><p>Publik, staf internal</p></th>
</tr>
<tr>
<th><p><strong>Data input</strong></p></th>
<th><p>Kata kunci, rentang periode, program, jenis laporan</p></th>
</tr>
<tr>
<th><p><strong>Proses sistem</strong></p></th>
<th><p>Menyaring laporan terpublikasi (publik) atau semua status
(internal)</p></th>
</tr>
<tr>
<th><p><strong>Output</strong></p></th>
<th><p>Daftar laporan sesuai kriteria dan tombol unduh</p></th>
</tr>
<tr>
<th><p><strong>Aturan validasi</strong></p></th>
<th><p>Rentang tanggal valid; hasil kosong menampilkan pesan
informatif</p></th>
</tr>
<tr>
<th><p><strong>Kondisi awal</strong></p></th>
<th><p>Tersedia laporan terpublikasi.</p></th>
</tr>
<tr>
<th><p><strong>Kondisi akhir</strong></p></th>
<th><p>Daftar laporan sesuai kriteria tampil.</p></th>
</tr>
<tr>
<th><p><strong>Prioritas</strong></p></th>
<th><p>Should Have</p></th>
</tr>
<tr>
<th><p><strong>Acceptance criteria</strong></p></th>
<th><p><strong>1. Given</strong> terdapat laporan terpublikasi untuk
beberapa periode dan program, <strong>When</strong> pengguna mengisi
filter periode dan program, <strong>Then</strong> hasil hanya memuat
laporan yang sesuai seluruh filter.</p>
<p><strong>2. Given</strong> laporan berstatus Draf,
<strong>When</strong> publik mencari laporan tersebut,
<strong>Then</strong> laporan tidak ditemukan.</p>
<p><strong>3. Given</strong> filter yang tidak cocok dengan laporan mana
pun, <strong>When</strong> pengguna mencari, <strong>Then</strong>
sistem menampilkan pesan informatif.</p></th>
</tr>
</thead>
<tbody>
</tbody>
</table>

### FR-013 Pengaduan publik (tentatif)

<table>
<colgroup>
<col style="width: 25%" />
<col style="width: 74%" />
</colgroup>
<thead>
<tr>
<th><p><strong>Atribut</strong></p></th>
<th><p><strong>Uraian</strong></p></th>
</tr>
<tr>
<th><p><strong>ID FR</strong></p></th>
<th><p>FR-013</p></th>
</tr>
<tr>
<th><p><strong>Nama fitur</strong></p></th>
<th><p>Pengaduan publik (tentatif)</p></th>
</tr>
<tr>
<th><p><strong>Deskripsi kebutuhan</strong></p></th>
<th><p>Publik mengirim pertanyaan atau pengaduan terkait laporan; staf
menanggapi</p></th>
</tr>
<tr>
<th><p><strong>Aktor/role</strong></p></th>
<th><p>Publik, staf program (penanggap), pihak berwenang
(eskalasi)</p></th>
</tr>
<tr>
<th><p><strong>Data input</strong></p></th>
<th><p>Nama (opsional), surel atau kontak (opsional), isi pesan, tautan
laporan terkait (opsional)</p></th>
</tr>
<tr>
<th><p><strong>Proses sistem</strong></p></th>
<th><p>Validasi, simpan dengan nomor tiket, penugasan, tanggapan,
perubahan status</p></th>
</tr>
<tr>
<th><p><strong>Output</strong></p></th>
<th><p>Nomor tiket dan status tanggapan</p></th>
</tr>
<tr>
<th><p><strong>Aturan validasi</strong></p></th>
<th><p>Isi pesan wajib dan maksimum 1.000 karakter; perlindungan dari
pengiriman otomatis (CAPTCHA atau pembatasan frekuensi)</p></th>
</tr>
<tr>
<th><p><strong>Kondisi awal</strong></p></th>
<th><p>Lingkup fitur disepakati (q-01).</p></th>
</tr>
<tr>
<th><p><strong>Kondisi akhir</strong></p></th>
<th><p>Tiket tercatat dan tertanggapi.</p></th>
</tr>
<tr>
<th><p><strong>Prioritas</strong></p></th>
<th><p>Could Have</p></th>
</tr>
<tr>
<th><p><strong>Acceptance criteria</strong></p></th>
<th><p><strong>1. Given</strong> fitur pengaduan disepakati dan aktif,
<strong>When</strong> publik mengirim pesan berisi 200 karakter tanpa
mengisi nama, <strong>Then</strong> sistem menyimpan pesan dan
menampilkan nomor tiket.</p>
<p><strong>2. Given</strong> isi pesan kosong atau lebih dari 1.000
karakter, <strong>When</strong> publik mengirim, <strong>Then</strong>
sistem menolak.</p>
<p><strong>3. Given</strong> tiket pengaduan yang sudah terbit,
<strong>When</strong> staf program menanggapi dan memperbarui status,
<strong>Then</strong> status dan tanggapan tersimpan dan dapat dilihat
pengirim melalui nomor tiket.</p></th>
</tr>
</thead>
<tbody>
</tbody>
</table>

## E. Jejak Audit

### FR-014 Jejak audit perubahan data

<table>
<colgroup>
<col style="width: 25%" />
<col style="width: 74%" />
</colgroup>
<thead>
<tr>
<th><p><strong>Atribut</strong></p></th>
<th><p><strong>Uraian</strong></p></th>
</tr>
<tr>
<th><p><strong>ID FR</strong></p></th>
<th><p>FR-014</p></th>
</tr>
<tr>
<th><p><strong>Nama fitur</strong></p></th>
<th><p>Jejak audit perubahan data</p></th>
</tr>
<tr>
<th><p><strong>Deskripsi kebutuhan</strong></p></th>
<th><p>Mencatat setiap perubahan data penting agar dapat ditelusuri
(BR-05)</p></th>
</tr>
<tr>
<th><p><strong>Aktor/role</strong></p></th>
<th><p>Sistem (otomatis); administrator sistem dan auditor
(melihat)</p></th>
</tr>
<tr>
<th><p><strong>Data input</strong></p></th>
<th><p>Peristiwa perubahan (tambah, ubah, hapus, verifikasi,
persetujuan, publikasi)</p></th>
</tr>
<tr>
<th><p><strong>Proses sistem</strong></p></th>
<th><p>Menyimpan pelaku, waktu, objek, nilai lama, nilai baru,
alasan</p></th>
</tr>
<tr>
<th><p><strong>Output</strong></p></th>
<th><p>Daftar log yang dapat dicari dan disaring</p></th>
</tr>
<tr>
<th><p><strong>Aturan validasi</strong></p></th>
<th><p>Log tidak dapat diubah atau dihapus oleh pengguna
aplikasi</p></th>
</tr>
<tr>
<th><p><strong>Kondisi awal</strong></p></th>
<th><p>Pengguna login sebagai administrator atau auditor.</p></th>
</tr>
<tr>
<th><p><strong>Kondisi akhir</strong></p></th>
<th><p>Log dapat ditelusuri tanpa dapat diubah.</p></th>
</tr>
<tr>
<th><p><strong>Prioritas</strong></p></th>
<th><p>Must Have</p></th>
</tr>
<tr>
<th><p><strong>Acceptance criteria</strong></p></th>
<th><p><strong>1. Given</strong> staf keuangan mengubah nominal
pemasukan dari 500.000 menjadi 600.000 melalui koreksi beralasan,
<strong>When</strong> administrator membuka log, <strong>Then</strong>
log memuat pelaku, waktu, objek, nilai lama 500.000, nilai baru 600.000,
dan alasan.</p>
<p><strong>2. Given</strong> perubahan pada pemasukan, pengeluaran,
program, penyaluran, dan laporan, <strong>When</strong> administrator
menyaring log berdasarkan objek, <strong>Then</strong> setiap perubahan
tersebut menghasilkan satu atau lebih entri log lengkap.</p>
<p><strong>3. Given</strong> pengguna aplikasi mencoba mengubah atau
menghapus entri log, <strong>When</strong> pengguna menyimpan perubahan,
<strong>Then</strong> sistem menolak.</p></th>
</tr>
</thead>
<tbody>
</tbody>
</table>

# Lampiran. Daftar Asumsi yang Perlu Dikonfirmasi

Asumsi berikut disusun berdasarkan ruang lingkup proyek, bukan hasil
wawancara, dan perlu dikonfirmasi kepada stakeholder.

| **Kode** | **Asumsi** | **Terkait** |
|:---|:---|:---|
| AS-01 | Role terdiri atas Administrator Sistem, Staf Keuangan, Staf Program, Verifikator, dan Pihak Berwenang; setiap akun memiliki satu role. | Seluruh FR; peran disediakan modul autentikasi |
| AS-02 | Bukti berformat PDF, JPG, atau PNG, maksimal 5 MB per berkas dan 5 berkas per transaksi. | FR-002, FR-003, FR-005 |
| AS-03 | Akun terkunci 15 menit setelah 5 kali gagal login berturut-turut. | Modul autentikasi (kelompok lain) |
| AS-04 | Sesi berakhir setelah 30 menit tanpa aktivitas. | Modul autentikasi (kelompok lain) |
| AS-05 | Mata uang Rupiah dan zona waktu WIB. | FR-002, FR-014 |
| AS-06 | Laporan memerlukan satu tingkat persetujuan Pihak Berwenang setelah ditinjau Verifikator. | FR-009 |
| AS-07 | Pencatat dan verifikator suatu transaksi tidak boleh orang yang sama. | FR-007 |
| AS-08 | Transaksi Terverifikasi tidak diubah langsung; koreksi mengembalikannya ke Menunggu Verifikasi. | FR-002, FR-003 |
| AS-09 | Saldo awal periode adalah saldo akhir terverifikasi periode sebelumnya; nilai saldo awal pertama perlu dikonfirmasi. | FR-008 |
| AS-10 | Satu transaksi terhubung ke maksimal satu program. | FR-004 |
| AS-11 | Bukti asli tidak ditampilkan di publik; hanya versi disamarkan yang disetujui. | FR-002, FR-011 |
| AS-12 | Nama donatur tidak ditampilkan di publik kecuali donatur menyetujui. | FR-011 |
| AS-13 | Target waktu: dashboard dimuat 3 detik untuk 100 pengguna bersamaan; laporan tampil di publik dalam 1 menit setelah publikasi. | FR-009, FR-010 |
| AS-14 | Rentang maksimal satu laporan adalah 12 bulan. | FR-008 |
| AS-15 | Data pemasukan diinput manual; integrasi dengan modul donasi belum ditetapkan. | FR-002 |
| AS-16 | Program tampil di publik apabila ditandai oleh Staf Program; kebutuhan persetujuan program belum ditentukan. | FR-004, FR-010 |
| AS-17 | Program berstatus Selesai tidak dapat kembali Aktif tanpa persetujuan Pihak Berwenang. | FR-004 |
