---
date: 2026-12-27T01:37:00+07:00
title: "JavaScript Typed Arrays Code Challenge"
group: "javascript"
sorts: 262
terms: "programming"
owner: Aylaffaiqa
description: "Terjemahan materi JavaScript Typed Arrays Code Challenge beserta contoh penerapan kode dan output-nya."
---

## General

**JavaScript Typed Arrays Code Challenge** menguji manipulasi memori biner mentah menggunakan `ArrayBuffer`, tampilan `Uint8Array`, dan `DataView`. Tantangan utamanya adalah menulis nilai `500` bertipe 16-bit (`Uint16`) pada *byte offset* `0` dari buffer 8 byte, lalu memverifikasi representasi byte (`1,244,0,0,0,0,0,0`) serta nilai bacaan (`500`).

## Attribute

- **Judul Halaman:** JavaScript Typed Arrays Code Challenge
- **Bahasa Pemrograman:** JavaScript
- **Topik Utama:** `ArrayBuffer`, `Uint8Array`, `DataView`, `setUint16()`, `getUint16()`, *endianness*
- **Penulis / Penguji:** Aylaffaiqa
- **Tanggal Pembaruan:** 2026-12-27
- **Format Keluaran:** Markdown (`.md`) dengan blok kode dan blok `**Output**`

## Example

### code snipet 1

Menulis nilai 16-bit *big-endian* (`500` = `1 * 256 + 244`) dan membaca isi `Uint8Array`:

```javascript
const buffer = new ArrayBuffer(8);
const bytes = new Uint8Array(buffer);
const view = new DataView(buffer);

view.setUint16(0, 500);
console.log("Bytes:", bytes.join(","));
console.log("Value:", view.getUint16(0));
```

**Output**

```text
Bytes: 1,244,0,0,0,0,0,0
Value: 500
```

### code snipet 2

Menulis nilai 16-bit *little-endian* pada *offset* yang sama:

```javascript
const buffer = new ArrayBuffer(8);
const bytes = new Uint8Array(buffer);
const view = new DataView(buffer);

view.setUint16(0, 500, true);
console.log("Bytes:", bytes.join(","));
console.log("Value:", view.getUint16(0, true));
```

**Output**

```text
Bytes: 244,1,0,0,0,0,0,0
Value: 500
```

### code snipet 3

Menulis dua nilai `Uint16` pada *offset* berbeda di dalam buffer yang sama:

```javascript
const buffer = new ArrayBuffer(8);
const bytes = new Uint8Array(buffer);
const view = new DataView(buffer);

view.setUint16(0, 500);
view.setUint16(4, 1024);
console.log("Bytes:", bytes.join(","));
console.log("Value:", view.getUint16(4));
```

**Output**

```text
Bytes: 1,244,0,0,4,0,0,0
Value: 1024
```

### code snipet 4

Mengubah elemen `Uint8Array` secara langsung lalu membaca nilai `Uint16`:

```javascript
const buffer = new ArrayBuffer(8);
const bytes = new Uint8Array(buffer);
const view = new DataView(buffer);

bytes[0] = 2;
bytes[1] = 0;
console.log("Bytes:", bytes.join(","));
console.log("Value:", view.getUint16(0));
```

**Output**

```text
Bytes: 2,0,0,0,0,0,0,0
Value: 512
```

### code snipet 5

Menyalin isi `Uint8Array` ke array biasa sebelum dicetak:

```javascript
const buffer = new ArrayBuffer(8);
const bytes = new Uint8Array(buffer);
const view = new DataView(buffer);

view.setUint16(0, 500);
const salinan = Array.from(bytes);
console.log("Bytes:", salinan.join(","));
console.log("Value:", view.getUint16(0));
```

**Output**

```text
Bytes: 1,244,0,0,0,0,0,0
Value: 500
```

## Security and Privacy

Manipulasi buffer biner pada protokol jaringan atau berkas yang tidak tepercaya dapat memicu *out-of-bounds access* atau salah interpretasi *endianness* jika panjang *offset* tidak divalidasi. Selalu periksa `byteLength` dan batas *offset* sebelum membaca/menulis dengan `DataView`.

## Technical Summary

`ArrayBuffer` menyediakan blok memori mentah berukuran tetap yang diinisialisasi ke nol. `Uint8Array` dan `DataView` berbagi memori yang sama tanpa menyalinnya; parameter ketiga `littleEndian` pada `DataView.prototype.setUint16()` bernilai `false` secara *default* (*network/big-endian byte order*).

## Spesifications

* **Buffer:** `new ArrayBuffer(8)` (8 byte)
* **Typed Array View:** `Uint8Array` (1 byte per elemen)
* **DataView Setter/Getter:** `setUint16(byteOffset, value[, littleEndian])`, `getUint16(byteOffset[, littleEndian])`

## Compability

| Teknologi / Target | Tingkat Kompatibilitas | Catatan |
| --- | --- | --- |
| Browser Modern (Chrome, Firefox, Safari, Edge) | Penuh | Didukung sejak ECMAScript 2015 / ES6 |
| Node.js, Deno & Bun | Penuh | Kompatibel dengan `Buffer` dan API Web `ArrayBuffer` |
| Pertukaran Data Biner (WebSocket / Fetch) | Penuh | Ideal untuk *framing* paket dan *header* protokol |

## Reference

* Ecma International. (2024). *ECMAScript Language Specification: ArrayBuffer Objects & DataView Objects*. https://tc39.es/ecma262/
* MDN Web Docs. (2025). *DataView*. Mozilla. https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/DataView
* W3Schools. (2025). *JavaScript typed arrays*. W3Schools Online Web Tutorials. https://www.w3schools.com/js/js_typed_arrays.asp
