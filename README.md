# MyPortfolio Mobile

[![CI](https://github.com/lammsann/myportofolio_mobile/actions/workflows/main.yaml/badge.svg)](https://github.com/lammsann/myportofolio_mobile/actions/workflows/main.yaml)

- **Nama**: Ghulam Muhammad Ihsan
- **NPM**: 2506656766
- **Kelas**: PBP B
- **Repositori Backend Django**: https://github.com/lammsann/myportofolio
- **URL Backend API (PWS)**: https://ghulam-muhammad-myportofolio.pws.cs.ui.ac.id

## Cara Menjalankan Proyek

1. Pastikan Flutter SDK sudah terpasang (`flutter doctor`).
2. Masuk ke direktori proyek dan unduh dependensi:

   ```bash
   flutter pub get
   ```

3. Generate berkas serialisasi JSON (`*.g.dart`):

   ```bash
   dart run build_runner build --delete-conflicting-outputs
   ```

4. Jalankan aplikasi terhadap backend lokal (`http://localhost:8000` untuk Chrome, atau default `http://10.0.2.2:8000` untuk Android Emulator) maupun backend yang sudah di-deploy di PWS:

   ```bash
   # Target Chrome dengan backend Django lokal
   flutter run -d chrome --dart-define=API_BASE_URL=http://localhost:8000

   # Target Chrome atau perangkat lain dengan backend PWS
   flutter run -d chrome --dart-define=API_BASE_URL=[https://ghulam-muhammad-myportofolio.pws.cs.ui.ac.id](https://ghulam-muhammad-myportofolio.pws.cs.ui.ac.id)
   ```

---

### Tugas 7

1. Widget tree itu struktur hierarki yang bentuknya tree, yang merepresentasikan seluruh elemen user interface di aplikasi. Hampir segala sesuatu di Flutter itu widget. Parent widget gunanya sebagai container yang mengatur posisi, constraint, dll dari widget di dalamnya, bisa punya satu anak atau lebih. Child widget yang menerima constraint atau context dari parentnya lalu nentuin sendiri ukuran dan render di posisi yang ditentuin parent.
2. - **MaterialApp:** Widget utama yang membungkus aplikasi. Berfungsi untuk mengatur konfigurasi global seperti judul aplikasi (`title`), tema warna (`theme`), dan halaman awal (`home`).
   - **Scaffold:** Menyediakan kerangka struktur visual dasar halaman standar Material Design yang mencakup bagian atas (`appBar`) dan konten utama (`body`).
   - **AppBar:** Menampilkan bilah navigasi di bagian atas layar aplikasi yang memuat judul teks `'MyPortfolio'` dengan latar belakang warna utama.
   - **Text:** Digunakan untuk merender dan menampilkan teks ke layar (seperti judul aplikasi, teks sambutan, label NPM, nama, kelas, hingga nama tombol menu).
   - **Padding:** Memberikan jarak atau ruang kosong (`padding`) di sekeliling widget anaknya agar tampilan tidak terlalu menepi.
   - **Column:** Menyusun sekumpulan widget anak secara vertikal (dari atas ke bawah).
   - **Row:** Menyusun sekumpulan widget anak secara horizontal (dari kiri ke kanan)—digunakan untuk menampilkan tiga kartu informasi (`InfoCard`) secara sejajar.
   - **SizedBox:** Memberikan jarak kosong dengan tinggi atau lebar yang spesifik (misalnya untuk memberi jarak antar elemen secara vertikal).
   - **Center:** Mengatur posisi widget anaknya agar berada tepat di tengah (_center alignment_) secara horizontal maupun vertikal.
   - **GridView (melalui `GridView.count`):** Menampilkan daftar item dalam bentuk tata letak kisi-kisi (grid) 3 kolom dengan pengaturan jarak antar elemen yang teratur.
   - **Card:** Wadah bergaya Material Design yang memberikan efek elevasi atau bayangan tipis di sekelilingnya.
   - **Container:** Komponen kotak serbaguna yang digunakan untuk mengatur ukuran (lebar/tinggi), dekorasi, dan padding dari widget di dalamnya.
   - **Material:** Menyediakan fondasi visual Material Design, memungkinkan pengaturan warna latar belakang kustom (`color`) dan sudut melengkung (`borderRadius`).
   - **InkWell:** Menambahkan area interaktif sentuhan dengan efek visual ripple ketika ditekan (`onTap`), yang diimplementasikan untuk memicu aksi seperti menampilkan `SnackBar`.
   - **Icon:** Menampilkan simbol ikon grafis (seperti ikon sekolah, tombol tambah, dan tombol logout).
   - **MyApp:** Kelas utama turunan `StatelessWidget` yang berfungsi sebagai akar aplikasi untuk menginisialisasi `MaterialApp`.
   - **MyHomePage:** Kelas turunan `StatelessWidget` yang merepresentasikan halaman utama aplikasi, memuat struktur informasi profil (`InfoCard`) serta grid tombol menu (`ItemCard`).
   - **InfoCard:** Widget kustom berupa kartu terstruktur yang berfungsi menampilkan label informasi beserta isinya (seperti data NPM, Nama, dan Kelas) secara berdampingan.
   - **ItemCard:** Widget kustom yang merepresentasikan kartu menu interaktif di dalam grid (misalnya tombol "Lihat Education", "Tambah Education", dan "Logout") lengkap dengan ikon, warna latar belakang, dan aksi ketika diklik.
3. `MaterialApp` fungsinya sebagai widget container di tingkat aplikasi yang menyediakan berbagai _core service_ standar Material Design. Umumnya digunakan sebagai _root widget_ karena komponen Material di bawahnya bergantung pada konteks dan `InheritedWidget` yang disediakan oleh `MaterialApp`. Jika tidak menjadi _root widget_, maka _child widget_-nya tidak bisa mengakses layanan tersebut.
4. `StatelessWidget` sifatnya _immutable_, atributnya `final`, dan tidak dapat mengubah datanya sendiri secara dinamis setelah ditampilkan. Kalau `StatefulWidget` sifatnya _mutable_, punya objek bertipe `State` yang dapat menyimpan data yang berubah-ubah selama aplikasi berjalan serta bisa melakukan _rebuild_. `StatelessWidget` dipakai ketika komponen hanya menampilkan informasi yang tetap dan tidak perlu mengubah _state_ lokalnya secara dinamis, sedangkan `StatefulWidget` dipakai ketika komponen harus diperbarui secara dinamis akibat interaksi pengguna atau perubahan data lokal.
5. `BuildContext` adalah objek yang merepresentasikan lokasi atau posisi widget di struktur _widget tree_. Ini penting karena widget perlu referensi posisinya di tree agar bisa menelusuri widget di atasnya untuk mengambil data (`InheritedWidget`). Kegunaannya antara lain untuk mengambil warna primer dari tema `MaterialApp` untuk `AppBar`, membaca lebar layar perangkat saat ini agar `InfoCard` proporsional, serta mencari `ScaffoldMessenger` terdekat di atas tree untuk menyembunyikan dan menampilkan `SnackBar` saat `ItemCard` ditekan.
6. **Hot Reload** langsung menerapkan perubahan kode Dart terbaru dengan hanya menjalankan ulang metode `build()` tanpa menghapus _current state_-nya, sedangkan **Hot Restart** me-reset seluruh _state_ dan menjalankan ulang aplikasi dari fungsi `main()` dan `initState()` tanpa mengompilasi ulang kodenya. Kalau **Full Restart**, aplikasi dimatikan sepenuhnya dan proyek dikompilasi ulang termasuk _native code_-nya dari awal. Alasan Hot Reload saja tidak cukup adalah ketika ingin mengubah variabel global/`static`, mengubah kode di `main()`/`initState()`, mengubah nilai atribut yang sudah terinisialisasi, atau mengubah class dari `StatelessWidget` menjadi `StatefulWidget` (dan sebaliknya) maka harus melakukan Hot Restart; sedangkan jika menambah dependensi baru, aset baru, atau mengubah _native code_ maka harus memakai Full Restart.

AI Disclosure: [share.gemini.google/WZt0T35GLFdh](https://share.gemini.google/WZt0T35GLFdh)

---

### Tugas 8

1. **Perbedaan `Navigator.push()`, `Navigator.pushReplacement()`, dan `Navigator.pop()`**
   - `Navigator.push()` menambahkan rute atau halaman baru ke posisi paling atas pada _stack_ navigasi tanpa menghapus halaman sebelumnya, sehingga halaman lama tetap tersimpan di bawahnya dan pengguna dapat kembali menggunakan tombol _Back_.
   - `Navigator.pushReplacement()` menggantikan halaman yang sedang aktif di puncak _stack_ dengan halaman baru sekaligus menghapus halaman lama dari _stack_.
   - `Navigator.pop()` menghapus rute teratas pada _stack_ (seperti halaman aktif atau dialog) agar tampilan kembali ke halaman di bawahnya.
   - **Implementasi pada aplikasi:** Untuk membuka formulir dari kartu aksi (Tambah Education), digunakan `Navigator.push()` agar halaman formulir ditumpuk di atas halaman utama dan pengguna bisa kembali ke halaman utama dengan mudah. Sementara itu, opsi Home pada drawer menggunakan `Navigator.pushReplacement()` menuju `MyHomePage()` agar halaman yang sedang dibuka langsung digantikan oleh halaman utama tanpa menumpuk riwayat halaman yang sama secara berulang di dalam _stack_.

2. **Konsistensi Struktur Halaman dan Penggunaan Warna Tema**
   - Susunan `Scaffold`, `AppBar`, dan `Drawer` menjaga konsistensi antarmuka karena `Scaffold` berperan sebagai kerangka dasar tata letak halaman, `AppBar` selalu menampilkan judul dan tombol navigasi pada posisi yang seragam di bagian atas, serta komponen `LeftDrawer` yang sama digunakan kembali di halaman utama maupun halaman formulir sehingga struktur menu navigasinya selalu seragam.
   - **Contoh penggunaan warna tema:** Penggunaan `Theme.of(context).colorScheme.primary` (yang diturunkan dari `seedColor: Colors.indigo` pada `MaterialApp`) diterapkan untuk warna latar belakang `AppBar` di `MyHomePage`, sekaligus pada `AppBar` dan tombol Simpan di halaman `EducationFormPage`.

3. **Alasan Pemilihan Tata Letak Formulir serta Peran Pengatur Jarak dan Penggulir**
   - Tata letak formulir dipilih menggunakan `SingleChildScrollView` yang membungkus `Column` agar seluruh _field_ input tersusun rapi secara vertikal dari atas ke bawah, namun tetap aman saat ruang layar terbatas.
   - Jika hanya menggunakan `Column` biasa, tampilan berisiko mengalami _render overflow_ (terpotong) dan tombol Simpan di bagian bawah tidak dapat dijangkau ketika dibuka pada layar perangkat yang sempit atau saat keyboard virtual muncul menutupi sebagian layar.
   - Peran widget penggulir (`SingleChildScrollView`) memastikan pengguna tetap dapat menggulir (_scroll_) halaman formulir hingga ke bagian paling bawah, sedangkan widget pengatur jarak (`Padding`) memberikan ruang antar-elemen input dan tombol agar tampilan tidak saling berdempetan serta pesan error validasi tetap terbaca dengan jelas.

4. **Peran `GlobalKey<FormState>`, `validator`, dan `validate()` dalam Validasi Formulir**
   - `GlobalKey<FormState>` berperan sebagai identitas unik sekaligus referensi untuk mengakses _state_ dari widget `Form`, sehingga metode seperti `validate()` atau `reset()` dapat dipanggil ketika tombol Simpan ditekan.
   - `validator` pada setiap _field_ bertugas memeriksa apakah nilai input telah memenuhi aturan yang ditetapkan (mengembalikan `null` jika valid, atau mengembalikan `String` pesan kesalahan jika tidak valid).
   - `validate()` mengeksekusi seluruh fungsi `validator` di dalam formulir secara bersamaan dan hanya akan melanjutkan proses (seperti memunculkan `AlertDialog`) apabila semua _field_ dinyatakan lolos validasi.
   - **Contoh nilai yang ditolak:** Input nama institusi yang hanya berisi karakter spasi (`" "`) atau nilai Tahun Selesai yang lebih kecil daripada Tahun Mulai (misalnya mulai tahun 2025 tetapi selesai tahun 2023).
   - **Alasan jenis input/papan ketik saja tidak cukup:** Memilih jenis keyboard (seperti `TextInputType.number`) hanya mengatur tata letak tombol virtual, tetapi tidak dapat mencegah pengguna membiarkan _field_ kosong, menempelkan (_paste_) karakter non-angka dari clipboard, maupun memasukkan angka yang formatnya benar tetapi keliru secara logika (seperti urutan tahun yang terbalik).

AI Disclosure: [share.gemini.google/FDW4VGAzSnCX](https://share.gemini.google/FDW4VGAzSnCX)

---

### Assignment 9

1. **Penggunaan `@JsonSerializable(fieldRename: FieldRename.snake)` dan `@JsonKey(includeToJson: false)`**
   - Anotasi `@JsonSerializable(fieldRename: FieldRename.snake)` dan `@JsonKey(includeToJson: false)` digunakan agar proses konversi antara objek Dart yang _type-safe_ dan payload JSON dari Django REST Framework (DRF) berjalan otomatis tanpa menulis pemetaan `Map<String, dynamic>` secara manual yang rawan salah ketik.
   - `FieldRename.snake` otomatis mengubah penamaan `camelCase` di Dart (seperti `graduationYear`, `starCount`, `isStarred`, dan `starredByNames`) menjadi `snake_case` yang sesuai dengan serializer DRF (`graduation_year`, `star_count`, `is_starred`, dan `starred_by_names`), sedangkan `@JsonKey(includeToJson: false)` memastikan _field read-only_ milik server tidak ikut dikirim saat permintaan `POST`.
   - **Bug yang dicegah pada model `Education`:** Kesalahan pengiriman nama _field_ seperti `graduationYear` alih-alih `graduation_year` saat memakai `Map` mentah (yang akan ditolak dengan status `400` oleh `EducationSerializer`), atau ikut terkirimnya `id: null` serta _field computed_ (`star_count`, `is_starred`) ke endpoint `POST /api/v1/education/`.

2. **Inisialisasi `Future` di `initState()` dan Penggunaan `ApiException`**
   - `Future` yang diteruskan ke `FutureBuilder` harus diinisialisasi di dalam `initState()` (bukan langsung memanggil `getEducations()` di dalam `build()`) karena metode `build()` dapat dijalankan berulang kali oleh Flutter setiap kali ada perubahan _state_, animasi, atau kemunculan dialog dan keyboard. Jika diletakkan di dalam `build()`, setiap _rebuild_ akan memicu permintaan HTTP `GET /api/v1/education/` baru secara terus-menerus dan membuat layar kembali ke indikator _loading_.
   - **Alasan `ApiClient` melempar `ApiException`:** Mengembalikan `null` pada respons HTTP non-2xx akan menyembunyikan penyebab kegagalan (seperti `401` token kedaluwarsa, `400` validasi gagal, atau `500` error server) dan bisa rancu dengan data kosong. Dengan melempar `ApiException`, `FutureBuilder` langsung masuk ke cabang `snapshot.hasError` untuk menampilkan tombol **Retry**, serta halaman form dapat membedakan status `401` (menghapus sesi dan meminta login ulang) dari error lainnya.

3. **Perbandingan `SessionAuthentication` (Django) vs `TokenAuthentication` (DRF)**
   - `SessionAuthentication` milik Django menyimpan status login di sisi server pada tabel `session` dan mengidentifikasi pengguna lewat _cookie_ `sessionid` beserta perlindungan token CSRF, sehingga cocok digunakan di peramban web. Sebaliknya, `TokenAuthentication` milik DRF tidak bergantung pada sesi maupun _cookie_ peramban (_stateless_ dari sisi klien), melainkan mengirimkan kunci token unik melalui header HTTP `Authorization: Token <key>` pada setiap permintaan yang memerlukan otorisasi.
   - **Alasan `myportofolio_mobile` menggunakan `TokenAuthentication`:** Klien mobile _native_ (Android/iOS) tidak bergantung pada _cookie_ peramban maupun mekanisme CSRF formulir HTML, sehingga autentikasi berbasis header token jauh lebih sederhana dan portabel lintas platform. Sementara itu, `SessionAuthentication` tetap diaktifkan pada backend Django agar halaman web Django (termasuk formulir web, fitur star AJAX, dan Django Admin) tetap berfungsi normal menggunakan _session_ dan _cookie_.

4. **Peran Job `build` dan `build_apk` pada CI/CD serta Alasan `*.g.dart` di `.gitignore`**
   - Pada `.github/workflows/main.yaml`, job `build` memanggil _reusable workflow_ `very_good_workflows` (`flutter_package.yml@v2`) untuk menjalankan tahapan CI: menjalankan `build_runner` melalui tahap _setup_, memeriksa format kode (`dart format --output=none --set-exit-if-changed .`), menjalankan analisis statis (`flutter analyze`), serta menjalankan seluruh unit/widget test (`flutter test --coverage` dengan `min_coverage: 0`). Setelah job `build` berhasil, job `build_apk` menjalankan `flutter pub get`, `build_runner`, mem-build APK rilis (`flutter build apk --release` dengan `--dart-define=API_BASE_URL` dari variabel GitHub), lalu mengunggah `app-release.apk` sebagai artefak `app-release-apk`.
   - **Alasan berkas `*.g.dart` dimasukkan ke `.gitignore`:** Agar repositori Git tetap bersih dari kode _boilerplate_ hasil generasi otomatis dan terhindar dari _merge conflict_ yang tidak perlu, sementara sumber kebenaran tetap berada pada file model asli dan pipeline CI akan men-generate ulang `*.g.dart` secara deterministik sebelum proses analisis dan _build_.

AI Disclosure: [share.gemini.google/tgXACJjXAmCp](https://share.gemini.google/tgXACJjXAmCp)
