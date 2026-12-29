---
date: 2026-12-27T22:30:00+07:00
title: "DataViews"
group: "JS Typed Arrays"
sorts: 309
terms: "programing"
owner: Azmia El Fakhira Averus
description: "Explanation of JavaScript DataView for reading and writing multiple numeric types in an ArrayBuffer, byte offsets, endianness, and mixed layouts based on W3Schools."
---

## General
Objek **DataView** adalah *view* di atas `ArrayBuffer` yang memungkinkan pembacaan dan penulisan berbagai tipe numerik pada *offset byte* tertentu dengan kontrol opsional terhadap *endianness* (*little-endian* atau *big-endian*). Berbeda dari *typed array* yang seragam per elemen, `DataView` tidak menyimpan data sendiri melainkan menafsirkan byte mentah dalam buffer sebagai tipe berbeda—seperti integer 8/16/32/64-bit (termasuk `BigInt`), *float* 32/64-bit, serta tata letak campuran dalam satu buffer—sehingga cocok untuk protokol jaringan, format berkas biner, maupun interoperabilitas lintas bahasa.

## Attribute
| Atribut / Elemen | Deskripsi |
| :--- | :--- |
| **`new DataView(buffer, byteOffset?, byteLength?)`** | Konstruktor untuk membuat view atas seluruh atau sebagian `ArrayBuffer` |
| **Properti `buffer` / `byteOffset` / `byteLength`** | Mengakses buffer induk, offset awal byte, dan panjang view dalam byte |
| **Metode `getXxx(offset, littleEndian?)`** | Membaca nilai integer, float, atau BigInt pada offset tertentu |
| **Metode `setXxx(offset, value, littleEndian?)`** | Menulis nilai numerik ke offset tertentu dengan urutan byte opsional |
| **Endianness (`true` / `false`)** | `true` untuk *little-endian* (LSB dulu), `false` atau diabaikan untuk *big-endian* (MSB dulu)[cite: 13] |

## Example

### code snipet 1
```javascript
// Membuat slice DataView mulai offset 2 sepanjang 6 byte
const raw = new ArrayBuffer(12);
const sliceView = new DataView(raw, 2, 6);
console.log(sliceView.byteOffset, sliceView.byteLength);
```

### code snipet 2
```javascript
// Menulis dan membaca nilai 16-bit unsigned integer dengan little-endian
const buf = new ArrayBuffer(2);
const dv = new DataView(buf);
dv.setUint16(0, 513, true);
console.log(dv.getUint16(0, true));
```

### code snipet 3
```javascript
// Perbandingan penulisan float32 dalam big-endian vs little-endian
const buf = new ArrayBuffer(4);
const dv = new DataView(buf);
dv.setFloat32(0, 12.5, false);
console.log(dv.getFloat32(0, false));
```

### code snipet 4
```javascript
// Menyimpan header paket biner campuran (versi, port, dan nilai 64-bit)
const packet = new ArrayBuffer(12);
const view = new DataView(packet);
view.setUint8(0, 2);
view.setUint16(1, 8080, false);
view.setBigUint64(4, 9007199254740993n, true);
console.log(view.getUint8(0), view.getUint16(1, false));
```

### code snipet 5
```javascript
// Membaca ulang nilai yang sama dengan endianness berbeda untuk inspeksi
const buf = new ArrayBuffer(4);
const dv = new DataView(buf);
dv.setInt32(0, 0x01020304, false);
console.log(dv.getInt32(0, false).toString(16), dv.getInt32(0, true).toString(16));
```

## Security and Privacy
- Selalu pastikan *offset* dan panjang baca/tulis berada dalam batas `byteLength` agar tidak memicu *range error* saat memproses *payload* biner dari jaringan.
- Validasi *endianness* sesuai spesifikasi protokol atau format berkas sebelum menafsirkan nilai numerik maupun `BigInt`.

## Technical Summary
- Argumen pertama pada metode `getXxx()`/`setXxx()` selalu menyatakan *byte offset* dari awal buffer/view.
- Beberapa `DataView` dan *typed array* dapat berbagi satu `ArrayBuffer` yang sama untuk inspeksi byte per byte.

## Spesifications
- API: JavaScript `DataView` (`JS Typed Arrays`, catatan referensi: *Revised December 2025*).
- Tipe data yang didukung: `Int8`, `Uint8`, `Int16`, `Uint16`, `Int32`, `Uint32`, `Float32`, `Float64`, `BigInt64`, `BigUint64`.

## Compability
- Didukung di browser modern dan lingkungan JavaScript dengan `ArrayBuffer`.
- Berguna untuk *parsing* berkas biner, WebSocket/WebRTC biner, WebAssembly, serta struktur ala C/C++.

## Reference
- W3Schools. (n.d.). JavaScript DataView. W3Schools. [(https://www.w3schools.com/js/js_dataview.asp)]
