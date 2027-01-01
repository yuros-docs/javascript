---
date: 2026-12-28T12:00:00+07:00
title: "JavaScript Fetch API"
group: "JavaScript"
sorts: 197
terms: "programing"
owner: "Davina Shafa Malika"
description: "Requesting data from a web server with the JavaScript Fetch API"
---

## General

**Fetch API** adalah antarmuka bawaan browser untuk meminta data ke server secara asinkron. Ia memakai **Promise** dan lebih ringkas dibanding cara lama, `XMLHttpRequest`.

### Cara Kerja
`fetch(url)` menghasilkan Promise yang berisi objek **Response**. Hasilnya bisa ditangani dengan `.then()` atau `async/await`. Selama menunggu server, kode lain tetap berjalan.

```javascript
async function muatTeks() {
  const response = await fetch("info.txt");
  console.log(await response.text());
}
```

### Objek Response
- Properti: `ok` (permintaan berhasil), `status` (kode HTTP), `statusText` (pesan status), dan `url`.
- Method pembaca isi: `text()`, `json()`, `blob()`, `bytes()`, dan `arrayBuffer()`.

### Penanganan Error
Error HTTP seperti 404 **tidak** membuat Promise gagal. `fetch()` hanya gagal jika permintaan tidak bisa diselesaikan, misalnya karena masalah jaringan. Karena itu, selalu periksa `response.ok`.

## Attribute

| Informasi | Keterangan |
|---|---|
| Topik | Fetch API |
| Bahasa | JavaScript |
| Tingkat | Menengah |
| Prasyarat | Fungsi, Promise, `async/await` |
| Jalur materi | JS WEB API → JS Fetch API |

## Example

Contoh memakai API uji coba JSONPlaceholder, jadi butuh koneksi internet.

###  code snipet 1: Mengambil Data JSON
```javascript
fetch("https://jsonplaceholder.typicode.com/users/1")
  .then(response => response.json())
  .then(user => console.log(user.name));
```

###  code snipet 2: Memakai async/await
```javascript
async function ambilJudul() {
  const response = await fetch("https://jsonplaceholder.typicode.com/posts/1");
  const post = await response.json();
  console.log(post.title);
}
ambilJudul();
```

###  code snipet 3: Memeriksa Status HTTP
```javascript
async function cekData() {
  const response = await fetch("https://jsonplaceholder.typicode.com/posts/9999");
  if (!response.ok) {
    console.log("Gagal: " + response.status); // Gagal: 404
    return;
  }
  console.log(await response.json());
}
cekData();
```

###  code snipet 4: Menangani Error Jaringan
```javascript
async function muat(url) {
  try {
    const response = await fetch(url);
    if (!response.ok) throw new Error("HTTP " + response.status);
    console.log(await response.text());
  } catch (error) {
    console.log("Terjadi kesalahan: " + error.message);
  }
}
muat("https://alamat-salah.invalid");
```

###  code snipet 5: Mengirim Data (POST)
```javascript
async function kirim() {
  const response = await fetch("https://jsonplaceholder.typicode.com/posts", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ title: "Tugas", body: "Fetch API" })
  });
  console.log(await response.json());
}
kirim();
```

## Security and Privacy

- Gunakan HTTPS agar data terlindungi selama dikirim.
- Jangan menaruh API key rahasia di JavaScript sisi browser.
- Browser membatasi permintaan lintas domain lewat aturan CORS.
- Perlakukan data dari server sebagai data yang belum tentu aman, dan hindari memasukkannya langsung ke `innerHTML`.

## Technical Summary

- `fetch()` bersifat asinkron dan memakai metode `GET` secara bawaan.
- Isi response hanya bisa dibaca satu kali.

## Spesifications

- Standar: Fetch Standard (WHATWG)
- Bahasa: JavaScript
- Pemasangan tambahan: tidak perlu

## Compability

| Teknologi | Dukungan | Keterangan |
|---|---|---|
| Browser modern | Ya | Chrome, Firefox, Edge, Safari |
| Node.js 18 ke atas | Ya | `fetch` sudah bawaan |
| Internet Explorer | Tidak | Perlu cara lain |

## Reference

- Mozilla. (n.d.). *Fetch API*. MDN Web Docs. Retrieved December 28, 2026, from https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API
- WHATWG. (n.d.). *Fetch standard*. Retrieved December 28, 2026, from https://fetch.spec.whatwg.org/
- W3Schools. (n.d.). *JavaScript Fetch API*. Retrieved December 28, 2026, from https://www.w3schools.com/js/js_api_fetch.asp
