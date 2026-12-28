---
date: 2026-12-28T09:00:00+07:00
title: "ECMAScript 2016 (JavaScript 2016)"
group: "JS Versions"
sorts: 182
terms: "programing"
owner: Leon Razan Armani
description: "Overview of ECMAScript 2016 (ES7) features including the exponentiation operator (**), exponentiation assignment (**=), and Array.prototype.includes() with browser support and 5 code examples."
---

## General

**ECMAScript 2016 (ES2016 / ES7)** merupakan pembaruan ringkas namun sangat berguna bagi JavaScript yang telah didukung penuh pada seluruh browser modern sejak **Maret 2017**. Edisi ini memperkenalkan tiga fitur inti yang menyederhanakan operasi pemangkatan dan pencarian elemen di dalam *array*.

### Operator Pemangkatan (Exponentiation Operator)

Operator pemangkatan (`**`) memangkatkan operand pertama dengan operand kedua:

```javascript
let x = 5;
let z = x ** 2;
```

Ekspresi `x ** y` memberikan hasil yang sama persis dengan `Math.pow(x, y)`:

```javascript
let x = 5;
let z = Math.pow(x, 2);
```

### Operator Penugasan Pemangkatan (Exponentiation Assignment)

Operator penugasan pemangkatan (`**=`) memangkatkan nilai suatu variabel dengan operand di sebelah kanan lalu menugaskan hasilnya kembali ke variabel tersebut:

```javascript
let x = 5;
x **= 2;
```

### Metode JavaScript `Array.includes()`

ECMAScript 2016 menambahkan `Array.prototype.includes()` yang memungkinkan kita memeriksa secara langsung apakah sebuah elemen tertentu terdapat di dalam sebuah *array*:

```javascript
const fruits = ["Banana", "Orange", "Apple", "Mango"];

fruits.includes("Mango");
```

## Attribute

Daftar lengkap fitur baru yang diperkenalkan pada JavaScript 2016:

| Fitur | Kategori | Deskripsi |
| :--- | :--- | :--- |
| `**` | Operator Aritmetika | Memangkatkan operand pertama dengan operand kedua (setara `Math.pow(x, y)`) |
| `**=` | Operator Penugasan | Memangkatkan nilai variabel dengan operand kanan lalu menyimpannya kembali |
| `Array.prototype.includes(val, fromIndex)` | Metode Array | Memeriksa apakah suatu elemen ada di dalam *array* dan mengembalikan `true` atau `false` (mendukung deteksi `NaN`) |

## Example

### code snipet 1

**Operator Pemangkatan (`**`) Dibandingkan dengan `Math.pow()`**

```javascript
const sisi = 6;
const luasPersegi = sisi ** 2;
const volumeKubus = sisi ** 3;
const akar = 81 ** 0.5;
const pangkatNegatif = 2 ** -3;

console.log("Luas persegi (6 ** 2)     :", luasPersegi);
console.log("Volume kubus (6 ** 3)     :", volumeKubus);
console.log("Sama dengan Math.pow(6, 3):", volumeKubus === Math.pow(6, 3));
console.log("Akar kuadrat (81 ** 0.5)  :", akar);
console.log("Pangkat negatif (2 ** -3) :", pangkatNegatif);
```

Output:
```text
Luas persegi (6 ** 2)     : 36
Volume kubus (6 ** 3)     : 216
Sama dengan Math.pow(6, 3): true
Akar kuadrat (81 ** 0.5)  : 9
Pangkat negatif (2 ** -3) : 0.125
```

### code snipet 2

**Pemangkatan Bertahap dengan Operator Penugasan `**=`**

```javascript
let angka = 3;
console.log("Nilai awal         :", angka);

angka **= 2;
console.log("Setelah angka **= 2:", angka);

angka **= 3;
console.log("Setelah angka **= 3:", angka);
```

Output:
```text
Nilai awal         : 3
Setelah angka **= 2: 9
Setelah angka **= 3: 729
```

### code snipet 3

**Mengecek Keberadaan Elemen Array dengan `includes()`**

```javascript
const bahasa = ["Kotlin", "Rust", "JavaScript", "HTML", "PHP"];

console.log("Ada Rust?       :", bahasa.includes("Rust"));
console.log("Ada Python?     :", bahasa.includes("Python"));
console.log("Ada javascript? :", bahasa.includes("javascript"));
```

