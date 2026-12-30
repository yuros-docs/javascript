---
date: 2026-12-30T18:05:00+07:00
title: "Manajemen Objek JavaScript (JavaScript Object Management)"
group: "JavaScript"
sorts: 3
terms: "programming, JavaScript, objects, object management, property descriptors, getter, setter, prototype"
owner: "Maulana Malik Ibrahim"
description: "n explanation of managing JavaScript object properties and metadata using Object methods, property descriptors, getters, setters, and prototypes."
---

# Manajemen Objek JavaScript (*JavaScript Object Management*)

## General

Objek JavaScript (*JavaScript Object*) merupakan kumpulan properti yang terdiri dari pasangan nama dan nilai (*key-value pairs*). JavaScript menyediakan berbagai metode untuk mengelola properti, mengatur karakteristiknya, serta memeriksa hubungan pewarisan antarobjek.

Manajemen objek dapat dilakukan menggunakan beberapa metode bawaan seperti `Object.defineProperty()`, `Object.defineProperties()`, `Object.keys()`, dan `Object.getPrototypeOf()`.

### 1. Menambahkan Properti dengan `Object.defineProperty()`

`Object.defineProperty()` digunakan untuk menambahkan atau mengubah satu properti pada objek sekaligus mengatur karakteristik properti tersebut.

Sintaks:

```javascript
Object.defineProperty(object, propertyName, descriptor);
```

Contoh:

```javascript
const user = { nama: "Ayu" };

Object.defineProperty(user, "role", {
    value: "admin",
    enumerable: true
});

console.log(user.role);
```

Output:

```text
admin
```

### 2. Mengatur Beberapa Properti dengan `Object.defineProperties()`

`Object.defineProperties()` digunakan untuk menambahkan atau mengubah beberapa properti sekaligus pada satu objek.

Contoh:

```javascript
const user = {};

Object.defineProperties(user, {
    nama: {
        value: "Ayu",
        enumerable: true
    },
    umur: {
        value: 20,
        enumerable: true
    }
});

console.log(user.nama, user.umur);
```

Output:

```text
Ayu 20
```

### 3. Property Descriptor

*Property descriptor* merupakan kumpulan informasi yang menjelaskan karakteristik suatu properti dalam objek JavaScript.

Terdapat beberapa atribut utama:

- `value`: menentukan nilai properti.
- `writable`: menentukan apakah nilai properti dapat diubah.
- `enumerable`: menentukan apakah properti muncul dalam proses enumerasi seperti `Object.keys()`.
- `configurable`: menentukan apakah properti dapat dihapus atau atribut deskriptornya dapat diubah.

Contoh:

```javascript
const user = {};

Object.defineProperty(user, "nama", {
    value: "Ayu",
    writable: false,
    enumerable: true,
    configurable: false
});
```

Pada contoh tersebut, properti `nama` tidak dapat diubah nilainya dan tidak dapat dihapus melalui `delete`.

**Catatan:** Jika `writable`, `enumerable`, dan `configurable` tidak ditentukan ketika menggunakan `Object.defineProperty()` untuk membuat properti baru, nilai bawaannya adalah `false`.

### 4. Mengatur Properti Read-Only

Properti dapat dibuat hanya untuk dibaca (*read-only*) menggunakan `writable: false`.

Artinya, nilai properti tidak dapat diubah melalui operasi penugasan biasa.

Contoh:

```javascript
"use strict";

const config = { env: "prod" };

Object.defineProperty(config, "env", {
    writable: false
});

config.env = "dev";
```

Dalam mode *strict*, operasi tersebut menghasilkan `TypeError`.

Dalam mode non-strict, penugasan biasanya diabaikan tanpa menghasilkan kesalahan.

### 5. Menggunakan Getter dan Setter

*Getter* dan *setter* digunakan untuk membaca serta mengatur nilai properti melalui fungsi.

- `get`: dijalankan ketika properti dibaca.
- `set`: dijalankan ketika properti diberi nilai.

Contoh:

```javascript
const box = {
    _n: 0
};

Object.defineProperty(box, "n", {
    get() {
        return this._n;
    },
    set(v) {
        if (v >= 0) {
            this._n = v;
        }
    }
});

box.n = 4;
console.log(box.n);
```

Output:

```text
4
```

Pada contoh tersebut, setter hanya menerima nilai yang lebih besar atau sama dengan nol.

### 6. Memeriksa Descriptor Properti

`Object.getOwnPropertyDescriptor()` digunakan untuk mendapatkan informasi descriptor dari satu properti milik objek itu sendiri.

Contoh:

