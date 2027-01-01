---
date: 2026-12-28T09:00:00+07:00
title: "JavaScript RegExp Character Classes"
group: "JavaScript"
sorts: 139
terms: "programing"
owner: Nayla Farah Nursetyowati 
description: "Penjelasan character class pada Regular Expression JavaScript beserta contoh kode dan output."
---

## General

**Character class** adalah sekumpulan karakter yang ditulis di dalam kurung siku `[]` pada Regular Expression (RegExp). Pola ini mencocokkan satu karakter apa pun yang termasuk dalam kumpulan tersebut.

```javascript
const pattern = /[0-9]/; // cocok dengan satu digit
```

## Attribute

| Class | Penjelasan | Contoh |
| --- | --- | --- |
| `[a]` | Cocok dengan karakter di dalam kurung | snipet 1 |
| `[^a]` | Cocok dengan semua karakter selain `a` | snipet 2 |
| `[abc]` | Cocok dengan salah satu dari `a`, `b`, `c` | snipet 3 |
| `[^abc]` | Cocok dengan karakter selain `a`, `b`, `c` | snipet 4 |
| `[a-z]` | Cocok dengan huruf dalam rentang a sampai z | snipet 5 |
| `[^a-z]` | Cocok dengan karakter di luar rentang a sampai z | snipet 6 |
| `[0-9]` | Cocok dengan angka dalam rentang 0 sampai 9 | snipet 7 |
| `[^0-9]` | Cocok dengan karakter di luar rentang 0 sampai 9 | snipet 8 |

## Example


###  code snipet 1

**[a] : satu karakter tertentu**

Mencocokkan karakter yang ditulis di dalam kurung siku. Flag `g` mencari semua kemunculan, bukan hanya yang pertama.

```javascript
const text = "banana";
const pattern = /[a]/g;

console.log(text.match(pattern));
```

Output:

```text
[ 'a', 'a', 'a' ]
```

###  code snipet 2

**[^a] : selain satu karakter**

Tanda `^` di awal kurung siku berarti negasi: semua karakter selain `a` akan cocok.

```javascript
const text = "banana";
const pattern = /[^a]/g;

console.log(text.match(pattern));
```

Output:

```text
[ 'b', 'n', 'n' ]
```

###  code snipet 3

**[abc] : salah satu dari kumpulan karakter**

Mencocokkan **satu** karakter yang merupakan `a`, `b`, atau `c`. Pola ini tidak mencari kata `abc` secara utuh.

```javascript
const text = "cabe merah";
const pattern = /[abc]/g;

console.log(text.match(pattern));
```

Output:

```text
[ 'c', 'a', 'b', 'a' ]
```

###  code snipet 4

**[^abc] : di luar kumpulan karakter**

Mencocokkan semua karakter selain `a`, `b`, dan `c`, termasuk spasi.

```javascript
const text = "cabe merah";
const pattern = /[^abc]/g;

console.log(text.match(pattern));
```

Output:

```text
[ 'e', ' ', 'm', 'e', 'r', 'h' ]
```

###  code snipet 5

**[a-z] : rentang huruf**

Tanda `-` membentuk rentang, di sini huruf kecil `a` sampai `z`.

```javascript
const text = "Halo 2026";
const pattern = /[a-z]/g;

console.log(text.match(pattern));
```

Output:

```text
[ 'a', 'l', 'o' ]
```

###  code snipet 6

**[^a-z] : di luar rentang huruf**

Mencocokkan semua yang bukan huruf kecil, yaitu huruf besar, angka, spasi, dan simbol.

```javascript
const text = "Halo 2026";
const pattern = /[^a-z]/g;

console.log(text.match(pattern));
```

Output:

```text
[ 'H', ' ', '2', '0', '2', '6' ]
```

###  code snipet 7

**[0-9] : rentang angka**

Mencocokkan digit `0` sampai `9`.

```javascript
const text = "Kode A12-B7";
const pattern = /[0-9]/g;

console.log(text.match(pattern));
```

Output:

```text
[ '1', '2', '7' ]
```

###  code snipet 8

**[^0-9] : bukan angka**

Mencocokkan semua karakter selain digit.

```javascript
const text = "Kode A12-B7";
const pattern = /[^0-9]/g;

console.log(text.match(pattern));
```

Output:

```text
[
  'K', 'o', 'd',
  'e', ' ', 'A',
  '-', 'B'
]
```

###  code snipet 9

**Contoh dari halaman: [HW] dan [A-Z]**

`[HW]` mencari `H` atau `W`, sedangkan `[A-Z]` mencari semua huruf kapital.

```javascript
console.log("Hello World!".match(/[HW]/g));
console.log("This is W3School".match(/[A-Z]/g));
```

Output:

```text
[ 'H', 'W' ]
[ 'T', 'W', 'S' ]
```

###  code snipet 10

**Contoh dari halaman: [1234] sama dengan [1-4]**

