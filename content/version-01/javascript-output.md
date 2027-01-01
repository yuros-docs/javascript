---
date: 2026-12-29T13:07:00+07:00
title: "JavaScript Output"
group: "JavaScript"
sorts: 125
terms: "programming"
owner: Sarah Nabila Ramadhanti
description: "Documentation of JavaScript output methods for displaying data within HTML elements, documents, alert boxes, the browser console, and for printing pages."
---

## General
JavaScript tidak memiliki fungsi bawaan untuk mencetak atau menampilkan data secara langsung tanpa antarmuka host, sehingga di lingkungan *browser* data ditampilkan melalui berbagai mekanisme output. Metode utamanya meliputi penulisan ke elemen HTML (`innerHTML` atau `innerText`), penulisan ke output HTML (`document.write()`), kotak dialog (`window.alert()`), konsol *browser* (`console.log()`), serta pencetakan halaman melalui `window.print()`.

## Attribute
Berikut adalah atribut dan properti/metode utama yang muncul pada contoh dokumentasi JavaScript Output:
- **`id`**: Atribut HTML untuk mengidentifikasi elemen target (misalnya `id="demo"`) agar dapat diakses oleh `document.getElementById(id)`.
- **`type="button"`**: Atribut HTML yang menentukan tipe tombol agar tidak memicu perilaku submit bawaan form.
- **`onclick`**: Event handler HTML untuk menjalankan kode JavaScript saat tombol diklik (misalnya `document.write(5 + 6)` atau `window.print()`).
- **`innerHTML`**: Properti DOM untuk membaca atau mengubah konten HTML (termasuk tag) di dalam elemen.
- **`innerText`**: Properti DOM untuk mengubah teks di dalam elemen HTML.

## Example
Berikut adalah 5 contoh kode berbeda yang diambil dari tangkapan layar tutorial JavaScript Output di W3Schools:

### Code snippet 1
Mengubah konten HTML di dalam elemen `<p id="demo"></p>` menggunakan properti `innerHTML`.

```html
<!DOCTYPE html>
<html>
<body>

<h1>My First Web Page</h1>
<p>My First Paragraph</p>

<p id="demo"></p>

<script>
document.getElementById("demo").innerHTML = "<h2>Hello World</h2>";
</script>

</body>
</html>
```

### Code snippet 2
Mengubah teks di dalam elemen HTML menggunakan properti `innerText`.

```html
<!DOCTYPE html>
<html>
<body>

<h1>My First Web Page</h1>
<p>My First Paragraph</p>

<p id="demo"></p>

<script>
document.getElementById("demo").innerText = "Hello World";
</script>

</body>
</html>
```

### Code snippet 3
Menampilkan hasil perhitungan ke output HTML saat pengujian menggunakan `document.write()`.

```html
<!DOCTYPE html>
<html>
<body>

<h1>My First Web Page</h1>
<p>My first paragraph.</p>

<script>
document.write(5 + 6);
</script>

</body>
</html>
```

### Code snippet 4
Menampilkan kotak dialog peringatan (*alert box*) menggunakan `window.alert()`.

```html
<!DOCTYPE html>
<html>
<body>

<h1>My First Web Page</h1>
<p>My first paragraph.</p>

<script>
window.alert(5 + 6);
</script>

</body>
</html>
```

### Code snippet 5
Menampilkan data ke konsol *browser* untuk keperluan *debugging* menggunakan `console.log()`.

```html
<!DOCTYPE html>
<html>
<body>

<script>
console.log(5 + 6);
</script>

</body>
</html>
```

## Security and Privacy
Penggunaan `innerHTML` dengan data yang berasal dari input pengguna berisiko memicu *Cross-Site Scripting* (XSS) karena markup HTML ikut diinterpretasikan; `innerText` lebih aman untuk teks polos. Pemanggilan `document.write()` setelah dokumen selesai dimuat dapat menimpa seluruh dokumen yang ada, sehingga disarankan hanya untuk pengujian. Selain itu, `console.log()` dapat mengekspos data sensitif ke pengguna yang membuka *Developer Tools*, sedangkan `window.alert()` bersifat *blocking* dan `window.print()` bergantung pada dialog cetak *browser*.

## Technical Summary
Akses elemen DOM dilakukan melalui `document.getElementById(id)` sebelum memodifikasi `innerHTML` atau `innerText`. Objek `window` merupakan objek cakupan global di JavaScript, sehingga pemanggilan metode global seperti `alert()` dapat ditulis tanpa prefiks `window.`. Untuk pencetakan, `window.print()` adalah satu-satunya mekanisme pencetakan jendela aktif yang tersedia di *browser*.

## Spesifications
- **Bahasa**: JavaScript (dijalankan di dalam dokumen HTML5)
- **API DOM / Browser**: `document.getElementById`, `innerHTML`, `innerText`, `document.write`, `window.alert`, `console.log`, `window.print`
- **Konteks Eksekusi**: Inline `<script>` dan event handler HTML (`onclick`)
- **Kebutuhan Perangkat Keras**: Tidak ada akses langsung ke perangkat output selain dialog cetak *browser*.

## Compability
Berikut adalah kompatibilitas mekanisme output JavaScript dengan teknologi web terkait:

| Teknologi / Komponen | Status Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| HTML5 DOM (`getElementById`, `innerHTML`, `innerText`) | Kompatibel | Membutuhkan atribut `id` pada elemen target untuk manipulasi konten |
| Event HTML (`onclick`) | Kompatibel | Mendukung pemanggilan `document.write()` maupun `window.print()` saat diklik |
| Browser Global Scope (`window`) | Kompatibel | Metode seperti `alert()` dan `print()` berada pada objek global `window` |
| Browser Developer Console | Kompatibel | Menerima keluaran *debugging* melalui `console.log()` |
| Perangkat Output Langsung (Printer Hardware API) | Tidak Didukung Langsung | JavaScript tidak memiliki objek/metode cetak perangkat keras langsung |

## Reference
- W3Schools. (n.d.). JavaScript output. W3Schools Online Web Tutorials. https://www.w3schools.com/js/js_output.asp
- MDN Web Docs. (n.d.). Element: innerHTML property. Mozilla. https://developer.mozilla.org/en-US/docs/Web/API/Element/innerHTML
