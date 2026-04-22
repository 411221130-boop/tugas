# Laporan Praktikum Flutter - Aplikasi Pertama dan Widget Dasar

**Nama:** Sahrul Raihan  
**NIM:** 411221130  
**Kampus:** Universitas Dian Nusantara  
**Mata Kuliah:** Pemrograman Mobile  

---

## Praktikum 1: Membuat Project Flutter Baru

### Langkah-langkah:

**Langkah 1** - Buka VS Code, tekan `Ctrl + Shift + P` untuk membuka Command Palette, lalu ketik Flutter dan pilih **New Application Project**.

**Langkah 2** - Pilih folder tujuan project, disarankan di folder dokumen atau desktop supaya pathnya tidak terlalu panjang.

**Langkah 3** - Buat nama project `hello_world` (huruf kecil semua, tanpa spasi), lalu tekan Enter dan tunggu sampai proses selesai.

**Langkah 4** - Setelah berhasil akan muncul pesan *"Your Flutter Project is ready!"*

### Hasil:

Project flutter berhasil dibuat dengan struktur folder default:
- `.dart_tool` → konfigurasi dart language
- `.idea` → konfigurasi Android Studio
- `android` & `ios` → folder platform masing-masing OS
- `lib` → folder utama berisi kode Dart (widget)
- `test` → folder untuk unit testing
- `pubspec.yaml` → konfigurasi dependencies dan assets

---

## Praktikum 2: Menghubungkan Perangkat Android

### Langkah-langkah:

1. Aktifkan **Developer Options** di HP Android (Settings → About Phone → tap Build Number 7x)
2. Aktifkan **USB Debugging** di Developer Options
3. Sambungkan HP ke laptop via kabel USB
4. Pilih device yang terdeteksi di pojok kanan bawah VS Code
5. Tekan `F5` untuk menjalankan aplikasi

### Hasil:

Aplikasi `hello_world` berhasil dijalankan di perangkat fisik Android. Tampil Flutter demo app default dengan counter button.

> Screenshot: `images/praktikum2.png`

---

## Praktikum 3: Membuat Repository GitHub

### Langkah-langkah:

**Langkah 1** - Login ke GitHub, buat repository baru dengan nama `flutter-fundamental-part1`.

**Langkah 2** - Klik **Create repository**.

**Langkah 3** - Di terminal VS Code, jalankan:
```bash
git init
```

**Langkah 4-5** - Stage file `.gitignore`, beri commit message *"tambah gitignore"*, lalu klik Commit.

**Langkah 6-8** - Push ke GitHub, klik **Add Remote**, tempel URL repository, beri nama remote `origin`.

**Langkah 9** - Masukkan username dan personal access token GitHub saat diminta.

**Langkah 10** - Stage semua file, commit dengan pesan *"project hello_world"*, lalu push.

**Langkah 11** - Jalankan project dengan `F5`, tunggu kompilasi selesai.

**Langkah 12** - Ubah teks default menjadi nama lengkap: **Sahrul Raihan**.

### Hasil:

![Hasil Praktikum 3](images/01.png)

Aplikasi berhasil berjalan dengan teks nama **Sahrul Raihan - 411221130** ditampilkan di layar.

---

## Praktikum 4: Menerapkan Widget Dasar

### Langkah 1: Text Widget

Buat file `lib/basic_widgets/text_widget.dart`:

```dart
import 'package:flutter/material.dart';

class MyTextWidget extends StatelessWidget {
  const MyTextWidget({Key? key}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return const Text(
      "Nama saya Sahrul Raihan, sedang belajar Pemrograman Mobile",
      style: TextStyle(color: Colors.red, fontSize: 14),
      textAlign: TextAlign.center,
    );
  }
}
```

Lalu di `main.dart` tambahkan import dan ganti widget body:
```dart
import 'package:hello_world/basic_widgets/text_widget.dart';
// ...
body: const MyTextWidget(),
```

**Hasil:**

![Text Widget](images/text_widget.png)

Teks berwarna merah dengan nama lengkap berhasil ditampilkan di tengah layar.

---

### Langkah 2: Image Widget

Buat file `lib/basic_widgets/image_widget.dart`:

```dart
import 'package:flutter/material.dart';

class MyImageWidget extends StatelessWidget {
  const MyImageWidget({Key? key}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return const Image(
      image: AssetImage("assets/logo_polinema.jpg"),
    );
  }
}
```

Tambahkan asset di `pubspec.yaml`:
```yaml
flutter:
  assets:
    - assets/logo_polinema.jpg
```

**Hasil:**

![Image Widget](images/image_widget.png)

Logo berhasil ditampilkan menggunakan `AssetImage`.

---

## Praktikum 5: Menerapkan Widget Material Design dan iOS Cupertino

### Langkah 1: Cupertino Button dan Loading Bar

Buat file `lib/basic_widgets/loading_cupertino.dart`:

