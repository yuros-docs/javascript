---
date: 2026-12-29T09:00:00+07:00
title: "JavaScript Class Inheritance"
group: "javascript"
sorts: 237
terms: "programing"
owner: "Ghina Tsawab"
description: "An introduction to class inheritance in JavaScript, covering extends, super(), getters, setters, and hoisting, with runnable examples."
---

## General

Pewarisan class (*class inheritance*) adalah cara sebuah class (class anak) mewarisi method dan properti dari class lain (class induk), sehingga kode tidak perlu ditulis ulang. Sintaks class diperkenalkan pada ECMAScript 2015 (ES6) dan bekerja di atas mekanisme *prototype* JavaScript.

Dokumen ini membahas lima hal: `extends`, `super()`, getter, setter, dan hoisting.

## Attribute

| Atribut | Fungsi | Contoh |
|---|---|---|
| `extends` | Membuat class mewarisi class lain | `class Apel extends Buah {}` |
| `super()` | Menjalankan constructor class induk | `super(nama);` |
| `super.method()` | Memanggil method milik class induk | `super.info()` |
| `get` | Mengatur cara properti dibaca; dipanggil tanpa tanda kurung | `get nama() {}` |
| `set` | Mengatur cara properti diubah | `set nama(x) {}` |
| `instanceof` | Mengecek apakah objek merupakan turunan suatu class | `obj instanceof Buah` |

Nama getter atau setter tidak boleh sama dengan nama properti penyimpannya. Karena itu properti sering diberi garis bawah, misalnya `_nama`.

## Example

Setiap bagian berisi lima contoh untuk satu topik.

### code snipet 1: extends

**1. Apel**

```javascript
class Buah {
  constructor(nama) {
    this.nama = nama;
  }
  info() {
    return "Ini " + this.nama;
  }
}

class Apel extends Buah {}
console.log(new Apel("Apel").info());
```

Output: `Ini Apel`

**2. Method tambahan**

```javascript
class Buah {
  constructor(nama) {
    this.nama = nama;
  }
  info() {
    return "Ini " + this.nama;
  }
}

class Mangga extends Buah {
  rasa() {
    return "Manis";
  }
}
console.log(new Mangga("Mangga").rasa());
```

Output: `Manis`

**3. Kucing dan hewan**

```javascript
class Hewan {
  makan() {
    return "Sedang makan";
  }
}
class Kucing extends Hewan {}
console.log(new Kucing().makan());
```

Output: `Sedang makan`

**4. Motor dan kendaraan**

```javascript
class Kendaraan {
  jalan() {
    return "Brum";
  }
}
class Motor extends Kendaraan {}
console.log(new Motor().jalan());
```

Output: `Brum`

**5. Cek turunan**

```javascript
class Buah {
  constructor(nama) {
    this.nama = nama;
  }
  info() {
    return "Ini " + this.nama;
  }
}

class Jeruk extends Buah {}
console.log(new Jeruk("Jeruk") instanceof Buah);
```

Output: `true`

### code snipet 2: super()

**1. Menambah warna**

```javascript
class Buah {
  constructor(nama) {
    this.nama = nama;
  }
  info() {
    return "Ini " + this.nama;
  }
}

class Pisang extends Buah {
  constructor(nama, warna) {
    super(nama);
    this.warna = warna;
  }
}
const p = new Pisang("Pisang", "kuning");
console.log(p.nama + " " + p.warna);
```

Output: `Pisang kuning`

**2. Nama diisi otomatis**

```javascript
class Buah {
  constructor(nama) {
    this.nama = nama;
  }
  info() {
    return "Ini " + this.nama;
  }
}

class Melon extends Buah {
  constructor() {
    super("Melon");
  }
}
console.log(new Melon().info());
```

Output: `Ini Melon`

**3. Memanggil method induk**

```javascript
class Buah {
  constructor(nama) {
    this.nama = nama;
  }
  info() {
    return "Ini " + this.nama;
  }
}

class Anggur extends Buah {
  info() {
    return super.info() + " ungu";
  }
}
console.log(new Anggur("Anggur").info());
```

