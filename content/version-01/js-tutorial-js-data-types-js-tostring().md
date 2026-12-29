---
date: 2026-12-29T02:55:00+07:00
title: "JavaScript toString()"
group: "JavaScript"
sorts: 18
terms: "programing"
owner: Pajrian Dzaky Ramadhan
description: "Gambaran umum mengenai metode toString() dalam JavaScript untuk mengonversi array, tanggal, angka, fungsi, dan objek menjadi string.

"
---

## General
Method `toString()` di JavaScript dipakai untuk mengubah nilai atau variabel menjadi string (teks). Method ini sudah tersedia bawaan di berbagai tipe data seperti angka, array, tanggal, fungsi, dan objek.

Kegunaan utamanya:
- Mengubah data ke format yang mudah dibaca saat ditampilkan.
- Menjaga kecocokan tipe data ketika butuh string.
- Menyesuaikan tampilan objek untuk antarmuka pengguna atau proses *debugging*.

Perilakunya pada tiap tipe data:
- **Array:** mengembalikan semua elemen array yang dipisah dengan koma.
- **Date:** mengembalikan teks tanggal dan waktu yang mudah dibaca manusia.
- **Number:** mengembalikan angka dalam bentuk string. Bisa juga menerima basis angka (radix), misalnya `toString(2)` untuk biner.
- **Function:** mengembalikan kode sumber fungsi tersebut sebagai string.
- **Object:** secara default mengembalikan `"[object Object]"`, sehingga biasanya perlu di-*override* agar hasilnya lebih informatif.

## Attributes
| Tipe Data | Hasil `toString()` |
|---|---|
| `Array` | Elemen dipisah koma |
| `Date` | String tanggal dan waktu |
| `Number` | String angka (mendukung basis seperti 2, 8, 16) |
| `Function` | Kode sumber fungsi |
| `Object` | `"[object Object]"` (kecuali di-*override*) |

## Example
**1. Array ke string**
```javascript
const fruits = ["Banana", "Orange", "Apple", "Mango"];
let myList = fruits.toString();
```
**2. Date ke string**
```javascript
const d = new Date();
let text = d.toString();
```
**3. Number ke string (desimal & biner)**
```javascript
let x = 123;
let desimal = x.toString();
let biner = x.toString(2);
```
**4. Function ke string**
```javascript
function multiply(a, b) {
  return a * b;
}
let text = multiply.toString();
```
**5. Object ke string**
```javascript
let person = {
  firstname: "John",
  lastname: "Doe",
};
let text = person.toString(); // "[object Object]"
```

## Security dan Privacy
Tidak ada risiko keamanan langsung. Namun, hati-hati saat memanggil `toString()` pada fungsi atau objek sensitif lalu menampilkannya ke UI atau log karena dapat membocorkan struktur kode atau data internal.

## Technical Summary
Method bawaan JavaScript untuk konversi nilai ke representasi string sesuai tipe datanya.

## Specification
Mengikuti standar ECMAScript. Parameter *radix* pada `Number.prototype.toString()` menerima nilai 2 sampai 36.

## Compatibility
Didukung semua browser modern maupun lama serta Node.js.

## Referensi
W3Schools, *JavaScript toString()*: https://www.w3schools.com/js/js_tostring.asp
