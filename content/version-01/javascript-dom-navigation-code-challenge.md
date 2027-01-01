---
date: 2026-12-28T12:00:00+07:00
title: "JavaScript DOM Navigation Code Challenge"
group: "JavaScript"
sorts: 240
terms: "programing"
owner: "Davina Shafa Malika"
description: "A short coding challenge for practicing DOM navigation in JavaScript"
---

## General

Tantangan ini melatih cara membuat elemen baru, memasukkannya ke daftar, lalu mengambil elemen dari DOM.

### Instruksi
Di dalam elemen `<script>`:

1. Buat elemen `<li>` bernama `item`, lalu isi dengan teks "Butter" memakai `createTextNode()`.
2. Tambahkan `item` ke daftar ber-`id` `list`.
3. Simpan semua elemen `<li>` ke `items` dengan `getElementsByTagName()`.
4. Tampilkan jumlah item dan teks item terakhir pada elemen ber-`id` `demo`.

### Jawaban
```html
<ul id="list">
  <li>Milk</li>
  <li>Bread</li>
  <li>Eggs</li>
</ul>
<p id="demo"></p>

<script>
const item = document.createElement("li");
item.appendChild(document.createTextNode("Butter"));

document.getElementById("list").appendChild(item);

const items = document.getElementsByTagName("li");

document.getElementById("demo").textContent =
  items.length + " items. Last: " + items[items.length - 1].textContent;
</script>
```

Hasil: `4 items. Last: Butter`

## Attribute

| Informasi | Keterangan |
|---|---|
| Topik | Code Challenge DOM Navigation |
| Bahasa | HTML dan JavaScript |
| Tingkat | Pemula |
| Prasyarat | Dasar HTML DOM |
| Jalur materi | JS ADVANCED → JS DOM Navigation → Code Challenge |

## Example

###  code snipet 1: Mencari Elemen Induk
```html
<div id="kotak"><p id="teks">Halo</p></div>
<script>
console.log(document.getElementById("teks").parentNode.id); // kotak
</script>
```

###  code snipet 2: Anak Pertama dan Terakhir
```html
<ul id="hari"><li>Senin</li><li>Selasa</li></ul>
<script>
const hari = document.getElementById("hari");
console.log(hari.firstElementChild.textContent); // Senin
console.log(hari.lastElementChild.textContent);  // Selasa
</script>
```

###  code snipet 3: Elemen Saudara
```html
<h2 id="judul">Menu</h2>
<p>Nasi goreng</p>
<script>
console.log(document.getElementById("judul").nextElementSibling.textContent); // Nasi goreng
</script>
```

###  code snipet 4: Menampilkan Semua Anak
```html
<ul id="buah"><li>Apel</li><li>Jeruk</li></ul>
<script>
for (const li of document.getElementById("buah").children) {
  console.log(li.textContent); // Apel, lalu Jeruk
}
</script>
```

###  code snipet 5: Menghapus Item Terakhir
```html
<ul id="tugas"><li>Fisika</li><li>Kimia</li></ul>
<script>
const tugas = document.getElementById("tugas");
tugas.lastElementChild.remove();
console.log(tugas.children.length); // 1
</script>
```

## Security and Privacy

- Gunakan `textContent` atau `createTextNode()` untuk teks dari pengguna, karena `innerHTML` bisa membuka celah XSS.

## Technical Summary

- `getElementsByTagName()` menghasilkan `HTMLCollection` yang otomatis ikut berubah saat DOM berubah.
- `firstChild` dan `nextSibling` bisa berupa node teks (termasuk spasi), sedangkan `firstElementChild` dan `nextElementSibling` hanya elemen.

## Spesifications

- Standar: DOM Standard (WHATWG)
- Bahasa: HTML dan JavaScript

## Compability

| Teknologi | Dukungan | Keterangan |
|---|---|---|
| Browser modern | Ya | Chrome, Firefox, Edge, Safari |
| Node.js | Tidak langsung | Perlu library seperti jsdom |

## Reference

- Mozilla. (n.d.). *Document Object Model (DOM)*. MDN Web Docs. Retrieved December 28, 2026, from https://developer.mozilla.org/en-US/docs/Web/API/Document_Object_Model
- W3Schools. (n.d.). *JavaScript DOM navigation code challenge*. Retrieved December 28, 2026, from https://www.w3schools.com/js/js_challenges_dom_navigation.asp
