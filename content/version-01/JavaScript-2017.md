---
date: 2026-12-27T22:38:00+07:00
title: "JavaScript 2017 (ECMAScript 2017)"
group: "JavaScript"
sorts: 183
terms: "programing"
owner: Aisha Kamila
description: "Comprehensive documentation on the new features in JavaScript 2017 (ES2017), including string padding, `Object.entries()`, `Object.values()`, `async/await`, trailing commas, and `Object.getOwnPropertyDescriptors()`."
---

## General
**JavaScript 2017** (juga dikenal sebagai **ECMAScript 2017** atau **ES8**) adalah pembaruan standar bahasa pemrograman JavaScript yang membawa sejumlah fitur penting untuk mempermudah manipulasi *string*, pengelolaan objek, serta penanganan operasi asinkron (*asynchronous*). Fitur-fitur utamanya telah didukung penuh oleh seluruh browser modern sejak **September 2017**[cite: 17].

## Attribute
Berikut adalah fitur-fitur baru yang diperkenalkan pada JavaScript 2017:
- **`String.padStart()`**: Menambahkan karakter pengisi (*padding*) di bagian awal sebuah *string* hingga mencapai panjang tertentu.
- **`String.padEnd()`**: Menambahkan karakter pengisi (*padding*) di bagian akhir sebuah *string* hingga mencapai panjang tertentu.
- **`Object.entries()`**: Mengembalikan *array* berisi pasangan *key/value* dari sebuah objek, sehingga memudahkan iterasi menggunakan perulangan serta konversi objek ke `Map`.
- **`Object.values()`**: Mengembalikan *array* satu dimensi berisi seluruh nilai (*values*) dari sebuah objek.
- **`async` dan `await`**: Menyederhanakan penulisan dan penanganan *Promise* pada operasi asinkron agar lebih mudah dibaca seperti kode sinkron.
- **Trailing Commas**: Mengizinkan tanda koma di akhir daftar nilai yang dipisahkan koma (*comma-separated list*), baik pada literal *array*, objek, pemanggilan fungsi, parameter, impor, maupun ekspor.
- **`Object.getOwnPropertyDescriptors()`**: Mengembalikan objek yang berisi seluruh *property descriptor* milik sendiri dari sebuah objek (sering digunakan untuk kloning objek sambil mempertahankan *getter*, *setter*, dan atribut properti lainnya):
  - `value`: Nilai dari properti.
  - `writable`: `true` jika nilai properti dapat diubah.
  - `enumerable`: `true` jika properti akan muncul dalam perulangan (`for...in`, `Object.keys()`).
  - `configurable`: `true` jika *descriptor* properti dapat diubah atau dihapus.
  - `get`: Fungsi untuk mengambil nilai properti (*accessor properties*).
  - `set`: Fungsi untuk menetapkan nilai properti (*accessor properties*)[cite: 17].

## Example

### code snipet 1
**`String.padStart()` untuk Format Nomor Antrean**
```javascript
let queueNumber = "7";
let formatted = queueNumber.padStart(3, "0");

console.log(formatted); // Output: "007"
```

### code snipet 2
**`String.padEnd()` untuk Perataan Teks Label**
```javascript
let label = "ID";
let aligned = label.padEnd(6, ".");

console.log(aligned); // Output: "ID...."
```

### code snipet 3
**`Object.entries()` untuk Mengonversi Objek ke Array Pasangan Key/Value**
```javascript
const product = {
  sku: "BRG-101",
  name: "Mouse Wireless",
  stock: 25
};

let entries = Object.entries(product);
console.log(entries);
// Output: [["sku", "BRG-101"], ["name", "Mouse Wireless"], ["stock", 25]]
```

### code snipet 4
**Iterasi Objek dengan `for...of` dan `Object.entries()`**
```javascript
const scores = { Andi: 88, Budi: 92, Citra: 79 };
let report = "";

for (let [student, score] of Object.entries(scores)) {
  report += `${student}: ${score}\n`;
}

console.log(report);
```

### code snipet 5
**Mengonversi Objek ke `Map` Menggunakan `Object.entries()`**
```javascript
const stock = { Beras: 50, Gula: 30, Minyak: 20 };
const stockMap = new Map(Object.entries(stock));

console.log(stockMap.get("Gula")); // Output: 30
```

### code snipet 6
**`Object.values()` untuk Mengambil Seluruh Nilai Objek**
```javascript
const expenses = { makan: 150000, transport: 50000, internet: 200000 };
let values = Object.values(expenses);

console.log(values); // Output: [150000, 50000, 200000]
```

