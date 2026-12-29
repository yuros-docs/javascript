---
date: 2026-12-29T13:07:00+07:00
title: "JavaScript Array Search"
group: "JavaScript"
sorts: 7
terms: "programming"
owner: Sarah Nabila Ramadhanti
description: "Documentation for array search methods in JavaScript, including indexOf(), lastIndexOf(), includes(), find(), findIndex(), findLast(), and findLastIndex()."
---

## General
JavaScript menyediakan berbagai metode pencarian array untuk menemukan posisi indeks, keberadaan elemen, maupun nilai elemen yang memenuhi kondisi tertentu. Metode pencarian berbasis nilai dan posisi meliputi `indexOf()`, `lastIndexOf()`, dan `includes()`, sedangkan pencarian berbasis fungsi pengujian/kondisi meliputi `find()`, `findIndex()`, `findLast()`, dan `findLastIndex()`.

## Attribute
Berikut adalah parameter dan atribut utama yang digunakan pada dokumentasi metode pencarian array JavaScript:
- **`item` / `search-item`**: Nilai elemen yang dicari pada metode `indexOf()`, `lastIndexOf()`, dan `includes()`.
- **`start`**: Parameter opsional untuk menentukan posisi awal pencarian (nilai negatif menghitung dari akhir array).
- **`value`**: Nilai elemen saat ini yang dikirimkan ke fungsi *callback* pada `find()` dan `findIndex()`.
- **`index`**: Indeks elemen saat ini yang dikirimkan ke fungsi *callback* pada `find()` dan `findIndex()`.
- **`array`**: Referensi array itu sendiri yang dikirimkan ke fungsi *callback* pada `find()` dan `findIndex()`.
- **Kondisi / Predikat (`x => x > 40`)**: Ekspresi kondisi yang digunakan pada `findLast()` dan `findLastIndex()` untuk mencari dari akhir array.

## Example
Berikut adalah 5 contoh kode berbeda yang diambil dari dokumentasi JavaScript Array Search di W3Schools:

### Code snippet 1
Mencari posisi kemunculan pertama elemen `"Apple"` menggunakan `indexOf()` (dengan penyesuaian posisi berbasis 1).

```javascript
const fruits = ["Apple", "Orange", "Apple", "Mango"];
let position = fruits.indexOf("Apple") + 1;
```

### Code snippet 2
Mencari posisi kemunculan terakhir elemen `"Apple"` menggunakan `lastIndexOf()`.

```javascript
const fruits = ["Apple", "Orange", "Apple", "Mango"];
let position = fruits.lastIndexOf("Apple") + 1;
```

### Code snippet 3
Memeriksa apakah `"Mango"` ada di dalam array menggunakan `includes()` (termasuk dukungan pengecekan `NaN`).

```javascript
const fruits = ["Banana", "Orange", "Apple", "Mango"];
fruits.includes("Mango"); // is true
```

### Code snippet 4
Mengembalikan nilai elemen pertama yang lebih besar dari `18` menggunakan fungsi pengujian pada `find()`.

```javascript
const numbers = [4, 9, 16, 25, 29];
let first = numbers.find(myFunction);

function myFunction(value, index, array) {
  return value > 18;
}
```

### Code snippet 5
Mencari nilai elemen terakhir yang memenuhi kondisi `x > 40` dari akhir array menggunakan `findLast()` (fitur ES2023).

```javascript
const temp = [27, 28, 30, 40, 42, 35, 30];
let high = temp.findLast(x => x > 40);
```

## Security and Privacy
Metode pencarian array bekerja secara lokal di memori *runtime* JavaScript dan tidak mengirim data secara langsung ke jaringan. Namun, jika array menyimpan data sensitif (seperti token, kredensial, atau informasi pribadi), penggunaan fungsi *callback* yang tidak terkontrol atau pemaparan hasil pencarian ke *console* maupun DOM dapat membuka risiko kebocoran data. Selain itu, validasi tipe dan batas indeks perlu dijaga agar nilai sentinel seperti `-1` (pada `indexOf()` / `lastIndexOf()` / `findIndex()` / `findLastIndex()`) tidak disalahgunakan sebagai indeks akses array.

## Technical Summary
`indexOf()` dan `lastIndexOf()` mengembalikan `-1` jika item tidak ditemukan, dengan `indexOf()` mencari dari awal dan `lastIndexOf()` mencari dari akhir. `includes()` diperkenalkan pada ECMAScript 2016 dan mengembalikan nilai boolean (`true`/`false`), termasuk mengenali `NaN`. `find()` dan `findIndex()` mengevaluasi elemen secara berurutan menggunakan fungsi *callback* berparameter `(value, index, array)`, sedangkan `findLast()` dan `findLastIndex()` ditambahkan pada ES2023 (ECMAScript 2023) untuk menelusuri array dari belakang.

## Spesifications
- **Bahasa**: JavaScript (ECMAScript)
- **Standar Fitur**: ES2016 (`includes()`), ES2023 (`findLast()`, `findLastIndex()`)
- **Metode Pencarian**: `indexOf()`, `lastIndexOf()`, `includes()`, `find()`, `findIndex()`, `findLast()`, `findLastIndex()`
- **Dukungan Browser Modern (ES2023)**: Chrome 110 (Feb 2023), Edge 110 (Feb 2023), Firefox 115 (Jul 2023), Safari 16.4 (Mar 2023), Opera 96 (May 2023)

## Compability
Berikut adalah kompatibilitas metode pencarian array JavaScript dengan lingkungan dan teknologi terkait:

| Teknologi / Komponen | Status Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| Chrome 110+ / Edge 110+ | Kompatibel | Mendukung seluruh metode termasuk fitur ES2023 (`findLast`, `findLastIndex`) sejak Feb 2023 |
| Firefox 115+ | Kompatibel | Mendukung fitur ES2023 sejak Jul 2023 |
| Safari 16.4+ | Kompatibel | Mendukung fitur ES2023 sejak Mar 2023 |
| Opera 96+ | Kompatibel | Mendukung fitur ES2023 sejak May 2023 |
| Browser / Runtime Pra-ES2016 & Pra-ES2023 | Kompatibel Sebagian | `indexOf()` lebih luas dukungannya dibanding `includes()` (ES2016) dan `findLast()`/`findLastIndex()` (ES2023) |

## Reference
- W3Schools. (n.d.). *JavaScript Array Search*. W3Schools Online Web Tutorials. https://www.w3schools.com/js/js_array_search.asp
- Ecma International. (2023). ECMAScript 2023 language specification (ECMA-262). https://tc39.es/ecma262/
