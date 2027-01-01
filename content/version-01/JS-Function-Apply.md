---
date: 2026-12-29T07:17:00+07:00
title: "JS Function apply"
group: "JS Advanced"
sorts: 246
terms: "programming"
owner: "Kayla Muthmainnah"
description: "Translation and documentation regarding the apply function in JavaScript"
---

## General

Metode `apply()` memungkinkan Anda menulis metode yang dapat digunakan pada objek yang berbeda. Perbedaan utama antara `call()` dan `apply()`:
- Metode `call()` menerima argumen secara terpisah (dipisahkan koma).
- Metode `apply()` menerima argumen dalam bentuk array.

## Attribute

| Metode | Format Argumen | Fungsi |
| --- | --- | --- |
| `call(thisArg, arg1, arg2)` | Terpisah | Untuk memanggil fungsi dengan nilai `this` tertentu |
| `apply(thisArg, [argsArray])` | Array | Untuk memanggil fungsi dengan nilai `this` tertentu dan array argumen |

## Example

### code snippet 1

Penggunaan dasar `apply()` tanpa argumen tambahan:

```javascript
const person = {
  fullName: function() {
    return this.firstName + " " + this.lastName;
  }
};
const person1 = { firstName: "Mary", lastName: "Doe" };
person.fullName.apply(person1); // "Mary Doe"
```

### code snippet 2

Penggunaan `apply()` dengan argumen dalam bentuk array:

```javascript
const person = {
  fullName: function(city, country) {
    return this.firstName + " " + this.lastName + "," + city + "," + country;
  }
};
const person1 = { firstName: "John", lastName: "Doe" };
person.fullName.apply(person1, ["Oslo", "Norway"]);
```

### code snippet 3

Perbandingan dengan `call()`:

```javascript
person.fullName.call(person1, "Oslo", "Norway");
```

### code snippet 4

Menemukan nilai maksimum di dalam array menggunakan `Math.max.apply()`:

```javascript
Math.max.apply(null, [1, 2, 3]); // Mengembalikan 3
```

### code snippet 5

Alternatif modern di ES6 dengan spread operator (`...`):

```javascript
Math.max(...[1, 2, 3]); // Mengembalikan 3
```

## Security and Privacy

JavaScript menjalankan `apply()` secara lokal di memori.

## Technical Summary

- Konteks `this`: Argumen pertama `apply()` selalu menjadi nilai `this` di dalam fungsi yang dipanggil.

## Spesifications

- Bahasa: JavaScript (`Function.prototype.apply`)

## Compability

| Teknologi / Browser | Status Kompatibilitas | Keterangan |
| --- | --- | --- |
| Semua browser | Kompatibel penuh | Didukung sejak ECMAScript 3 |

## Reference

W3Schools. (2026). JavaScript Function apply() Method. W3Schools. [https://www.w3schools.com/js/js_function_apply.asp](https://www.w3schools.com/js/js_function_apply.asp)
