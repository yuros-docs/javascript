---
date: 2026-12-27T00:57:00+07:00
title: "JavaScript Data Type Conversion"
group: "javascript"
sorts: 111
terms: "programming"
owner: Aylaffaiqa
description: "Terjemahan materi JavaScript Data Type Conversion beserta contoh penerapan kode dan output-nya."
---

## General

**JavaScript Type Conversion** membahas pengubahan nilai antar tipe data di JavaScript, baik secara eksplisit menggunakan fungsi/metode bawaan (`Number()`, `String()`, `parseInt()`, `toFixed()`, `getTime()`) maupun secara otomatis (*type coercion*) saat operasi melibatkan tipe yang berbeda.

## Attribute

- **Judul Halaman:** JavaScript Type Conversion
- **Bahasa Pemrograman:** JavaScript
- **Topik Utama:** Konversi eksplisit, *type coercion*, `Number()`, `String()`, `Date`, `Boolean`, `NaN`
- **Penulis / Penguji:** Aylaffaiqa
- **Tanggal Pembaruan:** 2026-12-27
- **Format Keluaran:** Markdown (`.md`) dengan blok kode dan blok `**Output**`

## Example

### code snipet 1

Konversi string ke number dengan `Number()`, `parseInt()`, dan unary `+`:

```javascript
const harga = "45000";
const diskon = "12.5%";
console.log(Number(harga), parseInt(diskon, 10), +"75");
```

**Output**

```text
45000 12 75
```

### code snipet 2

Konversi number ke string dengan `String()` dan `toFixed()`:

```javascript
const nilai = 87.456;
console.log(String(nilai), nilai.toFixed(1));
```

**Output**

```text
87.456 87.5
```

### code snipet 3

Konversi `Date` ke *timestamp* milidetik dengan `getTime()`:

```javascript
const tanggal = new Date("2026-12-26T00:00:00Z");
console.log(tanggal.getTime());
```

**Output**

```text
1798243200000
```

### code snipet 4

Konversi boolean ke number dan string:

```javascript
const aktif = true;
const nonaktif = false;
console.log(Number(aktif), Number(nonaktif), nonaktif.toString());
```

**Output**

```text
1 0 false
```

### code snipet 5

Konversi otomatis (*coercion*) pada operasi aritmetika dan konkatenasi:

```javascript
console.log("12" - 4, "12" + 4, null + 9);
```

**Output**

```text
8 124 9
```

## Security and Privacy

Konversi tipe otomatis pada input pengguna (seperti memakai `Number()` atau `+` tanpa validasi `Number.isFinite()`) dapat menghasilkan `NaN` atau nilai tak terduga yang memengaruhi logika otorisasi, kuota, maupun perhitungan keuangan. Selalu validasi dan batasi tipe data sebelum memproses input di sisi klien maupun server.

## Technical Summary

Operator `+` memprioritaskan konkatenasi string jika salah satu operan adalah string, sedangkan operator aritmetika lain (`-`, `*`, `/`) memaksa konversi numerik (`ToNumber`). Nilai `null` terkonversi menjadi `0` secara numerik, sementara `undefined` menghasilkan `NaN`.

## Spesifications

* **Konversi Numerik:** `Number()`, `parseInt(str, radix)`, `parseFloat()`, unary `+`
* **Konversi String:** `String()`, `toString()`, `toFixed()`, `toExponential()`, `toPrecision()`
* **Konversi Waktu:** `Date.prototype.getTime()`, `Number(date)`
* **Konversi Boolean:** `Boolean()` (dan evaluasi *truthy/falsy*)

## Compability

| Teknologi / Target | Tingkat Kompatibilitas | Catatan |
| --- | --- | --- |
| Browser Modern (Chrome, Firefox, Safari, Edge) | Penuh | Perilaku standar ECMAScript |
| Node.js, Deno & Bun | Penuh | Konsisten dengan spesifikasi bahasa |
| Pemformatan Lokal (`toLocaleString`) | Tinggi | Hasil bergantung pada *locale* dan zona waktu lingkungan |

## Reference

* Ecma International. (2024). *ECMAScript Language Specification: Type Conversion*. https://tc39.es/ecma262/
* MDN Web Docs. (2025). *Type coercion*. Mozilla. https://developer.mozilla.org/en-US/docs/Glossary/Type_coercion
* W3Schools. (2025). *JavaScript type conversion*. W3Schools Online Web Tutorials. https://www.w3schools.com/js/js_type_conversion.asp
