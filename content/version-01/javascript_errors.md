---
date: 2026-12-27T23:43:00+07:00
title: Penanganan dan Jenis Kesalahan pada JavaScript (JavaScript Errors)
group: JavaScript
sorts: 39
terms: programming, javascript, errors, try, catch, referenceerror, typeerror, rangeerror, urierror, syntaxerror
owner: Muhammad Syafiq Misy'al
description: A comprehensive guide to the various types of built-in errors in JavaScript and how to handle them using try and catch statement blocks.
---

## General
Saat mengeksekusi kode JavaScript, berbagai macam kesalahan (*errors*) sangat mungkin terjadi. Kesalahan tersebut dapat dipicu oleh kelalaian pengembang saat menulis logika kode, masukan data yang tidak valid dari pengguna, maupun kondisi tak terduga lainnya saat aplikasi berjalan.

Untuk mencegah program berhenti mendadak ketika terjadi kesalahan saat *runtime*, JavaScript menyediakan pasangan pernyataan **`try`** dan **`catch`**. Blok `try` digunakan untuk membungkus dan menguji baris kode yang berpotensi menimbulkan masalah, sedangkan blok `catch` berfungsi menangkap objek kesalahan (*error object*) dan menjalankan kode penanganan apabila kesalahan benar-benar terjadi di dalam blok `try`.

## Attribute
Berikut adalah jenis-jenis kesalahan utama (*Built-in Error Types*) serta pernyataan penanganan error dalam materi JavaScript Errors:

* **Pernyataan `try ... catch`**: Pasangan blok pengendali error (`try { ... } catch(err) { ... }`) di mana parameter `err` menyimpan informasi detail kesalahan seperti `err.name` dan `err.message`.
* **`ReferenceError`**: Terjadi ketika kode mencoba mengakses atau mereferensikan variabel yang belum dideklarasikan (*not defined*) atau diakses sebelum diinisialisasi (*Temporal Dead Zone* pada `let`/`const`).
* **`TypeError`**: Muncul saat sebuah nilai memiliki tipe data yang keliru atau ketika suatu operasi/metode dipanggil pada tipe data yang tidak mendukungnya (misalnya memanggil angka layaknya fungsi atau menjalankan `.toUpperCase()` pada tipe *number*).
* **`RangeError`**: Terjadi apabila suatu nilai numerik berada di luar rentang batas yang diizinkan (contohnya membuat `new Array(-1)` atau memanggil `num.toPrecision(500)` di luar batas 1–100).
* **`URIError`**: Timbul akibat penggunaan karakter ilegal di dalam fungsi pengkodean atau pendekodean URI seperti `decodeURI("%%%")`.
* **`SyntaxError`**: Terjadi saat penulisan kode melanggar aturan tata bahasa (*grammar*) JavaScript (seperti tanda kurung atau tanda kutip yang tidak ditutup). **Catatan penting:** `SyntaxError` tidak dapat ditangkap oleh blok `try...catch` karena terjadi pada fase *parsing* sebelum kode dieksekusi (*before runtime*).
* **`EvalError` (Deprecated)**: Menunjukkan kesalahan pada fungsi `eval()`. Versi JavaScript modern tidak lagi melempar error jenis ini dan menggantinya dengan `SyntaxError`.

## Example
Berikut adalah 5 contoh kode JavaScript yang mendemonstrasikan berbagai jenis error beserta mekanisme penanganannya lengkap dengan output-nya.

### Code Snippet 1: Menangani `ReferenceError` (Variabel Tidak Terdefinisi)
Menggunakan blok `try...catch` untuk menangkap kesalahan saat mencoba menjumlahkan variabel `y` yang belum pernah dideklarasikan.

```javascript
let x = 5;

try {
  x = y + 1;
} catch (err) {
  console.log("Nama Error:", err.name);
  console.log("Pesan Error:", err.message);
}
```

**Output (Konsol):**
```text
Nama Error: ReferenceError
Pesan Error: y is not defined
```

### Code Snippet 2: Menangani `TypeError` (Operasi Tidak Valid pada Tipe Data)
Mencoba menjalankan metode khusus teks (`.toUpperCase()`) pada variabel bertipe angka (`number`) dan menangkap error-nya.

```javascript
let num = 1;

try {
  num.toUpperCase();
} catch (err) {
  console.log("Nama Error:", err.name);
  console.log("Pesan Error:", err.message);
}
```

**Output (Konsol):**
```text
Nama Error: TypeError
Pesan Error: num.toUpperCase is not a function
```

### Code Snippet 3: Menangani `RangeError` (Nilai di Luar Batas Valid)
Mencoba menentukan angka signifikan sebanyak 500 digit menggunakan `.toPrecision(500)` yang melampaui batas maksimal JavaScript (1 hingga 100).

```javascript
let num = 1;

try {
  num.toPrecision(500); // Angka tidak bisa memiliki 500 digit signifikan
} catch (err) {
  console.log("Nama Error:", err.name);
  console.log("Pesan Error:", err.message);
}
```

**Output (Konsol):**
```text
Nama Error: RangeError
Pesan Error: toPrecision() argument must be between 1 and 100
```

