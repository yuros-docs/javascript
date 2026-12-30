---
date: 2026-12-29T09:00:00+07:00
title: "JS Syntax"
group: "JS"
sorts: 175
terms: "programming"
owner: 
- "Bella Safana Azzahra"
description: "An introduction to JavaScript syntax, including programming rules, values, variables, keywords, identifiers, operators, expressions, and naming conventions."
---

## General

JavaScript Syntax merupakan aturan dasar yang digunakan dalam penulisan kode JavaScript. Syntax menentukan bagaimana suatu program harus disusun agar dapat dibaca dan dijalankan oleh komputer dengan benar.

Dalam JavaScript, penulisan kode terdiri dari beberapa unsur, seperti nilai (values), variabel (variables), kata kunci (keywords), operator (operators), dan ekspresi (expressions). Setiap unsur memiliki aturan penulisan tersendiri.

### 1. Aturan Penulisan JavaScript

Syntax adalah sekumpulan aturan yang mengatur bagaimana kode program harus ditulis. Contohnya, untuk membuat variabel dan melakukan perhitungan:

```javascript
let x = 5;
let y = 6;
let z = x + y;
```

Kode tersebut membuat dua variabel, yaitu `x` dan `y`, kemudian menjumlahkan keduanya dan menyimpan hasilnya ke dalam variabel `z`.

### 2. Nilai dalam JavaScript

JavaScript memiliki dua jenis nilai utama, yaitu:

- **Literals:** Nilai tetap yang ditulis secara langsung dalam kode program.
- **Variables:** Tempat untuk menyimpan nilai yang dapat digunakan atau diubah selama program berjalan.

### 3. Literals JavaScript

Literals merupakan nilai yang sudah ditentukan secara langsung dalam kode.

Terdapat beberapa bentuk literals, antara lain:

- **Angka:** Dapat ditulis menggunakan bilangan bulat maupun desimal, misalnya `1001` dan `10.50`.
- **String:** Berupa teks yang ditulis menggunakan tanda petik satu (`' '`) atau tanda petik dua (`" "`).

Contoh:

```javascript
let age = 19;
let name = "Bella";
```

### 4. Keywords JavaScript

Keywords adalah kata-kata khusus yang memiliki fungsi tertentu dalam bahasa JavaScript. Kata kunci tidak dapat digunakan secara sembarangan sebagai nama variabel.

Contohnya:

- `let`: Digunakan untuk membuat variabel yang nilainya dapat diubah.
- `const`: Digunakan untuk membuat variabel yang tidak dapat diberi nilai baru setelah deklarasi.

Penulisan keywords bersifat case-sensitive. Artinya, huruf besar dan huruf kecil dianggap berbeda. Sebagai contoh, `let` merupakan kata kunci yang benar, sedangkan `LET` dan `Let` tidak dianggap sebagai kata kunci yang sama.

### 5. Variables JavaScript

Variabel merupakan tempat untuk menyimpan data dalam program. Setiap variabel harus memiliki nama yang berbeda agar mudah dikenali dan digunakan.

Contoh:

```javascript
let x;
x = 6;
```

Pada contoh tersebut, variabel `x` dibuat terlebih dahulu, kemudian diberikan nilai 6.

### 6. Identifiers JavaScript

Identifiers adalah nama yang diberikan kepada variabel untuk membedakan satu variabel dengan variabel lainnya.

Aturan penamaan identifiers meliputi:

- Harus diawali dengan huruf, garis bawah (`_`), atau tanda dolar (`$`).
- Setelah karakter pertama, nama dapat menggunakan angka.
- Tidak boleh menggunakan kata kunci yang sudah ditentukan JavaScript.
- Penulisannya membedakan huruf besar dan huruf kecil.

### 7. Operators JavaScript

Operator merupakan simbol yang digunakan untuk melakukan operasi terhadap nilai atau variabel.

Beberapa operator yang umum digunakan adalah:

- `=` untuk memberikan nilai kepada variabel.
- `+` untuk penjumlahan.
- `-` untuk pengurangan.
- `*` untuk perkalian.
- `/` untuk pembagian.

### 8. Expressions JavaScript

Expression atau ekspresi merupakan gabungan dari nilai, variabel, dan operator yang menghasilkan suatu nilai.

Contohnya:

```javascript
(5 + 6) * 10
```

Hasil dari ekspresi tersebut adalah 110 karena operasi penjumlahan dilakukan terlebih dahulu, kemudian dikalikan dengan 10.

Ekspresi juga dapat digunakan untuk menggabungkan teks atau string.

### 9. JavaScript Bersifat Case-Sensitive

JavaScript membedakan penggunaan huruf besar dan huruf kecil dalam penulisan nama variabel.

Contohnya:

```javascript
let lastName = "Doe";
let lastname = "Peterson";
```

Kedua variabel tersebut dianggap berbeda karena penulisan huruf `N` pada masing-masing nama tidak sama.

