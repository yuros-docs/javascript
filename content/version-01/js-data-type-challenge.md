---
date: 2026-12-28T11:52:00+07:00
title: "JavaScript Data Types Code Challenge"
group: "JavaScript"
sorts: 10
terms: "programing"
owner: "Kaesya Nursyafitri"
description: "JavaScript data type challenge solutions, including code and output."
---
## General
Challenge ini melatih destructuring, konversi string ke number, pemeriksaan tipe dengan `typeof`, dan perbedaan hasil penjumlahan tanpa konversi.
## Attribute
| Nama | Keterangan |
|---|---|
| `person` | Objek berisi `firstName` dan `age` |
| `firstName` | String `"John"` |
| `age` | String `"50"` |
| `nextAge` | Number `51` |
| `type` | String `"number"` |
| `wrong` | String `"501"` |
## Example
###  code snipet 1
**Step 1: Destructuring**
Mengambil `firstName` dan `age` dari objek `person`.
```js
const person = {firstName: "John", age: "50"};
const {firstName, age} = person;
console.log(firstName);
console.log(age);
```
**Output:**
```text
John
50
```
###  code snipet 2
**Step 2: Konversi ke number**
`age` berupa string, jadi diubah dengan `Number()` sebelum ditambah 1.
```js
const age = "50";
const nextAge = Number(age) + 1;
console.log(nextAge);
```
**Output:**
```text
51
```
###  code snipet 3
**Step 3: typeof**
Menyimpan tipe data `nextAge` ke variabel `type`.
```js
const nextAge = 51;
const type = typeof nextAge;
console.log(type);
```
**Output:**
```text
number
```
###  code snipet 4
**Step 4: Tanpa konversi**
Menambah angka ke string akan menggabungkan teks.
```js
const age = "50";
const wrong = age + 1;
console.log(wrong);
```
**Output:**
```text
501
```
###  code snipet 5
**Solusi lengkap**
Kode utuh untuk editor W3Schools.
```html
<!DOCTYPE html>
<html>
<body>
<h2>JavaScript Data Types</h2>
<p id="demo"></p>
<script>
const person = {firstName: "John", age: "50"};
// Step 1: unpack firstName and age
const {firstName, age} = person;
// Step 2: convert age, then add 1
const nextAge = Number(age) + 1;
// Step 3: find the type of nextAge
const type = typeof nextAge;
// Step 4: add 1 without converting
const wrong = age + 1;
document.getElementById("demo").innerHTML = firstName + "<br>" +
nextAge + "<br>" + type + "<br>" + wrong;
</script>
</body>
</html>
```
**Output:**
```text
JavaScript Data Types
John
51
number
501
```
## Security and Privacy
Soal tidak membahas keamanan atau privasi.
## Technical Summary
- `Number("50") + 1` menghasilkan `51`.
- `"50" + 1` menghasilkan `"501"`.
- `typeof` mengembalikan nama tipe dalam bentuk string.
## Spesifications
| Item | Keterangan |
|---|---|
| Bahasa | JavaScript dan HTML |
| Konsep | Destructuring, type conversion, `typeof` |
## Compability
| Teknologi | Keterangan |
|---|---|
| Browser | Menjalankan solusi lengkap (memakai `document`) |
| Node.js | Menjalankan snippet 1 sampai 4; `document` tidak tersedia |
## Reference
- W3Schools. (n.d.). *JavaScript data types code challenge*. Retrieved December 28, 2026, from https://www.w3schools.com/js/js_challenges_datatypes.asp