Menulis karakter satu per satu atau sebagai rentang memberi hasil yang sama. Begitu pula `[01234]` dengan `[0-4]`, dan `[abcde]` dengan `[a-e]`.

```javascript
const text = "123456789";

console.log(text.match(/[1234]/g));
console.log(text.match(/[1-4]/g));
```

Output:

```text
[ '1', '2', '3', '4' ]
[ '1', '2', '3', '4' ]
```

###  code snipet 11

**Method String**

Character class dapat dipakai pada method milik string.

```javascript
const text = "a1b2";

console.log(text.match(/[0-9]/g));
console.log([...text.matchAll(/[0-9]/g)].map(m => m.index));
console.log(text.replace(/[0-9]/g, "*"));
console.log(text.replaceAll(/[0-9]/g, "#"));
console.log(text.search(/[0-9]/));
console.log(text.split(/[0-9]/));
```

Output:

```text
[ '1', '2' ]
[ 1, 3 ]
a*b*
a#b#
1
[ 'a', 'b', '' ]
```

###  code snipet 12

**Method RegExp**

`exec()` mengembalikan detail hasil atau `null`, sedangkan `test()` mengembalikan `true` atau `false`.

```javascript
const pattern = /[0-9]/;
const result = pattern.exec("a1b2");

console.log(result[0], result.index);
console.log(pattern.exec("abc"));
console.log(pattern.test("a1b2"));
console.log(pattern.test("abc"));
```

Output:

```text
1 1
null
true
false
```

## Security and Privacy


**Validasi input.** Tanpa anchor `^` dan `$`, pola hanya memeriksa apakah ada bagian yang cocok.

```javascript
const unsafe = /[0-9]/;    // cukup ada satu angka
const safe = /^[0-9]+$/;   // seluruh input harus angka

console.log(unsafe.test("12abc"));
console.log(safe.test("12abc"));
console.log(safe.test("12345"));
```

Output:

```text
true
false
true
```

**Rentang yang terlalu luas.** `[A-z]` ikut mencocokkan beberapa simbol (`[ \ ] ^ _` dan backtick). Gunakan `[A-Za-z]`.

```javascript
console.log(/[A-z]/.test("_"));
console.log(/[A-Za-z]/.test("_"));
```

Output:

```text
true
false
```

**ReDoS.** Pola dengan pengulangan bersarang, misalnya `([a-z]+)+$`, dapat membuat proses sangat lambat pada input tertentu. Hindari pola seperti itu dan batasi panjang input.

**Privasi.** Jangan mencatat (log) data sensitif yang diperiksa dengan regex, seperti kata sandi atau nomor identitas. Validasi di sisi klien juga harus diulang di server.

## Technical Summary

- Satu character class mencocokkan satu karakter, kecuali diberi quantifier seperti `+` atau `{n}`.
- `^` berarti negasi hanya jika berada di posisi pertama di dalam `[]`.
- `-` membentuk rentang jika berada di antara dua karakter.
- Pencocokan bersifat case-sensitive, kecuali memakai flag `i`.
- Tanpa flag `g`, `match()` hanya mengembalikan hasil pertama.
- `match()` mengembalikan `null` jika tidak ada yang cocok.


## Spesifications


| Item | Keterangan |
| --- | --- |
| Bahasa | JavaScript |
| Standar | ECMAScript (ECMA-262), bagian RegExp |
| Sintaks | `/[...]/flags` atau `new RegExp("[...]", "flags")` |
| Fitur lanjutan | Flag `v` (ES2024) menambah operasi irisan dan pengurangan himpunan |
| Lingkungan uji | Node.js v22.24.0 |

## Compability


| Teknologi | Dukungan sintaks dasar `[...]` | Catatan |
| --- | --- | --- |
| Browser modern | Ya | Chrome, Edge, Firefox, Safari |
| Node.js | Ya | Memakai mesin regex yang sama dengan Chrome (V8) |
| Python (`re`) | Ya | Pola ditulis sebagai string, tanpa `/.../` |
| Java (`java.util.regex`) | Ya | Mendukung irisan dengan `&&` |
| PHP (PCRE) | Ya | Memakai pembatas pola seperti `/.../` |
| Go (`regexp`) | Ya | Berbasis RE2 |
| Rust (crate `regex`) | Ya | Bukan bagian dari pustaka standar |

## Reference

- Ecma International. (2026). *ECMAScript 2026 language specification* (ECMA-262, 17th ed.). https://262.ecma-international.org/
- Mozilla. (n.d.). *Character class: [...], [^...]*. MDN Web Docs. Retrieved December 28, 2026, from https://developer.mozilla.org/docs/Web/JavaScript/Reference/Regular_expressions/Character_class
- W3Schools. (n.d.). *JavaScript RegExp character classes*. Retrieved December 28, 2026, from https://www.w3schools.com/js/js_regexp_characters.asp
