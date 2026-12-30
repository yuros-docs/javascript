---
date: 2026-12-24T09:00:00+07:00
title: "JavaScript Object Constructors"
group: "JavaScript"
sorts: 112
terms: "programing"
owner: Muhammad Hafidz Rahman Hakim
description: "Penjelasan fungsi konstruktor objek dalam JavaScript, cara membuat objek, mengatur properti, serta menambahkan metode melalui prototype."
---

## General

**Object constructor** adalah fungsi khusus yang digunakan sebagai pola untuk membuat beberapa objek dengan jenis dan susunan properti yang serupa. Cara ini berguna ketika sebuah program perlu menghasilkan banyak objek tanpa menuliskan struktur objek dari awal berulang kali.

Fungsi konstruktor biasanya diawali huruf kapital sebagai kebiasaan penamaan agar mudah dibedakan dari fungsi biasa. Di dalam konstruktor, kata kunci `this` merujuk pada objek yang sedang dibuat. Objek baru dibuat dengan memanggil konstruktor menggunakan kata kunci `new`.

Setiap objek yang dihasilkan dapat memiliki nilai properti yang berbeda. Konstruktor juga dapat memberikan nilai bawaan, sedangkan properti atau metode tambahan yang ingin digunakan bersama dapat ditempatkan pada `prototype` konstruktor.

## Attribute

| Atribut / Konsep | Penjelasan |
|---|---|
| Constructor function | Fungsi yang menjadi cetak biru untuk membuat objek dengan struktur serupa. |
| `new` | Kata kunci untuk membuat objek baru dari fungsi konstruktor. |
| `this` | Mengacu pada objek yang sedang dibentuk atau digunakan. |
| Parameter | Nilai masukan yang diberikan saat objek dibuat. |
| Property | Data atau karakteristik yang dimiliki oleh objek. |
| Default value | Nilai awal yang diberikan konstruktor dan digunakan jika objek dibuat. |
| Method | Fungsi yang menjadi bagian dari objek dan dapat menjalankan suatu tindakan. |
| `prototype` | Tempat untuk menambahkan properti atau metode yang dapat digunakan oleh objek-objek dari konstruktor yang sama. |
| Instance | Objek tertentu yang dihasilkan dari sebuah fungsi konstruktor. |

## Example

Contoh berikut menggunakan tema yang berbeda dari contoh pada sumber. Semua kode dibuat sederhana agar mudah dipahami. Jalankan setiap contoh secara terpisah di lingkungan JavaScript.

### code snipet 1

Membuat beberapa objek produk menggunakan satu fungsi konstruktor.

```javascript
function Produk(nama, harga) {
  this.nama = nama;
  this.harga = harga;
}

const produk1 = new Produk("Buku", 25000);
const produk2 = new Produk("Pensil", 5000);

console.log(produk1.nama);
console.log(produk2.harga);
```

**Penjelasan:** `Produk` menjadi pola pembuatan objek. Setiap pemanggilan dengan `new` menghasilkan objek baru yang memiliki properti `nama` dan `harga`.

### code snipet 2

Memberikan nilai bawaan untuk properti objek.

```javascript
function Kendaraan(merek, warna) {
  this.merek = merek;
  this.warna = warna;
  this.roda = 2;
}

const motor = new Kendaraan("Honda", "Hitam");

console.log(motor.merek);
console.log(motor.roda);
```

**Penjelasan:** Properti `roda` selalu mendapatkan nilai awal `2` dari konstruktor, sedangkan merek dan warna diisi melalui parameter.

### code snipet 3

Menambahkan properti hanya pada satu objek yang sudah dibuat.

```javascript
function Hewan(jenis) {
  this.jenis = jenis;
}

const hewan1 = new Hewan("Kucing");
hewan1.nama = "Milo";

console.log(hewan1.nama);
console.log(hewan1.jenis);
```

**Penjelasan:** Properti `nama` ditambahkan langsung pada `hewan1`. Penambahan ini tidak otomatis membuat properti yang sama pada objek lain dari konstruktor `Hewan`.

### code snipet 4

Menambahkan properti bersama melalui `prototype`.

```javascript
function Pegawai(nama) {
  this.nama = nama;
}

Pegawai.prototype.perusahaan = "Cipta Karya";

const pegawai1 = new Pegawai("Rina");
const pegawai2 = new Pegawai("Doni");

console.log(pegawai1.perusahaan);
console.log(pegawai2.perusahaan);
```

**Penjelasan:** Properti `perusahaan` ditempatkan pada `Pegawai.prototype`, sehingga dapat diakses oleh objek-objek yang dibuat dari konstruktor tersebut.

