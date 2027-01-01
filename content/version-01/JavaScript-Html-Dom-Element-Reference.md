---
date: 2026-12-27T09:00:00+07:00
title: "JavaScript HTML DOM Element Reference"
group: "JavaScript"
sorts: 57
terms: "programing"
owner: Ghina Tsawab
description: "A reference for JavaScript HTML DOM element properties and methods, with code examples, security considerations, and browser compatibility."
---

## General

Dokumentasi ini berisi daftar properti dan method yang dapat dipakai pada elemen HTML lewat JavaScript. **Properti** menyimpan informasi tentang elemen, sedangkan **method** (ditandai `()`) melakukan suatu tindakan.

## Attribute

### Atribut Elemen

| Nama | Fungsi |
|---|---|
| `accessKey` | Atribut accesskey (tombol pintas) |
| `attributes` | Kumpulan semua atribut elemen |
| `className` | Nilai atribut class |
| `classList` | Daftar nama class |
| `dir` | Arah teks |
| `id` | ID elemen |
| `lang` | Bahasa elemen |
| `tabIndex` | Urutan saat berpindah dengan tombol Tab |
| `title` | Atribut title |
| `getAttribute()` | Membaca nilai atribut |
| `getAttributeNode()` | Mengambil node atribut |
| `hasAttribute()` | Memeriksa apakah atribut tertentu ada |
| `hasAttributes()` | Memeriksa apakah elemen punya atribut |
| `removeAttribute()` | Menghapus atribut |
| `removeAttributeNode()` | Menghapus node atribut dan mengembalikannya |
| `setAttribute()` | Menambah atau mengubah atribut |
| `setAttributeNode()` | Menambah atau mengubah node atribut |

### Isi dan Teks

| Nama | Fungsi |
|---|---|
| `innerHTML` | Isi HTML di dalam elemen |
| `outerHTML` | Isi HTML beserta tag elemennya |
| `innerText` | Teks elemen dan turunannya |
| `outerText` | Teks luar sebuah node |
| `textContent` | Seluruh isi teks node dan turunannya |
| `nodeValue` | Nilai sebuah node |
| `normalize()` | Menggabungkan node teks yang bersebelahan dan membuang yang kosong |

### Menambah, Menghapus, dan Mengganti

| Nama | Fungsi |
|---|---|
| `after()` | Menyisipkan sesudah elemen |
| `before()` | Menyisipkan sebelum elemen |
| `append()` | Menambah node atau teks di bagian akhir isi elemen |
| `appendChild()` | Menambah satu anak di urutan terakhir |
| `insertBefore()` | Menyisipkan anak sebelum anak yang sudah ada |
| `insertAdjacentElement()` | Menyisipkan elemen di posisi relatif |
| `insertAdjacentHTML()` | Menyisipkan HTML di posisi relatif |
| `insertAdjacentText()` | Menyisipkan teks di posisi relatif |
| `remove()` | Menghapus elemen |
| `removeChild()` | Menghapus anak elemen |
| `replaceChild()` | Mengganti anak elemen |
| `cloneNode()` | Menyalin elemen |

### Navigasi dan Pemilihan Elemen

| Nama | Fungsi |
|---|---|
| `parentNode`, `parentElement` | Node atau elemen induk |
| `offsetParent` | Elemen acuan untuk posisi offset |
| `children`, `childNodes` | Elemen anak atau semua node anak |
| `childElementCount` | Jumlah elemen anak |
| `firstChild`, `lastChild` | Node anak pertama atau terakhir |
| `firstElementChild`, `lastElementChild` | Elemen anak pertama atau terakhir |
| `nextSibling`, `previousSibling` | Node sesudah atau sebelumnya yang selevel |
| `nextElementSibling`, `previousElementSibling` | Elemen sesudah atau sebelumnya yang selevel |
| `ownerDocument` | Objek dokumen pemilik elemen |
| `closest()` | Elemen terdekat ke atas (termasuk dirinya) yang cocok dengan selector CSS |
| `querySelector()` | Elemen pertama yang cocok dengan selector |
| `querySelectorAll()` | Semua elemen yang cocok dengan selector |
| `getElementsByClassName()` | Turunan dengan class tertentu |
| `getElementsByTagName()` | Turunan dengan nama tag tertentu |
| `matches()` | Memeriksa apakah elemen cocok dengan selector |
| `contains()` | Memeriksa apakah suatu node ada di dalamnya |
| `hasChildNodes()` | Memeriksa apakah punya node anak |
| `compareDocumentPosition()` | Membandingkan posisi dua node |