```javascript
const user = { nama: "Ayu" };

const descriptor =
    Object.getOwnPropertyDescriptor(user, "nama");

console.log(descriptor.writable);
console.log(descriptor.enumerable);
```

Output:

```text
true
true
```

Sementara itu, `Object.getOwnPropertyDescriptors()` digunakan untuk mendapatkan descriptor seluruh properti milik objek tersebut.

### 7. Mengambil Nama Properti Objek

JavaScript menyediakan beberapa metode untuk mengambil nama properti objek.

- `Object.keys()`: mengambil properti milik objek sendiri yang bersifat enumerable.
- `Object.getOwnPropertyNames()`: mengambil seluruh nama properti milik objek sendiri, termasuk yang tidak enumerable.

Contoh:

```javascript
const obj = { a: 1, b: 2 };

Object.defineProperty(obj, "b", {
    enumerable: false
});

console.log(Object.keys(obj));
console.log(Object.getOwnPropertyNames(obj));
```

Output:

```text
[ 'a' ]
[ 'a', 'b' ]
```

### 8. Pewarisan Prototype

Setiap objek JavaScript memiliki hubungan dengan objek lain melalui mekanisme *prototype*. Prototype memungkinkan suatu objek mewarisi properti dan metode dari objek lain.

`Object.getPrototypeOf()` digunakan untuk mengetahui prototype langsung dari suatu objek.

Contoh:

```javascript
const user = {};

console.log(
    Object.getPrototypeOf(user) === Object.prototype
);
```

Output:

```text
true
```

Properti yang diwarisi dari prototype tidak termasuk dalam daftar properti milik objek sendiri.

Operator `delete` hanya menghapus properti milik objek itu sendiri. Operator tersebut tidak menghapus properti yang diwarisi dari prototype.

---

## Attribute

Berikut metode dan atribut penting yang digunakan dalam manajemen objek JavaScript.

### A. Object Methods

| Metode | Fungsi |
|---|---|
| `Object.defineProperty()` | Menambahkan atau mengubah satu properti beserta descriptor-nya |
| `Object.defineProperties()` | Menambahkan atau mengubah beberapa properti sekaligus |
| `Object.getOwnPropertyDescriptor()` | Mengambil descriptor satu properti milik objek sendiri |
| `Object.getOwnPropertyDescriptors()` | Mengambil descriptor seluruh properti milik objek sendiri |
| `Object.getOwnPropertyNames()` | Mengambil seluruh nama properti milik objek sendiri |
| `Object.getPrototypeOf()` | Mengambil prototype langsung suatu objek |
| `Object.keys()` | Mengambil nama properti enumerable milik objek sendiri |

### B. Property Descriptor

| Atribut | Fungsi | Nilai |
|---|---|---|
| `value` | Menentukan nilai properti | Berbagai tipe data |
| `writable` | Menentukan apakah nilai dapat diubah | `true` / `false` |
| `enumerable` | Menentukan apakah properti dapat dienumerasi | `true` / `false` |
| `configurable` | Menentukan apakah properti dapat dihapus atau descriptor-nya diubah | `true` / `false` |
| `get` | Fungsi untuk membaca nilai properti | Function |
| `set` | Fungsi untuk mengatur nilai properti | Function |

Catatan: Descriptor data menggunakan `value` dan `writable`, sedangkan descriptor accessor menggunakan `get` dan `set`. Keduanya tidak dapat digunakan bersamaan dalam satu descriptor.

---

## Example

### 1. Tambah dan Ubah Properti dengan `Object.defineProperty()`

`Object.defineProperty()` dapat digunakan untuk menambahkan properti baru dan menentukan karakteristiknya.

**Code Snippet:**

```javascript
const user = { nama: "Ayu" };

Object.defineProperty(user, "role", {
    value: "admin",
    enumerable: true
});

console.log(user.nama, user.role);
```

**Output:**

```text
Ayu admin
```

### 2. Membuat Properti Read-Only (`writable: false`)

Properti yang memiliki `writable: false` tidak dapat diubah melalui penugasan biasa. Dalam mode strict, operasi tersebut menghasilkan `TypeError`.

**Code Snippet:**

```javascript
"use strict";

const cfg = { env: "prod" };

Object.defineProperty(cfg, "env", {
    writable: false
});

try {
    cfg.env = "dev";
} catch (e) {
    console.log(e.name);
}
```

**Output:**

```text
TypeError
```

### 3. `Object.keys()` vs `Object.getOwnPropertyNames()`

`Object.keys()` hanya mengambil properti enumerable, sedangkan `Object.getOwnPropertyNames()` juga mengambil properti non-enumerable.

**Code Snippet:**

