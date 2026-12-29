---
date: 2026-12-28T20:05:00+07:00
title: "WeakSet di JavaScript (JavaScript WeakSet)"
group: "JavaScript"
sorts: 1
terms: "javascript, weakset, object, weak reference, garbage collection, collection, add, delete, has"
owner: "Maulana Malik Ibrahim"
description: "Learning about WeakSet in JavaScript, including weak references, the add(), delete(), and has() methods, iteration limitations, and its use in tracking objects."
---

# WeakSet di JavaScript (*JavaScript WeakSet*)

`WeakSet` adalah jenis koleksi di JavaScript yang hanya dapat menyimpan nilai berupa objek dan menggunakan konsep *weak reference* (referensi lemah). Artinya, keberadaan suatu objek di dalam `WeakSet` tidak mencegah objek tersebut dihapus oleh *garbage collection* ketika sudah tidak memiliki referensi kuat dari bagian program lainnya.

Berbeda dengan `Set`, `WeakSet` tidak dapat menyimpan nilai primitif seperti string, angka, atau boolean. Metode yang tersedia juga terbatas pada `add()`, `delete()`, dan `has()`.

`WeakSet` tidak dapat di-iterasi menggunakan `for...of`, `forEach()`, atau *spread operator*. Selain itu, `WeakSet` tidak memiliki properti `size` maupun metode `clear()`. Hal ini berkaitan dengan sifat referensi lemahnya, karena objek dapat dihapus secara otomatis oleh *garbage collection*.

## General

### 1. Pengertian WeakSet

`WeakSet` merupakan koleksi khusus yang digunakan untuk menyimpan referensi terhadap objek tanpa mempertahankan keberadaan objek tersebut di memori.

Contoh:

```js
const ws = new WeakSet();

const user = {
  nama: "Ayu"
};

ws.add(user);

console.log(ws.has(user));
```

**Output:**

```text
true
```

Objek `user` berhasil dimasukkan ke dalam `WeakSet` dan dapat diperiksa menggunakan metode `has()`.

### 2. Perbedaan Set dan WeakSet

`Set` dan `WeakSet` sama-sama digunakan untuk menyimpan kumpulan nilai, tetapi memiliki karakteristik yang berbeda.

| Karakteristik | Set | WeakSet |
|---|---|---|
| Menyimpan objek | Ya | Ya |
| Menyimpan nilai primitif | Ya | Tidak |
| Referensi | Kuat (*strong reference*) | Lemah (*weak reference*) |
| Dapat di-iterasi | Ya | Tidak |
| Memiliki `size` | Ya | Tidak |
| Memiliki `clear()` | Ya | Tidak |
| Memiliki `add()` | Ya | Ya |
| Memiliki `delete()` | Ya | Ya |
| Memiliki `has()` | Ya | Ya |
| Mendukung *garbage collection* objek | Sesuai referensi yang tersedia | Tidak menghalangi pengumpulan objek |

### 3. Weak Reference dan Garbage Collection

*Weak reference* adalah referensi yang tidak mencegah suatu objek dihapus oleh *garbage collection*.

Jika sebuah objek hanya memiliki referensi lemah dan tidak lagi memiliki referensi kuat, objek tersebut dapat dibersihkan oleh JavaScript.

Contoh:

```js
let user = {
  nama: "Ayu"
};

const ws = new WeakSet();

ws.add(user);

user = null;
```

Setelah variabel `user` diubah menjadi `null`, `WeakSet` tidak mempertahankan objek tersebut agar tetap berada di memori.

Namun, waktu penghapusan objek tidak dapat dipastikan karena proses *garbage collection* dikelola secara otomatis oleh JavaScript.

### 4. Metode pada WeakSet

`WeakSet` memiliki tiga metode utama:

- `add()`: menambahkan objek ke dalam koleksi.
- `delete()`: menghapus objek dari koleksi.
- `has()`: memeriksa apakah suatu objek terdapat di dalam koleksi.

Contoh:

```js
const ws = new WeakSet();
const item = { id: 1 };

ws.add(item);

console.log(ws.has(item));

ws.delete(item);

console.log(ws.has(item));
```

**Output:**

```text
true
false
```

### 5. Kegunaan WeakSet

`WeakSet` cocok digunakan ketika program hanya perlu mengetahui apakah suatu objek pernah ditambahkan atau ditandai, tanpa perlu menghitung jumlah objek maupun menampilkan seluruh isinya.

Contoh penerapannya:
- Melacak objek yang sudah diproses.
- Menandai objek yang sudah dikunjungi.
- Mencegah pemrosesan objek yang sama berulang kali.
- Menyimpan status sementara dari objek.

## Attributes

| Metode / Properti | Fungsi |
|---|---|
| `add(value)` | Menambahkan objek ke dalam `WeakSet`. |
| `delete(value)` | Menghapus objek dari `WeakSet`. |
| `has(value)` | Memeriksa keberadaan objek di dalam `WeakSet`. |
| `size` | Tidak tersedia pada `WeakSet`. |
| `clear()` | Tidak tersedia pada `WeakSet`. |
| `forEach()` | Tidak tersedia pada `WeakSet`. |
| `Symbol.iterator` | Tidak tersedia sehingga `WeakSet` tidak dapat di-iterasi. |

**Catatan:** `WeakSet` hanya menerima objek dan tidak dapat menerima nilai primitif. Pada JavaScript modern, nilai yang dapat diterima juga mencakup objek non-registered symbol yang memenuhi ketentuan spesifikasi ECMAScript.

## Example

### 1. Menambahkan dan Memeriksa Objek dengan `add()` dan `has()`

