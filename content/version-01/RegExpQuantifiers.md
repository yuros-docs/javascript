---
date: 2026-12-28T09:00:00+07:00
title: "JavaScript RegExp Quantifiers"
group: "JavaScript"
sorts: 146
terms: "programing"
owner: Nayla Farah Nursetyowati 
description: "Penjelasan quantifier pada Regular Expression JavaScript beserta contoh kode dan output."
---

## General

**Quantifier** pada Regular Expression menentukan berapa kali karakter, grup, atau character class sebelumnya harus muncul. Dengan quantifier, pola menjadi lebih fleksibel.

```javascript
const pattern = /0+/; // minimal satu angka nol
```

## Attribute

| Quantifier | Penjelasan | Contoh |
| --- | --- | --- |
| `x+` | `x` muncul minimal satu kali | snipet 1 |
| `x*` | `x` muncul nol kali atau lebih | snipet 2 |
| `x?` | `x` muncul nol atau satu kali | snipet 3 |
| `x{n}` | `x` muncul sebanyak n kali | snipet 4 |
| `x{n,m}` | `x` muncul n sampai m kali | snipet 5 |
| `x{n,}` | `x` muncul n kali atau lebih | snipet 6 |

## Example

###  code snipet 1

**x+ : minimal satu**

`o+` mencari satu huruf `o` atau lebih yang berurutan.

```javascript
const text = "Hellooo World! Hello W3Schools!";
const pattern = /o+/g;

console.log(text.match(pattern));
```

Output:

```text
[ 'ooo', 'o', 'o', 'oo' ]
```

###  code snipet 2

**x* : nol atau lebih**

`lo*` mencari huruf `l` yang boleh diikuti berapa pun `o`, termasuk tidak sama sekali.

```javascript
const text = "Hellooo World! Hello W3Schools!";
const pattern = /lo*/g;

console.log(text.match(pattern));
```

Output:

```text
[ 'l', 'looo', 'l', 'l', 'lo', 'l' ]
```

###  code snipet 3

**x? : nol atau satu**

`10?` mencari `1` yang boleh diikuti paling banyak satu `0`.

```javascript
const text = "1, 100 or 1000?";
const pattern = /10?/g;

console.log(text.match(pattern));
```

Output:

```text
[ '1', '10', '10' ]
```

###  code snipet 4

**x{n} : tepat n kali**

`\d{4}` mengambil tepat empat digit. Pada `10000`, empat digit pertamanya tetap cocok.

```javascript
const text = "100, 1000 or 10000?";
const pattern = /\d{4}/g;

console.log(text.match(pattern));
```

Output:

```text
[ '1000', '1000' ]
```

###  code snipet 5

**x{n,m} : antara n sampai m kali**

`\d{3,4}` mengambil tiga sampai empat digit dan mengutamakan yang terpanjang.

```javascript
const text = "100, 1000 or 10000?";
const pattern = /\d{3,4}/g;

console.log(text.match(pattern));
```

Output:

```text
[ '100', '1000', '1000' ]
```

###  code snipet 6

**x{n,} : minimal n kali**

`\d{3,}` mengambil tiga digit atau lebih tanpa batas atas.

```javascript
const text = "100, 1000 or 10000?";
const pattern = /\d{3,}/g;

console.log(text.match(pattern));
```

Output:

```text
[ '100', '1000', '10000' ]
```

###  code snipet 7

**Method String**

Quantifier dapat dipakai pada method milik string.

```javascript
const text = "a1b22c333";

console.log(text.match(/\d+/g));
console.log([...text.matchAll(/\d+/g)].map(m => m.index));
console.log(text.replace(/\d+/g, "#"));
console.log(text.replaceAll(/\d{2,}/g, "*"));
console.log(text.search(/\d{2}/));
console.log(text.split(/\d+/));
```

Output:

```text
[ '1', '22', '333' ]
[ 1, 3, 6 ]
a#b#c#
a1b*c*
3
[ 'a', 'b', 'c', '' ]
```

###  code snipet 8

**Method RegExp**

`exec()` mengembalikan detail hasil atau `null`, sedangkan `test()` mengembalikan `true` atau `false`.

```javascript
const pattern = /\d{3}/;
const result = pattern.exec("kode 123");

console.log(result[0], result.index);
console.log(pattern.exec("kode 12"));
console.log(pattern.test("kode 123"));
console.log(pattern.test("kode 12"));
```

Output:

```text
123 5
null
true
false
```

## Security and Privacy

**Validasi input.** Tanpa anchor `^` dan `$`, `\d{4}` juga meloloskan input yang lebih dari empat digit.

```javascript
const longgar = /\d{4}/;
const ketat = /^\d{4}$/;

console.log(longgar.test("12345"));
console.log(ketat.test("12345"));
console.log(ketat.test("1234"));
```

Output:

```text
true
false
true
```

**ReDoS.** Quantifier bersarang seperti `(a+)+$` dapat menyebabkan backtracking yang sangat lama pada input tertentu. Hindari pola seperti itu dan batasi panjang input.

**Privasi.** Jangan mencatat (log) data sensitif yang diperiksa dengan regex. Validasi di sisi klien harus diulang di server.

## Technical Summary

- Quantifier berlaku pada satu unit tepat sebelumnya. `ab+` berarti `a` diikuti satu atau lebih `b`, sedangkan `(ab)+` mengulang grup `ab`.
- Secara default quantifier bersifat *greedy* (mengambil sebanyak mungkin). Tambahkan `?` agar menjadi *lazy*.
- Jangan menulis spasi di dalam kurung kurawal, misalnya gunakan `{3,4}`.

```javascript
const text = "<b>A</b>";

console.log(text.match(/<.+>/g));
console.log(text.match(/<.+?>/g));
```

Output:

```text
[ '<b>A</b>' ]
[ '<b>', '</b>' ]
```

## Spesifications

| Item | Keterangan |
| --- | --- |
| Bahasa | JavaScript |
| Standar | ECMAScript (ECMA-262), bagian RegExp |
| Sintaks | `+`, `*`, `?`, `{n}`, `{n,m}`, `{n,}` |
| Lingkungan uji | Node.js v22.24.0 |

## Compability

| Teknologi | `+ * ?` | `{n,m}` | Catatan |
| --- | --- | --- | --- |
| Browser modern | Ya | Ya | Chrome, Edge, Firefox, Safari |
| Node.js | Ya | Ya | Memakai mesin V8 |
| Python (`re`) | Ya | Ya | Pola ditulis sebagai string |
| Java | Ya | Ya | Juga punya quantifier *possessive* |
| PHP (PCRE) | Ya | Ya | Juga punya quantifier *possessive* |
| Go (`regexp`) | Ya | Ya | Berbasis RE2, jumlah pengulangan dibatasi |
| Rust (crate `regex`) | Ya | Ya | Bukan pustaka standar |

## Reference

- Ecma International. (2026). *ECMAScript 2026 language specification* (ECMA-262, 17th ed.). https://262.ecma-international.org/
- Mozilla. (n.d.). *Quantifier: *, +, ?, {n}, {n,}, {n,m}*. MDN Web Docs. Retrieved December 28, 2026, from https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Regular_expressions/Quantifier
- W3Schools. (n.d.). *JavaScript RegExp quantifiers*. Retrieved December 28, 2026, from https://www.w3schools.com/js/js_regexp_quantifiers.asp
