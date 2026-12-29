---
date: 2026-12-28T09:00:00+07:00
title: "JavaScript Functions Code Challenge"
group: "JavaScript"
sorts: 245
terms: "programing"
owner: "Nur Adelia Sispa"
description: "Explanation of functions in JavaScript along with sample code."
---

## General

Function adalah blok kode yang dibuat untuk menjalankan tugas tertentu. Function dibuat sekali, lalu bisa dipanggil berkali-kali dengan menuliskan namanya diikuti `()`.

Function bisa menerima data lewat parameter dan mengembalikan hasil dengan `return`. Code Challenge adalah latihan menulis kode untuk menguji pemahaman tentang function.

## Attribute

| Istilah | Penjelasan |
|---|---|
| `function` | Kata kunci untuk membuat function |
| Parameter | Nama data yang diterima function |
| Argument | Nilai yang dikirim saat function dipanggil |
| `return` | Mengembalikan hasil |
| Default parameter | Nilai bawaan jika argument tidak diisi |
| Arrow function | Penulisan singkat memakai `=>` |

## Example

Bentuk umum:

```javascript
function namaFunction(parameter) {
  return hasil;
}

namaFunction(argument);
```

### code snipet 1

Menyapa pengguna.

```javascript
function sapa() {
  console.log("Selamat pagi, Adel");
}
sapa();
```

Output:

```
Selamat pagi, Adel
```

### code snipet 2

Menghitung luas kamar.

```javascript
function luasKamar(panjang, lebar) {
  return panjang * lebar;
}
console.log(luasKamar(8, 5));
```

Output:

```
40
```

### code snipet 3

Pesanan makanan dengan default parameter.

```javascript
function pesan(menu, jumlah = 1) {
  return jumlah + " porsi " + menu;
}
console.log(pesan("Soto", 2));
console.log(pesan("Bakso"));
```

Output:

```
2 porsi Soto
1 porsi Bakso
```

### code snipet 4

Mengubah suhu Celsius ke Fahrenheit.

```javascript
const keFahrenheit = (celsius) => celsius * 9 / 5 + 32;
console.log(keFahrenheit(30));
```

Output:

```
86
```

### code snipet 5

Function memanggil function lain.

```javascript
function hitungDiskon(harga) {
  return harga * 0.1;
}

function totalBayar(harga) {
  return harga - hitungDiskon(harga);
}

console.log(totalBayar(50000));
```

Output:

```
45000
```

## Security and Privacy

- Periksa nilai argument dari input pengguna sebelum diolah.
- Jangan menyimpan kata sandi atau kunci rahasia di dalam function pada kode sisi browser.

## Technical Summary

- Function hanya berjalan saat dipanggil.
- Function tanpa `return` menghasilkan `undefined`.
- Function declaration bisa dipanggil sebelum baris pembuatannya.

## Spesifications

| Item | Keterangan |
|---|---|
| Bahasa | JavaScript |
| Standar | ECMAScript |
| Ekstensi file | `.js` |

## Compability

| Teknologi | Dukungan | Keterangan |
|---|---|---|
| Browser modern | Ya | Arrow function butuh ES6 |
| Node.js | Ya | Cara kerjanya sama |

## Reference

- W3Schools. (n.d.). *JavaScript functions code challenge*. Retrieved December 28, 2026, from https://www.w3schools.com/js/js_challenges_functions.asp
