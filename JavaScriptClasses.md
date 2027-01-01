---
date: 2026-12-29T10:00:00+07:00
title: "JavaScript Classes"
group: ""
sorts: 1
terms: "programing"
owner: Muhammad Hafidz Rahman Hakim
description: "Dokumentasi tentang konsep class, constructor, object, dan method dalam JavaScript."
---

## General

JavaScript Classes adalah pola atau cetak biru yang digunakan untuk membuat objek. Fitur ini diperkenalkan pada ECMAScript 2015 (ES6) agar pembuatan objek dengan struktur dan perilaku yang serupa menjadi lebih teratur.

Class dibuat menggunakan kata kunci `class`. Di dalamnya, kita dapat mendefinisikan `constructor()` untuk memberikan nilai awal pada properti objek. Class sendiri bukan objek, melainkan rancangan untuk membentuk objek. Objek dibuat dengan kata kunci `new` diikuti nama class dan argumen yang diperlukan.

Selain constructor, class juga dapat memiliki method, yaitu fungsi yang menjadi bagian dari class dan dapat dijalankan oleh objek yang dibuat darinya.

## Attribute

| Komponen | Penjelasan |
|---|---|
| `class` | Kata kunci untuk mendeklarasikan sebuah class. |
| Nama class | Identitas atau nama dari rancangan objek. |
| `constructor()` | Method khusus yang berjalan otomatis ketika objek baru dibuat. |
| Parameter | Nilai yang dikirim saat membuat objek dan diterima constructor atau method. |
| `this` | Mengacu pada objek yang sedang menggunakan properti atau method tersebut. |
| Properti | Data atau karakteristik yang dimiliki oleh objek. |
| `new` | Kata kunci untuk membuat objek berdasarkan sebuah class. |
| Method | Fungsi yang didefinisikan di dalam class untuk melakukan suatu tindakan. |
| Strict mode | Aturan JavaScript yang diterapkan pada kode class; variabel harus dideklarasikan sebelum digunakan. |

## Example

Contoh berikut menggunakan situasi berbeda dari contoh pada sumber dan dibuat sederhana agar mudah dipahami. Jalankan setiap contoh secara terpisah.

### code snipet 1

**Membuat objek produk dengan constructor**

```javascript
class Produk {
  constructor(nama, harga) {
    this.nama = nama;
    this.harga = harga;
  }
}

const barang = new Produk("Buku", 15000);
console.log(barang.nama);
console.log(barang.harga);
```

Constructor mengisi properti `nama` dan `harga` saat objek `barang` dibuat.

### code snipet 2

**Membuat beberapa objek dari satu class**

```javascript
class Hewan {
  constructor(nama) {
    this.nama = nama;
  }
}

const hewan1 = new Hewan("Kucing");
const hewan2 = new Hewan("Kelinci");

console.log(hewan1.nama);
console.log(hewan2.nama);
```

Satu class dapat digunakan untuk membuat banyak objek dengan nilai properti yang berbeda.

### code snipet 3

**Menambahkan method untuk menampilkan informasi**

```javascript
class Anggota {
  constructor(nama) {
    this.nama = nama;
  }

  sapa() {
    return "Halo, nama saya " + this.nama;
  }
}

const orang = new Anggota("Rina");
console.log(orang.sapa());
```

Method `sapa()` merupakan fungsi milik class yang dapat dipanggil melalui objek.

### code snipet 4

**Method dengan parameter**

```javascript
class Kalkulator {
  tambah(angka1, angka2) {
    return angka1 + angka2;
  }
}

const hitung = new Kalkulator();
console.log(hitung.tambah(8, 4));
```

Method `tambah()` menerima dua parameter, kemudian mengembalikan hasil penjumlahannya.

### code snipet 5

**Mengubah nilai properti objek**

```javascript
class Tanaman {
  constructor(nama, tinggi) {
    this.nama = nama;
    this.tinggi = tinggi;
  }

  tumbuh(pertambahan) {
    this.tinggi += pertambahan;
  }
}

const bunga = new Tanaman("Mawar", 10);
bunga.tumbuh(5);

console.log(bunga.tinggi);
```

Method `tumbuh()` menambah nilai tinggi tanaman. Properti objek dapat diperbarui melalui method.

## Security and Privacy

Class bukan fitur keamanan yang secara otomatis melindungi data. Informasi yang disimpan sebagai properti objek tetap dapat diakses sesuai aturan visibilitas JavaScript. Karena itu, jangan menaruh kata sandi, token, atau informasi rahasia di dalam objek yang dapat diakses oleh kode yang tidak tepercaya.

Validasi nilai yang diterima constructor dan method, terutama jika nilainya berasal dari pengguna. Hindari menjalankan atau menampilkan masukan pengguna sebagai kode. Untuk data sensitif, gunakan mekanisme keamanan yang sesuai seperti autentikasi, otorisasi, dan penyimpanan aman di sisi server. Class membantu mengatur kode, bukan menggantikan mekanisme perlindungan tersebut.

## Technical Summary

- Class dideklarasikan menggunakan kata kunci `class`.
- Class merupakan template untuk membuat objek, bukan objek itu sendiri.
- Objek dibuat menggunakan `new`.
- `constructor()` dijalankan otomatis saat objek baru dibuat dan biasanya digunakan untuk menginisialisasi properti.
- Jika constructor tidak ditulis, JavaScript menyediakan constructor kosong secara otomatis.
- Class dapat memiliki satu constructor dan sejumlah method.
- Method dapat mengakses properti objek melalui `this` serta menerima parameter.
- Sintaks class mengikuti aturan strict mode. Variabel harus dideklarasikan, misalnya menggunakan `let` atau `const`, sebelum digunakan.

Pola dasar:

```javascript
class NamaClass {
  constructor(parameter) {
    this.properti = parameter;
  }

  namaMethod() {
    return this.properti;
  }
}

const objek = new NamaClass("nilai");
```

## Spesifications

| Spesifikasi | Keterangan |
|---|---|
| Teknologi | JavaScript |
| Fitur | Classes dan Objects |
| Standar pengenalan | ECMAScript 2015 (ES6) |
| Kata kunci utama | `class`, `constructor`, `new`, `this` |
| Struktur | Properti, constructor, dan method |
| Cara membuat objek | `new NamaClass()` |
| Aturan eksekusi | Mengikuti strict mode |
| Kegunaan | Membuat objek dengan struktur dan perilaku yang dapat digunakan kembali |

## Compability

| Teknologi / Lingkungan | Kompatibilitas | Keterangan |
|---|---|---|
| Browser modern | Didukung | Browser modern mendukung sintaks class ES6. |
| Google Chrome | Didukung | Dapat menjalankan class JavaScript pada versi modern. |
| Mozilla Firefox | Didukung | Mendukung class dan constructor ES6. |
| Microsoft Edge | Didukung | Mendukung class pada versi modern. |
| Safari | Didukung | Mendukung sintaks class pada versi modern. |
| Node.js | Didukung | Class dapat digunakan dalam program JavaScript sisi server. |
| HTML | Terintegrasi | JavaScript class dapat digunakan dalam skrip pada halaman HTML. |

## Reference

- https://www.w3schools.com/js/js_classes.asp
