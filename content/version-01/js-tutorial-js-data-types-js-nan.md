---
date: 2026-12-30T06:00:00+07:00
title: "JS NaN"
group: "javascript"
sorts: 13
terms: "programming"
owner:
  - "Andini Aida Ramadhani"
description: "An explanation of the special NaN (Not a Number) value in JavaScript, causes of its occurrence, and how to validate it with isNaN() and Number.isNaN()."
---

## General

Dalam JavaScript, **`NaN`** merupakan singkatan dari **Not a Number** (Bukan Angka), yang merepresentasikan nilai numerik tidak sah ketika JavaScript gagal melakukan perhitungan angka. Meskipun bermakna bukan angka, tipe data dari `NaN` di JavaScript tetaplah `number`.

Berikut adalah contoh kode asli dari dokumentasi W3Schools mengenai kemunculan `NaN` dan pengecekan tipe datanya:

```javascript
let x = 0 / 0;
document.getElementById("demo").innerHTML = x;

let y = NaN;
document.getElementById("demo").innerHTML = typeof y;
```

## Attribute

Beberapa aturan perilaku `NaN` beserta contoh asli dari W3Schools meliputi:

1. **String Numerik vs Non-Numerik:** Operasi aritmatika pada teks berisi angka akan dikonversi otomatis, sedangkan teks huruf menghasilkan `NaN`:
   ```javascript
   let a = 100 / "10";     // Hasilnya 10
   let b = 100 / "Apple";  // Hasilnya NaN
   ```
2. **Fungsi Pengecekan `isNaN()` dan `Number.isNaN()`:** Digunakan untuk memeriksa apakah suatu nilai bukan angka:
   ```javascript
   let x = 100 / "Apple";
   isNaN(x); // Mengembalikan true
   ```
3. **Tidak Sama dengan Dirinya Sendiri & Efek Penularan:** `NaN == NaN` selalu bernilai `false`, dan setiap operasi matematika yang melibatkan `NaN` (seperti `NaN + 5`) akan tetap menghasilkan `NaN`.

## Example

Berikut adalah lima contoh perilaku dan pengecekan nilai `NaN` di JavaScript beserta hasil keluarannya:

### Code Snippet 1

```javascript
let hasil = 100 / "Jeruk";
console.log("Hasil:", hasil);
console.log("Tipe data NaN:", typeof hasil);
```

**Output:**
```text
Hasil: NaN
Tipe data NaN: number
```

### Code Snippet 2

```javascript
console.log("100 / '10' =", 100 / "10");
console.log("100 / 'ABC' =", 100 / "ABC");
```

**Output:**
```text
100 / '10' = 10
100 / 'ABC' = NaN
```

### Code Snippet 3

```javascript
let nilaiA = 100 / "Apel";
let nilaiB = 50;

console.log("Apakah nilaiA NaN?", isNaN(nilaiA));
console.log("Apakah nilaiB NaN?", isNaN(nilaiB));
```

**Output:**
```text
Apakah nilaiA NaN? true
Apakah nilaiB NaN? false
```

### Code Snippet 4

```javascript
console.log("isNaN('Halo'):", isNaN("Halo"));
console.log("Number.isNaN('Halo'):", Number.isNaN("Halo"));
console.log("Number.isNaN(0 / 0):", Number.isNaN(0 / 0));
```

**Output:**
```text
isNaN('Halo'): true
Number.isNaN('Halo'): false
Number.isNaN(0 / 0): true
```

### Code Snippet 5

```javascript
let x = NaN;
let y = 25;
let total = x + y;

console.log("Total:", total);
```

**Output:**
```text
Total: NaN
```

## Security and Privacy

Ketidakhati-hatian dalam memvalidasi `NaN` dapat menyebabkan **validation bypass** pada aplikasi web. Misalnya, kondisi `if (jumlah < 0)` akan bernilai `false` jika `jumlah` adalah `NaN`, sehingga input yang rusak bisa lolos ke perhitungan saldo atau basis data. Selalu validasi input numerik menggunakan `Number.isNaN()` atau `Number.isFinite()`.

## Technical Summary

Representasi `NaN` mengikuti standar **IEEE 754 Double-Precision Floating-Point (64-bit)**, di mana seluruh 11 bit eksponen bernilai `1` dan bagian mantissa bernilai selain nol. Standar IEEE 754 juga menetapkan bahwa semua operator perbandingan terhadap `NaN` harus dievaluasi menjadi `false`.

## Specifications

* **Standar Representasi:** IEEE 754 Double-Precision Floating-Point (64-bit)
* **Properti Global:** `NaN` dan `Number.NaN`
* **Metode Pengecekan:** `isNaN()` (ES1) dan `Number.isNaN()` (ES6 / ES2015)

## Compatibility

| Browser / Runtime | Dukungan `NaN` & `isNaN()` | Dukungan `Number.isNaN()` | Keterangan |
| :--- | :--- | :--- | :--- |
| **Google Chrome (19+)** | Didukung Penuh | Didukung Penuh | `Number.isNaN()` tersedia sejak Chrome 19. |
| **Mozilla Firefox (16+)** | Didukung Penuh | Didukung Penuh | Kompatibel penuh dengan standar ES6. |
| **Apple Safari (9+)** | Didukung Penuh | Didukung Penuh | Didukung penuh pada macOS dan iOS. |
| **Microsoft Edge (12+)** | Didukung Penuh | Didukung Penuh | Mendukung kedua metode pengecekan. |
| **Internet Explorer (11)** | Didukung Penuh | Tidak Didukung | IE 11 hanya mendukung fungsi global `isNaN()`. |

## Reference

- Ecma International. (2024). *Value Properties of the Global Object: NaN — ECMAScript 2024 Language Specification (ECMA-262)*. Ecma International. https://tc39.es
- Refsnes Data. (2024). *JavaScript NaN*. W3Schools. https://w3schools.com
