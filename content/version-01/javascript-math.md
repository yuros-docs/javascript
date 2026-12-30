<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/9f87d816-864c-471b-a127-fc4b74e51d74" />---
date: 2026-12-28T06:35:00+07:00
title: "JavaScript Math Object"
group: "JavaScript"
sorts: 101
terms: "Programming"
owner: Nayla Izzati
description: "An introduction to the JavaScript Math object, including mathematical constants, properties, and methods for performing mathematical operations."
---

## General
JavaScript Math Object adalah objek bawaan (built-in object) yang digunakan untuk melakukan berbagai operasi matematika. Math Object menyediakan sejumlah properti dan metode yang dapat digunakan untuk melakukan pembulatan angka, pencarian nilai absolut, menghitung akar kuadrat, menentukan nilai besar dan terkecil, dan menghasilkan angka secara acak. Math Object bersifat statis (static), properti dan metode dapat digunakan secara langsung tanpa membuat objek math terlebih dahulu. Penulisan metode Math menggunakan format ``Math.method(number)``, dan properti menggunakan format ``Math.property``.

## Attribute
| Atribut | Keterangan |
|---|---|
|``Math.E`` | Nilai konstanta Euler |
|``Math.PI`` | Nilai konstanta Pi |
|``Math.SQRT2``	| Nilai akar kuadrat dari 2 |
|``Math.SQRT1_2`` |	Nilai akar kuadrat dari 1/2 |
|``Math.LN2`` | Nilai logaritma natural dari 2 |
|``Math.LN10`` | Nilai logaritma natural dari 10 |
|``Math.LOG2E`` | Nilai logaritma basis 2 dari E |
|``Math.LOG10E`` |	Nilai logaritma basis 10 dari E |
|``Math.round()`` |	Membulatkan angka ke bilangan bulat terdekat |
|``Math.ceil()`` | Membulatkan angka ke atas menuju bilangan bulat terdekat |
|``Math.floor()`` |	Membulatkan angka ke bawah menuju bilangan bulat terdekat |
|``Math.trunc()`` |	Mengambil bagian bilangan bulat dari suatu angka |
|``Math.sign()`` |	Menentukan tanda suatu angka, yaitu positif, negatif, atau nol |


## Example
###  code snipet 1
```javascript
    Math.PI
```
``Math.PI`` digunakan untuk memperoleh nilai konstanta pi, yaitu 3,14159
###  code snipet 2
```javascript
    Math.round(6.7);
```
``Math.round()`` digunakan untuk membulatkan angka ke bilangan bulat terdekat. Maka, angka 6.7 akan dibulatkan menjadi 7.
###  code snipet 3
```javascript
    Math.ceil(4.9);
```
``Math.ceil()``   digunakan untuk membulatkan angka ke atas menuju bilangan bulat terdekat. Maka, angka 4.9 akan dibulatkan menjadi 5.
###  code snipet 4
```javascript
    Math.floor(4.9);
```
``Math.floor()`` digunakan untuk membulatkan angka ke bawah menuju bilangan bulat terdekat. Maka, angka 4.9 akan dibulatkan menjadi 4.
###  code snipet 5
```javascript
    Math.trunc(99.4);
```
``Math.trunc();`` digunakan untuk menghilangkan bagian desimal dan mengambil bagian bilangan bulatnya. Maka, angka 99.4 akan menghasilkan nilai 99.
## Security and Privacy
JavaScript Math Object tidak berkaitan dengan keamanan dan privasi secara langsung, karena digunakan untuk melakukan operasi matematika.

## Technical Summary
JavaScript Math Object adalah objek bawaan (build-in object) yang menyediakan properti dan metode untuk melakukan operasi matematika. fungsi yang tersedia untuk pembulatan angka, perhitungan perpangkatan, akar kuadrat, nilai absolut, perbandingan angka, trigonometri, logaritma, dan menghasilkan bilangan acak.

## Specifications
Tidak terdapat spesifikasi teknis khusus yang ditetapkan dalam dokumentasi

## Compatibility
| Teknologi | Kompatibilitas |
| --- | --- |
| - | Tidak dibahas dalam materi |

## Reference
W3Schools. (n.d.). JavaScript math object. Retrieved 28 December 2026, from https://www.w3schools.com/js/js_math.asp
