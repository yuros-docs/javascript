---
date: 2026-12-27T15:19:00+07:00
title: "JavaScript RegExp Methods"
group: "JavaScript"
sorts: 143
terms: "programing"
owner: Aisha Kamila
description: "Complete reference documentation on the methods, properties, and String methods for Regular Expression (RegExp) objects in JavaScript."
---

## General
Objek **RegExp** (*Regular Expression*) dalam JavaScript menyediakan sekumpulan metode dan properti untuk melakukan pencarian pola, pencocokan teks, penggantian karakter, serta pemisahan *string* secara fleksibel. Referensi ini (diperbarui Juli 2025) mencakup metode dan properti bawaan objek `RegExp` (mulai dari fitur dasar hingga penambahan ECMAScript terbaru seperti `hasIndices`, `unicodeSets`, dan `escape()`), serta metode pada objek `String` yang dapat menerima parameter ekspresi reguler[cite: 12].

## Attribute
Berikut adalah daftar lengkap properti, metode `RegExp`, serta metode `String` terkait:

- **Properti & Metode `RegExp` (Complete RegExp Reference)**
  - `compile()`: Mengompilasi sebuah *regular expression* (*Deprecated* / usang).
  - `constructor`: Mengembalikan fungsi yang membuat prototipe `RegExp`.
  - `dotAll`: Mengembalikan `true` jika *flag* `s` diaktifkan dalam ekspresi (baru pada 2018).
  - `escape()`: Mengembalikan *string* di mana karakter-karakter khusus sintaks *regular expression* telah di-*escape* (baru pada 2025).
  - `exec()`: Mengembalikan *array* hasil untuk sebuah kecocokan (*match*) di dalam *string*.
  - `flags`: Mengembalikan *modifier* atau *flag* yang diatur dalam ekspresi (baru pada 2015).
  - `global`: Mengembalikan `true` jika *flag* `g` diaktifkan dalam ekspresi.
  - `hasIndices`: Mengembalikan `true` jika *flag* `d` diaktifkan (baru pada 2022).
  - `ignoreCase`: Mengembalikan `true` jika *flag* `i` diaktifkan.
  - `lastIndex`: Menentukan indeks posisi untuk memulai pencarian kecocokan berikutnya.
  - `multiline`: Mengembalikan `true` jika *modifier* `m` diaktifkan.
  - `source`: Mengembalikan teks dari pola `RegExp`.
  - `sticky`: Mengembalikan `true` jika *flag* `y` diaktifkan (baru pada 2015).
  - `test()`: Menguji adanya kecocokan di dalam *string*; mengembalikan `true` atau `false`.
  - `toString()`: Mengembalikan nilai *string* dari *regular expression*.
  - `unicode`: Mengembalikan `true` jika *flag* `u` diaktifkan (baru pada 2015).
  - `unicodeSets`: Mengembalikan `true` jika *flag* `v` diaktifkan (ES2024).
- **Metode `String` untuk `RegExp` (RegExp String Methods)**
  - `match(regexp)`: Mengembalikan *array* berisi hasil pencocokan.
  - `matchAll(regexp)`: Mengembalikan sebuah *iterator* berisi seluruh hasil pencocokan.
  - `replace(regexp, s)`: Mengembalikan *string* baru dengan mengganti kecocokan.
  - `replaceAll(regexp, s)`: Mengembalikan *string* baru dengan mengganti semua kecocokan.
  - `search(regexp)`: Mengembalikan indeks dari kecocokan pertama.
  - `split(regexp)`: Memisahkan *string* berdasarkan pola dan mengembalikan *array* hasil[cite: 12].

## Security and Privacy
- **Pencegahan Injeksi Pola (`escape()`)**: Gunakan metode `RegExp.escape()` (fitur 2025) saat menyisipkan input dinamis dari pengguna ke dalam pola `RegExp` agar karakter khusus tidak dieksekusi sebagai operator sintaks yang dapat mengubah logika pencarian atau memicu celah keamanan[cite: 12].
- **Hindari Metode Usang**: Metode `compile()` sudah berstatus *deprecated* dan tidak disarankan untuk digunakan pada aplikasi modern demi menjaga stabilitas dan keamanan kode[cite: 12].
- **Mitigasi ReDoS (*Regular Expression Denial of Service*)**: Hati-hati saat menulis pola kompleks yang dijalankan melalui `exec()`, `test()`, atau `matchAll()` terhadap input pengguna yang panjang, karena *backtracking* berlebih dapat membebani CPU.
- **Privasi Data**: Operasi `RegExp` dilakukan sepenuhnya di memori lokal *engine* JavaScript tanpa mengirim data keluar, namun pastikan tidak mencampurkan informasi sensitif ke dalam log hasil `match()`.

## Technical Summary
Secara teknis, `RegExp` di JavaScript mendukung beragam *flag* yang mengubah perilaku pencocokan mesin (*regex engine*), mulai dari `g` (*global*), `i` (*ignoreCase*), `m` (*multiline*), `s` (*dotAll*), `u` (*unicode*), `y` (*sticky*), `d` (*hasIndices*), hingga `v` (*unicodeSets* pada ES2024). Pada metode *stateful* seperti `exec()` dan `test()` dengan *flag* `g` atau `y`, properti `lastIndex` akan otomatis diperbarui setelah setiap pencarian untuk melacak indeks awal pencocokan berikutnya. Selain itu, metode pada prototipe `String` seperti `match()`, `matchAll()`, `replace()`, `replaceAll()`, `search()`, dan `split()` menyediakan antarmuka yang lebih deklaratif untuk memanipulasi teks berbasis pola[cite: 12].

## Spesifications
- **Bahasa Pemrograman**: JavaScript (ECMAScript)
- **Versi Revisi Referensi**: Juli 2025
- **Standar ECMAScript Terkait**:
  - ES2015 (ES6): `flags`, `sticky`, `unicode`
  - ES2018: `dotAll`
  - ES2022: `hasIndices`
  - ES2024: `unicodeSets`
  - ES2025: `escape()`
- **Status Metode Khusus**: `compile()` (*Deprecated*)[cite: 12]

## Compability

| Teknologi / Standar | Tingkat Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| **ECMAScript 5 (ES5) ke Bawah** | Parsial | Mendukung metode dasar (`exec()`, `test()`, `source`, `global`, `ignoreCase`, `multiline`, `lastIndex`), namun belum mendukung fitur 2015+. |
| **ECMAScript 2015 – 2022** | Tinggi | Mendukung `flags`, `sticky`, `unicode` (2015), `dotAll` (2018), dan `hasIndices` (2022). |
| **ECMAScript 2024 – 2025 (Browser Modern & Node.js Terbaru)** | Penuh (100%) | Mendukung seluruh referensi termasuk `unicodeSets` (*flag* `v`) dan `RegExp.escape()`. |
| **RegExp Engine Bahasa Lain (Python / Java / Rust)** | Parsial | Konsep dasar pola mirip, namun beberapa properti dan metode seperti `lastIndex`, `matchAll()`, dan *flag* `d`/`v` spesifik pada JavaScript. |

## Reference
- Mozilla Developer Network (MDN). (n.d.). *RegExp - JavaScript*. MDN Web Docs. https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/RegExp
- W3Schools. (2025). *JavaScript RegExp Reference*. W3Schools Online Web Tutorials. https://www.w3schools.com/jsref/jsref_obj_regexp.asp
