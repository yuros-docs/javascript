---
date: 2026-12-29T09:00:00+07:00
title: "Changing CSS"
group: "JS"
sorts: 52
terms: "programming"
owner: 
- "Bella Safana Azzahra"
description: "An explanation of how JavaScript uses the HTML DOM to modify CSS styles, respond to user events, and dynamically change the appearance of HTML elements."
---

## General

HTML DOM (Document Object Model) memungkinkan JavaScript untuk mengakses dan mengubah berbagai bagian dari dokumen HTML, termasuk tampilan atau gaya elemen. Melalui DOM, JavaScript dapat mengubah CSS suatu elemen secara langsung sehingga tampilan halaman web menjadi lebih dinamis dan interaktif.

Untuk mengubah gaya suatu elemen HTML, JavaScript menggunakan properti `style`. Properti ini dapat digunakan untuk mengatur warna teks, ukuran huruf, warna latar belakang, jenis font, hingga mengatur apakah suatu elemen ditampilkan atau disembunyikan.

Sintaks dasar untuk mengubah CSS menggunakan JavaScript adalah:

```javascript
document.getElementById("id").style.property = "nilai";
```

Keterangan:
- `document` mengacu pada dokumen HTML yang sedang dibuka.
- `getElementById()` digunakan untuk mencari elemen berdasarkan nilai `id`.
- `style` digunakan untuk mengakses gaya CSS pada elemen tersebut.
- `property` merupakan properti CSS yang ingin diubah.
- `nilai` adalah nilai baru yang akan diterapkan pada properti CSS.

JavaScript juga dapat mengubah CSS berdasarkan suatu peristiwa atau event. Contohnya, ketika pengguna menekan tombol, warna teks dapat berubah secara otomatis. Dengan demikian, perubahan tampilan tidak hanya dilakukan ketika halaman dimuat, tetapi juga dapat terjadi sebagai respons terhadap tindakan pengguna.

## Attribute

Beberapa atribut dan bagian penting dalam proses mengubah CSS menggunakan HTML DOM antara lain:

1. **document:** Objek yang mewakili keseluruhan dokumen HTML.
2. **getElementById():** Metode untuk memilih elemen HTML berdasarkan identitas atau `id`.
3. **style:** Properti yang digunakan untuk mengakses dan mengubah gaya CSS secara langsung pada elemen HTML.
4. **CSS Property:** Bagian CSS yang dapat diubah, seperti `color`, `backgroundColor`, `fontSize`, `fontFamily`, dan `display`.
5. **CSS Value:** Nilai yang diberikan pada properti CSS, seperti `"red"`, `"blue"`, `"20px"`, atau `"none"`.
6. **Events:** Peristiwa yang dapat memicu perubahan CSS, misalnya `onclick` ketika tombol ditekan.
7. **visibility:** Properti CSS untuk mengatur apakah suatu elemen terlihat atau tidak.
8. **display:** Properti CSS yang mengatur bagaimana elemen ditampilkan. Nilai `"none"` dapat digunakan untuk menyembunyikan elemen, sedangkan `"block"` dapat digunakan untuk menampilkannya kembali.

**Catatan penulisan properti:** Penulisan nama properti CSS pada JavaScript sedikit berbeda dari penulisan CSS biasa. Contohnya, `background-color` ditulis menjadi `backgroundColor`, sedangkan `font-size` ditulis menjadi `fontSize`. Penulisan tersebut menggunakan format camelCase.

## Example

### code snipet 1 – Mengubah Warna Teks

Contoh ini menunjukkan cara JavaScript mengubah warna teks pada elemen paragraf menggunakan properti `style.color`.

**Code:**

```html
<!DOCTYPE html>
<html>
<body>

<p id="demo">Hello World!</p>

<script>
document.getElementById("demo").style.color = "blue";
</script>

</body>
</html>
```

**Output:**

Teks yang awalnya berwarna hitam akan berubah menjadi biru:

```text
Hello World!
```

**Penjelasan:**

Elemen paragraf dipilih menggunakan `getElementById("demo")`. Selanjutnya, properti `style.color` diatur menjadi `"blue"` sehingga warna teks berubah menjadi biru.

### code snipet 2 – Mengubah Warna Teks Menggunakan Tombol

JavaScript dapat mengubah CSS berdasarkan event. Pada contoh ini, warna judul akan berubah menjadi merah ketika pengguna menekan tombol.

**Code:**

