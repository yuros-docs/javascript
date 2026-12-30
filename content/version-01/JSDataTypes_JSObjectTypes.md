---
date: 2026-12-28T09:00:00+07:00
title: "JavaScript Object Types"
group: "JavaScript"
sorts: 14
terms: "programing"
owner: Syifa Nayla Putri
description: "Dokumentasi tipe data objek bawaan pada JavaScript"
---

## General

Variabel di JavaScript bisa bertipe primitif atau objek. Tipe primitif menyimpan nilai sederhana (`string`, `number`, `boolean`, `null`, `undefined`, `symbol`, `bigint`), sedangkan objek dapat menampung data yang lebih kompleks. Objek ditulis dengan `{ }` dan berisi properti berbentuk pasangan `nama: nilai` yang dipisahkan koma.

## Attribute

| Objek bawaan | Fungsi |
|---|---|
| `Array` | Daftar nilai yang diakses lewat indeks angka mulai dari 0 |
| `Map` | Pasangan kunci dan nilai, kuncinya boleh bertipe apa saja |
| `Set` | Kumpulan nilai tanpa duplikat |
| `WeakMap`, `WeakSet` | Versi `Map` dan `Set` dengan referensi lemah |
| `Math` | Konstanta dan fungsi matematika |
| `Date` | Pengolahan tanggal dan waktu |
| `RegExp` | Pencocokan pola teks |
| `Error` | Informasi kesalahan program |
| `JSON` | Konversi antara teks JSON dan objek |
| `Promise` | Hasil dari proses *asynchronous* |
| *Typed arrays* (contoh `Int8Array`, `Float32Array`) | *Array* angka dengan ukuran tetap |

## Example

### code snipet 1

Membuat objek dan mengakses propertinya.

```javascript
const buku = { judul: "Laskar Pelangi", penulis: "Andrea Hirata", tahun: 2005 };
console.log(buku.judul);
console.log(buku.tahun);
```

Output:

```text
Laskar Pelangi
2005
```

### code snipet 2

Menggunakan `Array`.

```javascript
const koleksi = ["Novel", "Kamus", "Jurnal"];
console.log(koleksi[0]);
console.log(koleksi.length);
```

Output:

```text
Novel
3
```

### code snipet 3

Menggunakan `Date`.

```javascript
const pinjam = new Date(2026, 11, 28);
console.log(pinjam.getDate());
console.log(pinjam.getMonth());
console.log(pinjam.getFullYear());
```

Output:

```text
28
11
2026
```

Nomor bulan dimulai dari 0, sehingga `11` berarti Desember.

### code snipet 4

Menggunakan `Set` dan `Map`.

```javascript
const subjek = new Set(["Sejarah", "Fiksi", "Sejarah"]);
console.log(subjek.size);

const rak = new Map([["A1", "Fiksi"]]);
console.log(rak.get("A1"));
```

Output:

```text
2
Fiksi
```

### code snipet 5

Memeriksa tipe dengan `typeof`.

```javascript
console.log(typeof "Perpustakaan");
console.log(typeof 3.14);
console.log(typeof { nama: "Syifa" });
console.log(typeof [1, 2]);
console.log(Array.isArray([1, 2]));
```

Output:

```text
string
number
object
object
true
```

## Security and Privacy

- Jangan menaruh data pribadi atau kata sandi di objek pada kode sisi *browser*.
- Ubah teks JSON dengan `JSON.parse()`, bukan `eval()`.
- Periksa data dari luar sebelum dipakai sebagai properti objek.

## Technical Summary

- *Array* termasuk objek, sehingga `typeof` menghasilkan `object`. Gunakan `Array.isArray()` untuk memastikannya.
- Indeks *array* dimulai dari 0.
- `const` pada objek mencegah penggantian variabel, tetapi isi properti masih bisa diubah.

## Spesifications

| Spesifikasi | Keterangan |
|---|---|
| Bahasa | JavaScript |
| Standar | ECMAScript |
| Penulisan objek | `{ }` |
| Penulisan *array* | `[ ]` |
| Ekstensi file | `.js` |

## Compability

| Teknologi | Keterangan |
|---|---|
| Browser modern | Mendukung objek bawaan yang umum; fitur baru seperti `Float16Array` perlu versi terbaru |
| Node.js | Mendukung objek bawaan yang umum |
| JSON | Objek dapat diubah menjadi teks JSON dan sebaliknya |
| TypeScript | Objek yang sama dapat diberi anotasi tipe |

## Reference

- W3Schools. (n.d.). *JavaScript built-in objects*. Retrieved December 28, 2026, from https://www.w3schools.com/js/js_datatypes_objects.asp
