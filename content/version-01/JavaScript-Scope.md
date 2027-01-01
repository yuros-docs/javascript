---
date: 2026-12-27T17:44:00+07:00
title: "JavaScript Scope"
group: "JavaScript"
sorts: 150
terms: "programing"
owner: Aisha Kamila
description: "Documentation on the concept of scope (variable accessibility/visibility) in JavaScript, covering global scope, function scope, block scope, strict mode, and the variable lifecycle."
---

## General
**Scope** dalam JavaScript menentukan tingkat aksesibilitas atau visibilitas dari sebuah variabel. Secara umum, variabel di JavaScript memiliki tiga jenis cakupan (*scope*), yaitu **Global Scope**, **Function Scope**, dan **Block Scope**. Memahami *scope* sangat penting untuk mencegah penimpaan nilai variabel yang tidak disengaja (*unintended variable overwrites*) serta menjaga kerapian struktur dan organisasi kode[cite: 13].

## Attribute
Berikut adalah atribut dan konsep utama terkait *scope* di JavaScript:
- **Global Scope**: Variabel yang dideklarasikan secara global (di luar blok atau fungsi mana pun). Variabel ini dapat diakses dari mana saja di dalam program JavaScript. Kata kunci `var`, `let`, dan `const` memiliki perilaku serupa saat dideklarasikan di luar blok (semuanya memiliki *global scope*).
- **Function Scope**: Setiap fungsi di JavaScript memiliki *scope*-nya sendiri. Variabel yang didefinisikan di dalam fungsi (baik dengan `var`, `let`, maupun `const`) bersifat lokal, hanya dapat diakses dari dalam fungsi tersebut, tidak dapat diakses oleh skrip atau fungsi lain di luarnya, dibuat saat fungsi dimulai, dan dihapus saat fungsi selesai dijalankan. Argumen/parameter fungsi juga bekerja sebagai variabel lokal di dalam fungsi.
- **Block Scope**: Diperkenalkan pada ES6 melalui kata kunci `let` dan `const`. Variabel yang dideklarasikan dengan `let` atau `const` di dalam blok `{ }` hanya dapat diakses di dalam blok tersebut. Sebaliknya, kata kunci `var` tidak memiliki *block scope* sehingga tetap dapat diakses dari luar blok `{ }`.
- **Automatically Global**: Jika sebuah nilai ditetapkan ke variabel yang belum pernah dideklarasikan, variabel tersebut akan otomatis menjadi variabel global (meskipun berada di dalam fungsi).
- **Strict Mode**: Mode ketat yang didukung semua browser modern. Dalam *Strict Mode*, variabel yang tidak dideklarasikan tidak akan otomatis menjadi variabel global.
- **Global Variables in HTML**: Dalam lingkungan HTML, *global scope* adalah objek `window`. Variabel global yang dibuat dengan `var` akan menjadi properti dari objek `window` (`window.namaVariabel`), sedangkan variabel yang dibuat dengan `let` tidak menjadi bagian dari objek `window`.
- **Lifetime of Variables**: Siklus hidup variabel dimulai saat dideklarasikan. Variabel lokal (fungsi) dihapus ketika fungsi selesai dieksekusi, sedangkan variabel global pada browser web dihapus ketika jendela atau tab browser ditutup[cite: 13].

## Example

### code snipet 1
**Global Scope dengan `const` untuk Konfigurasi Aplikasi**
```javascript
const appName = "Sistem Inventaris";

function showHeader() {
    console.log("Selamat datang di " + appName);
}

function showFooter() {
    console.log("Hak Cipta © 2026 - " + appName);
}

showHeader();
showFooter();
```

### code snipet 2
**Function Scope dan Penggunaan Nama Variabel yang Sama**
```javascript
function calculateArea() {
    let result = 10 * 5;
    console.log("Luas:", result);
}

function calculatePerimeter() {
    let result = 2 * (10 + 5);
    console.log("Keliling:", result);
}

calculateArea();       // Output: Luas: 50
calculatePerimeter();  // Output: Keliling: 30
// console.log(result); // Error: result is not defined
```

### code snipet 3
**Block Scope dengan `let` di Dalam Percabangan `if`**
```javascript
let score = 85;

if (score >= 75) {
    let status = "Lulus";
    console.log("Status di dalam blok:", status); // Output: Lulus
}

// console.log(status); // Error: status is not defined
```

### code snipet 4
**Perbedaan `var` dan `let` di Dalam Blok Perulangan `for`**
```javascript
for (var i = 0; i < 3; i++) {
    // var tidak memiliki block scope
}
console.log("Nilai i (var) di luar blok:", i); // Output: 3

for (let j = 0; j < 3; j++) {
    // let memiliki block scope
}
// console.log(j); // Error: j is not defined
```

