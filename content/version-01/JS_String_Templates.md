---
date: 2026-12-29T09:00:00+07:00
title: "JS String Templates"
group: "JS"
sorts: 163
terms: "programming"
owner: 
- "Bella Safana Azzahra"
description: "An introduction to JavaScript String Templates, including backticks syntax, string interpolation, multiline strings, expression substitution, and HTML templates."
---

## General

JavaScript String Templates merupakan fitur dalam JavaScript yang digunakan untuk membuat dan mengolah teks atau string dengan cara yang lebih praktis. Fitur ini juga dikenal dengan nama **Template Strings** atau **Template Literals**. Ketiga istilah tersebut memiliki arti yang sama.

String Templates diperkenalkan dalam ECMAScript 6 (ES6). Berbeda dengan penulisan string biasa yang menggunakan tanda petik satu (`' '`) atau petik dua (`" "`), String Templates menggunakan tanda backtick (`` ` ``) untuk mengapit teks.

Fitur ini memiliki beberapa kegunaan, antara lain:

### 1. Backticks Syntax

Template Strings menggunakan tanda backtick untuk menentukan sebuah teks. Penggunaan backtick menjadi ciri utama dalam penulisan String Templates.

Contoh:

```javascript
let text = `Hello World!`;
```

Kode tersebut membuat variabel `text` yang berisi tulisan "Hello World!".

### 2. Quotes Inside Strings

String Templates memungkinkan penggunaan tanda petik satu maupun petik dua secara langsung di dalam teks tanpa harus menggunakan karakter tambahan untuk menghindari kesalahan penulisan.

Contoh:

```javascript
let text = `He's often called "Johnny"`;
```

Pada contoh tersebut, tanda petik satu dan dua dapat digunakan secara bersamaan di dalam string.

### 3. Multiline Strings

Template Strings memungkinkan penulisan teks dalam beberapa baris. Dengan demikian, pengembang tidak perlu menggunakan karakter khusus untuk memisahkan setiap baris seperti pada string biasa.

Contoh:

```javascript
let text = `The quick
brown fox
jumps over
the lazy dog`;
```

Hasilnya, teks akan ditampilkan dalam beberapa baris sesuai dengan susunan penulisannya.

### 4. Interpolation

Interpolation merupakan fitur yang memungkinkan variabel dimasukkan secara langsung ke dalam sebuah string. Penulisannya menggunakan tanda `${...}` di dalam backtick.

Contoh:

```javascript
let firstName = "John";
let lastName = "Doe";

let text = `Welcome ${firstName}, ${lastName}!`;
```

Hasilnya adalah "Welcome John, Doe!".

Dengan interpolation, pengembang tidak perlu menggabungkan variabel dan teks menggunakan operator `+` secara berulang.

### 5. Expression Substitution

Selain variabel, String Templates juga dapat digunakan untuk memasukkan ekspresi JavaScript ke dalam string. Ekspresi tersebut ditulis menggunakan `${...}`.

Contoh:

```javascript
let price = 10;
let VAT = 0.25;

let total = `Total: ${(price * (1 + VAT)).toFixed(2)}`;
```

Kode tersebut menghitung harga setelah ditambahkan pajak sebesar 25%. Hasil perhitungan ditampilkan dengan dua angka di belakang koma.

### 6. HTML Templates

Template Strings juga dapat digunakan untuk membuat struktur HTML melalui JavaScript. Pengembang dapat memasukkan variabel ke dalam elemen HTML dan menyusun beberapa bagian teks menjadi satu struktur.

Contohnya, membuat daftar HTML menggunakan array dan perulangan `for...of`. Setiap nilai dalam array dapat dimasukkan ke dalam elemen `<li>` menggunakan interpolation.

Fitur ini mempermudah pembuatan konten HTML secara dinamis.

## Attribute

JavaScript String Templates memiliki beberapa komponen dan simbol yang digunakan dalam proses pembentukan string.

| Komponen | Fungsi |
|---|---|
| Backticks (`` ` ``) | Mengapit teks dalam Template Strings. |
| `${...}` | Memasukkan variabel atau ekspresi JavaScript ke dalam string. |
| `let` | Mendeklarasikan variabel yang nilainya dapat diubah. |
| `const` | Mendeklarasikan variabel yang tidak dapat diberi nilai baru. |
| `+` | Menggabungkan string atau melakukan operasi penjumlahan. |
| `toFixed()` | Mengatur jumlah angka di belakang koma pada hasil angka. |
| Array | Menyimpan beberapa nilai yang dapat digunakan dalam pembuatan template. |
| `for...of` | Melakukan perulangan untuk mengambil setiap nilai dari sebuah objek iterable, seperti array. |
| HTML Tags | Membentuk elemen HTML yang dapat disusun menggunakan Template Strings. |

