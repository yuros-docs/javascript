---
date: 2026-12-26T22:01:00+07:00
title: "JavaScript Destructuring"
group: "JavaScript"
sorts: 12
terms: "programing"
owner: Amelia Rizkitha Lathifah
description: "Documentation and paraphrased explanation of JavaScript Destructuring assignment syntax for objects, arrays, strings, maps, default values, aliases, rest properties, and variable swapping with 5 custom code examples."
---

## General

**Destructuring Assignment Syntax** adalah fitur dalam JavaScript yang memungkinkan kita membongkar (*unpack*) properti dari **objek** atau nilai dari **array/iterable** (seperti *String* dan *Map*) langsung ke dalam variabel-variabel terpisah.

Proses *destructuring* bersifat **non-destructive**, artinya objek atau array asli tidak akan berubah. Pada *object destructuring*, urutan properti tidak menjadi masalah karena pencocokan dilakukan berdasarkan nama properti.

## Attribute

- `{ a, b } = obj` : *Object Destructuring* untuk mengekstrak properti objek ke variabel.
- `{ a = defaultVal }` : Memberikan **nilai default** jika properti yang diambil tidak ada (`undefined`).
- `{ prop: aliasName }` : Memberikan **nama alias** baru pada variabel hasil ekstraksi properti.
- `[ a, b ] = arr` : *Array Destructuring* atau *String Destructuring* berdasarkan posisi indeks.
- `[ a, , b ] = arr` : Melewati (*skipping*) elemen array tertentu menggunakan koma berlebih.
- `{ [0]: a, [2]: b } = arr` : Mengambil nilai array dari lokasi indeks spesifik.
- `...rest` : *Rest Property* untuk menampung sisa elemen ke dalam array baru (harus diletakkan di paling akhir).
- `[a, b] = [b, a]` : Menukar (*swapping*) nilai dua variabel tanpa variabel sementara.

## Example

Berikut adalah 5 contoh kode orisinal implementasi **JavaScript Destructuring** di luar contoh bawaan W3Schools (*John Doe*, *W3Schools*, *Bananas/Oranges/Apples/Mangos*, dan *10..70*).

#### code snipet 1 — Object Destructuring, Default Value & Alias
Mengekstrak data produk dengan urutan bebas, nilai default `stok`, dan alias `harga`:
```javascript
const produk = { nama: "Keyboard Mekanik", harga: 450000 };
const { harga: nominal, nama, stok = 0 } = produk;

console.log(`${nama} - Rp${nominal} (Stok: ${stok})`);
// Keyboard Mekanik - Rp450000 (Stok: 0)
```

#### code snipet 2 — String Destructuring
Membongkar karakter individual dari sebuah kode verifikasi:
```javascript
const kode = "AB12";
const [huruf1, huruf2, angka1, angka2] = kode;

console.log(huruf1, huruf2, angka1, angka2); // A B 1 2
```

#### code snipet 3 — Array Destructuring (Skip & Rest)
Melewati elemen kedua dan menyimpan sisa jadwal ke dalam array `jadwalSisa`:
```javascript
const jadwal = ["Senin", "Selasa", "Rabu", "Kamis", "Jumat"];
const [hariPertama, , hariKetiga, ...jadwalSisa] = jadwal;

console.log(hariPertama); // Senin
console.log(hariKetiga);  // Rabu
console.log(jadwalSisa);  // ["Kamis", "Jumat"]
```

#### code snipet 4 — Destructuring `Map`
Mengambil pasangan *key* dan *value* langsung di dalam perulangan `for...of`:
```javascript
const skorTim = new Map([
  ["Garuda", 85],
  ["Elang", 90],
  ["Rajawali", 78]
]);

for (const [tim, skor] of skorTim) {
  console.log(`Tim ${tim} memperoleh skor ${skor}`);
}
```

#### code snipet 5 — Menukar Nilai Variabel (*Swapping*)
Menukar posisi nilai dua variabel skor dalam satu baris:
```javascript
let juara1 = "Citra";
let juara2 = "Deni";

[juara1, juara2] = [juara2, juara1];
console.log("Juara 1:", juara1); // Deni
console.log("Juara 2:", juara2); // Citra
```

## Security and Privacy

Saat melakukan *destructuring* pada objek yang berasal dari API atau input eksternal, pastikan objek tersebut tidak bernilai `null` atau `undefined` untuk menghindari error `TypeError`. Gunakan nilai default (*default values*) agar program tidak mengalami kegagalan saat properti opsional tidak tersedia.

## Technical Summary

- *Destructuring* tidak mengubah struktur atau isi objek/array asli (*non-destructive*).
- *Object destructuring* mencocokkan **nama properti** (urutan bebas), sedangkan *array destructuring* mencocokkan **posisi indeks**.
- Dapat diterapkan pada semua objek *iterable* di JavaScript termasuk *Array*, *String*, dan *Map*.

## Spesifications

- **Bahasa / Standar:** JavaScript (ES6 / ECMAScript 2015+)
- **Konsep:** Destructuring Assignment, Alias, Default Values, Rest Property

## Compability

| Browser / Runtime | Status Kompatibilitas |
| :--- | :--- |
| Chrome / Edge / Firefox / Safari | Didukung penuh |
| Node.js | Didukung penuh |
| Internet Explorer 11 | Tidak Didukung |

## Reference

- W3Schools. (n.d.). *JavaScript Destructuring*. W3Schools Online Web Tutorials. https://www.w3schools.com/js/js_destructuring.asp
- MDN Web Docs. (n.d.). *Destructuring assignment*. Mozilla. https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Destructuring_assignment
