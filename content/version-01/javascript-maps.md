---
date: 2026-12-28T09:00:00+07:00
title: "JavaScript Maps"
group: "JS Maps"
sorts: 99
terms: "programing"
owner: Leon Razan Armani
description: "Complete guide to the JavaScript Map object, its key characteristics, creating and modifying maps, comparison with standard Objects, browser support, and 5 code examples with outputs."
---

## General

**JavaScript Map** adalah sebuah objek yang menyimpan sekumpulan pasangan *key-value* (kunci dan nilai), serupa dengan struktur data **dictionary** di bahasa pemrograman lain. Perbedaan utama `Map` dibandingkan objek standar di JavaScript adalah **kunci (*key*) pada Map dapat berupa tipe data apa saja**.

`Map` memiliki kemiripan dengan `Object` (koleksi kunci-nilai yang unik) sekaligus `Array` (koleksi nilai yang berurutan), namun secara keseluruhan sifatnya paling mendekati `Object`.

### Cara Membuat Map (How to Create a Map)

Ada dua cara utama membuat `Map`:
1. Membuat `Map` kosong lalu menambahkan elemen dengan `Map.set()`:
   ```javascript
   // Membuat Map kosong
   const fruits = new Map();

   // Menetapkan nilai-nilai Map
   fruits.set("apples", 500);
   fruits.set("bananas", 300);
   fruits.set("oranges", 200);
   ```
2. Mengirimkan sebuah `Array` berisi pasangan `[key, value]` ke konstruktor `new Map()`:
   ```javascript
   const fruits = new Map([
     ["apples", 500],
     ["bananas", 300],
     ["oranges", 200]
   ]);
   ```

### Menambah, Mengubah, dan Mengambil Nilai Map

- **Menambahkan nilai baru** dengan `set()`:
  ```javascript
  fruits.set("mangos", 100);
  ```
- **Mengubah nilai yang sudah ada** juga memakai `set()`:
  ```javascript
  fruits.set("apples", 200);
  ```
- **Mengambil nilai berdasarkan kunci** dengan `get()`:
  ```javascript
  fruits.get("apples"); // Mengembalikan 500
  ```

### Map adalah Objek (Maps are Objects)

Operator `typeof` pada `Map` mengembalikan `"object"`, sedangkan `instanceof Map` mengembalikan `true`:

```javascript
typeof fruits;         // "object"
fruits instanceof Map; // true
```

### Pelajari Lebih Lanjut & Latihan (Exercise)

Topik lanjutan terkait di W3Schools meliputi *JavaScript Map Methods*, *JavaScript Weak Maps*, *JavaScript Map Reference*, dan *JavaScript Sets*.

**Latihan:** Metode mana di antara `add()`, `insert()`, `push()`, dan `set()` yang digunakan untuk menambahkan elemen ke dalam sebuah `Map`?  
**Jawaban:** **`set()`** — karena `Map` menggunakan `set(key, value)` untuk menambah maupun memperbarui elemen.

## Attribute

### Karakteristik Utama `Map`

| Karakteristik / Properti | Deskripsi |
| :--- | :--- |
| **Key Types** | Kunci dapat berupa tipe data apa saja (*string*, *number*, *boolean*, *object*, dll.) |
| **Insertion Order** | Mengingat urutan asli saat kunci pertama kali dimasukkan |
| `size` | Properti untuk langsung mengetahui jumlah elemen di dalam `Map` |
| **Performance** | Dioptimalkan untuk penambahan dan penghapusan *key-value* berulang |
| **Iteration** | Bersifat *iterable* secara langsung memakai `for...of` maupun `forEach()` |
| **Iteration Order** | Urutan asli penyisipan selalu dipertahankan saat iterasi |
| `set(key, value)` | Menambahkan elemen baru atau mengubah nilai kunci yang sudah ada |
| `get(key)` | Mengambil nilai berdasarkan kunci tertentu (`undefined` jika tidak ada) |

### Perbandingan `Object` vs `Map`

| Object | Map |
| :--- | :--- |
| Tidak dapat diiterasi secara langsung (*Not directly iterable*) | Dapat diiterasi secara langsung (*Directly iterable*) |
| Tidak memiliki properti `size` | Memiliki properti `size` |
| Kunci harus berupa `String` (atau `Symbol`) | Kunci dapat berupa tipe data apa saja |
| Urutan kunci tidak selalu terjaga rapi | Kunci terurut sesuai urutan penyisipan (*insertion order*) |
| Memiliki kunci bawaan (*default keys* dari prototipe) | Tidak memiliki kunci bawaan (*default keys*) |

## Example

### code snipet 1

**Membuat `Map` dengan Dua Cara (`set()` dan Array) serta Mengambil Nilai dengan `get()`**

```javascript
const hargaBuku = new Map();
hargaBuku.set("Algoritma", 85000);
hargaBuku.set("Basis Data", 95000);

const stokBuku = new Map([
  ["Algoritma", 12],
  ["Basis Data", 7],
  ["Jaringan Komputer", 5]
]);

console.log("Harga Algoritma:", hargaBuku.get("Algoritma"));
console.log("Stok Basis Data:", stokBuku.get("Basis Data"));
console.log("Stok Fisika:", stokBuku.get("Fisika"));
```

Output:
```text
Harga Algoritma: 85000
Stok Basis Data: 7
Stok Fisika: undefined
```

### code snipet 2

**Menambahkan dan Memperbarui Nilai dengan `set()` serta Mengecek `size`**

