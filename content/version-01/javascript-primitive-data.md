---
date: 2026-12-27 11:55:00 +0700
title: JavaScript Primitive Data Types
group: JS Tutorial
sorts: 1
terms: Programming, javascript, primitive data types, string, number, boolean, bigint, undefined, null, symbol
owner: Shofi Naqiyya Zahida
description: About 7 data types in JS, including function and examples.
---

## General
JavaScript Primitive Data Types adalah tujuh jenis tipe data dasar yang digunakan untuk menyimpan nilai sederhana, seperti angka, teks, nilai benar atau salah, dan nilai kosong.
## Attributes
### 1. String
Digunakan untuk menyimpan teks atau tulisan. Biasanya ditulis menggunakan tanda kutip (`" "` atau `' '`).
```
let nama = "Andi";
```
### 2. Number
Digunakan untuk menyimpan angka, baik bilangan bulat maupun desimal.
```
let umur = 20;
let tinggi = 165.5;
```
### 3. Boolean
Digunakan untuk menyimpan dua nilai, yaitu `true` (benar) dan `false` (salah).
```
let sudahMakan = true;
```
### 4. BigInt
Digunakan untuk menyimpan angka bulat yang sangat besar.
```
let angka = 1234578901234567890n;
```
### 5. Undefined
Menunjukkan bahwa sebuah variabel sudah dibuat, tetapi belum memiliki nilai.
```
let alamat;
```
### 6. Null
Digunakan untuk menunjukkan bahwa suatu variabel sengaja tidak memiliki nilai.
```
let data = null;
```
### 7. Symbol
Digunakan untuk membuat nilai unik yang tidak sama dengan nilai Symbol lainnya.
```
let id = Symbol();
```
### 8. Perbedaan Undefined dan Null
- `undefined`: variabel belum diberikan nilai.

- `null`: variabel sengaja diberikan nilai kosong.
## Example
### Code snippet 1 - String
```
let nama = "martin";
console.log(nama);
```
Output:
```
martin
```
### Code snippet 2 - Number
```
let umur = 18;
console.log(umur);
```
Output:
```
18
```
### Code snippet 3 - Boolean
```
let benar = true;
console.log(benar);
```
Output:
```
true
```
### Code snippet 4 - Undefined
```
let lover;
console.log(lover);
```
Output:
```
undefined
```
### Code snippet 5 - Null
```
let brand = null;
console.log(brand);
```
Output:
```
null
```
## Security and Privacy
Primitive Data Types tidak secara langsung menyediakan mekanisme keamanan atau perlindungan privasi. Namun, pemilihan tipe data yang tepat membantu pengelolaan informasi dalam program.
## Technical Summary
JavaScript memiliki tujuh tipe data primitive, yaitu String, Number, Boolean, BigInt, Undefined, Null, dan Symbol. Setiap tipe data memiliki fungsi berbeda untuk menyimpan nilai sederhana dalam program.
## Spesifications
- Programming Language: JavaScript.
- Data Types: String, Number, Boolean, BigInt, Undefined, Null, dan Symbol.
- String: Digunakan untuk menyimpan data teks.
- Number: Mendukung bilangan bulat dan desimal.
- Boolean: Memiliki nilai `true` dan `false`.
- BigInt: Digunakan untuk bilangan bulat berukuran besar.
- Undefined: Menunjukkan variabel yang belum memiliki nilai.
- Null: Menunjukkan nilai kosong yang ditetapkan secara sengaja.
- Symbol: Menghasilkan nilai identifier yang unik.
- Type Checking: Dapat menggunakan operator `typeof` untuk memeriksa tipe data.
- Standard: ECMAScript (ECMA-262).
## Compability
| Component | Compatibility |
|:---|:---|
| JavaScript | Mendukung tujuh tipe data primitive. |
| ECMAScript | Mendefinisikan tipe data primitive dalam standar bahasa JavaScript. |
| Google Chrome | Mendukung tipe data primitive JavaScript. |
| Mozilla Firefox | Mendukung tipe data primitive JavaScript. |
| Microsoft Edge | Mendukung tipe data primitive JavaScript. |
| Safari | Mendukung tipe data primitive JavaScript. |
| Node.js | Mendukung penggunaan tipe data primitive JavaScript. |
| BigInt | Didukung pada browser modern dan lingkungan JavaScript yang mendukung BigInt. |
| Symbol | Didukung pada lingkungan JavaScript modern. |
## Reference
W3Schools. (n.d.). _JavaScript primitive data types_. [W3schools.](https://www.w3schools.com/js/js_datatypes_primitives.asp)

Mozilla. (n.d.). _JavaScript data types and data structures_. [MDN Web Docs.](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Data_structures)

ECMA International. (n.d.). _ECMAScript language specification_. [ECMA.](https://tc39.es/ecma262/)
