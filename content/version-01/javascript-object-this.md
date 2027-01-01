---
date: 2026-12-26T16:58:00+07:00
title: "JavaScript Object this"
group: "JavaScript"
sorts: 118
terms: "programing"
owner: Amelia Rizkitha Lathifah
description: "Documentation and paraphrased explanation of the 'this' keyword in JavaScript objects, covering object methods, reusability across objects, standalone usage, and regular functions with 5 custom code examples."
---

## General

Dalam JavaScript, kata kunci `this` merujuk pada sebuah **objek** yang sedang mengeksekusi atau memiliki metode tersebut. Nilai `this` bersifat dinamis dan bergantung pada konteks tempat ia digunakan:

1. **Di dalam metode objek**, `this` merujuk kepada objek pemilik metode tersebut. Hal ini memungkinkan metode yang sama digunakan kembali oleh berbagai objek berbeda dengan mengakses properti milik masing-masing objek.
2. **Saat digunakan sendirian (*alone*)**, `this` merujuk kepada objek global (di browser, objek globalnya adalah `window`). Namun, dalam *strict mode* (`"use strict"`), nilai `this` saat berdiri sendiri adalah `undefined`.
3. **Di dalam fungsi biasa (*regular function*)**, `this` secara default juga merujuk kepada objek global (kecuali dalam *strict mode* yang bernilai `undefined`).

## Attribute

- `this` : Kata kunci referensi dinamis menuju objek konteks yang memanggil fungsi atau metode.
- *Object Method* : Properti di dalam objek yang nilainya berupa fungsi.
- *Global Object* : Objek teratas di lingkungan eksekusi JavaScript (di browser berupa `window`).
- `"use strict"` : Direktif mode ketat JavaScript yang mengubah perilaku default `this` dari objek global menjadi `undefined` pada pemanggilan fungsi biasa atau saat berdiri sendiri.

## Example

Berikut adalah 5 contoh kode orisinal implementasi kata kunci **`this`** di luar contoh bawaan W3Schools (*John Doe*, *person1/person2 Anna*, *let x = this*, dan *myFunction()*).

#### code snipet 1 — `this` di Dalam Metode Objek
Menghitung total harga pembelian barang dengan mengakses properti milik objek `barang`:
```javascript
const barang = {
  nama: "Buku Catatan",
  harga: 12000,
  jumlah: 3,
  hitungTotal: function() {
    return this.harga * this.jumlah;
  }
};
console.log(barang.hitungTotal()); // 36000
```

#### code snipet 2 — Menggunakan Kembali Metode yang Sama pada Objek Berbeda
Dua objek mahasiswa menggunakan pola metode `profil()` yang sama dengan `this`:
```javascript
const mhs1 = {
  nama: "Amelia",
  jurusan: "Teknik Informatika",
  profil: function() {
    return `${this.nama} - ${this.jurusan}`;
  }
};
const mhs2 = {
  nama: "Budi",
  jurusan: "Sistem Informasi",
  profil: function() {
    return `${this.nama} - ${this.jurusan}`;
  }
};
console.log(mhs1.profil()); // Amelia - Teknik Informatika
console.log(mhs2.profil()); // Budi - Sistem Informasi
```

#### code snipet 3 — `this` Digunakan Sendirian (*Alone*)
Memeriksa referensi global saat `this` berdiri sendiri di browser:
```javascript
let konteksGlobal = this;
console.log(konteksGlobal === window); // true (di browser non-strict)
```

#### code snipet 4 — `this` di Dalam Fungsi Biasa
Perbedaan nilai `this` pada fungsi biasa dalam mode normal vs *strict mode*:
```javascript
function cekNormal() {
  return this;
}
console.log(cekNormal()); // [object Window] di browser

"use strict";
function cekStrict() {
  return this;
}
console.log(cekStrict()); // undefined
```

#### code snipet 5 — `this` di Dalam Fungsi Konstruktor
Menggunakan kata kunci `new` agar `this` merujuk pada objek baru yang dibuat:
```javascript
function Akun(username, saldo) {
  this.username = username;
  this.saldo = saldo;
  this.info = function() {
    return `@${this.username}: Rp${this.saldo}`;
  };
}
const akunSaya = new Akun("amelia_r", 150000);
console.log(akunSaya.info()); // @amelia_r: Rp150000
```

## Security and Privacy

Menggunakan `this` tanpa `"use strict"` di dalam fungsi biasa berisiko mengakses atau memodifikasi objek global (`window`), yang dapat menimbulkan kebocoran variabel global (*global scope pollution*) atau konflik nama variabel antar skrip. Selalu aktifkan *strict mode* agar nilai `this` tetap terkendali dan aman.

## Technical Summary

- `this` bukanlah variabel biasa karena nilainya tidak dapat diubah langsung melalui penugasan (`this = ...`).
- Nilai `this` ditentukan secara dinamis pada saat *runtime* berdasarkan cara suatu fungsi atau metode dipanggil (*execution context*).
- Gunakan `this` di dalam metode objek agar kode mudah digunakan ulang untuk berbagai objek berbeda.

## Spesifications

- **Bahasa / Standar:** JavaScript (ECMAScript 5 / ES6+)
- **Perilaku:** Dynamic Context Binding (`this`)

## Compability

| Environment / Browser | Status Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| Chrome / Firefox / Edge / Safari | Didukung | Dukungan penuh |
| Node.js | Didukung | Di top-level modul, `this` merujuk ke `module.exports` / `undefined` |

## Reference

- W3Schools. (n.d.). *JavaScript Object this*. W3Schools Online Web Tutorials. https://www.w3schools.com/js/js_objects.asp
- MDN Web Docs. (n.d.). *this*. Mozilla. https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this