Output: `Ini Anggur ungu`

**4. Mahasiswa**

```javascript
class Orang {
  constructor(nama) {
    this.nama = nama;
  }
}
class Mahasiswa extends Orang {
  constructor(nama, kelas) {
    super(nama);
    this.kelas = kelas;
  }
}
const m = new Mahasiswa("Sari", "3B");
console.log(m.nama + " - " + m.kelas);
```

Output: `Sari - 3B`

**5. Harga buah**

```javascript
class Buah {
  constructor(nama) {
    this.nama = nama;
  }
  info() {
    return "Ini " + this.nama;
  }
}

class Kiwi extends Buah {
  constructor(harga) {
    super("Kiwi");
    this.harga = harga;
  }
}
console.log(new Kiwi(4000).harga);
```

Output: `4000`

### code snipet 3: Getter

**1. Membaca nama**

```javascript
class Buah {
  constructor() {
    this._nama = "Apel";
  }
  get nama() {
    return this._nama;
  }
}

console.log(new Buah().nama);
```

Output: `Apel`

**2. Huruf besar**

```javascript
class Buah {
  constructor() {
    this._nama = "mangga";
  }
  get nama() {
    return this._nama.toUpperCase();
  }
}

console.log(new Buah().nama);
```

Output: `MANGGA`

**3. Label harga**

```javascript
class Buah {
  constructor() {
    this._harga = 5000;
  }
  get label() {
    return "Rp" + this._harga;
  }
}

console.log(new Buah().label);
```

Output: `Rp5000`

**4. Total harga**

```javascript
class Buah {
  constructor() {
    this.harga = 2000;
    this.jumlah = 3;
  }
  get total() {
    return this.harga * this.jumlah;
  }
}

console.log(new Buah().total);
```

Output: `6000`

**5. Cek stok**

```javascript
class Buah {
  constructor() {
    this._stok = 0;
  }
  get habis() {
    return this._stok === 0;
  }
}

console.log(new Buah().habis);
```

Output: `true`

### code snipet 4: Setter

**1. Mengganti nama**

```javascript
class Buah {
  set nama(x) {
    this._nama = x;
  }
}

const b = new Buah();
b.nama = "Jambu";
console.log(b._nama);
```

Output: `Jambu`

**2. Menolak stok negatif**

```javascript
class Buah {
  constructor() {
    this._stok = 5;
  }
  set stok(x) {
    if (x >= 0) this._stok = x;
  }
}

const b = new Buah();
b.stok = -2;
console.log(b._stok);
```

Output: `5`

**3. Huruf kecil**

```javascript
class Buah {
  set nama(x) {
    this._nama = x.toLowerCase();
  }
}

const b = new Buah();
b.nama = "SALAK";
console.log(b._nama);
```

Output: `salak`

**4. Membulatkan berat**

```javascript
class Buah {
  set berat(x) {
    this._berat = Math.round(x);
  }
}

const b = new Buah();
b.berat = 2.7;
console.log(b._berat);
```

Output: `3`

**5. Setter dan getter**

```javascript
class Buah {
  set warna(x) {
    this._warna = x;
  }
  get warna() {
    return this._warna;
  }
}

const b = new Buah();
b.warna = "merah";
console.log(b.warna);
```

Output: `merah`

### code snipet 5: Hoisting

**1. Urutan yang benar**

```javascript
class Buah {}
const b = new Buah();
console.log("Berhasil");
```

Output: `Berhasil`

**2. Urutan yang salah**

```javascript
try {
  new Apel();
} catch (e) {
  console.log(e.name);
}
class Apel {}
```

Output: `ReferenceError`

**3. Induk harus lebih dulu**

```javascript
try {
  class Jeruk extends Buah {}
  class Buah {}
} catch (e) {
  console.log("Error: induk belum ada");
}
```

Output: `Error: induk belum ada`

