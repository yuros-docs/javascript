---
date: 2026-12-26T20:17:00+07:00
title: "JavaScript Array Iterations"
group: "JavaScript"
sorts: 4
terms: "programing"
owner: Amelia Rizkitha Lathifah
description: "Documentation and paraphrased explanation of JavaScript array iteration methods including for...of, for...in, forEach, map, flatMap, filter, reduce, reduceRight, every, some, Array.from, keys, entries, with, spread, and rest with 5 custom code examples."
---

## General

Metode iterasi array (*Array Iteration Methods*) di JavaScript beroperasi pada setiap elemen di dalam sebuah array. JavaScript menyediakan tiga pernyataan perulangan dasar (`for...of` yang direkomendasikan untuk mengambil nilai, `for...in` yang mengambil indeks dan kurang disarankan untuk array, serta `forEach()`) beserta berbagai metode fungsional tingkat tinggi untuk memetakan, menyaring, mereduksi, memeriksa kondisi, hingga memanipulasi array secara *immutable* (tanpa mengubah array asli).

## Attribute

- `for...of` : Melakukan iterasi langsung pada **nilai** elemen array (direkomendasikan).
- `for...in` : Melakukan iterasi pada **indeks/properti** (dirancang untuk objek, tidak direkomendasikan untuk array).
- `forEach(callback)` : Menjalankan fungsi *callback* (`value`, `index`, `array`) pada setiap elemen array.
- `map(callback)` : Membuat array baru dengan mentransformasi setiap elemen array asli.
- `flatMap(callback)` : Memetakan setiap elemen lalu meratakan (*flatten*) hasilnya menjadi array satu tingkat (ES2019).
- `filter(callback)` : Membuat array baru berisi elemen yang lolos uji kondisi tertentu.
- `reduce(callback, initial)` : Menggabungkan elemen array dari kiri ke kanan menjadi satu nilai tunggal.
- `reduceRight(callback, initial)` : Sama seperti `reduce()`, tetapi bekerja dari kanan ke kiri.
- `every(callback)` : Mengembalikan `true` jika **semua** elemen lolos uji kondisi.
- `some(callback)` : Mengembalikan `true` jika **minimal satu** elemen lolos uji kondisi.
- `Array.from(iterable, mapFn)` : Membuat array baru dari objek *iterable* atau objek berproperti `length`.
- `keys()` / `entries()` : Mengembalikan *Array Iterator* berisi indeks (`keys()`) atau pasangan `[index, value]` (`entries()`).
- `with(index, value)` : Fitur ES2023 untuk memperbarui elemen di indeks tertentu secara aman tanpa mengubah array asli.
- **Spread (`...`)** : Memecah elemen array menjadi elemen individual (untuk menggabung, menyalin, atau mengirim argumen fungsi).
- **Rest (`...`)** : Mengumpulkan sisa elemen array saat melakukan *destructuring*.

## Example

Berikut adalah 5 contoh kode orisinal implementasi **JavaScript Array Iterations** di luar contoh bawaan W3Schools (*BMW/Volvo/Mini*, *45/4/9/16/25*, *Banana/Orange/Apple/Mango*, dan *Januar/Februar/Mar/April*).

#### code snipet 1 — `for...of` dan `forEach()`
Menampilkan daftar mata kuliah beserta nomor urutnya:
```javascript
const matkul = ["Algoritma", "Basis Data", "Jaringan"];

for (const nama of matkul) {
  console.log("Belajar:", nama);
}

matkul.forEach((nama, idx) => {
  console.log(`${idx + 1}. ${nama}`);
});
```

#### code snipet 2 — `map()` dan `flatMap()`
Memberikan diskon 10% pada harga barang dan memecah pasangan data:
```javascript
const harga = [10000, 20000, 30000];
const hargaDiskon = harga.map(h => h * 0.9);
console.log(hargaDiskon); // [9000, 18000, 27000]

const angka = [1, 2, 3];
const ganda = angka.flatMap(n => [n, n * 100]);
console.log(ganda); // [1, 100, 2, 200, 3, 300]
```

#### code snipet 3 — `filter()` dan `reduce()`
Menyaring nilai ujian yang lulus lalu menghitung totalnya:
```javascript
const nilai = [60, 75, 88, 55, 92];
const lulus = nilai.filter(n => n >= 70);
const totalLulus = lulus.reduce((acc, n) => acc + n, 0);

console.log("Lulus:", lulus);       // [75, 88, 92]
console.log("Total:", totalLulus);  // 255
```

#### code snipet 4 — `every()`, `some()`, dan `Array.from()`
Memeriksa kondisi kelulusan serta mengubah string menjadi array huruf:
```javascript
const skor = [78, 82, 90];
console.log(skor.every(s => s >= 75)); // true
console.log(skor.some(s => s >= 90));  // true

const huruf = Array.from("KODE");
console.log(huruf); // ["K", "O", "D", "E"]
```

#### code snipet 5 — `with()`, Spread (`...`), dan Rest (`...`)
Memperbarui array secara *immutable*, menggabungkan array, dan mengambil sisa elemen:
```javascript
const hari = ["Senin", "Salsa", "Rabu"];
const hariPerbaikan = hari.with(1, "Selasa");
console.log(hariPerbaikan); // ["Senin", "Selasa", "Rabu"]

const timA = ["Amelia", "Budi"];
const timB = ["Citra", "Deni"];
const gabungan = [...timA, ...timB];
const [ketua, ...anggota] = gabungan;

console.log("Ketua:", ketua);     // "Amelia"
console.log("Anggota:", anggota); // ["Budi", "Citra", "Deni"]
```

## Security and Privacy

Metode seperti `map()`, `filter()`, `reduce()`, `entries()`, dan `with()` tidak memodifikasi array asli (*immutable*), sehingga membantu mencegah *bug* efek samping (*side effect*) akibat perubahan data yang tidak disengaja. Selain itu, hindari `for...in` pada array karena dapat ikut mengiterasi properti tambahan pada *prototype* yang bisa menyebabkan perilaku tak terduga.

## Technical Summary

- Gunakan `for...of` atau `forEach()` untuk perulangan sederhana pada array.
- Gunakan `map()`, `filter()`, `reduce()`, `every()`, dan `some()` untuk pengolahan data secara deklaratif tanpa mengubah array asli.
- Manfaatkan `with()` (ES2023) serta operator *Spread*/*Rest* (`...`) untuk manipulasi array yang bersih dan modern.

## Spesifications

- **Bahasa / Standar:** JavaScript (ES5 / ES6 / ES2019 / ES2023)
- **Konsep:** Array Iteration, Immutability, Spread & Rest Syntax

## Compability

| Fitur / Metode | Chrome / Edge / Firefox / Safari | Internet Explorer 11 |
| :--- | :--- | :--- |
| `forEach()`, `map()`, `filter()`, `reduce()`, `every()`, `some()` | Didukung | Didukung |
| `for...of`, `Array.from()`, `keys()`, `entries()`, `...` | Didukung | Tidak Didukung |
| `flatMap()` (ES2019) & `with()` (ES2023) | Didukung | Tidak Didukung |

## Reference

- W3Schools. (n.d.). *JavaScript Array Iterations*. W3Schools Online Web Tutorials. https://www.w3schools.com/js/js_array_iteration.asp
- MDN Web Docs. (n.d.). *Array*. Mozilla. https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array
