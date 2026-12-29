---
date: 2026-12-29 09:33:00 +0700
title: JavaScript RegExp
group: JS RegExp
sorts: 137
terms: programing
owner: Salma Talitha Hidayat
description: Searching and replacing text using regular expressions in JavaScript
---

## General

### Apa itu RegExp?

*Regular expression* (ekspresi reguler) adalah pola karakter yang digunakan untuk mencari atau mengganti teks.

### Sintaks

```text
/pattern/modifier
```

Pada `/w3schools/i`, `w3schools` adalah pola yang dicari, sedangkan `i` adalah modifier agar huruf besar dan kecil tidak dibedakan.

### Menggunakan Metode String

Ekspresi reguler sering dipakai bersama `match()`, `replace()`, dan `search()`.

### Alternasi (OR)

Alternasi ditandai dengan garis vertikal `|`. Pola ini mencocokkan salah satu dari beberapa pilihan, misalnya `red|green|blue`.

## Attribute

| Atribut | Keterangan |
|---|---|
| `match()` | Mengembalikan teks yang cocok |
| `replace()` | Mengganti teks yang cocok |
| `search()` | Mengembalikan posisi kecocokan pertama |
| `i` | Tidak membedakan huruf besar dan kecil |
| `g` | Mencari semua kecocokan |
| `\|` | Memilih salah satu pola (OR) |

## Example

### code snipet 1

Pencarian tanpa membedakan huruf besar dan kecil.

```javascript
let text = "Visit W3Schools";
let n = text.search(/w3schools/i); // 6
```

### code snipet 2

Menggunakan `match()`.

```javascript
let text = "Visit W3Schools";
let n = text.match(/W3Schools/); // cocok: "W3Schools"
```

### code snipet 3

Menggunakan `replace()`.

```javascript
let text = "Visit Microsoft!";
let result = text.replace(/Microsoft/i, "W3Schools"); // "Visit W3Schools!"
```

### code snipet 4

Menggunakan `search()`.

```javascript
let text = "Visit W3Schools";
let n = text.search(/W3Schools/); // 6
```

### code snipet 5

Alternasi dengan pencarian global.

```javascript
let text = "Black, white, red, green, blue, yellow.";
let result = text.match(/red|green|blue/g); // ["red", "green", "blue"]
```

## Security and Privacy

Pola RegExp yang terlalu rumit bisa sangat lambat pada teks tertentu (ReDoS). Berhati-hatilah jika teks atau pola berasal dari input pengguna.

## Technical Summary

RegExp dipakai untuk mencocokkan pola teks. `match()`, `replace()`, dan `search()` dapat menerima RegExp, dan modifier mengatur cara pencariannya.

## Spesifications

- Standar: ECMAScript 1 (JavaScript 1997)
- Format: `/pattern/modifier`

## Compability

| Teknologi | Kompatibilitas |
|---|---|
| Chrome, Edge, Firefox, Safari, Opera | Didukung |
| Node.js | Didukung |

## Reference

- W3Schools. (n.d.). *JavaScript RegExp*. https://www.w3schools.com/js/js_regexp.asp
