---
date: 2026-12-28T12:00:00+07:00
title: "JavaScript Number Methods"
group: "JavaScriptt"
sorts: 107
terms: "programing"
owner: "Davina Shafa Malika"
description: "JavaScript methods for formatting, converting, and checking numbers"
---

## General

JavaScript menyediakan method untuk memformat angka, mengubah nilai lain menjadi angka, dan memeriksa jenis angka.

### Method Angka
Bisa dipakai pada angka literal, variabel, maupun hasil ekspresi.

- `toString()` mengubah angka menjadi teks. Basisnya bisa ditentukan, misalnya `2` untuk biner.
- `toExponential(n)` menulis angka dalam notasi eksponen dengan `n` digit desimal.
- `toFixed(n)` menghasilkan teks dengan `n` digit di belakang koma.
- `toPrecision(n)` menghasilkan teks dengan total `n` digit penting.
- `valueOf()` mengembalikan nilai angka primitif. Umumnya dipakai secara internal oleh JavaScript.

### Mengubah Nilai Menjadi Angka
Ketiganya adalah fungsi global.

- `Number()` mengubah seluruh nilai. Contohnya `true` menjadi `1`, sedangkan `"10 33"` menjadi `NaN`. Pada tanggal, hasilnya milidetik sejak 1 Januari 1970.
- `parseInt()` membaca bilangan bulat di awal teks.
- `parseFloat()` membaca bilangan, termasuk desimal, di awal teks.

### Method Statis Number
Dipanggil lewat `Number`, bukan lewat variabel. `x.isInteger()` akan error.

- `Number.isInteger()`: apakah bilangan bulat.
- `Number.isFinite()`: apakah angka terhingga (bukan `Infinity` atau `NaN`).
- `Number.isNaN()`: apakah nilainya `NaN`.
- `Number.isSafeInteger()`: apakah bilangan bulat masih dalam batas aman, yaitu -(2^53 - 1) sampai 2^53 - 1.
- `Number.parseInt()` dan `Number.parseFloat()`: sama dengan versi globalnya.

## Attribute

| Informasi | Keterangan |
|---|---|
| Topik | Number Methods |
| Bahasa | JavaScript |
| Tingkat | Pemula |
| Prasyarat | Variabel dan tipe data |
| Jalur materi | JS TUTORIAL → JS Numbers → JS Number Methods |

## Example

###  code snipet 1: Format Harga
```javascript
const harga = 15000.5;
console.log("Rp" + harga.toFixed(2));   // Rp15000.50
```

###  code snipet 2: Desimal ke Biner
```javascript
const angka = 25;
console.log(angka.toString(2));   // 11001
```

###  code snipet 3: Mengambil Angka dari Teks
```javascript
console.log(parseInt("250 gram"));    // 250
console.log(parseFloat("1.5 liter")); // 1.5
```

###  code snipet 4: Memeriksa Input
```javascript
const input = "abc";
const nilai = Number(input);

if (Number.isNaN(nilai)) {
  console.log("Masukkan angka!");   // Masukkan angka!
}
```

###  code snipet 5: Rata-rata Nilai
```javascript
const nilai = [80, 90, 75];
const rata = nilai.reduce((a, b) => a + b, 0) / nilai.length;

console.log(rata.toFixed(1));        // 81.7
console.log(Number.isInteger(rata)); // false
```

## Security and Privacy

- Periksa input pengguna sebelum dihitung, dan ulangi validasi di server.
- `parseInt()` menerima teks seperti `"10abc"`, jadi jangan dipakai sendirian untuk validasi.

## Technical Summary

- `toFixed()`, `toPrecision()`, `toExponential()`, dan `toString()` mengembalikan string.
- Angka desimal disimpan dalam format floating point, sehingga `0.1 + 0.2` tidak tepat `0.3`. Berhati-hatilah untuk perhitungan uang.

## Spesifications

- Bahasa: JavaScript
- Standar: ECMAScript (ECMA-262)
- Pemasangan tambahan: tidak perlu

## Compability

| Teknologi | Dukungan | Keterangan |
|---|---|---|
| Browser modern | Ya | Chrome, Firefox, Edge, Safari |
| Node.js | Ya | Di sisi server |
| TypeScript | Ya | Method yang sama |
| Internet Explorer | Sebagian | Method statis seperti `Number.isInteger()` tidak didukung |

## Reference

- Mozilla. (n.d.). *Number*. MDN Web Docs. Retrieved December 28, 2026, from https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number
- W3Schools. (n.d.). *JavaScript number methods*. Retrieved December 28, 2026, from https://www.w3schools.com/js/js_number_methods.asp
