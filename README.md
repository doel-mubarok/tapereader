[CHANGELOG-v6.md](https://github.com/user-attachments/files/31397733/CHANGELOG-v6.md)
# Changelog v6 — Tape Reader IPOT

Changelog terkompilasi untuk seluruh versi. Versi terbaru di atas.

---

## v6 — Penyimpanan GitHub

File: `tape-reader-ipot-v6_0_0.html` · Basis: v5

Seluruh mekanisme impor/ekspor dihapus dan diganti penyimpanan langsung ke repo GitHub. Menempel data mengunggah tanggal itu; memilih tanggal di bar filter mengunduhnya. Tidak ada lagi dialog pilih file, tidak ada unduhan, dan tidak ada file salinan bernomor.

### Latar belakang

v5 memakai `<input type="file">` untuk membaca dan `<a download>` untuk menulis. Keduanya wajib membuka dialog dan tidak punya konsep menimpa, sehingga *import all* dan *export all* memunculkan dialog berkali-kali dan pembaruan satu tanggal tetap menghasilkan `tapereader-....json`, `tapereader-... (1).json`, dan seterusnya.

Dua alternatif diuji lebih dulu sebelum arsitektur ini dipilih:

| Yang diuji | Hasil |
|---|---|
| File System Access API di origin `file://` | Izin folder tidak bertahan; dialog muncul tiap sesi di PC |
| Membuka file HTML dari OneDrive di HP | Tidak ter-render sebagai halaman; OneDrive membukanya di penampil dokumen |
| GitHub Pages + REST API di PC dan HP | Baca, tulis, dan timpa berjalan tanpa dialog di kedua perangkat |

Pengukuran pada perangkat sebenarnya: unggah 1,2 MB memakan 3,06 detik di PC dan 3,01 detik di HP; unduh 0,68 dan 0,64 detik. Selisihnya tipis, jadi HP tidak terasa lebih lambat daripada PC.

### Perubahan pada tampilan

**Blok `01` berganti dari "Impor / ekspor data" menjadi "Penyimpanan GitHub".** Isinya baris status berlampu, tombol **Pengaturan** dan **Sinkronkan**, serta formulir berisi pemilik repo, nama repo, folder, dan token. Tombol **Import .json** dan **Export semua tanggal** dihapus.

**Lampu status** menunjukkan keadaan sambungan: hijau berarti semuanya tersinkron, kuning berarti ada tanggal yang belum terunggah atau koneksi sedang putus, merah berarti kredensialnya bermasalah.

**Bar filter tanggal** kini juga memuat tanggal yang ada di repo tapi isinya belum diunduh, ditandai `· belum dimuat`. Memilihnya memicu pengunduhan — inilah pengganti tombol Import.

**Kolom `Ekspor` di blok `04` menjadi `Sinkron`,** dengan empat keadaan: `tersinkron`, `perlu diunggah`, `belum dimuat`, dan `—` bila penyimpanan GitHub belum diatur. Tombol per baris berganti dari **Export** menjadi **Unggah**, dan baris yang belum dimuat mendapat tombol **Muat**.

**Blok `04` juga menampilkan tanggal yang hanya ada di repo,** sehingga seluruh isi repo terlihat tanpa membukanya satu per satu.

### Perubahan pada perilaku

**Menempel data langsung mengunggah.** Setelah pesan "Terbaca N baris…", hasil unggahnya menyusul di pesan yang sama.

**Menghapus data ikut menghapus file di repo.** Tanggal yang datanya habis filenya dihapus di sana, jadi penghapusan sampai ke perangkat lain. Teks konfirmasinya diperbarui agar jelas.

**Cache berkunci sidik jari isi file.** Karena GitHub menurunkan sidik jari itu dari isi filenya, sidik jari yang sama selalu berarti isi yang sama — cache tidak pernah bisa menyajikan versi basi, dan begitu file di repo berubah kuncinya otomatis meleset. Tanggal yang sudah pernah dibuka dan belum berubah tidak diunduh ulang. Salinan yang sidik jarinya sudah tidak ada di repo dibuang otomatis.

**Salinan lokal per tanggal tetap ditulis** seperti pada v5, sebagai lapisan luring. Saat koneksi mati, menempel dan membaca tetap jalan; tanggal yang berubah ditandai `perlu diunggah` dan menyusul saat **Sinkronkan** ditekan.

**Daftar isi repo diambil setelah tampilan pertama muncul,** bukan sebelumnya, supaya membuka tool tidak pernah tertahan menunggu jaringan.

### Tiga keputusan teknis dari hasil uji

**Pembacaan selalu lewat media type raw.** Jalur JSON biasa menolak file di atas 1 MB. Data satu saham ~0,85 MB, jadi hari ramai atau dua saham dalam satu tanggal sudah melewatinya.

**Sidik jari file selalu diambil dari daftar folder,** tidak pernah dari pembacaan per berkas — permintaan per berkas untuk file besar ditolak sebelum sidik jarinya sempat terbaca.

**Hasil penulisan tidak pernah diverifikasi dengan membaca ulang.** Respons penulisan sudah memuat sidik jari baru sebagai bukti. Ini penting: pada uji di HP, satu percobaan sempat terlihat "gagal timpa" padahal penulisannya berhasil — pembacaan sesaat setelah penulisan mendarat di replika yang belum sinkron. Baca-ulang dihapus dari alur, dan gejala itu ikut hilang.

**Penanganan sidik jari basi.** Kalau perangkat lain menimpa file lebih dulu, daftar folder disegarkan sekali lalu penulisan diulang, tanpa memunculkan galat ke pengguna.

### Persiapan sekali saja

1. Repo publik untuk file HTML, aktifkan GitHub Pages di Settings → Pages.
2. Repo **privat** untuk data.
3. Fine-grained token, dibatasi ke repo data saja, izin **Contents: Read and write**.
4. Buka URL Pages, isi blok `01`, tekan **Simpan & periksa**. Ulangi di tiap perangkat.

Token disimpan di perangkat itu saja dan hanya dikirim ke `api.github.com`.

### Yang tidak berubah

Seluruh logika analisis identik dengan v5: penentuan sisi agresor, pengelompokan sapuan, akumulasi dan distribusi, kartu ringkasan, filter broker, dan panel detail. Diverifikasi lewat 46 pemeriksaan paritas terhadap v5 memakai `Contoh.xlsx` dan `ContohEndOfDay.xlsx` — jumlah baris keempat tab, total lot, seluruh angka ringkasan, peta harga, dan peringkat broker semuanya sama persis.

### Pengujian

115 pemeriksaan lulus, tanpa galat runtime:

- **A.** Paritas analitik v5 vs v6 pada data live dan end of day — 46 pemeriksaan
- **B1–B2.** Unggah otomatis setelah menempel, penimpaan tanpa duplikat, dan bukti bahwa tidak ada pembacaan verifikasi
- **B3.** Unduh atas permintaan, lalu sesi berikutnya dilayani cache tanpa unduhan ulang
- **B4.** Sidik jari basi karena perangkat lain menimpa lebih dulu
- **B5.** Luring: data tetap masuk, ditandai, lalu menyusul saat Sinkronkan
- **B6.** Penghapusan ikut sampai ke repo
- **B7.** Token ditolak dan token hanya-baca
- **B8.** Tanpa pengaturan GitHub, tool tetap berjalan penuh
- **B9.** Tidak ada sisa antarmuka impor/ekspor
- **B10.** File di atas 1 MB: jalur raw, sidik jari dari daftar folder, timpa tanpa duplikat

---

## v5 — Ekspor per tanggal & status sinkron

- Ekspor per tanggal dengan nama file deterministik `tapereader-yyyy-mm-dd.json`.
- Impor banyak file sekaligus; baris berkunci sama diperbarui, bukan diduplikasi.
- Format JSON ringkas berbentuk larik (~0,85 MB per hari, dibanding ~1,96 MB sebelumnya).
- Kolom **Ekspor** di blok `04` dengan status `tersinkron` / `belum diekspor`.
- Status memakai tanda tangan isi, bukan stempel waktu. Stempel waktu keliru menandai tanggal sebagai belum diekspor tepat setelah impor. Tanda tangannya ikut menghitung harga, lot, dan nomor order — menempel ulang data end of day di atas data live menghasilkan jumlah baris dan TradeNo yang identik tapi isi berbeda, dan perbedaan itu harus terdeteksi.

## v4.2.2

- Tombol "Hapus semua data" ditiadakan; penghapusan menyeluruh tetap bisa lewat pilihan "semua saham" + "semua tanggal".

## v4.2.1

- Perbaikan alur tambah data.

## v4.2

- Alur tambah data jadi bertahap: tanggal → jenis data → kotak tempel → kembali ke tanggal.
- Kotak tanggal berformat tetap `dd/mm/yyyy` dengan kalender dan navigasi antar bagian memakai tombol panah.
- Drag-and-drop file ke kotak tempel sengaja ditiadakan, karena menjatuhkan file akan membuat browser meninggalkan halaman.
- Kartu data di tab B tidak lagi mengisi tanggal hari ini secara otomatis dan tidak mengingat saham terakhir antar sesi.

## v4.1.6

- Klik kode broker ikut memindahkan tab ke tab yang terkait.

## v4.1.5

- Filter broker membedakan sisi: klik di *Terbanyak HAKA* / *Bid besar* menyaring ke transaksi yang broker itu pembelinya; klik di *Terbanyak HAKI* / *Offer besar* menyaring ke penjualnya.

## v4.1.2

- Saat file dibuka, filter tanggal dan saham selalu mulai dari '-'.

## v4.1.1

- Seluruh ambang penyaring dihapus; keempat tab menampilkan hasil apa adanya.
- Tanggal dan saham wajib dipilih sebelum data ditampilkan, supaya angka ringkasan tidak pernah diam-diam jadi gabungan beberapa hari atau beberapa saham.

## v4.1

- Kartu **Broker** dengan empat peringkat: Terbanyak HAKA, Terbanyak HAKI, Bid besar, Offer besar.
- Filter broker hanya mempersempit keempat tab. Ketiga kartu ringkasan tetap memakai data utuh — kalau ikut menyusut, tidak ada lagi pembanding dan peringkat brokernya runtuh jadi satu baris.

## v4

- Ekspor/impor JSON.
- Panel **Detail transaksi** untuk melihat transaksi pembentuk tiap baris.

## v3

- Dukungan data end of day: kedua nomor order terisi, sisi agresor ditentukan lewat Order Detail.
- Sapuan dipotong berdasarkan nomor order agresor, tidak hanya kerapatan nomor transaksi. Dua order agresor berbeda bisa matching beruntun tanpa transaksi lain menyelip, dan tanpa aturan ini keduanya salah tergabung jadi satu sapuan raksasa.
- Transaksi auction pada data end of day dikenali lewat jam bursa.

## v2

- Penyimpanan otomatis di browser, per tanggal.
- Label tanggal diambil dari kolom isian, bukan dari jam komputer, karena TradeNo dan OrderNo di bursa reset tiap hari.

## v1

- Versi awal: tempel Done Detail, deteksi HAKA/HAKI dari penanda `0`, deteksi sapuan dari kerapatan nomor transaksi, akumulasi dan distribusi per nomor order pasif, kartu tekanan beli–jual, dan peta harga.
