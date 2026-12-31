---
date: 2026-12-28T16:55:00+07:00
title: "AJAX Introduction"
group: "JavaScript"
sorts: 8
terms: "programming"
owner: "Firsya Faridah"
description: "An introduction to AJAX for exchanging data with a server without reloading the page."
---

## General

AJAX bukan bahasa pemrograman, melainkan teknik yang menggabungkan `XMLHttpRequest`, JavaScript, dan HTML DOM. Walaupun namanya menyebut XML, datanya juga bisa berupa teks biasa atau JSON.

Dengan AJAX, halaman web dapat:

- mengambil data dari server setelah halaman dimuat,
- memperbarui sebagian halaman tanpa memuat ulang,
- mengirim data ke server di latar belakang.

### Cara kerja

1. Terjadi sebuah kejadian, misalnya tombol diklik.
2. JavaScript membuat objek `XMLHttpRequest`.
3. Permintaan dikirim ke server.
4. Server memproses permintaan.
5. Server mengirim balasan.
6. JavaScript membaca balasan tersebut.
7. JavaScript memperbarui halaman.

Browser modern juga menyediakan Fetch API yang lebih sederhana.

### Contoh dari W3Schools (Diadaptasi)

```html
<div id="hasil">Teks awal</div>
<button onclick="muatData()">Ambil data</button>
```

```javascript
function muatData() {
  const xhttp = new XMLHttpRequest();
  xhttp.onload = function () {
    document.getElementById("hasil").innerHTML = this.responseText;
  };
  xhttp.open("GET", "ajax_info.txt", true);
  xhttp.send();
}
```

Hasil: isi `ajax_info.txt` menggantikan teks awal tanpa memuat ulang halaman.

## Attribute

- Objek utama: `XMLHttpRequest`
- Method: `open()`, `send()`
- Properti: `onload`, `status`, `responseText`
- Tingkat materi: menengah

## Example

Semua contoh memakai `<div id="hasil"></div>` dan harus dijalankan lewat web server, bukan dengan membuka file langsung.

### Code snippet 1: Menampilkan isi file teks

```javascript
const xhttp = new XMLHttpRequest();
xhttp.onload = function () {
  document.getElementById("hasil").textContent = this.responseText;
};
xhttp.open("GET", "pengumuman.txt");
xhttp.send();
```

Hasil: isi `pengumuman.txt` tampil di halaman.

### Code snippet 2: Mengecek status

```javascript
const xhttp = new XMLHttpRequest();
xhttp.onload = function () {
  const pesan = this.status === 200 ? this.responseText : "Gagal: " + this.status;
  document.getElementById("hasil").textContent = pesan;
};
xhttp.open("GET", "data.txt");
xhttp.send();
```

Hasil: menampilkan data, atau kode status jika gagal.

### Code snippet 3: Membaca JSON

```javascript
const xhttp = new XMLHttpRequest();
xhttp.onload = function () {
  const siswa = JSON.parse(this.responseText);
  document.getElementById("hasil").textContent = siswa.nama;
};
xhttp.open("GET", "siswa.json");
xhttp.send();
```

Hasil: menampilkan `nama` dari file `siswa.json`.

### Code snippet 4: Memakai Fetch API

```javascript
fetch("pengumuman.txt")
  .then(function (respons) {
    return respons.text();
  })
  .then(function (teks) {
    document.getElementById("hasil").textContent = teks;
  });
```

Hasil: sama seperti contoh pertama, dengan penulisan lebih ringkas.

### Code snippet 5: Mengirim data

```javascript
fetch("/simpan", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ nama: "Budi" })
}).then(function (respons) {
  document.getElementById("hasil").textContent = "Status: " + respons.status;
});
```

Hasil: menampilkan status balasan. Server harus menyediakan alamat `/simpan`.

## Security and Privacy

Gunakan HTTPS untuk data sensitif dan validasi data di server. Untuk menampilkan data dari luar, pakai `textContent` agar tidak dijalankan sebagai HTML (risiko XSS).

## Technical Summary

- Permintaan AJAX umumnya berjalan secara asinkron.
- Permintaan ke domain lain dibatasi oleh aturan CORS.

## Spesifications

`XMLHttpRequest` diatur dalam XMLHttpRequest Standard, sedangkan Fetch diatur dalam Fetch Standard.

## Compability

| Chrome | Didukung |
| Edge | Didukung |
| Firefox | Didukung |
| Safari | Didukung |
| Internet Explorer | `XMLHttpRequest` didukung, Fetch tidak didukung |

## Reference

- W3Schools. (n.d.). *AJAX introduction*. Retrieved December 28, 2026, from https://www.w3schools.com/js/js_ajax_intro.asp
