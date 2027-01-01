---
date: 2026-12-29T08:58:00+07:00
title: "The RegExp Object"
group: "javascript"
sorts: 1
terms: "programing"
owner: Rizziq Akbar
description: "Documentation for the JavaScript RegExp object covering test(), exec(), and RegExp.escape() for literal pattern matching and replacement."
---

## General
Objek `RegExp` di JavaScript menyediakan pola ekspresi reguler beserta properti dan metode bawaan untuk mencocokkan teks. Metode `test()` mengembalikan `true` atau `false`, `exec()` mengembalikan objek hasil pencocokan (atau `null` jika tidak cocok), dan `RegExp.escape()` meng-escape karakter meta seperti `+`, `*`, `?`, `^`, `$`, `(`, `)`, `[`, `]`, `{`, `}`, `|`, serta `\` agar diperlakukan secara harfiah.

## Attribute

| Atribut / Metode | Jenis | Deskripsi |
| :--- | :--- | :--- |
| `RegExp` | Object / Constructor | Membuat atau merepresentasikan pola ekspresi reguler. |
| `test(str)` | Method | Mencari pola pada `str` dan mengembalikan `true` atau `false`. |
| `exec(str)` | Method | Mencari pola pada `str` dan mengembalikan objek hasil atau `null`. |
| `RegExp.escape(str)` | Static method | Meng-escape karakter sintaks regex agar cocok secara literal. |
| `new RegExp(pattern)` | Constructor | Membangun instans `RegExp` dari string pola. |

## Example

### 1. Pencocokan Boolean dengan `test()`
Memeriksa keberadaan karakter `"e"` menggunakan variabel pola.

```javascript
const pattern = /e/;
const hasMatch = pattern.test("The best things in life are free!");
console.log(hasMatch); // true
```

### 2. Pemanggilan Singkat `test()`
Menjalankan pengujian langsung tanpa menyimpan literal regex ke variabel.

```javascript
const result = /e/.test("The best things in life are free!");
console.log(result); // true
```

### 3. Mengambil Detail Pencocokan dengan `exec()`
Mengembalikan objek pencocokan atau `null` jika tidak ditemukan.

```javascript
const match = /e/.exec("The best things in life are free!");
console.log(match ? match[0] : null); // e
```

### 4. Escaping Teks Literal dengan `RegExp.escape()`
Mengganti substring `"[*]"` secara aman di dalam `String.prototype.replace()`.

```javascript
const safe = RegExp.escape("[*]");
const regex = new RegExp(safe);
const oldText = "[*] is a web school.";
const newText = oldText.replace(regex, "W3Schools");
console.log(newText); // W3Schools is a web school.
```

### 5. Penanganan Kasus Tidak Cocok pada `exec()`
Memastikan alur aman saat pola tidak ditemukan pada string target.

```javascript
const input = "JavaScript";
const match = /xyz/.exec(input);
if (match === null) {
  console.log("Pola tidak ditemukan");
}
```

## Security and Privacy
Gunakan `RegExp.escape()` saat menyusun `new RegExp()` dari input pengguna agar karakter khusus tidak mengubah makna pola atau memicu perilaku pencocokan tak terduga, serta hindari pola kompleks yang rentan *catastrophic backtracking* (ReDoS).

## Technical Summary
`test()` melakukan evaluasi pencocokan cepat berbasis *boolean*, `exec()` mengembalikan array hasil beserta indeks dan grup, dan `RegExp.escape()` menormalkan metakarakter regex sebelum kompilasi pola dinamis.

## Spesifications
ECMAScript RegExp Objects (`RegExp.prototype.test`, `RegExp.prototype.exec`, `RegExp.escape`).

## Compability

| Teknologi / Target | Status Kompatibilitas | Catatan |
| :--- | :--- | :--- |
| Chrome / Edge / Firefox / Safari | Didukung penuh (inti) | `test()` dan `exec()` standar; `RegExp.escape()` pada versi modern. |
| Node.js / Deno | Didukung penuh (inti) | Tersedia pada runtime ECMAScript modern. |
| Peramban / Runtime Lama | Parsial | Perlu *polyfill* atau *fallback* untuk `RegExp.escape()`. |

## Reference
- W3Schools. (n.d.). *JavaScript RegExp Reference*. Retrieved December 29, 2026, from https://www.w3schools.com/jsref/jsref_obj_regexp.asp
- MDN Web Docs. (n.d.). *RegExp*. Retrieved December 29, 2026, from https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/RegExp
