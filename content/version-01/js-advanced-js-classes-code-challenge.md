---
date: 2026-12-29T02:55:00+07:00
title: "JavaScript Classes Code Challenge"
group: "JavaScript"
sorts: 236
terms: "programming"
owner: Pajrian Dzaky Ramadhan
description: "Tantangan pemrograman untuk berlatih menggunakan class JavaScript, metode statis (static methods), pewarisan (inheritance) dengan extends, serta pemanggilan super() di dalam constructor."
---
 
## General
Halaman ini adalah tantangan kode (*code challenge*) untuk menguji pemahaman tentang `class` di JavaScript, khususnya pewarisan dan *static method*.
 
Langkah yang diminta:
1. Di dalam class `Car`, tambahkan method statis `hello()` yang mengembalikan `"Hello!"`.
2. Buat class `Model` mewarisi `Car` menggunakan `extends`.
3. Di dalam `constructor` milik `Model`, panggil `super(brand)`.
4. Buat instance `myCar` dari `Model` dengan argumen `"Ford"` dan `"Mustang"`.
 
Output yang diharapkan di halaman: `Hello! I have a Ford, it is a Mustang`.
 
## Attribute
| Kata Kunci | Fungsi |
|---|---|
| `static` | Method yang dipanggil langsung dari nama class |
| `extends` | Menandai pewarisan dari class induk |
| `super()` | Memanggil constructor class induk |
| `new` | Membuat objek (instance) dari class |
 
## Example
**1. Menambahkan static method pada `Car`**
```javascript
class Car {
  constructor(brand) {
    this.carname = brand;
  }
  present() {
    return "I have a " + this.carname;
  }
  static hello() {
    return "Hello!";
  }
}
```
**2. Mewarisi `Car` dengan `extends`**
```javascript
class Model extends Car {
  constructor(brand, mod) {
    super(brand);
    this.model = mod;
  }
  show() {
    return this.present() + ", it is a " + this.model;
  }
}
```
**3. Membuat instance `myCar`**
```javascript
const myCar = new Model("Ford", "Mustang");
```
**4. Menampilkan hasil ke DOM**
```javascript
document.getElementById("demo").innerHTML = Car.hello() + " " + myCar.show();
```
**5. Memanggil method statis (benar)**
```javascript
Car.hello(); // "Hello!" (bukan myCar.hello())
```
 
## Security and Privacy
Tidak ada dampak keamanan langsung. Jika menampilkan data dinamis ke halaman, lebih aman memakai `textContent` dibanding `innerHTML`.
 
## Technical Summary
Latihan kombinasi `class`, `static`, `extends`, dan `super()` di JavaScript modern.
 
## Specifications
ECMAScript 2015 (ES6) ke atas.
 
## Compability
 
| Teknologi | Kompatibilitas |
|---|---|
| Browser modern | Mendukung class, extends, super(), dan static |
| Node.js | Mendukung |
| Internet Explorer | Tidak mendukung class |
| TypeScript | Mendukung class dan static |
 
## Reference
 
- W3Schools. (n.d.). *JavaScript classes code challenge*. Retrieved December 29, 2026, from https://www.w3schools.com/js/js_challenges_classes.asp
