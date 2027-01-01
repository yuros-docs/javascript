---
date: 2026-12-29T09:00:00+07:00
title: "JS Set Methods"
group: "JS"
sorts: 155
terms: "programming"
owner: 
- "Bella Safana Azzahra"
description: "An introduction to JavaScript Set Methods, including adding, deleting, checking, iterating, and managing unique values in Set objects."
---

## General

JavaScript Set Methods merupakan kumpulan metode yang digunakan untuk mengelola data dalam objek `Set`. Set adalah salah satu jenis objek dalam JavaScript yang digunakan untuk menyimpan sekumpulan nilai unik atau tidak memiliki duplikasi.

Berbeda dengan Array yang dapat menyimpan nilai yang sama lebih dari satu kali, Set hanya menyimpan satu nilai dari setiap nilai yang dianggap sama. Apabila terdapat nilai yang sama ketika dimasukkan ke dalam Set, nilai tersebut tidak akan ditambahkan kembali.

Set dapat dibuat menggunakan konstruktor `new Set()`. Setelah objek Set dibuat, terdapat beberapa metode dan properti yang dapat digunakan untuk mengelola isinya.

### 1. Membuat Set dengan new Set()

`new Set()` merupakan konstruktor yang digunakan untuk membuat objek Set baru. Konstruktor ini dapat menerima Array sebagai sumber data awal.

Contoh:

```javascript
const letters = new Set(["a", "b", "c"]);
```

Kode tersebut membuat Set yang berisi tiga nilai, yaitu "a", "b", dan "c".

### 2. Menambahkan Elemen dengan add()

Metode `add()` digunakan untuk menambahkan nilai baru ke dalam Set. Jika nilai yang dimasukkan sudah tersedia, nilai tersebut tidak akan ditambahkan kembali.

Contoh:

```javascript
const letters = new Set(["a", "b", "c"]);

letters.add("d");
letters.add("e");
```

Set tersebut sekarang memiliki lima elemen unik, yaitu a, b, c, d, dan e.

### 3. Mengetahui Jumlah Elemen dengan size

Properti `size` digunakan untuk mengetahui jumlah elemen yang tersimpan dalam suatu Set. Properti ini menghitung jumlah nilai unik yang terdapat di dalamnya.

Contoh:

```javascript
const mySet = new Set(["a", "b", "c"]);

console.log(mySet.size);
```

Hasilnya adalah 3 karena terdapat tiga elemen unik dalam Set.

### 4. Menampilkan Elemen Set

Seluruh elemen yang terdapat dalam Set dapat ditampilkan menggunakan perulangan `for...of`. Perulangan ini akan mengambil setiap nilai yang tersimpan di dalam Set sesuai urutan penambahannya.

Contoh:

```javascript
const letters = new Set(["a", "b", "c"]);

for (const x of letters) {
  console.log(x);
}
```

Hasilnya akan menampilkan a, b, dan c secara berurutan.

### 5. Memeriksa Elemen dengan has()

Metode `has()` digunakan untuk memeriksa apakah suatu nilai tersedia di dalam Set. Metode ini menghasilkan nilai Boolean, yaitu `true` apabila nilai ditemukan dan `false` apabila tidak ditemukan.

Contoh:

```javascript
const letters = new Set(["a", "b", "c"]);

console.log(letters.has("a"));
```

Hasilnya adalah `true` karena nilai "a" terdapat dalam Set.

### 6. Menggunakan forEach()

Metode `forEach()` digunakan untuk menjalankan suatu fungsi pada setiap elemen yang terdapat dalam Set. Metode ini dapat digunakan untuk menampilkan atau memproses seluruh nilai yang tersimpan.

Contoh:

```javascript
const letters = new Set(["a", "b", "c"]);

letters.forEach(function(value) {
  console.log(value);
});
```

Kode tersebut menjalankan fungsi pada setiap elemen Set secara berurutan.

### 7. Mengambil Nilai dengan values()

Metode `values()` digunakan untuk menghasilkan objek Iterator yang berisi seluruh nilai dalam Set. Nilai tersebut dapat diakses menggunakan perulangan atau proses iterasi lainnya.

Contoh:

