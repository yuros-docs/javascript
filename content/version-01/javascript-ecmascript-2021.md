---
date: 2026-12-27T23:54:00+07:00
title: Fitur Baru pada ECMAScript 2021 (ES2021)
group: JavaScript
sorts: 187
terms: programming, javascript, ecmascript, es2021, promise.any, replaceall, numeric separator
owner: Muhammad Syafiq Misy'al
description: A comprehensive guide to the new features introduced in the ECMAScript 2021 (ES12) standard, including Promise.any(), String.prototype.replaceAll(), and numeric separators (_).
---

## General

**ECMAScript 2021 (ES2021 / ES12)** merupakan pembaruan standar bahasa pemrograman JavaScript yang dirilis pada tahun 2021. Pembaruan ini menghadirkan tiga peningkatan utama yang dirancang untuk mempermudah penanganan operasi asinkron, manipulasi teks secara menyeluruh, serta meningkatkan keterbacaan angka bernilai besar di dalam kode sumber.

Seluruh fitur baru dalam ECMAScript 2021 telah didukung secara penuh oleh semua peramban web (*browser*) modern sejak April 2021, sehingga dapat langsung digunakan untuk menulis kode JavaScript yang lebih ringkas, ekspresif, dan mudah dipelihara.

## Attribute

Berikut adalah rincian tiga fitur baru utama yang diperkenalkan pada ECMAScript 2021:

* **`Promise.any()`**: Metode statis yang menerima sekumpulan objek *Promise* (berupa *iterable* seperti array) sebagai masukan dan mengembalikan satu *Promise* tunggal yang langsung terpenuhi (*fulfilled*) begitu salah satu *Promise* pertama berhasil diselesaikan. Jika seluruh *Promise* ditolak (*rejected*), metode ini akan melemparkan `AggregateError`.
* **`String.prototype.replaceAll()`**: Metode bawaan string untuk mengganti **seluruh kemunculan** suatu substring di dalam teks tanpa harus menggunakan ekspresi reguler (*Regular Expression*) terlebih dahulu. Jika parameter pencarian berupa RegExp, wajib menyertakan bendera global (`/g`), jika tidak akan memicu `TypeError`.
* **Numeric Separator (`_`)**: Pemisah numerik berupa karakter garis bawah (`_`) yang disisipkan di antara digit angka (misalnya `1_000_000_000`) untuk memperjelas pengelompokan digit secara visual. Pemisah ini murni bersifat visual dan diabaikan saat komputasi. Aturan pentingnya: `_` tidak boleh diletakkan di awal maupun di akhir angka (karena awalan `_` dianggap sebagai nama variabel di JavaScript).

## Example

Berikut adalah 5 contoh implementasi fitur-fitur ECMAScript 2021 lengkap dengan output eksekusinya.

### Code Snippet 1: Menggunakan `Promise.any()` untuk Mengambil Hasil Tercepat

Membuat dua buah *Promise* dengan waktu tunda berbeda (`200ms` dan `100ms`), lalu menggunakan `Promise.any()` untuk menangkap hasil dari *Promise* yang paling cepat selesai (`"Queen"`).

```javascript
// Membuat Promise pertama (selesai dalam 200ms)
const myPromise1 = new Promise((resolve, reject) => {
  setTimeout(resolve, 200, "King");
});

// Membuat Promise kedua (selesai dalam 100ms)
const myPromise2 = new Promise((resolve, reject) => {
  setTimeout(resolve, 100, "Queen");
});

// Menjalankan callback ketika salah satu Promise terpenuhi pertama kali
Promise.any([myPromise1, myPromise2]).then((x) => {
  console.log("Hasil tercepat:", x);
});
```

**Output (Konsol):**
```text
Hasil tercepat: Queen
```

### Code Snippet 2: Mengganti Semua Substring dengan `String.replaceAll()`

Mengganti seluruh kata `"Cats"` dan `"cats"` secara langsung menggunakan parameter string biasa pada `.replaceAll()`.

```javascript
let text = "I love cats. Cats are very easy to love. Cats are very popular.";

text = text.replaceAll("Cats", "Dogs");
text = text.replaceAll("cats", "dogs");

console.log(text);
```

**Output (Konsol):**
```text
I love dogs. Dogs are very easy to love. Dogs are very popular.
```

### Code Snippet 3: Menggunakan Regular Expression dengan Global Flag (`/g`) pada `replaceAll()`

Menggunakan pola RegExp yang wajib dilengkapi flag `/g` untuk melakukan penggantian teks secara global.

```javascript
let text = "Cats and cats are playing together. Cats love yarn.";

text = text.replaceAll(/Cats/g, "Dogs");
text = text.replaceAll(/cats/g, "dogs");

console.log(text);
```

