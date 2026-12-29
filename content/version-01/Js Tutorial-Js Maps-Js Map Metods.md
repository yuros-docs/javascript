---
date: 2026-12-28T18:07:00+07:00
title: "JavaScript Map Methods"
group: "JS Maps"
sorts: 99
terms: "programing"
owner: Safarah Nadia Shifa
description: "A reference guide to built-in JavaScript Map methods for inserting, retrieving, checking, iterating, and deleting key-value pairs."
---

## General
Objek `Map` di JavaScript digunakan untuk menyimpan data dalam bentuk pasangan *key-value* dengan urutan penyisipan yang selalu terjaga. Berbeda dengan objek biasa yang memaksa key menjadi string atau symbol, `Map` memperbolehkan key dari tipe data apa pun—termasuk angka, boolean, maupun objek.

Untuk mengelola data di dalamnya secara efektif, `Map` menyediakan serangkaian method bawaan seperti `set()`, `get()`, `has()`, `delete()`, `clear()`, serta properti `size`.

## Attribute
- **`set(key, value)`**: Menambah pasangan baru atau memperbarui nilai jika key sudah ada.
- **`get(key)`**: Mengambil nilai berdasarkan key yang dicari.
- **`has(key)`**: Mengembalikan `true` jika key ditemukan, `false` jika tidak.
- **`delete(key)`** & **`clear()`**: Menghapus satu entri tertentu atau mengosongkan seluruh `Map`.
- **`size`**: Properti untuk mengetahui jumlah total entri di dalam `Map`.

## Example

### code snipet 1
Menambah dan mengambil data dengan `set()` dan `get()`.
```javascript
const harga = new Map();
harga.set("apel", 15000);
harga.set("jeruk", 20000);
console.log(harga.get("apel")); // 15000
```

### code snipet 2
Memeriksa keberadaan key dengan `has()` dan ukuran dengan `size`.
```javascript
const stok = new Map([["buku", 12], ["pena", 30]]);
console.log(stok.has("buku")); // true
console.log(stok.size);        // 2
```

### code snipet 3
Menghapus satu entri dengan `delete()`.
```javascript
const pengguna = new Map([["id1", "Dina"], ["id2", "Raka"]]);
pengguna.delete("id1");
console.log(pengguna.has("id1")); // false
```

### code snipet 4
Mengulang seluruh isi `Map` menggunakan `forEach()`.
```javascript
const nilai = new Map([["Matematika", 90], ["Bahasa", 85]]);
nilai.forEach((value, key) => {
  console.log(`${key}: ${value}`);
});
```

### code snipet 5
Mengambil seluruh kunci dengan `keys()`, nilai dengan `values()`, atau pasangan dengan `entries()`.
```javascript
const kota = new Map([["JKT", "Jakarta"], ["BDG", "Bandung"]]);
console.log(Array.from(kota.keys()));
console.log(Array.from(kota.values()));
```

## Security and Privacy
Keunggulan `Map` dibanding objek biasa adalah terhindar dari celah *prototype pollution* saat key berasal dari input pengguna yang tidak tepercaya (seperti `__proto__` atau `constructor`), karena `Map` tidak mewarisi key dari `Object.prototype`.

## Technical Summary
Operasi pencarian, penambahan, dan penghapusan pada `Map` dioptimalkan oleh engine JavaScript sehingga umumnya berjalan dalam waktu konstan $O(1)$ secara rata-rata. Selain itu, `Map` menggunakan algoritma *SameValueZero* untuk membandingkan kesamaan key (sehingga `NaN` dianggap sama dengan `NaN`).

## Spesifications
- **Standar**: ECMAScript 2015 (ES6)
- **Tipe key**: Semua tipe data (primitif maupun objek)
- **Urutan iterasi**: Berdasarkan urutan penyisipan
- **Metode iterasi**: `forEach()`, `entries()`, `keys()`, `values()`

## Compability

| Browser / Runtime | Status Dukungan | Versi Minimal |
| --- | --- | --- |
| Chrome | Didukung penuh | Chrome 38+ |
| Firefox | Didukung penuh | Firefox 13+ |
| Edge | Didukung penuh | Edge 12+ |
| Safari | Didukung penuh | Safari 8+ |
| Node.js | Didukung penuh | Node 4+ |

## Reference
- MDN Web Docs. (n.d.). *Map—JavaScript*. Retrieved December 28, 2026, from https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map
- W3Schools. (n.d.). *JavaScript map methods*. Retrieved December 28, 2026, from https://www.w3schools.com/js/js_map_methods.asp
