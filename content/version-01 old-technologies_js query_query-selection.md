---
date: 2026-12-28T09:00:00+07:00
title: "jQuery Selectors"
group: "jQuery Selectors"
sorts: 1
terms: "programing"
owner: Fathimah Al Zahra
description: "Penjelasan selector jQuery dan padanannya di JavaScript."
---

## General

jQuery dibuat John Resig pada tahun 2006 untuk mengatasi perbedaan antar browser dan menyederhanakan manipulasi DOM, event, animasi, dan Ajax. jQuery lama menjadi library paling populer, tetapi sejak JavaScript versi 5 (2009) banyak fungsinya bisa dikerjakan dengan JavaScript biasa.

## Attribute

| jQuery | JavaScript |
| --- | --- |
| `$("#id")` | `document.getElementById("id")` |
| `$("p")` | `document.getElementsByTagName("p")` |
| `$(".kelas")` | `document.getElementsByClassName("kelas")` |
| `$("p.intro")` | `document.querySelectorAll("p.intro")` |

## Example

###  code 1

Daftar Belanja

```html
<!DOCTYPE html>
<html>
<head>
  <script src="https://code.jquery.com/jquery-3.7.1.min.js"></script>
</head>
<body>

<ul>
  <li class="done">Beras</li>
  <li>Telur</li>
  <li class="done">Minyak</li>
</ul>

<p id="demo"></p>

<script>
  const total = $("li").length;
  const done = $("li.done").length;

  $("#demo").text(`${done} dari ${total} barang sudah dibeli`);
</script>

</body>
</html>
```

Output:

```
2 dari 3 barang sudah dibeli
```

###  code 2

Berdasarkan Id

```html
<script src="https://code.jquery.com/jquery-3.7.1.min.js"></script>

<h3 id="judul">Halo</h3>

<script>
  $("#judul").text("Selamat datang");
</script>
```

Output:

```
Selamat datang
```

###  code 3

Berdasarkan Tag

```html
<script src="https://code.jquery.com/jquery-3.7.1.min.js"></script>

<p class="isi">Satu</p>
<p class="isi">Dua</p>
<p id="demo"></p>

<script>
  $("#demo").text("Jumlah paragraf: " + $("p.isi").length);
  $("p").css("color", "blue");
</script>
```

Output:

```
Satu
Dua
Jumlah paragraf: 2
```

###  code 4

Berdasarkan Class

```html
<script src="https://code.jquery.com/jquery-3.7.1.min.js"></script>

<p>Nama: Raka</p>
<p class="rahasia">Nomor: 12345</p>

<script>
  $(".rahasia").hide();
</script>
```

Output:

```
Nama: Raka
```

###  code 5

CSS Selector

```html
<script src="https://code.jquery.com/jquery-3.7.1.min.js"></script>

<ul style="display:none">
  <li>Andi</li>
  <li class="aktif">Sari</li>
</ul>
<p id="demo"></p>

<script>
  $("#demo").text($("li.aktif").first().text());
</script>
```

Output:

```
Sari
```

## Security and Privacy

- Elemen yang disembunyikan dengan `hide()` masih bisa dilihat di kode halaman, jadi bukan cara menyimpan rahasia.
- Gunakan versi jQuery yang masih dirawat.

## Technical Summary

Selector jQuery mengikuti gaya CSS selector dan mengembalikan object jQuery yang bisa dirangkai dengan method lain.

## Spesifications

jQuery adalah library JavaScript. Contoh di sini memakai versi 3.7.1 dari CDN resmi.

## Compability

| Teknologi | Keterangan |
| --- | --- |
| Browser modern | didukung |
| Koneksi internet | dibutuhkan untuk CDN |
| Node.js | perlu DOM tambahan |

## Reference

- jQuery. (n.d.). Selectors. jQuery API documentation. https://api.jquery.com/category/selectors/
- W3Schools. (n.d.). jQuery selectors. https://www.w3schools.com/js/js_jquery_selectors.asp
