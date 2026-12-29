---
date: 2026-12-29T13:07:00+07:00
title: "JavaScript Function Reference"
group: "JavaScript"
sorts: 256
terms: "programming"
owner: Sarah Nabila Ramadhanti
description: "Reference documentation for the JavaScript Function object (December 2025 revision), covering the call(), apply(), bind(), and toString() methods, the length and name properties, and the precedence of the 'this' keyword."
---

## General
Pada JavaScript, fungsi merupakan objek sehingga memiliki properti dan metode bawaan untuk mengatur konteks eksekusi (`this`), jumlah parameter, nama, serta representasi kode sumbernya. Kata kunci `this` bukan variabel melainkan kata kunci yang nilainya tidak dapat diubah secara langsung, dan objek yang dirujuknya bergantung pada konteks pemanggilan serta urutan presedensinya.

## Attribute
Berikut adalah metode, properti, dan konteks utama yang terdokumentasi pada referensi JavaScript Function:
- **`apply()`**: Memanggil fungsi dengan nilai `this` tertentu dan argumen berbentuk array
- **`bind()`**: Mengembalikan fungsi baru dengan nilai `this` yang ditetapkan
- **`call()`**: Memanggil fungsi dengan nilai `this` tertentu dan argumen terpisah
- **`length`**: Mengembalikan jumlah parameter yang diharapkan oleh fungsi
- **`name`**: Mengembalikan nama fungsi
- **`toString()`**: Mengembalikan representasi string dari kode sumber fungsi
- **`this`**: Kata kunci konteks objek yang berbeda menurut cakupan (objek global, `undefined` pada *strict mode*, metode objek, elemen *event*, atau objek eksplisit)

## Example
Berikut adalah 5 contoh kode berbeda yang merepresentasikan penggunaan referensi `Function` dan `this` dari W3Schools:

### Code snippet 1
Memanggil fungsi dengan konteks `this` eksplisit dan argumen individual menggunakan `call()`.

```javascript
function greet(greeting, punctuation) {
  return `${greeting}, ${this.name}${punctuation}`;
}
const user = { name: "Nadia" };
console.log(greet.call(user, "Halo", "!"));
```

### Code snippet 2
Memanggil fungsi dengan konteks `this` eksplisit dan daftar argumen berupa array menggunakan `apply()`.

```javascript
const scores = [12, 45, 29, 38];
const highest = Math.max.apply(null, scores);
console.log(highest);
```

### Code snippet 3
Mengikat nilai `this` secara permanen ke objek tertentu menggunakan `bind()`.

```javascript
const account = { owner: "Raka" };
function getOwner() {
  return this.owner;
}
const boundGetOwner = getOwner.bind(account);
console.log(boundGetOwner());
```

### Code snippet 4
Membaca metadata fungsi menggunakan properti `name`, `length`, dan metode `toString()`.

```javascript
function multiply(a, b) {
  return a * b;
}
console.log(multiply.name);
console.log(multiply.length);
console.log(multiply.toString());
```

### Code snippet 5
Membedakan perilaku `this` pada *strict mode* (`undefined`) dan *event handler* elemen HTML.

```javascript
"use strict";
function checkContext() {
  return this;
}
// Contoh event HTML: <button onclick="console.log(this.tagName)">Klik</button>
```

## Security and Privacy
Penentuan nilai `this` secara eksplisit melalui `call()`, `apply()`, maupun `bind()` dapat memperluas akses ke properti objek apabila fungsi yang tidak tepercaya dipanggil dengan konteks data sensitif. Pada *strict mode*, `this` di dalam fungsi biasa bernilai `undefined` sehingga mencegah mutasi tak terduga pada objek global, sedangkan pemanggilan `toString()` dapat mengekspos struktur implementasi fungsi di sisi klien.

## Technical Summary
Urutan presedensi penentuan `this` dimulai dari (1) `bind()`, diikuti (2) `apply()` dan `call()` pada tingkat yang sama, lalu (3) metode pada objek, dan terakhir (4) cakupan global. Selain itu, `this` merujuk ke objek global (atau `undefined` dalam *strict mode*), ke objek pemilik metode, atau ke elemen penerima *event*.

## Spesifications
- **Bahasa**: JavaScript (ECMAScript)
- **Catatan Revisi Referensi**: Revised December 2025
- **Metode Objek Function**: `apply()`, `bind()`, `call()`, `toString()`
- **Properti Objek Function**: `length`, `name`

## Compability
Berikut adalah kompatibilitas metode, properti, dan konteks `this` pada fungsi JavaScript dengan lingkungan terkait:

| Teknologi / Komponen | Status Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| JavaScript Runtime (ES5+ / Modern) | Kompatibel | Mendukung `call()`, `apply()`, `bind()`, `length`, `name`, dan `toString()` |
| Strict Mode (`"use strict"`) | Kompatibel | Menetapkan `this` pada fungsi biasa menjadi `undefined` |
| HTML DOM Event Handlers | Kompatibel | `this` merujuk pada elemen yang menerima *event* |
| Global Scope (`window` / Global Object) | Kompatibel | Menjadi acuan `this` pada urutan presedensi terendah saat tidak di-*bind* atau dipanggil sebagai metode |

## Reference
- W3Schools. (n.d.). JavaScript Function Reference. W3Schools Online Web Tutorials. https://www.w3schools.com/js/js_function_reference.asp
- MDN Web Docs. (n.d.). Function. Mozilla. https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function