Output:
```text
Ada Rust?       : true
Ada Python?     : false
Ada javascript? : false
```

### code snipet 4

**Parameter Indeks Awal dan Deteksi `NaN` pada `Array.includes()`**

```javascript
const data = [10, 20, NaN, 40, 20];

console.log("Ada 20 dari indeks 0  :", data.includes(20, 0));
console.log("Ada 20 dari indeks 2  :", data.includes(20, 2));
console.log("Ada 10 dari indeks 1  :", data.includes(10, 1));
console.log("Deteksi NaN (includes):", data.includes(NaN));
console.log("Deteksi NaN (indexOf) :", data.indexOf(NaN) !== -1);
```

Output:
```text
Ada 20 dari indeks 0  : true
Ada 20 dari indeks 2  : true
Ada 10 dari indeks 1  : false
Deteksi NaN (includes): true
Deteksi NaN (indexOf) : false
```

### code snipet 5

**Gabungan Fitur ES2016 (`includes()`, `**=`, dan `**`) dalam Perhitungan Skor Bonus**

```javascript
const pesertaBonus = ["Leon", "Ayu", "Rizziq"];
const peserta = [
  { nama: "Leon", level: 2, poin: 4 },
  { nama: "Hasan", level: 2, poin: 4 }
];

for (const p of peserta) {
  let total = p.poin;
  if (pesertaBonus.includes(p.nama)) {
    total **= p.level;
    console.log(`${p.nama} mendapat bonus! Skor (${p.poin} ** ${p.level}) = ${total}`);
  } else {
    const target = p.poin ** 1;
    console.log(`${p.nama} tidak mendapat bonus. Skor tetap = ${target}`);
  }
}
```

Output:
```text
Leon mendapat bonus! Skor (4 ** 2) = 16
Hasan tidak mendapat bonus. Skor tetap = 4
```

## Security and Privacy

- **Validasi batas pangkat untuk mencegah *overflow* / *Infinity*:** Eksponen besar dari input pengguna pada `a ** b` (terutama bila digunakan bersama `BigInt`) dapat menghabiskan CPU/memori atau menghasilkan `Infinity`; batasi rentang angka masukan sebelum melakukan pemangkatan.
- **Pengecekan daftar izin (*allowlist*) yang akurat:** `Array.includes()` peka huruf besar/kecil (*case-sensitive*) dan membandingkan secara ketat (*SameValueZero*), sehingga sangat baik dipakai untuk validasi *allowlist* peran/nilai dibandingkan perbandingan longgar (`==`), namun pastikan normalisasi huruf bila diperlukan.

## Technical Summary

ECMAScript 2016 menambahkan sintaks infix `**` (bersifat asosiatif kanan, sehingga `2 ** 3 ** 2` berarti `2 ** (3 ** 2)`) beserta bentuk penugasannya `**=`, serta metode `Array.prototype.includes()` yang memakai algoritma *SameValueZero* sehingga dapat mendeteksi `NaN`—mengatasi keterbatasan `indexOf()`. Operator `**` tidak dapat langsung didahului operator unari tanpa tanda kurung (misalnya `(-2) ** 2`, bukan `-2 ** 2`).

## Spesifications

- **Standar:** ECMAScript 2016 Language Specification (ECMA-262, 7th Edition, Juni 2016).
- **Bagian Terkait:** *Exponentiation Operator* (`**`, `**=`) dan *`Array.prototype.includes`* (termasuk *TypedArray.prototype.includes*).

## Compability

JavaScript 2016 didukung penuh di seluruh browser modern sejak Maret 2017, namun **tidak didukung di Internet Explorer**:

| Browser / Runtime | Versi Minimum | Tanggal Rilis / Keterangan |
| :--- | :--- | :--- |
| Chrome | 52 | Juli 2016 |
| Edge | 15 | April 2017 |
| Firefox | 52 | Maret 2017 |
| Safari | 10.1 | Mei 2017 |
| Opera | 39 | Agustus 2016 |
| Internet Explorer | Tidak didukung | Memerlukan transpiler (Babel) atau polyfill |
| Node.js | 7.0+ | Didukung penuh secara bawaan |

## Reference

- W3Schools. (n.d.). *ECMAScript 2016*. W3Schools Online Web Tutorials. https://www.w3schools.com/js/js_2016.asp
