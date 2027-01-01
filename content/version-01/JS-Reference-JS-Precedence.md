---
Date: 2026-12-27T09:00:00+07:00
Title: "JavaScript Operator Precedence"
Group: JavaScript
Sorts: 134
Terms: "Programing"
Owner: Nur Adelia Sispa
Description: "Explanation of the operator precedence order in JavaScript along with code examples."
---

## General

Operator precedence adalah aturan yang menentukan operator mana yang dikerjakan lebih dulu dalam satu ekspresi. Perkalian dan pembagian dikerjakan sebelum penjumlahan dan pengurangan. Operasi di dalam tanda kurung `()` didahulukan.

Jika prioritasnya sama, maka sebagian besar operator dikerjakan dari kiri ke kanan. Pengecualiannya antara lain pangkat `**` dan operator penugasan `=`, yang dikerjakan dari kanan ke kiri.

## Atribute

| Urutan | Operator | Keterangan |
|---|---|---|
| 1 | `()` | Pengelompokkan |
| 2 | `**` | Pangkat |
| 3 | `*`, `/`, `%`, | Kali, bagi, sisa bagi |
| 4 | `+`, `-` | Tambah, kurang |
| 5 | `<`, `>`, `<=`, `>=` | Perbandingan |
| 6 | `===`, `!==` | Kesamaan |
| 7 | `&&` | Logika DAN |
| 8 | `\|\|` | Logika ATAU |
| 9 | `=` | Penugasan |

## Example

Bentuk umum:

```javascript
const hasil = (nilai1 + nilai2) * nilai3;
```

### code snipet 1

Total jajan.

```javascript
const total = 2 * 3500 - 5000;
console.log(total);
```

Output:

```
12000
```

### code snipet 2

Menghitung rata-rata nilai.

```javascript
console.log(80 + 100 + 60 / 3);
console.log((80 + 100 + 60) / 3);
```

Output:

```
200
80
```

### code snipet 3

Membagi dan mengalikan.

```javascript
console.log(60 / 6 * 2);
console.log(60 / (6 * 2));
```

Output:

```
20
5
```

### code snipet 4

Urutan pangkat

```javascript
console.log(2 ** 3 ** 2);
console.log((2 ** 3) ** 2);
```

Output:

```
512
64
```

### code snipet 5

Syarat diskon.

```javascript
const punyaKupon = true;
const member = false;
console.log(punyaKupon || member && belanja > 50000);
console.log((punyaKupon || member) && belanja > 50000);
```

Output:

```
true
false
```

## Security and Privacy

- Salah urutan operator pada pemeriksaan izin bisa membuat akses terbuka tanpa sengaja, Gunakan tanda kurung agar jelas.

## Techinal Summary

- Tanda kurung mengubah urutan pengerjaan.
- `&&` lebih dulu daripada `||`.
- `??` tidak boleh dicampur langsung dengan `&&` atau `||` tanpa tanda kurung.

## Spesifications

| Item | Keterangan |
|---|---|
| Bahasa | JavaScript |
| Standar | ECMAScript |
| Jenis fitur | Aturan operator |

## Compability

| Teknologi | Dukungan | Keterangan |
|---|---|---|
| Browser modern | Ya | `**` dan `??` butuh versi yang terbaru |
| Node.js | Ya | Aturan yang sama |

## Reference

- W3Schools. (n.d.). JavaScript operator precedence. Retrieved December 27, 2026, from https://www.w3schools.com/js/js_precedence.asp
