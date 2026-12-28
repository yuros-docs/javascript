---
date: 2026-12-28T11:55:00+07:00
title: "JavaScript Booleans"
group: "JavaScript"
sorts: 76
terms: "programing"
owner: Sinta Nurjannah
description: "An explanation of the Boolean data type in JavaScript (true and false), the concept of truthy/falsy, and its use in logical comparisons.."
---

## General
Boolean di JavaScript adalah tipe data primitif yang hanya memiliki dua kemungkinan nilai: `true` (benar) atau `false` (salah). Konsep ini sangat penting dalam pemrograman karena hampir semua pengambilan keputusan (seperti dalam pernyataan `if`, *loop*, dan perbandingan) bergantung pada nilai boolean untuk menentukan jalur kode mana yang harus dijalankan.

## Attribute
- Nilai Tetap: Hanya `true` atau `false` (ditulis dengan huruf kecil semua).
- Fungsi `Boolean()`: Fungsi bawaan JavaScript untuk mengecek apakah sebuah ekspresi atau variabel bernilai benar (*truthy*) atau salah (*falsy*).
- Nilai *Falsy*: `0`, `-0`, `""` (string kosong), `undefined`, `null`, `NaN`, dan `false` itu sendiri akan selalu dianggap `false`.
- Nilai *Truthy*: Semua nilai selain yang disebutkan di atas (seperti angka selain 0, string berisi teks, objek, dan array) akan dianggap `true`.

## Example
Berikut adalah lima contoh penerapan tipe data Boolean dalam kasus sederhana beserta outputnya.

### Contoh 1
Perbandingan Angka Sederhana
```javascript
let lebihBesar = 10 > 5;
let lebihKecil = 10 < 5;
console.log(lebihBesar, lebihKecil);

Output:
```text
false
```

### Contoh 2
Menggunakan Fungsi Boolean() pada Nilai Truthy
```JavaScript
let teks = "Halo";
let angka = 100;
console.log(Boolean(teks), Boolean(angka));

Output:
```text
true
```

### Contoh 3
Menggunakan Fungsi Boolean() pada Nilai Falsy
```JavaScript
let nol = 0;
let kosong = "";
console.log(Boolean(nol), Boolean(kosong));

Output:
```text
false
```

### Contoh 4
Cek Kesamaan Nilai dan Tipe Data (===)
```JavaScript
let angka = 5;
let teksAngka = "5";
console.log(angka === teksAngka);

Output:
```text
false
```

### Contoh 5
Boolean dalam Pengecekan Variabel Kosong
```JavaScript
let namaPengguna = undefined;
console.log("Apakah nama ada?", Boolean(namaPengguna));
Output:
```text
Apakah nama ada? false
```

## Security and Privacy
- Strict Equality: Selalu gunakan operator === (sama persis nilai dan tipe datanya) alih-alih == untuk menghindari type coercion (konversi tipe otomatis oleh JavaScript) yang bisa menimbulkan bug atau celah keamanan logika.
- Hindari new Boolean(): Jangan membuat boolean sebagai objek menggunakan new Boolean(false), karena objek tersebut justru akan selalu dianggap true dalam kondisi if.

## Technical Summary
Di balik layar, JavaScript memiliki mekanisme konversi tipe (type coercion) ke boolean saat sebuah nilai diletakkan di dalam konteks logika. Nilai primitif true dan false disimpan secara efisien dalam memori sebagai representasi biner (1 dan 0 pada level mesin JavaScript engine). Semua operator perbandingan (>, <, ===, !==) selalu mengembalikan hasil bertipe data Boolean.

## Spesifications
- Standar: ECMAScript (ES1 dan versi setelahnya).
- Tipe Data: Primitive Data Type (typeof true === "boolean").
- Global Wrapper: Boolean Object (untuk fungsi konversi Boolean(value)).

## Compability
| Teknologi / Browser | Dukungan Minimum | Keterangan |
| --- | --- | --- |
| Google Chrome | Versi 1 | Didukung penuh |
| Mozilla Firefox | Versi 1 | Didukung penuh |
| Safari | Versi 1 | Didukung penuh | 
| Microsoft Edge | Versi 12 | Didukung penuh |
| Node.js | Versi 0.1.0 | Didukung penuh |

### Reference
W3Schools. (n.d.). *JavaScript Booleans*. Diakses pada 28 Desember 2026 dari https://www.w3schools.com/js/js_booleans.asp
