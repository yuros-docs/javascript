---
date: 2026-12-29T21:00:00+07:00
title: JavaScript Set Logic
group: JS Sets
sorts: 154
terms: programing
owner: Salma Talitha Hidayat
description: Set logic methods on the Set object in JavaScript
---

## General

Set Logic adalah kumpulan metode untuk membandingkan atau menggabungkan dua himpunan (`Set`). Fitur ini merupakan bagian dari ECMAScript 2025.

| Metode | Fungsi |
|---|---|
| `union()` | Gabungan: elemen di salah satu atau kedua himpunan |
| `intersection()` | Irisan: elemen yang ada di kedua himpunan |
| `difference()` | Selisih: elemen di himpunan ini, tetapi tidak di argumen |
| `symmetricDifference()` | Elemen yang hanya ada di salah satu himpunan |
| `isSubsetOf()` | `true` jika semua elemen himpunan ini ada di argumen |
| `isSupersetOf()` | `true` jika semua elemen argumen ada di himpunan ini |
| `isDisjointFrom()` | `true` jika tidak ada elemen yang sama |

## Attribute

| Atribut | Keterangan |
|---|---|
| Objek | `Set` |
| Parameter | Himpunan lain sebagai pembanding |
| Hasil `union`, `intersection`, `difference`, `symmetricDifference` | `Set` baru |
| Hasil `isSubsetOf`, `isSupersetOf`, `isDisjointFrom` | `true` atau `false` |

## Example

### code snipet 1

```javascript
const A = new Set(['a','b','c']);
const B = new Set(['b','c','d']);

const C = A.union(B); // a, b, c, d
```

### code snipet 2

```javascript
const A = new Set(['a','b','c']);
const B = new Set(['b','c','d']);

const C = A.intersection(B); // b, c
```

### code snipet 3

```javascript
const A = new Set(['a','b','c']);
const B = new Set(['b','c','d']);

const C = A.difference(B); // a
```

### code snipet 4

```javascript
const A = new Set(['a','b','c']);
const B = new Set(['b','c','d']);

const C = A.symmetricDifference(B); // a, d
```

### code snipet 5

```javascript
const A = new Set(['a','b','c']);
const B = new Set(['b','c','d']);

console.log(A.isSubsetOf(B));     // false
console.log(A.isSupersetOf(B));   // false
console.log(A.isDisjointFrom(B)); // false
```

## Security and Privacy

Materi ini tidak berdampak langsung pada keamanan dan privasi.

## Technical Summary

Set Logic mempermudah operasi himpunan tanpa perulangan manual. Metode-metode ini tidak mengubah himpunan asal.

## Spesifications

- Standar: ECMAScript 2025
- Objek: `Set`

## Compability

| Peramban | Versi minimal |
|---|---|
| Chrome | 122 |
| Edge | 122 |
| Firefox | 127 |
| Safari | 17 |
| Opera | 108 |

## Reference

- W3Schools. (n.d.-a). *ECMAScript 2025*. https://www.w3schools.com/js/js_2025.asp
- W3Schools. (n.d.-b). *JavaScript set logic*. https://www.w3schools.com/js/js_set_logic.asp
