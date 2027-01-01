---
date: 2026-12-28T09:00:00+07:00
title: "JavaScript Comparisons"
group: "JavaScript"
sorts: 122
terms: "programing"
owner: Syifa Nayla Putri
description: "Dokumentasi operator perbandingan pada JavaScript"
---

## General

Operator perbandingan dipakai untuk membandingkan dua nilai. Hasilnya selalu berupa *boolean*, yaitu `true` atau `false`, sehingga sering digunakan pada percabangan untuk menentukan tindakan program.

## Attribute

| Operator | Arti |
|---|---|
| `==` | Sama nilainya, tipe data boleh dikonversi |
| `===` | Sama nilai dan tipe datanya |
| `!=` | Tidak sama nilainya |
| `!==` | Berbeda nilai atau tipe datanya |
| `>` | Lebih besar |
| `<` | Lebih kecil |
| `>=` | Lebih besar atau sama dengan |
| `<=` | Lebih kecil atau sama dengan |

## Example

### code snipet 1

Menguji kesamaan nilai dan tipe data.

```javascript
let x = 5;
console.log(x == 8);
console.log(x == "5");
console.log(x === "5");
console.log(x != 8);
console.log(x !== "5");
```

Output:

```text
false
true
false
true
true
```

### code snipet 2

Membandingkan besar kecil angka.

```javascript
let stok = 5;
console.log(stok > 8);
console.log(stok < 8);
console.log(stok >= 5);
console.log(stok <= 4);
```

Output:

```text
false
true
true
false
```

### code snipet 3

Membandingkan *string* berdasarkan urutan karakter.

```javascript
console.log("A" < "B");
console.log("20" < "5");
console.log("apel" < "Apel");
```

Output:

```text
true
true
false
```

`"20" < "5"` bernilai `true` karena karakter pertama `2` lebih kecil daripada `5`. Huruf kapital juga berurutan lebih dulu daripada huruf kecil.

### code snipet 4

Membandingkan tipe data yang berbeda.

```javascript
console.log(2 < "12");
console.log("2" < "12");
console.log(2 == "John");
console.log("" == 0);
```

Output:

```text
true
false
false
true
```

### code snipet 5

Mengubah input menjadi angka sebelum dibandingkan.

```javascript
function cekUmur(input) {
  let umur = Number(input);
  if (isNaN(umur)) {
    return "Bukan angka";
  }
  return umur < 17 ? "Kartu anak" : "Kartu dewasa";
}

console.log(cekUmur("15"));
console.log(cekUmur("20"));
console.log(cekUmur("abc"));
```

Output:

```text
Kartu anak
Kartu dewasa
Bukan angka
```

## Security and Privacy

- Utamakan `===` dan `!==` agar konversi tipe otomatis tidak menimbulkan hasil yang tidak diharapkan.
- Periksa input pengguna sebelum dibandingkan. `Number("")` menghasilkan `0`, jadi input kosong perlu dicek terpisah.
- Pemeriksaan kata sandi atau hak akses harus dilakukan di server, bukan hanya di *browser*.

## Technical Summary

- Saat angka dibandingkan dengan *string*, *string* diubah menjadi angka (kecuali pada `===` dan `!==`).
- *String* kosong diubah menjadi `0`.
- *String* yang bukan angka menjadi `NaN`, sehingga `==`, `<`, dan `>` terhadap angka menghasilkan `false`.
- Dua *string* dibandingkan karakter demi karakter.

## Spesifications

| Spesifikasi | Keterangan |
|---|---|
| Bahasa | JavaScript |
| Standar | ECMAScript |
| Ekstensi file | `.js` |
| Tipe hasil | `boolean` |

## Compability

| Teknologi | Keterangan |
|---|---|
| Browser modern | Semua operator didukung |
| Node.js | Semua operator didukung |
| TypeScript | Operator sama, tetapi perbandingan antartipe yang tidak cocok dapat ditandai sebagai error |

## Reference

- W3Schools. (n.d.). *JavaScript comparison operators*. Retrieved December 28, 2026, from https://www.w3schools.com/js/js_comparisons.asp
