---
date: 2026-12-27T23:57:00+07:00
title: "JavaScript Syntax & Variables"
group: "JavaScript"
sorts: 177
terms: "programming"
owner: "Awan Oktakirana Sasi"
description: "A complete guide to using variables in JavaScript."
---

## General

Variabel dalam JavaScript adalah wadah (*containers*) atau label untuk menyimpan nilai data. Dalam JavaScript modern, variabel dideklarasikan menggunakan kata kunci `let` atau `const`, sementara cara lama menggunakan `var` atau deklarasi otomatis sudah tidak direkomendasikan.

## Attribute

Berikut adalah konsep penting mengenai variabel di JavaScript:

1. **JavaScript Identifiers**
   - Nama dapat berupa huruf pendek (`x`, `y`, `z`) atau deskriptif (`age`, `sum`, `carName`).
   - Dapat mengandung huruf, angka, garis bawah (`_`), dan tanda dolar (`$`).
   - Harus diawali huruf, `$`, atau `_` (angka tidak boleh menjadi karakter pertama agar mudah dibedakan dari angka).
   - Bersifat *case sensitive* dan tidak boleh memakai kata kunci cadangan.

2. **Underscore (`_`) dan Dollar Sign (`$`)**
   JavaScript memperlakukan `_` dan `$` sebagai huruf, sehingga valid digunakan dalam nama variabel. Programmer profesional sering mengawali nama dengan `_` untuk menandai variabel *"private"*, dan menggunakan `$` sebagai alias fungsi utama pada *library* JavaScript.

3. **Deklarasi Variabel (`let`, `const`, `var`, dan Otomatis)**
   - **Menggunakan `let`**: Setelah dideklarasikan tanpa nilai (`let carName;`), nilainya secara teknis adalah `undefined`. Nilai dapat diberikan kemudian dengan operator `=`, dan nilainya masih bisa diubah.
   - **Menggunakan `const`**: Selalu gunakan `const` jika nilai tidak boleh diubah (atau jika tipenya tidak boleh berubah seperti *Array* dan *Object*).
   - **Menggunakan `var`** *(Tidak Direkomendasikan)*: Digunakan pada kode JavaScript sebelum tahun 2015.
   - **Otomatis** *(Tidak Direkomendasikan)*: Variabel yang langsung dipakai tanpa deklarasi akan dibuat otomatis, namun praktik terbaik adalah selalu mendeklarasikan variabel di awal skrip.

4. **Kapan Menggunakan `var`, `let`, atau `const`?**
   1. Selalu deklarasikan variabel.
   2. Selalu gunakan `const` jika nilainya tidak boleh berubah.
   3. Selalu gunakan `const` jika tipenya tidak boleh berubah (*Arrays* dan *Objects*).
   4. Gunakan `let` hanya jika tidak bisa menggunakan `const`.
   5. Hindari penggunaan `var`.

5. **Tipe Data Dasar & Satu Pernyataan Banyak Variabel**
   - *Strings* (teks) ditulis di dalam tanda kutip, sedangkan *Numbers* (angka) ditulis tanpa tanda kutip. Jika angka diletakkan di dalam kutip, angka tersebut diperlakukan sebagai teks (*string*).
   - Beberapa variabel dapat dideklarasikan dalam satu pernyataan dengan pemisah koma `,`, baik dalam satu baris maupun beberapa baris.

6. **Operator Penugasan (`=`) dan Aritmatika**
   - Dalam JavaScript, tanda `=` adalah operator penugasan (*assignment*), bukan "sama dengan" (*equal to* ditulis `==`). Contoh: `x = x + 5` artinya menghitung nilai `x + 5` lalu menyimpannya kembali ke `x`.
   - Operator `+` pada *string* akan menggabungkan teks (*concatenation*). Jika sebuah angka diletakkan di dalam tanda kutip (misal `"5" + 2 + 3`), angka-angka berikutnya akan diperlakukan sebagai *string* dan digabungkan menjadi `"523"`.

## Example

Berikut adalah 5 contoh kode JavaScript yang mendemonstrasikan penggunaan variabel beserta output-nya:

### code snipet 1

Perbandingan deklarasi menggunakan `let` dan `const` (Mixed Example):

```javascript
const price1 = 5;
const price2 = 6;
let total = price1 + price2;

console.log(total);
```

**Output:**
```text
11
```

### code snipet 2

Penggunaan nama variabel dengan *underscore* (`_`) dan tanda dolar (`$`):

```javascript
let _lastName = "Johnson";
let _x = 2;
let $ = "Hello World";
let $myMoney = 5;

console.log(_lastName);
console.log($);
console.log(_x + $myMoney);
```

**Output:**
```text
Johnson
Hello World
7
```

### code snipet 3

Mendeklarasikan banyak variabel dalam satu pernyataan (*multiple lines*):

```javascript
let person = "John Doe",
    carName = "Volvo",
    price = 200;

console.log(person);
console.log(carName);
console.log(price);
```

**Output:**
```text
John Doe
Volvo
200
```

### code snipet 4

Penggunaan operator penugasan (`=`) untuk memperbarui nilai variabel:

```javascript
let x = 10;
x = x + 5;

console.log(x);
```

**Output:**
```text
15
```

### code snipet 5

Aritmatika dan penggabungan teks (*string concatenation*) dengan angka dalam tanda kutip:

```javascript
let angka = 5 + 2 + 3;
let nama = "John" + " " + "Doe";
let teksAngka = "5" + 2 + 3;

console.log(angka);
console.log(nama);
console.log(teksAngka);
```

**Output:**
```text
10
John Doe
523
```

## Security and Privacy

Menghindari deklarasi variabel otomatis dan kata kunci lama `var` membantu mencegah kebocoran variabel ke cakupan global (*global scope*), yang dapat memicu konflik nama atau modifikasi data secara tidak sengaja di bagian lain aplikasi.

## Technical Summary

JavaScript modern (sejak 2015) memperkenalkan `let` dan `const` untuk menggantikan `var`. Variabel yang dideklarasikan dengan `let` tanpa nilai awal akan bernilai `undefined`, sedangkan `const` menjamin referensi variabel tidak dapat diubah kembali. Saat menggunakan operator `+`, keberadaan *string* di awal operasi akan mengubah angka berikutnya menjadi *string* dan melakukan penggabungan teks (*concatenation*).

## Spesifications

| Kata Kunci | Era JavaScript | Nilai Dapat Diubah? | Rekomendasi |
| :--- | :--- | :--- | :--- |
| `const` | Modern (2015+) | Tidak | Selalu gunakan secara default |
| `let` | Modern (2015+) | Ya | Gunakan jika nilai harus berubah |
| `var` | Lama (pra-2015) | Ya | Hindari penggunaan |
| Otomatis | Lama | Ya | Tidak direkomendasikan |

## Compability

| Fitur | JavaScript Modern (ES2015+) | JavaScript Lama (Pra-2015) |
| :--- | :--- | :--- |
| `let` & `const` | Didukung penuh | Tidak didukung |
| `var` | Didukung (tidak direkomendasikan) | Standar utama |
| Underscore (`_`) & Dollar (`$`) | Valid sebagai *identifier* | Valid sebagai *identifier* |

## Reference

- W3Schools. (n.d.). *JavaScript Variables*. Retrieved December 27, 2026, from https://www.w3schools.com/js/js_variables.asp