```dart
import 'package:flutter/cupertino.dart';
import 'package:flutter/material.dart';

class MyCupertinoWidget extends StatelessWidget {
  const MyCupertinoWidget({Key? key}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: Container(
        margin: const EdgeInsets.only(top: 30),
        color: Colors.white,
        child: Column(
          children: <Widget>[
            CupertinoButton(
              child: const Text("Contoh button"),
              onPressed: () {},
            ),
            const CupertinoActivityIndicator(),
          ],
        ),
      ),
    );
  }
}
```

**Hasil:**

![Cupertino Widget](images/cupertino_widget.png)

Button gaya iOS dan loading spinner berhasil ditampilkan.

---

### Langkah 2: Floating Action Button (FAB)

Buat file `lib/basic_widgets/fab_widget.dart`:

```dart
import 'package:flutter/material.dart';

class MyFABWidget extends StatelessWidget {
  const MyFABWidget({Key? key}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: Scaffold(
        floatingActionButton: FloatingActionButton(
          onPressed: () {
            // aksi ketika button ditekan
          },
          backgroundColor: Colors.pink,
          child: const Icon(Icons.thumb_up),
        ),
      ),
    );
  }
}
```

**Hasil:**

![FAB Widget](images/fab_widget.png)

FAB berwarna pink dengan icon jempol berhasil ditampilkan di pojok kanan bawah.

---

### Langkah 3: Scaffold Widget

Update `main.dart` dengan Scaffold yang lengkap termasuk `BottomAppBar` dan FAB terpusat:

```dart
import 'package:flutter/material.dart';

void main() {
  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({Key? key}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Flutter Demo',
      theme: ThemeData(
        primarySwatch: Colors.red,
      ),
      home: const MyHomePage(title: 'My Increment App'),
    );
  }
}

class MyHomePage extends StatefulWidget {
  const MyHomePage({Key? key, required this.title}) : super(key: key);
  final String title;

  @override
  State<MyHomePage> createState() => _MyHomePageState();
}

class _MyHomePageState extends State<MyHomePage> {
  int _counter = 0;

  void _incrementCounter() {
    setState(() {
      _counter++;
    });
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: Text(widget.title),
      ),
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: <Widget>[
            const Text('You have pushed the button this many times:'),
            Text(
              '$_counter',
              style: Theme.of(context).textTheme.headline4,
            ),
          ],
        ),
      ),
      bottomNavigationBar: BottomAppBar(
        child: Container(height: 50.0),
      ),
      floatingActionButton: FloatingActionButton(
        onPressed: _incrementCounter,
        tooltip: 'Increment Counter',
        child: const Icon(Icons.add),
      ),
      floatingActionButtonLocation: FloatingActionButtonLocation.centerDocked,
    );
  }
}
```

**Hasil:**

![Scaffold Widget](images/scaffold_widget.png)

Scaffold dengan AppBar, body, BottomAppBar, dan FAB di tengah bawah berhasil tampil.

---

### Langkah 4: Dialog Widget

Buat file `lib/basic_widgets/dialog_widget.dart` dengan AlertDialog yang muncul saat tombol ditekan.

**Hasil:**

![Dialog Widget](images/dialog_widget.png)

AlertDialog dengan judul "My title" dan pesan berhasil muncul ketika tombol "Show alert" ditekan.

---

### Langkah 5: Input dan Selection Widget (TextField)

Buat file `lib/basic_widgets/textfield_widget.dart`:

```dart
import 'package:flutter/material.dart';

class MyTextFieldWidget extends StatelessWidget {
  const MyTextFieldWidget({Key? key}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: Scaffold(
        appBar: AppBar(title: const Text("Contoh TextField")),
        body: const TextField(
          obscureText: false,
          decoration: InputDecoration(
            border: OutlineInputBorder(),
            labelText: 'Nama',
          ),
        ),
      ),
    );
  }
}
```

**Hasil:**

![TextField Widget](images/textfield_widget.png)

TextField dengan border dan label "Nama" berhasil ditampilkan dan bisa menerima input.

---

### Langkah 6: Date and Time Pickers

Buat file `lib/basic_widgets/datepicker_widget.dart` dengan Date Picker yang menampilkan tanggal yang dipilih.

**Hasil:**

![Date Picker](images/datepicker_widget.png)

Date picker berhasil menampilkan dialog kalender dan tanggal yang dipilih muncul di layar.

---

## Kesimpulan

Dari praktikum ini saya belajar beberapa hal:

1. **Struktur project Flutter** - folder lib adalah tempat utama nulis kode, pubspec.yaml untuk konfigurasi dependencies dan assets
2. **Hot Reload vs Hot Restart** - hot reload lebih cepat tapi state tetap terjaga, hot restart rebuild dari awal
3. **Stateless vs Stateful Widget** - stateless buat tampilan yang tidak berubah, stateful buat yang perlu update data/state
4. **Widget dasar** - Text, Image, Scaffold, AppBar, Column, Center, dll sudah dicoba semua
5. **Material Design dan Cupertino** - Flutter bisa pakai gaya Android (Material) maupun iOS (Cupertino) dalam satu project

---

*Sahrul Raihan - 411221130 - Universitas Dian Nusantara*
