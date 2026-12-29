---
date: 2026-12-28T21:37:13+07:00
title: "JavaScript History"
group: "JavaScript"
sorts: 194
terms: "programing"
owner: hasan sabiq
description: "Regarding the history of the development of the JavaScript programming language, from 1995 to the modern ECMAScript standard."
---

## General

JavaScript pertama kali diciptakan oleh **Brendan Eich** pada tahun **1995** saat bekerja di perusahaan Netscape. Awlnya, bahasa ini dibuat hanya dalam waktu sekitar 10 hari dengan nama kode *Mocha*, kemudian sempat berganti menjadi *LiveScript*, sebelum akhirnya resmi diberi nama **JavaScript** untuk mengikuti popularitas bahasa Java pada masa itu.

Agar dapat berjalan secara konsisten di berbagai browser, Netscape menyerahkan spesifikasi JavaScript kepada **ECMA International** pada tahun 1996. Dari proses standardisasi tersebut lahirlah **ECMAScript**, yang menjadi standar resmi bahasa JavaScript hingga saat ini.

Seiring berjalannya waktu, JavaScript terus berkembang pesat melalui berbagai versi ECMAScript—mulai dari era awal (ES1–ES3), standar modern besar seperti **ES5 (2009)** dan **ES6 / ECMAScript 2015**, hungga pembaruan tahunan (ES2016 sampai sekarang) yangmenambahkan banyak fitur baru agar penulisan kode menjadi lebih ringkas, aman, dan efisien.

## Attribute

Berikut adalah beberapa tonggak sejarah dan atribut penting dalam evolusi JavaScript:

* **1995 (Netscape):** Kelahiran JavaScript oleh Brendan Eich (*Mocha* → *LiveScript* → *JavaScript*).
* **1997 (ES1):** Versi standar pertama ECMAScript resmi dirilis.
* **1999 (ES3):** Penambahan dukungan *regular expressions*, penanganan error `try/catch`, dan pernyataan `switch`.
* **2009 (ES5):** Penambahan `"use strict"`, dukungan `JSON`, serta metode array modern seperti `forEach()` dan `map()`.
* **2015 (ES6 / ECMAScript 2015):** Pembaruan terbesar yang memperkenalkan `let`, `const`, *arrow functions*, `class`, *template literals*, dan *Promises*.
* **2016–Sekarang (ES2016+):** Siklus pembaruan tahunan dengan fitur-fitur seperti `async/await`, operator eksponen (`**`), dan *optional chaining* (`?.`).

## Example

Berikut adalah 5 contoh kode JavaScript sederhana yang menggambarkan pwrkembangan fitur dari versi lama ke versi modern:

### code snipet 1

Deklarasi variabel gaya lama (ES1–ES5 menggunakan `var`):

```javascript
var pesan = "Halo dari JavaScript klasik!";
console.log(pesan);
```

### code snipet 2

Deklarasi variabel modern (ES6 / 2015 menggunakan `let` dan `const`):

```javascript
const pembuat = "Brendan Eich";
let tahun = 1995;

console.log(pembuat + " membuat JS pada " + tahun);
```

### code snipet 3

Penggunaan *Template Literals* dan *Arrow Function* (ES6 / 2015):

```javascript
const sapa = (nama) => `Selamat belajar JavaScript, ${nama}!`;

console.log(sapa("Hasan"));
```

### code snipet 4

Pengolahan array menggunakan metode `map()` (ES5 / 2009):

```javascript
const angka = [1, 2, 3, 4];
const kuadrat = angka.map(function(n) {
  return n * n;
});

console.log(kuadrat); // Output: [1, 4, 9, 16]
```

### code snipet 5

Penggunaan *Optional Chaining* (`?.`) untuk meng akses properti dengan aman (ES2020):

```javascript
const user = { nama: "Budi" };

console.log(user?.nama);   // Output: Budi
console.log(user?.alamat); // Output: undefined (tidak error)
```

## Security and Privacy

Evolusi sejarah JavaScript juga diiringi oleh peningkatan aspek keamanan dan privasi:

* **Strict Mode (ES5):** Penambahan `"use strict"` membantu mencegah kesalahan umum seperti pembuatan variabel global secara tidak sengaja yang dapat menimbulkan celah keamanan.
* **Pemisahan Lingkungan (Sandboxing):** Di dalam browser, JavaScript dijalankan di dalam lingkungan terisolasi (*sandbox*) sehingga kode dari suatu situs web tidak dapat mengakses file  lokal pengguna secara langsung tanpa izin.
* **Pembaruan Standar Berkelanjutan:** Rilis tahunan ECMAScript memastikan sintaks dan perilaku bahasa semakin ketat dan aman terhadap kesalahan logika dibandingkan versi awal tahun 1990-an.

## Technical Summary

Secara teknis, nama resmi standar bahasa JavaScript adalah **ECMAScript (ECMA-262)** yang dikelula oleh komite **TC39**. Meskipun sintaksnya terus diperbarui setiap tahun, TC39 menerapkan prinsip *backward compatibility* (kompatibilitas ke belakang), artinya kode JavaScript lama yang ditulis bertahun-tahun lalu umumnya masih dapat berjalan dengan baik di browser modern saat ini.

## Spesifications

* **Nama Bahasa:** JavaScript
* **Standar Resmi:** ECMAScript (ECMA-262)
* **Pencipta:** Brendan Eich (1995)
* **Badan Standardisasi:** ECMA International (Komite TC39)
* **Siklus Rilis:** Tahunan (sejak ECMAScript 2015 / ES6)

## Compability

Berikut adalah tabel kompatibilitas versi historis ECMAScript pada berbagai browser dan lingkungan eksekusi:

| Teknologi / Platform | Status Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| **Google Chrome / Edge** | Kompatibel Penuh | Mendukung ES1 hingga fitur ECMAScript terbaru melalui mesin V8. |
| **Mozilla Firefox** | Kompatibel Penuh | Mendukung penuh standar lama hingga ES2020+ melalui mesin SpiderMonkey. |
| **Apple Safari** | Kompatibel Penuh | Mendukung penuh standar ECMAScript modern melalui mesin JavaScriptCore. |
| **Node.js / Deno / Bun** | Kompatibel Penuh | Menjalankan Java Script di sisi server dengan dukungan penuh fitur ES6 ke atas. |

## Reference

* W3Schools. (n.d.). *JavaScript history*. W3Schools. https://www.w3schools.com/js/js_history.asp