```javascript
const letters = new Set(["a", "b", "c"]);

const myIterator = letters.values();

for (const entry of myIterator) {
  console.log(entry);
}
```

Metode ini membantu pengembang mengambil setiap nilai dalam Set tanpa harus mengubah struktur data aslinya.

### 8. Menggunakan keys()

Metode `keys()` digunakan untuk menghasilkan Iterator yang berisi nilai-nilai dalam Set.

Set tidak memiliki key seperti objek Map. Oleh karena itu, hasil yang diberikan oleh `keys()` sama dengan hasil dari `values()`.

Contoh:

```javascript
const letters = new Set(["a", "b", "c"]);

for (const x of letters.keys()) {
  console.log(x);
}
```

Kode tersebut menampilkan seluruh nilai yang tersimpan dalam Set.

### 9. Menggunakan entries()

Metode `entries()` digunakan untuk menghasilkan Iterator yang berisi pasangan nilai dalam bentuk `[value, value]`.

Pada objek Set, tidak terdapat key dan value yang berbeda seperti pada Map. Oleh karena itu, kedua bagian dalam pasangan tersebut berisi nilai yang sama.

Contoh:

```javascript
const letters = new Set(["a", "b", "c"]);

for (const entry of letters.entries()) {
  console.log(entry);
}
```

Hasilnya berupa pasangan nilai, seperti `["a", "a"]`, `["b", "b"]`, dan `["c", "c"]`.

### 10. Menghapus Elemen dengan delete()

Metode `delete()` digunakan untuk menghapus nilai tertentu dari dalam Set. Metode ini mengembalikan `true` apabila nilai berhasil dihapus dan `false` apabila nilai tersebut tidak ditemukan.

Contoh:

```javascript
const letters = new Set(["a", "b", "c"]);

letters.delete("b");
```

Setelah perintah tersebut dijalankan, nilai "b" tidak lagi terdapat dalam Set.

### 11. Mengosongkan Set dengan clear()

Metode `clear()` digunakan untuk menghapus seluruh elemen yang terdapat dalam Set. Setelah metode ini dijalankan, Set tetap tersedia sebagai objek, tetapi seluruh isinya menjadi kosong.

Contoh:

```javascript
const letters = new Set(["a", "b", "c"]);

letters.clear();
```

Setelah proses tersebut, jumlah elemen dalam Set menjadi 0.

## Attribute

JavaScript Set Methods memiliki beberapa metode dan properti yang digunakan untuk mengelola elemen dalam objek Set.

| Method / Property | Fungsi |
|---|---|
| `new Set()` | Membuat objek Set baru dan dapat menerima Array sebagai data awal. |
| `add()` | Menambahkan elemen baru ke dalam Set. |
| `clear()` | Menghapus seluruh elemen dalam Set. |
| `delete()` | Menghapus elemen tertentu dari Set. |
| `entries()` | Menghasilkan Iterator berupa pasangan `[value, value]`. |
| `forEach()` | Menjalankan fungsi pada setiap elemen Set. |
| `has()` | Memeriksa keberadaan nilai dalam Set. |
| `keys()` | Menghasilkan Iterator yang berisi nilai-nilai Set. |
| `values()` | Menghasilkan Iterator yang berisi seluruh nilai Set. |
| `size` | Mengetahui jumlah elemen unik dalam Set. |

Metode-metode tersebut memiliki fungsi yang berbeda, tetapi saling melengkapi dalam proses pengelolaan data. Dengan memanfaatkan Set Methods, pengembang dapat menambahkan, memeriksa, menampilkan, dan menghapus data secara lebih mudah.

## Example

Berikut lima contoh penerapan JavaScript Set Methods beserta kode, output, dan penjelasannya.

### Code Snippet 1 – Membuat Set dan Menambahkan Elemen

**Kode:**

```javascript
const books = new Set(["Novel", "Komik"]);

books.add("Majalah");
books.add("Novel");

console.log(books);
console.log(books.size);
```

**Output:**

```text
Set(3) {
  "Novel",
  "Komik",
  "Majalah"
}

3
```

**Penjelasan:**

