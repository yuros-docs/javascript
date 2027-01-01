---
date: 2026-12-29T09:00:00+07:00
title: "JS AJAX PHP"
group: "javascript"
sorts: 318
terms: "programing"
owner:
  - "Andini Aida Ramadhani"
description: "How to connect a client webpage with a server-side PHP script asynchronously using XMLHttpRequest to build live search suggestions."
---

## General

**AJAX** memungkinkan halaman web bertukar data dengan server secara asinkron di latar belakang dan memperbarui sebagian isi halaman tanpa memuat ulang (*reload*) seluruh halaman. Pada contoh interaksi **AJAX dan PHP** di W3Schools, halaman web menampilkan saran nama otomatis saat pengguna mengetikkan huruf ke kotak teks.

Berikut adalah potongan kode asli HTML dan JavaScript `XMLHttpRequest` dari dokumentasi W3Schools:

```html
<form action="">
  <label for="fname">First name:</label>
  <input type="text" id="fname" name="fname" onkeyup="showHint(this.value)">
</form>
<p>Suggestions: <span id="txtHint"></span></p>
```

```javascript
function showHint(str) {
  if (str.length == 0) {
    document.getElementById("txtHint").innerHTML = "";
    return;
  } else {
    var xmlhttp = new XMLHttpRequest();
    xmlhttp.onreadystatechange = function() {
      if (this.readyState == 4 && this.status == 200) {
        document.getElementById("txtHint").innerHTML = this.responseText;
      }
    };
    xmlhttp.open("GET", "gethint.php?q=" + str, true);
    xmlhttp.send();
  }
}
```

## Attribute

Komponen utama dalam alur komunikasi AJAX dan PHP meliputi:

1. **Event `onkeyup`:** Memicu pemanggilan `showHint(this.value)` setiap kali pengguna melepas tombol keyboard.
2. **Objek `XMLHttpRequest`:** Mengirimkan permintaan HTTP `GET` ke file server `gethint.php?q=...`.
3. **Status `readyState == 4` & `status == 200`:** Menandakan permintaan telah selesai dan respons dari server siap ditampilkan melalui `this.responseText`.
4. **Parameter Server `$_REQUEST["q"]` (PHP):** Menangkap teks kiriman dari klien, mencocokkannya dengan array daftar nama di server, dan mengirimkan hasilnya dengan perintah `echo`.

## Example

Berikut adalah lima contoh penerapan interaksi AJAX dan PHP beserta hasil keluarannya:

### code snipet 1

```html
<form action="">
  <label for="fname">Nama Depan:</label>
  <input type="text" id="fname" name="fname" onkeyup="showHint(this.value)">
</form>
<p>Saran nama: <span id="txtHint"></span></p>
```

**Output:**
```text
Nama Depan: [ kotak input ]
Saran nama:
```

### code snipet 2

```javascript
function showHint(str) {
  if (str.length == 0) {
    document.getElementById("txtHint").innerHTML = "";
    return;
  }
  const xmlhttp = new XMLHttpRequest();
  xmlhttp.onload = function() {
    document.getElementById("txtHint").innerHTML = this.responseText;
  };
  xmlhttp.open("GET", "gethint.php?q=" + str);
  xmlhttp.send();
}
```

**Output:**
```text
(Saat pengguna mengetik "A", elemen #txtHint terisi balasan server: "Anna, Amanda")
```

### code snipet 3

```php
<?php
$a = ["Anna", "Brittany", "Cinderella", "Diana", "Eva"];
$q = $_REQUEST["q"];
$hint = "";

if ($q !== "") {
  $q = strtolower($q);
  $len = strlen($q);
  foreach ($a as $name) {
    if (stristr($q, substr($name, 0, $len))) {
      $hint .= ($hint === "") ? $name : ", $name";
    }
  }
}

echo $hint === "" ? "tidak ada saran" : $hint;
?>
```

**Output:**
```text
(Jika parameter ?q=ev dikirim, server mengembalikan teks: "Eva")
```

### code snipet 4

```javascript
const inputUser = "Z";
const responsServer = "tidak ada saran";
console.log("Input:", inputUser, "-> Saran:", responsServer);
```

**Output:**
```text
Input: Z -> Saran: tidak ada saran
```

### code snipet 5

```javascript
function cekInput(teks) {
  if (teks.length === 0) {
    return "(Saran dikosongkan)";
  }
  return "Mencari saran untuk: " + teks;
}

console.log(cekInput("An"));
console.log(cekInput(""));
```

**Output:**
```text
Mencari saran untuk: An
(Saran dikosongkan)
```

## Security and Privacy

Gunakan `encodeURIComponent(str)` saat menyusun parameter URL permintaan AJAX untuk mencegah manipulasi parameter query, gunakan `.textContent` dibandingkan `.innerHTML` untuk mencegah *Cross-Site Scripting* (XSS), serta terapkan *Prepared Statements* di sisi server PHP apabila pencarian terhubung ke basis data SQL.

## Technical Summary

Permintaan `XMLHttpRequest` diproses oleh browser secara asinkron di *network thread* terpisah sehingga antarmuka pengguna tetap responsif. Ketika respons HTTP `200 OK` diterima dari server PHP, *event loop* menjalankan *callback* untuk memperbarui simpul DOM terkait.

## Spesifications

* **API Klien:** `XMLHttpRequest` Level 2 (WHATWG XHR Standard)
* **Protokol:** HTTP/1.1 atau HTTP/2 (`GET` / `POST`)
* **Lingkungan Server:** PHP 7.4 / PHP 8.x (Apache / Nginx)

## Compability

| Browser / Runtime | Dukungan `XMLHttpRequest` & AJAX | Keterangan |
| :--- | :--- | :--- |
| **Google Chrome (1+)** | Didukung Penuh | Mendukung XHR standar maupun Fetch API modern. |
| **Mozilla Firefox (1+)** | Didukung Penuh | Kompatibel penuh untuk komunikasi asinkron. |
| **Apple Safari (1.2+)** | Didukung Penuh | Didukung penuh pada macOS dan iOS. |
| **Microsoft Edge (12+)** | Didukung Penuh | Mendukung standar WHATWG XMLHttpRequest. |
| **Internet Explorer (7+)** | Didukung Penuh | Tersedia secara native tanpa ActiveX sejak IE 7. |

## Reference

- Refsnes Data. (2024). *AJAX PHP*. W3Schools. https://w3schools.com
- WHATWG. (2024). *XMLHttpRequest Standard*. Web Hypertext Application Technology Working Group. https://whatwg.org
