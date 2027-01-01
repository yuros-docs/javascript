---
date: 2026-12-29 03:55:00 +0700
title: "JS Arithmetic"
group: "JavaScript"
sorts: 120
terms: "programing"
owner: Ayu Kamila
description: "Getting to know JavaScript arithmetic operators for performing numerical calculations."
---

## General
JavaScript Arithmetic merupakan materi yang membahas penggunaan operator aritmatika untuk melakukan perhitungan pada angka, baik berupa nilai langsung (literal) maupun variabel. Operator aritmatika digunakan untuk melakukan operasi seperti penjumlahan, pengurangan, perkalian, pembagian, menghitung sisa pembagian, serta menambah atau mengurangi nilai angka.
Dalam JavaScript, terdapat delapan operator aritmatika utama, yaitu:
| Operator | Nama | Fungsi |
|---|---|---|
| + | Addition | Menjumlahkan dua angka. |
| - | Subtraction | Mengurangi angka. |
| * | Multiplication | Mengalikan dua angka. |
| ** | Exponentiation | Menghitung perpangkatan. |
| / | Division | Membagi angka. |
| % | Modulus | Menghasilkan sisa pembagian. |
| ++ | Increment | Menambah nilai angka sebanyak satu. |
| -- | Decrement | Mengurangi nilai angka sebanyak satu. |

 ### Arithmetic Operations
 Operasi aritmatika biasanya dilakukan menggunakan dua angka. Angka yang digunakan dapat berupa nilai langsung, variabel, maupun gabungan dari suatu ekspresi.
 Contoh:
 ```
 let x = 100 + 50;
 ```
 Pada contoh tersebut, JavaScript menjumlahkan angka 100 dan 50, kemudian menyimpan hasilnya ke dalam variabel x.

  ### Operators and Operands
Dalam operasi aritmatika, terdapat dua istilah penting, yaitu operator dan operand.
- Operand merupakan angka atau nilai yang digunakan dalam suatu operasi.
- Operator merupakan simbol yang menentukan operasi yang dilakukan terhadap operand.
Contohnya pada 100 + 50, angka 100 dan 50 merupakan operand, sedangkan simbol + merupakan operator.

## Attribute
- **Addition (+):** digunakan untuk menjumlahkan dua angka.
- **Subtraction (-):** digunakan untuk mengurangi suatu angka dengan angka lainnya.
- **Multiplication (*):** digunakan untuk mengalikan dua angka.
- **Exponentiation (**):** digunakan untuk menghitung perpangkatan.
- **Division (/)**: digunakan untuk membagi suatu angka dengan angka lainnya.
- **Modulus (%):** digunakan untuk memperoleh sisa hasil pembagian.
- **Increment (++):** digunakan untuk menambah nilai angka sebanyak satu.
- **Decrement (--):** digunakan untuk mengurangi nilai angka sebanyak satu.

## Example
###  code snipet 1: Penjumlahan (Addition)
```
let x = 5;
let y = 2;
let z = x + y;

console.log(z);
```
**Output:**
```
7
```
**Penjelasan:** Operator + digunakan untuk menjumlahkan nilai variabel x dan y. Hasil penjumlahannya adalah 7 dan disimpan ke dalam variabel z.

###  code snipet 2: Pengurangan (Subtraction)
```
let x = 5;
let y = 2;
let z = x - y;

console.log(z);
```
**Output:**
```
3
```
**Penjelasan:** Operator - digunakan untuk mengurangi nilai x dengan nilai y. Hasil pengurangannya adalah 3.

###  code snipet 3: Perkalian (Multiplication)
```
let x = 5;
let y = 2;
let z = x * y;

console.log(z);
```
**Output:**
```
10
```
**Penjelasan:** Operator * digunakan untuk mengalikan nilai x dan y. Hasil perkaliannya adalah 10.

###  code snipet 4: Pembagian (Division)
```
let x = 5;
let y = 2;
let z = x / y;

console.log(z);
```
**Output:**
```
2,5
```
**Penjelasan:** Operator / digunakan untuk membagi nilai x dengan y. Hasil pembagian 5 dengan 2 adalah 2,5.

###  code snipet 5: Sisa Pembagian (Modulus)
```
let x = 5;
let y = 2;
let z = x % y;

console.log(z);
```
**Output:**
```
1
```
**Penjelasan:** Operator % digunakan untuk mendapatkan sisa hasil pembagian. Ketika angka 5 dibagi 2, hasil sisanya adalah 1.

## Security and Privacy
Operator aritmatika digunakan untuk melakukan perhitungan angka dan tidak secara langsung mengatur keamanan maupun privasi data. Namun, ketika hasil perhitungan digunakan dalam aplikasi, pengembang tetap perlu memastikan bahwa nilai yang diproses sesuai dengan kebutuhan program.

## Technical Summary
JavaScript Arithmetic menyediakan operator untuk melakukan berbagai operasi matematika pada angka. Operasi tersebut dapat dilakukan menggunakan nilai langsung, variabel, maupun ekspresi.
Operator +, -, *, /, dan % digunakan untuk operasi hitung dasar. Sementara itu, operator ++ dan -- digunakan untuk mengubah nilai angka sebanyak satu, serta ** digunakan untuk menghitung perpangkatan.

## Spesifications
| Teknologi | keterangan |
|---|---|
| Bahasa Pemrograman | JavaScript |
| Materi | Arithmetic Operators |
| Jenis Operasi | Operasi aritmatika |
| Operand | Angka atau nilai yang dihitung |
| Operator | Simbol yang menentukan operasi |
| Penggunaan | Perhitungan menggunakan angka literal, variabel, dan ekspresi |

## Compability
| Operator | keterangan |
|---|---|
| + | JavaScript |
| - | JavaScript |
| * | JavaScript |
| ** | JavaScript (ES2016) |
| / | JavaScript |
| % | JavaScript |
| ++ | JavaScript |
| -- | JavaScript |

## Reference
- W3Schools. (n.d.). JavaScript arithmetic. https://www.w3schools.com/js/js_arithmetic.asp
