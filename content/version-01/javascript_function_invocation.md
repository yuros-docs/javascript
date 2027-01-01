---
date: 2026-12-27T23:32:00+07:00
title: Pemanggilan Fungsi pada JavaScript (Invoking JavaScript Functions)
group: JavaScript
sorts: 46
terms: programming, javascript, function, invocation, calling, parentheses
owner: Muhammad Syafiq Misy'al
description: A comprehensive guide on how to invoke functions in JavaScript, the distinction between function invocation and function reference, how to store return values, and common errors that frequently occur.
---

## General

Dalam pemrograman JavaScript, kode yang berada di dalam sebuah fungsi **tidak akan langsung dieksekusi** ketika fungsi tersebut baru didefinisikan (*defined*). Sebaliknya, blok kode di dalam fungsi baru akan berjalan ketika ada sesuatu yang memanggil atau memicunya (*invokes* the function).

Istilah **invoke** (memicu/memanggil) lebih umum digunakan dibandingkan sekadar *call* karena fungsi di JavaScript dapat dijalankan melalui berbagai cara: dipanggil secara eksplisit dari baris kode JavaScript, dipicu oleh *event* interaksi pengguna (seperti klik tombol), maupun berjalan secara otomatis (*self-invoked*). Untuk menjalankan sebuah fungsi secara manual, cukup tuliskan nama fungsi diikuti dengan tanda kurung buka dan tutup seperti `name()`.

## Attribute

Berikut adalah konsep, mekanisme, dan perbedaan penting dalam materi pemanggilan fungsi JavaScript:

* **Operator Pemanggilan `()`**: Tanda kurung `()` merupakan operator yang mengeksekusi fungsi dan mengembalikan hasil pemrosesannya (misalnya `toCelsius(77)`).
* **Calling vs Referencing a Function**:
  * **Pemanggilan (`sayHello()`)**: Menyertakan tanda kurung `()` akan menjalankan fungsi dan menghasilkan nilai kembaliannya (*function result*).
  * **Referensi (`sayHello`)**: Menulis nama fungsi tanpa tanda kurung `()` tidak menjalankan fungsi tersebut, melainkan merujuk pada definisi objek fungsinya itu sendiri (*function itself*).
* **Using & Displaying Returned Value**: Nilai yang dikembalikan oleh pernyataan `return` dapat disimpan ke dalam variabel (`let greeting = sayHello()`), ditampilkan melalui `console.log()`, atau disisipkan ke elemen HTML menggunakan `.innerHTML`.
* **Calling from Anywhere**: Sebuah fungsi dapat dipanggil berkali-kali dari mana saja, baik dari dalam fungsi lain, dari atribut *event* HTML (seperti `onclick`), maupun dari blok kode utama.
* **Common Mistakes (Kesalahan Umum)**:
  * *Forgetting Parentheses*: Lupa menulis `()` sehingga fungsi tidak berjalan.
  * *Expecting Return*: Mengira semua fungsi otomatis mengembalikan nilai padahal tidak ada pernyataan `return`.
  * *Expecting Output*: Fungsi sudah mengembalikan nilai dengan benar, namun tidak ditampilkan ke konsol atau layar sehingga terlihat seolah-olah tidak terjadi apa-apa.

## Example

Berikut adalah 5 contoh implementasi pemanggilan fungsi di JavaScript beserta variasi kasus penggunaannya lengkap dengan output-nya.

### Code Snippet 1: Menyimpan dan Menampilkan Nilai Kembalian (*Returned Value*)

Mendefinisikan fungsi `sayHello()`, menyimpan hasil pemanggilannya ke dalam variabel `greeting`, lalu menampilkannya ke konsol.

```javascript
function sayHello() {
  return "Hello World";
}

// Memanggil fungsi dan menyimpan hasilnya ke variabel
let greeting = sayHello();

console.log(greeting);
console.log(sayHello()); // Menampilkan langsung tanpa variabel perantara
```

**Output (Konsol):**
```text
Hello World
Hello World
```

### Code Snippet 2: Memanggil Fungsi dengan Argumen (`toCelsius()`)

Menggunakan operator `()` untuk memanggil fungsi konversi suhu Fahrenheit ke Celsius sekaligus mengirimkan nilai argumen `77`.

```javascript
// Mengonversi Fahrenheit ke Celsius
function toCelsius(fahrenheit) {
  return (5 / 9) * (fahrenheit - 32);
}

// Memanggil fungsi toCelsius() dengan argumen 77
let value = toCelsius(77);

console.log("Suhu dalam Celsius:", value);
```

**Output (Konsol):**
```text
Suhu dalam Celsius: 25
```

### Code Snippet 3: Perbedaan Pemanggilan `()` vs Referensi Fungsi Tanpa `()`

Mendemonstrasikan perbedaan antara mengakses `sayHello()` (menjalankan fungsi) dan `sayHello` (mengambil definisi fungsi itu sendiri).

```javascript
function sayHello() {
  return "Hello World";
}

let result = sayHello();   // Memanggil fungsi -> menghasilkan string
let funcRef = sayHello;    // Mereferensikan fungsi -> menghasilkan definisi fungsi

console.log("Dengan ():", result);
console.log("Tanpa ():", funcRef.toString());
```

