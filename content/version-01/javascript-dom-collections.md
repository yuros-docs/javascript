---
date: 2026-12-29T00:12:00+07:00
title: "DOM Collections"
group: "JavaScript"
sorts: 241
terms: "programing"
owner: Ahmad Haikal Farrih
description: "Explanation of HTMLCollection objects in JavaScript DOM for accessing and looping through multiple HTML elements."
---

## General

`HTMLCollection` adalah objek mirip *array* (*array-like object*) pada JavaScript DOM yang berisi sekumpulan elemen HTML. Objek ini umumnya dikembalikan oleh metode seperti `document.getElementsByTagName()` atau `document.getElementsByClassName()`.

Elemen di dalam `HTMLCollection` dapat diakses menggunakan nomor indeks berbasis nol (`0`, `1`, `2`, dan seterusnya) serta memiliki properti `length` untuk mengetahui jumlah elemen yang ada. Meskipun menyerupai *array*, `HTMLCollection` bukanlah *array* asli sehingga tidak dapat menggunakan metode *array* seperti `push()`, `pop()`, atau `forEach()` secara langsung. Selain itu, `HTMLCollection` bersifat *live*, artinya isinya akan otomatis diperbarui apabila ada penambahan atau penghapusan elemen yang sesuai pada dokumen HTML.

## Attribute

* **Indeks berbasis nol**: Elemen diakses dengan `collection[0]`, `collection[1]`, dan seterusnya.
* **Properti `length`**: Mengembalikan jumlah elemen di dalam `HTMLCollection`.
* **Sifat *live***: Otomatis diperbarui saat struktur DOM berubah.
* **Bukan *array* asli**: Tidak mendukung metode *array* seperti `push()`, `pop()`, `join()`, atau `forEach()` tanpa konversi terlebih dahulu (misalnya dengan `Array.from()`).

## Example

### code snipet 1

Mengambil seluruh elemen `<h2>` pada halaman dan menampilkan jumlahnya menggunakan properti `length`.

```html
<h2>Bab 1</h2>
<h2>Bab 2</h2>
<h2>Bab 3</h2>

<script>
const headings = document.getElementsByTagName("h2");
console.log("Total heading:", headings.length);
</script>
```

**Output:**

```text
Total heading: 3
```

### code snipet 2

Mengakses elemen kedua (indeks `1`) dari kumpulan elemen berdasarkan nama kelas menggunakan `getElementsByClassName()`.

```html
<p class="item">Buku</p>
<p class="item">Pulpen</p>

<script>
const items = document.getElementsByClassName("item");
console.log("Item kedua:", items[1].innerHTML);
</script>
```

**Output:**

```text
Item kedua: Pulpen
```

### code snipet 3

Mengubah warna teks seluruh elemen dengan kelas `note` menggunakan perulangan `for`.

```html
<p class="note">Catatan penting 1</p>
<p class="note">Catatan penting 2</p>

<script>
const notes = document.getElementsByClassName("note");
for (let i = 0; i < notes.length; i++) {
  notes[i].style.color = "green";
}
</script>
```

**Output:**
Seluruh teks paragraf dengan kelas `note` berubah warna menjadi hijau.

### code snipet 4

Mengonversi `HTMLCollection` menjadi *array* asli menggunakan `Array.from()` agar dapat menggunakan metode `forEach()`.

```html
<ul>
  <li>Item A</li>
  <li>Item B</li>
</ul>

<script>
const listItems = document.getElementsByTagName("li");
Array.from(listItems).forEach((el) => {
  console.log(el.textContent);
});
</script>
```

**Output:**

```text
Item A
Item B
```

### code snipet 5

Menunjukkan sifat *live* pada `HTMLCollection` saat sebuah elemen `<p>` baru ditambahkan ke dalam dokumen.

```html
<div id="container">
  <p>Paragraf awal</p>
</div>

<script>
const paragraphs = document.getElementsByTagName("p");
console.log("Sebelum:", paragraphs.length);

const newP = document.createElement("p");
newP.textContent = "Paragraf baru";
document.getElementById("container").appendChild(newP);

console.log("Sesudah:", paragraphs.length);
</script>
```

**Output:**

```text
Sebelum: 1
Sesudah: 2
```

## Security and Privacy

Tidak ada dampak langsung terhadap keamanan dan privasi selama konten yang dimanipulasi tidak berasal dari input pengguna tanpa sanitasi.

## Technical Summary

`HTMLCollection` merupakan antarmuka DOM yang merepresentasikan daftar elemen HTML secara *live* dan hanya mendukung pengaksesan indeks, properti `length`, serta metode `item()` dan `namedItem()`.

## Spesifications

* Bagian dari standar WHATWG DOM Standard.
* Mengembalikan daftar elemen secara dinamis (*live collection*).

## Compability

| Teknologi | Status | Keterangan |
| :--- | :--- | :--- |
| Modern Web Browsers | Kompatibel | Didukung penuh oleh Chrome, Firefox, Edge, dan Safari. |

## Reference

* W3Schools. (n.d.). *JS HTML DOM Collections*. Diakses pada 29 Desember 2026, dari https://www.w3schools.com/js/js_htmldom_collections.asp
