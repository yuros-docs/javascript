---
date: 2026-12-28T09:00:00+07:00
title: "Native HTML Features (HTML First Features)"
group: "JS HTML First"
sorts: 73
terms: "programing"
owner: Leon Razan Armani
description: "Guide to native HTML-first features including details, form validation, input types, datalist, dialog, and lazy loading images with 5 code examples and outputs."
---

## General

HTML memiliki banyak fitur bawaan (*native*) yang mampu menggantikan solusi-solusi kecil berbasis JavaScript. Menggunakan fitur bawaan HTML menjadikan halaman web lebih sederhana, lebih cepat, dan lebih mudah dipahami. Dalam pendekatan pengembangan **HTML-first**, pertanyaan utama yang selalu diajukan adalah: **"Apakah browser sudah bisa melakukan hal ini secara bawaan?"**

### Elemen `<details>` dan `<summary>`

Elemen `<details>` membuat konten yang dapat dibuka dan ditutup oleh pengguna, sementara judul yang selalu tampil ditulis menggunakan `<summary>`. Fitur ini bekerja sepenuhnya tanpa JavaScript:

```html
<details>
  <summary>More information</summary>
  <p>This text is hidden until the user opens it.</p>
</details>
```

### Validasi Formulir HTML & Tipe Input

HTML dapat memvalidasi kolom formulir secara otomatis oleh browser sebelum dikirim menggunakan atribut seperti `required`, `minlength`, `maxlength`, dan `pattern`:

```html
<form action="/register" method="post">
  <label for="username">Username:</label>
  <input type="text" id="username" name="username" required minlength="3">

  <label for="email">Email:</label>
  <input type="email" id="email" name="email" required>

  <button type="submit">Register</button>
</form>
```

Selain itu, tipe input khusus seperti `email`, `number`, `date`, `url`, dan `search` memunculkan tata letak *keyboard* yang lebih tepat di perangkat *mobile* serta menyediakan validasi bawaan:

```html
<label for="birthday">Birthday:</label>
<input type="date" id="birthday" name="birthday">
```

### Elemen `<datalist>` dan `<dialog>`

- **`<datalist>`** menyediakan daftar saran (*autocomplete*) bagi pengguna yang tetap bebas memilih saran maupun mengetik nilai sendiri:
  ```html
  <label for="browser">Choose a browser:</label>
  <input list="browsers" id="browser" name="browser">

  <datalist id="browsers">
    <option value="Chrome">
    <option value="Firefox">
    <option value="Safari">
    <option value="Edge">
  </datalist>
  ```
- **`<dialog>`** dipakai untuk membuat kotak dialog dan *popup*. Membuka dan menutup dialog biasanya hanya butuh sedikit JavaScript, sedangkan perilaku dialog intinya sudah dibangun di dalam browser:
  ```html
  <dialog open>
    <p>This is an open dialog window.</p>
  </dialog>
  ```

### Pemuatan Gambar Tertunda (*Lazy Loading Images*)

Atribut `loading="lazy"` pada elemen `<img>` dan `<iframe>` memberi tahu browser agar menunda pemuatan sumber daya sampai pengguna menggulir (*scroll*) mendekatinya, sehingga performa pemuatan awal halaman meningkat:

```html
<!-- Browser mengatur waktu pemuatannya secara otomatis -->
<img src="image.jpg" alt="A mountain" loading="lazy">
```

> **Prinsip Utama:** Utamakan penggunaan HTML bawaan (*native HTML*) terlebih dahulu; tambahkan JavaScript hanya ketika HTML bawaan tidak mampu menyelesaikan kebutuhan tersebut.

## Attribute

Ringkasan elemen dan atribut bawaan HTML-first yang dibahas:

| Elemen / Atribut | Fungsi Utama | Kebutuhan JavaScript |
| :--- | :--- | :--- |
| `<details>` & `<summary>` | Panel buka-tutup (akordeon / FAQ) bawaan browser | Tidak perlu |
| `required`, `minlength`, `maxlength`, `pattern` | Validasi kolom formulir otomatis sebelum *submit* | Tidak perlu |
| `type="email"`, `"number"`, `"date"`, `"url"`, `"search"` | *Keyboard* seluler kontekstual & validasi format bawaan | Tidak perlu |
| `<datalist>` + atribut `list` | Saran otomatis (*autocomplete*) pada kolom input | Tidak perlu |
| `<dialog>` + atribut `open` | Kotak dialog dan modal *popup* bawaan browser | Minimal (`showModal()` / `close()`) |
| `loading="lazy"` (pada `<img>` & `<iframe>`) | Menunda pemuatan media sampai mendekati *viewport* | Tidak perlu |