Komponen paling penting dalam String Templates adalah tanda backtick dan interpolation. Keduanya memungkinkan penulisan teks, variabel, serta ekspresi dalam satu string dengan lebih sederhana.

## Example

Berikut lima contoh penerapan JavaScript String Templates beserta kode, output, dan penjelasannya.

### Code Snippet 1 – Penggunaan Backticks

**Kode:**

```javascript
let name = `Bella`;
let message = `Hello, ${name}!`;

console.log(message);
```

**Output:**

```text
Hello, Bella!
```

**Penjelasan:**

Contoh ini menggunakan backtick untuk membuat string. Variabel `name` menyimpan teks Bella, kemudian nilainya dimasukkan ke dalam variabel `message` menggunakan interpolation `${name}`. Hasilnya ditampilkan melalui `console.log()`.

### Code Snippet 2 – Penggunaan Quotes Inside Strings

**Kode:**

```javascript
let text = `My favorite song is "Spring Day"`;
let message = `She's listening to music`;

console.log(text);
console.log(message);
```

**Output:**

```text
My favorite song is "Spring Day"
She's listening to music
```

**Penjelasan:**

Contoh ini memperlihatkan bahwa String Templates dapat menggunakan tanda petik satu dan petik dua di dalam teks. Penggunaan backtick membuat kedua jenis tanda petik tersebut dapat ditulis secara langsung tanpa perlu mengubah struktur string.

### Code Snippet 3 – Membuat Multiline Strings

**Kode:**

```javascript
let introduction = `Hello!
My name is Bella.
I am a Library Science student.
Nice to meet you!`;

console.log(introduction);
```

**Output:**

```text
Hello!
My name is Bella.
I am a Library Science student.
Nice to meet you!
```

**Penjelasan:**

Contoh ini menggunakan Template Strings untuk membuat teks dalam beberapa baris. Setiap baris ditulis langsung di dalam backtick sehingga susunan teks tetap mengikuti format penulisan kode.

### Code Snippet 4 – Menggunakan String Interpolation

**Kode:**

```javascript
let firstName = "Bella";
let lastName = "Safana Azzahara";
let major = "Library Science";

let introduction = `My name is ${firstName} ${lastName} and I study ${major}.`;

console.log(introduction);
```

**Output:**

```text
My name is Bella Safana Azzahara and I study Library Science.
```

**Penjelasan:**

Contoh ini menggunakan interpolation untuk memasukkan beberapa variabel ke dalam satu string. Variabel `firstName`, `lastName`, dan `major` dimasukkan menggunakan `${...}` sehingga menghasilkan kalimat lengkap tanpa perlu menggabungkan setiap bagian menggunakan operator `+`.

### Code Snippet 5 – Expression Substitution dan Perhitungan

**Kode:**

```javascript
let price = 50000;
let quantity = 2;
let discount = 0.10;

let total = `Total payment: Rp ${(price * quantity * (1 - discount)).toLocaleString("id-ID")}`;

