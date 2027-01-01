---
date: 2026-12-25T16:00:00+07:00
title: "JavaScript Errors Silent"
group: "JavaScript"
sorts: 40
terms: "Programing"
owner: "Labib Agus Priambodo"
description: "Guide to understanding JavaScript silent errors, type coercion pitfalls, and best practices to prevent hidden bugs."
---

## General
JavaScript dapat gagal secara diam-diam (*silent failure*). **Silent error** adalah kesalahan yang tidak melempar exception dan tidak menghentikan eksekusi program, tetapi tetap menimbulkan bug logika atau perilaku tak terduga. Secara historis, versi awal JavaScript belum memiliki mekanisme `try...catch`.

Contoh umum silent error meliputi pembagian dengan nol (`1 / 0` menghasilkan `Infinity`), penulisan assignment alih-alih perbandingan (`if (x = true)`), operasi numerik yang menghasilkan `NaN` (seperti `parseInt("abc")`), dan akses properti objek yang tidak ada (menghasilkan `undefined`).

JavaScript bertipe lemah (*weakly typed*) sehingga melakukan **type coercion** otomatis. Operator `+` mengubah nilai menjadi string jika salah satu operand string (`"5" + 2` → `"52"`), sedangkan operator aritmetika lain (`-`, `*`, `/`, `%`, unary `+`) memaksa konversi ke angka (`"5" - 2` → `3`). Loose equality `==` juga melakukan coercion sebelum membandingkan (`5 == "5"` → `true`).

## Attribute
Atribut, operator, dan praktik yang terkait dengan silent errors di JavaScript:

- **`NaN` (Not-a-Number)**: Nilai hasil operasi numerik gagal; gunakan `Number.isNaN()` untuk memeriksa.
- **`undefined`**: Nilai bawaan untuk properti yang tidak ada atau variabel tanpa nilai.
- **`Infinity`**: Hasil pembagian angka bukan nol dengan `0`.
- **`=` (Assignment) vs `==` / `===` (Comparison)**: Kesalahan umum di dalam kondisi `if`.
- **Type Coercion**: Konversi implisit tipe data oleh operator `+`, `-`, `*`, `/`, `%`, dan `==`.
- **Strict Equality (`===`)**: Membandingkan nilai dan tipe tanpa coercion.
- **Konversi Eksplisit**: `Number()`, `String()`, `Boolean()`, `parseInt()`, `parseFloat()`.

## Example

###  code snipet 1

```javascript
let hasil = 10 / 0;
console.log("Hasil pembagian: " + hasil);
console.log("Program tetap berjalan.");
```

Output:

```text
Hasil pembagian: Infinity
Program tetap berjalan.
```

###  code snipet 2

```javascript
let status = "Nonaktif";
let aktif = false;

// SALAH: assignment (=), bukan perbandingan (==)
if (aktif = true) {
  status = "Aktif";
}

console.log("Status: " + status);
```

Output:

```text
Status: Aktif
```

###  code snipet 3

```javascript
let angka = parseInt("12abc");
console.log("Nilai: " + angka);
console.log("Apakah NaN? " + Number.isNaN(angka));
```

Output:

```text
Nilai: NaN
Apakah NaN? true
```

###  code snipet 4

```javascript
let pengguna = {};
let nama = pengguna.nama;

console.log("Nama: " + nama);
console.log("Tipe: " + typeof nama);
```

Output:

```text
Nama: undefined
Tipe: undefined
```

###  code snipet 5

```javascript
let hasilPlus = "10" + 5;
let hasilMinus = "10" - 5;

console.log("Plus: " + hasilPlus + " (tipe: " + typeof hasilPlus + ")");
console.log("Minus: " + hasilMinus + " (tipe: " + typeof hasilMinus + ")");
```

Output:

```text
Plus: 105 (tipe: string)
Minus: 5 (tipe: number)
```

## Security and Privacy
- **Validasi Input Ketat**: Coercion implisit dapat dimanfaatkan untuk melewati pengecekan keamanan; selalu gunakan `===` dan validasi tipe secara eksplisit.
- **Prototype Pollution**: Mengakses/menulis properti pada objek tanpa pengecekan `Object.hasOwn()` dapat membuka celah keamanan.
- **Kesalahan Logika Autentikasi**: Assignment tak sengaja di dalam `if` dapat menyebabkan bypass otorisasi.

## Technical Summary
- `NaN` tidak sama dengan dirinya sendiri (`NaN === NaN` bernilai `false`); gunakan `Number.isNaN()`.
- `1 / 0` menghasilkan `Infinity`; `0 / 0` menghasilkan `NaN`.
- `==` melakukan coercion; `===` membandingkan nilai dan tipe sekaligus.
- Selalu inisialisasi variabel dan periksa `null`/`undefined` sebelum mengakses properti bersarang (*optional chaining* `?.`).

## Spesifications
- **Spesifikasi**: ECMAScript Language Specification (Type Conversion & Equality Comparison).
- **Mode Ketat**: `"use strict"` membantu menangkap beberapa kesalahan (mis. assignment ke variabel tak terdeklarasi).
- **Tipe Primitif**: `undefined`, `null`, `boolean`, `number`, `bigint`, `string`, `symbol`.

## Compability

| Fitur / Praktik | Dukungan | Catatan |
|---|---|---|
| `===` (Strict Equality) | Semua versi JS | Standar ES1+. |
| `Number.isNaN()` | ES6+ | Berbeda dari global `isNaN()` yang melakukan coercion. |
| Optional Chaining (`?.`) | ES2020+ | Mencegah error akses properti `undefined`. |
| `"use strict"` | ES5+ | Membantu mendeteksi silent error tertentu. |
| TypeScript | Eksternal | Memberikan pengecekan tipe statis saat kompilasi. |

## Reference

- W3Schools. (n.d.). *JavaScript silent errors*. W3Schools. https://www.w3schools.com/js/js_errors_silent.asp
