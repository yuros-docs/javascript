---
date: 2026-12-29T02:37:00+07:00
title: "JavaScript 1999 (ES3)"
group: "JavaScript"
sorts: 179
terms: "programing"
owner: Pajrian Dzaky Ramadhan
description: "Gambaran umum mengenai fitur-fitur utama ECMAScript 3 (1999), termasuk ekspresi reguler (regular expressions), penanganan kesalahan *try...catch*, pernyataan *switch*, serta perulangan *do...while*."
---
## General
ECMAScript 3 (ES3) terbit tahun 1999 dan oleh halaman sumber disebut revisi pertama JavaScript. Fitur yang dibahas:

- **Regular expression**, yaitu pola karakter untuk pencarian, misalnya mencari kata tanpa membedakan huruf besar dan kecil.
- **try...catch**, untuk menguji blok kode dan menangani error, misalnya saat memakai variabel yang tidak ada.
- **switch**, untuk memilih blok kode berdasarkan kondisi, misalnya mengubah nomor hari (0 sampai 6) menjadi nama hari, mulai dari Minggu.
- **do...while**, yaitu perulangan yang berjalan minimal sekali karena syaratnya diperiksa setelah blok dijalankan. Variabel syarat harus diubah agar perulangan tidak berjalan selamanya.

## Attributes
ES3 didukung semua browser: Chrome, IE/Edge, Firefox, Safari, dan Opera.

Informasi tambahan: ES3 adalah edisi ketiga standar ECMAScript, sehingga sebutan "revisi pertama" sebaiknya dibaca sebagai pembaruan besar pertama.

## Example
**1. Regular expression**
```javascript
var teks = "Katalog Perpustakaan";
var posisi = teks.search(/perpustakaan/i); // 8
```
**2. try...catch**
```javascript
try {
  total = harga + 1; // harga tidak ada
} catch (err) {
  console.log(err.name); // "ReferenceError"
}
```
**3. switch**
```javascript
var hari = new Date().getDay();
switch (hari) {
  case 0:
    console.log("Libur");
    break;
  case 6:
    console.log("Setengah hari");
    break;
  default:
    console.log("Buka");
}
```
**4. do...while**
```javascript
var i = 0;
do {
  console.log(i);
  i++;
} while (i < 5);
```
**5. Berjalan sekali walau syarat salah**
```javascript
var n = 10;
do {
  console.log("Tetap tampil");
} while (n < 5);
```

## Security dan Privacy
`try...catch` mencegah program berhenti mendadak. Jangan menampilkan detail error internal ke pengguna. Regex yang rumit pada input panjang bisa membuat program sangat lambat (ReDoS).

## Technical Summary
ES3 membawa regular expression, penanganan error, `switch`, dan `do...while`.

## Specification
ECMAScript edisi 3 (1999).

## Compatibility
Didukung semua browser, termasuk yang lama.

## Referensi
W3Schools, *JavaScript 1999 (ES3)*: https://www.w3schools.com/js/js_es3.asp