**Output (Konsol):**
```text
Dengan (): Hello World
Tanpa (): function sayHello() {
  return "Hello World";
}
```

### Code Snippet 4: Memanggil Fungsi dari Dalam Fungsi Lain

Sebuah fungsi (`showHello`) dapat memanggil fungsi lain (`sayHello`) di dalam tubuhnya untuk memproses dan menyisipkan data ke elemen DOM HTML.

```html
<!DOCTYPE html>
<html>
<body>

<p id="demo"></p>

<script>
function sayHello() {
  return "Hello World";
}

function showHello() {
  document.getElementById("demo").innerHTML = sayHello();
}

// Memanggil showHello() yang di dalamnya memanggil sayHello()
showHello();
</script>

</body>
</html>
```

**Output (Tampilan di Browser):**
```text
Hello World
```

### Code Snippet 5: Memanggil Fungsi Melalui Event HTML (`onclick`)

Memicu eksekusi fungsi secara interaktif ketika pengguna menekan tombol pada halaman web.

```html
<!DOCTYPE html>
<html>
<body>

<p id="demo">Teks awal sebelum diklik</p>
<button onclick="showHello()">Click Me</button>

<script>
function sayHello() {
  return "Hello World";
}

function showHello() {
  document.getElementById("demo").innerHTML = sayHello();
}
</script>

</body>
</html>
```

**Output (Tampilan di Browser Setelah Tombol "Click Me" Ditekan):**
```text
Hello World
[ Click Me ]
```

## Security and Privacy

* **Hindari Inline Event Handlers untuk Mencegah XSS**: Meskipun pemanggilan fungsi melalui atribut HTML seperti `onclick="showHello()"` sah secara sintaks, praktik modern lebih menyarankan penggunaan `addEventListener` di file JavaScript terpisah. Hal ini memungkinkan penerapan kebijakan keamanan konten (*Content Security Policy* / CSP) yang ketat untuk memblokir eksekusi skrip *inline* berbahaya (*Cross-Site Scripting*).
* **Kontrol Eksposur Referensi Fungsi**: Karena mereferensikan nama fungsi tanpa `()` akan mengembalikan kode sumber fungsi secara utuh, hindari mengekspos referensi fungsi internal ke objek global `window` apabila di dalamnya terdapat logika validasi sensitif di sisi klien.

## Technical Summary

* **First-Class Citizens**: Di JavaScript, fungsi adalah objek (*first-class objects*). Oleh karena itu, nama fungsi tanpa tanda kurung `()` bertindak layaknya variabel biasa yang menyimpan alamat referensi objek fungsi tersebut, sehingga bisa disimpan ke variabel lain atau dikirim sebagai argumen (*callback*).
* **Mekanisme Eksekusi Stack**: Setiap kali operator `()` dievaluasi pada sebuah fungsi, mesin JavaScript membuat *Execution Context* baru, mendorongnya ke dalam *Call Stack*, mengeksekusi baris kode di dalamnya hingga menemui pernyataan `return` (atau akhir blok), lalu menghapus konteks tersebut dari *stack*.
* **Default Return Value**: Jika sebuah fungsi dipanggil dengan `()` namun tidak memiliki pernyataan `return`, maka nilai kembalian bawaannya adalah `undefined`.

## Specifications

| Komponen Teknis | Spesifikasi |
| :--- | :--- |
| **Bahasa Pemrograman** | JavaScript (ECMAScript / ES1 hingga versi terbaru) |
| **Operator Invokasi** | Tanda kurung `()` (*Function Call Operator*) |
| **Sintaks Pemanggilan** | `functionName(arg1, arg2, ...)` |
| **Sintaks Referensi** | `functionName` (tanpa tanda kurung) |
| **Jenis Pemanggilan Utama** | *Function call*, *Method invocation*, *Constructor (`new`)*, *Indirect (`call`/`apply`)* |

## Compatibility

Tabel berikut merangkum kompatibilitas mekanisme pemanggilan fungsi JavaScript terhadap berbagai lingkungan eksekusi dan teknologi terkait:

| Teknologi / Lingkungan | Status Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| **Semua Browser Modern & Lama** | Kompatibel Penuh | Mekanisme pemanggilan fungsi dengan `()` dan referensi fungsi merupakan inti standar JavaScript sejak awal. |
| **Node.js / Deno / Bun** | Kompatibel Penuh | Mendukung seluruh pola pemanggilan fungsi dan *callback* (kecuali *event* DOM seperti `onclick` yang khusus browser). |
| **TypeScript** | Kompatibel Penuh | Mendukung sintaks yang sama dengan tambahan pemeriksaan jumlah dan tipe argumen di dalam tanda kurung `()` saat kompilasi. |
| **Web Workers** | Kompatibel Penuh | Fungsi dapat dipanggil di dalam *background thread* tanpa memblokir antarmuka pengguna utama. |

## Reference

* Refsnes Data. (2026). *Invoking JavaScript Functions*. W3Schools. https://www.w3schools.com/js/js_function_invocation.asp