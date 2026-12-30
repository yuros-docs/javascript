---
date: 2026-12-29T09:00:00+07:00
title: "JS Function Definitions"
group: "javascript"
sorts: 251
terms: "programing"
owner:
  - "Andini Aida Ramadhani"
description: "An overview of various ways to define functions in JavaScript, including Function Declarations, Function Expressions, Hoisting, Self-Invoking Functions, and Arrow Functions."
---

## General

Dalam JavaScript, fungsi dapat didefinisikan melalui beberapa sintaks berbeda sesuai kebutuhan pengembangan. Setiap cara pendefinisian memiliki karakteristik eksekusi, perilaku *hoisting*, serta pengelolaan konteks `this` tersendiri.

Berikut adalah kode asli dari dokumentasi W3Schools untuk **Function Declaration** dan **Function Expression**:

```javascript
// Function Declaration
function myFunction(a, b) {
  return a * b;
}

// Function Expression
const x = function (a, b) { return a * b; };
```

## Attribute

Lima konsep dan cara pendefinisian fungsi di JavaScript meliputi:

1. **Function Declarations:** Deklarasi fungsi standar menggunakan kata kunci `function`.
2. **Function Expressions:** Fungsi anonim yang disimpan di dalam variabel dan dipanggil melalui nama variabel tersebut.
3. **Function Hoisting:** Deklarasi fungsi reguler diangkat ke atas *scope* secara otomatis sehingga dapat dipanggil sebelum baris deklarasinya ditulis (tidak berlaku pada *Function Expression*).
4. **Self-Invoking Functions (IIFE):** Ekspresi fungsi yang diapit tanda kurung `()` dan langsung dijalankan otomatis:
   ```javascript
   (function () {
     let x = "Hello!!";
   })();
   ```
5. **Arrow Functions (`=>`):** Sintaks ringkas ES6 yang tidak memerlukan kata kunci `function`, `return`, maupun kurung kurawal untuk satu ekspresi, serta tidak memiliki konteks `this` sendiri (`const x = (x, y) => x * y;`).

## Example

Berikut adalah lima contoh penerapan berbagai definisi fungsi di JavaScript beserta hasil keluarannya:

### code snipet 1

```javascript
function tambah(a, b) {
  return a + b;
}

console.log("Hasil:", tambah(12, 8));
```

**Output:**
```text
Hasil: 20
```

### code snipet 2

```javascript
const kali = function(x, y) {
  return x * y;
};

console.log("Hasil kali:", kali(4, 5));
```

**Output:**
```text
Hasil kali: 20
```

### code snipet 3

```javascript
console.log("Kuadrat dari 5 adalah:", kuadrat(5));

function kuadrat(n) {
  return n * n;
}
```

**Output:**
```text
Kuadrat dari 5 adalah: 25
```

### code snipet 4

```javascript
(function() {
  let pesan = "Fungsi ini langsung berjalan otomatis!";
  console.log(pesan);
})();
```

**Output:**
```text
Fungsi ini langsung berjalan otomatis!
```

### code snipet 5

```javascript
const kurang = (a, b) => a - b;

console.log("Hasil pengurangan:", kurang(30, 12));
```

**Output:**
```text
Hasil pengurangan: 18
```

## Security and Privacy

Hindari penggunaan konstruktor `new Function()` karena mengevaluasi string menjadi kode secara dinamis (serupa `eval()`), yang membuka celah *Code Injection* dan melanggar kebijakan *Content Security Policy* (CSP). Sebaliknya, pola *Self-Invoking Function* (IIFE) bermanfaat untuk menjaga privasi variabel internal di dalam lingkup terisolasi.

## Technical Summary

Pada fase pembuatan konteks eksekusi (*creation phase*), mesin JavaScript mengalokasikan objek *Function Declaration* secara utuh ke memori sehingga *hoisting* dapat terjadi. Sementara itu, *Function Expression* dan *Arrow Function* tunduk pada aturan inisialisasi variabel (`var`, `let`, `const`), dan *Arrow Function* mewarisi nilai `this` secara leksikal dari lingkup induknya.

## Spesifications

* **Standar Bahasa:** ECMAScript 5 & ECMAScript 2015 / ES6 (*Arrow Functions*)
* **Properti Objek:** `arguments.length` dan `function.toString()`
* **Pengikatan `this`:** Dinamis pada fungsi biasa; leksikal pada *Arrow Function*

## Compability

| Browser / Runtime | Function Declaration & Expression | Arrow Function (`=>`) | Keterangan |
| :--- | :--- | :--- | :--- |
| **Google Chrome (45+)** | Didukung Penuh | Didukung Penuh | Arrow function didukung penuh sejak Chrome 45. |
| **Mozilla Firefox (22+)** | Didukung Penuh | Didukung Penuh | Kompatibel penuh dengan seluruh sintaks fungsi ES6. |
| **Apple Safari (10+)** | Didukung Penuh | Didukung Penuh | Didukung penuh pada macOS dan iOS. |
| **Microsoft Edge (12+)** | Didukung Penuh | Didukung Penuh | Mendukung seluruh cara definisi fungsi. |
| **Internet Explorer (11)** | Didukung Penuh | Tidak Didukung | IE 11 tidak mendukung sintaks *Arrow Function*. |

## Reference

- Ecma International. (2024). *Function Definitions — ECMAScript 2024 Language Specification*. Ecma International. https://tc39.es
- Refsnes Data. (2024). *JavaScript Function Definitions*. W3Schools. https://w3schools.com
