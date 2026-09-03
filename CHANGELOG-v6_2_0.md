# Changelog v6.2.0 — Tape Reader IPOT

Changelog terkompilasi untuk seluruh versi. Versi terbaru di atas.

---

## v6.2.0 — Penyimpanan lokal & pengaman penghapusan

File: `tape-reader-ipot-v6_2_0.html` · Basis: `tape-reader-ipot-v6_1_0.html`

Memperbaiki penyebab file di repo GitHub terhapus sendiri tanpa diminta, dan memindahkan cadangan lokal ke penyimpanan yang kuotanya memadai. Seluruh logika analisis tidak disentuh.

### Masalah yang diperbaiki

Sebuah tanggal yang punya catatan sinkron tetapi tidak punya satu pun baris di perangkat ini bisa berarti dua hal yang bertolak belakang: Anda memang menghapus datanya, atau cadangan lokalnya hilang tanpa Anda minta. v6.1 tidak membedakan keduanya dan selalu menyimpulkan yang pertama — lalu mengirim `DELETE` ke repo.

Cadangan lokal bisa hilang lewat beberapa jalur, dan yang paling sering justru tidak terlihat sebagai kegagalan:

| Jalur | Bagaimana terjadinya |
|---|---|
| Kuota `localStorage` habis | Satu hari perdagangan ramai memakan ±0,85 MB, kuota per origin ±5 MB — penuh dalam 5–6 hari. `setItem()` melempar `QuotaExceededError`, v6.1 menangkapnya dengan sekadar menampilkan peringatan, sementara catatan sinkronnya sudah terlanjur tersimpan |
| Safari iOS | Penyimpanan yang ditulis skrip dibuang otomatis kalau situsnya tujuh hari tidak dikunjungi |
| Membersihkan data situs | `localStorage` dan IndexedDB ikut terhapus |

Rantai kegagalan yang paling merusak berjalan begini: seluruh isi repo ditarik sekaligus setelah konfigurasi ulang → mulai tanggal ke-5 atau ke-6 penulisan cadangan gagal karena kuota, tapi catatan sinkronnya tetap ditulis → sesi berikutnya membaca catatan sinkron yang lengkap dan data yang tidak ada → seluruh tanggal itu dinilai "dihapus di perangkat ini" → **Sinkronkan** menghapus filenya di repo satu per satu, dengan pesan commit `hapus tapereader yyyy-mm-dd`.

Pengujian pembanding mereproduksi persis skenario itu: tiga tanggal diunggah dari perangkat A, cadangan lokalnya dibuang sementara catatan sinkronnya dibiarkan, lalu **Sinkronkan** ditekan. Pada v6.1.0 ketiga file terhapus lewat tiga permintaan `DELETE`. Pada v6.2.0 tidak ada satu pun `DELETE`; ketiganya justru diunduh kembali.

### A. Cadangan lokal pindah ke IndexedDB

Data per tanggal tidak lagi ditulis di `localStorage`.

| | v6.1 (`localStorage`) | v6.2 (IndexedDB) |
|---|---|---|
| Kuota | ±5 MB per origin | Ratusan MB sampai beberapa GB |
| Muat berapa hari | 5–6 hari | Berbulan-bulan |
| Bentuk simpan | String hasil `JSON.stringify` | Objek JS langsung |
| Cara akses | Sinkron | Asinkron |

