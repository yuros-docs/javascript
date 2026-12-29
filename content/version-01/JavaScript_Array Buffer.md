---
date: 2026-12-26T14:45:00+07:00
title: "JavaScript ArrayBuffer"
group: "JavaScript"
sorts: 307
terms: "programing"
owner: Rio Surya Saputra
description: "Data biner dengan ArrayBuffer"
---

## General
`ArrayBuffer` adalah blok memori berukuran tertentu untuk menyimpan data biner mentah. Isinya tidak bisa dibaca atau ditulis secara langsung; diperlukan "tampilan" berupa **TypedArray** (misalnya `Uint8Array`) atau **DataView**.

- Ukuran ditentukan dalam byte saat dibuat: `new ArrayBuffer(8)`.
- `byteLength` menunjukkan ukurannya.
- `slice()` menyalin sebagian isi menjadi buffer baru.
- Beberapa tampilan dapat memakai buffer yang sama, sehingga perubahan pada satu tampilan terlihat di tampilan lain.
- Umum dipakai untuk mengolah file, gambar, audio, dan data jaringan.

## Attribute
- `byteLength`
- `slice()`
- TypedArray
- DataView

## Example
### code snipet 1: Membuat buffer

```javascript
const buf = new ArrayBuffer(8);
console.log(buf.byteLength);
```

**Output:**

```text
8
```

### code snipet 2: Menulis dengan Uint8Array

```javascript
const view = new Uint8Array(new ArrayBuffer(4));
view[0] = 10;
view[1] = 20;
console.log(view);
```

**Output:**

```text
Uint8Array(4) [ 10, 20, 0, 0 ]
```

### code snipet 3: Menyalin sebagian dengan slice()

```javascript
const asal = new Uint8Array([1, 2, 3, 4, 5]).buffer;
const potong = asal.slice(1, 4);
console.log(new Uint8Array(potong));
```

**Output:**

```text
Uint8Array(3) [ 2, 3, 4 ]
```

### code snipet 4: Dua tampilan, satu buffer

```javascript
const b = new ArrayBuffer(2);
const byte = new Uint8Array(b);
const kata = new Uint16Array(b);
byte[0] = 1;
byte[1] = 1;
console.log(kata[0]);
```

**Output:**

```text
257
```

### code snipet 5: Memakai DataView

```javascript
const dv = new DataView(new ArrayBuffer(4));
dv.setInt16(0, 500);
console.log(dv.getInt16(0));
```

**Output:**

```text
500
```

## Security and Privacy
Validasi ukuran data biner dari luar agar tidak menghabiskan memori.

## Technical Summary
Urutan byte (endianness) perlu diperhatikan; DataView memakai big-endian secara bawaan.

## Spesifications
Standar ECMAScript sejak ES2015.

## Compability
| Teknologi | Dukungan / padanan |
|---|---|
| Node.js | Buffer |
| Java | ByteBuffer |
| Python | bytearray |
| Web API | File, Blob, dan WebSocket |

## Reference
- W3Schools. (2026). *JavaScript ArrayBuffer*. https://www.w3schools.com/js/js_arraybuffers.asp
