---
date: 2026-12-28T12:10:00+07:00
title: "JavaScript Debugging Errors"
group: "JavaScript"
sorts: 33
terms: "programing"
owner: "Kaesya Nursyafitri"
description: "Explanation of common JavaScript errors, including code examples and their outputs"
---
## General
Pesan error JavaScript terlihat rumit, tetapi biasanya berarti hal sederhana. Pesan tersebut adalah petunjuk tempat mencari masalah.
## Attribute
| Error | Arti |
|---|---|
| `ReferenceError` | Nama belum didefinisikan |
| `TypeError` | Nilai dipakai secara keliru |
| `SyntaxError` | Struktur kode rusak |
| `NaN` | Hasil matematika tidak valid (bukan error) |
## Example
Contoh dijalankan dengan Node.js v22. Teks pesan error di browser lain bisa sedikit berbeda.
###  code snipet 1
**How to Read an Error Message**
Pesan error berisi tiga bagian: jenis error, penjelasan singkat, dan nomor baris. Di console, nomor baris bisa diklik untuk menuju kodenya.
```js
try {
  hitung();
} catch (error) {
  console.log("Jenis     :", error.name);
  console.log("Penjelasan:", error.message);
  console.log("Baris     :", error.stack.match(/:(\d+):\d+/)[1]);
}
```
**Output:**
```text
Jenis     : ReferenceError
Penjelasan: hitung is not defined
Baris     : 2
```
###  code snipet 2
**ReferenceError**
Nama variabel atau fungsi tidak ada, sering karena salah ketik atau belum dideklarasikan.
```js
try {
  console.log(myValue);
} catch (error) {
  console.log(error.name + ": " + error.message);
}
```
**Output:**
```text
ReferenceError: myValue is not defined
```
###  code snipet 3
**ReferenceError: perbaikan**
Periksa ejaan dan deklarasikan variabel dengan `let` atau `const`.
```js
const myValue = 10;
console.log(myValue);
```
**Output:**

```text
10
```
###  code snipet 4
**TypeError**
Nilai dipakai dengan cara yang tidak sah, sering pada `undefined` atau `null`. Cek nilainya dengan `console.log()` sebelum dipakai.
```js
try {
  let x;
  console.log(x.length);
} catch (error) {
  console.log(error.name + ": " + error.message);
}
```
**Output:**
```text
TypeError: Cannot read properties of undefined (reading 'length')
```
###  code snipet 5
**SyntaxError**
Kode tidak bisa dibaca, biasanya karena kurung yang hilang. Script tidak akan berjalan. Contoh memakai `new Function()` agar pesannya bisa ditangkap.

```js
try {
  new Function("if (x == 5 {}");
} catch (error) {
  console.log(error.name + ": " + error.message);
}
```
**Output:**
```text
SyntaxError: Unexpected token '{'
```
###  code snipet 6
**NaN Results**
`NaN` berarti Not a Number. Muncul dari operasi matematika yang tidak valid, tanpa melempar error. Pastikan nilainya angka.
```js
const hasil = "abc" * 5;
console.log(hasil);
console.log(Number.isNaN(hasil));
```
**Output:**
```text
NaN
true
```
###  code snipet 7
**Cannot Read Property of Undefined**
Kesalahan umum pemula: memakai sesuatu yang belum ada isinya.
```js
try {
  let user;
  console.log(user.name);
} catch (error) {
  console.log(error.name + ": " + error.message);
}
```
**Output:**
```text
TypeError: Cannot read properties of undefined (reading 'name')
```
###  code snipet 8
**Cannot Read Property of Undefined: perbaikan**
Isi variabel sebelum property-nya dibaca.
```js
const user = { name: "Budi" };
console.log(user.name);
```
**Output:**
```text
Budi
```
###  code snipet 9
**Debugging Tip**
Jangan abaikan error. Perbaiki error pertama dulu, karena satu error bisa memicu banyak error lain.
```js
try {
  let data;
  console.log(data.length); // perbaiki baris ini dulu
  console.log("Baris ini tidak jalan");
} catch (error) {
  console.log(error.name + ": " + error.message);
}
```
**Output:**
```text
TypeError: Cannot read properties of undefined (reading 'length')
```
## Security and Privacy
Tidak ada dampak ada security daan privacy
## Technical Summary
- Pesan error terdiri dari jenis, penjelasan, dan nomor baris.
- `SyntaxError` menghentikan script sebelum berjalan.
- `NaN` tidak melempar error, sehingga perlu diperiksa sendiri.
- Debugging kode async (`fetch()`, promise, async function) dibahas di halaman lanjutan.
## Spesifications
| Item | Keterangan |
|---|---|
| Bahasa | JavaScript |
| Alat | Console |
| Dokumen spesifikasi | Tidak dibahas di sumber |
## Compability
| Teknologi | Informasi dari sumber |
|---|---|
| Browser | Tidak dibahas |
| Teknologi lain | Tidak dibahas |
## Reference
- W3Schools. (n.d.). *JavaScript debugging errors*. Retrieved December 28, 2026, from https://www.w3schools.com/js/js_debugging_errors.asp
