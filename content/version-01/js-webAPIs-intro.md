---
date: 2026-12-29T19:31:00+07:00
title: "JavaScript Web APIs Intro"
group: "JavaScript"
sorts: 212 
terms: "Programing"
owner: "Annisa Salsabila"
description: "An introduction to Web APIs in JavaScript, their types, and examples of their use"
---

## General
### Web API
Api merupakan singkatan dari Application Programming Interface. Web API yaitu antarmuka pemograman aplikasi yang digunakan dalam pengembangan web. Browser API berfungsi untuk menambahkan atau memperluas kemampuan yang dimiliki oleh browser. Sementara itu, Server API digunakanuntuk menambahkan atau memperluas fungsi pada server web.
### Browser API
Setiap browser memiliki serangkaian Web API bawaan yang dapat membantu menjalankan berbagai proses kompleks serta mempermudah akses terhadap data.  
Sebagai contoh, API Geolocation dapat mengembalikan koordinat lokasi browser berada.  
Contoh: Dapatkan garis lintang dan garis bujur dari posisi pengguna.  
<button onclick="getLocation()">Try It</button>
<p id="demo"></p>
<script>
const myElement = document.getElementById("demo");
function getLocation() {
  if (navigator.geolocation) {
    navigator.geolocation.getCurrentPosition(showPosition);
  } else {
    myElement.innerHTML = "Geolocation is not supported by this browser.";
  }
}
function showPosition(position) {
  myElement.innerHTML = "Latitude: " + position.coords.latitude +
  "<br>Longitude: " + position.coords.longitude;
}
</script>

### API Pihak Ketiga
Api pihak ketiga merupakan API yang tidaktersedia secara langsung di dalam browser.  
Untuk menggunakannya, pengembang perlu memperoleh atau mengintegrasikan kode API dari penyedia layanan terkait.  
Contohnya
* YouTube API = Memungkinkan pengembang menampilkan video YouTube pada situs web.
* Twitter API = Memungkinkan Pengembang menampilkan unggahan atau Tweet pada situs web. 
* Facebook API = Memungkinkan pengembang menampilkan informasi dari Facebook pada situs web.

## Attribute
| API / Objek | Fungsi |
|---|---|
| `navigator.geolocation` | Mengakses fitur lokasi pengguna melalui browser. |
| `navigator.clipboard` | Mengakses fasilitas clipboard untuk menyalin dan membaca teks. |
| `localStorage` | Menyimpan data pada browser agar tetap tersedia setelah halaman dimuat ulang. |
| `sessionStorage` | Menyimpan data selama sesi halaman berlangsung. |
| `fetch()` | Mengirim permintaan HTTP dan mengambil sumber daya dari server. |
| `document` | Mengakses dan mengelola elemen dalam dokumen HTML. |
| `window.history` | Mengakses dan mengelola riwayat navigasi browser. |

## Example
### Code Snippet 1
<input type="text" id="nama" placeholder="Masukkan nama">
<button onclick="simpanNama()">Simpan</button>
<button onclick="tampilkanNama()">Tampilkan</button>
<p id="hasil"></p>
<script>
function simpanNama() {
    let nama = document.getElementById("nama").value;
    localStorage.setItem("username", nama);
    alert("Nama berhasil disimpan!");
}
function tampilkanNama() {
    let nama = localStorage.getItem("username");
    document.getElementById("hasil").innerHTML =
        nama || "Belum ada nama yang disimpan.";
}
</script>

### Code Snippet 2
<p id="teks">Selamar Datang</p>
<button onclick="salinTeks()">Salin Teks</button>
<script>
function salinTeks() {
    let teks = document.getElementById("teks").innerText;
    navigator.clipboard.writeText(teks)
        .then(function() {
            alert("Teks berhasil disalin!");
        })
        .catch(function() {
            alert("Gagal menyalin teks.");
        });
}
</script>

### Code Snippet 3
<button onclick="ambilData()">Ambil Data</button>
<p id="hasil"></p>
<script>
function ambilData() {
  fetch("https://jsonplaceholder.typicode.com/users/1")
    .then(function(response) {
      return response.json();
    })
    .then(function(data) {
      document.getElementById("hasil").innerHTML =
        "Nama: " + data.name +
        "<br>Email: " + data.email;
    })
    .catch(function(error) {
      console.log("Terjadi kesalahan:", error);
    });
}
</script>

