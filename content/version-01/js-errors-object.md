---
date: 2026-12-29T08:59:00+07:00
title: "The Error Object"
group: "javascript"
sorts: 1
terms: "programing"
owner: Rizziq Akbar
description: "Documentation for the built-in JavaScript Error object, standard properties and methods, built-in error names, and non-standard or deprecated members."
---

## General
JavaScript memiliki objek `Error` bawaan untuk menyediakan informasi diagnostik saat kesalahan terjadi, termasuk melalui konstruktor `new Error()`, properti `name`, `message`, dan `cause`, serta metode statis `Error.isError(x)`. Selain nama *error* bawaan (`Error`, `AggregateError`, `EvalError` yang *deprecated*, `RangeError`, `ReferenceError`, `SyntaxError`, `TypeError`, dan `URIError`), terdapat anggota non-standar atau usang yang sebaiknya dihindari karena tidak konsisten lintas peramban, kecuali `stack` yang didukung luas pada peramban utama.

## Attribute

| Nama / Anggota | Kategori | Deskripsi |
| :--- | :--- | :--- |
| `new Error()` | Constructor | Membuat objek `Error` baru. |
| `name` | Property | Mengatur atau mengembalikan nama *error*. |
| `message` | Property | Mengatur atau mengembalikan pesan *error*. |
| `cause` | Property | Mengatur atau mengembalikan penyebab *error*. |
| `Error.isError(x)` | Static method | Mengembalikan `true` jika `x` merupakan objek `Error`. |
| `Error` | Error name | Kesalahan umum (*generic error*). |
| `AggregateError` | Error name | Beberapa *error* terjadi sekaligus. |
| `EvalError` | Error name | *Deprecated* — gunakan `SyntaxError`. |
| `RangeError` | Error name | Angka di luar rentang yang diizinkan. |
| `ReferenceError` | Error name | Referensi yang tidak sah. |
| `SyntaxError` | Error name | Kesalahan sintaks. |
| `TypeError` | Error name | Kesalahan tipe data. |
| `URIError` | Error name | Kesalahan pada `encodeURI()`. |
| `stack` | Non-standard property | Jejak tumpukan panggilan (didukung di semua peramban utama). |

## Example

### 1. Membuat dan Menangkap Objek `Error`
Menginstansiasi `Error` lalu membaca `name` dan `message`.

```javascript
try {
  throw new Error("Terjadi kesalahan saat eksekusi");
} catch (err) {
  console.log(err.name);    // Error
  console.log(err.message); // Terjadi kesalahan saat eksekusi
}
```

### 2. Menyertakan Penyebab dengan `cause`
Menyimpan *error* asal saat melempar ulang kesalahan.

```javascript
function parseConfig(raw) {
  try {
    return JSON.parse(raw);
  } catch (cause) {
    throw new Error("Konfigurasi tidak valid", { cause });
  }
}

try {
  parseConfig("{bad");
} catch (err) {
  console.log(err.message);    // Konfigurasi tidak valid
  console.log(err.cause.name); // SyntaxError
}
```

### 3. Validasi Instans dengan `Error.isError()`
Memastikan nilai merupakan objek `Error` sebelum diproses.

```javascript
const err = new TypeError("Tipe data tidak sesuai");
console.log(Error.isError(err));               // true
console.log(Error.isError({ name: "Error" })); // false
```

### 4. Contoh `RangeError` dan `URIError`
Menangkap kesalahan rentang dan pengkodean URI.

```javascript
try {
  new Array(-1);
} catch (err) {
  console.log(err.name); // RangeError
}

try {
  encodeURI("\uD800");
} catch (err) {
  console.log(err.name); // URIError
}
```

### 5. Menggabungkan Kegagalan dengan `AggregateError`
Membungkus beberapa *error* menjadi satu pengecualian.

```javascript
const failures = [
  new Error("Endpoint A gagal"),
  new Error("Endpoint B gagal")
];

try {
  throw new AggregateError(failures, "Semua endpoint gagal");
} catch (err) {
  console.log(err.name);          // AggregateError
  console.log(err.errors.length); // 2
}
```

## Security and Privacy
Hindari mengirim `err.stack`, jalur berkas internal, atau pesan *error* mentah ke respons klien karena dapat membocorkan struktur sistem. Catat detail diagnostik hanya pada log internal yang aman.

## Technical Summary
`Error` menstandarkan metadata kegagalan (`name`, `message`, `cause`), `Error.isError()` memeriksa keanggotaan *error*, dan tipe turunan membedakan kategori *runtime* seperti `AggregateError`, `RangeError`, `ReferenceError`, `SyntaxError`, `TypeError`, dan `URIError`.

## Spesifications
ECMAScript Error Objects (`Error`, `Error.isError`, `AggregateError`, `EvalError`, `RangeError`, `ReferenceError`, `SyntaxError`, `TypeError`, `URIError`).

## Compability

| Teknologi / Target | Status Kompatibilitas | Catatan |
| :--- | :--- | :--- |
| Chrome / Edge | Didukung penuh (standar) | `stack` didukung; properti spesifik Firefox/Microsoft tidak berlaku. |
| Firefox | Didukung penuh (standar) | Memiliki anggota non-standar khusus (`columnNumber`, `fileName`, `lineNumber`, `displayName`, `internalError()`). |
| Safari / Runtime Lama | Parsial | Anggota *deprecated* (`arguments`, `caller`, `evalError()`) dan `toSource()` tidak dijamin. |

## Reference
- W3Schools. (n.d.). *JavaScript Error Reference*. Retrieved December 29, 2026, from https://www.w3schools.com/jsref/jsref_obj_error.asp
- MDN Web Docs. (n.d.). *Error*. Retrieved December 29, 2026, from https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Error
