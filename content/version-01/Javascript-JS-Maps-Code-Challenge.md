---
date: 2026-12-26T04:33:00+07:00
title: "JS Maps"
group: "javascript"
sorts: 95
terms: "programming"
owner: Noya Shafana Meshia Ave
description: "Documentation on using Map in JavaScript through set, get, has, delete, size, for...of, and forEach operations, complete with application examples and output."

---

## General

**JS Maps** menguji pemahaman penggunaan objek `Map` dalam bahasa pemrograman JavaScript melalui lima latihan kode. Peserta diminta menyimpan dan mengelola pasangan *key-value* menggunakan metode `set()`, `get()`, `has()`, dan `delete()`, serta memanfaatkan properti `size` untuk mengetahui jumlah elemen. Penerapannya meliputi penyimpanan data mahasiswa, informasi produk, stok barang, nilai mata kuliah, dan perhitungan total belanja. Data dalam objek `Map` dapat ditelusuri menggunakan perulangan `for...of` dan metode `forEach()`. Hasil setiap latihan ditampilkan menggunakan fungsi `console.log()`.

## Attribute

- **Judul Halaman:** JS Maps
- **Bahasa Pemrograman:** JavaScript
- **Topik Utama:** Penyimpanan dan pengelolaan data menggunakan objek Map.
- **Objek:** `Map`.
- **Metode:** `set()`, `get()`, `has()`, `delete()`, `forEach()`.
- **Properti:** `size`.
- **Struktur Perulangan:** `for...of`.
- **Fungsi Output:** `console.log()`.
- **Kata Kunci:** JavaScript Map, Key-Value, Data Collection, Map Methods.
- **Penulis / Penguji:** Noya Shafana Meshia Ave
- **Tanggal Pembaruan:** 2026-12-26
- **Format Keluaran:** Markdown (`.md`) dengan blok kode dan blok **Output**.

## Example

### code snippet 1

Penerapan objek `Map` dan metode `set()` untuk menyimpan informasi mahasiswa, kemudian mengambil data menggunakan metode `get()`:

```javascript id="n8q4vx"
const mahasiswa = new Map();

mahasiswa.set("nama", "Noya");
mahasiswa.set("jurusan", "Ilmu Perpustakaan");
mahasiswa.set("semester", 3);

console.log(
    mahasiswa.get("nama"),
    mahasiswa.get("jurusan"),
    mahasiswa.get("semester")
);
```

**Output**

```text id="h8t3wp"
Noya Ilmu Perpustakaan 3
```

### code snippet 2

Penerapan metode `has()` untuk memeriksa keberadaan key dan `delete()` untuk menghapus data dari objek `Map`:

```javascript id="m2v6ky"
const produk = new Map();

produk.set("nama", "Kopi Susu");
produk.set("harga", 18000);

console.log(produk.has("harga"));

produk.delete("harga");

console.log(produk.has("harga"));
```

**Output**

```text id="q5x7cz"
true
false
```

### code snippet 3

Penerapan objek `Map` untuk menyimpan data stok barang, memperbarui nilai menggunakan `set()`, dan mengetahui jumlah elemen melalui properti `size`:

```javascript id="k7w3nf"
const stok = new Map([
    ["Apel", 10],
    ["Jeruk", 15],
    ["Mangga", 8]
]);

stok.set("Apel", 20);

console.log(stok.get("Apel"), stok.size);
```

**Output**

```text id="b4r9sd"
20 3
```

### code snippet 4

Penerapan perulangan `for...of` untuk menelusuri pasangan key-value dan menampilkan daftar mata kuliah beserta nilai grade:

```javascript id="v6j2mp"
const nilai = new Map([
    ["Algoritma", "A"],
    ["Basis Data", "B"],
    ["Statistika", "A"]
]);

for (const [mataKuliah, grade] of nilai) {
    console.log(mataKuliah + ": " + grade);
}
```

**Output**

```text id="x3c8qa"
Algoritma: A
Basis Data: B
Statistika: A
```

### code snippet 5

Penerapan metode `forEach()` untuk menelusuri nilai setiap barang dan menghitung total belanja:

```javascript id="z9f5kw"
const belanja = new Map([
    ["Buku", 25000],
    ["Pulpen", 5000],
    ["Penggaris", 7000]
]);

let total = 0;

belanja.forEach(h => total += h);

console.log("Total: " + total);
```

**Output**

```text id="c2y7rb"
Total: 37000
```

## Security and Privacy

Hindari menyimpan token rahasia, kata sandi, atau informasi autentikasi sensitif dalam struktur memori yang dapat dibaca oleh skrip pihak ketiga pada halaman yang sama. Penggunaan objek `Map` tidak secara otomatis memberikan perlindungan terhadap akses data oleh skrip lain.

## Technical Summary

JavaScript menyediakan objek `Map` untuk menyimpan pasangan key-value dengan urutan penyisipan yang dipertahankan. Metode `set()` digunakan untuk menambahkan atau memperbarui nilai, `get()` untuk mengambil nilai berdasarkan key, `has()` untuk memeriksa keberadaan key, dan `delete()` untuk menghapus elemen. Properti `size` digunakan untuk mengetahui jumlah pasangan key-value yang tersimpan. Metode `forEach()` dan struktur perulangan `for...of` dapat digunakan untuk menelusuri seluruh elemen. Apabila key yang sama dimasukkan kembali menggunakan `set()`, nilai sebelumnya akan diperbarui tanpa menambah jumlah elemen dalam `Map`.

## Specifications

- **Bahasa:** JavaScript
- **Standar:** ECMAScript 2015 (ES6)
- **Objek:** `Map`
- **Metode:** `set()`, `get()`, `has()`, `delete()`, `forEach()`.
- **Properti:** `size`.
- **Struktur Perulangan:** `for...of`.
- **Fungsi Output:** `console.log()`.
- **Konsep:** Key-Value Storage dan Data Collection.

## Compatibility

| Teknologi / Target | Tingkat Kompatibilitas | Catatan |
|---|---|---|
| ECMAScript 2015 (ES6) | Didukung | Objek Map diperkenalkan pada ES6. |
| ECMAScript 6+ (ES6+) | Didukung | Mendukung seluruh metode dan properti Map yang digunakan. |
| Browser Modern | Didukung | Objek Map tersedia pada browser modern. |
| Node.js | Didukung | Mendukung objek Map melalui runtime JavaScript. |

## Reference

- MDN Web Docs. (n.d.). *Map*. https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map
- W3Schools. (n.d.). *JavaScript map challenges*. https://www.w3schools.com/js/js_challenges_maps.asp
