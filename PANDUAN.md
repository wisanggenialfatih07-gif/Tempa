# TEMPA versi unduhan: panduan membuat aplikasi Android dan iPhone

Folder ini berisi TEMPA versi 1.9 yang bisa dipasang di HP di luar claude.ai. Isinya sama dengan versi di claude.ai, dengan beberapa perbedaan di bawah.

## Bedanya dengan versi claude.ai

| | Versi claude.ai | Versi unduhan |
|---|---|---|
| Coach AI, hitung kalori dengan AI, menu dari AI, perintah harian | Jalan dengan AI akun claude.ai | Jalan dengan kunci API milikmu sendiri: Gemini gratis (bawaan) atau Claude berbayar (lihat "AI di versi unduhan") |
| Penyimpanan | Di akun claude.ai, ikut ke perangkat lain | Di HP itu saja, bisa dipakai tanpa internet |
| Notifikasi saat aplikasi tertutup | Tidak bisa | Bisa, di versi aplikasi Android atau iPhone (jam 07.00, 17.00, 21.00 selama misi belum selesai) |
| Jendela sistem layar penuh | Di dalam aplikasi | Di dalam aplikasi |

Semua fitur lain tetap jalan: misi harian, XP dan peringkat, program latihan, mode tulang, kalori makanan Indonesia, progres, tantangan siklus dan tahunan.

**Memindahkan data.** Di versi claude.ai, buka Profil, lalu ketuk "Simpan cadangan data (.json)". Di versi unduhan, buka Profil, lalu ketuk "Pulihkan dari cadangan" dan pilih file itu. Cara yang sama berlaku sebaliknya.

**Jendela sistem di atas aplikasi lain.** Jendela misi layar penuh hanya muncul saat TEMPA sedang dibuka. Saat TEMPA tertutup, yang muncul adalah notifikasi HP biasa. Menampilkan jendela di atas aplikasi lain atau di layar kunci butuh izin khusus yang tidak disediakan aplikasi ini, supaya tidak mengganggu.

## Memperbarui aplikasi setiap ada versi baru

- **Aplikasi web (Pilihan 1):** unggah ulang isi folder `www/` yang baru ke tempat yang sama. Saat dibuka lagi, TEMPA memunculkan pita "Versi baru TEMPA sudah siap" dengan tombol Muat ulang. Data tetap aman.
- **APK Android (Pilihan 2 dan 3):** ganti isi repository atau folder dengan folder baru, bangun lagi APK-nya, lalu pasang di atas aplikasi lama. Data tetap ada selama aplikasi lama tidak dihapus dulu. Pemasangan di atas aplikasi lama hanya berhasil bila kedua APK ditandatangani dengan kunci yang sama, lihat bagian "Kunci tanda tangan tetap".
- **iPhone (Pilihan 4):** salin folder baru, jalankan `npx cap sync ios`, lalu pasang ulang dari Xcode.
- Untuk berjaga-jaga, simpan cadangan data dari Profil sebelum memperbarui.

## Isi folder

- `www/` berisi aplikasinya: halaman, ikon, huruf, dan berkas untuk bekerja tanpa internet.
- `package.json` dan `capacitor.config.json` adalah pengaturan proyek Capacitor, alat yang membungkus halaman menjadi aplikasi Android dan iPhone.
- `assets/` berisi gambar ikon dan layar pembuka.
- `.github/workflows/build-android.yml` dipakai untuk membuat APK Android otomatis di GitHub, tanpa memasang apa pun di komputer.
- `alat/buat-kunci-tanda-tangan.html` adalah pembuat kunci tanda tangan tetap untuk APK. Folder ini tidak perlu diunggah ke GitHub.

## AI di versi unduhan

Di versi unduhan, fitur AI memakai kunci API milikmu sendiri. Ada dua penyedia, dipilih di Profil, bagian "AI dengan kunci API milikmu":

- **Gemini dari Google (bawaan, gratis).** Memakai tingkat gratis Gemini API. Model: Gemini 3.8 Flash (bawaan) atau Gemini 3.1 Flash-Lite (lebih ringan).
- **Claude dari Anthropic (berbayar).** Model: Sonnet 5.5 (bawaan), Haiku 5.5, atau Opus 5.5. Biaya ditagih ke akun Claude Console milikmu.

### Memakai Gemini gratis

1. Buka Google AI Studio di https://aistudio.google.com/apikey dan masuk dengan akun Google. Pemakai Gemini API harus berusia 18 tahun ke atas.
2. Ketuk **Create API key**, lalu salin kuncinya.
3. Di TEMPA, buka Profil, bagian "AI dengan kunci API milikmu". Pastikan Penyedia AI berisi Gemini, tempel kuncinya, ketuk **Simpan kunci**, lalu **Uji kunci**.
4. Bila muncul pesan bahwa kunci belum dibatasi, buka API Keys di Google AI Studio, pilih kuncimu, pilih **Restrict to Gemini API only**, lalu **Restrict key**.

