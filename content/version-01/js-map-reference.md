---
date: 2026-12-28T11:45:00+07:00
title: "JavaScript Map Reference"
group: "JavaScript"
sorts: 97
terms: "programing"
owner: "Kaesya Nursyafitri"
description: "Explanation of Map methods and properties, including code examples and output"
---
## General
Map menyimpan data dalam pasangan key dan value. Referensi ini memuat method dan property untuk membuat, membaca, mengubah, dan menghapus isi Map.
## Attribute
| Nama | Jenis | Keterangan |
|---|---|---|
| `new Map()` | Constructor | Membuat objek Map baru |
| `set()` | Method | Menyimpan nilai pada sebuah key |
| `get()` | Method | Mengambil nilai berdasarkan key |
| `has()` | Method | Memeriksa apakah sebuah key ada |
| `size` | Property | Berisi jumlah entri |
| `delete()` | Method | Menghapus satu entri berdasarkan key |
| `clear()` | Method | Menghapus semua entri |
| `forEach()` | Method | Menjalankan callback sekali untuk tiap pasangan key dan value |
| `entries()` | Method | Mengembalikan iterator berisi pasangan `[key, value]` |
| `keys()` | Method | Mengembalikan iterator berisi key |
| `values()` | Method | Mengembalikan iterator berisi value |
| `groupBy()` | Method | Mengelompokkan elemen menurut nilai yang dikembalikan callback |
## Example
Contoh dijalankan dengan Node.js v22.
###  code snipet 1
**new Map()**
Membuat objek Map baru.
```js
const buah = new Map([["apel", 500], ["pisang", 300]]);
console.log(buah);
```
**Output:**
```text
Map(2) { 'apel' => 500, 'pisang' => 300 }
```
###  code snipet 2
**set()**
Menyimpan nilai pada sebuah key.
```js
const buah = new Map();
buah.set("apel", 500);
console.log(buah);
```
**Output:**
```text
Map(1) { 'apel' => 500 }
```
###  code snipet 3
**get()**
Mengambil nilai berdasarkan key.
```js
const buah = new Map([["apel", 500], ["pisang", 300]]);
console.log(buah.get("apel"));
```
**Output:**
```text
500
```
###  code snipet 4
**delete()**
Menghapus satu entri berdasarkan key.
```js
const buah = new Map([["apel", 500], ["pisang", 300]]);
buah.delete("apel");
console.log(buah);
```
**Output:**
```text
Map(1) { 'pisang' => 300 }
```
###  code snipet 5
**forEach()**
Menjalankan callback sekali untuk tiap pasangan key dan value.
```js
const buah = new Map([["apel", 500], ["pisang", 300]]);
buah.forEach((harga, nama) => {
  console.log(nama + ": " + harga);
});
```
**Output:**
```text
apel: 500
pisang: 300
```
## Security and Privacy
Tidak berpengaruh terhadap keamanan dan privasi.
## Technical Summary
- Data diakses menggunakan key.
- `size` adalah property, sedangkan operasi lainnya dipanggil sebagai fungsi.
- `entries()`, `keys()`, dan `values()` mengembalikan iterator.
## Spesifications
| Item | Keterangan |
|---|---|
| Teknologi | Objek Map pada JavaScript |
| Dokumen spesifikasi | Tidak dibahas di sumber |
## Compability
| Teknologi | Informasi dari sumber |
|---|---|
| Browser | Tidak dibahas |
| Teknologi lain | Tidak dibahas |
## Reference
- W3Schools. (n.d.). *JavaScript map reference*. Retrieved December 28, 2026, from https://www.w3schools.com/js/js_map_reference.asp
