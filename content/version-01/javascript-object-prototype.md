---
date: 2026-12-28T00:36:00+07:00
title: "JavaScript Object Prototypes"
group: "JavaScript"
sorts: 281
terms: "programming"
owner: "Awan Oktakirana Sasi"
description: "A complete guide on prototype inheritance and how to add properties and methods to object constructors using the prototype property in JavaScript."
---

## General

Semua objek di dalam JavaScript mewarisi properti dan metode dari sebuah **prototype** (*prototipe*). Sebagai contoh, objek `Date` mewarisi dari `Date.prototype`, dan objek `Array` mewarisi dari `Array.prototype`. Di puncak rantai pewarisan prototipe (*prototype inheritance chain*) terdapat **`Object.prototype`**, sehingga objek `Date`, `Array`, dan seluruh objek lainnya mewarisi sifat dari `Object.prototype`.

## Attribute

Berikut adalah aturan dan cara kerja utama properti `prototype` pada objek JavaScript:

1. **Prototype Inheritance (Pewarisan Prototipe)**
   Setiap objek bawaan maupun buatan sendiri di JavaScript memiliki rantai pewarisan yang bermuara pada `Object.prototype`.

2. **Menambahkan Properti dan Metode ke Object Constructor**
   Anda **tidak dapat** menambahkan properti baru secara langsung ke *object constructor* yang sudah ada (misalnya `Person.nationality = "English";` tidak akan menambahkan properti tersebut ke objek turunan dari `Person`). Untuk menambahkan properti baru ke *constructor*, Anda harus menuliskannya langsung di dalam fungsi *constructor*-nya.

3. **Menggunakan Properti `prototype`**
   Properti **`prototype`** memungkinkan Anda menambahkan properti baru ke *object constructor* yang sudah ada (contoh: `Person.prototype.nationality = "English";`). Selain properti, `prototype` juga memungkinkan Anda menambahkan **metode baru** ke *object constructor* (contoh: `Person.prototype.name = function() { ... };`).

## Example

Berikut adalah 5 contoh kode JavaScript yang mendemonstrasikan penggunaan *Object Prototypes* beserta output-nya:

### code snipet 1

Membuat *object constructor* `Person` dan menginstansiasi objek:

```javascript
function Person(first, last, age, eyecolor) {
  this.firstName = first;
  this.lastName = last;
  this.age = age;
  this.eyeColor = eyecolor;
}

const myFather = new Person("John", "Doe", 50, "blue");
const myMother = new Person("Sally", "Rally", 48, "green");

console.log(myFather.firstName + " " + myFather.lastName);
console.log(myMother.firstName + " " + myMother.eyeColor);
```

**Output:**
```text
John Doe
Sally green
```

### code snipet 2

Menambahkan properti baru langsung ke dalam fungsi *constructor*:

```javascript
function Person(first, last, age, eyecolor) {
  this.firstName = first;
  this.lastName = last;
  this.age = age;
  this.eyeColor = eyecolor;
  this.nationality = "English";
}

const myFather = new Person("John", "Doe", 50, "blue");
console.log(myFather.nationality);
```

**Output:**
```text
English
```

### code snipet 3

Menambahkan properti baru ke *constructor* menggunakan properti `prototype`:

```javascript
function Person(first, last, age, eyecolor) {
  this.firstName = first;
  this.lastName = last;
  this.age = age;
  this.eyeColor = eyecolor;
}

Person.prototype.nationality = "English";

const myMother = new Person("Sally", "Rally", 48, "green");
console.log("My mother is " + myMother.nationality);
```

**Output:**
```text
My mother is English
```

### code snipet 4

Menambahkan metode baru ke *constructor* menggunakan properti `prototype`:

```javascript
function Person(first, last, age, eyecolor) {
  this.firstName = first;
  this.lastName = last;
  this.age = age;
  this.eyeColor = eyecolor;
}

Person.prototype.name = function() {
  return this.firstName + " " + this.lastName;
};

const myFather = new Person("John", "Doe", 50, "blue");
console.log("My father is " + myFather.name());
```

**Output:**
```text
My father is John Doe
```

### code snipet 5

Menunjukkan bahwa properti yang ditambahkan langsung tanpa `prototype` bernilai `undefined` pada instance:

```javascript
function Person(first, last, age, eyecolor) {
  this.firstName = first;
  this.lastName = last;
  this.age = age;
  this.eyeColor = eyecolor;
}

Person.nationality = "English"; // Tidak masuk ke prototype

const myFather = new Person("John", "Doe", 50, "blue");
console.log(myFather.nationality);
```

**Output:**
```text
undefined
```

## Security and Privacy

Mengubah atau menambahkan properti ke prototipe bawaan global (seperti `Object.prototype`) secara sembarangan dapat menyebabkan konflik nama dan kerentanan *prototype pollution*, di mana properti tak terduga bocor ke seluruh objek di dalam aplikasi. Oleh karena itu, gunakan `prototype` hanya pada *object constructor* buatan sendiri.

## Technical Summary

Di JavaScript, setiap objek mewarisi sifat dari prototipenya, dengan `Object.prototype` berada di puncak rantai pewarisan. Menambahkan properti atau metode baru ke *constructor* yang sudah didefinisikan tidak bisa dilakukan melalui penetapan langsung (`Constructor.prop = val`), melainkan harus melalui `Constructor.prototype.prop = val` agar seluruh instance mewarisinya.

## Spesifications

| Konsep / Properti | Fungsi / Perilaku |
| :--- | :--- |
| `Object.prototype` | Puncak dari rantai pewarisan prototipe di JavaScript |
| `Date.prototype` | Prototipe yang diwarisi oleh semua objek `Date` |
| `Array.prototype` | Prototipe yang diwarisi oleh semua objek `Array` |
| `Constructor.prototype.prop` | Menambahkan properti baru ke seluruh instance dari *constructor* |
| `Constructor.prototype.method` | Menambahkan metode baru ke seluruh instance dari *constructor* |

## Compability

| Cara Penambahan | Efek pada Instance (`new Person(...)`) |
| :--- | :--- |
| Di dalam fungsi `Person(...)` | Dimiliki langsung oleh setiap instance |
| `Person.prop = val;` | **Tidak** diwarisi instance (`undefined`) |
| `Person.prototype.prop = val;` | Diwarisi oleh seluruh instance |

## Reference

- W3Schools. (n.d.). *JavaScript Object Prototypes*. Retrieved December 28, 2026, from https://www.w3schools.com/js/js_object_prototypes.asp