### Code Snippet 4
<button onclick="simpanData()">Simpan Nama</button>
<button onclick="tampilkanData()">Tampilkan Nama</button>
<p id="hasil"></p>

<script>
function simpanData() {
  localStorage.setItem("nama", "Laura");
}

function tampilkanData() {
  document.getElementById("hasil").innerHTML =
    localStorage.getItem("nama");
}
</script>

### Code Snippet 5
<button onclick="kembali()">Kembali ke Halaman Sebelumnya</button>

<script>
function kembali() {
  window.history.back();
}
</script>

## Technical Summary
### API yang paling penting 
 API yang memiliki peran penting dalam pengembangan HTML/JavaScript adalah:
 * API DOM untuk dokumen HTML dan XML
 * API Fetch untuk jaringan
 * API Web Storage untuk data sisi klien
 Ketiga API ini sangat mendasar bagi hampir semua pengembangan web modern.
### API DOM
DOM (Document Object Model) adalah API inti untuk dokumen HTML dan XML. DOM menyediakan representasi terstruktur dari sebuah halaman web yang memungkinkan JavaScript dapat mengakses dan mengubah elemen, atribut, serta konten halaman secara dinamis sehingga menciptakan antar muka pengguna yang interaktif.
### API Fetch
API Fetch merupakan standar modern yang digunakan untuk mengirim permintaan ke server melalui jaringan dan mengambil berbagai sumber daya, seperti data dari data base atau layanan pihak ketiga. API ini menawarkan cara yang lebih fleksibel dan andal dibandingkan metode sebelumnya, seperti XMLHttRequest.
### Web Storage API
Web Storage API menyediakan fasilitas untuk menyimpan data dalam bentuk pasangan key/value melalui `localStorage` dan `sessionStorage`. Penyimpanan ini lebih praktis dibandingkan penggunaan cookies serta memungkinkan data tetap tersimpan setelah halaman dimuat ulang atau selama sesi tertentu.
### History API 
History API memungkinkan pengembangan mengelola riwayat navigasi pada browser. API ini dapat digunakan oleh aplikasi Single Page Application (SPA) untuk mengubah URL dan memberikan pengalaman berpindah halaman tanpa harus memuat ulang seluruh halaman web.

## Specifications
| Komponen | Keterangan |
|---|---|
| Bahasa Pemrograman | JavaScript |
| Konsep Utama | Web APIs |
| Jenis Web API | Browser API dan Server API |
| API Eksternal | Third-Party API |
| API Dokumen | DOM API |
| API Jaringan | Fetch API |
| API Penyimpanan | Web Storage API |
| API Navigasi | History API |
| API Lokasi | Geolocation API |
| API Clipboard | Clipboard API |
| Metode Penyimpanan | `localStorage.setItem()`, `localStorage.getItem()` |
| Metode Permintaan Data | `fetch()` |
| Metode Navigasi | `window.history.back()` |
| Format Penyimpanan | Key/Value |
| Penggunaan Utama | Mengakses fitur browser, mengelola dokumen, menyimpan data, dan berkomunikasi dengan server |

## Compatibility
| API / Fitur | Kompatibilitas |
|---|---|
| Browser API | Bergantung pada fitur dan dukungan masing-masing browser. |
| Geolocation API | Didukung browser modern yang menyediakan fitur geolocation dan memerlukan izin pengguna. |
| DOM API | Didukung oleh browser modern untuk mengakses dan mengelola dokumen HTML dan XML. |
| Fetch API | Didukung oleh browser modern untuk melakukan permintaan jaringan. |
| Web Storage API | Didukung browser modern melalui `localStorage` dan `sessionStorage`. |
| Clipboard API | Didukung browser modern tertentu dan umumnya memerlukan secure context serta izin yang sesuai. |
| History API | Didukung browser modern untuk mengelola riwayat navigasi. |
| Third-Party API | Bergantung pada layanan penyedia API, ketentuan akses, dan dukungan integrasinya. |

## Referensi
* W3Schools. (n.d.). JavaScript Web API - Intro. https://www.w3schools.com/js/js_api_intro.asp
