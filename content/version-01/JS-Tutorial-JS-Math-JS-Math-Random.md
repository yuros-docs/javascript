---
date: 2026-12-28T09:00:00+07:00
title: "JS Math Random"
group: "javascript"
sorts: 102
terms: "programing"
owner: Andini Aida Ramadhani
description: "A guide to generating random decimal numbers and random integers within specific ranges using Math.random() and Math.floor() in JavaScript."
---

## General

Metode **`Math.random()`** di dalam JavaScript digunakan untuk menghasilkan bilangan desimal acak yang nilainya selalu berada di antara **`0` (inklusif)** dan **`1` (eksklusif)**. Artinya, hasil yang dikembalikan selalu lebih kecil dari angka `1`.

Berikut adalah kode asli dari dokumentasi W3Schools untuk mendapatkan angka acak dan menggabungkannya dengan `Math.floor()` untuk bilangan bulat acak:

```javascript
// Returns a random number:
Math.random();

// Return a random integer from 0 to 9 (both included):
Math.floor(Math.random() * 10);
```

## Attribute

Beberapa rumus standar dan fungsi pembantu acak dari dokumentasi W3Schools meliputi:

1. **`Math.floor(Math.random() * 10) + 1`:** Menggeser rentang angka bulat acak menjadi `1` hingga `10` (keduanya termasuk).
2. **Fungsi Acak (`min` inklusif, `max` eksklusif):**
   ```javascript
   function getRndInteger(min, max) {
     return Math.floor(Math.random() * (max - min) ) + min;
   }
   ```
3. **Fungsi Acak (`min` dan `max` keduanya inklusif):**
   ```javascript
   function getRndInteger(min, max) {
     return Math.floor(Math.random() * (max - min + 1) ) + min;
   }
   ```

## Example

Berikut adalah lima contoh penerapan `Math.random()` di JavaScript beserta hasil keluarannya:

### code snipet 1

```javascript
let acakDesimal = Math.random();
console.log("Angka desimal acak:", acakDesimal);
```

**Output:**
```text
Angka desimal acak: 0.4829104728193412
```

### code snipet 2

```javascript
let angka0Sampai9 = Math.floor(Math.random() * 10);
console.log("Angka bulat (0-9):", angka0Sampai9);
```

**Output:**
```text
Angka bulat (0-9): 7
```

### code snipet 3

```javascript
let dadu = Math.floor(Math.random() * 6) + 1;
console.log("Hasil lemparan dadu:", dadu);
```

**Output:**
```text
Hasil lemparan dadu: 4
```

### code snipet 4

```javascript
function getRndInteger(min, max) {
  return Math.floor(Math.random() * (max - min + 1)) + min;
}

console.log("Angka acak antara 50 dan 100:", getRndInteger(50, 100));
```

**Output:**
```text
Angka acak antara 50 dan 100: 83
```

### code snipet 5

```javascript
const hadiah = ["Buku", "Pulpen", "Tas", "Botol Minum"];
const indeksAcak = Math.floor(Math.random() * hadiah.length);

console.log("Hadiah yang didapat:", hadiah[indeksAcak]);
```

**Output:**
```text
Hadiah yang didapat: Tas
```

## Security and Privacy

Metode `Math.random()` **tidak aman secara kriptografis (*not cryptographically secure*)** karena algoritma pembangkit angka acak semunya dapat diprediksi. Jangan pernah menggunakan `Math.random()` untuk membuat kata sandi, kode OTP, token sesi, maupun kunci enkripsi. Untuk kebutuhan keamanan dan privasi, gunakan **Web Crypto API** melalui `crypto.getRandomValues()` atau `crypto.randomUUID()`.

## Technical Summary

Mesin JavaScript modern seperti **V8** dan **SpiderMonkey** mengimplementasikan `Math.random()` menggunakan algoritma **XorShift128+** yang menghasilkan bilangan titik mengambang presisi ganda 64-bit (*IEEE 754 double-precision floating-point*).

## Spesifications

* **Objek Induk:** `Math` (Built-in Static Object)
* **Sintaks:** `Math.random()` (tanpa parameter)
* **Tipe Nilai Kembalian:** `number` (IEEE 754 64-bit float)
* **Rentang Nilai:** $0 \le x < 1$

## Compability

| Browser / Runtime | Dukungan `Math.random()` | Keterangan |
| :--- | :--- | :--- |
| **Google Chrome (1+)** | Didukung Penuh | Bagian dari spesifikasi JavaScript paling awal (ES1). |
| **Mozilla Firefox (1+)** | Didukung Penuh | Menggunakan XorShift128+ pada versi modern. |
| **Apple Safari (1+)** | Didukung Penuh | Didukung penuh di seluruh versi browser Safari. |
| **Microsoft Edge (12+)** | Didukung Penuh | Kompatibel penuh pada seluruh rilis Edge. |
| **Node.js (0.10+)** | Didukung Penuh | Tersedia secara global di seluruh versi Node.js. |

## Reference

- Mozilla Developer Network. (2024). *Math.random() — JavaScript | MDN*. MDN Web Docs. https://mozilla.org
- Refsnes Data. (2024). *JavaScript Random*. W3Schools. https://w3schools.com
