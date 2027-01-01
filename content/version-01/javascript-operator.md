---
date: 2026-12-28T00:01:00+07:00
title: "JavaScript Operators"
group: "JavaScript"
sorts: 124
terms: "programming"
owner: "Awan Oktakirana Sasi"
description: "A complete guide to operators in the JavaScript programming language, covering assignment, arithmetic, string concatenation, comparison, and logic operators."
---

## General

Di dalam JavaScript, **operator** digunakan untuk melakukan perhitungan matematis maupun logika. Beberapa operator dasar yang paling sering digunakan meliputi:
- **Assignment Operator (`=`)**: memberikan nilai ke suatu variabel.
- **Addition Operator (`+`)**: menjumlahkan nilai.
- **Multiplication Operator (`*`)**: mengalikan nilai.
- **Comparison Operator (`>`)**: membandingkan nilai.

## Attribute

Secara umum, operator di JavaScript terbagi ke dalam beberapa jenis utama:

1. **Arithmetic Operators (Operator Aritmatika)**
   Digunakan untuk melakukan operasi aritmatika pada angka:
   - `+` (Penjumlahan / *Addition*)
   - `-` (Pengurangan / *Subtraction*)
   - `*` (Perkalian / *Multiplication*)
   - `**` (Perpangkatan / *Exponentiation*)
   - `/` (Pembagian / *Division*)
   - `%` (Sisa bagi / *Modulus*)
   - `++` (Penambahan satu / *Increment*)
   - `--` (Pengurangan satu / *Decrement*)

2. **String Addition (Penggabungan Teks)**
   Operator `+` dan `+=` juga dapat digunakan untuk menggabungkan (*concatenate*) *string*. Ketika digunakan pada *string*, operator `+` disebut *concatenation operator*. Jika Anda menjumlahkan dua angka, hasilnya berupa angka (contoh: `5 + 5 = 10`). Namun, jika Anda menjumlahkan angka dengan *string*, hasilnya akan berupa *string* (contoh: `"5" + 5 = "55"` atau `"Hello" + 5 = "Hello5"`).

3. **Assignment Operators (Operator Penugasan)**
   Digunakan untuk menetapkan nilai ke dalam variabel JavaScript:
   - `=` (`x = y`)
   - `+=` (`x = x + y`)
   - `-=` (`x = x - y`)
   - `*=` (`x = x * y`)
   - `/=` (`x = x / y`)
   - `%=` (`x = x % y`)
   - `**=` (`x = x ** y`)

4. **Comparison Operators (Operator Perbandingan)**
   Digunakan untuk membandingkan dua nilai dan selalu mengembalikan nilai boolean (`true` atau `false`). Seluruh operator ini juga dapat digunakan pada *string*, yang dibandingkan secara alfabetis:
   - `==` (sama dengan / *equal to*)
   - `===` (sama nilai dan sama tipe / *equal value and equal type*)
   - `!=` (tidak sama dengan / *not equal*)
   - `!==` (tidak sama nilai atau tidak sama tipe)
   - `>` (lebih besar dari / *greater than*)
   - `<` (lebih kecil dari / *less than*)
   - `>=` (lebih besar atau sama dengan)
   - `<=` (lebih kecil atau sama dengan)

5. **Logical Operators (Operator Logika)**
   - `&&` (*logical and*)
   - `||` (*logical or*)
   - `!` (*logical not*)

## Example

Berikut adalah 5 contoh kode JavaScript yang mendemonstrasikan penggunaan berbagai jenis operator beserta output-nya:

### code snipet 1

Penggunaan *Assignment* (`=`, `+=`) dan perhitungan dasar:

```javascript
let x = 10;
x += 5;

console.log(x);
```

**Output:**
```text
15
```

### code snipet 2

Penggunaan operator aritmatika (`+`, `*`, `**`, `%`):

```javascript
let a = 3;
let x = (100 + 50) * a;
let pangkat = 2 ** 3;
let sisa = 10 % 3;

console.log(x);
console.log(pangkat);
console.log(sisa);
```

**Output:**
```text
450
8
1
```

### code snipet 3

Penggabungan *string* dengan `+` dan `+=`:

```javascript
let text1 = "John";
let text2 = "Doe";
let text3 = text1 + " " + text2;

let sapaan = "What a very ";
sapaan += "nice day";

console.log(text3);
console.log(sapaan);
```

**Output:**
```text
John Doe
What a very nice day
```

### code snipet 4

Menjumlahkan angka dan *string*:

```javascript
let x = 5 + 5;
let y = "5" + 5;
let z = "Hello" + 5;

console.log(x);
console.log(y);
console.log(z);
```

**Output:**
```text
10
55
Hello5
```

### code snipet 5

Penggunaan operator perbandingan pada angka dan *string*:

```javascript
let angka = 5;
let hasilAngka = angka > 8;

let teks1 = "A";
let teks2 = "B";
let hasilTeks = teks1 < teks2;

console.log(hasilAngka);
console.log(hasilTeks);
```

**Output:**
```text
false
true
```

## Security and Privacy

Dalam validasi data atau logika autentikasi, disarankan menggunakan operator perbandingan ketat (`===` dan `!==`) alih-alih `==` atau `!=`. Hal ini mencegah celah logika akibat konversi tipe otomatis (*type coercion*) saat membandingkan nilai dengan tipe data berbeda.

## Technical Summary

JavaScript menyediakan kategori operator yang lengkap mulai dari aritmatika, penugasan ringkas (*compound assignment*), perbandingan (numerik maupun alfabetis untuk *string*), hingga logika boolean. Perlu perhatian khusus pada operator `+` karena bersifat *overloaded*—melakukan penjumlahan untuk angka, namun melakukan konkatenasi (*concatenation*) apabila salah satu operannya adalah *string*.

## Spesifications

| Kategori | Operator | Contoh | Keterangan |
| :--- | :--- | :--- | :--- |
| Arithmetic | `+`, `-`, `*`, `/`, `%`, `**`, `++`, `--` | `(100 + 50) * a` | Operasi matematis pada angka |
| Assignment | `=`, `+=`, `-=`, `*=`, `/=`, `%=`, `**=` | `x += 5` | Menetapkan / memperbarui nilai |
| Comparison | `==`, `===`, `!=`, `!==`, `>`, `<`, `>=`, `<=` | `x > 8` | Mengembalikan `true` atau `false` |
| Logical | `&&`, `||`, `!` | `a && b` | Operasi logika boolean |

## Compability

| Operasi | Hasil | Tipe Data Hasil |
| :--- | :--- | :--- |
| `5 + 5` | `10` | `Number` |
| `"5" + 5` | `"55"` | `String` |
| `"Hello" + 5` | `"Hello5"` | `String` |
| `"A" < "B"` | `true` | `Boolean` |

## Reference

- W3Schools. (n.d.). *JavaScript Operators*. Retrieved December 28, 2026, from https://www.w3schools.com/js/js_operators.asp