Contoh ini menggunakan `new Set()` untuk membuat kumpulan data buku. Metode `add()` digunakan untuk menambahkan "Majalah" dan "Novel". Meskipun "Novel" ditambahkan kembali, Set tidak menyimpan nilai duplikat. Properti `size` menghasilkan angka 3 karena hanya terdapat tiga nilai unik.

### Code Snippet 2 – Memeriksa Elemen dengan has()

**Kode:**

```javascript
const students = new Set([
  "Bella",
  "Azzahra",
  "Safana"
]);

console.log(students.has("Bella"));
console.log(students.has("Rina"));
```

**Output:**

```text
true
false
```

**Penjelasan:**

Contoh ini menggunakan metode `has()` untuk memeriksa keberadaan nama dalam Set. Hasil pertama adalah `true` karena nama Bella tersedia. Sementara itu, hasil kedua adalah `false` karena nama Rina tidak terdapat dalam kumpulan data.

### Code Snippet 3 – Menghapus Elemen dengan delete()

**Kode:**

```javascript
const fruits = new Set([
  "Apel",
  "Jeruk",
  "Mangga"
]);

fruits.delete("Jeruk");

console.log(fruits);
console.log(fruits.size);
```

**Output:**

```text
Set(2) {
  "Apel",
  "Mangga"
}

2
```

**Penjelasan:**

Contoh ini menggunakan metode `delete()` untuk menghapus elemen "Jeruk" dari Set. Setelah elemen tersebut dihapus, hanya tersisa dua nilai, yaitu "Apel" dan "Mangga". Properti `size` digunakan untuk mengetahui jumlah elemen yang masih tersimpan.

### Code Snippet 4 – Menampilkan Elemen dengan forEach() dan values()

**Kode:**

```javascript
const colors = new Set([
  "Merah",
  "Biru",
  "Hijau"
]);

colors.forEach(function(color) {
  console.log(color);
});

console.log("Daftar melalui values:");

for (const value of colors.values()) {
  console.log(value);
}
```

**Output:**

```text
Merah
Biru
Hijau
Daftar melalui values:
Merah
Biru
Hijau
```

**Penjelasan:**

Contoh ini menggunakan dua cara untuk menampilkan seluruh elemen Set. Metode `forEach()` menjalankan fungsi pada setiap nilai, sedangkan `values()` menghasilkan Iterator yang dapat dibaca menggunakan perulangan `for...of`. Keduanya menampilkan nilai sesuai urutan penyimpanannya.

### Code Snippet 5 – Mengosongkan Set dengan clear()

**Kode:**

```javascript
const subjects = new Set([
  "JavaScript",
  "Python",
  "Kotlin"
]);

console.log("Jumlah sebelum dihapus:", subjects.size);

subjects.clear();

console.log("Jumlah setelah dihapus:", subjects.size);
console.log(subjects);
```

**Output:**

```text
Jumlah sebelum dihapus: 3
Jumlah setelah dihapus: 0
Set(0) {}
```

**Penjelasan:**

Contoh ini menggunakan metode `clear()` untuk menghapus seluruh elemen dalam Set. Sebelum dihapus, terdapat tiga elemen. Setelah metode dijalankan, seluruh data di dalam Set menjadi kosong dan jumlah elemennya berubah menjadi 0.

## Security and Privacy

Penggunaan JavaScript Set Methods perlu memperhatikan aspek keamanan dan privasi, terutama ketika data yang disimpan berasal dari pengguna atau sumber eksternal.

Beberapa hal yang perlu diperhatikan adalah:

1. **Validasi Data:** Data yang dimasukkan ke dalam Set perlu diperiksa agar sesuai dengan kebutuhan aplikasi.
2. **Perlindungan Informasi:** Hindari menyimpan kata sandi, token, atau informasi pribadi yang sensitif secara sembarangan.
3. **Pengelolaan Akses:** Set tidak memiliki sistem autentikasi atau pembatasan akses secara otomatis. Oleh karena itu, pengaturan hak akses tetap harus dilakukan melalui mekanisme keamanan aplikasi.
4. **Pencegahan Kesalahan Data:** Penggunaan Set dapat membantu menghindari duplikasi nilai, tetapi tidak menjamin bahwa seluruh data yang dimasukkan sudah benar.
5. **Pengamanan Aplikasi:** Apabila data Set digunakan untuk membentuk tampilan HTML, data tetap harus diproses dengan aman agar tidak menimbulkan risiko seperti Cross-Site Scripting (XSS).

