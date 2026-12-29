---
date: 2026-12-26T15:55:00+07:00
title: "JavaScript String Search"
group: "JavaScript"
sorts: 162
terms: "programing"
owner: Amelia Rizkitha Lathifah
description: "Documentation and paraphrased explanation of JavaScript string search methods including indexOf, lastIndexOf, search, match, matchAll, includes, startsWith, and endsWith with 5 custom code examples."
---

## General

Dalam JavaScript, terdapat berbagai metode bawaan untuk mencari posisi, memeriksa keberadaan, atau mencocokkan pola teks (baik berupa string biasa maupun *Regular Expression*) di dalam sebuah string. Perlu diingat bahwa JavaScript menghitung posisi indeks karakter mulai dari **0** (`0` adalah karakter pertama, `1` adalah karakter kedua, dan seterusnya).

Meskipun `indexOf()` dan `search()` terlihat mirip, keduanya memiliki perbedaan utama: `search()` **tidak dapat** menerima parameter kedua (posisi awal pencarian), sedangkan `indexOf()` **tidak dapat** menerima pola pencarian tingkat lanjut (*Regular Expression*).

## Attribute

- `indexOf(str, start)` : Mengembalikan indeks kemunculan **pertama** teks yang dicari, atau `-1` jika tidak ditemukan.
- `lastIndexOf(str, start)` : Mengembalikan indeks kemunculan **terakhir** teks yang dicari (pencarian mundur dari kanan ke kiri), atau `-1` jika tidak ditemukan.
- `search(str/regex)` : Mencari string atau *Regular Expression* dan mengembalikan posisi indeks kecocokan pertama.
- `match(str/regex)` : Mengembalikan array berisi hasil pencocokan string atau *Regular Expression* (tambahkan *flag* `g` untuk pencarian global dan `i` agar tidak peka huruf besar/kecil).
- `matchAll(str/regex)` : Fitur ES2020 yang mengembalikan *iterator* berisi semua hasil kecocokan (jika memakai RegExp, wajib menyertakan *flag* `g`).
- `includes(str, start)` : Fitur ES6 yang mengembalikan `true` jika string mengandung teks tertentu (*case-sensitive*).
- `startsWith(str, start)` : Fitur ES6 yang mengembalikan `true` jika string diawali dengan teks tertentu (*case-sensitive*).
- `endsWith(str, length)` : Fitur ES6 yang mengembalikan `true` jika string diakhiri dengan teks tertentu (*case-sensitive*).

## Example

Berikut adalah 5 contoh kode orisinal implementasi **JavaScript String Search** di luar contoh bawaan W3Schools (*locate*, *John*, *ain/SPAIN*, *Cats*, dan *Hello world*).

#### code snipet 1 — `indexOf()` dan `lastIndexOf()`
Mencari posisi pertama dan terakhir kata `"kode"` dalam kalimat:
```javascript
const kalimat = "Belajar kode itu mudah jika sering latihan kode.";
console.log(kalimat.indexOf("kode"));     // 8
console.log(kalimat.lastIndexOf("kode")); // 43
console.log(kalimat.indexOf("php"));      // -1
```

#### code snipet 2 — `search()` dengan Regular Expression
Mencari posisi kata `"kampus"` tanpa mempedulikan huruf besar/kecil:
```javascript
const info = "Jadwal kuliah di KAMPUS dimulai pukul 08.00.";
const posisi = info.search(/kampus/i);
console.log("Ditemukan di indeks:", posisi); // 17
```

#### code snipet 3 — `match()` dan `matchAll()`
Mengambil semua kemunculan kata `"web"` secara global dan *case-insensitive*:
```javascript
const teks = "Belajar Web dasar dan WEB lanjutan sangat seru.";
console.log(teks.match(/web/gi)); // ["Web", "WEB"]

const hasilSemua = [...teks.matchAll(/web/gi)];
console.log("Total ditemukan:", hasilSemua.length); // 2
```

#### code snipet 4 — `includes()` untuk Validasi Teks
Memeriksa apakah alamat email mengandung domain kampus:
```javascript
const email = "amelia@kampus.ac.id";
console.log(email.includes("@kampus.ac.id")); // true
console.log(email.includes("gmail"));         // false
```

#### code snipet 5 — `startsWith()` dan `endsWith()`
Memeriksa awalan kode produk dan ekstensi nama file:
```javascript
const file = "laporan_tugas.pdf";
console.log(file.startsWith("laporan")); // true
console.log(file.endsWith(".pdf"));      // true
console.log(file.endsWith(".docx"));     // false
```

## Security and Privacy

Saat menggunakan metode pencarian berbasis *Regular Expression* (`search()`, `match()`, `matchAll()`) dengan input langsung dari pengguna, berhati-hatilah terhadap potensi *ReDoS (Regular Expression Denial of Service)*. Selain itu, metode `includes()`, `startsWith()`, dan `endsWith()` bersifat *case-sensitive* sehingga input sebaiknya dinormalisasi (misalnya dengan `.toLowerCase()`) saat melakukan validasi teks.

## Technical Summary

- Indeks string di JavaScript dimulai dari `0`.
- Gunakan `indexOf()`/`lastIndexOf()` jika membutuhkan parameter posisi awal pencarian.
- Gunakan `search()`, `match()`, atau `matchAll()` jika membutuhkan pencocokan pola *Regular Expression*.
- Gunakan `includes()`, `startsWith()`, dan `endsWith()` untuk pengecekan nilai boolean (`true`/`false`) yang lebih bersih dan mudah dibaca.

## Spesifications

- **Bahasa / Standar:** JavaScript (ES5 / ES6 / ES2020)
- **Case Sensitivity:** Peka huruf besar/kecil secara default kecuali menggunakan RegExp dengan *flag* `i`

## Compability

| Fitur / Metode | Chrome / Edge / Firefox / Safari | Internet Explorer 11 |
| :--- | :--- | :--- |
| `indexOf()`, `lastIndexOf()`, `search()`, `match()` | Didukung | Didukung |
| `includes()`, `startsWith()`, `endsWith()` (ES6) | Didukung | Tidak Didukung |
| `matchAll()` (ES2020) | Didukung | Tidak Didukung |

## Reference

- W3Schools. (n.d.). *JavaScript String Search*. W3Schools Online Web Tutorials. https://www.w3schools.com/js/js_string_search.asp
- MDN Web Docs. (n.d.). *String*. Mozilla. https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String
