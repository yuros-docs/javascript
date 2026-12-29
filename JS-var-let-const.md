| **date**       | 2026-12-28 22:40:00 +0700                                                                                                    |
|----------------|------------------------------------------------------------------------------------------------------------------------------|
| **title**      | JS var/let/const                                                                                                             |
| **group**      | JavaScript Tutorial                                                                                                          |
| **sorts**      | 152                                                                                                                          |
| **terms**      | programming                                                                                                                  |
| **owner**      | Kayla Muthmainnah                                                                                                            |
| **description**| Translation and Documentation Regarding the Differences in Scope and Usage of the Keywords var, let, dan const in JavaScript | 

## General

Di JavaScript, terdapat tiga cara untuk mendeklarasikan variabel: **`var`**, **`let`**, dan **`const`**. Masing-masing memiliki aturan ruang lingkup (*scope*), deklarasi ulang (*redeclare*), dan penetapan ulang nilai (*reassign*) yang berbeda.

* **`var`:** Memiliki *function scope* (tidak memiliki *block scope*). Variabel dapat dideklarasikan ulang dan nilainya dapat diubah.
* **`let`:** Diperkenalkan pada ES6 (2015). Memiliki *block scope*, tidak dapat dideklarasikan ulang di dalam blok yang sama, tetapi nilainya dapat diubah.
* **`const`:** Diperkenalkan pada ES6 (2015). Memiliki *block scope*, tidak dapat dideklarasikan ulang, dan tidak dapat ditetapkan ulang nilainya.

## Attribute

| Kata Kunci | Scope            | Redeclare | Reassign | Hoisted |
|------------|------------------|-----------|----------|---------|
| `var`      | Function / Global| Ya        | Ya       | Ya      |
| `let`      | Block            | Tidak     | Ya       | Tidak   |
| `const`    | Block            | Tidak     | Tidak    | Tidak   |

## Example

### code snipet 1
Variabel `let` memiliki *block scope*:
```javascript
{
  let x = 2;
}
// x TIDAK dapat digunakan di sini

### code snipet 2

Variabel var tidak memiliki block scope:

{
  var x = 2;
}
// x DAPAT digunakan di sini

### code snipet 3

Variabel const harus diberi nilai saat dideklarasikan dan tidak dapat diubah nilainya:

const PI = 3.141592653589793;
// PI = 3.14; // Akan menghasilkan error

### code snipet 4

let tidak dapat dideklarasikan ulang di dalam scope yang sama:

let x = "John Doe";
// let x = 0; // Error

### code snipet 5

Mengubah nilai variabel let:

let x = 10;
x = 20; // Valid

## Security and Privacy 
Penggunaan let dan const membantu mencegah kebocoran variabel ke global scope serta mengurangi risiko penimpaan nilai secara tidak sengaja.

## Technical Summary
- Pilihan utama: pakai const.
- Jika nilai perlu berubah: pakai let.
- var: hindari di kode baru.

## Spesifications
- Bahasa: JavaScript (ES6 / ECMAScript 2015+)
- Kategori: Scope & Deklarasi Variabel

## Compability

| Teknologi / Browser                           | Status Kompatibilitas |	Keterangan                  |
|-----------------------------------------------|-----------------------|-----------------------------------|
| Browser Modern (Chrome, Edge, Firefox, Safari)| Kompatibel Penuh	| Mendukung var, let, dan const     |
|Node.js	                                | Kompatibel Penuh	| Mendukung penuh sejak versi modern|

## Reference
W3Schools. (2026). JavaScript Scope. W3Schools. https://www.w3schools.com/js/js_scope.asp