### code snipet 7
**Fungsi Asinkron dengan `async` dan `await`**
```javascript
async function fetchStatus() {
  let task = new Promise(function(resolve) {
    setTimeout(function() {
      resolve("Sinkronisasi data selesai!");
    }, 2000);
  });

  let result = await task;
  console.log(result);
}

fetchStatus();
```

### code snipet 8
**Penggunaan Trailing Commas pada Array, Objek, dan Parameter Fungsi**
```javascript
function createUser(name, role,) {
  return {
    name: name,
    role: role,
  };
}

const tags = [
  "javascript",
  "es2017",
  "tutorial",
];

console.log(createUser("Siti", "Editor"), tags);
```

### code snipet 9
**Kloning Objek Utuh Menggunakan `Object.getOwnPropertyDescriptors()`**
```javascript
const account = {
  firstName: "Rama",
  lastName: "Putra",
  get fullName() {
    return `${this.firstName}${this.lastName}`;
  }
};

const clonedAccount = Object.defineProperties(
  {},
  Object.getOwnPropertyDescriptors(account)
);

console.log(clonedAccount.fullName); // Output: "Rama Putra"
```

## Security and Privacy
- **Kloning Properti yang Aman**: Menggunakan `Object.getOwnPropertyDescriptors()` bersama `Object.defineProperties()` memungkinkan penyalinan objek secara akurat termasuk atribut `writable`, `enumerable`, dan `configurable`, sehingga aturan pembatasan akses properti tetap terjaga[cite: 17].
- **Penanganan Error pada `async/await`**: Pastikan setiap pemanggilan `await` terhadap *Promise* dibungkus dengan blok `try...catch` agar kegagalan jaringan atau penolakan *Promise* tidak membocorkan informasi teknis internal ke pengguna.
- **Privasi Data pada Iterasi Objek**: Saat mengekstrak isi objek menggunakan `Object.entries()` atau `Object.values()`, pastikan properti yang bersifat sensitif (seperti *password* atau *token*) tidak ikut ditampilkan ke layar atau log.

## Technical Summary
ECMAScript 2017 memperkaya pustaka standar JavaScript tanpa mengubah sintaks dasar secara drastis. Metode `padStart()` dan `padEnd()` bekerja langsung pada prototipe `String` untuk manipulasi tata letak karakter. Pada objek, `Object.entries()` dan `Object.values()` hanya mengambil properti yang bersifat *enumerable* milik objek itu sendiri (*own properties*), sedangkan `Object.getOwnPropertyDescriptors()` mengambil seluruh *descriptor* termasuk properti *non-enumerable* serta fungsi *getter/setter* sehingga sangat cocok untuk kloning objek yang lebih presisi dibanding metode penyalinan biasa. Sementara itu, `async` dan `await` dibangun di atas mekanisme *Promise* untuk membuat alur eksekusi asinkron lebih bersih tanpa *callback chaining* berlebihan[cite: 17].

## Spesifications
- **Bahasa Pemrograman**: JavaScript (ECMAScript 2017 / ES8)
- **Tahun Dukungan Penuh Browser**: September 2017
- **Fitur Utama**: `String.padStart()`, `String.padEnd()`, `Object.entries()`, `Object.values()`, `async`/`await`, Trailing Commas, `Object.getOwnPropertyDescriptors()`
- **Atribut Property Descriptor**: `value`, `writable`, `enumerable`, `configurable`, `get`, `set`[cite: 17]

## Compability

| Browser / Platform | Versi Minimal | Tanggal Dukungan | Keterangan |
| :--- | :--- | :--- | :--- |
| **Google Chrome** | 58 | April 2017 | Mendukung penuh fitur JavaScript 2017[cite: 17]. |
| **Microsoft Edge** | 15 | April 2017 | Mendukung penuh fitur JavaScript 2017[cite: 17]. |
| **Mozilla Firefox** | 52 | Maret 2017 | Mendukung penuh fitur JavaScript 2017[cite: 17]. |
| **Apple Safari** | 11 | September 2017 | Mendukung penuh fitur JavaScript 2017[cite: 17]. |
| **Opera** | 45 | Mei 2017 | Mendukung penuh fitur JavaScript 2017[cite: 17]. |

## Reference
- Ecma International. (2017). *ECMAScript 2017 Language Specification (ECMA-262, 8th Edition)*. https://262.ecma-international.org/8.0/
- W3Schools. (n.d.). *JavaScript 2017*. W3Schools Online Web Tutorials. https://www.w3schools.com/js/js_2017.asp
