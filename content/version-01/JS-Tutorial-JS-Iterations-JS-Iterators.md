---
date: 2026-12-28T09:00:00+07:00
title: "JS Iterators"
group: "javascript"
sorts: 86
terms: "programing"
owner: Andini Aida Ramadhani
description: "An explanation of the JavaScript iterator protocol, how the next() method works, and iterating over iterable objects using for..of loops."
---

## General

Dalam JavaScript, **Iterator** merupakan sebuah objek yang menyediakan standar cara untuk mengakses elemen-elemen dalam suatu koleksi data satu per satu secara berurutan. Objek yang dapat ditelusuri menggunakan perulangan `for..of` disebut **Iterable** (seperti `String`, `Array`, `TypedArray`, `Set`, dan `Map`), karena prototipe objek tersebut telah mengimplementasikan metode `Symbol.iterator`.

Berikut adalah sintaks dasar perulangan `for..of` pada objek iterable dari dokumentasi W3Schools:

```javascript
for (variable of iterable) {
  // code block to be executed
}
```

## Attribute

Protokol iterasi di JavaScript terdiri dari beberapa elemen kunci berikut:

1. **Metode `next()`:** Setiap objek iterator wajib memiliki metode `next()` yang mengembalikan objek hasil iterasi tanpa menerima parameter.
2. **Properti `value`:** Menyimpan nilai elemen berikutnya dalam urutan iterasi.
3. **Properti `done`:** Bernilai boolean `false` apabila masih ada elemen tersisa untuk diiterasi, dan berubah menjadi `true` ketika seluruh urutan data telah selesai.
4. **`Symbol.iterator`:** Metode khusus yang harus dimiliki oleh objek *iterable* untuk mengembalikan objek iterator setiap kali perulangan dimulai.

## Example

Berikut adalah lima contoh penerapan iterator dan iterable di JavaScript beserta hasil keluarannya:

### code snipet 1

```javascript
const huruf = ["A", "B", "C"];
const iterator = huruf[Symbol.iterator]();

console.log(iterator.next());
console.log(iterator.next());
console.log(iterator.next());
console.log(iterator.next());
```

**Output:**
```text
{ value: 'A', done: false }
{ value: 'B', done: false }
{ value: 'C', done: false }
{ value: undefined, done: true }
```

### code snipet 2

```javascript
function buatPenghitung() {
  let n = 0;
  return {
    next: function() {
      n += 10;
      if (n <= 30) {
        return { value: n, done: false };
      }
      return { value: undefined, done: true };
    }
  };
}

const hitung = buatPenghitung();
console.log(hitung.next().value);
console.log(hitung.next().value);
console.log(hitung.next().done);
```

**Output:**
```text
10
20
false
```

### code snipet 3

```javascript
const rentangAngka = {
  [Symbol.iterator]() {
    let angka = 1;
    return {
      next() {
        return angka <= 3
          ? { value: angka++, done: false }
          : { done: true };
      }
    };
  }
};

for (const x of rentangAngka) {
  console.log(x);
}
```

**Output:**
```text
1
2
3
```

### code snipet 4

```javascript
const kata = "JS";
const iterKata = kata[Symbol.iterator]();

console.log(iterKata.next().value);
console.log(iterKata.next().value);
console.log(iterKata.next().done);
```

**Output:**
```text
J
S
true
```

### code snipet 5

```javascript
const warna = new Set(["Merah", "Biru"]);
const iterWarna = warna.values();

console.log(iterWarna.next().value);
console.log(iterWarna.next().value);
```

**Output:**
```text
Merah
Biru
```

## Security and Privacy

Saat membuat iterator kustom, pengembang wajib memastikan kondisi penghentian (`done: true`) pasti tercapai guna mencegah **Infinite Iteration (Iterasi Tak Terbatas)**. Jika iterator tak terbatas dijalankan dalam perulangan `for..of` atau operator spread `[...]`, proses akan membekukan *main thread* peramban dan menghabiskan memori. Hindari pula memodifikasi struktur koleksi saat iterasi berlangsung agar tidak terjadi perilaku tak terduga.

## Technical Summary

Protokol iterasi diperkenalkan pada **ECMAScript 2015 (ES6)** sebagai antarmuka seragam antara sumber data dan konsumen data. Saat sintaks `for..of` atau destrukturisasi dijalankan, mesin JavaScript memanggil `[Symbol.iterator]()` pada objek target untuk memperoleh iterator, lalu memanggil `.next()` berulang kali secara malas (*lazy evaluation*) hingga `done` bernilai `true`.

## Spesifications

* **Standar Bahasa:** ECMAScript 2015 (ES6) / ECMA-262
* **Simbol Kunci:** `Symbol.iterator`
* **Antarmuka Kembalian:** `{ value: any, done: boolean }`
* **Objek Bawaan Iterable:** `Array`, `String`, `TypedArray`, `Map`, `Set`, `NodeList`

## Compability

| Browser / Runtime | Dukungan `Symbol.iterator` & `for..of` | Keterangan |
| :--- | :--- | :--- |
| **Google Chrome (38+)** | Didukung Penuh | Didukung sejak rilis ES6 awal. |
| **Mozilla Firefox (36+)** | Didukung Penuh | Mendukung protokol iterable dan iterator kustom. |
| **Apple Safari (9+)** | Didukung Penuh | Kompatibel penuh pada macOS dan iOS. |
| **Microsoft Edge (12+)** | Didukung Penuh | Didukung sejak versi awal Edge. |
| **Internet Explorer (11)** | Tidak Didukung | IE 11 tidak mendukung `Symbol.iterator` maupun perulangan `for..of`. |

## Reference

- Ecma International. (2024). *Iteration Protocols — ECMAScript 2024 Language Specification*. Ecma International. https://tc39.es
- Refsnes Data. (2024). *JavaScript Iterators*. W3Schools. https://w3schools.com
