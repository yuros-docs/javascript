---
date: 2026-12-28T18:07:00+07:00
title: "JavaScript Array const"
group: "JS Arrays"
sorts: 8
terms: "programming"
owner: Safarah Nadia Shifa
description: "Understanding how the const keyword works with JavaScript arrays, including constant references versus mutable elements."
---

## General
Banyak pemula mengira mendeklarasikan array dengan `const` berarti isi array tersebut terkunci permanen. Padahal, di JavaScript `const` hanya mengunci **referensi** variabelnya, bukan isi di dalam array tersebut.

Artinya, kita tidak bisa mengganti variabel tersebut dengan array baru (`cars = [...]` akan error), tetapi kita tetap bebas mengubah elemen di dalamnya, menambah elemen baru dengan `.push()`, atau menghapus elemen dengan `.pop()`.

## Attribute
- **Tidak dapat di-reassign**: Menugaskan ulang array baru ke variabel `const` akan menghasilkan `TypeError`.
- **Isi tetap bisa diubah**: Elemen array dapat diperbarui, ditambah, maupun dihapus.
- **Wajib diinisialisasi**: Array dengan `const` harus langsung diberi nilai saat dideklarasikan.
- **Block Scope**: Sama seperti `let`, `const` hanya berlaku di dalam blok `{ ... }` tempat ia dibuat.

## Example

### Code Snippet 1
Mengubah elemen di dalam array `const`.
```javascript
const mobil = ["Toyota", "Honda", "Suzuki"];
mobil[0] = "Daihatsu";
console.log(mobil);
```

### Code Snippet 2
Menambahkan elemen baru menggunakan `.push()`.
```javascript
const buah = ["Apel", "Jeruk"];
buah.push("Mangga");
console.log(buah);
```

### Code Snippet 3
Contoh error jika mencoba menetapkan ulang array baru.
```javascript
const warna = ["Merah", "Biru"];
// Baris di bawah akan memicu TypeError:
// warna = ["Hijau", "Kuning"];
console.log(warna);
```

### Code Snippet 4
Perbedaan referensi pada `const` di dalam block scope berbeda.
```javascript
const angka = [1, 2, 3];
{
  const angka = [4, 5, 6];
  console.log("Dalam:", angka);
}
console.log("Luar:", angka);
```

### Code Snippet 5
Jika benar-benar ingin membekukan isi array, gunakan `Object.freeze()`.
```javascript
const beku = Object.freeze(["A", "B", "C"]);
// Perubahan tidak akan diterapkan pada mode strict
console.log(beku);
```

## Security and Privacy
Menggunakan `const` sebagai pilihan utama untuk array mencegah bug akibat variabel daftar data secara tidak sengaja tertimpa oleh tipe data lain (misalnya menjadi `null` atau string). Jika data array berasal dari konfigurasi sensitif dan tidak boleh dimutasi oleh bagian kode lain, kombinasikan dengan `Object.freeze()`.

## Technical Summary
Saat JavaScript membuat array dengan `const`, variabel hanya menyimpan alamat memori (pointer) menuju objek array di heap. Oleh sebab itu, operasi mutasi seperti `push()`, `pop()`, atau `splice()` tetap berhasil karena alamat memori utamanya tidak berubah.

## Specifications
- **Standar**: ECMAScript 2015 (ES6)
- **Lingkup**: Block scope (`{ ... }`)
- **Mutabilitas elemen**: Mutable secara bawaan
- **Re-assignment variabel**: Dilarang (`TypeError`)

## Compatibility

| Browser / Runtime | Status Dukungan | Versi Minimal |
| --- | --- | --- |
| Chrome | Didukung penuh | Chrome 49+ |
| Firefox | Didukung penuh | Firefox 36+ |
| Edge | Didukung penuh | Edge 12+ |
| Safari | Didukung penuh | Safari 10+ |
| Node.js | Didukung penuh | Node 6+ |

## Reference
- MDN Web Docs. (n.d.). *const—JavaScript*. Retrieved December 28, 2026, from https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/const
- W3Schools. (n.d.). *JavaScript array const*. Retrieved December 28, 2026, from https://www.w3schools.com/js/js_array_const.asp
