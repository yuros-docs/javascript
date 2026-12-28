---
date: 2026-12-27 10:00:00 +0700
title: JavaScript Function Intro
group: JS Tutorial
sorts: 1
terms: Programming, javascript, functions, parameters, return
owner: Shofi Naqiyya Zahida
description: About function in JS, start form how to make function, using parameter, and also return.
---
## General
JavaScript Function adalah sekumpulan kode yang dibuat untuk menjalankan tugas tertentu. Function dapat digunakan berulang kali sehingga kita tidak perlu menulis kode yang sama terus-menerus.
## Attributes
### 1. Membuat Function
Function dibuat menggunakan kata kunci function, kemudian diikuti nama fungsi dan tanda kurung.

Contoh:
```
function sapa() {
    console.log("Hello!");
}
```
Output:
```
Hello!
```
### 2. Function dengan Parameter
Digunakan untuk memberikan data ke dalam function.

Contoh:
```
function sapa(nama) {
    console.log("Halo " + nama);
}

sapa("Budi");
```
Output:
```
Halo Budi
```
### 3. Function dengan Return
Digunakan untuk mengembalikan hasil dari sebuah function.

Contoh:
```
function tambah(a, b) {
    return a + b;
}

console.log(tambah(5, 3));
```
Output:
```
8
```
## Example
### Code snippet 1 - Tampilkan Nama
```
function nama() {
    console.log("Andi");
}

nama();
```
Output:
```
Andi
```
### Code snippet 2 - Tampilkan Sapaan
```
function sapa() {
    console.log("hai martin!");
}

sapa();
```
Output:
```
hai martin!
```
### Code snippet 3 - Function dengan Parameter
```
function umur(usia) {
    console.log(usia);
}

umur(17);
```
Output:
```
17
```
### Code snippet 4 - Function Penjumlahan
```
function tambah() {
    console.log(5 + 3);
}

tambah();
```
Output:
```
8
```
### Code snippet 5 - Function Pengurangan
```
function kurang(a, b) {
    return a - b;
}

console.log(kurang(10, 4));
```
Output:
```
6
```
## Technical Summary
JavaScript Function merupakan sekumpulan kode untuk menjalankan tugas tertentu dan dapat digunakan berulang kali. Function dibuat menggunakan kata kunci function, dapat menerima data melalui parameter, serta mengembalikan hasil menggunakan return.
## Reference
W3Schools. (n.d.). _JavaScript function intro_. [W3schools.](https://www.w3schools.com/js/js_function_intro.asp)
