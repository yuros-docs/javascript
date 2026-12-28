---
date: 2026-12-29
title: "JavaScript String Methods"
group: "JavaScript"
sorts: 160
terms: "programming"
owner: "Lulu Nafhisa Lauda"
description: "Penjelasan mengenai metode String pada JavaScript untuk mengolah teks, mulai dari mengambil bagian teks, menggabungkan, menghapus spasi, hingga memecah dan mengulang string."
---

## General

**JavaScript String Methods** merupakan kumpulan metode bawaan (*built-in*) yang berfungsi untuk mengolah data berupa teks atau string. Metode ini dapat digunakan untuk memotong, menggabungkan, menghapus bagian tertentu, serta mengubah bentuk teks sesuai kebutuhan. Perlu diketahui bahwa metode String tidak mengubah data aslinya (*immutable*), tetapi menghasilkan string baru setelah metode dijalankan.

## Attribute

Ada beberapa karakteristik yang perlu diketahui saat menggunakan metode String dalam JavaScript:

1. **Immutable (Tidak Mengubah Data Asli)**

   Metode seperti `trim()`, `replace()`, dan `slice()` tidak mengubah isi string yang sudah ada. Hasil pengolahannya akan disimpan sebagai nilai string baru.

2. **Case-Sensitive (Membedakan Huruf Besar dan Kecil)**

   Beberapa metode String, terutama yang digunakan untuk mencari atau mengganti teks seperti `replace()`, membedakan penggunaan huruf kapital dan huruf kecil.

3. **Method Chaining (Menggabungkan Beberapa Metode)**

   Metode String dapat digunakan secara berurutan dalam satu baris kode karena setiap metode menghasilkan string baru. Contohnya adalah `text.trim().toUpperCase()`.

## Example

Berikut lima contoh penggunaan metode String pada JavaScript beserta hasil yang ditampilkan:

### Code Snippet 1

Metode `trim()` digunakan untuk menghilangkan spasi yang terdapat di bagian awal dan akhir teks.

```javascript
let note = "   Daydream Inc.   ";
console.log(note.trim());
```

**Output:**

```text
Daydream Inc.
```

### Code Snippet 2

Metode `slice(start, end)` dan `substring(start, end)` digunakan untuk mengambil bagian tertentu dari sebuah string berdasarkan posisi indeks.

```javascript
let file = "Hyunmoo Team 1";
console.log(file.slice(0, 7));
console.log(file.substring(8, 12));
```

**Output:**

```text
Hyunmoo
Team
```

### Code Snippet 3

Metode `concat()` berfungsi untuk menyatukan dua string atau lebih menjadi satu teks.

```javascript
let first = "Agent";
let second = "Grapes";
console.log(first.concat(" ", second));
```

**Output:**

```text
Agent Grapes
```

### Code Snippet 4

Metode `padStart()` dan `padEnd()` digunakan untuk menambahkan karakter tertentu pada bagian depan atau belakang string hingga mencapai panjang yang ditentukan.

```javascript
let code = "7";
console.log(code.padStart(3, "0"));
console.log(code.padEnd(3, "*"));
```

**Output:**

```text
007
7**
```

### Code Snippet 5

Metode `split()` dapat memisahkan sebuah string menjadi beberapa bagian dalam bentuk array berdasarkan karakter pemisah. Sementara itu, `repeat()` digunakan untuk mengulang teks sesuai jumlah yang ditentukan.

```javascript
let members = "Choi,Bronze,Grapes";
console.log(members.split(","));
let alert = "Run! ";
console.log(alert.repeat(3));
```

**Output:**

```text
[ 'Choi', 'Bronze', 'Grapes' ]
Run! Run! Run!
```

## Security and Privacy

Penggunaan metode String pada data yang berasal dari pengguna perlu dilakukan dengan hati-hati. Sebelum menggunakan metode seperti `split()` atau `replace()`, sebaiknya periksa terlebih dahulu panjang dan format data yang diterima. Selain itu, hasil pengolahan string sebaiknya tidak langsung dimasukkan ke dalam DOM menggunakan `innerHTML` karena dapat menimbulkan risiko serangan *Cross-Site Scripting* (XSS).

## Technical Summary

Dalam JavaScript, string yang bertipe primitif dapat menggunakan metode dari objek `String` karena sistem akan membungkusnya sementara menjadi objek saat metode dipanggil. Metode-metode tersebut tersedia melalui `String.prototype`. Selain itu, JavaScript menggunakan indeks yang dimulai dari angka `0`, sehingga karakter pertama dalam sebuah string berada pada indeks tersebut.

## Specifications

| Metode | Fungsi / Kegunaan |
| :--- | :--- |
| `trim()` | Menghilangkan spasi di bagian awal dan akhir teks. |
| `slice(start, end)` | Mengambil bagian string berdasarkan indeks awal dan akhir. |
| `substring(start, end)` | Mengambil bagian string berdasarkan indeks, tetapi tidak mendukung indeks negatif. |
| `concat(str1, ...)` | Menggabungkan beberapa string menjadi satu. |
| `padStart(len, char)` / `padEnd(len, char)` | Menambahkan karakter di awal atau akhir string hingga mencapai panjang tertentu. |
| `split(separator)` | Memisahkan string menjadi array berdasarkan karakter pemisah. |
| `repeat(count)` | Menghasilkan string baru dengan mengulang teks sesuai jumlah yang ditentukan. |

## Compatibility

| Metode | Chrome | Edge | Firefox | Safari | Node.js |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `trim()`, `slice()`, `substring()`, `concat()`, `split()` | Didukung | Didukung | Didukung | Didukung | Didukung |
| `repeat()` (ES6) | Didukung (41+) | Didukung (12+) | Didukung (24+) | Didukung (9+) | Didukung (4.0+) |
| `padStart()` / `padEnd()` (ES2017) | Didukung (57+) | Didukung (15+) | Didukung (48+) | Didukung (10+) | Didukung (8.0+) |

## Reference

- W3Schools. (n.d.). *JavaScript String Methods*. Retrieved December 29, 2026, from https://www.w3schools.com/js/js_string_methods.asp
- MDN Web Docs. (n.d.). *String*. Retrieved December 29, 2026, from https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String
