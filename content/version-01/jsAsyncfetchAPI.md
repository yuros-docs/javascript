---
date: 2026-12-28T17:00:00+07:00
title: "javaScript asynchronous fetch"
group: "javaScript"
sorts: 227
terms: "programing"
owner: Sinta Nurjannah 
description: "Paraphrased documentation on the asynchronous Fetch API in JavaScript, the use of Promise and async/await, the response method, five simple code examples." 
---

## General
**Asynchronous Fetch** (melalui **Fetch API**) adalah mekanisme modern di JavaScript untuk mengambil atau mengirim data secara asinkron (*non-blocking*) ke server atau API tanpa harus memuat ulang seluruh halaman web. Fungsi global `fetch()` mengembalikan sebuah `Promise` yang akan *resolve* menjadi objek `Response` setelah server merespons.

Pendekatan ini menggantikan pola lama seperti `XMLHttpRequest` dengan sintaks yang lebih ringkas, terutama ketika dipadukan dengan `async` dan `await` serta blok `try...catch` untuk penanganan kesalahan yang lebih terbaca.

## Attribute
Komponen, opsi, dan metode utama yang digunakan dalam dokumentasi dan penerapan Fetch API meliputi:

- **`fetch(resource, options)`**: Fungsi utama untuk memulai permintaan jaringan; mengembalikan `Promise<Response>`.
- **`options.method`**: Metode HTTP yang digunakan, seperti `"GET"`, `"POST"`, `"PUT"`, atau `"DELETE"`.
- **`options.headers`**: Objek atau `Headers` untuk menyertakan metadata permintaan (misalnya `Content-Type: application/json`).
- **`options.body`**: Data yang dikirimkan pada permintaan seperti `POST` atau `PUT` (umumnya berupa string JSON, `FormData`, atau `URLSearchParams`).
- **`response.ok`**: Properti boolean (`true` jika status HTTP berada pada rentang `200-299`).
- **`response.status`**: Kode status HTTP numerik (misalnya `200`, `404`, `500`).
- **`response.json()` / `response.text()`**: Metode asinkron untuk membaca dan mengurai isi respons menjadi objek JSON atau teks biasa.

## Exampl

### Contoh 1
Mengambil data JSON sederhana menggunakan `fetch()` dengan rantai `.then()` dan `.catch()`.
```javascript
fetch("[https://api.example.com/books/1](https://api.example.com/books/1)")
  .then((response) => response.json())
  .then((book) => {
    console.log("Judul:", book.title);
  })
  .catch((error) => {
    console.error("Gagal mengambil data:", error.message);
  });
```

**Output:**
```text
Judul: Pengantar Pengelolaan Arsip Digital
```

### Contoh 2
Mengambil data secara asinkron dengan `async/await` agar alur kode menyerupai eksekusi sinkron.
```javascript
async function loadProfile() {
  const response = await fetch("[https://api.example.com/user](https://api.example.com/user)");
  const profile = await response.json();
  console.log("Pengguna:", profile.name);
}

loadProfile();
```

**Output:**
```text
Pengguna: Nadia
```

### Contoh 3
Mengirim data baru ke server menggunakan metode `POST` dan header JSON.
```javascript
async function createNote(noteText) {
  const response = await fetch("[https://api.example.com/notes](https://api.example.com/notes)", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ note: noteText })
  });
  const result = await response.json();
  console.log("Status simpan:", result.status);
}

createNote("Revisi bab metodologi");
```

**Output:**
```text
Status simpan: berhasil
```

### Contoh 4
Memeriksa `response.ok` dan `response.status` untuk menangani kegagalan HTTP (seperti `404 Not Found`) di dalam `try...catch`.
```javascript
async function fetchItem(id) {
  try {
    const response = await fetch(`[https://api.example.com/items/$](https://api.example.com/items/$){id}`);
    if (!response.ok) {
      throw new Error(`HTTP Error ${response.status}`);
    }
    const data = await response.json();
    console.log("Item:", data.name);
  } catch (err) {
    console.log("Terjadi kesalahan:", err.message);
  }
}

fetchItem(999);
```

**Output:**
```text
Terjadi kesalahan: HTTP Error 404
```

### Contoh 5
Membaca respons teks biasa menggunakan `response.text()` untuk file atau pesan non-JSON.
```javascript
async function readAnnouncement() {
  const response = await fetch("[https://api.example.com/announcement.txt](https://api.example.com/announcement.txt)");
  const text = await response.text();
  console.log("Pengumuman:", text);
}

readAnnouncement();
```

**Output:**
```text
Pengumuman: Perpustakaan buka pukul 08.00 WIB.
```

## Security and Privacy
- **Kebijakan *Same-Origin* & CORS**: Peramban membatasi akses lintas asal kecuali server mengizinkan melalui header *Cross-Origin Resource Sharing* (CORS).
- **Transportasi Terenkripsi (HTTPS)**: Selalu gunakan `https://` agar data permintaan dan respons tidak mudah disadap di jaringan.
- **Validasi Input & Respons**: Perlakukan data dari API eksternal sebagai data tidak tepercaya; hindari menyuntikkannya langsung ke DOM tanpa sanitasi agar aman dari XSS.
- **Kredensial & Token**: Berhati-hatilah saat mengirim kredensial (`credentials: "include"`) atau token bearer; pastikan kebijakan autentikasi dan *cookie* (`HttpOnly`, `SameSite`) diterapkan dengan benar.

## Technical Summary
- **Non-Blocking I/O**: Permintaan jaringan berjalan di latar belakang sehingga *main thread* tetap responsif untuk interaksi pengguna dan animasi.
- **Semantik Promise**: `fetch()` tidak melempar *rejection* hanya karena kode status HTTP `404` atau `500`; *rejection* utama terjadi pada kegagalan jaringan atau pembatalan permintaan.
- **Sekali Pakai (*Single-Use Body*)**: *Stream* tubuh respons (`json()`, `text()`, `blob()`) hanya dapat dikonsumsi sekali per objek `Response`.
-  **Pembatalan & Timeout**: Dukungan `AbortController` dan `AbortSignal` memungkinkan pembatalan permintaan yang menggantung atau sudah tidak relevan.

## Spesifications
| Spesifikasi | Status / Standar | Keterangan |
| --- | --- | --- |
| **WHATWG Fetch Standard** | Living Standard | Mendefinisikan `fetch()`, `Request`, `Response`, `Headers`, dan mekanisme CORS. |
| **ECMAScript (`async`/`await`)** | Standard (ES2017+) | Menyediakan sintaks asinkron berbasis `Promise` untuk mengolah hasil `fetch()`. |

## Compability
| Teknologi / Lingkungan | Dukungan Fetch API | Catatan Kompatibilitas |
| --- | --- | --- |
| **Google Chrome** | Didukung | Tersedia sejak versi 42+ |
| **Mozilla Firefox** | Didukung | Tersedia sejak versi 39+ |
| **Apple Safari** | Didukung | Tersedia sejak versi 10.1+ |
| **Microsoft Edge** | Didukung | Tersedia sejak versi 14+ |
| **Node.js** | Didukung | Tersedia secara bawaan pada rilis modern (v18+ eksperimental/stabil, v21+ umum) |
| **Internet Explorer** | Tidak didukung | Memerlukan *polyfill* atau pustaka alternatif |

## Reference
- W3Schools. (2026). *JavaScript Asynchronous Fetch. Refsnes Data*. Diakses pada 28 Desember 2026 dari https://www.w3schools.com/js/js_async_fetch.asp