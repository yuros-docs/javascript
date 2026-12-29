---
date: 2026-12-27 11:47:00 +0700
title: JavaScript Syntax - JavaScript Statements
group: JS Tutorial
sorts: 1
terms: Programming, javascript, statements, semicolon, code blocks
owner: Shofi Naqiyya Zahida
description: About JavaScript Statements, imperative sentences, semicolon, space, and code blocks in JavaScript.
---
## General
JavaScript Statements adalah perintah atau instruksi yang digunakan untuk menjalankan suatu program. Setiap perintah biasanya ditulis dalam satu baris dan dijalankan sesuai urutannya.
## Attributes
### 1. Contoh Statement Sederhana
JavaScript menggunakan variabel untuk menyimpan data dan perintah untuk menampilkan hasilnya.

Contoh:
```
let nama = "Andi";
let umur = 20;

console.log(nama);
console.log(umur);
```
Output:
```
text
Andi
20
```
### 2. JavaScript Menggunakan Banyak Statement
Satu program bisa terdiri dari beberapa perintah yang dijalankan secara berurutan.
```
let angka1 = 10;
let angka2 = 5;
let hasil = angka1 + angka2;

console.log(hasil);
```
Output:
```
15
```
### 3. Titik Koma (Semicolon)
Digunakan untuk mengakhiri sebuah perintah JavaScript. Namun, penggunaannya tidak selalu wajib karena JavaScript dapat mengenali akhir perintah secara otomatis dalam kondisi tertentu.

Contoh:
```
let nama = "Budi";
let kelas = "A";

console.log(nama);
console.log(kelas);
```
Output:
```
Budi
A
```
### 4. Spasi dalam JavaScript
Digunakan untuk membuat kode lebih rapi dan mudah dibaca. JavaScript biasanya mengabaikan spasi tambahan selama tidak mengubah penulisan kode.

Contoh:
```
let x = 10;
let y = 20;

console.log(x + y);
```
Output:
```
30
```
### 5. JavaScript Code Blocks
Kumpulan beberapa perintah yang ditulis di antara tanda kurung kurawal `{ }`. Biasanya digunakan dalam kondisi atau perulangan.

Contoh:
```
if (10 > 5) {
    console.log("Angka 10 lebih besar");
    console.log("Kondisi benar");
}
```
Output:
```
Angka 10 lebih besar
Kondisi benar
```
## Example
### Code snippet 1 - Menampilkan Nama
```
let nama = "edwards";
console.log("nama pacar aku: " + nama);
```
Output:
```
nama pacar aku: edwards
```
### Code snippet 2 - Menjumlahkan Dua Angka
```
let angka1 = 20;
let angka2 = 10;
let hasil = angka1 + angka2;

console.log("hasil: " + hasil);
```
Output:
```
hasil: 30
```
### Code snippet 3 - Menghitung Luas Persegi
```
let sisi = 6;
let luas = sisi * sisi;

console.log("luas persegi: " + luas);
```
Output:
```
luas persegi: 36
```
### Code snippet 4 - Menghitung Selisih Dua Angka
```
let a = 20;
let b = 8;

console.log(a - b);
```
Output:
```
12
```
### Code snippet 5 - Menampilkan Umur
```
let umur = 19;
console.log(umur);
```
Output:
```
19
```
## Security and Privacy
JavaScript Statements perlu ditulis dengan benar agar program berjalan sesuai tujuan.
## Technical Summary
JavaScript Statements merupakan instruksi yang dijalankan secara berurutan dalam sebuah program. Materi ini mencakup statement sederhana, penggunaan banyak statement, semicolon, spasi, dan code blocks.
## Spesifications
- Programming Language: JavaScript.
- Statements: Perintah yang digunakan untuk menjalankan instruksi dalam program.
- Variables: Menggunakan `let` untuk menyimpan data.
- Semicolon: Menggunakan tanda `;` untuk mengakhiri pernyataan.
- Whitespace: Spasi dan baris kosong untuk membuat kode lebih mudah dibaca.
- Code Blocks: Menggunakan `{ }` untuk mengelompokkan beberapa perintah.
- Output: Menggunakan `console.log()` untuk menampilkan hasil program.
## Compability
| Component | Compatibility |
|:---|:---|
| JavaScript | Mendukung penggunaan statements, variabel, semicolon, dan code blocks. |
| Google Chrome | Mendukung eksekusi JavaScript Statements. |
| Mozilla Firefox | Dapat menjalankan perintah JavaScript sesuai standar yang didukung. |
| Microsoft Edge | Mendukung penggunaan sintaks JavaScript dalam program. |
| Safari | Dapat menjalankan JavaScript Statements. |
| Node.js | Mendukung penggunaan JavaScript Statements di luar lingkungan browser. |
| Web Browser | Dapat menjalankan JavaScript melalui browser yang mendukung bahasa tersebut. |
## Reference
W3Schools. (n.d.). _JavaScript statements_. [W3schools.](https://www.w3schools.com/js/js_statements.asp)