```javascript
const obj = { a: 1, b: 2 };

Object.defineProperty(obj, "b", {
    enumerable: false
});

console.log(Object.keys(obj));
console.log(Object.getOwnPropertyNames(obj));
```

**Output:**

```text
[ 'a' ]
[ 'a', 'b' ]
```

### 4. Getter dan Setter dengan Validasi

Getter digunakan untuk membaca nilai, sedangkan setter digunakan untuk mengatur nilai dengan aturan tertentu.

**Code Snippet:**

```javascript
const box = { _n: 0 };

Object.defineProperty(box, "n", {
    get() {
        return this._n;
    },
    set(v) {
        if (v >= 0) {
            this._n = v;
        }
    }
});

box.n = 4;
box.n = -2;

console.log(box.n);
```

**Output:**

```text
4
```

### 5. Cek Descriptor dan Prototype

`Object.getOwnPropertyDescriptor()` digunakan untuk memeriksa karakteristik properti, sedangkan `Object.getPrototypeOf()` digunakan untuk mengetahui prototype objek.

**Code Snippet:**

```javascript
const o = { x: 10 };

const descriptor =
    Object.getOwnPropertyDescriptor(o, "x");

console.log(
    descriptor.writable,
    Object.getPrototypeOf(o) === Object.prototype
);
```

**Output:**

```text
true true
```

---

## Security and Privacy

Manajemen objek JavaScript dapat membantu mengatur akses terhadap properti, tetapi tidak secara otomatis menjamin keamanan data.

Beberapa hal yang perlu diperhatikan:

1. **Gunakan `writable: false`:** Dapat mencegah perubahan nilai properti melalui penugasan biasa.
2. **Gunakan `configurable: false`:** Dapat membatasi penghapusan properti dan perubahan descriptor tertentu.
3. **Validasi setter:** Pastikan nilai yang diberikan melalui setter sesuai dengan aturan aplikasi.
4. **Jangan mengandalkan descriptor sebagai perlindungan data rahasia:** Properti objek tetap dapat diperiksa melalui mekanisme JavaScript tertentu.
5. **Perhatikan pewarisan prototype:** Properti yang diwarisi dapat memengaruhi perilaku objek dan perlu diperiksa ketika mengolah objek dari sumber tidak tepercaya.
6. **Gunakan objek dengan hati-hati:** Penggunaan objek dari sumber tidak tepercaya dapat menimbulkan risiko manipulasi properti atau prototype.

---

## Technical Summary

| Aspek | Keterangan |
|---|---|
| Teknologi | JavaScript |
| Jenis | Object Management |
| Objek utama | `Object` |
| Pengelolaan properti | `Object.defineProperty()` |
| Pengelolaan banyak properti | `Object.defineProperties()` |
| Pemeriksaan descriptor | `Object.getOwnPropertyDescriptor()` |
| Pemeriksaan seluruh descriptor | `Object.getOwnPropertyDescriptors()` |
| Pengambilan nama properti | `Object.getOwnPropertyNames()` |
| Pemeriksaan prototype | `Object.getPrototypeOf()` |
| Pengambilan properti enumerable | `Object.keys()` |
| Atribut descriptor | `value`, `writable`, `enumerable`, `configurable` |
| Accessor | `get`, `set` |
| Pewarisan | Prototype |

---

## Spesifications

Manajemen objek JavaScript mengikuti spesifikasi ECMAScript yang mendefinisikan perilaku objek, properti, descriptor, dan mekanisme prototype.

Spesifikasi yang berkaitan:

1. **ECMAScript Language Specification:** Menjelaskan objek, properti, property descriptor, serta metode bawaan `Object`.
2. **ECMAScript Object Operations:** Menjelaskan operasi untuk membuat, membaca, mengubah, dan menghapus properti objek.
3. **ECMAScript Prototype Model:** Menjelaskan hubungan pewarisan melalui prototype dan mekanisme pencarian properti.

---

## Compability

Metode manajemen objek merupakan bagian dari JavaScript modern dan didukung oleh browser yang kompatibel dengan ECMAScript.

| Browser | Dukungan |
|---|---|
| Google Chrome | Didukung |
| Mozilla Firefox | Didukung |
| Microsoft Edge | Didukung |
| Safari | Didukung |
| Opera | Didukung |
| Node.js | Didukung |

Catatan: Metode seperti `Object.defineProperty()` dan `Object.keys()` telah didukung secara luas. Metode `Object.getOwnPropertyDescriptors()` tersedia pada lingkungan JavaScript modern.

---

## Reference
W3Schools. (n.d.). W3Schools online web tutorials. https://www.w3schools.com
