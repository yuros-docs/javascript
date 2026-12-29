---
date: 2026-12-26T04:33:00+07:00
title: "JS Modules"
group: "javascript"
sorts: 272
terms: "programming"
owner: Noya Shafana Meshia Ave
description: "Documentation of ES Modules: named export/import, default export, aliases, and namespace import."

---

## General

Dokumentasi ini menjelaskan penggunaan JavaScript Modules untuk membagi kode program ke dalam beberapa berkas agar lebih terstruktur dan mudah dikelola. Materi mencakup named export/import, default export, penggunaan alias, serta namespace import menggunakan export dan import.

## Attribute

- **Judul:** JavaScript Modules
- **Bahasa:** JavaScript
- **Standar:** ECMAScript Modules (ESM)
- **Topik:** Modularisasi JavaScript
- **Metode dan fitur:** export, export default, import, alias (as), dan namespace import (* as)
- **Output:** Hasil pemanggilan fungsi dan pengambilan data dari modul.
- **Penulis:** Noya Shafana Meshia Ave
- **Tanggal:** 26 Desember 2026

## Example

Latihan 1–5 berikut menunjukkan penerapan JavaScript Modules menggunakan beberapa berkas terpisah.

### Code Snippet 1: Named Export and Import

**File: pesan.js**

```javascript
export function sapaanPengguna() {
    return "Halo, Noya Shafana Meshia Ave";
}
```

**File: main.js**

```javascript
import { sapaanPengguna } from "./pesan.js";

console.log(sapaanPengguna());
```

**Output:**

```text
Halo, Noya Shafana Meshia Ave
```

### Code Snippet 2: Default Export and Import

**File: kampus.js**

```javascript
export default function sapaKampus() {
    return "Selamat datang di kampus!";
}
```

**File: main.js**

```javascript
import sapaKampus from "./kampus.js";

console.log(sapaKampus());
```

**Output:**

```text
Selamat datang di kampus!
```

### Code Snippet 3: Multiple Named Exports

**File: data.js**

```javascript
export const jurusan = "Ilmu Perpustakaan";
export const semester = 3;
```

**File: main.js**

```javascript
import { jurusan, semester } from "./data.js";

console.log(jurusan, semester);
```

**Output:**

```text
Ilmu Perpustakaan 3
```

### Code Snippet 4: Import with Alias

**File: hitung.js**

```javascript
export function tambah(a, b) {
    return a + b;
}
```

**File: main.js**

```javascript
import { tambah as jumlahkan } from "./hitung.js";

console.log(jumlahkan(10, 5));
```

**Output:**

```text
15
```

### Code Snippet 5: Namespace Import

**File: buku.js**

```javascript
export const judul = "Laskar Pelangi";
export const penulis = "Andrea Hirata";
```

**File: main.js**

```javascript
import * as buku from "./buku.js";

console.log(buku.judul, buku.penulis);
```

**Output:**

```text
Laskar Pelangi Andrea Hirata
```

## Security and Privacy

- Pastikan lokasi atau path modul yang digunakan sudah benar dan berasal dari sumber tepercaya.
- Hindari mengimpor modul dari sumber eksternal yang tidak dikenal atau tidak tepercaya.
- Jangan menyimpan informasi sensitif seperti kata sandi dan token autentikasi secara langsung di dalam modul yang dapat diakses pengguna.
- Periksa kode modul eksternal sebelum menggunakannya agar tidak memasukkan fungsi atau skrip berbahaya ke dalam aplikasi.

## Technical Summary

- **Named Export (`export`)**: Mengekspor fungsi, variabel, atau objek dengan nama tertentu dari suatu modul.
- **Named Import (`import { ... }`)**: Mengimpor elemen modul berdasarkan nama yang diekspor.
- **Default Export (`export default`)**: Mengekspor satu nilai utama dari suatu modul.
- **Import Alias (`as`)**: Mengganti nama elemen yang diimpor agar dapat digunakan dengan nama lain.
- **Namespace Import (`import * as`)**: Mengimpor seluruh named export dari modul ke dalam satu objek namespace.
- **Module Scope**: Setiap modul memiliki ruang lingkup tersendiri sehingga variabel dan fungsi tidak otomatis menjadi variabel global.
- **Strict Mode**: JavaScript Modules secara otomatis berjalan dalam strict mode.

## Specifications

- **Standar:** ECMAScript Modules (ESM)
- **Bahasa pemrograman:** JavaScript
- **Fitur utama:** Named Export/Import, Default Export, Alias, dan Namespace Import
- **Ekstensi berkas:** `.js`
- **Lingkungan:** Browser modern dan Node.js yang mendukung ES Modules
- **Browser:** Menggunakan atribut `type="module"` pada elemen script.
- **Node.js:** Dapat menggunakan konfigurasi `"type": "module"` pada `package.json` atau ekstensi `.mjs`.

## Compatibility

| Teknologi/Versi | Status | Catatan |
|---|---|---|
| Browser modern | Kompatibel | Mendukung ES Modules melalui `type="module"`. |
| Google Chrome | Kompatibel | Mendukung JavaScript Modules. |
| Mozilla Firefox | Kompatibel | Mendukung JavaScript Modules. |
| Safari | Kompatibel | Mendukung JavaScript Modules. |
| Microsoft Edge | Kompatibel | Mendukung JavaScript Modules. |
| Node.js | Kompatibel | Menggunakan konfigurasi ESM atau ekstensi `.mjs`. |
| Browser lama | Terbatas | Mungkin memerlukan transpiler atau bundler. |

## Reference

- MDN Web Docs. (n.d.). *JavaScript modules*. https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Modules
- W3Schools. (n.d.). *JavaScript modules*. https://www.w3schools.com/js/js_modules.asp
