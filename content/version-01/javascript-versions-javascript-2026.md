---
date: 2026-12-27T00:02:00+07:00
title: "ECMAScript 2026"
group: "JavaScript"
sorts: 192
terms: "programing"
owner: Amelia Rizkitha Lathifah
description: "Documentation and paraphrased explanation of ECMAScript 2026 (ES2026) features including Math.sumPrecise(), Error.isError(), Array.fromAsync(), Map.prototype.getOrInsert(), JSON.rawJSON(), and Uint8Array Base64/Hex encodings with 5 custom code examples."
---

## General

**ECMAScript 2026 (ES2026)** adalah edisi ke-17 dari spesifikasi bahasa JavaScript yang secara resmi diratifikasi oleh ECMA International pada **30 Juni 2026**. Pembaruan ini menghadirkan berbagai fitur penting untuk meningkatkan akurasi perhitungan desimal, keamanan pengecekan objek error lintas *realm*, pembuatan array dari data asinkron, penyederhanaan operasi `Map`, pengolahan bilangan bulat besar pada JSON, serta konversi biner ke Base64/Hexadesimal secara bawaan.

Beberapa proposal besar seperti **Temporal API** (pengganti objek `Date`) dan **Explicit Resource Management** (kata kunci `using`) tidak sempat masuk batas waktu Juni 2026 sehingga dijadwalkan untuk **ES2027**.

## Attribute

- `Math.sumPrecise(iterable)` : Menjumlahkan daftar angka desimal (*floating-point*) dengan presisi tinggi untuk menghindari error pembulatan biner seperti $0.1 + 0.2 \neq 0.3$.
- `Map.prototype.getOrInsert(key, defaultValue)` : Mengambil nilai dari `Map` jika *key* sudah ada, atau menyisipkan nilai default sekaligus mengembalikannya dalam satu langkah (*upsert*).
- `JSON.rawJSON(string)` & `context.source` : Mempertahankan akurasi angka besar (seperti ID 64-bit dari basis data) saat melakukan `JSON.parse()` dan `JSON.stringify()`.
- `Error.isError(value)` : Metode statis untuk mengecek secara akurat apakah sebuah nilai adalah objek `Error`, termasuk lintas *iframe* atau *sandbox*.
- `Array.fromAsync(asyncIterable, mapFn)` : Membuat array baru dari *async iterable*, objek mirip array, atau kumpulan *Promise*.
- `Uint8Array.fromBase64()` / `toBase64()` : Mengonversi langsung antara data biner `Uint8Array` dan string *Base64* tanpa bantuan `btoa()`/`atob()`.
- `Uint8Array.fromHex()` / `toHex()` : Mengonversi langsung antara data biner `Uint8Array` dan string *Hexadesimal*.

## Example

Berikut adalah 5 contoh kode orisinal implementasi fitur **ECMAScript 2026** di luar contoh bawaan W3Schools (*0.1+0.2+0.3*, *Alice/Bob/Charlie*, *9223372036854775807*, *Invalid format*, dan *Hello/W3Schools 123*).

#### code snipet 1 — `Math.sumPrecise()` untuk Perhitungan Harga Desimal
Menjumlahkan biaya tambahan dengan presisi tinggi tanpa gangguan pembulatan *floating-point*:
```javascript
const biayaLayanan = [0.15, 0.25, 0.1, 0.3];
const totalBiasa = biayaLayanan.reduce((acc, n) => acc + n, 0);
const totalPresisi = Math.sumPrecise(biayaLayanan);

console.log("Biasa:", totalBiasa);     // Bisa menghasilkan angka ekor desimal
console.log("Presisi:", totalPresisi); // 0.8
```

#### code snipet 2 — `Map.prototype.getOrInsert()` untuk Pengelompokan Data
Mengelompokkan daftar peserta ke dalam grup kelas tanpa menulis blok `if (!map.has(...))`:
```javascript
const kelas = new Map();

kelas.getOrInsert("TI-A", []).push("Amelia");
kelas.getOrInsert("TI-A", []).push("Rafi");
kelas.getOrInsert("TI-B", []).push("Nadia");

console.log(kelas.get("TI-A")); // ["Amelia", "Rafi"]
console.log(kelas.get("TI-B")); // ["Nadia"]
```