- Basis data `tapeReaderIPOT` naik dari versi 1 ke versi 2. Store `blobs` (cache isi file, sudah ada sejak v6.1) tetap; store `dates` ditambahkan. `onupgradeneeded` hanya membuat store yang belum ada, jadi pengguna v6.1 naik versi tanpa kehilangan cache-nya.
- Cache dan data kini berbagi satu pegangan koneksi, bukan membuka-tutup basis data tiap operasi.
- Tanggal yang tersimpan di versi sebelumnya **dipindahkan sendiri** saat tool pertama kali dibuka. Kunci di `localStorage` baru dihapus setelah penulisan ke IndexedDB berhasil, sehingga migrasi yang terputus tidak pernah kehilangan data — sisanya ikut pada pembukaan berikutnya. Kunci pengaturan GitHub, yang kebetulan berawalan sama, tidak ikut terbawa.
- `saveDate()` kini mengembalikan Promise dan kegagalannya dilaporkan, bukan ditelan diam-diam.
- Kalau IndexedDB diblokir, tool jatuh ke `localStorage` seperti sebelumnya. Kalau dua-duanya mati, tool tetap berjalan penuh tanpa cadangan lokal — repo yang jadi penyimpanannya.
- `localStorage` sekarang hanya menyimpan tiga hal kecil: catatan sinkron, daftar penghapusan, dan pengaturan GitHub.

Karena pembacaan IndexedDB asinkron, urutan pemuatan dibalik: pengaturan dan catatan dibaca lebih dulu supaya tampilan langsung muncul, isi data menyusul, repo dihubungi paling akhir. Selama jendela itu **Sinkronkan** menolak jalan — kalau tidak, seluruh tanggal akan sempat terbaca sebagai tidak berisi.

### C. Hanya penghapusan yang disengaja boleh menghapus di repo

Ditambahkan daftar penghapusan: nama tanggal dicatat saat tombol **Hapus** di blok `03` mengosongkan sebuah tanggal, dan dicabut begitu tanggal itu berisi lagi atau filenya di repo sudah benar-benar terhapus.

- Tanggal tanpa isi di perangkat ini kini hanya dinilai `perlu dihapus di repo` kalau namanya ada di daftar itu. Selain itu dinilai `belum dimuat` dan diunduh ulang — kalau dugaannya keliru, yang terjadi paling buruk hanyalah satu unduhan yang tidak perlu.
- `ghPush()` memeriksa hal yang sama sekali lagi sebelum menghapus, sehingga jalur unggah tidak bisa menghapus lewat pintu belakang dari pemanggil mana pun.
- Menghapus **sebagian** isi tanggal tetap berujung menimpa file, bukan menghapusnya — hanya tanggal yang benar-benar habis yang dicatat.

### D. Penghapusan massal ditahan dulu

Kalau satu operasi sinkronisasi akan menghapus lebih dari **dua** file tanggal di repo sekaligus, tanggalnya disebutkan satu per satu dan dimintakan persetujuan. Menolak tidak membatalkan sinkronisasi: penghapusannya saja yang dilewati, sisanya tetap diunggah dan diunduh seperti biasa, dan catatan penghapusannya tetap tersimpan sehingga bisa dijalankan lagi kapan pun lewat tombol **Selaraskan** di baris tanggal itu.

Ambangnya sengaja rendah. Menghapus satu-dua tanggal adalah pekerjaan sehari-hari; menghapus banyak tanggal sekaligus hampir tidak pernah disengaja.

### Perubahan pada tampilan

- Ringkasan hasil sinkronisasi bertambah dua keterangan: jumlah file yang dihapus di repo, dan jumlah penghapusan yang ditahan atas permintaan Anda.
- Keterangan tempel (tooltip) keadaan `perlu dihapus di repo` diperjelas: hanya penghapusan lewat tombol **Hapus** yang sampai ke keadaan ini.
- Blok Bantuan bertambah tiga paragraf: perpindahan ke IndexedDB, pembedaan cadangan hilang vs penghapusan disengaja, dan pengaman penghapusan massal.
- Pesan saat penyimpanan tidak tersedia diperbarui — yang hilang bukan hanya ingatan pengaturan, tapi juga cadangan luring.

### Perubahan pada perilaku

