---
date: 2026-12-29T19:17:00+07:00
title: "jQuery Css Styles"
group: "JavaScript"
sorts: 323
terms: "programing"
owner: "Annisa Salsabila"
description: "A comparison of using jQuery and JavaScript to manipulate HTML elements"
---  

## General
### jQuery vs JavaScript
jQuery pertama kali dikembangkan oleh John Resig pada tahun 2006. jQuery dibuat untuk mengatasi perbedaan kompatibilitas antarbrowser serta menyederhanakan manipulasi DOM HTML, penanganan event, pembuatan animasi, dan penggunaan Ajax.  
Selama lebih dari 10 tahun, jQuery telah menjadi pusaka JavaScript yang paling populer di dunia. Namun, setelah JavaScript Versi 5 (2009), sebagian besar fungsi yang sebelumnya membutuhkan jQuery kini dapat menggunakan JavaScript standar dengan kode yang lebih sederhana.

## Attribute
### Menyembunyikan Elemen HTML
* jQuery  
myElement.hide();
* JavaScript  
myElement.style.disply = "none";

### Menampilkan Elemen HTML
* jQuery  
myElement.show();
* JavaScript  
myElement.style.disply = "";
### Menata Gaya Elemen HTML
Mengubah ukuran font elemen HTML  
* jQuery  
```javascript
$("#demo").css("font-size","35px");
```
* JavaScript  
```javascript
document.getElementById("demo").style.fontSize = "35px";
```

## Example
### Contoh Menyembunyikan Elemen HTML dengan jQuery
<!DOCTYPE html>
<html>
<head>
<script src="https://ajax.googleapis.com/ajax/libs/jquery/3.7.1/jquery.min.js"></script>
</head>
<body>

<h2>Hide Nama</h2>
<p id="12572">Talita</p>
<p id="12583">Asih</p>
<p id="12594">Naka</p>

<p id="demo"></p>

<script>
$(document).ready(function() {
  $("#12572").hide();
});
</script>

</body>
</html>

### Contoh Menyembunyikan Elemen HTML dengan JavaScript
<!DOCTYPE html>
<html>
<body>

<h2>Hide Nama</h2>
<p id="12572">Talita</p>
<p id="12583">Asih</p>
<p id="12594">Naka</p>

<script>
document.getElementById("12572").style.display = "none";
</script>

</body>
</html>

### Contoh Menampilkan Elemen HTML dengan jQuery
<!DOCTYPE html>
<html>
<head>
<script src="https://ajax.googleapis.com/ajax/libs/jquery/3.7.1/jquery.min.js"></script>
</head>
<body>

<h2>Menampilkan Teks</h2>
<p id="demo" style="display:none;">Halo, Selamat Datang!</p>

<button onclick="tampilkan()">Tampilkan</button>

<script>
function tampilkan() {
    $("#demo").show();
}
</script>

</body>
</html>

### Contoh Menampilkan Elemen HTML dengan JavaScript
<!DOCTYPE html>
<html>
<head>
</head>
<body>

<h2>Menampilkan Teks</h2>
<p id="demo" style="display:none;">Halo, Selamat Datang!</p>

<button onclick="tampilkan()">Tampilkan</button>

<script>
function tampilkan() {
    document.myElement("demo").style.display = "block";
}
</script>

</body>
</html>

### Contoh Menata Gaya Elemen HTML jQuery
<!DOCTYPE html>
<html>
<head>
<script src="https://ajax.googleapis.com/ajax/libs/jquery/3.7.1/jquery.min.js"></script>
</head>
<body>

<h2>Mengubah Ukuran Teks</h2>
<p id="teks">Selamat Datang!</p>

<button onclick="ubahUkuran()">Perbesar Teks</button>

<script>
function ubahUkuran() {
  $("#teks").css("font-size", "30px");
}
</script>

</body>
</html>

## Referensi
* W3Schools. (n.d.). jQuery CSS. https://www.w3schools.com/js/js_jquery_css.asp
