---
date: 2026-12-28T00:06:00+07:00
title: "JavaScript Function Return"
group: "JavaScript"
sorts: 50
terms: "programming"
owner: "Awan Oktakirana Sasi"
description: "A complete guide to using the return statement in JavaScript functions to return values, stop execution, and update HTML content."
---

## General

Di dalam JavaScript, sebuah fungsi dapat mengembalikan nilai kembali ke kode yang memanggilnya. Untuk mengirimkan nilai keluar dari sebuah fungsi, kita menggunakan pernyataan **`return`** (*return statement*).

## Attribute

Berikut adalah aturan dan perilaku utama pernyataan `return` pada fungsi JavaScript:

1. **The `return` Statement**
   Ketika eksekusi sebuah fungsi mencapai pernyataan `return`, fungsi tersebut akan **berhenti dijalankan**. Nilai yang ditulis setelah kata kunci `return` akan dikirim kembali ke pemanggilnya (*caller*).

2. **Returning a Calculated Value**
   Sebagian besar fungsi digunakan untuk mengembalikan hasil dari suatu perhitungan atau operasi (misalnya perkalian dua angka `return a * b;`).

3. **Using Return Values in Expressions**
   Nilai yang dikembalikan oleh fungsi dapat digunakan di mana pun sebuah nilai diharapkan. Artinya, Anda dapat memanggil fungsi langsung di dalam sebuah ekspresi (contoh: `let total = multiply(2, 3) * 10;`).

4. **Return Values (Berbagai Tipe Data)**
   Sebuah fungsi dapat mengembalikan tipe nilai apa pun, tidak terbatas pada angka saja—termasuk *string*, *boolean*, *array*, atau *object*.

5. **Return Statements Stop Execution**
   Kode apa pun yang ditulis setelah pernyataan `return` **TIDAK akan dieksekusi**.

6. **Functions Without `return`**
   Jika sebuah fungsi tidak mengembalikan nilai (tidak memiliki pernyataan `return`), maka nilai kembaliannya secara otomatis adalah **`undefined`**.

7. **Returning Values Early**
   Anda dapat menggunakan `return` untuk menghentikan jalannya fungsi lebih awal berdasarkan suatu kondisi tertentu (misalnya menggunakan `if`).

8. **Returning Values to HTML**
   Nilai yang dikembalikan oleh fungsi sering digunakan untuk memperbarui konten elemen HTML (contoh: menggunakan `document.getElementById("demo").innerHTML = toCelsius(77);`).

## Example

Berikut adalah 5 contoh kode JavaScript yang mendemonstrasikan penggunaan `return` pada fungsi beserta output-nya:

### code snipet 1

Mengembalikan nilai teks (`String`) dan hasil perhitungan:

```javascript
function sayHello() {
  return "Hello World";
}

function multiply(a, b) {
  return a * b;
}

let message = sayHello();
let result = multiply(4, 3);

console.log(message);
console.log(result);
```

**Output:**
```text
Hello World
12
```

### code snipet 2

Menggunakan nilai kembalian fungsi langsung di dalam ekspresi:

```javascript
function multiply(a, b) {
  return a * b;
}

let total = multiply(2, 3) * 10;
console.log(total);
```

**Output:**
```text
60
```

### code snipet 3

Pernyataan `return` menghentikan eksekusi kode setelahnya:

```javascript
function multiply(a, b) {
  return "Done";
  // Baris berikutnya tidak akan pernah dijalankan
  return a * b;
}

let result = multiply(4, 3);
console.log(result);
```

**Output:**
```text
Done
```

### code snipet 4

Fungsi tanpa `return` menghasilkan `undefined`:

```javascript
function multiply(a, b) {
  let x = a * b;
}

let result = multiply(4, 3);
console.log(result);
```

**Output:**
```text
undefined
```

### code snipet 5

Pengembalian nilai lebih awal (*early return*) berdasarkan kondisi:

```javascript
function checkAge(age) {
  if (age < 18) {
    return "Too young";
  }
  return "Access granted";
}

console.log(checkAge(15));
console.log(checkAge(20));
```

**Output:**
```text
Too young
Access granted
```

## Security and Privacy

Menggunakan *early return* untuk memvalidasi input (seperti pemeriksaan usia atau izin akses) membuat alur logika kode lebih jelas dan mudah diaudit. Hal ini juga mencegah kode sensitif di bagian bawah fungsi dijalankan apabila syarat keamanan tidak terpenuhi.

## Technical Summary

Pernyataan `return` memiliki dua peran utama dalam fungsi JavaScript: mengakhiri eksekusi fungsi seketika dan mengirimkan nilai hasil kembali ke pemanggilnya. Jika tidak ada pernyataan `return` yang dicapai atau ditulis, JavaScript secara default mengembalikan `undefined`. Nilai kembalian dapat langsung digunakan dalam ekspresi lanjutan maupun disisipkan ke DOM HTML melalui properti seperti `innerHTML`.

## Spesifications

| Skenario | Perilaku | Hasil / Efek |
| :--- | :--- | :--- |
| `return value;` | Mengirim nilai ke pemanggil | Eksekusi fungsi berhenti seketika |
| Kode setelah `return` | Tidak terjangkau (*unreachable*) | Tidak pernah dieksekusi |
| Tanpa `return` | Fungsi selesai tanpa mengembalikan nilai | Mengembalikan `undefined` |
| `if (...) return x;` | *Early return* | Keluar dari fungsi lebih awal jika kondisi terpenuhi |
| `fn() * 10` | Pemanggilan dalam ekspresi | Menggunakan nilai kembalian untuk operasi berikutnya |

## Compability

| Penggunaan `return` | JavaScript (Semua Versi Modern) |
| :--- | :--- |
| Mengembalikan angka/string/tipe lain | Didukung penuh |
| Menghentikan fungsi lebih awal (*early return*) | Didukung penuh |
| Default tanpa `return` | Mengembalikan `undefined` |
| Pembaruan elemen HTML (`innerHTML`) | Didukung penuh di seluruh *browser* |

## Reference

- W3Schools. (n.d.). *JavaScript Function Return*. Retrieved December 28, 2026, from https://www.w3schools.com/js/js_function_return.asp
