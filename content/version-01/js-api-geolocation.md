---
date: 2026-12-29T09:03:00+07:00
title: "Web Geolocation API"
group: "web-api"
sorts: 2
terms: "programing"
owner: Rizziq Akbar
description: "Documentation for the HTML Geolocation API, covering getCurrentPosition(), watchPosition(), clearWatch(), error handling, coordinate properties, and HTTPS secure context requirements."
---

## General
Web Geolocation API (`navigator.geolocation`) digunakan untuk mengambil posisi geografis pengguna setelah memperoleh persetujuan eksplisit. API ini hanya berfungsi pada konteks aman (*secure context*) seperti HTTPS, sehingga jawaban untuk latihan (*On which pages does the Geolocation API work?*) adalah **Only on secure contexts, such as HTTPS**.

Metode utamanya meliputi `getCurrentPosition()` untuk mengambil lokasi sekali, `watchPosition()` untuk memantau perubahan lokasi secara berkelanjutan, dan `clearWatch()` untuk menghentikan pemantauan.

## Attribute

| Anggota / Kode | Kategori | Deskripsi |
| :--- | :--- | :--- |
| `getCurrentPosition(success, error?, options?)` | Method | Mengambil posisi geografis pengguna saat ini. |
| `watchPosition(success, error?, options?)` | Method | Memantau posisi secara berkelanjutan dan mengembalikan ID *watch*. |
| `clearWatch(watchId)` | Method | Menghentikan pemantauan yang dimulai oleh `watchPosition()`. |
| `coords.latitude` | Property | Garis lintang dalam angka desimal (selalu dikembalikan). |
| `coords.longitude` | Property | Garis bujur dalam angka desimal (selalu dikembalikan). |
| `coords.accuracy` | Property | Tingkat akurasi posisi (selalu dikembalikan). |
| `coords.altitude` | Property | Ketinggian dalam meter di atas permukaan laut (jika tersedia). |
| `coords.altitudeAccuracy` | Property | Akurasi ketinggian (jika tersedia). |
| `coords.heading` | Property | Arah hadap dalam derajat searah jarum jam dari Utara (jika tersedia). |
| `coords.speed` | Property | Kecepatan dalam meter per detik (jika tersedia). |
| `timestamp` | Property | Waktu/tanggal respons posisi (jika tersedia). |
| `PERMISSION_DENIED` | Error code | Pengguna menolak izin akses lokasi. |
| `POSITION_UNAVAILABLE` | Error code | Informasi lokasi tidak tersedia. |
| `TIMEOUT` | Error code | Permintaan lokasi melewati batas waktu. |
| `UNKNOWN_ERROR` | Error code | Kesalahan tidak diketahui. |

## Example

### 1. Mengambil Posisi Sekali dengan `getCurrentPosition()`
Memeriksa dukungan `navigator.geolocation` lalu menampilkan `latitude` dan `longitude`.

```html
<p id="demo"></p>
<script>
const x = document.getElementById("demo");

function getLocation() {
  if (navigator.geolocation) {
    navigator.geolocation.getCurrentPosition(showPosition);
  } else {
    x.textContent = "Geolocation is not supported by this browser.";
  }
}

function showPosition(position)
