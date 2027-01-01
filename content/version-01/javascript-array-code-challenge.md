---
date: 2026-12-29T00:05:00+07:00
title: "JS Arrays Code Challenge"
group: "JavaScript"
sorts: 1
terms: "programing"
owner: Ahmad Haikal Farrih
description: "Code challenge practice and explanation for creating, accessing, modifying, and checking the length of arrays in JavaScript."
---

## General

Pada tantangan kode (*code challenge*) ini, pengguna diminta untuk mempraktikkan dasar-dasar penggunaan *array* pada bahasa pemrograman JavaScript. *Soal* umumnya mencakup cara membuat *array* dengan tanda kurung siku `[]`, mengakses elemen menggunakan indeks berbasis nol, mengubah nilai elemen pada indeks tertentu, menambahkan elemen baru menggunakan metode `push()`, serta mengetahui jumlah elemen di dalam *array* dengan properti `length`.

Latihan ini bertujuan untuk melatih pemahaman mengenai cara menyimpan banyak nilai dalam satu variabel serta memanipulasi urutan dan isi data di dalamnya secara sederhana.

## Attribute

* **Kurung siku `[]`**: Digunakan untuk mendeklarasikan *array* baru.
* **Indeks berbasis nol**: Elemen pertama berada pada indeks `0`.
* **`push()`**: Metode untuk menambahkan satu atau lebih elemen baru di bagian akhir *array*.
* **`pop()`**: Metode untuk menghapus elemen terakhir dari *array*.
* **`length`**: Properti untuk mengembalikan jumlah total elemen di dalam *array*.

## Example

### code snipet 1

Membuat *array* berisi daftar nama buah dan mengakses elemen kedua (indeks `1`).

```javascript
const fruits = ["Apel", "Mangga", "Jeruk"];
console.log(fruits[1]);
```

**Output:**

```text
Mangga
```

### code snipet 2

Mengubah nilai elemen pertama di dalam *array* daftar warna.

```javascript
const colors = ["Merah", "Biru", "Hijau"];
colors[0] = "Kuning";
console.log(colors);
```

**Output:**

```text
["Kuning", "Biru", "Hijau"]
```

### code snipet 3

Menambahkan data kota baru ke akhir *array* menggunakan metode `push()`.

```javascript
const cities = ["Jakarta", "Bandung"];
cities.push("Surabaya");
console.log(cities);
```

**Output:**

```text
["Jakarta", "Bandung", "Surabaya"]
```

### code snipet 4

Menampilkan jumlah elemen di dalam *array* menggunakan properti `length`.

```javascript
const scores = [80, 90, 75, 88];
console.log("Jumlah data:", scores.length);
```

**Output:**

```text
Jumlah data: 4
```

### code snipet 5

Menghapus elemen terakhir menggunakan `pop()` lalu menampilkan elemen yang dihapus dan sisa isi *array*.

```javascript
const queue = ["Budi", "Siti", "Andi"];
const removed = queue.pop();
console.log("Dihapus:", removed);
console.log("Sisa antrean:", queue);
```

**Output:**

```text
Dihapus: Andi
Sisa antrean: ["Budi", "Siti"]
```

## Security and Privacy

Tidak ada dampak langsung terhadap keamanan dan privasi pada latihan dasar *array*.

## Technical Summary

*Array* pada JavaScript adalah objek global yang menyimpan sekumpulan nilai berurutan dengan indeks numerik berbasis nol dan ukuran yang dinamis.

## Spesifications

* Bagian dari standar ECMAScript (ES1 dan seterusnya).
* Mendukung penyimpanan berbagai tipe data di dalam satu *array*.

## Compability

| Teknologi | Status | Keterangan |
| :--- | :--- | :--- |
| Modern Web Browsers & Node.js | Kompatibel | Didukung penuh pada seluruh browser modern dan Node.js. |

## Reference

* W3Schools. (n.d.). *JS Arrays Code Challenge*. Diakses pada 29 Desember 2026, dari https://www.w3schools.com/js/js_challenges_arrays.asp
