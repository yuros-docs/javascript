---
date: 2026-12-28T09:00:00+07:00
title: "JavaScript Code Blocks"
group: "JavaScript"
sorts: 148
terms: "programing"
owner: syifa-nayla-putri
description: "Dokumentasi blok kode dan cakupan variabel pada JavaScript"
---

## General

*Code block* (blok kode) adalah kumpulan pernyataan yang diapit kurung kurawal `{ }` dan diperlakukan sebagai satu kesatuan. Blok kode berperan dalam mengatur alur jalannya program serta membatasi cakupan (*scope*) variabel.

## Attribute

| Atribut | Penjelasan |
|---|---|
| `{ }` | Penanda awal dan akhir blok |
| Blok fungsi | Isi fungsi selalu ditulis di dalam blok |
| Blok percabangan | Dipakai pada `if` dan `else` |
| Blok perulangan | Dipakai pada `for` dan `while` |
| *Block scope* | Variabel `let` dan `const` hanya berlaku di dalam bloknya |
| *Standalone block* | Blok yang berdiri sendiri tanpa `if`, fungsi, atau perulangan |

## Example

### code snipet 1

Blok kode pada fungsi.

```javascript
function sapa() {
  console.log("Halo");
  console.log("Selamat membaca");
}

sapa();
```

Output:

```text
Halo
Selamat membaca
```

### code snipet 2

Blok kode pada percabangan.

```javascript
let stok = 0;

if (stok > 0) {
  console.log("Buku tersedia");
} else {
  console.log("Buku sedang dipinjam");
}
```

Output:

```text
Buku sedang dipinjam
```

### code snipet 3

Blok kode pada perulangan.

```javascript
for (let i = 1; i <= 3; i++) {
  console.log("Rak " + i);
}
```

Output:

```text
Rak 1
Rak 2
Rak 3
```

### code snipet 4

Cakupan variabel di dalam blok.

```javascript
{
  let kode = "A01";
  console.log(kode);
}

console.log(typeof kode);
```

Output:

```text
A01
undefined
```

### code snipet 5

*Standalone block* dengan nama variabel yang sama di luar blok.

```javascript
let total = 10;

{
  let total = 5 * 4;
  console.log(total);
}

console.log(total);
```

Output:

```text
20
10
```

## Security and Privacy

- Gunakan `let` dan `const` agar variabel tidak bocor ke cakupan yang lebih luas.
- *Block scope* membantu kerapian kode, tetapi bukan pengaman data rahasia karena kode di *browser* tetap bisa dilihat pengguna.
- Hindari `var` untuk variabel sementara, karena `var` tidak dibatasi oleh blok.

## Technical Summary

- Blok menggabungkan beberapa pernyataan menjadi satu unit.
- `let` dan `const` bersifat *block-scoped*.
- Blok berdiri sendiri berguna untuk variabel sementara dan mencegah bentrok nama.

## Spesifications

| Spesifikasi | Keterangan |
|---|---|
| Bahasa | JavaScript |
| Standar | ECMAScript |
| `let` dan `const` | Diperkenalkan pada ES2015 (ES6) |
| Ekstensi file | `.js` |

## Compability

| Teknologi | Keterangan |
|---|---|
| Browser modern | Mendukung blok kode, `let`, dan `const` |
| Node.js | Mendukung penuh |
| Java dan C | Sama-sama memakai `{ }` untuk menandai blok |
| Python | Tidak memakai `{ }` untuk blok, melainkan indentasi |

## Reference

- W3Schools. (n.d.). *JavaScript code blocks*. Retrieved December 28, 2026, from https://www.w3schools.com/js/js_codeblocks.asp
