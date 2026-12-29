---
date: 2026-12-27 10:00:00 +0700
title: JavaScript Function Intro
group: JS Tutorial
sorts: 45
terms: Programming, javascript, functions, parameters, return
owner: Shofi Naqiyya Zahida
description: About function in JS, start from how to make function, using parameter, and also return.
---
## General
JavaScript Function adalah sekumpulan kode yang dibuat untuk menjalankan tugas tertentu. Function dapat digunakan berulang kali sehingga kita tidak perlu menulis kode yang sama terus-menerus.
## Attributes
### 1. Membuat Function
Function dibuat menggunakan kata kunci function, kemudian diikuti nama fungsi dan tanda kurung.

Contoh:
```javascript
function sapa() {
    console.log("Hello!");
}
```
Output:
```text
Hello!
```
### 2. Function dengan Parameter
Digunakan untuk memberikan data ke dalam function.

Contoh:
```javascript
function sapa(nama) {
    console.log("Halo " + nama);
}

sapa("Budi");
```
Output:
```text
Halo Budi
```
### 3. Function dengan Return
Digunakan untuk mengembalikan hasil dari sebuah function.

Contoh:
```javascript
function tambah(a, b) {
    return a + b;
}

console.log(tambah(5, 3));
```
Output:
```text
8
```
## Example
### Code snippet 1 - Tampilkan Nama
```javascript
function nama() {
    console.log("Andi");
}

nama();
```
Output:
```text
Andi
```
### Code snippet 2 - Tampilkan Sapaan
```javascript
function sapa() {
    console.log("hai martin!");
}

sapa();
```
Output:
```text
hai martin!
```
### Code snippet 3 - Function dengan Parameter
```javascript
function umur(usia) {
    console.log(usia);
}

umur(17);
```
Output:
```text
17
```
### Code snippet 4 - Function Penjumlahan
```javascript
function tambah() {
    console.log(5 + 3);
}

tambah();
```
Output:
```text
8
```
### Code snippet 5 - Function Pengurangan
```javascript
function kurang(a, b) {
    return a - b;
}

console.log(kurang(10, 4));
```
Output:
```text
6
```
## Security and Privacy
JavaScript Function tidak secara langsung menyediakan mekanisme keamanan atau perlindungan privasi. Namun, penggunaannya perlu memperhatikan beberapa hal:

- Input Validation: Data yang diterima melalui parameter perlu diperiksa sebelum diproses.
- Sensitive Data: Hindari menyimpan atau menampilkan informasi sensitif secara langsung melalui function.
- Code Execution: Hindari menjalankan kode dari input yang tidak tepercaya.
- Error Handling: Gunakan penanganan kesalahan agar masalah dalam function tidak mengganggu jalannya program.
## Technical Summary
JavaScript Function merupakan sekumpulan kode untuk menjalankan tugas tertentu dan dapat digunakan berulang kali. Function dibuat menggunakan kata kunci function, dapat menerima data melalui parameter, serta mengembalikan hasil menggunakan return.
## Specifications
- Programming Language: JavaScript.
- Function Declaration: Menggunakan kata kunci `function`.
- Function Name: Digunakan untuk mengidentifikasi dan memanggil function.
- Parameters: Digunakan untuk menerima data ketika function dipanggil.
- Arguments: Nilai yang diberikan kepada parameter ketika function dijalankan.
- Return Statement: Mengembalikan nilai dari function.
- Function Invocation: Function dijalankan melalui pemanggilan nama function.
- Standard: ECMAScript (ECMA-262).
## Compatibility
| Component | Compatibility |
|:---|:---|
| JavaScript | Mendukung deklarasi dan pemanggilan function. |
| ECMAScript | Mendefinisikan aturan dan perilaku function dalam JavaScript. |
| Google Chrome | Mendukung JavaScript Function. |
| Mozilla Firefox | Mendukung JavaScript Function. |
| Microsoft Edge | Mendukung JavaScript Function. |
| Safari | Mendukung JavaScript Function. |
| Node.js | Mendukung penggunaan function dalam lingkungan JavaScript. |
| Web Browser | Dapat menjalankan JavaScript Function melalui browser yang mendukung JavaScript. |
## Reference
W3Schools. (n.d.). _JavaScript function intro_. [W3schools.](https://www.w3schools.com/js/js_function_intro.asp)

Mozilla. (n.d.). _Functions_. [MDN Web Docs.](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Functions)

Ecma International. (n.d.). _ECMAScript language specification_. [ECMA.](https://tc39.es/ecma262/)
