---
date: 2026-12-28T07:49:00+07:00
title: "JavaScript Modules Export"
group: "JavaScript"
sorts: 271
terms: "programing"
owner: Aisha Kamila
description: "Documentation on the use of the `export` keyword in JavaScript Modules, covering named exports, default exports, tree-shaking, and combinations of the two."
---

## General
Sebuah modul di JavaScript menggunakan kata kunci `export` untuk membagikan nilai (seperti variabel, fungsi, atau kelas) ke file lain. Satu file modul dapat memiliki banyak **named exports** dan secara opsional memiliki **satu default export**. Fitur ini membantu memisahkan kode ke dalam modul-modul yang terorganisir, mudah dipelihara, serta efisien saat digabungkan oleh *bundler*[cite: 19].

## Attribute
Berikut adalah atribut dan konsep utama dari `export` pada JavaScript Modules:
- **Named Exports**: Memberikan nama spesifik pada setiap item yang diekspor. Item dapat diekspor satu per satu secara langsung (`export const ...`) atau dikumpulkan dalam kurung kurawal `{ }` di bagian bawah file (`export { name, age };`). Saat diimpor, nama harus dibungkus dalam `{ }` dan **harus cocok secara persis** (*name strictness*); kesalahan eja akan memicu error. Cocok untuk modul utilitas/*toolbox* (seperti `math.js`, `stringUtils.js`, `domHelpers.js`, `dateHelpers.js`), proyek besar, serta ketika membutuhkan ketatnya penamaan.
- **Default Exports**: Mengekspor **satu nilai utama** dari sebuah modul (`export default ...`) untuk menegaskan fungsi, kelas, atau nilai utama modul tersebut. Satu file hanya boleh memiliki satu `default export`. Bersifat fleksibel dan bersih karena saat diimpor pengembang bebas menggunakan nama apa pun tanpa kurung kurawal (contoh: `import calc from './calculateSum.js';` atau `import React from 'react';`).
- **Tree-Shaking**: Penggunaan *named exports* memungkinkan *bundler* menghapus kode yang tidak terpakai secara otomatis saat proses *build*.
- **Combining Default + Named**: Sebuah modul dapat menggabungkan satu fungsi utama sebagai `export default` bersama beberapa fungsi pembantu (*helpers*) sebagai *named exports* (diimpor dengan `import parse, { validate, format } from './parser.js';`).
- **Atribut Skrip HTML**: Modul harus dimuat menggunakan tag `<script type="module">`[cite: 19].

## Security and Privacy
- **Enkapsulasi Modul (*Strict Scoping*)**: Nilai, variabel, dan fungsi di dalam file modul tidak otomatis menjadi variabel global; hanya item yang secara eksplisit diberi kata kunci `export` yang dapat diakses dari file lain. Ini mencegah kebocoran data atau modifikasi status yang tidak sah antar bagian aplikasi.
- **Pencegahan Kesalahan Penamaan**: Ketatnya pencocokan nama pada *named exports* meminimalkan risiko *bug* akibat salah ketik (*typo*) atau pemanggilan fungsi yang keliru saat proses integrasi kode tim[cite: 19].
- **Keamanan Sumber Eksternal**: Saat mengimpor modul dari URL eksternal atau jaringan, pastikan sumber tersebut tepercaya dan mendukung kebijakan CORS (*Cross-Origin Resource Sharing*).

## Technical Summary
Secara teknis, `export` dan `import` merupakan bagian dari sistem modul standar ECMAScript (ES Modules). *Named exports* bekerja secara statis sehingga memungkinkan alat *bundler* modern melakukan analisis *tree-shaking* untuk memangkas fungsi yang tidak diimpor dari hasil akhir aplikasi (misalnya saat hanya mengimpor `{ add }` dari `math.js`, maka `PI`, `subtract`, `multiply`, dan `divide` otomatis dibuang)[cite: 19]. Sementara itu, *default export* menyediakan antarmuka tunggal yang ringkas dan umum digunakan oleh berbagai pustaka maupun *framework* untuk mengekspos API utamanya[cite: 19].

## Spesifications
- **Bahasa Pemrograman**: JavaScript (ECMAScript / ES Modules)
- **Kata Kunci Utama**: `export`, `export default`, `import`
- **Batas Ekspor per File**: Tidak terbatas untuk *named exports*; maksimal **1** untuk `default export`
- **Sintaks Tag HTML**: `<script type="module">`
- **Pola Kombinasi**: Mendukung penggabungan 1 `default export` dan beberapa *named exports* dalam satu file modul[cite: 19]

## Compability

| Teknologi / Lingkungan | Tingkat Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| **Browser Modern (Chrome, Edge, Firefox, Safari)** | Penuh (100%) | Mendukung ES Modules secara native menggunakan `<script type="module">`. |
| **Bundler Modern (Vite, Webpack, Rollup)** | Penuh (100%) | Mendukung penuh *named exports*, *default exports*, dan optimasi *tree-shaking*. |
| **Framework (React, Vue, dll.)** | Penuh (100%) | Umumnya menggunakan *default export* untuk API utama (misal `import React from 'react';`) dan *named exports* untuk *hooks*/utilitas. |
| **Node.js** | Penuh (100%) | Mendukung ES Modules menggunakan ekstensi `.mjs` atau `"type": "module"` di `package.json`. |
| **Browser Lama (Internet Explorer)** | Tidak Kompatibel | Tidak mendukung ES Modules secara native; memerlukan proses *transpiling* dan *bundling*. |

## Reference
- Mozilla Developer Network (MDN). (n.d.). *export - JavaScript*. MDN Web Docs. https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/export
- W3Schools. (n.d.). *JavaScript Modules Export*. W3Schools Online Web Tutorials. https://www.w3schools.com/js/js_modules_export.asp