```html
<!DOCTYPE html>
<html>
<body>

<h1 id="judul">My Heading</h1>

<button type="button"
onclick="document.getElementById('judul').style.color = 'red'">
Click Me!
</button>

</body>
</html>
```

**Output:**

Sebelum tombol ditekan:

```text
My Heading
```

Setelah tombol ditekan, tulisan "My Heading" berubah menjadi warna merah.

**Penjelasan:**

Atribut `onclick` menjalankan perintah JavaScript ketika tombol diklik. Perintah tersebut memilih elemen dengan `id="judul"` dan mengubah warna teksnya melalui `style.color = "red"`.

### code snipet 3 – Mengubah Ukuran dan Jenis Huruf

Selain warna, JavaScript juga dapat mengubah ukuran dan jenis huruf pada suatu elemen HTML menggunakan properti `fontSize` dan `fontFamily`.

**Code:**

```html
<!DOCTYPE html>
<html>
<body>

<p id="teks">Belajar JavaScript DOM</p>

<script>
const elemen = document.getElementById("teks");

elemen.style.fontSize = "25px";
elemen.style.fontFamily = "Arial";
</script>

</body>
</html>
```

**Output:**

```text
Belajar JavaScript DOM
```

Teks ditampilkan menggunakan jenis huruf Arial dengan ukuran 25 piksel.

**Penjelasan:**

Variabel `elemen` digunakan untuk menyimpan hasil pemilihan paragraf berdasarkan `id="teks"`. Setelah itu, `fontSize` mengatur ukuran huruf menjadi 25 piksel dan `fontFamily` mengubah jenis huruf menjadi Arial.

### code snipet 4 – Mengubah Warna Latar Belakang

JavaScript juga dapat digunakan untuk mengganti warna latar belakang suatu elemen HTML dengan properti `backgroundColor`.

**Code:**

```html
<!DOCTYPE html>
<html>
<body>

<div id="kotak">
    Belajar Mengubah CSS
</div>

<script>
document.getElementById("kotak").style.backgroundColor = "yellow";
</script>

</body>
</html>
```

**Output:**

Sebuah kotak yang berisi tulisan "Belajar Mengubah CSS" akan ditampilkan dengan latar belakang berwarna kuning.

**Penjelasan:**

Elemen `div` dipilih berdasarkan `id="kotak"`. Kemudian, properti `backgroundColor` diatur menjadi `"yellow"`. Perintah tersebut membuat latar belakang elemen berubah menjadi kuning.

### code snipet 5 – Menyembunyikan dan Menampilkan Elemen

JavaScript dapat mengatur tampilan elemen HTML menggunakan properti `visibility`. Pada contoh berikut, tombol digunakan untuk menyembunyikan dan menampilkan kembali teks.

**Code:**

```html
<!DOCTYPE html>
<html>
<body>

<p id="teks">Ini adalah teks yang dapat disembunyikan.</p>

<button onclick="document.getElementById('teks').style.visibility='hidden'">
Hide Text
</button>

<button onclick="document.getElementById('teks').style.visibility='visible'">
Show Text
</button>

</body>
</html>
```

**Output:**

- Sebelum tombol ditekan: teks terlihat.
- Setelah tombol "Hide Text" ditekan: teks tidak terlihat, tetapi ruangnya tetap tersedia.
- Setelah tombol "Show Text" ditekan: teks muncul kembali.

**Penjelasan:**

Tombol pertama mengubah nilai `visibility` menjadi `"hidden"` sehingga teks tidak terlihat. Tombol kedua mengubahnya menjadi `"visible"` agar teks dapat ditampilkan kembali. Berbeda dengan `display: none`, penggunaan `visibility: hidden` tetap mempertahankan ruang yang ditempati elemen.

## Security and Privacy

Penggunaan JavaScript untuk mengubah CSS perlu memperhatikan keamanan dan privasi agar halaman web tetap berjalan dengan baik. Perubahan tampilan melalui DOM pada dasarnya tidak langsung mengakses atau mengirimkan informasi pribadi pengguna. Namun, penggunaan JavaScript yang tidak tepat dapat menimbulkan masalah keamanan.

Beberapa hal yang perlu diperhatikan adalah:

1. **Validasi Input:** Jika nilai CSS berasal dari masukan pengguna, data tersebut perlu diperiksa terlebih dahulu agar tidak menimbulkan perilaku yang tidak diinginkan.
2. **Menghindari Kode Tidak Terpercaya:** Jangan menjalankan kode JavaScript yang berasal dari sumber tidak dikenal karena dapat membahayakan halaman web.
3. **Penggunaan DOM yang Tepat:** Pastikan elemen yang akan diubah benar-benar tersedia sebelum JavaScript menjalankan perintah.
4. **Perlindungan Data Pribadi:** Hindari menampilkan informasi sensitif pengguna secara sembarangan pada halaman web.
5. **Pengelolaan Event:** Event seperti `onclick` harus digunakan sesuai kebutuhan agar tidak menimbulkan tindakan yang tidak diharapkan.

Dengan menerapkan praktik tersebut, penggunaan JavaScript untuk memodifikasi CSS dapat dilakukan secara lebih aman dan terkontrol.

## Technical Summary

Secara teknis, perubahan CSS menggunakan HTML DOM dilakukan dengan memilih elemen HTML terlebih dahulu, kemudian mengakses properti `style` untuk mengubah tampilannya.

Beberapa hal teknis yang perlu diketahui:

- `document.getElementById()` digunakan untuk memilih elemen berdasarkan `id`.
- `element.style.property` digunakan untuk membaca nilai gaya inline suatu elemen.
- `element.style.property = value` digunakan untuk mengatur nilai gaya inline.
- Properti CSS yang menggunakan tanda hubung (`-`) ditulis dengan format camelCase pada JavaScript.
- `onclick` merupakan salah satu event yang dapat digunakan untuk menjalankan perubahan CSS.
- `style.color` digunakan untuk mengubah warna teks.
- `style.backgroundColor` digunakan untuk mengubah warna latar belakang.
- `style.fontSize` digunakan untuk mengubah ukuran huruf.
- `style.fontFamily` digunakan untuk mengubah jenis huruf.
- `style.display` dan `style.visibility` dapat digunakan untuk mengatur tampilan elemen.

Properti `style` mengakses gaya inline pada elemen, bukan seluruh aturan CSS yang berasal dari stylesheet internal atau eksternal. Oleh karena itu, nilai yang ditetapkan melalui file CSS lain tidak selalu dapat dibaca menggunakan `element.style`. Untuk memperoleh gaya yang sedang diterapkan pada elemen, termasuk dari stylesheet, JavaScript dapat menggunakan `getComputedStyle()`.

## Specifications

Spesifikasi teknis dari HTML DOM – Changing CSS meliputi:

1. **Nama Teknologi:** HTML Document Object Model (DOM).
2. **Bahasa Pemrograman:** JavaScript.
3. **Fungsi Utama:** Mengubah gaya atau tampilan elemen HTML melalui JavaScript.
4. **Properti Utama:** `style`.
5. **Metode Pemilihan Elemen:** `document.getElementById()`.
6. **Bentuk Penulisan:** `document.getElementById("id").style.property = "value"`.
7. **Jenis Properti:** Warna, ukuran huruf, jenis font, latar belakang, visibilitas, dan tampilan elemen.
8. **Pemicu Perubahan:** Dapat dijalankan secara langsung melalui script atau berdasarkan event seperti `onclick`.
9. **Standar DOM:** Menggunakan antarmuka DOM yang diterapkan oleh browser untuk mengakses dan memodifikasi dokumen HTML.
10. **Hasil Penggunaan:** Tampilan halaman web dapat berubah secara dinamis tanpa harus memuat ulang seluruh halaman.

## Compability

Properti `element.style` merupakan bagian dari HTML DOM dan didukung oleh berbagai browser. Berdasarkan dokumentasi W3Schools mengenai HTML DOM Style Object, fitur ini tersedia pada browser modern dan juga didukung oleh Internet Explorer versi 9–11.

| Browser | Dukungan `element.style` |
|---|---|
| Google Chrome | Didukung |
| Microsoft Edge | Didukung |
| Mozilla Firefox | Didukung |
| Safari | Didukung |
| Opera | Didukung |
| Internet Explorer 9–11 | Didukung |

Kompatibilitas tersebut menunjukkan bahwa JavaScript dapat digunakan untuk mengubah CSS pada berbagai browser. Meskipun demikian, tampilan akhir dapat berbeda bergantung pada dukungan properti CSS tertentu dan versi browser yang digunakan.

## Reference

Ecma International. (2026). *ECMAScript language specification*. https://www.ecma-international.org/publications-and-standards/standards/ecma-262/

W3Schools. (n.d.). *HTML DOM - Changing CSS*. https://www.w3schools.com/js/js_htmldom_css.asp

W3Schools. (n.d.). *HTML DOM style property*. https://www.w3schools.com/jsref/prop_html_style.asp
