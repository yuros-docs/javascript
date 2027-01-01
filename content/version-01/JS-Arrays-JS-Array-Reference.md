---
Date: 2026-12-27T09:00:00+07:00
Title: "JavaScript Array Reference"
Group: JavaScript
Sorts: 6
Terms: "Programing"
Owner: Nur Adelia Sispa
Description: "Explanation of array methods and properties in JavaScript along with code examples."
---

## General

Array adalah tempat untuk menyimpan banyak nilai dalam satu variabel. Setiap nilai memiliki nomor urut yang disebut index, yang dimulai dari 0.

Array Reference adalah daftar method dan properti yang bisa digunakan pada array, misalnya untuk menambah, menghapus, mencari, mengurutkan, dan mengolah data. Sebagian method mengubah array asli, sedangkan sebagian lainnya menghasilkan nilai atau array baru.

## Atribute

| Method / Properti | Fungsi |
|---|---|
| `push()` | Menambah elemen di akhir |
| `length` | Jumlah elemen |
| `pop()` | Menghapus elemen terakhir |
| `unshift` | Menambah elemen di awal |
| `map()` | Array baru dari hasil olahan |
| `reduce()` | Menggabungkan isi menjadi satu nilai |
| `includes()` | Mengecek apakah nilai ada |
| `index0f()` | Mencari index suatu nilai |
| `filter()` | Mengambil elemen yang lolos syarat |
| `join()` | Menggabungkan elemen menjadi teks |

## Example

Bentuk umum:

```javascript
const namaArray = [nilai1, nilai2];
namaArray.namaMethod();
```

### code snipet 1

Keranjang belanja.

```javascript
const keranjang = ["Sabun", "Sampo"];
keranjang.push("Odol");
keranjang.pop();
keranjang.unshift("Tisu");
console.log(keranjang.join(", "));
console.log(keranjang.lenght);
```

Output:

```
Tisu, Sabun, Sampo
3
```

### code snipet 2

Potongan harga.

```javascript
const harga = [10000, 25000];
const hargaPromo = harga.map((h) => h - 1000);
console.log(hargaPromo.join(", "));
```

Output:

```
9000, 24000
```

### code snipet 3

Menyaring nilai yang lulus

```javascript
const nilai = [60, 85, 90, 70];
const lulus = nilai.filter((n) => n >= 75);
console.log(lulus.join(", "));
```

Output:

```
85, 90
```

### code snipet 4

Total pengeluaran.

```javascript
const pengeluaran = [15000, 8000, 12000];
const total = pengeluaran.reduce((jumlah, n) => jumlah + n, 0);
console.log("Total: Rp" + total);
```

Output:

```
Total: Rp35000
```

### code snipet 5

Mencari nama di antrean

```javascript
const antrean = ["Rina", "Doni", "Sari"];
console.log(antrean.includes("Doni"));
console.log(antrean.index0f("Sari"));
```

Output:

```
true
2
```

## Security and Privacy

- Batasi ukuran array dari input pengguna agar aplikasi tidak kehabisan memori.
- Jangan menampilkan seluruh isi array jika berisi data pribadi.

## Technical Summary

- Index array dimulai dari 0.
- `sort()` tanpa fungsi pembanding mengurutkan nilai sebagai teks.
- `push()` mengubah array asli, sedangkan `map()` membuat array baru.

## Spesifications

| Item | Keterangan |
|---|---|
| Bahasa | JavaScript |
| Standar | ECMAScript |
| Jenis objek | `Array` |
| Ekstensi file | `.js` |

## Compability

| Teknologi | Dukungan | Keterangan |
|---|---|---|
| Chrome, Edge | Ya | Method terbaru perlu versi baru |
| Firefox | Ya | Method terbaru perlu versi baru |
| Safari | Ya | Method terbaru perlu versi baru |
| Node.js | Ya | `toSorted()` dan sejenisnya mulai versi 20 |

## Reference

- W3Schools. (n.d.). JavaScript array reference. Retrieved December 27, 2026, from https://www.w3schools.com/js/js_array_reference.asp