### Code Snippet 4: Menangani `URIError` (Karakter Ilegal pada Fungsi URI)
Mencoba mendekode string `"%%%"` yang tidak valid menggunakan `decodeURI()` dan menampilkan nama error-nya.

```javascript
try {
  decodeURI("%%%"); // Tanda persen tidak valid untuk didekode
} catch (err) {
  console.log("Nama Error:", err.name);
  console.log("Pesan Error:", err.message);
}
```

**Output (Konsol):**
```text
Nama Error: URIError
Pesan Error: URI malformed
```

### Code Snippet 5: Contoh `SyntaxError` (Tidak Dapat Ditangkap `try...catch`)
Mendemonstrasikan kesalahan sintaks (tanda titik koma berlebih di dalam argumen fungsi) yang langsung menggagalkan eksekusi skrip sebelum blok `try` dijalankan.

```javascript
// Kode di bawah ini akan langsung gagal saat fase parsing:
try {
  let x = Math.round(4.6;);
} catch (err) {
  console.log(err.name + ": " + err.message);
}
```

**Output (Konsol Browser / Node.js):**
```text
Uncaught SyntaxError: missing ) after argument list
```

## Security and Privacy
* **Mencegah Kebocoran Informasi Internal (*Information Leakage*)**: Jangan pernah menampilkan rincian mentah seperti `err.stack` atau pesan sistem internal secara langsung ke antarmuka pengguna (*UI*) di lingkungan produksi. Informasi tersebut dapat dimanfaatkan oleh pihak tidak bertanggung jawab untuk memetakan struktur direktori server, pustaka yang digunakan, atau celah logika aplikasi. Tampilkan pesan error yang ramah pengguna dan catat detail teknisnya hanya di log internal.
* **Hindari Penggunaan `eval()`**: Mengingat `EvalError` sudah usang (*deprecated*) dan fungsi `eval()` mengeksekusi string mentah sebagai kode JavaScript, penggunaan `eval()` sangat berisiko membuka celah serangan *Code Injection* / XSS. Selalu gunakan alternatif aman seperti `JSON.parse()`.

## Technical Summary
* **Fase Parse-Time vs Runtime**:
  * *Parse-Time Errors* (`SyntaxError`) dideteksi oleh mesin JavaScript saat membaca kode sumber sebelum dijalankan. Karena skrip gagal dikompilasi ke *bytecode*, blok `try...catch` di dalam skrip yang sama tidak pernah dieksekusi.
  * *Runtime Errors* (`ReferenceError`, `TypeError`, `RangeError`, `URIError`) terjadi saat baris kode sedang dieksekusi, sehingga dapat ditangkap dan dipulihkan dengan aman oleh `try...catch`.
* **Properti Objek `Error`**: Setiap objek error standar memiliki dua properti utama yaitu `name` (jenis konstruktor error) dan `message` (deskripsi penyebab kesalahan).
* **Temporal Dead Zone (TDZ)**: Mengakses variabel `let` atau `const` sebelum baris deklarasinya akan memicu `ReferenceError: Cannot access '...' before initialization`.

## Specifications
| Jenis Error | Kondisi Pemicu Utama | Dapat Ditangkap `try...catch`? |
| :--- | :--- | :--- |
| **`ReferenceError`** | Variabel tidak ditemukan atau diakses sebelum inisialisasi | Ya (*Runtime*) |
| **`TypeError`** | Tipe data tidak sesuai atau memanggil non-fungsi | Ya (*Runtime*) |
| **`RangeError`** | Angka atau panjang array di luar rentang yang sah | Ya (*Runtime*) |
| **`URIError`** | Format karakter URI rusak pada `encodeURI`/`decodeURI` | Ya (*Runtime*) |
| **`SyntaxError`** | Pelanggaran aturan penulisan kode JavaScript | Tidak (*Parse-time*, kecuali via `eval` / `JSON.parse`) |
| **`EvalError`** | Kesalahan fungsi `eval()` (Status: *Deprecated*) | Ya (Secara historis) |

## Compatibility
Tabel berikut merangkum kompatibilitas mekanisme penanganan error dan tipe objek `Error` JavaScript di berbagai lingkungan eksekusi:

| Teknologi / Lingkungan | Status Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| **Semua Browser Modern & Lama** | Kompatibel Penuh | Pernyataan `try...catch` dan seluruh objek error standar didukung sejak ECMAScript 3 (1999). |
| **Node.js / Deno / Bun** | Kompatibel Penuh | Mendukung seluruh jenis error standar ditambah beberapa properti tambahan spesifik sistem (seperti `err.code` pada Node.js). |
| **TypeScript** | Kompatibel Penuh | Mendukung blok `try...catch`, dengan tipe default variabel `err` sebagai `unknown` (pada mode `strict`) demi keamanan tipe. |
| **ES2019+ (Optional Catch Binding)** | Kompatibel Penuh | Mendukung sintaks `try { ... } catch { ... }` tanpa wajib menuliskan parameter `(err)` jika objek error tidak digunakan. |

## Reference
- Refsnes Data. (2026). *JavaScript Errors*. W3Schools. https://www.w3schools.com/js/js_errors_intro.asp