### 10. JavaScript dan Camel Case

Camel Case merupakan salah satu aturan penamaan yang digunakan untuk menggabungkan beberapa kata menjadi satu nama variabel.

Beberapa bentuk penamaan yang umum digunakan adalah:

- **Hyphens:** Menggunakan tanda hubung, contohnya `first-name`. Bentuk ini tidak diperbolehkan untuk identifier JavaScript karena tanda hubung digunakan sebagai operator pengurangan.
- **Underscore:** Menggunakan garis bawah, contohnya `first_name`.
- **Upper Camel Case (Pascal Case):** Setiap kata diawali huruf kapital, contohnya `FirstName`.
- **Lower Camel Case:** Kata pertama diawali huruf kecil, sedangkan kata berikutnya diawali huruf kapital, contohnya `firstName`.

Dalam pemrograman JavaScript, Lower Camel Case merupakan gaya penamaan yang umum digunakan.

## Attribute

Dalam JavaScript Syntax, terdapat beberapa elemen atau komponen penulisan yang berperan dalam membentuk kode program.

| Komponen | Fungsi |
|---|---|
| `let` | Membuat variabel yang nilainya dapat diubah. |
| `const` | Membuat variabel yang tidak dapat diberi nilai baru. |
| `var` | Mendeklarasikan variabel dengan aturan cakupan fungsi atau global. |
| `=` | Memberikan nilai kepada variabel. |
| `+` | Melakukan penjumlahan atau penggabungan string. |
| `-` | Melakukan operasi pengurangan. |
| `*` | Melakukan operasi perkalian. |
| `/` | Melakukan operasi pembagian. |
| `//` | Menandai komentar satu baris. |
| `" "` | Menandai nilai berupa string. |
| `' '` | Menandai nilai berupa string. |
| `_` | Dapat digunakan sebagai karakter pertama dalam identifier. |
| `$` | Dapat digunakan sebagai karakter pertama dalam identifier. |
| `;` | Digunakan untuk mengakhiri pernyataan JavaScript. |

Komponen-komponen tersebut digunakan untuk menyusun instruksi program agar dapat dipahami dan dijalankan oleh JavaScript.

## Example

Berikut lima contoh kode JavaScript yang menerapkan aturan syntax, lengkap dengan hasil dan penjelasannya.

### Code Snippet 1 – Penggunaan Variables dan Literals

**Kode:**

```javascript
let name = "Bella";
let age = 19;
let height = 160.5;

console.log(name);
console.log(age);
console.log(height);
```

**Output:**

```text
Bella
19
160.5
```

**Penjelasan:**

Contoh ini menunjukkan penggunaan variabel dan literals dalam JavaScript. Variabel `name` menyimpan data berupa teks atau string, sedangkan `age` dan `height` menyimpan data berupa angka. Perintah `console.log()` digunakan untuk menampilkan nilai variabel pada console.

### Code Snippet 2 – Penggunaan Keywords let dan const

**Kode:**

```javascript
let score = 80;
const subject = "JavaScript";

score = 95;

console.log(score);
console.log(subject);
```

**Output:**

```text
95
JavaScript
```

**Penjelasan:**

Contoh ini menggunakan dua keywords, yaitu `let` dan `const`. Variabel `score` dibuat menggunakan `let`, sehingga nilainya dapat diubah dari 80 menjadi 95. Sementara itu, variabel `subject` menggunakan `const`, sehingga tidak dapat diberikan nilai baru setelah dideklarasikan.

### Code Snippet 3 – Penggunaan Identifiers dan Camel Case

**Kode:**

```javascript
let firstName = "Bella";
let lastName = "Safana";
let studentAge = 19;

console.log(firstName);
console.log(lastName);
console.log(studentAge);
```

**Output:**

```text
Bella
Safana
19
```

**Penjelasan:**

Contoh ini menerapkan aturan penamaan identifier menggunakan Lower Camel Case. Nama variabel `firstName`, `lastName`, dan `studentAge` diawali huruf kecil, sedangkan huruf pertama pada kata berikutnya menggunakan huruf kapital. Penamaan tersebut membuat variabel lebih mudah dibaca.

### Code Snippet 4 – Penggunaan Operators dan Expressions

**Kode:**

```javascript
let x = 10;
let y = 5;

let addition = x + y;
let subtraction = x - y;
let multiplication = x * y;
let division = x / y;

console.log(addition);
console.log(subtraction);
console.log(multiplication);
console.log(division);
```

**Output:**

```text
15
5
50
2
```

**Penjelasan:**

Contoh ini menunjukkan penggunaan operator aritmatika dalam JavaScript. Variabel `x` dan `y` digunakan sebagai nilai dalam operasi penjumlahan, pengurangan, perkalian, dan pembagian. Setiap hasil operasi disimpan dalam variabel yang berbeda dan ditampilkan menggunakan `console.log()`.

### Code Snippet 5 – Penggunaan Case-Sensitive dan String Expressions