- Penulisan cadangan lokal tidak lagi menahan tampilan; kegagalannya kini dilaporkan.
- Menekan **Sinkronkan** dalam sepersekian detik pertama setelah tool dibuka akan ditolak dengan pesan, bukan dijalankan di atas data yang belum lengkap.
- Fungsi `savedDates()` yang tidak pernah dipakai dan terikat `localStorage` dihapus.

### Yang tidak berubah

Seluruh logika analisis: deteksi sisi agresor, pengelompokan sapuan, akumulasi, distribusi, kartu broker, kartu ringkasan, peta harga, filter broker, dan format file di repo. Enam keadaan kolom `Sinkron`, penyelesaian bentrok dengan yang terbaru menang, dan aturan memuat berarti mengganti semuanya tetap seperti v6.1.

### Pengujian

101 pemeriksaan lulus dalam 19 rangkaian, tanpa galat runtime. Harness Node.js + jsdom + fake-indexeddb, dengan repo GitHub tiruan sehingga beberapa "perangkat" bisa berbagi satu repo tanpa jaringan.

- **1–2. Paritas analitis v6.1.0 vs v6.2.0** pada `Contoh.xlsx` dan `ContohEndOfDay.xlsx` — 19 pemeriksaan atas 5.682 baris Done dan 9.422 baris Order: jumlah baris, sapuan HAKA, sapuan HAKI, akumulasi, distribusi, kartu broker, kartu ringkasan, dan tanda tangan isi
- **3.** Data per tanggal benar-benar mendarat di store `dates`, bukan di `localStorage`
- **4.** Kapasitas: dengan kuota 5 MB, v6.1 hanya berhasil menyimpan 13 dari 30 tanggal; v6.2 menyimpan ketiga puluhnya
- **5.** Migrasi `localStorage` → IndexedDB: seluruh baris terbawa, kunci lama bersih, pengaturan GitHub tidak ikut, tidak ada baris ganda
- **6.** Cadangan lokal hilang sementara catatan sinkron bertahan: seluruh tanggal dinilai `belum dimuat`, nol permintaan `DELETE`, file di repo utuh, datanya terunduh kembali
- **7.** Pembanding: v6.1.0 pada skenario yang sama mengosongkan repo lewat tiga `DELETE`
- **8.** Penghapusan yang disengaja tetap sampai ke repo, dan catatannya dicabut setelah tuntas
- **9.** Penghapusan sebagian menimpa file, tidak menghapusnya
- **10.** `ghPush()` dan `ghSyncDate()` menolak menghapus tanggal yang kosong tanpa catatan penghapusan
- **11.** Penghapusan massal: konfirmasi diminta sekali, menyebut jumlah dan setiap tanggalnya; ditolak → nol `DELETE`, catatan tetap tersimpan
- **12.** Disetujui → keempat file terhapus; dua penghapusan (di bawah ambang) → tidak bertanya, tetap dijalankan
- **13.** Sinkron dua arah lintas perangkat: `belum dimuat`, tanggal baru dari perangkat lain, `perlu dimuat ulang`, penghapusan baris ikut sampai
- **14.** Bentrok: versi yang stempel waktunya paling baru menang
- **15.** `dihapus di repo`: perangkat kedua ikut membuang datanya dan cadangan lokalnya, tanpa salah menandainya sebagai penghapusan tertunda
- **16.** Luring lalu menyusul; sinkron ulang tanpa perubahan tidak menimbulkan lalu lintas file sama sekali
- **17.** File 0,85 MB bolak-balik: tanda tangan isi dan seluruh hasil analisis identik
- **18.** Jalan tanpa GitHub; muat ulang membaca cadangan dari IndexedDB; IndexedDB diblokir → jatuh ke `localStorage`; tanpa penyimpanan apa pun analisis tetap jalan
- **19.** **Sinkronkan** ditolak selama cadangan lokal belum selesai dibaca — nol permintaan ke repo

---

## v6.1.0 — Sinkronisasi dua arah

File: `tape-reader-ipot-v6_1_0.html` · Basis: `tape-reader-ipot-v6_0_0.html`

