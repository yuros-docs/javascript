---
date: 2026-12-28T09:00:00+07:00
title: "JavaScript Getters and Setters"
group: "JavaScript Getters and Setters"
sorts: 1
terms: "programing"
owner: Fathimah Al Zahra
description: "Penjelasan getter dan setter pada object beserta contohnya."
---

## General

Getter dan setter dipakai untuk membuat object accessor. Getter (`get`) mengambil nilai, sedangkan setter (`set`) mengisi atau mengubah nilai.

Getter dipanggil seperti properti, misalnya `person.fullName`, tanpa tanda kurung. Dengan getter dan setter penulisan lebih sederhana dan kualitas data lebih terjaga. Untuk nilai biasa tidak perlu memakainya.

## Attribute

| Bagian | Keterangan |
| --- | --- |
| `get` | membuat getter |
| `set` | membuat setter |
| `this` | merujuk ke object tersebut |
| `Object.defineProperty()` | menambahkan getter atau setter ke object |

## Example

###  code 1

Nilai Mahasiswa

```html
<!DOCTYPE html>
<html>
<body>

<p id="demo"></p>

<script>
  const student = {
    name: "nadia",
    _score: 0,

    get displayName() {
      return this.name.toUpperCase();
    },

    get score() {
      return this._score;
    },

    set score(value) {
      this._score = Math.min(Math.max(value, 0), 100);
    }
  };

  student.score = 120;

  document.getElementById("demo").textContent = `${student.displayName}: ${student.score}`;
</script>

</body>
</html>
```

Output:

```
NADIA: 100
```

###  code 2

Nama Lengkap

```html
<p id="demo"></p>

<script>
  const orang = {
    depan: "Siti",
    belakang: "Aisyah",
    get namaLengkap() {
      return this.depan + " " + this.belakang;
    }
  };
  document.getElementById("demo").textContent = orang.namaLengkap;
</script>
```

Output:

```
Siti Aisyah
```

###  code 3

Mengubah Bahasa

```html
<p id="demo"></p>

<script>
  const user = {
    bahasa: "id",
    set lang(nilai) {
      this.bahasa = nilai.toUpperCase();
    }
  };
  user.lang = "en";
  document.getElementById("demo").textContent = user.bahasa;
</script>
```

Output:

```
EN
```

###  code 4

Stok Tidak Boleh Minus

```html
<p id="demo"></p>

<script>
  const barang = {
    _stok: 10,
    get stok() {
      return this._stok;
    },
    set stok(nilai) {
      if (nilai >= 0) this._stok = nilai;
    }
  };
  barang.stok = -5;
  document.getElementById("demo").textContent = "Stok: " + barang.stok;
</script>
```

Output:

```
Stok: 10
```

###  code 5

Object.defineProperty

```html
<p id="demo"></p>

<script>
  const kotak = { sisi: 4 };
  Object.defineProperty(kotak, "luas", {
    get: function () {
      return this.sisi * this.sisi;
    }
  });
  document.getElementById("demo").textContent = "Luas: " + kotak.luas;
</script>
```

Output:

```
Luas: 16
```

## Security and Privacy

- Properti berawalan `_` hanya kesepakatan penulisan, nilainya tetap bisa diakses dari luar.
- Validasi di setter tidak menggantikan pengecekan di server.

## Technical Summary

Getter berjalan setiap kali properti dibaca, dan setter berjalan setiap kali properti diisi.

## Spesifications

Getter dan setter didefinisikan dalam standar ECMAScript sejak edisi 5.

## Compability

| Teknologi | Keterangan |
| --- | --- |
| Browser modern | didukung |
| Node.js | logikanya didukung, tetapi `document` tidak tersedia |

## Reference

- Mozilla. (n.d.). get. MDN Web Docs. https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/get
- W3Schools. (n.d.). JavaScript object accessors. https://www.w3schools.com/js/js_object_accessors.asp
