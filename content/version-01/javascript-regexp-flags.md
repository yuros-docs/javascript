---
date: 2026-12-27T00:56:00+07:00
title: "JavaScript RegExp Flags"
group: "javascript"
sorts: 92
terms: "programming"
owner: "Aylaffaiqa"
description: "Terjemahan materi JavaScript RegExp Flags beserta contoh penerapan kode dan output-nya."
---

## General

**JavaScript RegExp Flags** membahas parameter pada *regular expression* (`/pattern/flags`) yang mengubah perilaku pencocokan pola—seperti pencarian global, mengabaikan huruf besar-kecil, pencocokan multi-baris, dukungan Unicode, hingga pelacakan indeks substring.

## Attribute

- **Judul Halaman:** JavaScript RegExp Flags
- **Bahasa Pemrograman:** JavaScript
- **Topik Utama:** Flag `/d`, `/g`, `/i`, `/m`, `/s`, `/u`, `/v`, `/y`, properti `RegExp`, dan *group modifiers*
- **Penulis / Penguji:** Aylaffaiqa
- **Tanggal Pembaruan:** 2026-12-27
- **Format Keluaran:** Markdown (`.md`) dengan blok kode dan blok `**Output**`

## Example

### code snipet 1

Pencarian global dan *case-insensitive* menggunakan kombinasi `/gi`:

```javascript
const kalimat = "Belajar js itu seru, JS selalu dipakai di web.";
const hasil = kalimat.match(/js/gi);
console.log(hasil);
```

**Output**

```text
[ 'js', 'JS' ]
```

### code snipet 2

Pencarian awal baris secara multi-baris dengan `/gm`:

```javascript
const catatan = "ERROR: gagal login\nINFO: siap\nERROR: timeout";
const hasil = catatan.match(/^ERROR/gm);
console.log(hasil);
```

**Output**

```text
[ 'ERROR', 'ERROR' ]
```

### code snipet 3

Mengizinkan metakarakter `.` mencocokkan karakter baris baru dengan `/s`:

```javascript
const teks = "Baris1\nBaris2";
const pola = /Baris1.Baris2/s;
console.log(pola.test(teks));
```

**Output**

```text
true
```

### code snipet 4

Pencarian *sticky* mulai dari posisi `lastIndex` dengan `/y`:

```javascript
const kode = "A1 B2 C3";
const pola = /\w+/y;
pola.lastIndex = 3;
console.log(pola.exec(kode)[0]);
```

**Output**

```text
B2
```

### code snipet 5

Mengecek status flag aktif menggunakan properti `RegExp`:

```javascript
const pola = /kotlin/iu;
console.log({
  ignoreCase: pola.ignoreCase,
  unicode: pola.unicode,
  global: pola.global
});
```

**Output**

```text
{ ignoreCase: true, unicode: true, global: false }
```

## Security and Privacy

Pola *regular expression* yang kompleks atau mengandung kuantifier bersarang pada input pengguna yang tidak dibatasi dapat memicu *Regular Expression Denial of Service (ReDoS)*. Validasi panjang input, hindari pola ambigu, dan gunakan flag secara eksplisit sesuai kebutuhan.

## Technical Summary

Flag regex mengontrol *engine* pencocokan ECMAScript: `/g` dan `/y` memengaruhi pembaruan `lastIndex`, `/d` menambahkan array `indices` pada hasil `exec()`/`match()`, serta `/u` dan `/v` mengatur semantik Unicode (dengan `/v` memperkenalkan *unicode sets* pada ES2024).

## Spesifications

* **Flag Standar:** `d`, `g`, `i`, `m`, `s`, `u`, `v`, `y`
* **Properti Terkait:** `global`, `hasIndices`, `ignoreCase`, `multiline`, `dotAll`, `sticky`, `unicode`, `unicodeSets`
* **Metode String:** `match`, `matchAll`, `replace`, `replaceAll`, `search`, `split`
* **Metode RegExp:** `exec`, `test`

## Compability

| Teknologi / Target | Tingkat Kompatibilitas | Catatan |
| --- | --- | --- |
| Browser Modern (Chrome, Firefox, Safari, Edge) | Penuh | `/g`, `/i`, `/m`, `/u`, `/y` luas; `/s` (ES2018), `/d` (ES2022), `/v` (ES2024) |
| Node.js, Deno & Bun | Penuh | Dukungan flag mengikuti versi V8 / JavaScriptCore *engine* |
| *Group Modifiers* (`(?i:...)`) | Parsial–Tinggi | Bergantung pada versi *engine* ECMAScript terbaru |

## Reference

* Ecma International. (2024). *ECMAScript Language Specification: RegExp Flags*. https://tc39.es/ecma262/
* MDN Web Docs. (2025). *RegExp*. Mozilla. https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/RegExp
* W3Schools. (2025). *JavaScript RegExp flags*. W3Schools Online Web Tutorials. https://www.w3schools.com/js/js_regexp_flags.asp
