---
date: 2026-12-26T12:06:00+07:00
title: "JS Object Intro"
group: "JS Tutorial"
sorts: 114
terms: "programing"
owner: Azmia El Fakhira Averus
description: “An explanation of JavaScript objects (properties, methods, object literals, how to create them, access notation, the `this` keyword, and primitive types) based on W3Schools.”
---

## General
Dalam JavaScript, **Object** adalah variabel yang berfungsi sebagai wadah untuk menyimpan banyak nilai (**properties** dalam bentuk pasangan `key:value`) sekaligus fungsi (**methods** dalam bentuk pasangan `key:function()`). Cara paling sederhana dan umum untuk membuat object adalah menggunakan **object literal** (pasangan `key:value` di dalam kurung kurawal `{}`), di mana spasi dan baris baru tidak berpengaruh dan disarankan dideklarasikan dengan kata kunci `const`. Properti object dapat diakses menggunakan *dot notation* (`objectName.propertyName`) atau *bracket notation* (`objectName["propertyName"]`), sedangkan di dalam *method*, kata kunci `this` merujuk pada object tersebut[.

## Attribute
| Atribut / Elemen | Deskripsi |
| :--- | :--- |
| **Object Literal (`{}`)** | Sintaks paling ringkas untuk mendefinisikan object dengan nol atau lebih pasangan `key:value` |
| **Properties** | Nilai bernama di dalam object yang disimpan sebagai pasangan `key:value` |
| **Methods** | Aksi/fungsi yang disimpan sebagai nilai properti (`key:function()`) |
| **Dot Notation** | Cara mengakses properti dengan titik (`objectName.propertyName`) |
| **Bracket Notation** | Cara mengakses properti dengan kurung siku (`objectName["propertyName"]`) |
| **`this`** | Kata kunci di dalam method yang merujuk pada object pemilik method tersebut |
| **Primitives** | 7 tipe data non-object yang hanya menyimpan satu nilai tunggal (`string`, `number`, `boolean`, `bigint`, `null`, `undefined`, `symbol`) |

## Example

### code snipet 1
```javascript
// Object literal sederhana untuk data menu kedai kopi
const menu = {
  nama: "Es Kopi Susu",
  harga: 18000,
  tersedia: true
};
```

### code snipet 2
```javascript
// Membuat object kosong lalu menambahkan properti kemudian
const laptop = {};
laptop.merk = "ASUS";
laptop.ram = "16GB";
laptop.ssd = "512GB";
```

### code snipet 3
```javascript
// Mengakses properti menggunakan dot notation dan bracket notation
const buku = {
  judul: "Belajar JavaScript",
  penulis: "Budi Santoso",
  tahun: 2026
};

console.log(buku.judul);
console.log(buku["penulis"]);
```

### code snipet 4
```javascript
// Object dengan method dan penggunaan kata kunci this
const mahasiswa = {
  nama: "Rina",
  prodi: "Sistem Informasi",
  perkenalan: function() {
    return "Halo, saya " + this.nama + " dari " + this.prodi;
  }
};

console.log(mahasiswa.perkenalan());
```

### code snipet 5
```javascript
// Object bersarang / kombinasi berbagai tipe data primitif
const pesanan = {
  id: 101n,
  pelanggan: "Andi",
  totalBayar: 45000,
  lunas: false,
  catatan: null
};

console.log(pesanan.pelanggan + " - Lunas: " + pesanan.lunas);
```

## Security and Privacy
- Mendeklarasikan object dengan kata kunci `const` mencegah penetapan ulang referensi variabel secara tidak sengaja, meskipun isi properti di dalamnya tetap dapat dimodifikasi.
- Saat mengakses properti dinamis dengan *bracket notation* dari input pengguna, pastikan kunci properti divalidasi agar tidak memicu pembacaan properti yang tidak diinginkan.

## Technical Summary
- Hampir semua nilai di JavaScript adalah object (termasuk Maths, Dates, Arrays, Maps, Sets, RegExp, dan Errors), kecuali 7 tipe data **primitives**.
- Pembuatan object dengan `new Object()` tetap didukung, namun *object literal* lebih disarankan karena lebih mudah dibaca, sederhana, dan cepat.
- Spasi dan *line break* di dalam object literal diabaikan sehingga bisa ditulis satu baris maupun multi-baris.

## Spesifications
- Bahasa: JavaScript (ECMAScript).
- Cara pembuatan: Object Literal (`{}`), object kosong lalu tambah properti, atau `new Object()`.
- Tipe data primitif: `string`, `number`, `boolean`, `bigint`, `null`, `undefined`, `symbol`.

## Compability
- Didukung penuh oleh seluruh *browser* modern serta *runtime* JavaScript (seperti Node.js).
- Kompatibel dengan manipulasi data JSON serta berbagai *framework* web berbasis JavaScript.

## Reference
- W3Schools. (n.d.). JavaScript objects. W3Schools. https://www.w3schools.com/js/js_objects.asp
