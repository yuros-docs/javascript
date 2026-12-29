---
date: 2026-12-26T04:33:00+07:00
title: "JS jQuery"
group: "javascript"
sorts: 324 
terms: "programming"
owner: Noya Shafana Meshia Ave
description: "Documentation of DOM manipulation with jQuery: append, remove, val, text, attr, and toggleClass."

---

## General

Dokumentasi ini menjelaskan penggunaan pustaka jQuery untuk memanipulasi Document Object Model (DOM) pada halaman web. Materi mencakup penambahan dan penghapusan elemen, pengambilan nilai input, pengubahan teks, pengaturan atribut HTML, serta perubahan kelas CSS melalui metode jQuery.

## Attribute

- **Judul:** JavaScript jQuery
- **Bahasa:** JavaScript
- **Pustaka:** jQuery 3.7.1
- **Topik:** Manipulasi DOM menggunakan jQuery
- **Metode:** append(), remove(), val(), text(), attr(), dan toggleClass()
- **Selector:** $()
- **Output:** Perubahan elemen HTML melalui interaksi pengguna.
- **Penulis:** Noya Shafana Meshia Ave
- **Tanggal:** 26 Desember 2026

## Example

Latihan 1–5 berikut menunjukkan penerapan jQuery untuk memanipulasi elemen HTML.

**Persiapan HTML dan jQuery:**

```html
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <title>Latihan jQuery</title>
    <script src="https://code.jquery.com/jquery-3.7.1.min.js"></script>
    <style>
        .merah {
            color: red;
        }
    </style>
</head>
<body>

    <ul id="buah">
        <li>Apel</li>
        <li>Jeruk</li>
    </ul>

    <input type="text" id="nama" value="Noya">
    <p id="hasil"></p>

    <a id="tautan" href="#">Tautan awal</a>
    <p id="teks">Contoh perubahan warna teks.</p>

    <button id="tambah">Tambah</button>
    <button id="hapus">Hapus</button>
    <button id="tampil">Tampilkan</button>
    <button id="ganti">Ganti Tautan</button>
    <button id="warna">Ubah Warna</button>

</body>
</html>
```

### Code Snippet 1: append()

```javascript
$("#tambah").click(function() {
    $("#buah").append("<li>Mangga</li>");
});
```

**Output:**

```text
Daftar sebelum:
Apel
Jeruk

Daftar setelah tombol Tambah diklik:
Apel
Jeruk
Mangga
```

### Code Snippet 2: remove()

```javascript
$("#hapus").click(function() {
    $("#buah li:last").remove();
});
```

**Output:**

```text
Daftar sebelum:
Apel
Jeruk

Daftar setelah tombol Hapus diklik:
Apel
```

### Code Snippet 3: val() dan text()

```javascript
$("#tampil").click(function() {
    $("#hasil").text("Halo, " + $("#nama").val());
});
```

**Output:**

```text
Halo, Noya
```

### Code Snippet 4: attr() dan text()

```javascript
$("#ganti").click(function() {
    $("#tautan")
        .attr("href", "https://www.w3schools.com")
        .text("Buka W3Schools");
});
```

**Output:**

```text
Teks tautan: Buka W3Schools
Alamat tautan: https://www.w3schools.com
```

### Code Snippet 5: toggleClass()

```javascript
$("#warna").click(function() {
    $("#teks").toggleClass("merah");
});
```

**Output:**

```text
Sebelum tombol diklik:
Teks berwarna hitam.

Setelah tombol diklik:
Teks berwarna merah.

Setelah tombol diklik kembali:
Teks berwarna hitam.
```

## Security and Privacy

- Hindari memasukkan string HTML yang berasal dari input pengguna secara langsung ke dalam append() karena dapat menimbulkan risiko Cross-Site Scripting (XSS).
- Gunakan text() untuk menampilkan teks dari input pengguna agar tidak diproses sebagai HTML.
- Pastikan pustaka jQuery dimuat dari sumber yang tepercaya.
- Periksa nilai dan sumber data sebelum menggunakannya untuk mengubah atribut elemen HTML.
- Gunakan versi jQuery yang masih mendapatkan dukungan keamanan dan pemeliharaan.

## Technical Summary

- **Selector `$()`**: Memilih elemen HTML berdasarkan ID, class, atau selector lainnya.
- **`append()`**: Menambahkan elemen atau konten pada bagian akhir elemen yang dipilih.
- **`remove()`**: Menghapus elemen beserta kontennya dari DOM.
- **`val()`**: Mengambil atau mengatur nilai elemen formulir seperti input.
- **`text()`**: Mengambil atau mengatur konten teks suatu elemen.
- **`attr()`**: Mengambil atau mengubah nilai atribut HTML.
- **`toggleClass()`**: Menambahkan kelas CSS jika belum ada dan menghapusnya jika sudah ada.
- **`click()`**: Menjalankan fungsi ketika elemen diklik.
- **Method Chaining**: Menggabungkan beberapa metode jQuery dalam satu rangkaian pemanggilan.

## Specifications

- **Bahasa pemrograman:** JavaScript
- **Pustaka:** jQuery 3.7.1
- **Lingkungan:** Browser yang mendukung JavaScript dan DOM
- **Integrasi:** HTML, CSS, dan jQuery
- **Pemuatan pustaka:** Menggunakan CDN jQuery sebelum kode JavaScript dijalankan.
- **Interaksi:** Event click untuk menjalankan manipulasi DOM.

## Compatibility

| Teknologi/Versi | Status | Catatan |
|---|---|---|
| jQuery 3.7.1 | Kompatibel | Versi pustaka yang digunakan dalam latihan. |
| Google Chrome | Kompatibel | Mendukung jQuery dan DOM modern. |
| Mozilla Firefox | Kompatibel | Mendukung jQuery dan DOM modern. |
| Safari | Kompatibel | Mendukung jQuery dan DOM modern. |
| Microsoft Edge | Kompatibel | Mendukung jQuery dan DOM modern. |
| Browser lama | Bergantung versi | Dukungan dapat berbeda sesuai kemampuan browser. |

## Reference

- jQuery Foundation. (n.d.). *jQuery API documentation*. https://api.jquery.com/
- W3Schools. (n.d.). *jQuery HTML*. https://www.w3schools.com/js/js_jquery_dom.asp
