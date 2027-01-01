---
date: 2026-12-29T02:55:00+07:00
title: "JavaScript Object Protection"
group: "JavaScript"
sorts: 280
terms: "programing"
owner: Pajrian Dzaky Ramadhan
description: "Panduan untuk melindungi objek JavaScript menggunakan const, Object.preventExtensions(), Object.seal(), dan Object.freeze()."
---

## General
Di JavaScript, objek bisa dilindungi dari perubahan yang tidak disengaja menggunakan beberapa method bawaan `Object`:

- **`const`:** mencegah variabel diganti ke objek baru, tetapi isi properti di dalamnya masih bisa diubah.
- **`Object.preventExtensions(obj)`:** mencegah penambahan properti baru pada objek, tapi properti lama masih bisa diubah atau dihapus.
- **`Object.seal(obj)`:** mencegah penambahan dan penghapusan properti, namun nilai properti yang sudah ada masih bisa diubah.
- **`Object.freeze(obj)`:** membuat objek benar-benar tidak bisa diubah (tidak bisa tambah, hapus, atau ubah properti).

Masing-masing punya pasangan pengecekan: `Object.isExtensible()`, `Object.isSealed()`, dan `Object.isFrozen()`. Di *strict mode*, perubahan ilegal akan memunculkan error; di mode biasa gagal diam-diam.

## Attributes
| Method | Tambah Properti | Hapus Properti | Ubah Nilai |
|---|---|---|---|
| `Object.preventExtensions()` | Tidak | Ya | Ya |
| `Object.seal()` | Tidak | Tidak | Ya |
| `Object.freeze()` | Tidak | Tidak | Tidak |

## Example
**1. Mencegah ekstensi objek**
```javascript
const person = { firstName: "John", lastName: "Doe" };
Object.preventExtensions(person);
person.nationality = "English"; // Gagal / Error di strict mode
```
**2. Mengecek status extensible**
```javascript
let answer = Object.isExtensible(person); // false
```
**3. Menyegel objek dengan seal()**
```javascript
const car = { type: "Fiat", model: "500" };
Object.seal(car);
delete car.model; // Tidak bisa dihapus
```
**4. Membekukan objek dengan freeze()**
```javascript
const user = { name: "Ani", age: 21 };
Object.freeze(user);
user.age = 30; // Tidak berubah
```
**5. Mengecek status frozen**
```javascript
let frozen = Object.isFrozen(user); // true
```

## Security dan Privacy
Membantu menjaga integritas objek dari modifikasi tak sengaja (terutama di mode ketat), namun bukan mekanisme keamanan untuk melindungi data rahasia di sisi klien. `Object.freeze()` juga bersifat dangkal (*shallow*), sehingga objek bersarang di dalamnya tetap bisa diubah jika tidak dibekukan secara rekursif.

## Technical Summary
Tiga tingkat perlindungan objek JavaScript: `preventExtensions`, `seal`, dan `freeze`.

## Specification
ECMAScript 5 (ES5) ke atas.

## Compatibility
Didukung di semua browser modern dan Node.js.

## Referensi
W3Schools, *JavaScript Object Protection*: https://www.w3schools.com/js/js_object_protection.asp