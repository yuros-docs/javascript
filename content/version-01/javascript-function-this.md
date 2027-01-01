---
date: 2026-12-27T11:04:00+07:00
title: "JavaScript Function this"
group: "JavaScript"
sorts: 255
terms: "programing"
owner: Amelia Rizkitha Lathifah
description: "Documentation and paraphrased explanation of the JavaScript 'this' keyword inside functions, covering object methods, strict mode, globalThis, event handlers, arrow functions, precedence rules, and common mistakes with 5 custom code examples."
---

## General

Dalam JavaScript, kata kunci **`this`** di dalam sebuah fungsi merujuk pada sebuah **objek**. Objek mana yang dirujuk **tidak** ditentukan saat fungsi ditulis, melainkan ditentukan **saat fungsi tersebut dipanggil** (*runtime binding*).

Secara teknis, semua fungsi di JavaScript adalah metode dari sebuah objek—baik metode dari objek buatan sendiri maupun metode dari objek global. Nilai `this` berubah-ubah tergantung konteks pemanggilannya:
- **Di dalam metode objek:** merujuk pada objek pemilik metode.
- **Di dalam fungsi biasa (default):** merujuk pada objek global (`window` di browser).
- **Di dalam fungsi biasa (*strict mode*):** bernilai `undefined` karena mode ketat tidak mengizinkan *default binding*.
- **Saat berdiri sendiri (*alone*) di luar fungsi:** merujuk pada objek global (baik mode normal maupun *strict mode*).
- **Di dalam *event handler* HTML:** merujuk pada elemen HTML yang menerima event.
- **Di dalam *arrow function*:** tidak memiliki `this` sendiri, melainkan mewarisi `this` dari *scope* luar tempat fungsi tersebut didefinisikan.
- **Dengan `call()`, `apply()`, dan `bind()`:** `this` dapat diarahkan secara eksplisit ke objek mana pun.

Untuk mengakses objek global secara konsisten di semua lingkungan (browser `window`, Node.js `global`, atau Web Worker `self`), JavaScript memperkenalkan **`globalThis`** sejak ECMAScript 2020 (ES11).

## Attribute

- `this` : Kata kunci referensi dinamis menuju objek konteks (bukan variabel, nilainya tidak dapat diubah dengan penugasan).
- `globalThis` : Referensi standar lintas lingkungan menuju objek global (ES2020).
- **Urutan Prioritas (`this` Precedence):**
  1. `bind()` (tertinggi)
  2. `apply()` dan `call()`
  3. *Object method*
  4. *Global scope* (terendah)

## Example

Berikut adalah 5 contoh kode orisinal implementasi kata kunci **`this`** di dalam fungsi di luar contoh bawaan W3Schools (*John Doe*, *myFunction()*, *Click Me*, *hello*, dan *sayHello*).

#### code snipet 1 — `this` di Dalam Metode Objek
Mengakses properti milik objek `rekening` menggunakan `this`:
```javascript
const rekening = {
  pemilik: "Amelia",
  saldo: 500000,
  cekSaldo: function() {
    return `Saldo ${this.pemilik}: Rp${this.saldo}`;
  }
};
console.log(rekening.cekSaldo()); // Saldo Amelia: Rp500000
```

#### code snipet 2 — `this` pada Fungsi Biasa (Normal vs Strict Mode)
Perbedaan nilai `this` saat mode ketat diaktifkan:
```javascript
function cekKonteksNormal() {
  return this;
}
console.log(cekKonteksNormal() === window); // true (di browser)

"use strict";
function cekKonteksStrict() {
  return this;
}
console.log(cekKonteksStrict()); // undefined
```

#### code snipet 3 — Menggunakan `globalThis` Lintas Lingkungan
Mengakses objek global secara standar baik di browser maupun Node.js:
```javascript
console.log(typeof globalThis); // "object"
// Di browser: globalThis === window (true)
// Di Node.js: globalThis === global (true)
```

#### code snipet 4 — `this` di Dalam Event Handler HTML
Mengubah teks dan warna tombol yang sedang diklik pengguna:
```html
<button onclick="this.textContent='Tersimpan!'; this.style.color='green'">
  Simpan Data
</button>
```

#### code snipet 5 — Perilaku `this` pada Arrow Function di Dalam Metode
*Arrow function* cocok digunakan di dalam metode untuk mempertahankan nilai `this` dari objek pemiliknya:
```javascript
const kelas = {
  nama: "TI-2026",
  tampilkan: function() {
    return () => `Nama kelas: ${this.nama}`;
  }
};
const infoKelas = kelas.tampilkan();
console.log(infoKelas()); // Nama kelas: TI-2026
```

## Security and Privacy

Kesalahan umum saat menggunakan `this` meliputi:
1. Menggunakan *arrow function* langsung sebagai metode objek (sehingga `this` tidak merujuk ke objek tersebut).
2. Mengasumsikan `this` selalu merujuk ke objek pemilik, padahal bergantung pada cara fungsi dipanggil.
3. Melupakan perilaku *strict mode* di mana `this` di dalam fungsi biasa menjadi `undefined` dan dapat memicu error saat mengakses properti.

## Technical Summary

- Nilai `this` ditentukan saat fungsi dipanggil, kecuali pada *arrow function* yang mewarisi `this` dari *lexical scope*.
- Prioritas penentuan `this`: `bind()` > `apply()` / `call()` > metode objek > *global scope*.
- Gunakan `globalThis` untuk mengakses objek global secara portabel di berbagai runtime JavaScript.

## Spesifications

- **Bahasa / Standar:** JavaScript (ES5 / ES6 / ES2020)
- **Konsep:** Dynamic `this` Binding, Strict Mode, Lexical `this`, `globalThis`, Precedence

## Compability

| Fitur | Chrome / Edge / Firefox / Safari | Internet Explorer 11 |
| :--- | :--- | :--- |
| `this`, *strict mode*, `call`/`apply`/`bind` | Didukung | Didukung |
| *Arrow Function* (ES6) | Didukung | Tidak Didukung |
| `globalThis` (ES2020) | Didukung | Tidak Didukung |

## Reference

- W3Schools. (n.d.). *The JavaScript this Keyword*. W3Schools Online Web Tutorials. https://www.w3schools.com/js/js_function_this.asp
- MDN Web Docs. (n.d.). *this*. Mozilla. https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this
