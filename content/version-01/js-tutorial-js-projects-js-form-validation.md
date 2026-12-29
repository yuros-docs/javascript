---
date: 2026-12-29T02:37:00+07:00
title: "JavaScript Form Validation Project"
group: "JavaScript"
sorts: 128
terms: "programing"
owner: Pajrian Dzaky Ramadhan
description: "Proyek validasi formulir pendaftaran menggunakan HTML, CSS, dan JavaScript dengan memanfaatkan *event* `submit`, `preventDefault()`, serta fungsi validasi untuk setiap kolom."
---

## General
Proyek ini membuat formulir pendaftaran yang menampilkan pesan error di bawah tiap kolom dan tidak terkirim sebelum semua isian benar. Yang dipelajari: memvalidasi kolom, mencegah pengiriman, menampilkan pesan error, serta memeriksa aturan email dan kata sandi.

**Langkah 1, HTML:** buat formulir berisi empat kolom (nama, email, kata sandi, konfirmasi), tombol kirim, tempat pesan error di bawah tiap kolom, dan tempat hasil akhir.

**Langkah 2, CSS:** atur ukuran input, warna merah untuk error, hijau untuk berhasil, dan jarak antarkolom.

**Langkah 3, JavaScript dasar:** ambil tiap elemen dengan `getElementById`, buat fungsi untuk menampilkan dan menghapus error, buat `validateForm()`, lalu tangani event `submit`. `event.preventDefault()` mencegah halaman dimuat ulang. Hasil lama dikosongkan, lalu ditampilkan pesan valid atau minta diperbaiki.

**Langkah 4, aturan tiap kolom:**
| Kolom | Aturan |
|---|---|
| Nama | Minimal 2 karakter (spasi tepi dibuang) |
| Email | Sesuai pola `teks@domain.akhiran` |
| Kata sandi | Minimal 8 karakter |
| Konfirmasi | Tidak boleh kosong dan harus sama dengan kata sandi |

Formulir valid hanya jika keempatnya lolos.

**Kesalahan umum:** lupa `preventDefault()`, tidak memangkas spasi input, dan memakai `innerHTML` untuk masukan pengguna.

**Latihan:** wajibkan angka pada kata sandi, validasi saat pengguna mengetik (event `input`), dan beri pesan hijau pada kolom yang valid.

**Tantangan tambahan:** indikator kekuatan kata sandi (lemah, sedang, kuat), tombol kirim nonaktif sampai semua valid, dan tombol tampilkan/sembunyikan kata sandi.

## Attributes
| Bagian | Fungsi |
|---|---|
| `id` | Penghubung HTML dengan JavaScript |
| `type="password"` | Menyamarkan isian |
| `placeholder` | Petunjuk isian |
| `value`, `trim()` | Mengambil isi dan membuang spasi tepi |

## Example
**1. Kolom beserta tempat error**
```html
<form id="daftar">
  <input id="nama" type="text" placeholder="Nama">
  <p id="namaError" class="error"></p>
  <button type="submit">Daftar</button>
</form>
```
**2. Validasi nama**
```javascript
function cekNama() {
  const nama = document.getElementById("nama").value.trim();
  const pesan = nama.length < 2 ? "Nama minimal 2 karakter." : "";
  document.getElementById("namaError").textContent = pesan;
  return pesan === "";
}
```
**3. Mencegah pengiriman**
```javascript
document.getElementById("daftar").addEventListener("submit", (e) => {
  e.preventDefault();
  if (cekNama()) console.log("Valid");
});
```
**4. Memeriksa email**
```javascript
const emailValid = (s) => /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(s.trim());
```
**5. Kata sandi dan konfirmasi**
```javascript
function cekSandi(sandi, ulang) {
  if (sandi.length < 8) return "Minimal 8 karakter.";
  if (!/\d/.test(sandi)) return "Harus ada angka.";
  if (sandi !== ulang) return "Konfirmasi tidak sama.";
  return "";
}
```

## Security dan Privacy
Validasi di browser hanya membantu pengguna dan bisa dilewati, jadi server wajib memvalidasi ulang. Gunakan `textContent` untuk menampilkan teks agar aman dari penyisipan skrip (XSS). Kirim data lewat HTTPS dan jangan mencatat kata sandi di log.

## Technical Summary
Event `submit` + `preventDefault()` + satu fungsi validasi per kolom.

## Specification
Kata sandi minimal 8 karakter, nama minimal 2 karakter, email mengikuti pola sederhana.

## Compatibility
HTML, CSS, dan DOM standar di browser modern.

## Referensi
W3Schools, *JavaScript Form Validation Project*: https://www.w3schools.com/js/js_project_form_validation.asp
