---
date: 2026-12-29T02:37:00+07:00
title: "JavaScript \"use strict\""
group: "JavaScript"
sorts: 151
terms: "programing"
owner: Pajrian Dzaky Ramadhan
description: "Penjelasan mengenai direktif "use strict" pada ECMAScript 5 untuk menerapkan mode ketat (strict mode), sintaksis yang dibatasi, perilaku eval(), serta nilai `this` di dalam fungsi."
---

## General
`"use strict"` diperkenalkan di ECMAScript 5 untuk menjalankan kode dalam *strict mode* (mode ketat). Ini bukan pernyataan (statement), melainkan ekspresi teks biasa sehingga diabaikan JavaScript versi lama.

**Cara mengaktifkan:** tulis `"use strict";` di awal.
- Di awal skrip: berlaku untuk seluruh kode, termasuk isi fungsi.
- Di awal fungsi: hanya berlaku di dalam fungsi itu.

**Mengapa sintaksnya begitu:** agar cocok dengan versi lama. Menulis angka atau teks begitu saja (seperti `4 + 5;` atau `"John Doe";`) tidak berefek apa pun, jadi hanya mesin baru yang memahami artinya.

**Mengapa dipakai:** membantu menulis JavaScript yang lebih aman dengan mengubah sintaks buruk menjadi error nyata. Di mode biasa, salah ketik nama variabel diam-diam membuat variabel global, dan mengisi properti yang tidak bisa ditulis tidak memberi pesan apa pun. Di mode ketat keduanya menjadi error. Hal yang sama berlaku untuk pengisian properti yang hanya punya getter, serta properti, variabel, atau objek yang tidak ada.

**Yang dilarang:**
| Larangan | Contoh |
|---|---|
| Variabel tanpa deklarasi | `x = 3.14;` |
| Objek tanpa deklarasi | `x = {p1:10, p2:20};` |
| Menghapus variabel/objek | `delete x;` |
| Menghapus fungsi | `delete namaFungsi;` |
| Nama parameter ganda | `function f(a, a) {}` |
| Angka oktal | `let x = 010;` |
| Escape oktal | `"\010"` |
| Menulis properti read-only | `writable: false` |
| Menulis properti yang hanya getter | `get x() {}` |
| Menghapus properti yang tidak boleh dihapus | `delete Object.prototype;` |
| `eval` sebagai nama variabel | `let eval = 1;` |
| `arguments` sebagai nama variabel | `let arguments = 1;` |
| Pernyataan `with` | `with (Math) {}` |

**`eval()`:** demi keamanan, `eval()` tidak boleh membuat variabel di scope pemanggilnya, baik lewat pengisian langsung, `var`, maupun `let`. Memanggil variabel itu di luar `eval` akan error.

**`this` pada fungsi:** `this` merujuk ke objek pemanggil. Jika tidak ada objeknya, di mode ketat nilainya `undefined`, sedangkan di mode biasa merujuk ke objek global (`window`).

**Perhatian:** direktif ini hanya dikenali jika ditulis di awal skrip atau fungsi.

## Attributes
Informasi tambahan (di luar halaman sumber): isi ES Module dan badan `class` otomatis berjalan dalam strict mode.

## Example
**1. Berlaku untuk seluruh skrip**
```javascript
"use strict";
judul = "Arsip"; // Error: belum dideklarasikan
```
**2. Berlaku di dalam fungsi saja**
```javascript
a = 1; // tidak error
function cek() {
  "use strict";
  b = 2; // Error
}
cek();
```
**3. Properti read-only**
```javascript
"use strict";
const buku = {};
Object.defineProperty(buku, "kode", { value: 7, writable: false });
buku.kode = 9; // Error
```
**4. Nilai this**
```javascript
"use strict";
function siapa() {
  console.log(this); // undefined
}
siapa();
```
**5. Variabel dari eval**
```javascript
"use strict";
eval("var n = 5");
console.log(n); // Error: n tidak dikenal
```

## Security dan Privacy
Berdampak positif pada keamanan: mencegah variabel global tak sengaja, membatasi `eval()`, dan memunculkan kesalahan yang tadinya tersembunyi. Namun ini bukan pengganti validasi input atau perlindungan data.

## Technical Summary
Direktif di awal skrip atau fungsi yang memperketat aturan dan mengubah kegagalan diam-diam menjadi error.

## Specification
ECMAScript 5 (ES5) ke atas.

## Compatibility
Didukung browser modern dan Node.js. Mesin lama mengabaikannya tanpa error pada direktifnya, sehingga perilaku kode bisa berbeda.

## Referensi
W3Schools, *JavaScript Use Strict*: https://www.w3schools.com/js/js_strict.asp