## Example

### code snipet 1

**Daftar FAQ Interaktif Tanpa JavaScript dengan `<details>` dan `<summary>`**

```html
<!DOCTYPE html>
<html lang="id">
<body>
  <h3>Pertanyaan Umum (FAQ)</h3>

  <details open>
    <summary>Apa itu pendekatan HTML-first?</summary>
    <p>Pendekatan yang memprioritaskan fitur bawaan HTML sebelum menambahkan JavaScript.</p>
  </details>

  <details>
    <summary>Apakah elemen details butuh JavaScript?</summary>
    <p>Tidak, browser menangani buka-tutup kontennya secara otomatis.</p>
  </details>
</body>
</html>
```

Output:
```text
Pertanyaan Umum (FAQ)

▼ Apa itu pendekatan HTML-first?
  Pendekatan yang memprioritaskan fitur bawaan HTML sebelum menambahkan JavaScript.

▶ Apakah elemen details butuh JavaScript?
  (Teks jawaban tersembunyi; saat diklik, panah berubah menjadi ▼ dan teks jawaban tampil)
```

### code snipet 2

**Formulir Validasi Bawaan dan Beragam `Input Types`**

```html
<!DOCTYPE html>
<html lang="id">
<body>
  <form action="/simpan" method="post">
    <label for="user">Username (3-12 huruf/angka):</label>
    <input type="text" id="user" name="user" required minlength="3" maxlength="12" pattern="[A-Za-z0-9]+"><br><br>

    <label for="mail">Email:</label>
    <input type="email" id="mail" name="mail" required><br><br>

    <label for="umur">Usia:</label>
    <input type="number" id="umur" name="umur" min="15" max="99" required><br><br>

    <label for="tgl">Tanggal Lahir:</label>
    <input type="date" id="tgl" name="tgl" required><br><br>

    <label for="web">Portofolio (URL):</label>
    <input type="url" id="web" name="web" placeholder="https://contoh.com"><br><br>

    <label for="cari">Cari Topik:</label>
    <input type="search" id="cari" name="cari" placeholder="Ketik kata kunci..."><br><br>

    <button type="submit">Kirim Data</button>
  </form>
</body>
</html>
```

Output:
```text
- Kolom Tanggal Lahir menampilkan pemilih tanggal (date picker) bawaan browser.
- Kolom Email, Usia, dan Portofolio memunculkan keyboard khusus di HP serta memvalidasi format otomatis.
- Kolom Cari Topik menampilkan tombol "x" bawaan untuk menghapus teks pencarian.
- Saat Username < 3 karakter atau Email tidak valid, browser langsung memblokir submit tanpa JavaScript.
```

### code snipet 3

**Input dengan Saran Otomatis Menggunakan `<datalist>`**

```html
<!DOCTYPE html>
<html lang="id">
<body>
  <label for="bahasa">Pilih atau ketik bahasa pemrograman favorit:</label>
  <input list="daftar-bahasa" id="bahasa" name="bahasa" placeholder="Misal: Kotlin">

  <datalist id="daftar-bahasa">
    <option value="Kotlin">
    <option value="Rust">
    <option value="JavaScript">
    <option value="HTML">
    <option value="PHP">
  </datalist>
</body>
</html>
```

Output:
```text
- Muncul satu kolom teks dengan placeholder "Misal: Kotlin".
- Saat pengguna mengklik kolom atau mengetik "Ja", dropdown saran otomatis menampilkan "JavaScript".
- Pengguna tetap bisa memilih opsi saran atau mengetik nilai bebas di luar daftar.
```

### code snipet 4

**Kotak Dialog Modal Bawaan dengan `<dialog>` dan JavaScript Minimal**