Memperbaiki penyebab data berbeda antar perangkat meskipun sudah disinkronkan. Seluruh logika analisis tidak disentuh.

### Masalah yang diperbaiki

v6 menyimpan satu penanda per tanggal: tanda tangan isi saat terakhir sama dengan repo. Penanda itu hanya bisa menjawab satu pertanyaan — *apakah perangkat ini berubah* — dan tidak pernah *apakah repo berubah*. Akibatnya empat hal saling menguatkan:

| Titik | Perilaku v6 | Akibatnya |
|---|---|---|
| Memilih tanggal di bar filter | Mengunduh hanya kalau tanggal itu belum ada isinya di perangkat ini | Tanggal yang sudah pernah dibuka tidak pernah disegarkan lagi |
| Kolom `Sinkron` | Membandingkan angka lokal dengan catatan lokal | Tetap hijau `tersinkron` padahal file di repo sudah berubah |
| Tombol `Sinkronkan` | Hanya mengunggah, tidak pernah mengunduh | Perangkat yang tertinggal justru menimpa data terbaru di repo |
| Memuat tanggal | Menggabung baris file ke atas baris yang sudah ada | Baris yang dihapus di perangkat lain hidup kembali lalu terunggah balik |

Pengujian pembanding memakai dua perangkat simulasi: perangkat A menempel 5 baris, perangkat B memuatnya, lalu A menambah 4 baris. Pada v6.0.0 perangkat B tetap berhenti di 5 baris berapa kali pun tanggal itu dipilih ulang. Pada v6.1.0 perangkat B ikut menjadi 9 baris.

### Catatan sinkron per tanggal

Catatannya kini berisi tiga hal, bukan satu:

- `sig` — tanda tangan isi tanggal itu saat terakhir sama persis dengan repo
- `sha` — sidik jari **file di repo** pada saat yang sama
- `t` — waktu perubahan terakhir di perangkat ini

Dengan `sha` ikut disimpan, "apakah saya berubah" dan "apakah repo berubah" menjadi dua pertanyaan terpisah, dan arah perpindahan bisa ditentukan sendiri per tanggal. Catatan lama berbentuk v6 tetap terbaca; sidik jarinya dianggap belum diketahui, sehingga tanggal itu diperiksa ulang ke repo saat pertama kali dibuka dan tidak pernah dianggap terkini secara diam-diam.

### Enam keadaan di kolom `Sinkron`

| Keadaan | Artinya | Yang dilakukan saat diselaraskan |
|---|---|---|
| `tersinkron` | Dua sisi tetap | Tidak ada |
| `perlu diunggah` | Hanya perangkat ini yang berubah | Unggah |
| `perlu dimuat ulang` | Hanya repo yang berubah | Muat |
| `bentrok` | Dua-duanya berubah | Yang stempel waktunya paling baru menang |
| `belum dimuat` | Ada di repo, belum pernah diunduh ke sini | Muat |
| `dihapus di repo` | Filenya dihapus perangkat lain, di sini tidak ada perubahan | Ikut dihapus di sini |

### Penyelesaian bentrok: yang terbaru menang

Yang dibandingkan adalah **kapan datanya berubah**, bukan kapan tombolnya ditekan. Waktu itu disimpan sebagai `t` di catatan lokal dan ikut ditulis ke dalam file sebagai `saved`, sehingga kedua sisi memakai satuan yang sama. File tanpa stempel waktu — misalnya sisa ekspor versi lama — dianggap paling tua, supaya data yang ada di tangan tidak pernah kalah oleh file yang umurnya tidak diketahui.

Bentrok muncul terutama setelah menempel data saat luring: perubahan itu tertahan di perangkat, sementara perangkat lain sempat memperbarui tanggal yang sama di repo.

### Memuat berarti mengganti

