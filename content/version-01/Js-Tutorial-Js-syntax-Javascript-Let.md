---
date: 2026-12-29T07:57:00+07:00
title: "JavaScript Let"
group: "JS Syntax"
sorts: 173
terms: "programing"
owner: Safarah Nadia Shifa
description: "A guide to declaring block-scoped variables in JavaScript using the let keyword, including Temporal Dead Zone behavior."
---

## General
Kata kunci `let` diperkenalkan di JavaScript melalui standar ES6 (ECMAScript 2015) untuk memperbaiki berbagai kejanggalan yang sering muncul saat memakai `var`. Dengan `let`, variabel hanya dikenali di dalam blok kode tempat ia dibuat (dibatasi kurung kurawal `{ ... }`), sehingga jauh lebih aman dari tabrakan nama variabel.

Selain itu, variabel yang dibuat dengan `let` tidak boleh dideklarasikan ulang di scope yang sama, dan wajib dideklarasikan terlebih dahulu sebelum baris kode yang memakainya dijalankan.

## Attribute
- **Block Scope**: Variabel hanya hidup di dalam `{ ... }` tempat deklarasinya.
- **Tidak bisa re-declare**: Mendeklarasikan ulang nama variabel yang sama di scope yang sama akan memicu `SyntaxError`.
- **Bisa di-assign ulang**: Nilainya tetap bisa diubah selama program berjalan (berbeda dengan `const`).
- **Temporal Dead Zone (TDZ)**: Meski di-*hoist* secara internal, variabel `let` tidak bisa diakses sebelum baris deklarasinya tereksekusi.

## Example

### code snipet 1
Contoh sederhana block scope pada `let`.
```javascript
{
  let x = 10;
  console.log("Di dalam blok:", x);
}
// console.log(x); // Error: x is not defined
```

### code snipet 2
Mendeklarasikan ulang variabel di scope berbeda tidak saling menimpa.
```javascript
let pesan = "Luar";
{
  let pesan = "Dalam";
  console.log(pesan); // Dalam
}
console.log(pesan); // Luar
```

### code snipet 3
Mengubah nilai variabel `let` (re-assignment).
```javascript
let skor = 50;
skor = 75;
console.log("Skor terbaru:", skor);
```

### code snipet 4
Menggunakan `let` di dalam perulangan `for`.
```javascript
for (let i = 0; i < 3; i++) {
  console.log("Iterasi ke-" + i);
}
```

### code snipet 5
Contoh `SyntaxError` akibat deklarasi ulang di scope yang sama.
```javascript
let nama = "Ayu";
// Baris di bawah akan memicu error:
// let nama = "Budi";
console.log(nama);
```

## Security and Privacy
Memakai `let` menggantikan `var` mengurangi risiko *scope leakage* atau penimpaan variabel global secara tidak sengaja (global namespace pollution), yang kerap menjadi sumber bug logika maupun celah keamanan pada aplikasi web berskala besar.

## Technical Summary
Berbeda dari `var` yang menempel ke objek global (`window` di browser), variabel `let` di level teratas tidak menjadi properti objek `window`. Di balik layar, mesin JavaScript menempatkan `let` dalam *Temporal Dead Zone* mulai dari awal blok hingga baris deklarasinya dieksekusi, sehingga akses prematur langsung ditolak dengan `ReferenceError`.

## Spesifications
- **Standar**: ECMAScript 2015 (ES6)
- **Lingkup**: Block scope (`{ ... }`)
- **Hoisting**: Terjadi, tetapi dibatasi oleh TDZ
- **Re-declaration**: Tidak diizinkan dalam scope yang sama

## Compability

| Browser / Runtime | Status Dukungan | Versi Minimal |
| --- | --- | --- |
| Chrome | Didukung penuh | Chrome 49+ |
| Firefox | Didukung penuh | Firefox 44+ |
| Edge | Didukung penuh | Edge 12+ |
| Safari | Didukung penuh | Safari 10+ |
| Node.js | Didukung penuh | Node 6+ |

## Reference
- MDN Web Docs. (n.d.). *let—JavaScript*. Retrieved December 28, 2026, from https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/let
- W3Schools. (n.d.). *JavaScript let*. Retrieved December 28, 2026, from https://www.w3schools.com/js/js_let.asp