Metode `add()` digunakan untuk memasukkan objek ke dalam `WeakSet`, sedangkan `has()` digunakan untuk memeriksa keberadaan objek tersebut.

**Code Snippet:**

```js
const ws = new WeakSet();

const user = {
  nama: "Ayu"
};

ws.add(user);

console.log(ws.has(user));
```

**Output:**

```text
true
```

Objek `user` berhasil ditambahkan ke dalam `WeakSet`, sehingga `has()` menghasilkan `true`.

### 2. Menghapus Objek dengan `delete()`

Metode `delete()` digunakan untuk menghapus objek tertentu dari `WeakSet`.

**Code Snippet:**

```js
const ws = new WeakSet();

const item = {
  id: 1
};

ws.add(item);

ws.delete(item);

console.log(ws.has(item));
```

**Output:**

```text
false
```

Objek `item` berhasil dihapus sehingga `has()` menghasilkan `false`.

### 3. Nilai Primitif Menimbulkan Error

`WeakSet` tidak dapat menyimpan nilai primitif seperti string, angka, dan boolean. Memasukkan nilai tersebut menggunakan `add()` akan menghasilkan `TypeError`.

**Code Snippet:**

```js
const ws = new WeakSet();

try {
  ws.add("teks");
} catch (e) {
  console.log(e.name);
}
```

**Output:**

```text
TypeError
```

Error terjadi karena string `"teks"` bukan objek yang dapat dimasukkan ke dalam `WeakSet`.

### 4. Melacak Kunjungan Objek

`WeakSet` dapat digunakan untuk mengetahui apakah suatu objek pernah diproses sebelumnya.

**Code Snippet:**

```js
const seen = new WeakSet();

const tamu = {
  nama: "Raka"
};

const cek = (obj) => {
  if (seen.has(obj)) {
    return "Kembali";
  }

  seen.add(obj);
  return "Pertama";
};

console.log(cek(tamu), cek(tamu));
```

**Output:**

```text
Pertama Kembali
```

Pemanggilan pertama menghasilkan `"Pertama"` karena objek belum pernah ditambahkan. Pemanggilan kedua menghasilkan `"Kembali"` karena objek sudah tersimpan di dalam `WeakSet`.

### 5. Tidak Memiliki `size` dan Tidak Iterable

`WeakSet` tidak memiliki properti `size` dan tidak menyediakan iterator. Oleh karena itu, isinya tidak dapat dihitung atau ditampilkan secara langsung menggunakan metode iterasi.

**Code Snippet:**

```js
const ws = new WeakSet([
  { a: 1 }
]);

console.log(ws.size);
console.log(typeof ws[Symbol.iterator]);
```

**Output:**

```text
undefined
undefined
```

Hasil `undefined` menunjukkan bahwa `size` dan `Symbol.iterator` tidak tersedia pada `WeakSet`.

## Security and Privacy

1. **Hindari menyimpan data sensitif secara langsung:** `WeakSet` bukan tempat penyimpanan yang dirancang untuk melindungi kata sandi, token, atau informasi pribadi.
2. **Perhatikan identitas objek:** `WeakSet` memeriksa objek berdasarkan identitas referensinya, bukan berdasarkan kesamaan isi atau propertinya.
3. **Jangan mengandalkan waktu garbage collection:** JavaScript menentukan sendiri kapan objek yang tidak lagi digunakan akan dibersihkan.
4. **Gunakan koleksi yang sesuai:** Jika program membutuhkan jumlah data, iterasi, atau pemeriksaan seluruh isi koleksi, gunakan `Set`.
5. **Hindari menganggap WeakSet sebagai sistem keamanan:** Referensi lemah hanya berkaitan dengan pengelolaan memori, bukan mekanisme perlindungan akses data.

## Technical Summary

`WeakSet` adalah koleksi JavaScript yang digunakan untuk menyimpan objek dengan referensi lemah. Koleksi ini tidak menghalangi *garbage collection* ketika objek sudah tidak memiliki referensi kuat lainnya.

| Konsep | Keterangan |
|---|---|
| WeakSet | Koleksi khusus untuk menyimpan objek. |
| Weak Reference | Referensi yang tidak mencegah objek dibersihkan oleh garbage collection. |
| Garbage Collection | Proses otomatis untuk membersihkan objek yang tidak lagi digunakan. |
| `add()` | Menambahkan objek. |
| `delete()` | Menghapus objek. |
| `has()` | Memeriksa keberadaan objek. |
| `size` | Tidak tersedia. |
| `clear()` | Tidak tersedia. |
| Iterasi | Tidak didukung. |
| Nilai primitif | Tidak dapat disimpan. |

## Specifications

| Spesifikasi | Keterangan |
|---|---|
| Teknologi | JavaScript |
| Jenis koleksi | Weak Collection |
| Tipe nilai | Objek dan jenis nilai khusus yang diizinkan spesifikasi ECMAScript |
| Referensi | Weak Reference |
| Metode utama | `add()`, `delete()`, `has()` |
| Iterasi | Tidak didukung |
| Properti `size` | Tidak tersedia |
| Garbage Collection | Tidak dihalangi oleh referensi WeakSet |
| Tujuan | Melacak objek tanpa mempertahankan keberadaannya di memori |

## Compatibility

| Teknologi | Kompatibilitas |
|---|---|
| Google Chrome | Didukung |
| Mozilla Firefox | Didukung |
| Microsoft Edge | Didukung |
| Safari | Didukung |
| Opera | Didukung |
| JavaScript ES6+ | Didukung |

## Reference

W3Schools. (n.d.). W3Schools online web tutorials. https://www.w3schools.com