console.log(total);
```

**Output:**

```text
Total payment: Rp 90.000
```

**Penjelasan:**

Contoh ini menunjukkan penggunaan ekspresi matematika di dalam String Templates. Variabel `price` menyimpan harga barang, `quantity` menyimpan jumlah barang, dan `discount` menyimpan persentase diskon.

Perhitungan dilakukan langsung di dalam interpolation. Hasilnya kemudian diformat menggunakan `toLocaleString("id-ID")` agar angka mengikuti format penulisan Indonesia.

## Security and Privacy

Penggunaan JavaScript String Templates perlu memperhatikan keamanan, terutama ketika data yang dimasukkan ke dalam string berasal dari pengguna atau sumber eksternal.

Beberapa hal yang perlu diperhatikan adalah:

1. **Validasi Input:** Data yang dimasukkan pengguna perlu diperiksa sebelum digunakan dalam proses pembuatan string.
2. **Mencegah Cross-Site Scripting (XSS):** Hindari memasukkan data pengguna yang belum divalidasi ke dalam HTML secara langsung karena dapat menimbulkan risiko penyisipan kode berbahaya.
3. **Penggunaan Data yang Aman:** Informasi pribadi seperti kata sandi dan token autentikasi tidak boleh dimasukkan ke dalam string yang dapat diakses secara umum.
4. **Pengolahan HTML:** Template Strings yang menghasilkan HTML harus diproses dengan hati-hati agar data tidak dianggap sebagai kode HTML atau JavaScript yang berbahaya.
5. **Perlindungan Informasi:** Jangan menampilkan informasi sensitif kepada pengguna yang tidak memiliki izin untuk mengaksesnya.

String Templates hanya berfungsi untuk membentuk string dan tidak secara otomatis menjamin keamanan data. Oleh karena itu, pengembang tetap perlu menerapkan validasi dan pengamanan tambahan.

## Technical Summary

JavaScript String Templates merupakan fitur ES6 yang digunakan untuk membentuk string dengan sintaks backtick. Fitur ini mempermudah penyisipan variabel, ekspresi, dan pembuatan teks dalam beberapa baris.

Ringkasan teknis:

- **Nama Teknologi:** JavaScript String Templates.
- **Nama Lain:** Template Strings dan Template Literals.
- **Standar:** ECMAScript 6 (ES6).
- **Jenis Data:** String.
- **Simbol Utama:** Backtick (`` ` ``).
- **Interpolation:** `${...}`.
- **Multiline:** Mendukung penulisan string dalam beberapa baris.
- **Expression Substitution:** Mendukung penggunaan ekspresi JavaScript di dalam string.
- **HTML Templates:** Dapat digunakan untuk menyusun elemen HTML secara dinamis.
- **Format Angka:** Dapat dikombinasikan dengan metode seperti `toFixed()` dan `toLocaleString()`.

## Specifications

Spesifikasi teknologi JavaScript String Templates dapat dijelaskan melalui komponen berikut:

| Komponen | Keterangan |
|---|---|
| Nama Fitur | JavaScript String Templates |
| Bahasa Pemrograman | JavaScript |
| Standar | ECMAScript 2015 (ES6) |
| Jenis | Fitur pengolahan string |
| Ekstensi File | `.js` |
| Penanda String | Backtick |
| Sintaks Interpolation | `${...}` |
| Dukungan Multiline | Ya |
| Dukungan Variabel | Ya |
| Dukungan Ekspresi | Ya |
| Penggunaan HTML | Dapat membentuk template HTML |
| Lingkungan Eksekusi | Browser dan JavaScript Runtime |

## Compatibility

JavaScript String Templates merupakan fitur ES6 yang didukung oleh browser modern. Fitur ini dapat digunakan bersama berbagai teknologi pengembangan web.

| Teknologi / Browser | Kompatibilitas | Keterangan |
|---|---|---|
| JavaScript ES6 | Kompatibel | String Templates diperkenalkan sebagai bagian dari ES6. |
| HTML | Kompatibel | Dapat digunakan untuk menyusun struktur HTML dalam bentuk string. |
| CSS | Kompatibel | String Templates dapat digunakan untuk membentuk teks atau nilai CSS secara dinamis. |
| Node.js | Kompatibel | Dapat dijalankan dalam lingkungan JavaScript Node.js yang mendukung ES6. |
| Chrome | Versi 51 ke atas | Mendukung Template Strings. |
| Microsoft Edge | Versi 15 ke atas | Mendukung Template Strings. |
| Firefox | Versi 54 ke atas | Mendukung Template Strings. |
| Safari | Versi 10 ke atas | Mendukung Template Strings. |
| Opera | Versi 38 ke atas | Mendukung Template Strings. |

Dukungan browser tersebut merupakan versi yang dicantumkan oleh W3Schools. Browser modern saat ini pada umumnya sudah mendukung fitur Template Strings.

## Reference

W3Schools. (n.d.). *JavaScript string templates*. https://www.w3schools.com/js/js_string_templates.asp

Ecma International. (2015). *ECMAScript 2015 language specification*. https://262.ecma-international.org/6.0/
