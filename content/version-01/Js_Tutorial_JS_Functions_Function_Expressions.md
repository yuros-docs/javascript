---
date: 2026-12-29T13:51:00+07:00
title: JavaScript Function Expressions
group: javascript
sorts: 44
terms: programing
owner: Ammadhita Aurelia Putri
description: An explanation of Function Expressions in JavaScript, covering anonymous functions, the use of functions within variables, callbacks, the differences between function declarations and function expressions, and hoisting.
---

## General

Function Expression merupakan cara membuat fungsi dalam JavaScript dengan menyimpan fungsi tersebut ke dalam sebuah variabel. Berbeda dengan function declaration yang memiliki nama fungsi secara langsung, function expression dapat dibuat tanpa nama atau disebut sebagai anonymous function. Setelah disimpan dalam variabel, fungsi tersebut dapat dipanggil dengan menggunakan nama variabelnya. Function expression biasanya diakhiri dengan tanda titik koma (`;`) karena termasuk sebuah pernyataan JavaScript.

Fungsi yang disimpan dalam variabel juga dapat digunakan seperti sebuah nilai. Fungsi tersebut bisa diberikan sebagai argumen kepada fungsi lain atau dikembalikan dari fungsi lainnya. Hal ini membuat function expression berguna dalam penggunaan callback. Salah satu perbedaannya dengan function declaration terdapat pada hoisting. Function declaration dapat dipanggil sebelum ditulis dalam kode, sedangkan function expression tidak dapat dipanggil sebelum didefinisikan. Oleh karena itu, function expression baru dapat digunakan setelah proses eksekusi mencapai bagian tempat fungsi tersebut dibuat.

## Attribute

- **Function Expression:** Fungsi yang disimpan ke dalam sebuah variabel.
- **Function Declaration:** Fungsi yang dibuat menggunakan kata kunci `function` dan memiliki nama.
- **Anonymous Function:** Fungsi yang dibuat tanpa memiliki nama.
- **Named Function Expression:** Function expression yang tetap memiliki nama fungsi.
- **Variable:** Tempat untuk menyimpan function expression agar dapat dipanggil melalui nama variabel.
- **Function Keyword:** Kata kunci `function` yang digunakan untuk membuat fungsi.
- **Parameters:** Nilai masukan yang diterima oleh fungsi.
- **Return:** Perintah untuk mengembalikan hasil dari suatu fungsi.
- **Semicolon (`;`):** Tanda titik koma yang biasanya digunakan untuk mengakhiri function expression.
- **Callback:** Fungsi yang diberikan sebagai argumen kepada fungsi lainnya.
- **Hoisting:** Mekanisme JavaScript yang membuat function declaration dapat dipanggil sebelum penulisannya, sedangkan function expression tidak memiliki perilaku yang sama.
- **Function Reference:** Acuan terhadap fungsi yang dapat digunakan melalui nama variabel.
- **Function Call:** Proses menjalankan fungsi dengan menggunakan tanda kurung `()`.

## Example

### Code Snippet 1 – Membuat Function Expression untuk Perkalian

Contoh ini menunjukkan cara membuat function expression dengan menyimpannya ke dalam variabel `multiply`. Fungsi tersebut menerima dua parameter dan mengembalikan hasil perkaliannya.

```javascript
const multiply = function(a, b) {
    return a * b;
};

let result = multiply(4, 3);

console.log(result);
```

**Output:**
```text
12
```

### Code Snippet 2 – Membuat Anonymous Function

Contoh ini menggunakan anonymous function, yaitu fungsi yang tidak memiliki nama dan disimpan dalam variabel `sayHello`. Fungsi dapat dijalankan dengan memanggil nama variabel tersebut.

```javascript
const sayHello = function() {
    return "Hello World";
};

console.log(sayHello());
```

**Output:**
```text
Hello World
```

### Code Snippet 3 – Membuat Named Function Expression

Contoh ini memperlihatkan function expression yang memiliki nama fungsi. Fungsi `add` disimpan dalam variabel `addition` dan digunakan untuk menjumlahkan dua angka.

```javascript
const addition = function add(a, b) {
    return a + b;
};

console.log(addition(5, 3));
```

**Output:**
```text
8
```

### Code Snippet 4 – Menggunakan Function Expression sebagai Callback

Contoh ini menunjukkan bahwa function expression dapat diberikan sebagai argumen kepada fungsi lain. Fungsi `run` menerima fungsi melalui parameter `fn`, kemudian menjalankannya untuk mendapatkan hasil.

```javascript
function run(fn) {
    return fn();
}

const sayHello = function() {
    return "Hello";
};

console.log(run(sayHello));
```

**Output:**
```text
Hello
```

### Code Snippet 5 – Menjalankan Function Expression Setelah Didefinisikan

Contoh ini menunjukkan bahwa function expression harus dibuat terlebih dahulu sebelum dipanggil. Fungsi `greet` disimpan dalam variabel, kemudian dijalankan setelah definisinya selesai.

```javascript
const greet = function() {
    return "Welcome to JavaScript";
};

console.log(greet());
```

**Output:**
```text
Welcome to JavaScript
```

## Security and Privacy

Dalam menggunakan function expression, pengguna sebaiknya memastikan fungsi dipanggil setelah didefinisikan dan memeriksa kembali kode yang digunakan agar tidak terjadi kesalahan saat program dijalankan.

## Technical Summary

Function Expression merupakan cara membuat fungsi dengan menyimpannya ke dalam variabel. Fungsi ini dapat dibuat tanpa nama maupun dengan nama, serta dapat digunakan sebagai nilai, argumen, atau callback. Function expression biasanya diakhiri dengan tanda titik koma (`;`) dan tidak dapat dipanggil sebelum didefinisikan karena tidak mengalami hoisting seperti function declaration. Penggunaannya memberikan fleksibilitas dalam membuat dan menjalankan fungsi pada JavaScript.

## Spesifications

- **Programming Language:** JavaScript
- **Main Topic:** Function Expressions
- **Function Keyword:** `function`
- **Variable Declaration:** `const` dan `let`
- **Function Types:** Anonymous Function dan Named Function Expression
- **Main Components:** Parameters, Return, dan Function Call
- **Callback:** Fungsi yang diberikan sebagai argumen kepada fungsi lain.
- **Statement Ending:** Semicolon (`;`)
- **Hoisting:** Function expression tidak dapat dipanggil sebelum didefinisikan.
- **Main Purpose:** Menyimpan fungsi dalam variabel dan menggunakannya kembali dalam program.

## Compability

| Komponen | Keterangan |
|---|---|
| Function Declaration | Cara membuat fungsi dengan nama yang ditentukan secara langsung. |
| Function Expression | Cara membuat fungsi dengan menyimpannya ke dalam variabel. |
| Anonymous Function | Fungsi yang tidak memiliki nama. |
| Named Function Expression | Fungsi yang memiliki nama dan disimpan dalam variabel. |
| Callback | Penggunaan fungsi sebagai argumen untuk fungsi lainnya. |

## Reference

- W3Schools. (n.d.). *JavaScript function expressions*. https://www.w3schools.com/js/js_function_expressions.asp
