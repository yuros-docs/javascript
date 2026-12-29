---
date: 2026-12-25T18:50:00+07:00
title: "JavaScript Debugging: Console"
group: "JavaScript"
sorts: 32
terms: "programing"
owner: Rio Surya Saputra
description: "Debugging dengan console"
---

## General
Debugging adalah proses mencari dan memperbaiki kesalahan program. Cara termudah adalah mencetak nilai ke konsol browser (biasanya dibuka dengan tombol F12, tab **Console**).

- `console.log()` untuk informasi umum.
- `console.warn()` untuk peringatan dan `console.error()` untuk kesalahan.
- `console.table()` menampilkan data dalam bentuk tabel.
- `console.group()`, `console.count()`, dan `console.time()` membantu mengelompokkan, menghitung, dan mengukur waktu.

## Attribute
- `log()`
- `warn()` dan `error()`
- `table()`
- `group()`, `count()`, `time()`

## Example
### code snipet 1: Memeriksa nilai variabel

```javascript
let panjang = 5, lebar = 4;
console.log("Luas:", panjang * lebar);
```

**Output:**

```text
Luas: 20
```

### code snipet 2: Peringatan dan kesalahan

```javascript
console.warn("Stok hampir habis");
console.error("Data tidak ditemukan");
```

**Output:**

```text
Stok hampir habis
Data tidak ditemukan
```

### code snipet 3: Menampilkan tabel

```javascript
console.table([{ judul: "Bumi", stok: 3 }, { judul: "Hujan", stok: 5 }]);
```

**Output:**

```text
┌─────────┬─────────┬──────┐
│ (index) │ judul   │ stok │
├─────────┼─────────┼──────┤
│ 0       │ 'Bumi'  │ 3    │
│ 1       │ 'Hujan' │ 5    │
└─────────┴─────────┴──────┘
```

### code snipet 4: Mengelompokkan pesan

```javascript
console.group("Pesanan");
console.log("Kopi");
console.log("Teh");
console.groupEnd();
```

**Output:**

```text
Pesanan
  Kopi
  Teh
```

### code snipet 5: Menghitung pemanggilan

```javascript
function klik() { console.count("klik"); }
klik();
klik();
klik();
```

**Output:**

```text
klik: 1
klik: 2
klik: 3
```

## Security and Privacy
Jangan mencetak kata sandi, token, atau data pribadi ke konsol, dan bersihkan log sebelum aplikasi dirilis.

## Technical Summary
Tampilan output dapat berbeda antara browser dan Node.js.

## Spesifications
Console API tersedia di browser dan Node.js.

## Compability
| Teknologi | Dukungan / padanan |
|---|---|
| Python | print dan logging |
| Java | System.out.println |
| PHP | var_dump dan error_log |
| Kotlin | println |

## Reference
- W3Schools. (2026). *JavaScript Debugging: Console*. https://www.w3schools.com/js/js_debugging_console.asp
