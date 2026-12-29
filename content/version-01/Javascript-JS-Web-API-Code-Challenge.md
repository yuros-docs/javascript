---
date: 2026-12-26T04:33:00+07:00
title: "JS Web API"
group: "javascript"
sorts: 213
terms: "programming"
owner: Noya Shafana Meshia Ave
description: "Documentation on using Web APIs: localStorage, sessionStorage, Fetch API, Constraint Validation, and History API."

---

## General

Dokumentasi ini mencakup penerapan Web API pada JavaScript untuk berinteraksi dengan fitur browser, meliputi penyimpanan data di sisi klien menggunakan localStorage dan sessionStorage, pengambilan data melalui Fetch API, validasi input menggunakan Constraint Validation API, serta manipulasi riwayat URL menggunakan History API.

## Attribute

- **Judul:** JavaScript Web API
- **Bahasa:** JavaScript
- **Topik:** Web API
- **Metode dan fitur:** localStorage, sessionStorage, fetch(), checkValidity(), dan history.pushState()
- **Lingkungan:** Browser dengan dukungan DOM dan Web API
- **Output:** Hasil penerapan Web API melalui console.log()
- **Penulis:** Noya Shafana Meshia Ave
- **Tanggal:** 26 Desember 2026

## Example

Latihan 1–5 berikut menunjukkan penerapan Web API dalam JavaScript.

### Code Snippet 1: Local Storage

```javascript
localStorage.setItem("nama", "Noya");

console.log(localStorage.getItem("nama"));
```

**Output:**

```text
Noya
```

### Code Snippet 2: Session Storage

```javascript
sessionStorage.setItem("kota", "Jakarta");

sessionStorage.removeItem("kota");

console.log(sessionStorage.getItem("kota"));
```

**Output:**

```text
null
```

### Code Snippet 3: Fetch API

```javascript
fetch("https://jsonplaceholder.typicode.com/todos/1")
    .then(response => response.json())
    .then(data => console.log(data.title))
    .catch(error => console.log(error.message));
```

**Output:**

```text
delectus aut autem
```

### Code Snippet 4: Constraint Validation

```javascript
const input = document.createElement("input");

input.type = "number";
input.max = "100";
input.value = "150";

console.log(
    input.checkValidity(),
    input.validity.rangeOverflow
);
```

**Output:**

```text
false true
```

### Code Snippet 5: History API

```javascript
history.pushState(
    { halaman: "profil" },
    "",
    "#profil"
);

console.log(
    history.state.halaman,
    location.hash
);
```

**Output:**

```text
profil #profil
```

## Security and Privacy

- Jangan menyimpan kata sandi, token autentikasi, atau kredensial sensitif di localStorage karena data tersebut dapat diakses oleh JavaScript pada halaman yang sama.
- Gunakan sessionStorage untuk data sementara yang hanya diperlukan selama sesi tab berlangsung.
- Fetch API perlu menggunakan sumber data tepercaya dan menangani kemungkinan kesalahan jaringan maupun respons yang tidak sesuai.
- Validasi input di sisi klien tidak menggantikan validasi di sisi server.
- Penggunaan History API harus memperhatikan perubahan URL agar navigasi halaman tetap konsisten.

## Technical Summary

- **localStorage**: Menyimpan data dalam browser dan mempertahankannya meskipun browser ditutup, sampai data dihapus.
- **sessionStorage**: Menyimpan data selama sesi halaman atau tab berlangsung.
- **`fetch()`**: Mengirim permintaan HTTP dan menghasilkan Promise yang dapat digunakan untuk memproses respons.
- **`checkValidity()`**: Memeriksa apakah nilai input memenuhi aturan validasi yang berlaku.
- **`validity.rangeOverflow`**: Memeriksa apakah nilai input melebihi batas maksimum yang ditentukan.
- **`history.pushState()`**: Menambahkan entri baru ke riwayat navigasi browser tanpa memuat ulang halaman.
- **`history.state`**: Mengakses data state yang berkaitan dengan entri riwayat saat ini.
- **`location.hash`**: Mengambil bagian fragment atau hash dari URL.

## Specifications

- **Bahasa pemrograman:** JavaScript
- **Lingkungan:** Browser yang mendukung DOM dan Web API
- **Fitur utama:** Web Storage API, Fetch API, Constraint Validation API, dan History API
- **Syarat Fetch API:** Koneksi jaringan dan endpoint yang dapat diakses.
- **Syarat penyimpanan:** Browser harus mengizinkan penggunaan Web Storage.
- **Syarat History API:** Perubahan URL harus memenuhi aturan keamanan browser, termasuk ketentuan same-origin.

## Compatibility

| Teknologi/Versi | Status | Catatan |
|---|---|---|
| Chrome | Kompatibel | Mendukung Web API modern. |
| Firefox | Kompatibel | Mendukung Web API modern. |
| Safari | Kompatibel | Mendukung Web API modern. |
| Microsoft Edge | Kompatibel | Mendukung Web API modern. |
| Browser lama | Terbatas | Dukungan beberapa API dapat berbeda. |

## Reference

- MDN Web Docs. (n.d.). *Web APIs*. https://developer.mozilla.org/en-US/docs/Web/API
- W3Schools. (n.d.). *JavaScript Web API challenges*. https://www.w3schools.com/js/js_challenges_web_api.asp