### Identitas dan Jenis Node

| Nama | Fungsi |
|---|---|
| `nodeName` | Nama node |
| `nodeType` | Jenis node |
| `tagName` | Nama tag |
| `namespaceURI` | URI namespace |
| `isDefaultNamespace()` | Memeriksa apakah suatu namespace adalah bawaan |
| `isEqualNode()` | Memeriksa apakah dua node isinya sama |
| `isSameNode()` | Memeriksa apakah keduanya node yang sama |
| `toString()` | Mengubah menjadi string |
| `isSupported()` | Sudah usang (*deprecated*) |

### Tampilan dan Tata Letak

| Nama | Fungsi |
|---|---|
| `style` | Atribut style (CSS langsung pada elemen) |
| `clientHeight`, `clientWidth` | Tinggi atau lebar termasuk padding |
| `clientLeft`, `clientTop` | Tebal border kiri atau atas |
| `offsetHeight`, `offsetWidth` | Tinggi atau lebar termasuk padding, border, dan scrollbar |
| `offsetLeft`, `offsetTop` | Posisi offset dari kiri atau atas |
| `scrollHeight`, `scrollWidth` | Tinggi atau lebar seluruh isi, termasuk yang tersembunyi karena scroll |
| `scrollLeft`, `scrollTop` | Posisi scroll |
| `scrollIntoView()` | Menggulir halaman hingga elemen terlihat |
| `getBoundingClientRect()` | Ukuran dan posisi elemen terhadap area tampilan |

### Fokus, Penyuntingan, dan Event

| Nama | Fungsi |
|---|---|
| `contentEditable` | Pengaturan apakah isi bisa diedit |
| `isContentEditable` | Status apakah isi saat ini bisa diedit |
| `focus()` | Memberi fokus |
| `blur()` | Melepas fokus |
| `click()` | Mensimulasikan klik |
| `addEventListener()` | Memasang penangan event |
| `removeEventListener()` | Melepas penangan event |

## Example

Jalankan setiap contoh sebagai file `.html` di browser, lalu lihat hasilnya di Console.

###  code snipet 1

**Mengelola atribut**

```html
<a id="link" class="menu" href="#">Beranda</a>

<script>
  const link = document.querySelector("#link");
  link.setAttribute("title", "Ke beranda");
  link.classList.add("aktif");

  console.log(link.getAttribute("title"));
  console.log(link.hasAttribute("href"));
  console.log(link.className);
</script>
```

Output:

```
Ke beranda
true
menu aktif
```

###  code snipet 2

**Membaca isi dan teks**

```html
<p id="info">Halo <b>Dunia</b></p>

<script>
  const info = document.querySelector("#info");
  console.log(info.textContent);
  console.log(info.innerHTML);
  console.log(info.outerHTML);
</script>
```

Output:

```
Halo Dunia
Halo <b>Dunia</b>
<p id="info">Halo <b>Dunia</b></p>
```

###  code snipet 3

**Menambah dan menghapus elemen**

```html
<ul id="daftar"><li>Apel</li></ul>

<script>
  const daftar = document.querySelector("#daftar");
  const apel = daftar.firstElementChild;

  const jeruk = document.createElement("li");
  jeruk.textContent = "Jeruk";
  daftar.appendChild(jeruk);

  const anggur = document.createElement("li");
  anggur.textContent = "Anggur";
  daftar.insertBefore(anggur, apel);

  apel.remove();
  console.log(daftar.innerHTML);
</script>
```

