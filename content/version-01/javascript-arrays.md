---
date: 2026-12-28T12:00:00+07:00
title: "JavaScript Arrays"
group: "JavaScript"
sorts: 9
terms: "programing"
owner: "Davina Shafa Malika"
description: "Creating, accessing, changing, and looping through arrays in JavaScript"
---

## General

**Array** adalah objek khusus untuk menyimpan banyak nilai dalam satu variabel. Elemennya berurutan, diakses lewat indeks yang dimulai dari 0, jumlahnya bisa bertambah atau berkurang, dan tipe datanya boleh berbeda.

### Membuat Array
Cara yang paling disarankan adalah literal `[]`. `new Array()` juga bisa, tetapi biasanya tidak diperlukan.

```javascript
const hewan = ["Kucing", "Ayam", "Ikan"];
```

### Mengakses dan Mengubah
`hewan[0]` mengambil elemen pertama, sedangkan `hewan[hewan.length - 1]` mengambil elemen terakhir. Isi elemen bisa diganti lewat indeksnya.

### Properti, Method, dan Perulangan
`length` memberi panjang array. `push()` menambah elemen di akhir, `sort()` mengurutkan, dan `toString()` mengubah array menjadi teks. Isi array bisa ditelusuri dengan `for` atau `forEach()`.

### Array dan Objek
`typeof` pada array menghasilkan `"object"`. Gunakan array untuk data berurutan dengan indeks angka, dan objek untuk data dengan nama kunci. Mengisi indeks yang terlalu jauh akan meninggalkan celah kosong.

## Attribute

| Informasi | Keterangan |
|---|---|
| Topik | Arrays |
| Bahasa | JavaScript |
| Tingkat | Pemula |
| Prasyarat | Variabel dan perulangan |
| Jalur materi | JS TUTORIAL → JS Arrays → JS Arrays |

## Example

###  code snipet 1: Elemen Pertama dan Terakhir
```javascript
const hari = ["Senin", "Selasa", "Rabu"];
console.log(hari[0]);               // Senin
console.log(hari[hari.length - 1]); // Rabu
```

###  code snipet 2: Menambah Tugas
```javascript
const tugas = ["Matematika"];
tugas.push("Biologi");
console.log(tugas.length);     // 2
console.log(tugas.toString()); // Matematika,Biologi
```

###  code snipet 3: Mengubah dan Mengurutkan
```javascript
const buah = ["mangga", "jeruk", "apel"];
buah[0] = "pisang";
buah.sort();
console.log(buah); // ["apel", "jeruk", "pisang"]
```

###  code snipet 4: Menampilkan Daftar Bernomor
```javascript
const siswa = ["Andi", "Sari"];
siswa.forEach((nama, i) => {
  console.log(`${i + 1}. ${nama}`);
});
// 1. Andi
// 2. Sari
```

###  code snipet 5: Mencari Nilai Tertinggi
```javascript
const nilai = [78, 92, 85];
let tertinggi = nilai[0];

for (let i = 1; i < nilai.length; i++) {
  if (nilai[i] > tertinggi) tertinggi = nilai[i];
}
console.log(tertinggi); // 92
```

## Security and Privacy

- Data pengguna di dalam array pada browser bisa dilihat lewat alat pengembang.
- Saat menampilkan isi array ke halaman, hindari memasukkan input pengguna langsung ke `innerHTML` karena berisiko XSS. Gunakan `textContent`.

## Technical Summary

- `const` mencegah array diganti dengan array lain, tetapi isinya tetap bisa diubah.
- `sort()` mengubah array asli dan secara bawaan mengurutkan sebagai teks. Untuk angka, pakai `sort((a, b) => a - b)`.

## Spesifications

- Bahasa: JavaScript
- Standar: ECMAScript (ECMA-262)
- Pemasangan tambahan: tidak perlu

## Compability

| Teknologi | Dukungan | Keterangan |
|---|---|---|
| Browser modern | Ya | Chrome, Firefox, Edge, Safari |
| Node.js | Ya | Di sisi server |
| TypeScript | Ya | Bisa diberi tipe elemen |
| JSON | Ya | Array bisa diubah ke format JSON |

## Reference

- Mozilla. (n.d.). *Array*. MDN Web Docs. Retrieved December 28, 2026, from https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array
- W3Schools. (n.d.). *JavaScript arrays*. Retrieved December 28, 2026, from https://www.w3schools.com/js/js_arrays.asp
