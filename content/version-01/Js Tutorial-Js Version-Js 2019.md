---
date: 2026-12-28T18:07:00+07:00
title: "JavaScript 2019 (ES2019)"
group: "JS Versions"
sorts: 185
terms: "programing"
owner: Safarah Nadia Shifa
description: "A summary of key features introduced in ECMAScript 2019, such as Array.flat(), trimStart(), trimEnd(), and Object.fromEntries()."
---

## General
ECMAScript 2019 (ES2019) membawa sejumlah penyempurnaan praktis yang membuat penulisan kode JavaScript sehari-hari terasa lebih ringkas dan bersih. Meski tidak sebesar pembaruan ES6, fitur seperti `flat()`, `flatMap()`, `trimStart()`, `trimEnd()`, `Object.fromEntries()`, dan *optional catch binding* sangat sering dipakai di proyek modern.

Fitur-fitur ini memangkas kebutuhan akan library utilitas eksternal untuk operasi sederhana pada string, array, dan objek.

## Attribute
- **`String.prototype.trimStart()` & `trimEnd()`**: Menghapus spasi di awal atau di akhir string.
- **`Array.prototype.flat()` & `flatMap()`**: Meratakan array bersarang (nested array).
- **`Object.fromEntries()`**: Mengubah daftar pasangan `[key, value]` kembali menjadi objek.
- **Optional `catch` Binding**: Memungkinkan menulis `try { ... } catch { ... }` tanpa wajib menaruh parameter `(error)`.
- **Stable `Array.prototype.sort()`**: Menjamin urutan elemen yang nilainya sama tidak berubah saat diurutkan.

## Example

### code snipet 1
Menghapus spasi berlebih di awal atau akhir string.
```javascript
let teks = "   Halo Dunia!   ";
console.log(teks.trimStart());
console.log(teks.trimEnd());
```

### code snipet 2
Meratakan array bersarang menggunakan `flat()`.
```javascript
const nested = [1, [2, 3], [4, [5]]];
console.log(nested.flat());    // [1, 2, 3, 4, [5]]
console.log(nested.flat(2));   // [1, 2, 3, 4, 5]
```

### code snipet 3
Menggabungkan `map()` dan `flat()` satu tingkat dengan `flatMap()`.
```javascript
const angka = [1, 2, 3];
const hasil = angka.flatMap(x => [x, x * 10]);
console.log(hasil); // [1, 10, 2, 20, 3, 30]
```

### code snipet 4
Mengubah array pasangan key-value menjadi objek dengan `Object.fromEntries()`.
```javascript
const entri = [["nama", "Sari"], ["peran", "Admin"]];
const obj = Object.fromEntries(entri);
console.log(obj);
```

### code snipet 5
Optional `catch` binding tanpa parameter error.
```javascript
try {
  JSON.parse("{tidak valid}");
} catch {
  console.log("Format JSON tidak dapat dibaca.");
}
```

## Security and Privacy
Penggunaan *optional catch binding* sebaiknya dilakukan secara bijak. Jangan menelan error secara diam-diam tanpa pencatatan (logging) yang memadai pada bagian kode krusial, karena bisa menyembunyikan indikasi kegagalan autentikasi atau anomali input pengguna.

## Technical Summary
Selain fitur sintaks di atas, ES2019 juga merevisi `Function.prototype.toString()` agar mengembalikan representasi teks asli dari fungsi (termasuk spasi dan komentar), serta menjadikan `Array.prototype.sort()` bersifat *stable sort* sesuai spesifikasi di semua engine modern.

## Spesifications
- **Standar**: ECMAScript 2019 (ECMA-262 10th Edition)
- **Tahun rilis**: Juni 2019
- **Kategori**: Peningkatan API Array, String, Object, dan penanganan Error

## Compability

| Browser / Runtime | Status Dukungan | Versi Minimal |
| --- | --- | --- |
| Chrome | Didukung penuh | Chrome 73+ |
| Firefox | Didukung penuh | Firefox 63+ |
| Edge | Didukung penuh | Edge 79+ |
| Safari | Didukung penuh | Safari 12.1+ |
| Node.js | Didukung penuh | Node 12+ |

## Reference
- MDN Web Docs. (n.d.). *Array.prototype.flat()—JavaScript*. Retrieved December 28, 2026, from https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/flat
- W3Schools. (n.d.). *JavaScript 2019*. Retrieved December 28, 2026, from https://www.w3schools.com/js/js_2019.asp