### code snipet 5
**Mencegah *Automatically Global* Menggunakan Strict Mode**
```javascript
"use strict";

function setUsername() {
    // user = "Budi"; // Akan menghasilkan ReferenceError di Strict Mode
    let user = "Budi";
    console.log("Pengguna:", user);
}

setUsername();
```

### code snipet 6
**Parameter Fungsi sebagai Variabel Lokal**
```javascript
function greet(name, role) {
    let message = `Halo ${name}, Anda masuk sebagai ${role}.`;
    return message;
}

console.log(greet("Siti", "Admin"));
// console.log(name); // Error: name hanya berlaku di dalam fungsi greet
```

### code snipet 7
**Perbedaan Variabel Global `var` dan `let` pada Objek `window` (Browser)**
```javascript
var legacyToken = "ABC-123";
let modernToken = "XYZ-789";

console.log(window.legacyToken); // Output: "ABC-123" (menempel pada window)
console.log(window.modernToken); // Output: undefined (tidak menempel pada window)
```

## Security and Privacy
- **Hindari Variabel Global yang Tidak Perlu**: Jangan membuat variabel global kecuali benar-benar diperlukan. Variabel atau fungsi global dapat menimpa variabel atau fungsi bawaan objek `window`, dan sebaliknya, fungsi lain (termasuk objek `window`) dapat menimpa variabel global Anda.
- **Gunakan `"use strict"`**: Mengaktifkan *Strict Mode* mencegah pembuatan variabel global secara tidak sengaja (*accidental globals*) yang dapat membocorkan data antar bagian kode atau memicu perilaku tak terduga.
- **Isolasi Data dengan `let` dan `const`**: Memanfaatkan *block scope* membantu memastikan data sensitif atau sementara tidak dapat diakses dari luar blok logika tempat data tersebut diproses[cite: 13].

## Technical Summary
Secara teknis, *scope* di JavaScript mengatur rantai pencarian variabel (*scope chain*) dan manajemen memori. Sebelum ES6, JavaScript hanya memiliki *Global Scope* dan *Function Scope*. Kehadiran `let` dan `const` pada ES6 memperkenalkan *Block Scope* yang membatasi visibilitas variabel di dalam tanda kurung kurawal `{ }`. Dalam browser, deklarasi global menggunakan `var` akan secara otomatis melekat sebagai properti pada objek global `window`, sedangkan `let` dan `const` tetap berada di dalam *global lexical environment* tanpa mencemari objek `window`. Variabel lokal akan dibebaskan dari memori ketika eksekusi fungsi berakhir, sedangkan variabel global bertahan hingga tab atau jendela browser ditutup[cite: 13].

## Spesifications
- **Bahasa Pemrograman**: JavaScript (ECMAScript)
- **Jenis Scope**: Global Scope, Function Scope, Block Scope
- **Kata Kunci Deklarasi**: `var` (Function/Global Scope), `let` dan `const` (Block/Function/Global Scope)
- **Standar Terkait**: ES6 / ECMAScript 2015 (Pengenalan `let` dan `const` untuk *Block Scope*)
- **Mode Keamanan**: Strict Mode (`"use strict"`)[cite: 13]

## Compability

| Teknologi / Standar | Tingkat Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| **ECMAScript 5 (ES5) ke Bawah** | Parsial | Mendukung *Global Scope*, *Function Scope*, `var`, dan *Strict Mode*, namun belum mendukung *Block Scope* (`let` dan `const`). |
| **ECMAScript 2015 (ES6) ke Atas** | Penuh (100%) | Mendukung seluruh jenis *scope* termasuk *Block Scope* dengan `let` dan `const`. |
| **Browser Modern (Chrome, Edge, Firefox, Safari)** | Penuh (100%) | Mendukung *Strict Mode*, isolasi objek `window` untuk `let`/`const`, serta pengelolaan siklus hidup variabel. |
| **Node.js** | Tinggi | Mendukung ketiga jenis *scope*, namun objek globalnya adalah `global` (bukan `window`) dan setiap file memiliki *module scope* tersendiri. |

## Reference
- Mozilla Developer Network (MDN). (n.d.). *Scope - MDN Web Docs Glossary*. https://developer.mozilla.org/en-US/docs/Glossary/Scope
- W3Schools. (n.d.). *JavaScript Scope*. W3Schools Online Web Tutorials. https://www.w3schools.com/js/js_scope.asp
