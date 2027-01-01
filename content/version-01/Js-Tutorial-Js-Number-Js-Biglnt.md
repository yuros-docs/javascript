---
date: 2026-12-29T07:35:00+07:00
title: "JavaScript BigInt"
group: "JS Numbers"
sorts: 105
terms: "programming"
owner: Safarah Nadia Shifa
description: "How to store and perform arithmetic on arbitrarily large integers in JavaScript using the BigInt primitive data type."
---

## General
Di JavaScript, tipe `Number` biasa disimpan dalam format floating-point 64-bit. Artinya, bilangan bulat hanya akurat hingga batas aman `Number.MAX_SAFE_INTEGER` (yakni `9007199254740991`). Jika kita mencoba menghitung angka yang lebih besar dari itu, hasil perhitungannya bisa meleset atau kehilangan presisi.

Untuk mengatasi keterbatasan tersebut, JavaScript menyediakan `BigInt`—tipe data khusus untuk merepresentasikan bilangan bulat dengan ukuran yang nyaris tidak terbatas selama memori komputer mencukupi.

## Attribute
- **Cara membuat**: Tambahkan huruf `n` di belakang angka (contoh: `12345678901234567890n`) atau panggil fungsi `BigInt("...")`.
- **Tipe data**: `typeof 10n` akan mengembalikan `"bigint"`.
- **Khusus bilangan bulat**: `BigInt` tidak mendukung angka desimal; hasil pembagian akan dibulatkan ke arah nol.
- **Tidak bisa dicampur langsung**: Operasi aritmatika langsung antara `BigInt` dan `Number` akan memicu `TypeError`.

## Example

### code snipet 1
Membuat `BigInt` dengan akhiran `n` dan fungsi `BigInt()`.
```javascript
let a = 123456789012345678901234567890n;
let b = BigInt("999999999999999999999999999999");
console.log(a);
console.log(b);
```

### code snipet 2
Operasi aritmatika dasar sesama `BigInt`.
```javascript
let x = 9007199254740991n;
let y = 100n;
console.log(x + y);
console.log(x * y);
```

### code snipet 3
Pembagian pada `BigInt` membuang sisa desimal.
```javascript
let hasil = 5n / 2n;
console.log(hasil); // 2n
```

### code snipet 4
Mengecek tipe data menggunakan `typeof`.
```javascript
let nilaiBesar = 42n;
console.log(typeof nilaiBesar); // "bigint"
```

### code snipet 5
Konversi aman sebelum mencampur `BigInt` dan `Number`.
```javascript
let big = 100n;
let num = 25;
let total = big + BigInt(num);
console.log(total); // 125n
```

## Security and Privacy
`BigInt` sangat berguna ketika menangani ID database 64-bit (seperti ID Twitter/Snowflake atau transaksi finansial) agar digit akhirnya tidak berubah akibat pembulatan `Number`. Namun, perhatikan bahwa `JSON.stringify()` secara bawaan tidak dapat langsung mengonversi `BigInt` menjadi string JSON tanpa *replacer*, sehingga berisiko menyebabkan crash pada API jika tidak ditangani.

## Technical Summary
`BigInt` merupakan tipe primitif ketujuh di JavaScript (diperkenalkan di ES2020). Perbandingan nilai longgar (`==`) antara `10n == 10` bernilai `true`, sedangkan perbandingan ketat (`===`) antara `10n === 10` bernilai `false` karena tipe datanya berbeda.

## Spesifications
- **Standar**: ECMAScript 2020 (ES2020)
- **Tipe**: Primitif (`"bigint"`)
- **Batas ukuran**: Dinamis, mengikuti kapasitas memori
- **Dukungan `Math.*`**: Method bawaan objek `Math` tidak menerima `BigInt`

## Compability

| Browser / Runtime | Status Dukungan | Versi Minimal |
| --- | --- | --- |
| Chrome | Didukung penuh | Chrome 67+ |
| Firefox | Didukung penuh | Firefox 68+ |
| Edge | Didukung penuh | Edge 79+ |
| Safari | Didukung penuh | Safari 14+ |
| Node.js | Didukung penuh | Node 10.4+ |

## Reference
- MDN Web Docs. (n.d.). *BigInt—JavaScript*. Retrieved December 28, 2026, from https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/BigInt
- W3Schools. (n.d.). *JavaScript BigInt*. Retrieved December 28, 2026, from https://www.w3schools.com/js/js_bigint.asp