**Kode:**

```javascript
let firstName = "Bella";
let FirstName = "Safana";

let fullName = firstName + " " + FirstName;

console.log(firstName);
console.log(FirstName);
console.log(fullName);
```

**Output:**

```text
Bella
Safana
Bella Safana
```

**Penjelasan:**

Contoh ini memperlihatkan bahwa JavaScript membedakan huruf besar dan huruf kecil dalam nama variabel. Variabel `firstName` dan `FirstName` dianggap sebagai dua variabel yang berbeda. Selain itu, operator `+` digunakan untuk menggabungkan beberapa string menjadi satu teks yang utuh.

## Security and Privacy

JavaScript merupakan bahasa pemrograman yang dapat dijalankan pada browser maupun lingkungan tertentu di luar browser. Dalam penulisan kode JavaScript, keamanan dan privasi perlu diperhatikan agar data pengguna tidak mudah disalahgunakan.

Beberapa hal yang perlu diperhatikan dalam penggunaan JavaScript adalah:

1. **Validasi Data:** Memastikan data yang dimasukkan pengguna diperiksa sebelum diproses oleh program.
2. **Perlindungan Informasi:** Tidak menyimpan kata sandi, token, atau informasi rahasia secara langsung di dalam kode JavaScript yang dapat diakses pengguna.
3. **Penggunaan Input yang Aman:** Menghindari penggunaan data pengguna secara langsung tanpa pemeriksaan karena dapat menimbulkan risiko serangan seperti Cross-Site Scripting (XSS).
4. **Pengelolaan Variabel:** Menggunakan variabel sesuai kebutuhan dan menghindari penyimpanan informasi sensitif yang tidak diperlukan.
5. **Penggunaan HTTPS:** Memastikan pertukaran data antara browser dan server menggunakan koneksi yang aman.

Dengan menerapkan langkah-langkah tersebut, pengembang dapat mengurangi risiko keamanan ketika membuat aplikasi berbasis JavaScript.

## Technical Summary

JavaScript Syntax merupakan dasar penulisan program JavaScript yang mengatur susunan kode agar dapat dipahami dan dijalankan dengan benar.

Ringkasan teknis:

- **Nama Teknologi:** JavaScript Syntax.
- **Bahasa Pemrograman:** JavaScript.
- **Standar Bahasa:** ECMAScript.
- **Jenis Nilai:** Literals dan Variables.
- **Deklarasi Variabel:** `var`, `let`, dan `const`.
- **Operator:** Assignment dan Arithmetic Operators.
- **Identifiers:** Nama yang digunakan untuk variabel.
- **Expression:** Gabungan nilai, variabel, dan operator yang menghasilkan nilai.
- **Penamaan Variabel:** Mendukung beberapa gaya penamaan, termasuk Lower Camel Case.
- **Case Sensitivity:** Membedakan huruf besar dan huruf kecil.

## Specifications

Spesifikasi teknologi JavaScript Syntax dapat dijelaskan melalui komponen berikut:

| Komponen | Keterangan |
|---|---|
| Nama Teknologi | JavaScript |
| Jenis Teknologi | Bahasa pemrograman |
| Standar | ECMAScript |
| Ekstensi File | `.js` |
| Deklarasi Variabel | var, let, const |
| Tipe Nilai | Literals dan Variables |
| Jenis Operator | Assignment dan Arithmetic |
| Penulisan String | Petik satu atau petik dua |
| Penamaan Identifier | Huruf, underscore, atau dollar sign sebagai karakter awal |
| Sensitivitas Huruf | Case-sensitive |
| Lingkungan Eksekusi | Browser dan JavaScript Runtime |

## Compatibility

JavaScript Syntax dapat digunakan bersama berbagai teknologi yang mendukung pengembangan aplikasi web dan pemrograman JavaScript.

| Teknologi | Kompatibilitas | Keterangan |
|---|---|---|
| HTML | Kompatibel | JavaScript dapat dimasukkan ke dalam dokumen HTML untuk membuat halaman web interaktif. |
| CSS | Kompatibel | JavaScript dapat digunakan bersama CSS untuk mengubah tampilan halaman web. |
| Web Browser | Kompatibel | Browser modern mendukung JavaScript untuk menjalankan kode program. |
| Node.js | Kompatibel | JavaScript dapat dijalankan di luar browser melalui lingkungan Node.js. |
| JSON | Kompatibel | JavaScript dapat membaca dan mengolah data dalam format JSON. |
| TypeScript | Berkaitan | TypeScript merupakan bahasa berbasis JavaScript yang menambahkan sistem tipe. |
| ECMAScript | Sesuai Standar | JavaScript dikembangkan berdasarkan standar ECMAScript. |

## Reference

W3Schools. (n.d.). *JavaScript syntax*. https://www.w3schools.com/js/js_syntax.asp

Ecma International. (2025). *ECMAScript 2025 language specification*. https://tc39.es/ecma262/
