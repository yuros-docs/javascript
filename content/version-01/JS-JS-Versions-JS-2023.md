---
date: 2026-12-24T09:00:00+07:00
title: "JavaScript 2023"
group: "JavaScript"
sorts: 189
terms: "programing"
owner: Insan Muliananda Hafiizh
description: "Overview of ECMAScript 2023 array methods that avoid mutating original arrays, complete with five additional examples."
---

# JavaScript Versions 2023

## General
Halaman JavaScript 2023 (ES14) membahas fitur-fitur baru yang hadir pada standar ECMAScript 2023, seperti metode penyalinan array non-destruktif (`toSorted()`, `toReversed()`, `toSpliced()`, `with()`) serta pencarian array dari akhir (`findLast()` dan `findLastIndex()`).

## Attributes
| Fitur / Metode | Pengertian |
|---|---|
| `toSorted()` | Mengembalikan salinan array baru yang sudah diurutkan tanpa mengubah array asli |
| `toReversed()` | Mengembalikan salinan array baru dengan urutan terbalik tanpa mengubah array asli |
| `toSpliced()` | Mengembalikan salinan array baru setelah menambah/menghapus elemen tanpa mengubah array asli |
| `with()` | Mengembalikan salinan array baru dengan nilai pada indeks tertentu diganti tanpa mengubah array asli |
| `findLast()` | Mencari elemen terakhir dalam array yang memenuhi kondisi tertentu |
| `findLastIndex()` | Mencari indeks elemen terakhir dalam array yang memenuhi kondisi tertentu |

## Examples

### Mengubah Urutan atau Isi Array Tanpa Mengubah Array Asli (ES2023)
Metode seperti `toSorted()`, `toReversed()`, dan `with()` membuat array baru sehingga data asli tetap aman tidak berubah.

#### Contoh asli
```javascript
const months = ["Jan", "Feb", "Mar", "Apr"];
const sorted = months.toSorted();
console.log(sorted);
console.log(months);
```

#### 5 contoh tambahan
**1.**
```javascript
const nilai = [85, 70, 95, 80];
const urutNilai = nilai.toSorted((a, b) => a - b);
console.log(urutNilai);
console.log(nilai);
```

**2.**
```javascript
const hari = ["Senin", "Selasa", "Rabu"];
const balikHari = hari.toReversed();
console.log(balikHari);
console.log(hari);
```

**3.**
```javascript
const warna = ["merah", "hijau", "biru"];
const gantiWarna = warna.with(1, "kuning");
console.log(gantiWarna);
console.log(warna);
```

**4.**
```javascript
const angka = [1, 2, 3, 4];
const ubahAngka = angka.toSpliced(1, 1, 20);
console.log(ubahAngka);
console.log(angka);
```

**5.**
```javascript
const skor = [10, 55, 30, 80, 20];
const terakhirBesar = skor.findLast((item) => item > 50);
console.log(terakhirBesar);
```

## Security and Privacy
Tidak ada dampak langsung terhadap keamanan atau privasi dari penggunaan metode array ES2023. Menggunakan salinan array baru justru membantu mencegah mutasi data yang tidak disengaja pada state aplikasi.

## Technical Summary
Metode `toSorted()`, `toReversed()`, `toSpliced()`, dan `with()` mengalokasikan array baru sehingga menyalin elemen (`O(n)`), sedangkan `findLast()` dan `findLastIndex()` melakukan iterasi mundur dari akhir array.

## Specifications
Bagian dari spesifikasi resmi ECMAScript 2023 (ECMA-262 14th Edition).

## Compatibility
Didukung di browser modern dan versi Node.js/runtime JavaScript yang mendukung standar ES2023; tidak tersedia pada lingkungan JavaScript lama sebelum dukungan ES2023.

## References
W3Schools JavaScript 2023: https://www.w3schools.com/js/js_2023.asp