Satu file memuat seluruh isi satu tanggal, jadi saat tanggal itu dimuat, isinya di perangkat ini dibuang lebih dulu lalu diisi ulang dari file. Penghapusan karenanya ikut sampai ke perangkat lain, bukan hanya sampai ke repo. Tanggal yang filenya dihapus di repo juga ikut dihapus di perangkat ini — tetapi hanya kalau perangkat ini tidak mengubah apa pun sejak terakhir selaras; kalau ada perubahan, datanya justru diunggah kembali.

### Perubahan pada tampilan

- Tombol **Unggah** per baris di blok `04` berganti menjadi **Selaraskan**, karena arahnya kini ditentukan sendiri. Baris yang hanya ada di repo tetap bertombol **Muat**.
- Kolom `Sinkron` bertambah dari tiga keadaan menjadi enam.
- Lampu status di blok `01` merinci arah: berapa perlu diunggah, berapa perlu dimuat, berapa bentrok.
- Bar filter tanggal menandai `· perlu dimuat ulang` dan `· bentrok`, bukan hanya `· belum dimuat`.
- Tombol **Sinkronkan** bekerja dua arah dan melaporkan hasilnya per arah, termasuk berapa bentrok yang dimenangkan sisi mana.
- Teks petunjuk menegaskan bahwa pemilik repo, nama repo, dan folder harus persis sama di semua perangkat.

### Perubahan pada perilaku

- **Memilih tanggal di bar filter selalu menyegarkan daftar isi repo lebih dulu,** bukan hanya saat tanggal itu belum ada di perangkat ini. Ini yang membuat tanggal yang sudah pernah dibuka ikut menyusul.
- **Menempel dan menghapus data juga lewat jalur yang sama,** sehingga tidak pernah lagi menimpa file yang lebih baru tanpa diperiksa.
- **Cache tidak lagi bisa menyajikan versi lama,** karena sidik jari yang dipakai sebagai kuncinya selalu berasal dari daftar folder yang baru disegarkan.

### Yang tidak berubah

Seluruh logika analisis identik dengan v6: penentuan sisi agresor, pengelompokan sapuan, akumulasi dan distribusi, kartu ringkasan, filter broker, dan panel detail. Format file di repo tetap `tapereader-yyyy-mm-dd.json`, dan file yang ditulis v6 tetap terbaca. Tiga keputusan teknis v6 tetap berlaku: pembacaan lewat media type raw, sidik jari selalu dari daftar folder, dan hasil penulisan tidak pernah diverifikasi dengan membaca ulang.

### Pengujian

62 pemeriksaan lulus, tanpa galat runtime:

- **Paritas analitik v6.0.0 vs v6.1.0** pada `Contoh.xlsx` dan `ContohEndOfDay.xlsx` — 22 pemeriksaan: jumlah baris, seluruh angka kartu ringkasan, peta harga, peringkat broker, serta jumlah baris, total lot, dan total nilai keempat tab
- **A.** Dua perangkat pada tanggal yang sama, termasuk tanggal yang sudah pernah dibuka di perangkat kedua
- **B.** Pembanding: v6.0.0 memang berhenti di data lama pada skenario yang sama
- **C.** Bentrok dua arah — versi repo menang, lalu versi lokal menang
- **D.** Penghapusan sampai ke perangkat lain
- **E.** Baris yang dihapus tidak hidup kembali saat dimuat
- **F.** Luring lalu menyusul saat **Sinkronkan** ditekan
- **G.** Cache: tanggal yang tidak berubah tidak diunduh ulang, pembacaan selalu raw, tidak ada baca-ulang verifikasi
- **H.** Tanpa pengaturan GitHub, tool tetap berjalan penuh tanpa satu pun permintaan jaringan
- **I.** Migrasi catatan sinkron v6 → v6.1 tanpa duplikasi baris
- **J.** Tanpa galat runtime
- **K.** File di atas 1 MB: jalur raw, sidik jari dari daftar folder, timpa tanpa duplikat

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
