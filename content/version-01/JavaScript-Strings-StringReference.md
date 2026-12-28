---
date: 2026-12-28T23:01:00+07:00
title: "JavaScript String Reference"
group: "JavaScript"
sorts: 161
terms: "programming"
owner: "Lulu Nafhisa Lauda"
description: "A complete reference guide for JavaScript String properties and methods, including examples of how to inspect, search, and manipulate text strings."

---
## General
Dalam JavaScript, **String** digunakan untuk menyimpan dan memanipulasi data berbentuk teks. `JavaScript String Reference` berisi kumpulan properti dan metode bawaan (*built-in*) yang dapat digunakan pada nilai string untuk mengetahui panjang teks, mencari karakter atau kata tertentu, memotong teks, mengubah huruf besar/kecil, serta menggabungkan string.
## Attribute
Berikut adalah aturan dan cara kerja utama pada properti serta metode String di JavaScript:
1. **Immutable (Tidak Dapat Diubah Secara Langsung)**
   Seluruh metode string di JavaScript tidak mengubah string aslinya, melainkan selalu mengembalikan string baru.
2. **Berbasis Indeks Nol (`0`-based)**
   Posisi karakter di dalam string dihitung mulai dari indeks `0` untuk karakter pertama, `1` untuk karakter kedua, dan seterusnya.
3. **Properti `length`**
   `length` adalah properti (bukan metode, sehingga tanpa tanda kurung `()`) yang mengembalikan jumlah total karakter di dalam string termasuk spasi.
   
## Example
Berikut adalah 5 contoh kode JavaScript yang mendemonstrasikan penggunaan *String Reference* beserta output-nya:

### code snipet 1
Menghitung panjang string menggunakan properti `length`:
```javascript
let company = "Daydream Inc";
console.log(company.length);
```
**Output:**
```text
13
```

### code snipet 2
Mengambil karakter pada indeks tertentu menggunakan `charAt()` dan `at()`:
```javascript
let employee = "Kim Soleum";
console.log(employee.charAt(0));
console.log(employee.at(-1));
```

**Output:**
```text
K
m
```

### code snipet 3
Mencari posisi indeks dari sebuah substring menggunakan `indexOf()` dan memeriksa keberadaan teks dengan `includes()`:
```javascript
let log = "Agent Grapes ditugaskan di Hyunmoo Team 1";
console.log(log.indexOf("Grapes"));
console.log(log.includes("Hyunmoo"));
```

**Output:**
```text
6
true
```

### code snipet 4
Mengubah format huruf menjadi huruf kapital atau huruf kecil dengan `toUpperCase()` dan `toLowerCase()`:
```javascript
let warning = "Beware of serial killers";
console.log(warning.toUpperCase());
console.log(warning.toLowerCase());
```

**Output:**
```text
BEWARE OF SERIAL KILLERS
beware of serial killers
```

### code snipet 5
Memotong bagian teks dengan `slice()` dan mengganti teks dengan `replace()`:
```javascript
let squad = "Agent Choi, Agent Bronze, Agent Grapes";
console.log(squad.slice(12, 24));
console.log(squad.replace("Agent Bronze", "Lee Gyeol"));
```

**Output:**
```text
Agent Bronze
Agent Choi, Lee Gyeol, Agent Grapes
```

## Security and Privacy
Saat menampilkan string yang berasal dari input pengguna ke dalam halaman web (HTML), hindari menyisipkannya langsung menggunakan `innerHTML` tanpa sanitasi karena dapat membuka celah serangan *Cross-Site Scripting* (XSS). Gunakan `textContent` untuk merender teks biasa secara aman.

## Technical Summary
Pada JavaScript, string dapat dideklarasikan sebagai tipe primitif menggunakan tanda kutip tunggal (`'...'`), ganda (`"..."`), atau *template literals* (`` `...` ``). Ketika metode atau properti diakses pada string primitif, JavaScript secara otomatis membungkusnya sementara menjadi objek `String` agar seluruh metode di `String.prototype` dapat digunakan.

## Spesifications
| Properti / Metode | Fungsi / Perilaku |
| :--- | :--- |
| `length` | Mengembalikan jumlah karakter dalam string |
| `charAt(index)` | Mengembalikan karakter pada indeks tertentu |
| `indexOf(searchValue)` | Mengembalikan indeks kemunculan pertama dari teks yang dicari |
| `includes(searchValue)` | Memeriksa apakah teks tertentu ada di dalam string (`true`/`false`) |
| `slice(start, end)` | Mengekstrak bagian string dan mengembalikannya sebagai string baru |
| `replace(search, new)` | Mengganti nilai teks yang cocok dengan nilai baru |
| `toUpperCase()` / `toLowerCase()` | Mengubah string menjadi huruf besar atau huruf kecil seluruhnya |

## Compability
| Fitur / Metode | Chrome | Edge | Firefox | Safari | Node.js |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `length`, `charAt()`, `indexOf()`, `slice()` | Didukung | Didukung | Didukung | Didukung | Didukung |
| `includes()` (ES6) | Didukung (41+) | Didukung (12+) | Didukung (40+) | Didukung (9+) | Didukung (4.0+) |
| `at()` (ES2022) | Didukung (92+) | Didukung (92+) | Didukung (90+) | Didukung (15.4+) | Didukung (16.6+) |

## Reference
- W3Schools. (n.d.). *JavaScript String Reference*. Retrieved December 28, 2026, from https://www.w3schools.com/jsref/jsref_obj_string.asp
- MDN Web Docs. (n.d.). *String*. Retrieved December 28, 2026, from https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String
