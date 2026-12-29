---
date: 2026-12-27T09:00:00+07:00
title: "javascript math code callange"
group: "JavaScript"
sorts: 100
terms: "programing"
owner: Ghina Tsawab
description: "Short coding exercises on the JavaScript Math object, covering rounding, maximum values, random selection, security considerations, and compatibility."
---

## General

Dokumentasi ini berisi latihan singkat untuk menguji pemahaman tentang objek `Math` di JavaScript. `Math` adalah objek bawaan yang menyediakan konstanta dan fungsi matematika, dan dipakai langsung tanpa `new`.

Catatan: latihan di bawah merupakan latihan buatan sendiri, bukan soal atau jawaban resmi dari W3Schools.

## Attribute

| Atribut | Fungsi | Contoh | Hasil |
|---|---|---|---|
| `Math.round()` | Membulatkan ke bilangan bulat terdekat | `Math.round(2.6)` | `3` |
| `Math.ceil()` | Membulatkan ke atas | `Math.ceil(4.6)` | `5` |
| `Math.floor()` | Membulatkan ke bawah | `Math.floor(3.33)` | `3` |
| `Math.max()` | Mengambil nilai terbesar | `Math.max(1, 9)` | `9` |
| `Math.min()` | Mengambil nilai terkecil | `Math.min(1, 9)` | `1` |
| `Math.random()` | Angka acak dari 0 sampai kurang dari 1 | `Math.random()` | Acak |
| `Math.PI` | Konstanta pi | `Math.PI` | `3.141592653589793` |

## Example

Berikut lima latihan penggunaan objek `Math`.

###  code snipet 1

**`Math.round()`: berat apel**

```javascript
let berat = 2.6;
console.log(Math.round(berat));
```

Output:

```
3
```

###  code snipet 2

**`Math.ceil()`: jumlah kantong jeruk (isi 5 per kantong)**

```javascript
let jeruk = 23;
console.log(Math.ceil(jeruk / 5));
```

Output:

```
5
```

###  code snipet 3

**`Math.floor()`: jumlah mangga yang bisa dibeli**

```javascript
let uang = 20000;
console.log(Math.floor(uang / 6000));
```

Output:

```
3
```

###  code snipet 4

**`Math.max()`: harga termahal**

```javascript
console.log(Math.max(8000, 5000, 12000));
```

Output:

```
12000
```

###  code snipet 5

**`Math.random()`: memilih buah acak**

```javascript
let buah = ["Apel", "Jeruk", "Kiwi"];
console.log(buah[Math.floor(Math.random() * buah.length)]);
```

Contoh output (dapat berbeda setiap dijalankan):

```
Kiwi
```

## Security and Privacy

- **Bukan acak yang aman.** `Math.random()` tidak boleh dipakai untuk kata sandi, token, atau kode OTP. Gunakan `crypto.getRandomValues()`.
- **Validasi input.** Input yang bukan angka dapat menghasilkan `NaN`. Periksa dengan `Number.isFinite()`.
- **Perhitungan uang.** Pemeriksaan harga dan total harus diulang di server karena nilai di browser dapat diubah pengguna.
- **Ketelitian angka.** Angka JavaScript memakai *floating point*, sehingga `0.1 + 0.2` tidak tepat sama dengan `0.3`.

## Technical Summary

- Semua properti dan metode `Math` bersifat statis.
- `Math` bekerja dengan tipe `Number`, tidak dengan `BigInt`.
- `Math.round()` membulatkan nilai setengah ke arah positif, misalnya `Math.round(-2.5)` menghasilkan `-2`.
- Bilangan bulat acak dari 0 sampai `n - 1` diperoleh dengan `Math.floor(Math.random() * n)`.
- `Math.max()` tanpa argumen menghasilkan `-Infinity`.

## Spesifications

| Item | Keterangan |
|---|---|
| Bahasa | JavaScript (ECMAScript) |
| Standar | ECMA-262, ECMAScript 2026 (edisi ke-17) |
| Jenis fitur | Objek bawaan (*built-in object*) |
| Tipe data | `Number` |
| Ekstensi file | `.js`, `.mjs` |

## Compability

| Teknologi | Dukungan | Catatan |
|---|---|---|
| Browser modern (Chrome, Edge, Firefox, Safari) | Ya | Metode pada dokumen ini didukung penuh |
| Node.js | Ya | Untuk sisi server |
| Deno dan Bun | Ya | Untuk sisi server |
| TypeScript | Ya | Sintaks sama, dengan pemeriksaan tipe |
| `BigInt` | Tidak | Metode `Math` menghasilkan `TypeError` |

## Reference

- Ecma International. (2026). *ECMAScript 2026 language specification* (ECMA-262, 17th ed.). https://tc39.es/ecma262
- Mozilla. (n.d.). *Math.random()*. MDN Web Docs. https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/random
