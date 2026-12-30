---
date: 2026-12-28T09:00:00+07:00
title: "JavaScript Number Properties"
group: "javascript"
sorts: 108
terms: "programming"
owner: Nayla Farah Nursetyowati 
description: "Penjelasan dan contoh properti Number pada JavaScript"
---

## General

Objek `Number` menyediakan properti konstan yang menggambarkan batas dan nilai khusus bilangan di JavaScript, misalnya nilai terbesar, rentang bilangan bulat yang aman, tak hingga, dan `NaN`.

## Attribute

| Properti | Arti |
|---|---|
| `Number.EPSILON` | Jarak antara 1 dan bilangan berikutnya |
| `Number.MAX_VALUE` | Bilangan terbesar |
| `Number.MIN_VALUE` | Bilangan positif terkecil |
| `Number.MAX_SAFE_INTEGER` | Bilangan bulat aman terbesar |
| `Number.MIN_SAFE_INTEGER` | Bilangan bulat aman terkecil |
| `Number.POSITIVE_INFINITY` | Tak hingga positif |
| `Number.NEGATIVE_INFINITY` | Tak hingga negatif |
| `Number.NaN` | Bukan bilangan yang sah |

## Example

Semua contoh dijalankan dengan Node.js v22.24.0.

###  code snipet 1

**`Number.EPSILON`**

 `EPSILON` adalah selisih antara 1 dan bilangan *floating point* terkecil yang lebih besar dari 1. Sering dipakai sebagai toleransi saat membandingkan desimal bernilai sekitar 1. Fitur ES6 ini tidak didukung Internet Explorer.

```javascript
console.log(Number.EPSILON);
console.log(0.1 + 0.2 === 0.3);
console.log(Math.abs(0.1 + 0.2 - 0.3) < Number.EPSILON);
```

Output:

```text
2.220446049250313e-16
false
true
```

###  code snipet 2

**`Number.MAX_VALUE` dan `Number.MIN_VALUE`**

`MAX_VALUE` adalah bilangan terbesar yang bisa dinyatakan. `MIN_VALUE` adalah bilangan **positif** terkecil (paling dekat dengan 0), bukan bilangan paling negatif.

```javascript
console.log(Number.MAX_VALUE);
console.log(Number.MIN_VALUE);
console.log(Number.MIN_VALUE > 0);
```

Output:

```text
1.7976931348623157e+308
5e-324
true
```

###  code snipet 3

**`Number.MAX_SAFE_INTEGER` dan `Number.MIN_SAFE_INTEGER`**

**Parafrase:** keduanya membatasi rentang bilangan bulat yang masih akurat, yaitu dari -(2^53 - 1) sampai 2^53 - 1. Di luar itu hasil perhitungan bisa keliru.

```javascript
console.log(Number.MAX_SAFE_INTEGER);
console.log(Number.MIN_SAFE_INTEGER);
console.log(Number.MAX_SAFE_INTEGER + 1 === Number.MAX_SAFE_INTEGER + 2);
console.log(Number.isSafeInteger(9007199254740992));
```

Output:

```text
9007199254740991
-9007199254740991
true
false
```

###  code snipet 4

**`Number.POSITIVE_INFINITY` dan `Number.NEGATIVE_INFINITY`**

nilai tak hingga muncul ketika hasil melampaui batas (*overflow*), atau ketika bilangan bukan nol dibagi nol.

```javascript
console.log(Number.POSITIVE_INFINITY);
console.log(Number.NEGATIVE_INFINITY);
console.log(1 / 0);
console.log(-1 / 0);
console.log(Number.MAX_VALUE * 2);
```

Output:

```text
Infinity
-Infinity
Infinity
-Infinity
Infinity
```

###  code snipet 5

**`Number.NaN`**

 `NaN` (*Not a Number*) menandakan hasil yang bukan bilangan sah, misalnya angka dibagi teks non-angka. Periksa dengan `Number.isNaN()` karena `NaN` tidak sama dengan dirinya sendiri.

```javascript
const x = 100 / "Apple";

console.log(Number.NaN);
console.log(x);
console.log(x === Number.NaN);
console.log(Number.isNaN(x));
```

Output:

```text
NaN
NaN
false
true
```

###  code snipet 6

**Properti milik `Number`, bukan milik variabel**

 properti ini hanya bisa diakses lewat objek `Number`. Mengaksesnya dari variabel atau nilai biasa menghasilkan `undefined`.

```javascript
const x = 6;

console.log(x.MAX_VALUE);
console.log(Number.MAX_VALUE);
```

Output:

```text
undefined
1.7976931348623157e+308
```

## Security and Privacy

- Validasi input angka dengan `Number.isFinite()` agar `NaN` dan `Infinity` tidak lolos ke perhitungan.
- ID atau nomor rekening yang panjang sebaiknya disimpan sebagai string, karena bisa kehilangan presisi sebagai `Number`.
- Untuk uang, gunakan satuan terkecil (bilangan bulat) atau pustaka desimal.
- Untuk bilangan bulat di luar rentang aman, gunakan `BigInt`.

## Technical Summary

- `Number` memakai format 64-bit IEEE 754 *double precision*.
- Properti-properti ini statis dan tidak dapat diubah.
- `EPSILON` bukan toleransi universal. Untuk angka besar, toleransi perlu disesuaikan dengan skalanya.

## Spesifications

| Item | Keterangan |
|---|---|
| Bahasa | JavaScript (ECMAScript) |
| Format angka | IEEE 754 *binary64* |
| Ditambahkan di ES6 | `EPSILON`, `MAX_SAFE_INTEGER`, `MIN_SAFE_INTEGER` |
| Lingkungan uji | Node.js v22.24.0 |

## Compability

| Konsep | JavaScript | Java (`double`) | Python (`float`) | Rust (`f64`) |
|---|---|---|---|---|
| Nilai terbesar | `Number.MAX_VALUE` | `Double.MAX_VALUE` | `sys.float_info.max` | `f64::MAX` |
| Positif terkecil | `Number.MIN_VALUE` | `Double.MIN_VALUE` | `math.ulp(0.0)` | `f64::from_bits(1)` |
| Epsilon | `Number.EPSILON` | `Math.ulp(1.0)` | `sys.float_info.epsilon` | `f64::EPSILON` |
| Tak hingga | `Infinity` | `Double.POSITIVE_INFINITY` | `math.inf` | `f64::INFINITY` |
| Bukan bilangan | `NaN` | `Double.NaN` | `math.nan` | `f64::NAN` |

## Reference

- MDN Web Docs. (n.d.). *Number*. https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number
- MDN Web Docs. (n.d.). *Number.MAX_SAFE_INTEGER*. https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number/MAX_SAFE_INTEGER
- W3Schools. (n.d.). *JavaScript number properties*. https://www.w3schools.com/js/js_number_properties.asp