Dengan memperhatikan hal tersebut, Set dapat digunakan untuk mengelola kumpulan data secara lebih terstruktur tanpa mengabaikan keamanan informasi.

## Technical Summary

JavaScript Set Methods merupakan sekumpulan metode dan properti yang digunakan untuk mengelola objek Set. Set menyimpan nilai unik dan mempertahankan urutan penyisipan elemen.

Ringkasan teknis:

- **Nama Teknologi:** JavaScript Set Methods.
- **Bahasa Pemrograman:** JavaScript.
- **Standar:** ECMAScript 2015 (ES6).
- **Jenis Data:** Set Object.
- **Karakteristik:** Menyimpan nilai unik tanpa duplikasi.
- **Pembuatan Objek:** `new Set()`.
- **Penambahan Data:** `add()`.
- **Penghapusan Data:** `delete()` dan `clear()`.
- **Pemeriksaan Data:** `has()`.
- **Penghitungan Elemen:** `size`.
- **Pengulangan Data:** `forEach()`.
- **Pengambilan Nilai:** `values()` dan `keys()`.
- **Pengambilan Pasangan Nilai:** `entries()`.
- **Iterator:** Digunakan untuk mengakses elemen Set secara berurutan.

## Spesifications

Spesifikasi teknologi JavaScript Set Methods dapat dijelaskan melalui komponen berikut:

| Komponen | Keterangan |
|---|---|
| Nama Fitur | JavaScript Set Methods |
| Bahasa Pemrograman | JavaScript |
| Standar | ECMAScript 2015 (ES6) |
| Jenis Struktur Data | Set |
| Ekstensi File | `.js` |
| Pembuatan Objek | `new Set()` |
| Karakteristik Data | Nilai unik atau tidak duplikat |
| Urutan Data | Mempertahankan urutan penyisipan |
| Pengelolaan Data | Menambah, menghapus, dan memeriksa elemen |
| Sistem Iterasi | Iterator, `for...of`, dan `forEach()` |
| Nilai Kembalian has() | Boolean (`true` atau `false`) |
| Nilai Kembalian delete() | Boolean (`true` atau `false`) |
| Properti Jumlah Elemen | `size` |

## Compability

JavaScript Set Methods dapat digunakan bersama berbagai teknologi yang mendukung JavaScript dan standar ECMAScript 2015 (ES6).

| Teknologi | Kompatibilitas | Keterangan |
|---|---|---|
| JavaScript ES6 | Kompatibel | Set diperkenalkan sebagai bagian dari ECMAScript 2015. |
| HTML | Kompatibel | JavaScript Set dapat digunakan dalam halaman HTML melalui script. |
| CSS | Tidak langsung | Set tidak mengatur CSS secara langsung, tetapi datanya dapat digunakan oleh JavaScript untuk mengubah tampilan halaman. |
| Web Browser Modern | Kompatibel | Browser modern mendukung objek Set dan metode dasarnya. |
| Node.js | Kompatibel | Set dapat digunakan untuk mengelola kumpulan data dalam lingkungan Node.js. |
| Array | Kompatibel | Array dapat digunakan sebagai sumber data awal untuk membuat Set. |
| Map | Kompatibel | Set memiliki metode `keys()` dan `entries()` untuk mendukung kesesuaian pola iterasi dengan Map. |
| JSON | Perlu Konversi | Set tidak dapat langsung diserialisasi sebagai kumpulan elemen JSON menggunakan `JSON.stringify()`. Set dapat diubah menjadi Array terlebih dahulu menggunakan `Array.from()`. |

## Reference

W3Schools. (n.d.). *JavaScript set methods*. [https://www.w3schools.com/js/js_set_methods.asp](https://www.w3schools.com/js/js_set_methods.asp)

Ecma International. (2025). *ECMAScript 2025 language specification*. [https://tc39.es/ecma262/](https://tc39.es/ecma262/)
