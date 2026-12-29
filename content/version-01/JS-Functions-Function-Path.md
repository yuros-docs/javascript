---
date: 2026-12-28T21:46:16+07:00
title: "JavaScript Functions Path"
group: "JavaScript"
sorts: 48
terms: "programing"
owner: hasan sabiq
description: "Definitions, syntax, parameters, return values, and the use of functions in the JavaScript programming language."
---

## General

Dalam bahasa pemrograman JavaScript, **function** (fungsi) adalah sebuah blok kode yang dirancang khusus untuk menjalankan suatu tugas tertentu. Kode di dalam fungsi hanya akan dieksekusi ketika fungsi tersebut **dipanggil** (*invoked*).

Penggunaan fungsi sangat penting agar kita bisa menulis kode yang **dapat digunakan kembali** (*reusable*). Kamu cukup mendefinisikan satu blok kode, lalu memanggilnya berkali-kali dengan nilai masukan (*argumen*) yang berbeda untuk mendapatkan hasil yang berbeda pulaa.

Sebuah fungsi didefinisikan menggunakan kata kunci `function`, diikuti oleh nama fungsi, tanda kurung `()` yang dapat berisi daftar parameter, serta blok kode di dalam tanda kurung kurawal `{}`.

## Attribute

Berikut adalah atribut, kata kunci, dan elemen sintaks utama yang berkaitan dengan fungsi di JavaScript:

* `function`: Kata kunci untuk mendeklarasikan ataumendefinisikan sebuah fungsi baru.

* **Nama Fungsi**: Identifikasi unik fungsi yang mengikuti aturan penamaan variabel (huruf, angka, garis bawah `_`, atau tanda dolar `$`).

* **Parameter**: Variabel yang ditulis di dalam tanda kurung `()` saat mendefinisikan fungsi. Berfungsi sebagai penampung data yang akan dikirimkan ke dalam fungsi.

* **Argumen**: Nilai nyata yang dikirimkan ke dalam fungsi ketika fungsi tersebut dipanggil.

* `return`: Pernyataan untuk menghentikan eksekusi fungsi sekaligus mengembalikan sebuah nilai ke tempat fungsi tersebut dipanggil.

* **Variabel Lokal (*Local Variables*)**: Variabel yang dideklarasikan di dalam fungsi; hanya dapat diakses di dalam fungsi itu sendiri dan otomatis dibuat saat fungsi mulai berjalan lalu dihapus saat selesai.

* `()`: Operator pemanggil fungsi (*invocation operator*). Menulis nama fungsi tanpa `()` akan merujuk pada objek fungsinya itu swndiri, bukan hasilnya.

## Example

Berikut adalah 5 contoh kode JavaScript sederhana yang berbeda untuk mengilustrasikan penggunaan fungsi:

### code snipet 1

Membuat fungsi sederhana tanpa parameter untuk menampilkan pesan sapaan:

```javascript
function sapa() {
  console.log("Halo, selamat belajar JavaScript!");
}

sapa(); // Memanggil fungsi
```

### code snipet 2

Membuat fungsi dengan satu parameter (`nama`) untuk menampilkan sapaan yang berbeda:

```javascript
function sapaUser(nama) {
  console.log("Halo, " + nama + "!");
}

sapaUser("Budi");
sapaUser("Siti");
```

### code snipet 3

Membuat fungsi yang menerima dua parameter dan mengembalikan hasil perkalian menggunakan `return`:

```javascript
function kali(a, b) {
  return a * b;
}

let hasil = kali(4, 5);
console.log("Hasil perkalian:", hasil); // Output: 20
```

### code snipet 4

Fungsi konversi sederhana dari suhu Celsius ke Fahrenheit:

```javascript
function keFahrenheit(celsius) {
  return (celsius * 9 / 5) + 32;
}

console.log("25°C =", keFahrenheit(25) + "°F"); // Output: 25°C = 77°F
```

### code snipet 5

Contoh *local variable* yang hanya dapat diguwnakan di dalam fungsi tempat ia dideklarasikan:

```javascript
function hitungDiskon(harga) {
  let diskon = 0.1; // variabel lokal
  let potongan = harga * diskon;
  return harga - potongan;
}

console.log("Harga akhir:", hitungDiskon(100000)); // Output: 90000
// console.log(diskon); // Error: diskon is not defined
```

## Security and Privacy

Dalam penggunaan fungsi di JavaScript, terdapat beberapa aspek keamanan dan privasi yang perlu diperhatikan:

* **Validasi Parameter / Input:** Selalu periksa tipe dan isi data argumen yang masuk ke dalam fungsi (terutama jika berasal dari input pengguna) untuk mencegah kesalahan perhitungan atau celah seperti injeksi skrip (*Cross-Site Scripting* / XSS).

* **Isolasi Variabel (*Scope*):** Memanfaatkan variabel lukal di dalam fungsi membantu menjaga privasi data sementara agar tidak bocor atau diubah secara tidak sengaja oleh bagian kode lain di ruang lingkup global.

* **Hindari `eval()` dan `new Function()`:** Jangan membangun fungsi dari string input pengguna secara dinamis karena hal tersebut membuka celah eksekusi kode berbahaya (*Code Injection*).

## Technical Summary

Secara teknis, fungsi di JavaScript adalah *first-class object*, artinya fungsi dapat disimpan di dalam variabel, dikirim sebagai argumen ke fungsi lain, maupun dikembalikan sebagai nilai dari fungsi lain. Ketika fungsi dipanggil, mesin JavaScript (seperti V8 atau SpiderMonkey) membuat *execution context* baru dan menyimpannya di dalam *call stack*. Setelah pernyataan `return` dijalankan atau akhir blok tercapai, konteks tersebut di hapus dari tumpukan dan alur program kembali ke titik pemanggilan.

## Spesifications

* **Bahasa:** JavaScript (ECMAScript)

* **Topik:** Deklarasi dan Pemanggilan Fungsi (*Functions*)

* **Sintaks Dasar:** `function namaFungsi(parameter1, parameter2) { // kode }`

* **Standar:** ECMAScript Language Specification (didukung sejak ES1)

* **Lingkungan Eksekusi:** Browser Web dan Runtime JavaScript (Node.js, Deno, Bun)

## Compability

Berikut adalah tabel kompatibilitas penggunaan fungsi JavaScript pada berbagai browser dan lingkungan eksekusi:

| Teknologi / Platform | Status Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| **Google Chrome / Edge** | Kompatibel Penuh | Didukung sejak versi awal pada mesin V8. |
| **Mozilla Firefox** | Kompatibel Penuh | Didukung sejak versi awal pada mesin SpiderMonkey. |
| **Apple Safari** | Kompatibel Penuh | Didukung sejak versi awal pada mesin JavaScriptCore. |
| **Node.js / Deno / Bun** | Kompatibel Penuh | Berjalan secara native sebagai sintaks inti ECMAScript. |

## Reference

* W3Schools. (n.d.). *JavaScript functions*. W3Schools. https://www.w3schools.com/js/js_functions.asp
