---
date: 2026-12-27 12:00:00 +0700
title: JavaScript Mistakes
group: JS Tutorial
sorts: 1
terms: Programming, javascript, common mistakes, assignment operator, comparison, concatenation, floats
owner: Shofi Naqiyya Zahida
description: About 10 common mistakes while writing JS code including the examples
---

## General
JavaScript Common Mistakes adalah kumpulan kesalahan umum yang sering terjadi saat menulis kode JavaScript. Kesalahan tersebut dapat menyebabkan program menghasilkan output yang tidak sesuai atau mengalami error.
## Attributes
### 1. Assignment Operator (= dan ==)
`=` digunakan untuk memberikan nilai, sedangkan `==` digunakan untuk membandingkan nilai.
```
let x = 0;
if (x == 0)
```
### 2. Loose Comparison (== dan ===)
`==` membandingkan nilai saja, sedangkan `===` membandingkan nilai dan tipe data.
```
let x = 10;
let y = "10";
if (x === y)
```
### 3. Addition & Concatenation
Operator `+` bisa digunakan untuk menjumlahkan angka atau menggabungkan teks.
```
let x = 10;
x = 10 + 5;
let y = 10;
y += "5";
```
### 4. Misunderstanding Floats
Perhitungan desimal terkadang menghasilkan angka yang tidak tepat.
```
let x = 0.1;
let y = 0.2;
let z = x + y;
```
### 5. Breaking a JS String
Teks tidak boleh dipisahkan sembarangan ke baris baru karena bisa menyebabkan error.
```
let x = "Hello
World!";
```
### 6. Misplacing Semicolon
Salah menempatkan titik koma bisa membuat kondisi if tidak berjalan sesuai harapan.
```
if (x == 19);
{
    // code block
}
```
### 7. Breaking a Return Statement
Penulisan `return` tidak boleh dipisahkan dari nilai yang ingin dikembalikan.
```
function myFunction(a) {
    let power = 10;
    return
    a * power;
}
```
### 8. Accessing Arrays with Named Indexes
Array menggunakan nomor sebagai index, bukan nama.
```
const person = [1];
person[0] = "John";
person[1] = "Doe";
person[2] = 46;
```
### 9. Ending Definitions with a Comma
Koma di akhir object atau array perlu diperhatikan, terutama saat menggunakan JSON.
```
const points = [40, 100, 1, 5, 25, 10];
```
### 10. Undefined is Not Null
undefined berarti belum memiliki nilai, sedangkan null berarti sengaja dikosongkan.
```
if (typeof myObj !== "undefined" && myObj !== null)
```
## Example
### Code snippet 1 - Assignment Operator
```
let x = 0;
if (x == 5)
```
### Code snippet 2 - Loose Comparison
```
let x = 20;
let y = "20";
if (x === y)
```
### Code snippet 3 - Addition & Concatenation
```
let x = 5;
x = 5 + 3;
let y = 5;
y += "3";
```
### Code snippet 4 - Misunderstanding Floats
```
let x = 0.3;
let y = 0.6;
let z = x + y;
```
### Code snippet 5 - Breaking a Return Statement
```
function myFunction(a) {
    let power = 5;
    return a * power;
}
```
## Technical Summary
JavaScript Common Mistakes membahas sepuluh kesalahan umum dalam penulisan kode JavaScript, mulai dari penggunaan operator, perbandingan nilai, pengolahan angka desimal, penulisan string, hingga penggunaan return, array, koma, dan nilai undefined serta null.
## Reference
W3Schools. (n.d.). _JavaScript mistakes_. [W3schools.](https://www.w3schools.com/js/js_mistakes.asp)
