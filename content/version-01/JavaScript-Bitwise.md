---
date: 2026-12-29T00:55:00+07:00
title: "JavaScript Bitwise"
group: "JavaScript"
sorts: 106
terms: "programming"
owner: "Lulu Nafhisa Lauda"
description: "Penjelasan mengenai operator Bitwise pada JavaScript, termasuk cara kerja manipulasi bilangan biner 32-bit dan contoh penggunaannya."
---

## General

**JavaScript Bitwise** adalah kumpulan operator yang digunakan untuk mengolah angka berdasarkan bit biner, yaitu `0` dan `1`. Saat operator ini digunakan, JavaScript terlebih dahulu mengubah angka menjadi bilangan bulat bertanda 32-bit (*32-bit signed integer*). Setelah operasi pada setiap bit selesai, hasilnya akan dikembalikan ke bentuk angka JavaScript.

## Attribute

Berikut beberapa hal penting yang perlu dipahami tentang operator Bitwise pada JavaScript:

1. **Konversi 32-Bit Signed Integer**

   Sebelum operasi dilakukan, nilai yang digunakan akan dikonversi sementara menjadi bilangan bulat 32-bit. Untuk bilangan negatif, JavaScript menggunakan representasi *two's complement*.

2. **Operator Bitwise Dasar**

   JavaScript memiliki beberapa operator Bitwise, yaitu `&` (AND), `|` (OR), `^` (XOR), `~` (NOT), `<<` (Left Shift), `>>` (Signed Right Shift), dan `>>>` (Zero-fill Right Shift).

3. **Perbedaan dengan Operator Logika**

   Operator Bitwise seperti `&` dan `|` bekerja dengan membandingkan bit satu per satu. Sementara itu, operator logika seperti `&&` dan `||` digunakan untuk mengevaluasi nilai kebenaran (*boolean*) secara keseluruhan.

## Example

Di bawah ini terdapat lima contoh penggunaan *Bitwise Operators* pada JavaScript beserta hasilnya:

### Code Snippet 1

Operator Bitwise AND (`&`) digunakan untuk membandingkan bit dari dua angka. Pada contoh ini, operator tersebut digunakan untuk memeriksa tingkat akses agen.

```javascript
let accessAgentGrapes = 5; // Biner: 0101
let requiredClearance = 1; // Biner: 0001
console.log(accessAgentGrapes & requiredClearance);
```

**Output:**

```text
1
```

### Code Snippet 2

Operator Bitwise OR (`|`) dapat digunakan untuk menggabungkan bit dari dua nilai izin misi Hyunmoo Team 1.

```javascript
let permissionChoi = 5;   // Biner: 0101
let permissionBronze = 2; // Biner: 0010
console.log(permissionChoi | permissionBronze);
```

**Output:**

```text
7
```

### Code Snippet 3

Operator Bitwise XOR (`^`) membandingkan dua bit. Hasilnya akan bernilai `1` jika kedua bit memiliki nilai yang berbeda. Contoh berikut menggunakannya untuk membandingkan dua kode keamanan Daydream Inc.

```javascript
let codeA = 5; // Biner: 0101
let codeB = 1; // Biner: 0001
console.log(codeA ^ codeB);
```

**Output:**

```text
4
```

### Code Snippet 4

Operator Bitwise NOT (`~`) berfungsi membalik nilai setiap bit. Bit yang bernilai `0` akan menjadi `1`, sedangkan bit `1` akan berubah menjadi `0`.

```javascript
let signalLevel = 5;
console.log(~signalLevel);
```

**Output:**

```text
-6
```

### Code Snippet 5

Operator pergeseran bit `<<` dan `>>` digunakan untuk menggeser posisi bit ke kiri atau ke kanan. Pada contoh ini, keduanya diterapkan untuk mengolah nilai tingkat bahaya anomali.

```javascript
let dangerLevel = 5; // Biner: 0101
console.log(dangerLevel << 1);
console.log(dangerLevel >> 1);
```

**Output:**

```text
10
2
```

## Security and Privacy

Jika operator Bitwise digunakan untuk mengatur izin akses (*permission flags*) atau *bitmask*, cara kerjanya perlu dijelaskan dan didokumentasikan dengan baik. Hal ini penting agar tidak terjadi kesalahan dalam pemberian hak akses. Selain itu, operasi sederhana seperti XOR tidak boleh dijadikan metode enkripsi untuk melindungi kata sandi atau data penting lainnya karena tidak aman secara kriptografis dan hasilnya mudah dibalik.

## Technical Summary

JavaScript menyimpan angka dalam format *64-bit floating-point* sesuai standar IEEE 754. Namun, ketika operator Bitwise digunakan, angka tersebut akan dikonversi menjadi bilangan bulat bertanda 32-bit dengan representasi *two's complement*. Setelah operasi selesai, hasilnya dikembalikan ke format angka JavaScript. Salah satu sifat operator NOT (`~`) adalah hasilnya selalu mengikuti rumus `-(x + 1)`.

## Specifications

| Operator | Nama | Fungsi / Perilaku |
| :--- | :--- | :--- |
| `&` | AND | Menghasilkan `1` apabila kedua bit bernilai `1`. |
| `\|` | OR | Menghasilkan `1` apabila setidaknya salah satu bit bernilai `1`. |
| `^` | XOR | Menghasilkan `1` apabila kedua bit memiliki nilai yang berbeda. |
| `~` | NOT | Membalik nilai setiap bit (`0` menjadi `1` dan `1` menjadi `0`). |
| `<<` | Zero-fill left shift | Menggeser bit ke kiri dan mengisi bagian kanan dengan `0`. |
| `>>` | Signed right shift | Menggeser bit ke kanan sambil mempertahankan bit tanda. |
| `>>>` | Zero-fill right shift | Menggeser bit ke kanan dan mengisi bagian kiri dengan `0`. |

## Compatibility

| Operator / Fitur | Chrome | Edge | Firefox | Safari | Node.js |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `&`, `\|`, `^`, `~`, `<<`, `>>`, `>>>` | Didukung | Didukung | Didukung | Didukung | Didukung |

## Reference

- W3Schools. (n.d.). *JavaScript Bitwise Operations*. Retrieved December 29, 2026, from https://www.w3schools.com/js/js_bitwise.asp
- MDN Web Docs. (n.d.). *Expressions and operators*. Retrieved December 29, 2026, from https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Expressions_and_operators#bitwise_operators
