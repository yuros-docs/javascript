---
date: 2026-12-29T19:10:00+07:00
title: "JavaScript Number Reference"
group: "JavaScript"
sorts: 109 
terms: "programing"
owner: Annisa Salsabila
description: "A reference containing a list of the properties and methods of the Number object in JavaScript, along with their functions and uses"
---

## General
Direvisi pada bulan Juli 2025

## Attribute
1. `constructor` Mengembalikan fungsi yang digunakan untuk membuat prototipe Number Javascript.
2. `EPSILON` Mengembalikan selisih antara angka 1 dan angka terkecil yang lebih besar dari 1.
3. `isFinite()` Memeriksa apakah suatu nilai merupakan angka yang terbatas.
4. `isInteger()` Memeriksa apakah suatu nilai adalah bilangan bulat.
5. `isNaN()` Memeriksa apakah suatu nilai merupakan Number.NaN
6. `isSafeInteger()` Memeriksa apakah suatu nilai merupakan bilangan bulat yang aman.
7. `MAX_SAFE_INTEGER` Mengembalikan nilai bilangan bulat aman maksimum dalam JavaScript.
8. `MIN_SAFE_INTEGER` Mengembalikan nilai bilangan bulat aman minimum dalam JavaScript.
9. `MAX_VALUE` Menunjukkan nilai angka terbesar yang memiliki kemungkinan dalam JavaScript.
10. `MIN_VALUE` Menunjukkan nilai angka terkecil yang memiliki kemungkinan dalam JavaScript.
11. `NaN` Meenunjukkan nilai yang bukan angka.
12. `NEGATIF_INFINITY` Menunjukkan nilai negatif tak terhingga yang muncul akibat kondisi overflow.
13. `POSITIF_INFINITY` Menunjukkan nilai positif tak terhingga yang muncul akibat kondisi overflow.
14. `parseFloat()` Mengubah teks menjadi angka desimal.
15. `parseInt()` Mengubah teks menjadi bilangan bulat.
16. `protorype` Memungkinkan penambahan properti dan metode pada suatu objek.
17. `toExponential(x)` Mengubah angka ke dalam bentuk notasi eksponensial.
18. `toFixed (x)` Mengatur jumlah angka di belakang koma sesuai nilai x.
19. `toLocaleString()` Mengubah angka menjadi string berdasarkan pengaturan lokal.
20. `toPrecision(x)` Memformat angka menjadi panjang sesuai nilai x.
21. `toString()` Mengubah nilai angka menjadi string.
22. `valueOf()` Mengembalikan nilai primitif dari suatu bilangan.

## Example
### Code Snippet 1
```
let angka = 25;
console.log(Number.isInteger(angka));
```

### Code Snippet 2 
```
let angka = 100;
console.log(Number.isFinite(angka));
```

### Code Snippet 3 
```
let angka = "12.5";
let hasil = Number.parseFloat(angka);
console.log(hasil);
```

### Code Snippet 4
```
let angka = 12.5678;
console.log(angka.toFixed(2));
```

### Code Snippet 5 
```
let angka = 100;
let hasil = angka.toString();
console.log(hasil);
```

### Security and Privacy
Penggunaan objek Number pada JavaScript umumnya tidak melibatkan akses langsung terhadap informasi pribadi pengguna.

Namun, beberapa hal perlu diperhatikan:
1. Validasi nilai numerik sebelum digunakan dalam perhitungan.
2. Periksa nilai NaN dan Infinity untuk menghindari hasil perhitungan yang tidak diharapkan.
3. Jangan mengandalkan bilangan biasa untuk menyimpan nilai yang membutuhkan ketelitian melebihi batas aman JavaScript.
4. Hindari penggunaan nilai numerik yang berasal dari input pengguna tanpa pemeriksaan terlebih dahulu.

## Technical Summary
Semua metode angka mengembalikan nilai baru ketika digunakan. Metode-metode tersebut tidak mengubah nilai angka asli yang digunakan.

## Specifications
| Komponen | Spesifikasi |
|---|---|
| Bahasa pemrograman | JavaScript |
| Objek | Number |
| Tipe data | Number |
| Standar | ECMAScript |
| Penggunaan | Pengolahan dan pemformatan angka |
| Ekstensi file | `.js` atau `.html` |
| Pengodean karakter | UTF-8 |
| Editor | Visual Studio Code, Notepad, atau editor teks lainnya |

## Compatibility
| Teknologi | Kompatibilitas | Keterangan |
|---|---|---|
| HTML5 | Mendukung | JavaScript dapat digunakan di dalam dokumen HTML. |
| CSS3 | Tidak langsung | CSS tidak menyediakan objek Number, tetapi dapat bekerja bersama JavaScript. |
| JavaScript | Mendukung | Number merupakan objek bawaan JavaScript. |
| Web Browser | Mendukung | Dapat digunakan pada browser yang mendukung JavaScript. |
| Node.js | Mendukung | Objek Number tersedia dalam lingkungan Node.js. |

## Reference
* W3Schools. (2025, July). JavaScript number reference. https://www.w3schools.com/js/js_number_reference.asp
