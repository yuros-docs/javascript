---
date: 2026-12-29T00:10:00+07:00
title: "Typed Arrays"
group: "JavaScript"
sorts: 311
terms: "programing"
owner: Ahmad Haikal Farrih
description: "Explanation of Typed Arrays in JavaScript for handling raw binary data efficiently with fixed-size numeric elements."
---

## General

*Typed Array* adalah objek mirip *array* pada JavaScript yang menyediakan mekanisme untuk membaca dan menulis data biner mentah (*raw binary data*) di dalam *memory buffer*. Berbeda dengan *array* JavaScript biasa yang dapat menampung berbagai tipe data dan ukurannya dinamis, *Typed Array* memiliki ukuran tetap dan setiap elemennya wajib bertipe numerik yang sama.

*Typed Array* banyak digunakan pada pemrosesan gambar (Canvas), audio, jaringan (WebSockets), maupun komunikasi dengan WebGL dan WebAssembly.

## Attribute

* **Ukuran tetap**: Panjang *Typed Array* tidak dapat diubah setelah dibuat (tidak mendukung `push()` atau `pop()`).
* **Tipe numerik spesifik**: Seperti `Int8Array`, `Uint8Array`, `Int16Array`, `Int32Array`, `Float32Array`, dan `Float64Array`.
* **Berbasis `ArrayBuffer`**: Menyimpan data secara efisien pada blok memori biner yang berurutan.
* **Properti utama**: `length`, `byteLength`, dan `BYTES_PER_ELEMENT`.

## Example

### code snipet 1

Membuat `Uint8Array` untuk menyimpan nilai warna RGB (0–255).

```javascript
const rgbColor = new Uint8Array([255, 128, 64]);
console.log("Red:", rgbColor[0]);
console.log("Green:", rgbColor[1]);
console.log("Blue:", rgbColor[2]);
```

**Output:**

```text
Red: 255
Green: 128
Blue: 64
```

### code snipet 2

Membuat `Int16Array` dengan panjang tetap lalu mengisi nilai suhu harian.

```javascript
const temperatures = new Int16Array(3);
temperatures[0] = -2;
temperatures[1] = 24;
temperatures[2] = 31;
console.log(temperatures);
```

**Output:**

```text
Int16Array(3) [ -2, 24, 31 ]
```

### code snipet 3

Membuat `Float32Array` dan melihat ukuran memorinya menggunakan `byteLength`.

```javascript
const coordinates = new Float32Array([1.5, -2.25, 3.75]);
console.log("Jumlah elemen:", coordinates.length);
console.log("Ukuran byte:", coordinates.byteLength);
```

**Output:**

```text
Jumlah elemen: 3
Ukuran byte: 12
```

### code snipet 4

Menunjukkan perilaku *overflow* pada `Uint8Array` ketika nilai melebihi batas 255.

```javascript
const bytes = new Uint8Array([255, 256, 257]);
console.log(bytes);
```

**Output:**

```text
Uint8Array(3) [ 255, 0, 1 ]
```

### code snipet 5

Menyalin sebagian data dari satu `Int32Array` ke array lainnya menggunakan metode `set()`.

```javascript
const source = new Int32Array([10, 20, 30]);
const target = new Int32Array(5);
target.set(source, 1);
console.log(target);
```

**Output:**

```text
Int32Array(5) [ 0, 10, 20, 30, 0 ]
```

## Security and Privacy

Pastikan panjang dan indeks buffer divalidasi untuk menghindari kesalahan pemrosesan data biner atau penggunaan memori berlebih.

## Technical Summary

*Typed Array* bertindak sebagai *view* di atas `ArrayBuffer` untuk memanipulasi bit dan byte secara langsung dengan efisiensi memori tinggi pada mesin JavaScript.

## Spesifications

* Bagian dari standar ECMAScript 2015 (ES6).
* Tidak mendukung metode pengubah ukuran seperti `push()`, `pop()`, atau `splice()`.

## Compability

| Teknologi | Status | Keterangan |
| :--- | :--- | :--- |
| Modern Web Browsers & Node.js | Kompatibel | Didukung penuh pada seluruh browser modern dan Node.js. |

## Reference

* W3Schools. (n.d.). *JS Typed Arrays*. Diakses pada 29 Desember 2026, dari https://www.w3schools.com/js/js_typed_arrays.asp
