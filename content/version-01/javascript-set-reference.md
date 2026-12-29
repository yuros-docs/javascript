---
date: 2026-12-24T09:00:00+07:00
title: "JavaScript Set Reference"
group: "JavaScript"
sorts: 156
terms: "programing"
owner: Sarah Nabila Ramadhanti
description: "A comprehensive reference for the properties and methods of the Set object in JavaScript (revised July 2025), covering the constructor, element manipulation, iteration, and set operations."
---

## General
Objek `Set` pada JavaScript adalah koleksi nilai unik yang menyediakan properti `size` serta berbagai metode untuk membuat, memanipulasi, mengiterasi, dan melakukan operasi himpunan (seperti gabungan, irisan, dan selisih)[cite: 12, 13]. Dokumentasi referensi ini merangkum daftar metode dan properti utama yang tampil pada halaman W3Schools JavaScript Set Reference (Revised July 2025)[cite: 12, 13].

## Attribute
Berikut adalah properti dan metode utama yang terdokumentasi pada referensi JavaScript Set:
* **`size`**: Properti tunggal pada `Set` yang mengembalikan jumlah elemen di dalam himpunan
* **`new Set()`**: Konstruktor untuk membuat objek `Set` baru
* **`add()` / `delete()` / `clear()`**: Metode untuk menambah elemen, menghapus elemen tertentu, atau menghapus seluruh elemen
* **`has()`**: Mengembalikan nilai boolean `true` jika nilai tertentu ada di dalam `Set`
* **`keys()` / `values()` / `entries()` / `forEach()`**: Metode iterasi (`keys()` sama dengan `values()`, `entries()` mengembalikan pasangan `[value, value]`, `forEach()` memanggil *callback* untuk tiap elemen)
* **`union()` / `intersection()` / `difference()` / `symmetricDifference()`**: Metode operasi himpunan antar dua `Set`
* **`isSubsetOf()` / `isSupersetOf()` / `isDisjointFrom()`**: Metode relasi himpunan yang mengembalikan nilai boolean[cite: 12, 13]

## Example
Berikut adalah 5 contoh kode berbeda yang merepresentasikan penggunaan metode/referensi `Set` dari W3Schools:

### code snipet 1
Membuat objek `Set` baru, menambahkan elemen, dan memeriksa jumlah elemen menggunakan properti `size`.

const letters = new Set();
letters.add("a");
letters.add("b");
letters.add("c");
console.log(letters.size);

### code snipet 2
Memeriksa keberadaan nilai menggunakan `has()` serta menghapus elemen tertentu dengan `delete()` atau mengosongkan himpunan dengan `clear()`.

const fruits = new Set(["Apple", "Banana", "Mango"]);
const hasMango = fruits.has("Mango"); // true
fruits.delete("Banana");
console.log(hasMango, fruits.size);
fruits.clear();

### code snipet 3
Mengiterasi isi `Set` menggunakan `forEach()` dan pasangan `[value, value]` melalui `entries()`.

const colors = new Set(["Red", "Green", "Blue"]);
colors.forEach((value) => {
  console.log(value);
});
for (const entry of colors.entries()) {
  console.log(entry);
}

### code snipet 4
Melakukan operasi gabungan (`union()`) dan irisan (`intersection()`) antara dua objek `Set`.

const setA = new Set([1, 2, 3]);
const setB = new Set([3, 4, 5]);
const unionSet = setA.union(setB);
const intersectionSet = setA.intersection(setB);

### code snipet 5
Mengecek relasi himpunan menggunakan `isSubsetOf()`, `isSupersetOf()`, dan `isDisjointFrom()`, serta selisih simetris (`symmetricDifference()`).

const baseSet = new Set([1, 2, 3, 4]);
const subSet = new Set([1, 2]);
const otherSet = new Set([8, 9]);
const checkSub = subSet.isSubsetOf(baseSet); // true
const checkDisjoint = baseSet.isDisjointFrom(otherSet); // true
const diffSym = baseSet.symmetricDifference(new Set([3, 4, 5]));

## Security and Privacy
Objek `Set` beroperasi secara lokal di memori *runtime* JavaScript dan tidak melakukan transmisi data jaringan secara otomatis. Namun, jika `Set` menyimpan data sensitif (seperti identifier pengguna atau token), hindari mencetak isi `Set` atau hasil iterasinya ke *console* maupun DOM yang dapat diakses pengguna akhir. Selain itu, pastikan validasi input dilakukan sebelum memanggil `add()` atau `delete()` agar data yang tidak diharapkan tidak memengaruhi logika akses atau penyaringan.

## Technical Summary
`Set` menyimpan elemen dengan nilai unik dan menyediakan properti `size` sebagai satu-satunya properti bawaan pada referensi yang ditampilkan[cite: 12, 13]. Selain metode dasar (`new Set()`, `add()`, `delete()`, `clear()`, `has()`, `forEach()`, `keys()`, `values()`, `entries()`), referensi revisi Juli 2025 juga mencakup metode operasi dan relasi himpunan (`difference()`, `intersection()`, `union()`, `symmetricDifference()`, `isDisjointFrom()`, `isSubsetOf()`, `isSupersetOf()`)[cite: 12, 13].

## Spesifications
* **Bahasa**: JavaScript (ECMAScript)
* **Catatan Revisi Referensi**: Revised July 2025
* **Properti**: `size`
* **Metode Utama**: `new Set()`, `add()`, `clear()`, `delete()`, `difference()`, `entries()`, `forEach()`, `has()`, `intersection()`, `isDisjointFrom()`, `isSubsetOf()`, `isSupersetOf()`, `keys()`, `symmetricDifference()`, `union()`, `values()`[cite: 12, 13]

## Compability
Berikut adalah kompatibilitas referensi fitur `Set` JavaScript dengan teknologi dan lingkungan terkait:

| Teknologi / Komponen | Status Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| JavaScript Runtime (ES6+ / Modern) | Kompatibel | Mendukung konstruktor `Set`, properti `size`, dan metode dasar/iterator |
| Metode Set Logic (`union`, `intersection`, `difference`, dll.) | Bergantung Versi Runtime | Membutuhkan mesin JavaScript modern yang mendukung penambahan metode himpunan terbaru |
| HTML5 / Web Browser Client-Side | Kompatibel | Dapat digunakan langsung di dalam skrip *browser* |
| Node.js / Runtime Non-Browser | Kompatibel | Tersedia sebagai bagian dari standar bahasa JavaScript |

## Reference
- W3Schools. (n.d.). JavaScript Set Reference. W3Schools Online Web Tutorials. https://www.w3schools.com/js/js_set_reference.asp
- MDN Web Docs. (n.d.). Set. Mozilla. https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set
  
