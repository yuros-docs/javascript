---
date: 2026-12-27T21:30:00+07:00
title: JavaScript While Loops
group: JS Loops
sorts: 93
terms: programing
owner: Salma Talitha Hidayat
description: While and do-while loops in JavaScript
---

## General

### Perulangan While

Perulangan `while` menjalankan blok kode selama kondisinya bernilai `true`.

```text
while (condition) {
  // code block to be executed
}
```

### Perulangan Do While

`do while` merupakan varian dari `while`. Blok kode dijalankan satu kali sebelum kondisi diperiksa, lalu diulang selama kondisinya `true`.

```text
do {
  // code block to be executed
}
while (condition);
```

### Membandingkan For dan While

`while` pada dasarnya sama dengan `for` tanpa *expression 1* dan *expression 3*.

## Attribute

| Atribut | Keterangan |
|---|---|
| `condition` | Syarat agar perulangan terus berjalan |
| `i++` | Menambah nilai variabel setiap putaran |
| `while` | Memeriksa kondisi sebelum menjalankan kode |
| `do while` | Menjalankan kode sebelum memeriksa kondisi |

## Example

### code snipet 1

Perulangan `while` selama `i` kurang dari 10.

```javascript
let i = 0;
let text = "";

while (i < 10) {
  text += "The number is " + i;
  i++;
}
```

### code snipet 2

Perulangan `do while`.

```javascript
let i = 0;
let text = "";

do {
  text += "The number is " + i;
  i++;
}
while (i < 10);
```

### code snipet 3

Mengumpulkan nama mobil dengan `for`.

```javascript
const cars = ["BMW", "Volvo", "Saab", "Ford"];
let i = 0;
let text = "";

for (;cars[i];) {
  text += cars[i];
  i++;
}
```

### code snipet 4

Mengumpulkan nama mobil dengan `while`.

```javascript
const cars = ["BMW", "Volvo", "Saab", "Ford"];
let i = 0;
let text = "";

while (cars[i]) {
  text += cars[i];
  i++;
}
```

### code snipet 5

`do while` tetap berjalan satu kali walaupun kondisinya `false`.

```javascript
let i = 10;

do {
  console.log("The number is " + i);
  i++;
}
while (i < 10);
```

## Security and Privacy

Materi ini tidak berdampak langsung pada privasi. Pastikan kondisi perulangan bisa bernilai `false`, karena perulangan tanpa akhir dapat membuat peramban macet.

## Technical Summary

`while` memeriksa kondisi di awal, sedangkan `do while` memeriksanya di akhir. Variabel dalam kondisi perlu diubah agar perulangan bisa berhenti.

## Spesifications

Materi ini tidak memiliki spesifikasi teknis khusus.

## Compability

| Teknologi | Kompatibilitas |
|---|---|
| Chrome, Edge, Firefox, Safari, Opera | Didukung |
| Node.js | Didukung |

## Reference

- W3Schools. (n.d.). *JavaScript while loops*. https://www.w3schools.com/js/js_loop_while.asp