#### code snipet 3 — `JSON.rawJSON()` untuk ID Transaksi Besar
Menjaga ID transaksi 19 digit agar tidak kehilangan akurasi saat serialisasi JSON:
```javascript
const rawPayload = '{"kodeTransaksi": 8192837465019283746}';

const parsed = JSON.parse(rawPayload, (key, value, context) => {
  if (key === "kodeTransaksi") return context.source;
  return value;
});

const serialized = JSON.stringify({
  kodeTransaksi: JSON.rawJSON(parsed.kodeTransaksi)
});
console.log(serialized); // '{"kodeTransaksi":8192837465019283746}'
```

#### code snipet 4 — `Error.isError()` & `Array.fromAsync()`
Memvalidasi objek error lintas konteks serta mengumpulkan hasil *async generator*:
```javascript
function tanganiStatus(obj) {
  return Error.isError(obj) ? `Error terdeteksi: ${obj.message}` : "Bukan error";
}
console.log(tanganiStatus(new RangeError("Batas terlampaui")));

async function* ambilSensor() {
  yield Promise.resolve(28);
  yield Promise.resolve(29);
  yield Promise.resolve(27);
}
async function tampilkanSuhu() {
  const dataSuhu = await Array.fromAsync(ambilSensor());
  console.log("Data suhu:", dataSuhu); // [28, 29, 27]
}
tampilkanSuhu();
```

#### code snipet 5 — Konversi `Uint8Array` ke Base64 dan Hexadesimal
Mengubah representasi biner teks `"JS"` menjadi format Base64 dan Hex secara native:
```javascript
const biner = new Uint8Array([74, 83]); // "JS"
const b64 = biner.toBase64();
const hex = biner.toHex();

console.log("Base64:", b64); // "SlM="
console.log("Hex:", hex);    // "4a53"

console.log("Pulih dari Base64:", Uint8Array.fromBase64(b64));
console.log("Pulih dari Hex:", Uint8Array.fromHex(hex));
```

## Security and Privacy

Metode `JSON.rawJSON()` mencegah korupsi data finansial atau ID unik akibat pembulatan bilangan bulat besar pada JSON. Sementara itu, `Error.isError()` meningkatkan keandalan validasi error lintas *iframe* atau *sandbox* sehingga mencegah *bypass* pemeriksaan error menggunakan objek palsu seperti `{ name: "Error" }`.

## Technical Summary

- **ES2026** diratifikasi pada **30 Juni 2026** sebagai edisi ke-17 ECMAScript.
- Berfokus pada akurasi numerik (`Math.sumPrecise()`, `JSON.rawJSON()`), penanganan error yang andal (`Error.isError()`), kemudahan manipulasi `Map` (`getOrInsert()`), iterasi asinkron (`Array.fromAsync()`), dan encoding biner bawaan (`Uint8Array` Base64/Hex).
- Fitur **Temporal API** dan **Explicit Resource Management (`using`)** digeser ke **ES2027**.

## Spesifications

- **Bahasa / Standar:** ECMAScript 2026 (ES2026 / Edisi ke-17)
- **Tanggal Ratifikasi:** 30 Juni 2026

## Compability

| Fitur ES2026 | Chrome | Edge | Firefox | Safari | Opera |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `Math.sumPrecise()` | 147 (Apr 2026) | 147 (Apr 2026) | 137 (Apr 2025) | 26.2 (Nov 2025) | 131 (Apr 2026) |
| `Error.isError()` | 134 (Mar 2025) | 134 (Mar 2025) | 138 (Apr 2025) | Belum didukung | 119 (May 2025) |
| `Array.fromAsync()` | 121 (Jan 2024) | 121 (Jan 2024) | 115 (Jul 2023) | 16.4 (May 2023) | 107 (Feb 2024) |
| `Uint8Array` Base64 & Hex | 140 (Sep 2025) | 140 (Sep 2025) | 133 (Nov 2024) | 18.2 (Des 2024) | 124 (Nov 2024) |

## Reference

- W3Schools. (n.d.). *ECMAScript 2026 (JS 2026)*. W3Schools Online Web Tutorials. https://www.w3schools.com/js/js_2026.asp
- TC39 / ECMA International. (2026). *ECMAScript 2026 Language Specification*.
