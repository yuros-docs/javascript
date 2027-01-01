---
date: 2026-12-28T21:46:16+07:00
title: "JavaScript Data Types"
group: "JavaScript"
sorts: 11
terms: "programing"
owner: hasan sabiq
description: "Regarding the 8 basic data types (primitives and objects) and the concept of dynamic typing in the JavaScript programming language."
---

## General

Dalam pemrograman, **tipe data** merupakan konsep penting yang menentukan jenis nilai apa saja yang dapat disimpan dan diolah oleh sebuah variabel. Tanpa adanya tipe data, komputer tidak akan tahu bagaimana cara memproses ekspresi yang melubatkan gabungan angka dan teks secaraaman.

JavaScript memiliki **8 tipe data** utama:
1. **String** (teks)
2. **Number** (angka bulat maupun desimal)
3. **BigInt** (bilangan bulat berukuran sangat besar)
4. **Boolean** (nilai logika `true` atau `false`)
5. **Undefined** (variabel yang sudah dibuat tetapi belum diberi nilai)
6. **Null** (nilai kosong yang disengaja)
7. **Symbol** (nilai unik dan tidak dapat diubah)
8. **Object** (struktur data kompleks yang mencakup objek biasa, array, dan tanggal)

Selain itu, JavaScript menganut sistem **tipe dinamis** (*dynamic types*). Artinya satu variabel yang sama dapat menyimpan berbagai jenis tipe data yang berbeda pada waktu yang berbeda pula.

## Attribute

Berikut adalah atribut, tipe data, dan operator utama yang dibahas dalam materi tipe data JavaScript:

* **String**: Kumpulan karakter teks yang diapit tanda kutip ganda (`"..."`) atau kutip tunggal (`'...'`).
* **Number**: Tipe data angka tunggal di JavaScript yang dapat menyimpan bilangan bulat (*integer*) maupun desimal (*floating-point*).
* **BigInt**: Tipe data khusus untuk menyimpan bilangan bulat yang terlalu besar untuk ditangani secara akurat oleh tipe `Number`.
* **Boolean**: Hanya memiliki dua kemungkinan nilai, yaitu `true` (benar) atau `false` (salah).
* **Undefined**: Nilai bawaan dari variabel yang dideklarasikan tanpa diberi nilai awal.
* **Null**: Merepresentasikan ketiadaan nilai atau objek secara sengaja.
* **Symbol**: Tipe data pri mitif unik yang biasanya dipakai sebagai pengenal properti objek.
* **Object**: Tipe data non-primitif yang menyimpan pasangan *key-value*, daftar data (`Array`), atau objek tanggal (`Date`).
* **`typeof`**: Operator bawaan JavaScript untuk memeriksa jenis tipe data dari suatu nilai atau variabel.

## Example

Berikut adalah 5 contoh kode JavaScript sederhana yang berbeda untuk mengilustrasikan penggunaan berbagai tipe data:

### code snipet 1

Mendeklarasikan tipe data `String`, `Number`, dan `Boolean`:

```javascript
let namaKota = "Bogor";     // String
let suhu = 27.5;            // Number
let sedangHujan = true;     // Boolean

console.log(namaKota, suhu, sedangHujan);
```

### code snipet 2

Contoh sifat *dynamic typing*, di mana satu variabwl berganti-ganti tipe data:

```javascript
let data;           // Sekarang bertipe undefined
data = 100;         // Sekarang bertipe Number
data = "Seratus";   // Sekarang bertipe String

console.log(data);  // Output: Seratus
```

### code snipet 3

Menggunakan tipe data `BigInt` untuk angka bulat sangat besar dan `Symbol` untuk nilai unik:

```javascript
let angkaBesar = 1234567890123456789012345n; // BigInt (akhiran n)
let idUnik = Symbol("id");                   // Symbol

console.log(angkaBesar);
console.log(idUnik);
```

### code snipet 4

Menggunakan tipe data `Object` (objek biasa, array, dan tanggal):

```javascript
const buku = { judul: "Belajar JS", halaman: 120 }; // Object
const warna = ["Merah", "Biru", "Hijau"];           // Array (Object)
const hariIni = new Date();                         // Date (Object)

console.log(buku.judul, warna[0], hariIni);
```

### code snipet 5

Memeriksa tipe data suatu nilai menggunakan operator `typeof`:

```javascript
console.log(typeof "Halo");      // Output: "string"
console.log(typeof 42);          // Output: "number"
console.log(typeof false);       // Output: "boolean"
console.log(typeof undefined);   // Output: "undefined"
```

## Security and Privacy

Dalam pengelolaan tipe data di JavaScript, terdapat beberapa aspek keamanan dan privasi yang perlu diperhatikan:

* **Validasi Tipe Data (*Type Checking*):** Karena JavaScript bersifat dinamis input dari pengguna atau API luar bisa berupa tipe yang tidak diharapkan. Selalu periksa tipe data menggunakan `typeof` atau metode validasi lain sebelum diproses untuk menghindari *bug* logika dan celah keamanan.
* **Hati-hati dengan *Type Coercion*:** Menggabungkan `Number` dan `String` menggunakan operator `+` akan otomatis mengubah angka menjadi teks (contoh: `"10" + 5` menjadi `"105"`). Hal ini berpotensi menimbulkan kesalahan perhitungan sensitif seperti harga atau saldo jika tidak dikonversi secara eksplisit terlebih dahulu.

## Technical Summary

Secara teknis, tipe data di JavaScript terbagi menjadi dua kategori besar: **7 tipe primitif** (`String`, `Number`, `BigInt`, `Boolean`, `Undefined`, `Null`, `Symbol`) yang disimpan langsung berdasarkan nilainya (*by value*) dan bersifat *immutable*, serta **1 tipw referensi** (`Object`) yang disimpan berdasarkan referensi alamat memorinya (*by reference*). Tipe `Number` menggunakan standar *64-bit floating point* (IEEE 754), sedangkan `BigInt` hadir sejak ES2020 untuk mengatasi batas presisi angka bulat.

## Spesifications

* **Bahasa:** JavaScript (ECMAScript)
* **Topik:** Tipe Data (*Data Types*)
* **Jumlah Tipe Data:** 8 tipe (7 primitif + 1 objek)
* **Sistem Tipe:** Dinamis (*Dynamic Typing*)
* **Operator Pemeriksa:** `typeof`
* **Lingkungan Eksekusi:** Browser Web dan Runtime JavaScript (Node.js, Deno, Bun)

## Compability

Berikut adalah tabel kompatibilitas tipe data JavaScript pada berbagai browser dan lingkungan eksekusi:

| Teknologi / Platform | Status Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| **Google Chrome / Edge** | Kompatibel Penuh | Mendikung seluruh 8 tipe data termasuk `BigInt` dan `Symbol`. |
| **Mozilla Firefox** | Kompatibel Penuh | Mendukung seluruh tipe data standar ECMAScript modern. |
| **Apple Safari** | Kompatibel Penuh | Mendukung penuh seluruh tipe data dasarmaupun modern. |
| **Node.js / Deno / Bun** | Kompatibel Penuh | Berjalan secara native sesuai spesifikasi ECMAScript. |

## Reference

* W3Schools. (n.d.). *JavaScript data types*. W3Schools. https://www.w3schools.com/js/js_datatypes.asp