```html
<!DOCTYPE html>
<html lang="id">
<body>
  <button onclick="document.getElementById('infoDialog').showModal()">
    Buka Pengumuman
  </button>

  <dialog id="infoDialog">
    <h4>Pengumuman Kelas</h4>
    <p>Pengumpulan tugas W3Schools dilaksanakan dalam format Markdown.</p>
    <button onclick="document.getElementById('infoDialog').close()">Tutup</button>
  </dialog>
</body>
</html>
```

Output:
```text
- Awalnya hanya tombol [Buka Pengumuman] yang terlihat.
- Saat tombol diklik, kotak dialog modal tampil di tengah layar lengkap dengan latar meredup (backdrop):
    +---------------------------------------------------------------+
    | Pengumuman Kelas                                              |
    | Pengumpulan tugas W3Schools dilaksanakan dalam format Markdown. |
    | [Tutup]                                                       |
    +---------------------------------------------------------------+
- Menekan [Tutup] atau tombol Esc langsung menutup dialog.
```

### code snipet 5

**Pemuatan Tertunda (*Lazy Loading*) pada `<img>` dan `<iframe>`**

```html
<!DOCTYPE html>
<html lang="id">
<body>
  <h2>Artikel Utama</h2>
  <p>Konten pembuka halaman tampil lebih cepat karena media di bawah ditunda pemuatannya.</p>

  <div style="height: 1200px;">(Area gulir / konten teks panjang)</div>

  <h3>Galeri Foto</h3>
  <img src="kampus.jpg" alt="Gedung Kampus" width="600" height="400" loading="lazy">

  <h3>Peta Lokasi</h3>
  <iframe
    src="https://example.com/peta"
    title="Peta Kampus"
    width="600"
    height="300"
    loading="lazy">
  </iframe>
</body>
</html>
```

Output:
```text
- Saat halaman pertama dibuka di bagian atas: file "kampus.jpg" dan <iframe> belum diunduh.
- Saat pengguna menggulir ke bawah mendekati Galeri Foto & Peta Lokasi: browser baru mengunduh kedua sumber daya tersebut secara otomatis.
```

## Security and Privacy

- **Pengurangan permukaan serangan JavaScript:** Mengandalkan fitur bawaan browser (`<details>`, `<datalist>`, `<dialog>`, validasi HTML) mengurangi ketergantungan pada pustaka JavaScript pihak ketiga yang berpotensi memiliki celah keamanan (*supply-chain risk*).
- **Validasi server & keamanan `<iframe>`:** Validasi HTML tetap harus didampingi validasi server; saat menyematkan `<iframe>` (termasuk yang memakai `loading="lazy"`), tambahkan atribut `sandbox` dan `referrerpolicy` bila memuat sumber eksternal untuk melindungi privasi pengguna.

## Technical Summary

Pendekatan *HTML-first* memaksimalkan elemen semantik dan kontrol bawaan HTML5 guna mengurangi ukuran bundel JavaScript, meningkatkan aksesibilitas bawaan (*keyboard navigation* dan *screen reader*), serta mempercepat waktu muat awal halaman (*progressive enhancement* dan *native lazy loading*).

## Spesifications

- **Standar:** WHATWG HTML Living Standard — elemen `<details>`, `<summary>`, `<datalist>`, `<dialog>`, tipe `<input>`, dan atribut `loading` (*lazy loading* pada `<img>` dan `<iframe>`).

## Compability

| Fitur HTML Bawaan | Chrome | Edge | Firefox | Safari |
| :--- | :--- | :--- | :--- | :--- |
| `<details>` & `<summary>` | 12+ | 79+ | 49+ | 6+ |
| Validasi HTML & `Input Types` | 10+ | 12+ | 4+ | 10.1+ |
| `<datalist>` | 20+ | 12+ | 4+ | 12.1+ |
| `<dialog>` | 37+ | 79+ | 98+ | 15.4+ |
| `loading="lazy"` (`<img>` / `<iframe>`) | 77+ | 79+ | 75+ / 121+ | 15.4+ / 16.4+ |

## Reference

- W3Schools. (n.d.). *Native HTML Features*. W3Schools Online Web Tutorials. https://www.w3schools.com/js/js_htmlfirst_features.asp