**Batas gratis.** Tingkat gratis punya batas permintaan per menit, per hari, dan jumlah token per menit. Google tidak menuliskan angka pastinya di dokumentasi; angka yang berlaku untukmu ada di halaman batas pemakaian Google AI Studio, dan bisa berubah. Batas dihitung per proyek Google, bukan per kunci, jadi membuat kunci baru di proyek yang sama tidak menambah jatah.

**Saat batas habis.** Google menolak permintaan berikutnya. Di TEMPA, bila Gemini 3.8 Flash kehabisan jatah, aplikasi mencoba Gemini 3.1 Flash-Lite sekali. Bila keduanya habis, muncul pesan jatah habis dan fitur AI berhenti sementara; misi, latihan, kalori manual, dan semua fitur lain tetap jalan. Batas per menit pulih dalam semenit. Batas harian pulih tengah malam waktu Pasifik, yaitu sekitar pukul 15.00 WIB (sekitar 14.00 WIB saat Amerika memakai waktu musim panas).

**Data di tingkat gratis.** Menurut ketentuan Gemini API, Google memakai pertanyaan dan jawaban di tingkat gratis untuk memperbaiki produknya, dan peninjau manusia bisa membaca, memberi catatan, dan memprosesnya setelah dilepas dari akun dan kuncimu. Google meminta pengguna tidak mengirim informasi sensitif, rahasia, atau pribadi ke layanan gratis. Bersama pertanyaanmu, TEMPA ikut mengirim ringkasan profil latihan (seperti umur, berat, target, dan kondisi tulang bila mode tulang aktif). Jadi jangan tulis nama lengkap, alamat, atau riwayat penyakit di Coach AI. Bila tidak nyaman, pakai Claude atau jangan pakai fitur AI.

### Memakai Claude (berbayar)

1. Buat akun di Claude Console (platform.claude.com), isi saldo, lalu buat kunci API.
2. **Pasang batas belanja bulanan di Console** supaya tagihan tidak melewati anggaranmu.
3. Di TEMPA, pilih Penyedia AI Claude, tempel kuncinya, ketuk Simpan kunci, lalu Uji kunci. Bila Sonnet atau Opus menolak sebuah permintaan, aplikasi otomatis meminta jawaban dari model cadangan Anthropic.

### Keamanan kunci

Kunci Gemini dan kunci Claude disimpan terpisah, hanya di HP itu, tidak ikut file cadangan, dan hanya dikirim ke server Google atau Anthropic saat fitur AI dipakai. Jangan menaruh kunci di repository atau mengirimnya lewat obrolan. Bila kunci bocor, hapus di Google AI Studio atau Claude Console lalu buat yang baru.

