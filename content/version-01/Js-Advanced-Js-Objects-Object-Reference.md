---
date: 2026-12-29T08:32:00+07:00
title: "JavaScript Object Reference"
group: "JS Objects"
sorts: 282
terms: "programming"
owner: Safarah Nadia Shifa
description: "An explanation of object references in JavaScript, covering pass-by-reference behavior, shallow copies, and deep cloning techniques."
---

## General
Berbeda dengan tipe data primitif (seperti `string`, `number`, atau `boolean`) yang disalin berdasarkan nilainya, objek di JavaScript disimpan dan disalin berdasarkan **referensi** (alamat di memori).

Artinya, jika kita menulis `const b = a` di mana `a` adalah sebuah objek, maka `b` bukanlah salinan terpisah. Keduanya menunjuk ke objek yang sama persis. Perubahan properti lewat `b` akan langsung terlihat juga di `a`.

## Attribute
- **Shared reference**: Penugasan `=` pada objek hanya menyalin pointer memori.
- **Perbandingan objek**: Dua objek dengan isi identik tetap bernilai `false` saat dibandingkan dengan `===` jika alamat memorinya berbeda.
- **Shallow Copy**: Menggunakan spread syntax `{ ...obj }` atau `Object.assign()` untuk menyalin level terluar.
- **Deep Copy**: Menggunakan `structuredClone(obj)` untuk menyalin objek bersarang secara menyeluruh.

## Example

### code snipet 1
Perubahan lewat variabel referensi ikut memengaruhi objek asli.
```javascript
const person = { nama: "Dina", umur: 20 };
const salinan = person;
salinan.umur = 21;
console.log(person.umur); // 21
```

### code snipet 2
Membandingkan dua objek dengan isi sama namun referensi berbeda.
```javascript
const obj1 = { a: 1 };
const obj2 = { a: 1 };
console.log(obj1 === obj2); // false
console.log(obj1 === obj1); // true
```

### code snipet 3
Membuat salinan dangkal (shallow copy) dengan spread operator.
```javascript
const asli = { kota: "Jakarta", kode: "JKT" };
const copy = { ...asli };
copy.kota = "Depok";
console.log(asli.kota); // Jakarta
```

### code snipet 4
Membuat salinan dalam (deep copy) menggunakan `structuredClone()`.
```javascript
const user = { nama: "Raka", alamat: { kota: "Bandung" } };
const clone = structuredClone(user);
clone.alamat.kota = "Surabaya";
console.log(user.alamat.kota); // Bandung
```

### code snipet 5
Mengunci perubahan properti objek dengan `Object.freeze()`.
```javascript
const config = Object.freeze({ mode: "produksi" });
// config.mode = "dev"; // Tidak berubah pada non-strict mode
console.log(config.mode);
```

## Security and Privacy
Bug mutasi referensi sering menyebabkan kebocoran state antar pengguna atau antar komponen pada aplikasi frontend. Jika sebuah fungsi menerima objek konfigurasi atau data pengguna dari luar, selalu lakukan kloning sebelum memodifikasinya agar state asli tidak rusak.

## Technical Summary
Di dalam mesin JavaScript (seperti V8), tipe primitif dialokasikan secara ringan, sedangkan objek ditempatkan di area *heap memory*. Variabel hanya memegang referensi ke lokasi heap tersebut. Pemanggilan `Object.assign()` dan `{ ...obj }` hanya memutus referensi di tingkat pertama; objek bersarang di dalamnya masih berbagi referensi jika tidak memakai *deep clone*.

## Spesifications
- **Standar**: ECMAScript (seluruh versi modern)
- **API Deep Clone**: `structuredClone()` (ES/HTML Standard modern)
- **API Proteksi**: `Object.freeze()`, `Object.seal()`, `Object.preventExtensions()`

## Compability

| Fitur / API | Status Dukungan | Keterangan |
| --- | --- | --- |
| Spread `{ ...obj }` | Didukung penuh | Chrome 60+, Firefox 55+, Node 8+ |
| `Object.assign()` | Didukung penuh | Seluruh browser modern |
| `structuredClone()` | Didukung penuh | Chrome 98+, Firefox 94+, Node 17+ |
| `Object.freeze()` | Didukung penuh | Standar ES5+ |

## Reference
- MDN Web Docs. (n.d.). *structuredClone()—Web APIs*. Retrieved December 28, 2026, from https://developer.mozilla.org/en-US/docs/Web/API/Window/structuredClone
- W3Schools. (n.d.). *JavaScript objects*. Retrieved December 28, 2026, from https://www.w3schools.com/js/js_objects.asp
