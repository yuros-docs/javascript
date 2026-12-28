---
date: 2026-12-28T09:00:00+07:00
title: "JavaScript Modules"
group: "JavaScript Modules"
sorts: 1
terms: "programing"
owner: Fathimah Al Zahra
description: "Penjelasan module, export, dan import beserta contohnya."
---

## General

Module adalah blok kode yang bisa export dan import function atau nilai, sehingga kode bisa dipecah ke beberapa file. Script HTML dengan `type="module"` dianggap module.

Module dijalankan lewat HTTP atau HTTPS, bukan `file://`. Yang bisa diexport antara lain variable, function, object, dan class. Manfaatnya kode lebih teratur, nama tidak bentrok, bisa dipakai ulang, dan lebih mudah dirawat.

## Attribute

| Bagian | Keterangan |
| --- | --- |
| `export` | membagikan isi module |
| `import` | mengambil isi dari module lain |
| `type="module"` | menandai script sebagai module |

## Example

###  code 1

Total Belanja

File `cart.js`

```js
export function total(price, qty) {
  return price * qty;
}
```

File `index.html`

```html
<!DOCTYPE html>
<html>
<body>

<p id="demo"></p>

<script type="module">
  import { total } from "./cart.js";

  document.getElementById("demo").textContent = `Total: Rp${total(5000, 3)}`;
</script>

</body>
</html>
```

Output:

```
Total: Rp15000
```

###  code 2

Sapaan

File `salam.js`

```js
export function salam(nama) {
  return "Halo, " + nama;
}
```

File `index.html`

```html
<p id="demo"></p>

<script type="module">
  import { salam } from "./salam.js";
  document.getElementById("demo").textContent = salam("Rina");
</script>
```

Output:

```
Halo, Rina
```

###  code 3

Mengekspor Variable

File `info.js`

```js
export const sekolah = "SMA Harapan";
```

File `index.html`

```html
<p id="demo"></p>

<script type="module">
  import { sekolah } from "./info.js";
  document.getElementById("demo").textContent = sekolah;
</script>
```

Output:

```
SMA Harapan
```

###  code 4

Mengekspor Object

File `buku.js`

```js
export const buku = { judul: "Bumi", stok: 3 };
```

File `index.html`

```html
<p id="demo"></p>

<script type="module">
  import { buku } from "./buku.js";
  document.getElementById("demo").textContent = buku.judul + ", stok " + buku.stok;
</script>
```

Output:

```
Bumi, stok 3
```

###  code 5

Mengekspor Class

File `siswa.js`

```js
export class Siswa {
  constructor(nama) {
    this.nama = nama;
  }
}
```

File `index.html`

```html
<p id="demo"></p>

<script type="module">
  import { Siswa } from "./siswa.js";
  const s = new Siswa("Nadia");
  document.getElementById("demo").textContent = "Siswa: " + s.nama;
</script>
```

Output:

```
Siswa: Nadia
```

## Security and Privacy

- Isi module tidak otomatis global, tetapi kodenya tetap bisa dilihat pengguna di browser.
- Jangan simpan password atau kunci rahasia di file JavaScript.

## Technical Summary

Module punya scope sendiri dan berjalan dalam strict mode. Jalankan contoh lewat server lokal.

## Spesifications

Module didefinisikan dalam standar ECMAScript sejak ES2015.

## Compability

| Teknologi | Keterangan |
| --- | --- |
| Browser modern | didukung |
| Node.js | mendukung ES Modules |
| File dibuka lewat `file://` | import tidak berjalan |

## Reference

- Mozilla. (n.d.). JavaScript modules. MDN Web Docs. https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Modules
- W3Schools. (n.d.). JavaScript modules. https://www.w3schools.com/js/js_modules.asp
