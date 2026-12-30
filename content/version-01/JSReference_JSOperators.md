---
date: 2026-12-28T09:00:00+07:00
title: "JavaScript Operators Reference"
group: "JavaScript"
sorts: 133
terms: "programing"
owner: Syifa Nayla Putri
description: "Dokumentasi ringkas jenis-jenis operator pada JavaScript"
---

## General

Operator adalah simbol atau kata kunci untuk mengolah nilai dan variabel. Operator JavaScript dapat dikelompokkan menjadi penugasan, aritmetika, *string*, perbandingan, logika, *bitwise*, dan operator lain-lain.

## Attribute

| Kelompok | Operator |
|---|---|
| Penugasan | `=`, `+=`, `-=`, `*=`, `/=`, `%=` |
| Penugasan logika | `&&=`, `\|\|=`, `??=` |
| Aritmetika | `+`, `-`, `*`, `/`, `%`, `**`, `++`, `--` |
| *String* | `+`, `+=` |
| Perbandingan | `==`, `===`, `!=`, `!==`, `>`, `<`, `>=`, `<=` |
| Logika | `&&`, `\|\|`, `!`, `??` |
| *Bitwise* | `&`, `\|`, `^`, `~`, `<<`, `>>`, `>>>` |
| Lain-lain | `.`, `[]`, `?.`, `...`, `? :`, `=>`, `new`, `delete`, `in`, `instanceof`, `typeof`, `void`, `yield` |

## Example

### code snipet 1

Operator penugasan dan *string*.

```javascript
let stok = 10;
stok += 5;
console.log(stok);
stok %= 4;
console.log(stok);

let salam = "Selamat ";
salam += "Pagi";
console.log(salam);
```

Output:

```text
15
3
Selamat Pagi
```

### code snipet 2

Operator aritmetika.

```javascript
let y = 5;
console.log(y / 2);
console.log(y ** 2);
console.log(y % 2);
console.log(y++);
console.log(++y);
```

Output:

```text
2.5
25
1
5
7
```

`y++` menampilkan nilai lama lalu menambah, sedangkan `++y` menambah dulu lalu menampilkan.

### code snipet 3

Operator logika dan *nullish*.

```javascript
let x = 6, y = 3;
console.log(x < 10 && y > 1);
console.log(x === 5 || y === 5);
console.log(!(x === y));
console.log(0 || 10);
console.log(0 ?? 10);
```

Output:

```text
true
false
true
10
0
```

### code snipet 4

Operator *bitwise*.

```javascript
console.log(5 & 1);
console.log(5 | 1);
console.log(5 ^ 1);
console.log(~5);
console.log(5 << 1);
```

Output:

```text
1
5
4
-6
10
```

### code snipet 5

Operator lain-lain.

```javascript
const anggota = { nama: "Syifa" };
console.log(anggota.alamat?.kota);
console.log("nama" in anggota);

const rak = ["A1"];
const semua = [...rak, "A2"];
console.log(semua.length);
console.log(semua.length > 1 ? "Banyak" : "Satu");
```

Output:

```text
undefined
true
2
Banyak
```

## Security and Privacy

- Utamakan `===` dan `!==` untuk menghindari konversi tipe otomatis.
- Periksa input pengguna sebelum dihitung, karena `+` pada *string* akan menggabungkan teks, bukan menjumlahkan.
- Jangan menaruh data sensitif pada kode sisi *browser*.

## Technical Summary

- Operator *bitwise* mengubah angka menjadi bilangan 32 bit.
- `??` hanya memakai nilai pengganti jika sisi kiri `null` atau `undefined`, berbeda dengan `||`.
- `?.` mencegah error saat mengakses properti dari nilai yang tidak ada.

## Spesifications

| Spesifikasi | Keterangan |
|---|---|
| Bahasa | JavaScript |
| Standar | ECMAScript |
| Ekstensi file | `.js` |

## Compability

| Teknologi | Keterangan |
|---|---|
| Browser modern | Operator di atas didukung |
| Node.js | Operator di atas didukung pada versi baru |
| Browser lama | `??`, `?.`, dan `&&=` mungkin belum didukung |
| TypeScript | Memakai operator yang sama |

## Reference

- W3Schools. (n.d.). *JavaScript operators reference*. Retrieved December 28, 2026, from https://www.w3schools.com/js/js_operators_reference.asp
