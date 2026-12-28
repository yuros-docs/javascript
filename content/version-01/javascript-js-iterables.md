---
date: 2026-12-25 13:00:00+07:00
title: "JavaScript Iterables"
group: "JavaScript"
sorts: 85
terms: "Programing"
owner: "Labib Agus Priambodo"
description: "Guide to JavaScript iterables, the for...of loop, iterator protocol, and custom Symbol.iterator implementations."
---

## General
**Iterable** adalah objek yang dapat diulang elemennya menggunakan perulangan `for...of`. JavaScript memiliki beberapa tipe bawaan yang bersifat iterable, yaitu **String, Array, TypedArray, Set, dan Map**. Hal ini karena objek prototipe mereka memiliki metode `Symbol.iterator`.

**Iterator protocol** mendefinisikan cara menghasilkan urutan nilai dari sebuah objek. Sebuah objek disebut *iterator* jika memiliki metode `next()` yang mengembalikan objek dengan dua properti: `value` (nilai berikutnya) dan `done` (bernilai `true` jika iterasi selesai).

Untuk membuat objek kustom dapat diiterasi oleh `for...of`, objek tersebut harus mengimplementasikan metode `[Symbol.iterator]()` yang mengembalikan sebuah objek iterator.

## Attribute
Atribut dan komponen penting dalam mekanisme iterable JavaScript:

- **`for...of`**: Sintaks perulangan yang membaca nilai dari objek iterable secara berurutan.
- **`Symbol.iterator`**: Kunci simbol bawaan yang menyimpan fungsi pengembali iterator.
- **`next()`**: Metode pada iterator yang mengembalikan `{ value, done }`.
- **`value`**: Properti berisi elemen saat ini (bisa `undefined` jika sudah selesai).
- **`done`**: Properti boolean penanda apakah iterasi telah berakhir.
- **String, Array, Set, Map**: Tipe data bawaan yang sudah mengimplementasikan `Symbol.iterator`.
- **Spread syntax (`...`) & destructuring**: Fitur lain yang memanfaatkan protokol iterable.

## Example

###  code snipet 1

```javascript
const kata = "KODING";
for (const huruf of kata) {
  console.log(huruf);
}
```

Output:

```text
K
O
D
I
N
G
```

###  code snipet 2

```javascript
const angka = [10, 20, 30];
let total = 0;
for (const n of angka) {
  total += n;
}
console.log(total);
```

Output:

```text
60
```

###  code snipet 3

```javascript
const unik = new Set([1, 2, 2, 3, 3]);
for (const nilai of unik) {
  console.log(nilai);
}
```

Output:

```text
1
2
3
```

###  code snipet 4

```javascript
const produk = new Map([
  ["Laptop", 7500000],
  ["Mouse", 150000]
]);

for (const [nama, harga] of produk) {
  console.log(`${nama}: ${harga}`);
}
```

Output:

```text
Laptop: 7500000
Mouse: 150000
```

###  code snipet 5

```javascript
const rentang = {
  [Symbol.iterator]() {
    let i = 1;
    return {
      next() {
        if (i <= 3) {
          return { value: i++, done: false };
        }
        return { value: undefined, done: true };
      }
    };
  }
};

for (const angka of rentang) {
  console.log(angka);
}
```

Output:

```text
1
2
3
```

## Security and Privacy
- **Object Injection / Prototype Pollution**: Jangan memodifikasi `Symbol.iterator` pada `Object.prototype` secara global karena dapat memengaruhi seluruh objek di aplikasi.
- **Infinite Iterator**: Custom iterator tanpa batas `done: true` dapat menyebabkan loop tak berujung dan menghabiskan CPU (potensi DoS).
- **Sanitasi Nilai**: Saat menampilkan hasil iterasi ke DOM, pastikan data di-escape untuk mencegah XSS.

## Technical Summary
- Protokol iterasi memisahkan objek *iterable* (memiliki `[Symbol.iterator]()`) dari objek *iterator* (memiliki `next()`).
- `for...of` memanggil `[Symbol.iterator]()` sekali di awal, lalu memanggil `.next()` berulang kali hingga `done` bernilai `true`.
- Iterator bersifat *one-time* (sekali pakai); untuk mengulang, panggil `[Symbol.iterator]()` lagi.
- String diiterasi per *code point* Unicode (bukan per byte).

## Spesifications
- **Spesifikasi**: ECMAScript 2015 (ES6) Iterator and Generator Protocols.
- **Tipe Iterable Bawaan**: `String`, `Array`, `TypedArray`, `Map`, `Set`, `arguments`, `NodeList`.
- **Simbol**: `Symbol.iterator` (well-known symbol).
- **Objek Iterator Wajib**: Mengembalikan `{ value: any, done: boolean }`.

## Compability

| Lingkungan / Fitur | Dukungan `for...of` & `Symbol.iterator` | Catatan |
|---|---|---|
| Browser Modern (Chrome, Firefox, Safari, Edge) | Didukung penuh | Standar ES6. |
| Internet Explorer 11 | Tidak didukung | Perlu transpiler/polyfill (core-js). |
| Node.js | Didukung penuh | Sejak versi 4+. |
| String / Array / Set / Map | Bawaan iterable | `Object` biasa tidak iterable secara default. |
| Spread `...` | Didukung pada semua iterable | `[...set]`, `[...map]`. |

## Reference

- W3Schools. (n.d.). *JavaScript iterables*. W3Schools. https://www.w3schools.com/js/js_iterables.asp
