---
date: 2026-12-28T09:00:00+07:00
title: "jQuery HTML Elements"
group: "JavaScript"
sorts: 325
terms: "programing"
owner: "nayla-farah-nursetyowati"
description: "Membaca dan mengubah teks serta HTML elemen dengan jQuery dan JavaScript standar."
---

## General

**jQuery** dibuat oleh John Resig pada 2006 untuk mengatasi perbedaan antarbrowser dan menyederhanakan manipulasi DOM, penanganan *event*, animasi, dan Ajax. Library ini sangat populer selama lebih dari 10 tahun. Sejak JavaScript versi 5 (2009), sebagian besar utilitasnya dapat ditulis dengan beberapa baris JavaScript standar.

## Attribute

| Operasi | jQuery | JavaScript | Contoh |
| --- | --- | --- | --- |
| Mengisi teks | `el.text("...")` | `el.textContent = "..."` | snipet 1 |
| Membaca teks | `el.text()` | `el.textContent` | snipet 2 |
| Mengisi HTML | `el.html("...")` | `el.innerHTML = "..."` | snipet 3 |
| Membaca HTML | `el.html()` | `el.innerHTML` | snipet 4 |

## Example

Dijalankan di Chromium (headless) 159.0.8154.112 dengan jQuery 4.0.0.

### code snippet 1

**Set Text Content**

`text()` mengisi teks elemen. Padanan JavaScript-nya adalah `textContent`.

```html
<!DOCTYPE html>
<script src="https://code.jquery.com/jquery-4.0.0.min.js"></script>

<p id="a"></p>
<p id="b"></p>

<script>
$("#a").text("Hello Sweden!");
document.getElementById("b").textContent = "Hello Sweden!";

console.log($("#a").text());
console.log(document.getElementById("b").textContent);
</script>
```

Output (console):

```text
Hello Sweden!
Hello Sweden!
```

### code snippet 2

**Get Text Content**

`text()` tanpa argumen membaca teks elemen, termasuk teks dari elemen di dalamnya, tanpa tag HTML.

```html
<!DOCTYPE html>
<script src="https://code.jquery.com/jquery-4.0.0.min.js"></script>

<p id="02">Halo <b>Dunia</b></p>

<script>
const teksJQuery = $("#02").text();
const teksJS = document.getElementById("02").textContent;

console.log(teksJQuery);
console.log(teksJS);
</script>
```

Output (console):

```text
Halo Dunia
Halo Dunia
```

### code snippet 3

**Set HTML Content**

`html()` mengisi elemen dengan markup yang diurai browser. Padanannya `innerHTML`.

```html
<!DOCTYPE html>
<script src="https://code.jquery.com/jquery-4.0.0.min.js"></script>

<div id="a"></div>
<div id="b"></div>

<script>
$("#a").html("<p>Hello World</p>");
document.getElementById("b").innerHTML = "<p>Hello World</p>";

console.log($("#a").children("p").length);
console.log(document.getElementById("b").innerHTML);
</script>
```

Output (console):

```text
1
<p>Hello World</p>
```

### code snippet 4

**Get HTML Content**

`html()` tanpa argumen membaca isi HTML elemen.

```html
<!DOCTYPE html>
<script src="https://code.jquery.com/jquery-4.0.0.min.js"></script>

<div id="a"><p>Halo <b>Dunia</b></p></div>

<script>
const isiJQuery = $("#a").html();
const isiJS = document.getElementById("a").innerHTML;

console.log(isiJQuery);
console.log(isiJS);
</script>
```

Output (console):

```text
<p>Halo <b>Dunia</b></p>
<p>Halo <b>Dunia</b></p>
```

### code snippet 5

**jQuery vs JavaScript pada banyak elemen**

Satu pemanggilan jQuery berlaku untuk semua elemen yang cocok. Di JavaScript standar, gunakan perulangan.

```html
<!DOCTYPE html>
<script src="https://code.jquery.com/jquery-4.0.0.min.js"></script>

<li class="a">1</li>
<li class="a">2</li>
<li class="b">3</li>
<li class="b">4</li>

<script>
$(".a").text("jQuery");
document.querySelectorAll(".b").forEach(el => el.textContent = "JavaScript");

document.querySelectorAll("li").forEach(el => console.log(el.textContent));
</script>
```

Output (console):

```text
jQuery
jQuery
JavaScript
JavaScript
```

## Security and Privacy

- **XSS.** Jangan memasukkan input pengguna ke `html()` atau `innerHTML` tanpa sanitasi. Gunakan `text()` atau `textContent`, atau library seperti DOMPurify jika HTML memang diperlukan.

```html
<!DOCTYPE html>
<script src="https://code.jquery.com/jquery-4.0.0.min.js"></script>

<div id="a"></div>
<div id="b"></div>

<script>
const input = "<b>halo</b>"; // anggap ini input pengguna

$("#a").html(input);
$("#b").text(input);

console.log($("#a").find("b").length);
console.log($("#b").find("b").length);
console.log($("#b").text());
</script>
```

Output (console):

```text
1
0
<b>halo</b>
```

- Gunakan versi jQuery yang masih dipelihara dan perbarui secara berkala.
- Saat memuat dari CDN, pertimbangkan atribut `integrity` (Subresource Integrity).

## Technical Summary

- `text()` dan `html()` dipakai untuk membaca (tanpa argumen) sekaligus mengisi (dengan argumen).
- Saat membaca, `text()` menggabungkan teks semua elemen yang cocok, sedangkan `html()` hanya membaca elemen pertama.
- `$("#02")` berjalan di jQuery, tetapi `document.querySelector("#02")` tidak valid karena ID diawali angka. Gunakan `getElementById`, atau hindari ID seperti itu.

## Spesifications

| Item | Keterangan |
| --- | --- |
| Library | jQuery 4.0.0 |
| `textContent` | DOM Standard (WHATWG) |
| `innerHTML` | HTML Standard (WHATWG) |

## Compability

| Teknologi | Dukungan | Catatan |
| --- | --- | --- |
| Chrome, Edge, Firefox, Safari (modern) | Ya | jQuery 4 dan DOM standar |
| Internet Explorer 11 | Terbatas | jQuery 4 masih mendukung IE 11, tetapi tidak IE 10 ke bawah |
| Node.js tanpa DOM | Tidak langsung | Perlu implementasi DOM seperti jsdom |
| React / Vue / Angular | Bisa, kurang disarankan | Mengubah DOM langsung dapat bentrok dengan framework |

## Reference

- OpenJS Foundation. (n.d.). *.html()*. jQuery API Documentation. Retrieved December 28, 2026, from https://api.jquery.com/html/
- OpenJS Foundation. (n.d.). *.text()*. jQuery API Documentation. Retrieved December 28, 2026, from https://api.jquery.com/text/
- W3Schools. (n.d.). *jQuery HTML elements*. Retrieved December 28, 2026, from https://www.w3schools.com/js/js_jquery_elements.asp
