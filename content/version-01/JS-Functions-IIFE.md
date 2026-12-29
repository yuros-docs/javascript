---
date: 2026-12-28T09:00:00+07:00
title: "JavaScript Function IIFE"
group: JavaScript
sorts: 252
terms: "Programing"
owner: "Nur Adelia Sispa"
description: "Explanation of IIFE in JavaScript along with its code example."
---

## General

IIFE (Immediately Invoked Function Expression) adalah fungsi yang langsung dijalankan saat dibuat, tanpa perlu dipanggil terpisah. Caranya fungsi dibungkus tanda kurung `( )`, lalu diikuti `()` untuk menjalankannya.

Variabel di dalam IIFE hanya berlaku di dalam fungsi tersebut, sehingga tidak mengotori scope global. IIFE berguna untuk kode persiapan yang cukup dijalankan sekali atau untuk menyimpan data privat.

## Attribute

| Istilah | Penjelasan |
|---|---|
| Function expression | Fungsi yang ditulis sebagai ekspresi |
| `()` di akhir | Menjalankan fungsi |
| Parameter | Data yang dikirim ke IIFE |
| `return` | Mengembalikan hasil |
| Private variabel | Variabel yang tidak bisa diakses dari luar |

## Example

Bentuk umum:

```javascript
(function () {
    // kode yang langsung dijalankan
})();
```

### code snipet 1

Pesan saat aplikasi dibuka.

```javascript
(function () {
    console.log("Aplikasi siap");
})();
```

Output:

```
Aplikasi siap
```

### code snipet 2

IIFE dengan parameter.

```javascript
(function (nama) {
    console.log("Selamat datang, " + nama);
})("Adel");
```

Output:

```
Selamat datang, Adel
```

### code snipet 3

IIFE yang mengembalikan nilai

```javascript
const totalBayar = (function () {
    const harga = 18000;
    const jumlah = 2;
    return harga * jumlah;
})();
console.log(totalBayar);
```

Output:

```
36000
```

### code snipet 4

Penghitung kehadiran dengan data privat.

```javascript
const absen = (function () {
    let hadir = 0;
    return {
        catat() {
            hadir++;
            return hadir;
        }
    };
})();
console.log(absen.catat());
console.log(absen.catat());
```

Output:

```
1
2
```

### code snipet 5

IIFE dengan arrow function.

```javascript
(() => {
    const suhu = 31;
    console.log(suhu > 30 ? "Nyalakan kipas" : "Sejuk");
})();
```

Output:

```
Nyalakan kipas
```

## Security and Privacy

- IIFE mencegah variabel bocor ke scope global.
- Data privat di IIFE bukan pengaman rahasia, karena kode di browser tetap bisa diperiksa.

## Technical Summary

- Tanpa `()` di akhir, fungsi tidak dijalankan.
- Jika baris sebelumnya tidak diakhiri `;`, IIFE bisa menimbulkan error.
- pada JavaScript modern, module dan block scope sering menggantikan IIFE.

## Spesifications

| Item | Keterangan |
|---|---|
| Bahasa | JavaScript |
| Standar | ECMAScript |
| Jenis fitur | Pola penulisan fungsi |

## Compability

| Teknologi | Dukungan | Keterangan |
|---|---|---|
| Browser modern | Ya | Arrow function butuh ES6 |
| Node.js | Ya | Cara kerjanya sama |

## Reference

- W3Schools. (n.d.). JavaScript IIFE. Retrieved December 28, 2026, from https://www.w3schools.com/js/js_function_iife.asp