### code snipet 5

Menambahkan metode pada `prototype` agar dapat digunakan oleh beberapa objek.

```javascript
function Tabungan(pemilik, saldo) {
  this.pemilik = pemilik;
  this.saldo = saldo;
}

Tabungan.prototype.tampilkanSaldo = function() {
  return "Saldo " + this.pemilik + ": Rp" + this.saldo;
};

const rekening = new Tabungan("Ayu", 100000);
console.log(rekening.tampilkanSaldo());
```

**Penjelasan:** `tampilkanSaldo()` merupakan metode yang ditambahkan pada prototype. Kata `this` merujuk pada objek yang memanggil metode tersebut.

## Security and Privacy

Fungsi konstruktor hanya membantu mengatur pembuatan dan struktur objek. Penggunaan konstruktor tidak secara otomatis melindungi data yang disimpan di dalam objek. Beberapa hal yang perlu diperhatikan:

- Jangan menyimpan kata sandi, token akses, atau informasi rahasia secara langsung pada objek yang dapat diakses dari sisi pengguna.
- Validasi data masukan sebelum digunakan, terutama jika nilainya berasal dari formulir atau sumber eksternal.
- Hindari menganggap properti dengan nama tertentu sebagai data yang terlindungi. Properti JavaScript biasa tetap dapat dibaca atau diubah sesuai akses yang tersedia.
- Jangan menampilkan informasi pribadi atau rahasia melalui `console.log()` pada aplikasi produksi.
- Gunakan mekanisme autentikasi, otorisasi, dan penyimpanan aman pada sisi server jika aplikasi mengelola data sensitif.

## Technical Summary

Fungsi konstruktor JavaScript merupakan pola untuk membuat objek dengan struktur yang sama. Parameter digunakan untuk mengisi nilai properti, sedangkan `this` mengacu pada objek yang sedang dibuat. Kata kunci `new` menghasilkan instance baru dari konstruktor.

Properti dan metode dapat didefinisikan langsung di dalam konstruktor. Jika sebuah properti atau metode perlu digunakan bersama oleh banyak instance, definisinya dapat diletakkan pada `ConstructorName.prototype`. Menambahkan properti ke satu instance hanya memengaruhi objek tersebut, sedangkan penambahan pada prototype dapat diakses oleh instance yang mewarisi prototype itu.

JavaScript juga menyediakan konstruktor bawaan untuk beberapa tipe objek. Namun, untuk membuat objek biasa, array, pola reguler, dan fungsi, penggunaan literal (`{}`, `[]`, `/.../`) atau ekspresi fungsi umumnya lebih disarankan daripada memanggil konstruktor bawaan dengan `new`. `Math` merupakan objek global dan bukan konstruktor yang dipanggil menggunakan `new`.

Pola dasar fungsi konstruktor:

```javascript
function NamaKonstruktor(parameter) {
  this.properti = parameter;
}

const objekBaru = new NamaKonstruktor("nilai");
```

## Spesifications

| Aspek | Keterangan |
|---|---|
| Teknologi | JavaScript |
| Konsep utama | Object constructor function |
| Bentuk deklarasi | `function NamaKonstruktor() {}` |
| Pembuatan objek | `new NamaKonstruktor()` |
| Pengacuan objek | `this` |
| Pewarisan properti/metode bersama | Prototype chain melalui `NamaKonstruktor.prototype` |
| Jenis data | Objek dengan properti dan metode |
| Lingkungan penggunaan | Browser dan runtime JavaScript seperti Node.js |

## Compability

| Teknologi / Lingkungan | Kompatibilitas | Keterangan |
|---|---|---|
| Browser modern | Didukung | Fungsi konstruktor merupakan fitur dasar JavaScript dan dapat digunakan di browser modern. |
| Google Chrome | Didukung | Dapat dijalankan melalui halaman web atau Developer Tools. |
| Mozilla Firefox | Didukung | Mendukung fungsi konstruktor dan prototype JavaScript. |
| Microsoft Edge | Didukung | Mendukung JavaScript untuk menjalankan konstruktor objek. |
| Safari | Didukung | Mendukung fungsi konstruktor pada mesin JavaScript Safari. |
| Node.js | Didukung | Dapat digunakan untuk membuat objek dalam aplikasi JavaScript sisi server. |
| TypeScript | Didukung dengan penyesuaian | Fungsi konstruktor JavaScript dapat digunakan, sementara TypeScript menyediakan pemeriksaan tipe tambahan. |

## Reference

W3Schools. (n.d). PHP file open/read. https://www.w3scholls.com/php/php_file_open.asp
