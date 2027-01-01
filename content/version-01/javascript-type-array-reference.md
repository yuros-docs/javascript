---
date: 2026-12-29T01:50:00+07:00
title: "JavaScript Typed Array Reference"
group: "JavaScript"
sorts: 6
terms: "Programming"
owner: "Nayla Izzati"
description: "The JavaScript reference contains array types and array methods.xecution"
---

## General
JavaScript Typed Array Reference adalah halaman referensi yang berisi informasi mengenai jenis-jenis Typed Arrays, metode, dan properti yang tersedia dalam JavaScript.
Halaman ini digunakan sebagai acuan untuk mengetahui rentang nilai, tipe data, serta fungsi dari masing-masing Typed Array.

## Attribute
### Typed Array Types
| Nama | Ukuran | tipe |
|---|---|---|
| ``Int8Array`` | -128 / 127 | 1 byte signed integer |
| ``Uint8Array`` | 0 / 255 | 1 byte unsigned integer |
| ``Uint8ClampedArray`` | 0 / 255 | 1 byte unsigned integer |
| ``Int16Array`` | -32768 / 32767 | 2 bytes signed short |
| ``Uint16Array`` | 0 / 65535 | 2 bytes unsigned short |
| ``Int32Array`` | -2^31 / 2^31 - 1 | 4 bytes signed long |
| ``Uint32Array`` | 0 / 2^32 - 1 | 4 bytes unsigned long |
| ``BigInt64Array`` | -2^63 / 2^63 - 1 | 8 bytes signed big integer |
| ``BigUint64Array`` | 0 / 2^64 - 1 | 8 bytes unsigned big integer |
| ``Float16Array`` | -65504 / 65504 | 2 bytes floating point |
| ``Float32Array`` | -3.4e38 / 3.4e38 | 4 bytes floating point |
| ``Float64Array`` | -1.8e308 / 1.8e308 | 8 bytes floating point |

### Typed Array Methods

| Method | Description |
|---|---|
| ``at()`` | Mengembalikan satu elemen berdasarkan indeks dari Typed Array |
| ``byteLength`` | Mengembalikan panjang Typed Array dalam satuan byte |
| ``byteOffset`` | Mengembalikan posisi offset Typed Array dari awal ArrayBuffer dalam satuan byte |
| ``BYTES_PER_ELEMENT`` | Mengembalikan jumlah byte yang digunakan untuk menyimpan satu elemen |
| ``copyWithin()``  | Menyalin elemen array ke posisi lain dalam array |
| ``entries()`` | Mengembalikan objek iterator yang berisi pasangan key/value dari array |
| ``every()`` | Menjalankan fungsi untuk setiap elemen Typed Array |
| ``fill()`` | Mengisi semua elemen array dengan suatu nilai |
| ``filter()`` | Mengembalikan array baru yang berisi elemen yang memenuhi pengujian. |
| ``find()`` | Mengembalikan elemen pertama yang memenuhi kondisi |
| ``findIndex()`` | Mengembalikan indeks elemen pertama yang memenuhi kondisi |
| ``findLast()`` | Mengembalikan elemen terakhir yang memenuhi kondisi |
| ``findLastIndex()`` | Mengembalikan indeks elemen terakhir yang memenuhi kondisi |
| ``forEach()`` | Menjalankan fungsi untuk setiap elemen Typed Array |
| ``from()`` | Mengembalikan Typed Array dari objek yang memiliki properti length. |
| ``includes()`` | Mengembalikan true jika array berisi nilai tertentu |
| ``indexOf()`` | Mengembalikan indeks pertama dari nilai yang ditentukan |
| ``join()`` | Mengembalikan elemen array dalam bentuk string |
| ``keys()`` | Mengembalikan key dari Typed Array |
| ``lastIndexOf()`` | Mengembalikan indeks terakhir dari nilai yang ditentukan |
| ``length`` | Mengembalikan panjang Typed Array |
| ``map()`` | Mengembalikan array baru dengan menjalankan fungsi pada setiap elemen |
| ``name`` | Mengembalikan nama Typed Array |
| ``of()`` | Mengembalikan Typed Array baru dari array yang sudah ada |
| ``reduce()`` | Mengurangi nilai array menjadi satu nilai |
| ``reduceRight()`` | Mengurangi nilai array menjadi satu nilai dengan proses dari kanan ke kiri.|
| ``reverse()`` | Membalik urutan Typed Array secara langsung |
| ``set()`` | Menyimpan nilai dari array lain ke dalam Typed Array |
| ``slice()`` | Mengembalikan Typed Array baru dari bagian Typed Array yang dipilih |
| ``some()`` | Mengembalikan true jika salah satu elemen memenuhi kondisi |
| ``sort()`` | Mengurutkan array secara langsung |
| ``subarray()`` | Mengembalikan subarray dalam ruang memori yang sama |
| ``toLocaleString()`` | Mengubah semua elemen menjadi string menggunakan metode toLocaleString masing-masing |
| ``toReversed()`` | Membalik array dan mengembalikan array baru |
| ``toSorted()`` | Mengurutkan array dan mengembalikan array baru |
| ``toString()`` | Mengembalikan semua elemen Typed Array dalam bentuk string |
| ``values()`` | Mengembalikan iterator yang berisi nilai dari Typed Array |
| ``with()`` | Mengembalikan Typed Array baru dengan elemen yang diperbarui |


## Example
###  code snipet 1
```javascript
    const arr = new Uint8Array([10, 20, 30]);
    console.log(arr.at(1));
    
output: 20
```

###  code snipet 2
```javascript
    const arr = new Uint8Array(3);
    arr.fill(5);
    console.log(arr);
    
output: Uint8Array(3) [5, 5, 5]
```
###  code snipet 3
```javascript
    const arr = new Uint8Array([10, 20, 30]);
    console.log(arr.includes(20));

output: true
```

###  code snipet 4
```javascript
    fconst arr = new Uint8Array([1, 2, 3]);
    arr.reverse();
    console.log(arr);

output: Uint8Array(3) [3, 2, 1] 
```

###  code snipet 5
```javascript
    const arr = new Uint8Array([30, 10, 20]);
    arr.sort();
    console.log(arr);

output: Uint8Array(3) [10, 20, 30]
```

## Security and Privacy
JavaScript Typed Array Reference tidak berkaitan dengan keamananan dan privasi secara langsung

## Technical Summary
JavaScript Typed Array Reference menyediakan informasi teknis mengenai jenis Typed Arrays, rentang nilai, ukuran penyimpanan, dan tipe data. 
Selain itu, halaman ini memuat daftar metode dan properti yang dapat digunakan untuk mengelola elemen Typed Array.

## Specifications
Tidak terdapat spesifikasi teknis khusus yang ditetapkan dalam dokumentasi

## Compatibility
JavaScript Typed Array Reference memiliki kompabilitas dengan teknologi lain, yaitu:

## Compatibility
JavaScript Typed Arrays memiliki kompatibilitas dengan teknologi lain.
| Teknologi | Keterangan |
|---|---|
| WebGL | Typed Arrays digunakan untuk mengelola data biner yang dibutuhkan dalam pemrosesan grafis. |
| Web Workers | Typed Arrays dapat digunakan untuk berbagi dan memproses data biner dalam komunikasi antar-thread. |

## Reference
W3Schools. (2025). Typed array reference. Retrieved December 29, 2026, from https://www.w3schools.com/js/js_typed_reference.asp
