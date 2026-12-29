---
date: 2026-12-28T20:16:00+07:00
title: "JavaScript RegExp Patterns"
group: "JavaScript"
sorts: 145
terms: "programing"
owner: Sarah Nabila Ramadhanti
description: "A comprehensive guide to Regular Expression (RegExp) patterns in JavaScript, covering Flags, Character Classes, Metacharacters, Assertions, and Quantifiers."
---

## General
**JavaScript RegExp Patterns** (Pola Ekspresi Reguler) adalah urutan karakter yang membentuk pola pencarian (*search pattern*). Pola ini digunakan untuk melakukan pencocokan teks, pencarian, validasi input, serta manipulasi string secara efisien di dalam JavaScript menggunakan objek `RegExp` atau metode string bawaan seperti `match()`, `replace()`, `search()`, dan `split()`.

## Attribute
Berikut adalah komponen dan atribut utama yang membentuk pola RegExp dalam JavaScript:

* **Flags (Modifier):** Karakter tambahan di akhir pola untuk mengubah perilaku pencarian, seperti `/g` (pencarian global), `/i` (tidak peka huruf besar/kecil), `/m` (pencocokan multibaris), `/s` (dotall), `/u` (dukungan Unicode), `/v` (dukungan Unicode tingkat lanjut), `/y` (pencarian *sticky*), dan `/d` (indeks *substring*).
* **Character Classes:** Karakter di dalam tanda kurung siku `[...]` untuk mencocokkan salah satu karakter dalam himpunan atau rentang tertentu (misalnya `[a-z]`, `[0-9]`, atau negasinya `[^a-z]`).
* **Metacharacters:** Karakter dengan makna khusus dalam pencarian pola, seperti `.` (*wildcard*), `\d` (digit), `\w` (karakter kata/alfanumerik), `\s` (spasi/whitespace), `\n` (baris baru), dan `\p{}` (properti Unicode).
* **Assertions:** Penanda batas dan *lookarounds* yang memeriksa posisi atau konteks tanpa ikut menyertakan karakter ke dalam hasil kecocokan, seperti `^` (awal string/baris), `$` (akhir string/baris), `\b` (batas kata), `(?=...)` (*positive lookahead*), dan `(?<=...)` (*positive lookbehind*).
* **Quantifiers:** Simbol yang menentukan jumlah kemunculan karakter atau ekspresi sebelumnya, yaitu `+` (minimal satu), `*` (nol atau lebih), `?` (nol atau satu), `{n}` (tepat $n$ kali), `{n,m}` (antara $n$ hingga $m$ kali), dan `{n,}` (minimal $n$ kali).

## Example

Berikut adalah 5 contoh kode penerapan JavaScript RegExp Patterns yang berbeda dari referensi W3Schools:

### code snipet 1
```javascript
// Validasi format kode transaksi (3 huruf kapital diikuti tanda hubung dan 4-6 digit)
const kodeTransaksi = "INV-202609";
const polaKode = /^[A-Z]{3}-\d{4,6}\$/;

console.log(polaKode.test(kodeTransaksi)); // Output: true
```

### code snipet 2
```javascript
// Ekstraksi semua tagar (hashtag) beserta indeks posisinya menggunakan flag /g dan /d
const postingan = "Belajar #JavaScript dan #RegExp sangat menyenangkan!";
const polaTagar = /#\w+/gd;

const hasil = [...postingan.matchAll(polaTagar)];
console.log(hasil[0][0]); // Output: "#JavaScript"
console.log(hasil[0].indices[0]); // Output: [8, 19]
```

### code snipet 3
```javascript
// Menggunakan Positive Lookbehind (?<=...) untuk mengambil nominal harga setelah mata uang "Rp"
const katalog = "Harga kopi Rp25000 dan roti Rp15000";
const polaHarga = /(?<=Rp)\d+/g;

console.log(katalog.match(polaHarga)); // Output: ["25000", "15000"]
```

### code snipet 4
```javascript
// Menyensor nomor telepon kecuali 4 digit terakhir menggunakan Quantifier dan Lookahead
const nomorTelepon = "081234567890";
const polaSensor = /\d(?=\d{4})/g;

const nomorTersensor = nomorTelepon.replace(polaSensor, "*");
console.log(nomorTersensor); // Output: "********7890"
```

