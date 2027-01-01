---
date: 2026-12-29T10:42:00+07:00
title: "JavaScript Meta Programming"
group: "JS Meta & Proxy"
sorts: 265
terms: "programming"
owner: "Salma Talitha Hidayat"
description: "Inspecting, modifying, and controlling objects using metaprogramming"
---

## General

### Apa itu Meta Programming?

Metaprogramming adalah teknik ketika kode memeriksa, mengubah, atau mengendalikan kode lain.

### Memeriksa Objek

`Object.keys()` digunakan untuk memeriksa properti suatu objek. Ini contoh sederhana metaprogramming.

### Memodifikasi Objek

Salah satu tugas umum metaprogramming adalah mengubah perilaku objek, misalnya dengan `Object.defineProperty()`.

### Menghasilkan Kode Dinamis

JavaScript dapat membuat fungsi saat program dijalankan (*runtime*).

### Proxy dan Reflect

`Proxy` dapat mencegat operasi properti, seperti membaca atau menulis nilai. `Reflect` membuat perilaku `Proxy` selaras dengan perilaku objek pada umumnya.

## Attribute

| Atribut | Keterangan |
|---|---|
| `Object.keys()` | Mengambil nama properti objek dalam bentuk array |
| `Object.defineProperty()` | Menambah atau mengubah perilaku properti |
| `new Function()` | Membuat fungsi saat runtime |
| `Proxy` | Membungkus objek dan mencegat operasinya |
| `set()` | *Trap* yang berjalan saat properti diberi nilai |
| `Reflect.set()` | Meneruskan pemberian nilai dengan aman |

## Example

### code snipet 1

Memeriksa objek.

```javascript
const user = {name: "Jan", age: 40};

const myArr = Object.keys(user); // ["name", "age"]
```

### code snipet 2

Memodifikasi perilaku properti.

```javascript
const person = {name: "John", age: 41};

Object.defineProperty(person, "name", {
  get() { return "secret"; }
});

let name = person.name; // "secret"
```

### code snipet 3

Membuat fungsi dinamis.

```javascript
const fn = new Function("a", "b", "return a + b");

console.log(fn(2, 3)); // 5
```

### code snipet 4

Mencatat perubahan nilai dengan `Proxy`.

```javascript
const user = {name: "Jan", age: 40};

const proxy = new Proxy(user, {
  set(target, property, value) {
    console.log(property + ": " + value);
    target[property] = value;
    return true;
  }
});

proxy.name = "John";
proxy.age = 45;
proxy.name = "Paul";
```

### code snipet 5

`Proxy` dengan `Reflect`.

```javascript
const user = {name: "Jan", age: 40};

const proxy = new Proxy(user, {
  set(target, property, value) {
    console.log(property + ": " + value);
    return Reflect.set(target, property, value);
  }
});

proxy.name = "John";
```

## Security and Privacy

- `new Function()` menjalankan teks sebagai kode. Jangan gunakan dengan input pengguna karena berisiko injeksi kode.
- Pencatatan (*log*) lewat `Proxy` bisa menampilkan data sensitif seperti password.
- Menyembunyikan nilai dengan `get()` bukan pengamanan data yang sesungguhnya.

## Technical Summary

Metaprogramming memungkinkan program memeriksa objek, mengubah perilakunya, membuat fungsi, dan mencegat operasi properti dengan `Proxy` dan `Reflect`.

## Spesifications

`Proxy` dan `Reflect` merupakan bagian dari ECMAScript 2015 (ES6).

## Compability

| Teknologi | Kompatibilitas |
|---|---|
| Chrome, Edge, Firefox, Safari, Opera | Didukung pada versi modern |
| Node.js | Didukung |
| Internet Explorer | `Proxy` dan `Reflect` tidak didukung |

## Reference

- W3Schools. (n.d.). *JavaScript meta programming*. https://www.w3schools.com/js/js_meta_programming.asp
