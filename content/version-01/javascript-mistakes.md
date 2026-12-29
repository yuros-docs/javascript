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
## Security and Privacy
Kesalahan dalam penulisan JavaScript tidak hanya memengaruhi hasil program, tetapi juga bisa berdampak pada pengolahan data. 
## Technical Summary
JavaScript Common Mistakes membahas sepuluh kesalahan umum dalam penulisan kode JavaScript, mulai dari penggunaan operator, perbandingan nilai, pengolahan angka desimal, penulisan string, hingga penggunaan return, array, koma, dan nilai undefined serta null.
## Spesifications
- Programming Language: JavaScript.
- Assignment Operator: Menggunakan `=` untuk memberikan nilai kepada variabel.
- Comparison Operator: Menggunakan `==` dan `===` untuk membandingkan nilai.
- Addition and Concatenation: Menggunakan operator `+` untuk menjumlahkan angka atau menggabungkan teks.
- Number Representation: Menggunakan sistem floating point untuk menyimpan angka.
- String: Digunakan untuk menyimpan dan mengolah data berbentuk teks.
- Function: Menggunakan `return` untuk mengembalikan hasil dari fungsi.
- Array: Menyimpan beberapa data dengan indeks berupa angka.
- Object: Menyimpan data menggunakan pasangan nama properti dan nilai.
- Standard: Mengacu pada ECMAScript (ECMA-262).
## Compability
| Component | Compatibility |
|:---|:---|
| JavaScript | Mendukung penggunaan operator, string, angka, function, array, dan object yang dibahas dalam materi. |
| ECMAScript | Menjadi standar yang mengatur aturan penulisan dan perilaku JavaScript. |
| Google Chrome | Mendukung fitur JavaScript yang digunakan dalam materi. |
| Mozilla Firefox | Dapat menjalankan kode JavaScript dengan fitur yang dibahas. |
| Microsoft Edge | Mendukung penggunaan sintaks dan fitur JavaScript tersebut. |
| Safari | Dapat menjalankan kode JavaScript sesuai fitur yang didukung browser. |
| Node.js | Mendukung penggunaan JavaScript untuk menjalankan program di luar browser. |
| Web Browser | Dapat menjalankan kode JavaScript melalui browser yang memiliki dukungan JavaScript. |
## Reference
W3Schools. (n.d.). _JavaScript mistakes_. [W3schools.](https://www.w3schools.com/js/js_mistakes.asp)