```javascript
const keranjang = new Map([
  ["Pensil", 2],
  ["Pulpen", 3]
]);

console.log("Jumlah jenis awal:", keranjang.size);

// Menambahkan item baru
keranjang.set("Penghapus", 1);
// Mengubah nilai key yang sudah ada
keranjang.set("Pensil", 5);

console.log("Jumlah jenis setelah tambah:", keranjang.size);
console.log("Jumlah Pensil terbaru:", keranjang.get("Pensil"));
console.log("Jumlah Penghapus:", keranjang.get("Penghapus"));
```

Output:
```text
Jumlah jenis awal: 2
Jumlah jenis setelah tambah: 3
Jumlah Pensil terbaru: 5
Jumlah Penghapus: 1
```

### code snipet 3

**Menggunakan Berbagai Tipe Data sebagai Kunci (*Key*)**

```javascript
const dataCampuran = new Map();
const mahasiswa = { nim: "240101", nama: "Leon" };

dataCampuran.set("kampus", "Universitas Indonesia");
dataCampuran.set(2026, "Tahun Akademik");
dataCampuran.set(true, "Status Aktif");
dataCampuran.set(mahasiswa, "Kelas A");

console.log("Key string :", dataCampuran.get("kampus"));
console.log("Key number :", dataCampuran.get(2026));
console.log("Key boolean:", dataCampuran.get(true));
console.log("Key object :", dataCampuran.get(mahasiswa));
```

Output:
```text
Key string : Universitas Indonesia
Key number : Tahun Akademik
Key boolean: Status Aktif
Key object : Kelas A
```

### code snipet 4

**Iterasi Langsung pada `Map` dengan `for...of` dan `forEach()`**

```javascript
const jadwal = new Map([
  ["Senin", "Struktur Data"],
  ["Rabu", "Pemrograman Web"],
  ["Jumat", "Sistem Operasi"]
]);

console.log("-- Menggunakan for...of --");
for (const [hari, matkul] of jadwal) {
  console.log(`${hari}: ${matkul}`);
}

console.log("-- Menggunakan forEach --");
jadwal.forEach((matkul, hari) => {
  console.log(`[${hari}] -> ${matkul}`);
});
```

Output:
```text
-- Menggunakan for...of --
Senin: Struktur Data
Rabu: Pemrograman Web
Jumat: Sistem Operasi
-- Menggunakan forEach --
[Senin] -> Struktur Data
[Rabu] -> Pemrograman Web
[Jumat] -> Sistem Operasi
```

### code snipet 5

**Pemeriksaan Tipe (`typeof` & `instanceof Map`) serta Perbandingan `Map` vs `Object`**

```javascript
const nilaiMap = new Map([
  ["Matematika", 90],
  ["Fisika", 85]
]);
const nilaiObj = { Matematika: 90, Fisika: 85 };

console.log("typeof nilaiMap:", typeof nilaiMap);
console.log("nilaiMap instanceof Map:", nilaiMap instanceof Map);
console.log("nilaiObj instanceof Map:", nilaiObj instanceof Map);
console.log("Ukuran Map (.size):", nilaiMap.size);
console.log("Punya key bawaan toString di Object:", "toString" in nilaiObj);
console.log("Punya key bawaan toString di Map:", nilaiMap.has("toString"));
```

Output:
```text
typeof nilaiMap: object
nilaiMap instanceof Map: true
nilaiObj instanceof Map: false
Ukuran Map (.size): 2
Punya key bawaan toString di Object: true
Punya key bawaan toString di Map: false
```

## Security and Privacy

- **Aman dari *prototype pollution* dan bentrok kunci bawaan:** Karena `Map` tidak memiliki *default keys* dari `Object.prototype` (seperti `__proto__`, `constructor`, atau `toString`), menyimpan kunci yang berasal dari input pengguna di dalam `Map` jauh lebih aman dibandingkan objek biasa.
- **Pencegahan kebocoran memori (*memory leak*):** `Map` menyimpan referensi kuat (*strong reference*) terhadap objek yang dijadikan kunci; untuk data sementara atau metadata objek sensitif yang ingin otomatis dibersihkan oleh *garbage collector*, pertimbangkan penggunaan `WeakMap`.
- **Privasi sisi klien:** Jangan menyimpan token rahasia atau kredensial permanen pada `Map` di skrip browser publik karena memori runtime sisi klien dapat diinspeksi melalui DevTools.

## Technical Summary

`Map` adalah struktur data pasangan *key-value* terurut berbasis algoritma kesamaan *SameValueZero* (sehingga `NaN` dianggap sama dengan `NaN`). Berbeda dengan `Object`, `Map` mendukung tipe kunci apa pun, memiliki properti `.size` berkinerja O(1), dapat langsung diiterasi sesuai urutan penyisipan, serta dioptimalkan untuk operasi tambah-hapus berfrekuensi tinggi.

## Spesifications

- **Standar:** ECMAScript 2015 (ES6 / ECMA-262 6th Edition) — Bagian *Keyed Collections: Map Objects*.
- **Kesetaraan Kunci:** Menggunakan algoritma *SameValueZero* (`+0` sama dengan `-0`, dan `NaN` dianggap sama dengan `NaN`).

## Compability

`Map` merupakan fitur ES6 yang didukung penuh pada seluruh browser modern sejak Juni 2017:

| Browser / Runtime | Versi Minimum | Tanggal Rilis / Keterangan |
| :--- | :--- | :--- |
| Chrome | 51 | Mei 2016 |
| Edge | 15 | April 2017 |
| Firefox | 54 | Juni 2017 |
| Safari | 10 | September 2016 |
| Opera | 38 | Juni 2016 |
| Node.js | 0.12+ (penuh di 6+) | Didukung penuh secara bawaan |

## Reference

- W3Schools. (n.d.). *JavaScript Maps*. W3Schools Online Web Tutorials. https://www.w3schools.com/js/js_maps.asp
