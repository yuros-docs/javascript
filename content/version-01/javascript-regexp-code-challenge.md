---
date: 2026-12-28T23:52:00+07:00
title: "JavaScript RegExp Code Challenge"
group: "JavaScript"
sorts: 136
terms: "programming"
owner: Maritza Rafaliandra Yudhistira
description: "Explanation of HTML Basics and Writing Examples"
---

## General
Kerjakan empat langkah berikut di dalam elemen <script>:
1. Buat pola bernama phone untuk mencocokkan nomor telepon berformat 3 digit, tanda strip (-), lalu 4 digit, dengan flag g (global).
2. Ambil semua nomor telepon memakai match(), lalu simpan ke variabel numbers.
3. Periksa dengan test() apakah text diawali kata "call", tanpa membedakan huruf besar dan kecil. Simpan hasilnya di startsWithCall.
4. Ganti setiap angka dalam teks dengan "#" memakai replace(), lalu simpan hasilnya ke variabel hidden.

## Attribute
text "Call 555-1234 or 555-9876 today."

## Example
### Contoh 1. 
```javascript
<!DOCTYPE html>
<html>
<body>

<h2>Find the Phone Numbers</h2>
<p id="demo"></p>

<script>
const text = "Call 666-2227 or 666-2022 today.";

const phone = /\d{3}-\d{4}/g;
  
const numbers = text.match(phone);

const startsWithCall = /^call/i.test(text);

const hidden = text.replace(/\d/g, "#");

document.getElementById("demo").innerHTML =
    numbers + "<br>" +
    startsWithCall + "<br>" +
    hidden;

</script>

</body>
</html>
```
**Output**

666-2227, 666-2022

true

Call ###-#### or ###-#### today.

### Contoh 2. 
```javascript
let email = "maraw@gmail.com";
let pola = /^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$/;

let hasil = pola.test(email);

console.log(hasil);
```
**Output** 

true

### Contoh 3. 
```javacript
let teks = "Saya membeli 3 buku dan 2 pensil.";
let hasil = teks.match(/[0-9]+/g);

console.log(hasil);
```
**Output**

["3", "2"]

### Contoh 4. 
```javascript
let teks = "belajar javascript regexp";
let hasil = teks.replace(/\s/g, "-");

console.log(hasil);
```
**Output** 

belajar-javascript-regexp

### Contoh 5. 
```javascript
let nomor = "123-4567";
let pola = /^\d{3}-\d{4}$/;

if (pola.test(nomor)) {
    console.log("Format nomor valid");
} else {
    console.log("Format nomor tidak valid");
}
```
**Output**

Format nomor valid


## Security and Privacy
Bagian security and privacy tidak ada dalam halaman

## Technical Summary
Bagian technical summary tidak ada dalam halaman 

## Spesifications
Bagian spesifications tidak ada dalam hamanan

## Compability
| Browser | Kompatibilitas |
| ------- | -------------- | 
| Chrome | Didukung | 
| Firefox | Didukung |
| Edge | Didukung |
| Safari | Didukung |
| Opera | Didukung |

## Reference
W3Schools. (n.d.). JavaScript RegExp challenges. Retrieved December 28, 2026, from https://www.w3schools.com/js/js_challenges_regexp.asp
