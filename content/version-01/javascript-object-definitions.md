---
date: 2026-12-27T01:01:00+07:00
title: "JavaScript Object Definitions"
group: "javascript"
sorts: 229
terms: "programming"
owner: "Aylaffaiqa"
description: "Terjemahan materi JavaScript Object Definitions beserta contoh penerapan kode dan output-nya."
---

## General

**JavaScript Object Definitions** membahas cara mendefinisikan dan membuat objek di JavaScript—melalui *object literal*, `new Object()`, `Object.create()`, `Object.fromEntries()`, dan `Object.assign()`—serta perbedaan antara tipe primitif yang *immutable* dan objek yang *mutable* serta diakses berdasarkan referensi.

## Attribute

- **Judul Halaman:** JavaScript Object Definitions
- **Bahasa Pemrograman:** JavaScript
- **Topik Utama:** *Object literal*, `new Object()`, `Object.create()`, `Object.fromEntries()`, `Object.assign()`, mutabilitas & referensi
- **Penulis / Penguji:** Aylaffaiqa
- **Tanggal Pembaruan:** 2026-12-27
- **Format Keluaran:** Markdown (`.md`) dengan blok kode dan blok `**Output**`

## Example

### code snipet 1

Membuat objek menggunakan *object literal*:

```javascript
const penyihir = {
  nama: "Harry Potter",
  asrama: "Gryffindor",
  tahunMasuk: 1991
};
console.log(penyihir.nama, penyihir.asrama);
```

**Output**

```text
Harry Potter Gryffindor
```

### code snipet 2

Membuat objek baru yang mewarisi prototipe dengan `Object.create()`:

```javascript
const siswaHogwarts = { sekolah: "Hogwarts", aktif: true };
const hermione = Object.create(siswaHogwarts);
hermione.nama = "Hermione Granger";
console.log(hermione.nama, hermione.sekolah);
```

**Output**

```text
Hermione Granger Hogwarts
```

### code snipet 3

Membuat objek dari entri *iterable* dengan `Object.fromEntries()`:

```javascript
const poinAsrama = [
  ["Gryffindor", 482],
  ["Slytherin", 472],
  ["Ravenclaw", 426]
];
const skor = Object.fromEntries(poinAsrama);
console.log(skor);
```

**Output**

```text
{ Gryffindor: 482, Slytherin: 472, Ravenclaw: 426 }
```

### code snipet 4

Menggabungkan properti beberapa objek ke target baru dengan `Object.assign()`:

```javascript
const profil = { nama: "Ron Weasley", peran: "Siswa" };
const pembaruan = { peran: "Prefek", hewan: "Pigwidgeon" };
const hasil = Object.assign({}, profil, pembaruan);
console.log(hasil);
```

**Output**

```text
{ nama: 'Ron Weasley', peran: 'Prefek', hewan: 'Pigwidgeon' }
```

### code snipet 5

Menunjukkan semantik referensi pada mutasi objek:

```javascript
const tongkatA = { kayu: "Holly", panjang: 11 };
const tongkatB = tongkatA;
tongkatB.panjang = 12;
console.log(tongkatA.panjang, tongkatB.panjang);
```

**Output**

```text
12 12
```

## Security and Privacy

Mutasi objek lewat referensi bersama dapat menimbulkan *side effect* tak terduga pada state aplikasi, termasuk memicu *prototype pollution* jika kunci dari input yang tidak tepercaya (seperti `__proto__`, `constructor`, atau `prototype`) digabungkan ke objek melalui `Object.assign()` atau `Object.fromEntries()`. Lakukan validasi kunci dan gunakan `Object.freeze()` atau salinan terpisah bila diperlukan.

## Technical Summary

Objek di JavaScript berupa koleksi pasangan kunci-nilai yang bersifat *mutable* dan diteruskan/disalin sebagai referensi ke objek yang sama, berbeda dari 7 tipe primitif (`string`, `number`, `boolean`, `bigint`, `null`, `undefined`, `symbol`). `Object.assign()` melakukan penyalinan dangkal (*shallow copy*) untuk properti *enumerable* milik sendiri.

## Spesifications

* **Pembuatan Objek:** `{ key: value }`, `new Object()`, `Object.create(proto)`, `Object.fromEntries(iterable)`
* **Penggabungan / Penyalinan:** `Object.assign(target, ...sources)`
* **Tipe Primitif (7):** `string`, `number`, `boolean`, `bigint`, `null`, `undefined`, `symbol`

## Compability

| Teknologi / Target | Tingkat Kompatibilitas | Catatan |
| --- | --- | --- |
| Browser Modern (Chrome, Firefox, Safari, Edge) | Penuh | *Object literal* & `new` sejak ES1; `Object.create` (ES5); `Object.assign` (ES6); `Object.fromEntries` (ES2019) |
| Node.js, Deno & Bun | Penuh | Didukung penuh pada runtime modern |
| Penyalinan Mendalam (*Deep Copy*) | Terbatas | `Object.assign()` hanya menyalin tingkat pertama; gunakan `structuredClone()` untuk struktur bersarang |

## Reference

* Ecma International. (2024). *ECMAScript Language Specification: Object Objects*. https://tc39.es/ecma262/
* MDN Web Docs. (2025). *Working with objects*. Mozilla. https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Working_with_objects
* W3Schools. (2025). *JavaScript object definitions*. W3Schools Online Web Tutorials. https://www.w3schools.com/js/js_object_definition.asp