Output:

```
<li>Anggur</li><li>Jeruk</li>
```

###  code snipet 4

**Navigasi antar elemen**

```html
<div id="kotak"><p>Satu</p><p>Dua</p></div>

<script>
  const kotak = document.querySelector("#kotak");
  const pertama = kotak.firstElementChild;

  console.log(kotak.childElementCount);
  console.log(pertama.textContent);
  console.log(pertama.nextElementSibling.textContent);
  console.log(pertama.tagName);
  console.log(pertama.closest("div").id);
</script>
```

Output:

```
2
Satu
Dua
P
kotak
```

###  code snipet 5

**Style dan event**

```html
<button id="tombol">Klik</button>

<script>
  const tombol = document.querySelector("#tombol");

  function saatDiklik() {
    tombol.style.color = "red";
    console.log("Diklik!");
  }

  tombol.addEventListener("click", saatDiklik);
  tombol.click();
  console.log(tombol.style.color);

  tombol.removeEventListener("click", saatDiklik);
  tombol.click();
</script>
```

Output:

```
Diklik!
red
```

## Security and Privacy

- **XSS.** `innerHTML`, `outerHTML`, dan `insertAdjacentHTML()` mem-parsing teks sebagai HTML. Jangan memasukkan input pengguna secara langsung. Gunakan `textContent` atau `insertAdjacentText()`.
- **Sanitasi.** Jika HTML dari pengguna memang harus ditampilkan, bersihkan dulu dan pertimbangkan Trusted Types dengan Content Security Policy.
- **Atribut berbahaya.** Jangan mengisi `setAttribute()` dengan atribut event (seperti `onclick`) atau URL `javascript:` dari input pengguna.
- **Data pribadi.** Jangan menyimpan token atau data sensitif pada atribut elemen karena dapat dibaca oleh skrip di halaman.

## Technical Summary

- DOM merepresentasikan dokumen HTML sebagai pohon node. Elemen adalah salah satu jenis node.
- `childNodes` menyertakan node teks dan komentar, sedangkan `children` hanya elemen.
- `querySelectorAll()` menghasilkan daftar statis, sedangkan `getElementsByClassName()` dan `getElementsByTagName()` menghasilkan koleksi yang ikut berubah.
- `removeEventListener()` memerlukan referensi fungsi yang sama dengan yang dipasang.
- `isSupported()` sudah usang dan tidak dipakai pada kode baru.

## Spesifications

| Item | Keterangan |
|---|---|
| Antarmuka utama | `Node`, `Element`, `HTMLElement` |
| Standar | WHATWG DOM Standard dan HTML Standard |
| Bahasa | JavaScript |
| Ekstensi file | `.html`, `.js` |

## Compability

| Teknologi | Dukungan | Catatan |
|---|---|---|
| Browser modern (Chrome, Edge, Firefox, Safari) | Ya | Fitur utama didukung |
| Internet Explorer 11 | Sebagian | Tidak mendukung `append()`, `after()`, `before()`, dan `closest()` |
| Node.js | Tidak bawaan | Memerlukan pustaka seperti `jsdom` |
| React, Vue, Angular | Ya | Akses DOM langsung umumnya lewat *ref* |
| TypeScript | Ya | Tipe tersedia melalui `lib` `dom` |

## Reference

- Mozilla. (n.d.). *Element: innerHTML property*. MDN Web Docs. https://developer.mozilla.org/en-US/docs/Web/API/Element/innerHTML
- Mozilla. (n.d.). *Element: setHTMLUnsafe() method*. MDN Web Docs. https://developer.mozilla.org/docs/Web/API/Element/setHTMLUnsafe
- WHATWG. (n.d.). *DOM standard*. https://dom.spec.whatwg.org/
- WHATWG. (n.d.). *HTML standard*. https://html.spec.whatwg.org/

