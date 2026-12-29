---
date: 2026-12-26T04:33:00+07:00
title: "JS Typed Arrays"
group: "javascript"
sorts: 312
terms: "programming"
owner: Noya Shafana Meshia Ave
description: "Documentation of JavaScript Typed Arrays: Int8Array, Uint8Array, Int16Array, sort, filter, reduce, fill, slice, and subarray."

---

## General

Dokumentasi ini menjelaskan penggunaan Typed Arrays pada JavaScript untuk mengelola data numerik dengan tipe dan ukuran elemen yang tetap. Contoh mencakup penggunaan Int8Array, Uint8Array, dan Int16Array, serta operasi manipulasi data seperti sort(), reverse(), filter(), reduce(), fill(), set(), slice(), dan subarray().

## Attribute

- **Judul:** JavaScript Typed Arrays
- **Bahasa:** JavaScript
- **Standar:** ECMAScript Typed Arrays
- **Topik:** Pengelolaan data numerik menggunakan Typed Arrays
- **Tipe data:** Int8Array, Uint8Array, dan Int16Array
- **Metode:** includes(), sort(), reverse(), filter(), reduce(), fill(), set(), slice(), dan subarray()
- **Output:** Hasil manipulasi elemen Typed Arrays melalui console.log()
- **Penulis:** Noya Shafana Meshia Ave
- **Tanggal:** 26 Desember 2026

## Example

Latihan 1–5 berikut menunjukkan penerapan Typed Arrays dalam JavaScript.

### Code Snippet 1: Int8Array

```javascript id="3gq7np"
const angka = new Int8Array([10, 20, 30, 40]);

console.log(
    angka[0],
    angka[1],
    angka.length,
    angka.includes(30)
);
```

**Output:**

```text id="f7y3ka"
10 20 4 true
```

### Code Snippet 2: Sort and Reverse

```javascript id="q8v5kd"
const nilai = new Uint8Array([80, 100, 70, 90]);

nilai.sort();
console.log(nilai.join(", "));

nilai.reverse();
console.log(nilai.join(", "));
```

**Output:**

```text id="2x9mwe"
70, 80, 90, 100
100, 90, 80, 70
```

### Code Snippet 3: Filter and Reduce

```javascript id="v6j2fr"
const data = new Int16Array([10, 25, 40, 15]);

const besar = data.filter(x => x > 20);
const total = data.reduce((jumlah, x) => jumlah + x, 0);

console.log(besar.join(", "), total);
```

**Output:**

```text id="m3k8za"
25, 40 90
```

### Code Snippet 4: Fill and Set

```javascript id="b9w4ht"
const kotak = new Uint8Array(5);

kotak.fill(7);
kotak.set([1, 2], 1);

console.log(kotak.join(", "));
```

**Output:**

```text id="p5r2nc"
7, 1, 2, 7, 7
```

### Code Snippet 5: Slice and Subarray

```javascript id="k2x6ds"
const asli = new Int8Array([10, 20, 30, 40]);

const salinan = asli.slice(1, 3);
const tampilan = asli.subarray(1, 3);

asli[1] = 99;

console.log(salinan.join(", "), tampilan.join(", "));
```

**Output:**

```text id="w8n4jf"
20, 30 99, 30
```

## Security and Privacy

- Perhatikan batas nilai setiap tipe Typed Array agar data tidak mengalami perubahan akibat nilai yang berada di luar rentang tipe.
- Gunakan ukuran buffer yang sesuai untuk menghindari penggunaan memori berlebihan.
- Periksa sumber data sebelum memasukkannya ke dalam Typed Array.
- Perhatikan penggunaan subarray() karena perubahan pada elemen dapat memengaruhi array asal yang menggunakan buffer sama.
- Hindari menyimpan informasi sensitif dalam buffer yang dapat diakses oleh bagian program lain tanpa pengamanan yang sesuai.

## Technical Summary

- **Int8Array**: Menyimpan bilangan bulat bertanda 8-bit dengan rentang nilai -128 sampai 127.
- **Uint8Array**: Menyimpan bilangan bulat tidak bertanda 8-bit dengan rentang nilai 0 sampai 255.
- **Int16Array**: Menyimpan bilangan bulat bertanda 16-bit dengan rentang nilai -32.768 sampai 32.767.
- **includes()**: Memeriksa apakah suatu nilai terdapat dalam Typed Array.
- **sort()**: Mengurutkan elemen berdasarkan urutan numerik.
- **reverse()**: Membalik urutan elemen.
- **filter()**: Membuat Typed Array baru yang berisi elemen yang memenuhi kondisi tertentu.
- **reduce()**: Mengolah seluruh elemen menjadi satu nilai hasil.
- **fill()**: Mengisi elemen array dengan nilai tertentu.
- **set()**: Menyalin nilai dari array atau sumber data lain ke Typed Array mulai dari indeks yang ditentukan.
- **slice()**: Menghasilkan salinan elemen ke Typed Array baru dengan buffer terpisah.
- **subarray()**: Menghasilkan tampilan sebagian elemen yang berbagi buffer dengan array asal.

## Specifications

- **Standar:** ECMAScript Typed Arrays
- **Bahasa pemrograman:** JavaScript
- **Fitur utama:** Typed Arrays dan operasi manipulasi elemen
- **Tipe data:** Int8Array, Uint8Array, dan Int16Array
- **Pengelolaan memori:** ArrayBuffer dan tampilan data bertipe
- **Lingkungan:** Browser modern dan runtime JavaScript yang mendukung Typed Arrays

## Compatibility

| Teknologi/Versi | Status | Catatan |
|---|---|---|
| ECMAScript 2015 (ES6+) | Kompatibel | Typed Arrays telah tersedia sejak ES6 dan sebagian tipe sudah ada sebelumnya. |
| Google Chrome | Kompatibel | Mendukung Typed Arrays. |
| Mozilla Firefox | Kompatibel | Mendukung Typed Arrays. |
| Safari | Kompatibel | Mendukung Typed Arrays. |
| Microsoft Edge | Kompatibel | Mendukung Typed Arrays. |
| Node.js | Kompatibel | Mendukung Typed Arrays melalui runtime JavaScript. |

## Reference

- MDN Web Docs. (n.d.). *TypedArray*. https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/TypedArray
- W3Schools. (n.d.). *JavaScript typed array methods*. https://www.w3schools.com/js/js_typed_methods.asp
