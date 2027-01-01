---
date: 2026-12-29T00:07:00+07:00
title: "JavaScript HTML DOM - Changing HTML"
group: "JavaScript"
sorts: 53
terms: "programing"
owner: Ahmad Haikal Farrih
description: "Explanation of how to dynamically change HTML element content and attributes using JavaScript HTML DOM."
---

## General

JavaScript HTML DOM memungkinkan pengembang untuk memodifikasi isi maupun atribut dari elemen HTML secara dinamis setelah halaman dimuat. Perubahan konten teks atau struktur HTML di dalam suatu elemen umumnya dilakukan menggunakan properti `innerHTML`.

Selain konten, nilai atribut pada elemen HTML (seperti `src`, `href`, atau `class`) juga dapat diubah langsung melalui properti objek elemen tersebut. Dengan mekanisme ini, tampilan halaman web dapat diperbarui secara interaktif berdasarkan aksi pengguna atau kondisi tertentu tanpa perlu memuat ulang seluruh halaman.

## Attribute

* **`innerHTML`**: Properti untuk membaca atau mengubah konten HTML di dalam suatu elemen.
* **Atribut Elemen**: Dapat diubah secara langsung menggunakan sintaks `element.attribute = newValue`.
* **`document.write()`**: Metode untuk menulis keluaran langsung ke aliran dokumen HTML (tidak disarankan dipanggil setelah dokumen selesai dimuat karena akan menimpa seluruh halaman).

## Example

### code snipet 1

Mengubah teks sambutan di dalam elemen paragraf berdasarkan nama pengguna.

```html
<p id="welcome">Selamat datang, Pengunjung.</p>

<script>
document.getElementById("welcome").innerHTML = "Selamat datang, Haikal!";
</script>
```

**Output:**
Teks pada paragraf berubah menjadi: `Selamat datang, Haikal!`

### code snipet 2

Memperbarui status tombol setelah diklik menggunakan fungsi JavaScript.

```html
<button id="btnStatus" onclick="ubahStatus()">Belum Selesai</button>

<script>
function ubahStatus() {
  document.getElementById("btnStatus").innerHTML = "Sudah Selesai";
}
</script>
```

**Output:**
Saat tombol diklik, label tombol berubah dari `Belum Selesai` menjadi `Sudah Selesai`.

### code snipet 3

Mengganti tautan tujuan (`href`) dan teks pada elemen `<a>`.

```html
<a id="repoLink" href="https://example.com">Kunjungi Situs Lama</a>

<script>
const link = document.getElementById("repoLink");
link.href = "https://github.com";
link.innerHTML = "Buka GitHub";
</script>
```

**Output:**
Tautan berubah mengarah ke `https://github.com` dengan teks `Buka GitHub`.

### code snipet 4

Mengubah sumber gambar (`src`) dan teks alternatif (`alt`) secara dinamis.

```html
<img id="iconStatus" src="offline.png" alt="Status Offline">

<script>
const img = document.getElementById("iconStatus");
img.src = "online.png";
img.alt = "Status Online";
</script>
```

**Output:**
Atribut gambar berubah menjadi `src="online.png"` dan `alt="Status Online"`.

### code snipet 5

Menampilkan waktu login saat ini ke dalam elemen `<span>`.

```html
<p>Waktu akses: <span id="accessTime"></span></p>

<script>
const sekarang = new Date().toLocaleTimeString();
document.getElementById("accessTime").innerHTML = sekarang;
</script>
```

**Output:**
Menampilkan teks waktu akses sesuai jam lokal perangkat (contoh: `Waktu akses: 00.07.00`).

## Security and Privacy

Penggunaan `innerHTML` dengan data masukan dari pengguna tanpa sanitasi berisiko menimbulkan celah keamanan *Cross-Site Scripting* (XSS).

## Technical Summary

DOM merepresentasikan dokumen HTML sebagai struktur pohon (*tree*) objek, sehingga JavaScript dapat mengakses simpul (*node*) elemen tertentu dan memperbarui properti konten atau atributnya secara langsung di sisi klien (*client-side*).

## Spesifications

* Bagian dari standar W3C Document Object Model (DOM) pada *web browser*.
* Sintaks standar JavaScript (ECMAScript).

## Compability

| Teknologi | Status | Keterangan |
| :--- | :--- | :--- |
| Modern Web Browsers | Kompatibel | Didukung penuh oleh Chrome, Firefox, Edge, dan Safari. |

## Reference

* W3Schools. (n.d.). *JavaScript HTML DOM - Changing HTML*. Diakses pada 29 Desember 2026, dari https://www.w3schools.com/js/js_htmldom_html.asp