### code snipet 5
```javascript
// Mencocokkan karakter huruf non-ASCII dan emoji menggunakan properti Unicode (\p{}) dan flag /u
const teksCampuran = "Halo Dunia 🌍! Belajar Café & Naïve";
const polaHurufUnicode = /\p{L}+/gu;

console.log(teksCampuran.match(polaHurufUnicode)); 
// Output: ["Halo", "Dunia", "Belajar", "Café", "Naïve"]
```

## Security and Privacy
* **Regular Expression Denial of Service (ReDoS):** Penggunaan *quantifier* bersarang atau ambiguitas pada pola (seperti `(a+)+$`) dapat menyebabkan *catastrophic backtracking*. Hal ini membuat mesin JavaScript menghabiskan waktu pemrosesan CPU secara eksponensial saat mengevaluasi input berbahaya dan berpotensi membekukan aplikasi.
* **Sanitasi Input Dinamis:** Jangan pernah memasukkan string langsung dari input pengguna ke dalam konstruktor `new RegExp(userInput)` tanpa melakukan *escaping* pada karakter meta terlebih dahulu untuk mencegah injeksi pola regex.
* **Kebocoran Data Sensitif:** Saat menggunakan RegExp untuk menyamarkan (*masking*) data pribadi seperti NIK, nomor kartu kredit, atau kata sandi di log aplikasi, pastikan pola mencakup seluruh variasi format agar tidak ada informasi rahasia yang tertinggal.

## Technical Summary
* **Dua Cara Inisialisasi:** Pola RegExp dapat dibuat menggunakan notasi literal (`/pola/flags`) yang dikompilasi saat skrip dimuat, atau melalui fungsi konstruktor (`new RegExp("pola", "flags")`) yang dikompilasi saat *runtime*.
* **Evaluasi Berbasis Backtracking:** Mesin RegExp JavaScript (seperti Irregexp pada V8) bekerja secara *greedy* secara default saat mengevaluasi *quantifier*, yang berarti mesin akan mencocokkan karakter sebanyak mungkin sebelum mundur (*backtrack*) jika sisa pola tidak terpenuhi.
* **Status State pada Flag Global:** Objek `RegExp` yang memiliki flag `/g` atau `/y` menyimpan properti `lastIndex`, sehingga pemanggilan metode seperti `exec()` atau `test()` secara berulang akan melanjutkan pencarian dari posisi indeks terakhir yang ditemukan.

## Spesifications
* **Standar Bahasa:** ECMAScript Language Specification (ECMA-262) – Bagian *RegExp (Regular Expression) Objects*.
* **Evolusi Fitur Utama:**
  * **ES5 (2009):** Mendukung dasar sintaks RegExp dengan flag `/g`, `/i`, dan `/m`.
  * **ES6 / ES2015:** Menambahkan flag `/u` (Unicode) dan `/y` (*sticky*).
  * **ES2018:** Menambahkan flag `/s` (*dotAll*), *Lookbehind Assertions* (`(?<=...)`, `(?<!...)`), dan *Unicode Property Escapes* (`\p{...}`).
  * **ES2022:** Menambahkan flag `/d` (*match indices*).
  * **ES2024:** Menambahkan flag `/v` (*Unicode sets* dan operasi himpunan karakter).

## Compability

| Fitur / Flag RegExp | Google Chrome | Mozilla Firefox | Apple Safari | Microsoft Edge | Node.js |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Dasar RegExp (`/g`, `/i`, `/m`) | 1+ | 1+ | 1+ | 12+ | 0.10+ |
| Flag `/u` & `/y` (ES2015) | 50+ | 46+ | 10+ | 13+ | 6.0+ |
| Flag `/s`, Lookbehind, `\p{}` (ES2018) | 64+ | 78+ | 16.4+ | 79+ | 10.0+ |
| Flag `/d` Match Indices (ES2022) | 90+ | 88+ | 15+ | 90+ | 16.0+ |
| Flag `/v` Unicode Sets (ES2024) | 112+ | 116+ | 17+ | 112+ | 20.0+ |

## Reference
- MDN Web Docs. (n.d.). RegExp. Mozilla. https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/RegExp
- W3Schools. (n.d.). JavaScript RegExp Patterns. W3Schools Online Web Tutorials. https://www.w3schools.com/js/js_regexp_patterns.asp