Sumber resmi: [batas pemakaian](https://ai.google.dev/gemini-api/docs/rate-limits), [harga dan tingkat gratis](https://ai.google.dev/gemini-api/docs/pricing), [ketentuan Gemini API](https://ai.google.dev/gemini-api/terms), [membuat kunci](https://ai.google.dev/gemini-api/docs/api-key).

## Pilihan 1: aplikasi web yang dipasang di layar utama (Android dan iPhone, gratis)

Cara paling mudah untuk kedua jenis HP. Hasilnya ikon TEMPA di layar utama, terbuka layar penuh, dan tetap jalan tanpa internet. Notifikasi saat tertutup tidak tersedia di cara ini.

1. Unggah isi folder `www/` ke layanan hosting gratis, misalnya GitHub Pages atau Netlify (buat akun gratis, lalu seret folder `www` ke halaman unggah Netlify). Halamannya harus memakai alamat `https://`.
2. Buka alamat itu di HP.
   - **Android (Chrome):** ketuk menu titik tiga, lalu "Instal aplikasi" atau "Tambahkan ke layar utama".
   - **iPhone (Safari):** ketuk tombol Bagikan, lalu "Tambah ke Layar Utama".

Catatan: siapa pun yang tahu alamatnya bisa membuka aplikasi itu, tapi data latihanmu tetap tersimpan di HP kamu saja.

## Pilihan 2: APK Android tanpa memasang apa pun (lewat GitHub, gratis)

1. Buat akun GitHub, lalu buat repository baru (boleh privat).
2. Unggah seluruh isi folder ini, termasuk folder `.github` yang tersembunyi.
3. Buka tab **Actions**, pilih "Bangun APK Android", lalu ketuk **Run workflow**. Tunggu sampai selesai (biasanya beberapa menit).
4. Buka hasil run itu, unduh **tempa-apk**, lalu ekstrak untuk mendapat `tempa.apk`.
5. Kirim file APK ke HP Android, buka, dan izinkan "pasang dari sumber tidak dikenal" saat diminta.
6. Saat TEMPA pertama dibuka, izinkan notifikasi supaya pengingat jalan walau aplikasi tertutup.

### Kunci tanda tangan tetap

Tanpa pengaturan tambahan, GitHub membuat APK uji (debug) dengan kunci baru setiap kali, sehingga APK baru tidak bisa dipasang di atas yang lama. Agar setiap APK memakai kunci yang sama:

1. Buka `alat/buat-kunci-tanda-tangan.html` di browser laptop atau HP. Pilih kata sandi sendiri (minimal 10 karakter, tanpa spasi atau tanda kutip), lalu ketuk Buat kunci. Halaman itu mengunduh `tempa-kunci.p12` dan menampilkan teks panjang. Semua dibuat di browsermu, tidak dikirim ke mana pun.
2. Di repository, buka **Settings > Secrets and variables > Actions**, lalu tambahkan dua rahasia: `TEMPA_KEYSTORE_B64` (teks panjang dari halaman tadi) dan `TEMPA_KEY_PASS` (kata sandimu). Tempel sendiri, jangan kirim lewat obrolan, dan jangan unggah file kunci ke repository.
3. Simpan file kunci dan kata sandinya di tempat aman. Bila hilang, pembaruan berikutnya tidak bisa dipasang di atas aplikasi lama.
4. Sekali saja saat pindah dari APK uji ke APK berkunci tetap: simpan cadangan data dari Profil, hapus TEMPA lama, pasang yang baru, lalu pulihkan cadangan.

### Pengingat di HP

- Saat pertama dibuka, izinkan notifikasi. Di Profil ada kartu Pengingat untuk mengirim pengingat uji dan mengizinkan pengingat tepat waktu.
- Bila pengingat telat atau tidak muncul, buka Pengaturan HP > Aplikasi > TEMPA > Baterai > Tanpa batasan. Di Xiaomi, Oppo, Vivo, dan Realme, aktifkan juga Mulai otomatis.
- Buka TEMPA paling tidak sekali dalam dua minggu agar jadwal pengingat diperbarui.
- Tombol kembali di HP menutup jendela misi dulu, lalu kembali ke Hari ini, lalu menyembunyikan aplikasi.

APK debug adalah versi uji. Untuk dibagikan ke banyak orang atau masuk Play Store, perlu versi rilis yang ditandatangani dan akun Google Play Console (biaya sekali bayar 25 dolar AS).

## Pilihan 3: Android lewat Android Studio di komputer

Syarat: Node.js versi 24 atau lebih baru, Android Studio terbaru, dan JDK 21 (sudah ikut di Android Studio).

```
npm install
npx cap add android
npx capacitor-assets generate --android
npx cap sync android
npx cap open android
```

Di Android Studio, sambungkan HP dengan kabel (aktifkan Opsi Pengembang dan USB debugging), lalu tekan tombol Run. Untuk file APK: menu Build, lalu Build APK(s).

## Pilihan 4: aplikasi iPhone

Syarat: komputer **Mac** dengan Xcode terbaru, dan Apple ID.

```
npm install
npx cap add ios
npx capacitor-assets generate --ios
npx cap sync ios
npx cap open ios
```

Di Xcode, pilih tim pengembang (Apple ID kamu) di bagian Signing, sambungkan iPhone, lalu tekan Run.

- Dengan Apple ID gratis, aplikasi bisa dipasang di iPhone sendiri, tapi harus dipasang ulang dari Xcode setiap 7 hari.
- Agar bisa dipasang permanen, dibagikan lewat TestFlight, atau masuk App Store, perlu Apple Developer Program (99 dolar AS per tahun).
- Tanpa Mac, iPhone sebaiknya memakai Pilihan 1.

## Yang sudah dan belum dicek

- Sudah: proyek Android berhasil dibuat dari folder ini dengan Capacitor 9 (termasuk pengaya notifikasi, berkas, dan bagikan), dan halaman aplikasinya lulus semua uji otomatis, termasuk uji data rusak, internet putus, mode ringan, dan versi HP.
- Sudah: APK Android berhasil dibangun otomatis di GitHub Actions.
- Sudah: fitur AI dengan kunci API Gemini dan Claude diuji dengan server tiruan (streaming, jatah gratis habis dan pindah ke Flash-Lite, model cadangan, kunci salah, kunci belum dibatasi, saldo habis, tanpa internet), dan pembuat kunci tanda tangan diuji: hasilnya terbaca oleh keytool dengan alias `tempa` dan bisa menandatangani.
- Belum: panggilan AI sungguhan dengan kunci Gemini atau Claude asli, dan APK berkunci tetap, karena keduanya butuh kunci dan rahasia milikmu.
- Belum: memasang di HP Android atau iPhone sungguhan, dan notifikasi HP sungguhan. Lingkungan tempat aplikasi ini dibuat tidak punya HP atau Mac.
- Bila ada langkah yang gagal, kirim pesan galatnya ke Claude.