**4. Bandingkan dengan function**

```javascript
console.log(sapa());

function sapa() {
  return "Function bisa dipanggil dulu";
}
```

Output: `Function bisa dipanggil dulu`

**5. Dipakai di function**

```javascript
function buat() {
  return new Pir();
}
class Pir {}
console.log(buat() instanceof Pir);
```

Output: `true`

## Security and Privacy

- **Garis bawah bukan pelindung.** Properti seperti `_nama` hanya konvensi penamaan dan tetap bisa dibaca atau diubah dari luar class.
- **Gunakan `#` untuk data privat.** Elemen privat (misalnya `#stok`) tidak bisa diakses dari luar class, termasuk oleh class anak.
- **Validasi di setter.** Setter dapat menolak nilai yang tidak sah, seperti stok negatif. Validasi ini bisa dilewati jika properti penyimpannya masih publik.
- **Jangan menyimpan rahasia di kode sisi klien.** Kode JavaScript di browser dapat dilihat pengguna, sehingga kata sandi dan API key harus disimpan di server.

```javascript
class Buah {
  #stok = 5;
  get stok() {
    return this.#stok;
  }
  set stok(x) {
    if (Number.isInteger(x) && x >= 0) this.#stok = x;
  }
}
```

## Technical Summary

- Class di JavaScript dibangun di atas *prototype chain*. `extends` menghubungkan prototype class anak ke prototype class induk.
- Jika class anak memiliki constructor, `super()` wajib dipanggil sebelum memakai `this`. Jika tidak, muncul `ReferenceError`.
- Jika class anak tidak memiliki constructor, constructor induk dipanggil otomatis dengan argumen yang sama.
- Deklarasi class berada dalam *temporal dead zone* sampai barisnya dieksekusi, sehingga tidak bisa dipakai sebelum dideklarasikan. Deklarasi function bisa.
- Properti yang hanya punya setter akan bernilai `undefined` saat dibaca.
- Kode di dalam body class selalu berjalan dalam *strict mode*.

## Spesifications

| Item | Keterangan |
|---|---|
| Bahasa | JavaScript (ECMAScript) |
| Standar | ECMA-262 |
| Diperkenalkan | ECMAScript 2015 (edisi ke-6) |
| Edisi acuan | ECMAScript 2026 (edisi ke-17, disetujui 30 Juni 2026) |
| Paradigma terkait | Pemrograman berorientasi objek berbasis prototype |
| Lingkungan | Browser dan Node.js |

## Compability

Dukungan untuk class dan `extends`:

| Teknologi | Versi minimum | Catatan |
|---|---|---|
| Google Chrome | 49 | Versi 42–48 memerlukan strict mode |
| Microsoft Edge | 13 | |
| Mozilla Firefox | 45 | |
| Safari | 9 | |
| Opera | 36 | |
| Node.js | 6 | |
| Internet Explorer | Tidak didukung | Perlu transpiler seperti Babel |

Elemen privat (`#`) lebih baru daripada class dan memerlukan versi browser yang lebih tinggi.

## Reference

- Deveria, A. (n.d.). *JavaScript classes: extends*. Can I use. https://caniuse.com/mdn-javascript_classes_extends
- Ecma International. (2026). *ECMAScript 2026 language specification* (ECMA-262, 17th ed.). https://262.ecma-international.org/17.0/index.html
- Mozilla. (n.d.). *extends*. MDN Web Docs. https://developer.mozilla.org/docs/Web/JavaScript/Reference/Classes/extends
- Mozilla. (n.d.). *getter*. MDN Web Docs. https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/get
- Mozilla. (n.d.). *Private elements*. MDN Web Docs. https://developer.mozilla.org/docs/Web/JavaScript/Reference/Classes/Private_elements
- Mozilla. (n.d.). *setter*. MDN Web Docs. https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/set
- Mozilla. (n.d.). *super*. MDN Web Docs. https://developer.mozilla.org/docs/Web/JavaScript/Reference/Operators/super