**Output (Konsol):**
```text
Dogs and dogs are playing together. Dogs love yarn.
```

### Code Snippet 4: Mempermudah Pembacaan Angka Besar dengan Numeric Separator (`_`)

Membuktikan bahwa angka yang ditulis menggunakan pemisah `_` bernilai identik secara matematis dengan angka tanpa pemisah.

```javascript
const num1 = 1_000_000_000;
const num2 = 1000000000;

console.log("Nilai num1:", num1);
console.log("Apakah num1 === num2?", num1 === num2);
```

**Output (Konsol):**
```text
Nilai num1: 1000000000
Apakah num1 === num2? true
```

### Code Snippet 5: Fleksibilitas Penempatan Numeric Separator (`_`)

Mendemonstrasikan bahwa pemisah `_` dapat ditempatkan di posisi mana saja di antara digit angka (termasuk angka desimal), selama tidak berada di paling depan atau paling belakang.

```javascript
const customGroup = 1_2_3_4_5;
const priceIDR = 250_000.50;

console.log("Custom Group:", customGroup);
console.log("Total Harga:", priceIDR * 2);
```

**Output (Konsol):**
```text
Custom Group: 12345
Total Harga: 500001
```

## Security and Privacy

* **Validasi Input RegExp pada `replaceAll()`**: Apabila string pencarian pada `replaceAll()` berasal dari masukan pengguna (*user input*) yang dikonversi menjadi `new RegExp(userInput, 'g')`, pastikan karakter spesial RegExp telah disanitasi terlebih dahulu guna mencegah serangan **ReDoS (*Regular Expression Denial of Service*)** yang dapat membekukan utas eksekusi aplikasi.
* **Keterbacaan Kode & Pencegahan Kesalahan Finansial**: Penggunaan *Numeric Separator* (`_`) secara signifikan mengurangi risiko kesalahan manusia (*human error*) saat menuliskan konstanta nominal uang, batas waktu milidetik, atau konfigurasi kuota penyimpanan (misalnya salah menghitung jumlah angka nol pada `10_000_000` vs `100_000_000`), sehingga meningkatkan keandalan logika bisnis.

## Technical Summary

* **Perbedaan `Promise.any()` vs `Promise.race()`**:
  * `Promise.race()` selesai segera setelah *Promise* pertama berubah status, baik itu **terpenuhi (*fulfilled*) maupun ditolak (*rejected*)**.
  * `Promise.any()` mengabaikan *Promise* yang ditolak dan hanya selesai ketika menemukan *Promise* pertama yang **berhasil terpenuhi (*fulfilled*)**.
* **Aturan Sintaks Numeric Separator (`_`)**:
  * Diizinkan di antara dua digit angka pada bilangan desimal, biner (`0b1010_0001`), oktal (`0o7_5_5`), heksadesimal (`0xFF_EC_DE_5E`), maupun `BigInt` (`1_000_000n`).
  * Dilarang keras diletakkan di awal angka (`_100` dibaca sebagai nama variabel), di akhir angka (`100_`), bersebelahan langsung dengan titik desimal (`10_.5` atau `10._5`), atau ganda berurutan (`1__000`), karena akan memicu `SyntaxError`.

## Specifications

| Fitur ES2021 | Sintaks / Metode | Tipe Kembalian |
| :--- | :--- | :--- |
| **Promise Combinator** | `Promise.any(iterable)` | `Promise` (atau melempar `AggregateError` jika semua gagal) |
| **String Replacement** | `str.replaceAll(pattern, replacement)` | `String` baru (tidak mengubah string asli) |
| **Numeric Literal Separator** | `1_000_000` / `0xFF_FF` / `1_000n` | `Number` atau `BigInt` |

## Compatibility

Tabel berikut merangkum dukungan browser dan lingkungan runtime terhadap standar ECMAScript 2021:

| Peramban / Lingkungan | Versi Minimum Didukung | Tanggal Rilis / Keterangan |
| :--- | :--- | :--- |
| **Google Chrome** | Versi 85 | Agustus 2020 (Kompatibel Penuh) |
| **Microsoft Edge** | Versi 85 | Agustus 2020 (Kompatibel Penuh) |
| **Mozilla Firefox** | Versi 79 | Juli 2020 (Kompatibel Penuh) |
| **Apple Safari** | Versi 14.1 | April 2021 (Kompatibel Penuh) |
| **Opera** | Versi 71 | September 2020 (Kompatibel Penuh) |
| **Node.js** | Versi 15.0.0+ (LTS 16+) | Didukung secara *native* tanpa flag eksperimental |

## Reference

* Refsnes Data. (2026). *ECMAScript 2021*. W3Schools. https://www.w3schools.com/js/js_2021.asp
