---
date: 2026-12-26T04:33:00+07:00
title: "JS Loops - JS Break"
group: "javascript"
sorts: 89
terms: "programming"
owner: Noya Shafana Meshia Ave
description: "Documentation on terminating JavaScript loops using break and labels, including applications in for loops, while loops, array searching, accumulation, and nested loops."

---

## General

**JS Loops - JS Break** menguji pemahaman penggunaan pernyataan `break` dalam bahasa pemrograman JavaScript melalui lima latihan kode. Peserta diminta menghentikan proses perulangan `for` dan `while`, melakukan pencarian elemen dalam array, menghentikan akumulasi berdasarkan kondisi tertentu, serta mengakhiri perulangan bersarang (*nested loop*) menggunakan label. Pernyataan `break` digunakan untuk menghentikan perulangan secara langsung ketika kondisi yang ditentukan terpenuhi. Hasil setiap latihan ditampilkan menggunakan fungsi `console.log()`.

## Attribute

- **Judul Halaman:** JS Loops - JS Break
- **Bahasa Pemrograman:** JavaScript
- **Topik Utama:** Penghentian perulangan menggunakan `break` dan label.
- **Pernyataan:** `break`
- **Struktur Perulangan:** `for`, `while`, dan nested loop.
- **Label:** `label:` dan `break label;`.
- **Operator Perbandingan:** `===`, `>`, `<=`, `>=`, `&&`.
- **Fungsi Output:** `console.log()`.
- **Kata Kunci:** JavaScript Loops, Break Statement, Labeled Statement, Loop Control.
- **Penulis / Penguji:** Noya Shafana Meshia Ave
- **Tanggal Pembaruan:** 2026-12-26
- **Format Keluaran:** Markdown (`.md`) dengan blok kode dan blok **Output**.

## Example

### code snippet 1

Penerapan pernyataan `break` pada perulangan `for` untuk menghentikan proses ketika nilai variabel mencapai angka 5:

```javascript
for (let i = 1; i <= 10; i++) {
    if (i === 5) break;
    console.log(i);
}
```

**Output**

```text
1
2
3
4
```

### code snippet 2

Penerapan pernyataan `break` pada perulangan `while` untuk menghentikan proses ketika nilai variabel mencapai angka 6:

```javascript
let i = 10;

while (i > 0) {
    if (i === 6) break;
    console.log(i);
    i--;
}
```

**Output**

```text
10
9
8
7
```

### code snippet 3

Penerapan pernyataan `break` untuk menghentikan pencarian elemen dalam array ketika buah Mangga ditemukan:

```javascript
const buah = ["Apel", "Jeruk", "Mangga", "Pisang"];

for (let i = 0; i < buah.length; i++) {
    console.log("Memeriksa: " + buah[i]);

    if (buah[i] === "Mangga") {
        console.log("Mangga ditemukan!");
        break;
    }
}
```

**Output**

```text
Memeriksa: Apel
Memeriksa: Jeruk
Memeriksa: Mangga
Mangga ditemukan!
```

### code snippet 4

Penerapan pernyataan `break` untuk menghentikan akumulasi penjumlahan ketika total mencapai atau melebihi nilai 15:

```javascript
let total = 0;

for (let i = 1; i <= 10; i++) {
    total += i;
    console.log("Total: " + total);

    if (total >= 15) break;
}
```

**Output**

```text
Total: 1
Total: 3
Total: 6
Total: 10
Total: 15
```

### code snippet 5

Penerapan label `luar` dan pernyataan `break luar;` untuk menghentikan perulangan luar dan dalam secara bersamaan pada nested loop:

```javascript
luar: for (let i = 1; i <= 3; i++) {
    for (let j = 1; j <= 3; j++) {
        if (i === 2 && j === 2) break luar;

        console.log("i=" + i + ", j=" + j);
    }
}
```

**Output**

```text
i=1, j=1
i=1, j=2
i=1, j=3
i=2, j=1
```

## Security and Privacy

Pastikan kondisi penghentian perulangan terdefinisi dengan baik agar tidak terjadi *infinite loop* yang dapat menghabiskan sumber daya dan menurunkan ketersediaan aplikasi. Penggunaan `break` juga perlu disesuaikan dengan logika program agar proses berhenti pada kondisi yang tepat.

## Technical Summary

JavaScript menyediakan pernyataan `break` untuk menghentikan eksekusi perulangan secara langsung ketika kondisi tertentu terpenuhi. Pernyataan ini dapat digunakan pada perulangan `for`, `while`, dan perulangan bersarang. Dengan menggunakan label, seperti `luar:`, pernyataan `break luar;` dapat menghentikan perulangan luar secara langsung, bukan hanya perulangan terdekat. Operator perbandingan ketat `===` digunakan untuk membandingkan nilai dan tipe data tanpa melakukan konversi tipe secara otomatis. Fungsi `console.log()` digunakan untuk menampilkan hasil ke konsol.

## Specifications

- **Bahasa:** JavaScript
- **Runtime:** ECMAScript
- **Lingkungan Eksekusi:** Browser dan Node.js
- **Struktur Perulangan:** `for`, `while`, nested loop.
- **Pernyataan Kontrol:** `break`.
- **Label:** `label:` dan `break label;`.
- **Operator Perbandingan:** `===`, `>`, `<=`, `>=`.
- **Operator Logika:** `&&`.
- **Fungsi Output:** `console.log()`.
- **Konsep:** Loop Control dan Labeled Statements.

## Compatibility

| Teknologi / Target | Tingkat Kompatibilitas | Catatan |
|---|---|---|
| ECMAScript 5 (ES5) | Didukung | Pernyataan `break` dan label tersedia. |
| ECMAScript 6+ (ES6+) | Didukung | Mendukung penggunaan `break` pada struktur perulangan modern. |
| Browser Modern | Didukung | Dapat dijalankan melalui JavaScript Console maupun halaman web. |
| Node.js | Didukung | Dapat dijalankan melalui runtime JavaScript Node.js. |

## Reference

- MDN Web Docs. (n.d.). *break*. https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/break
- W3Schools. (n.d.). *JavaScript break*. https://www.w3schools.com/js/js_break.asp
