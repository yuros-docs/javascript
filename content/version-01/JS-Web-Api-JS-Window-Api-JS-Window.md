---
date: 2026-12-29T09:00:00+07:00
title: "JS Window"
group: "javascript"
sorts: 221
terms: "programing"
owner:
  - "Andini Aida Ramadhani"
description: "An explanation of the window object as the root of the Browser Object Model (BOM) in JavaScript, measuring viewport dimensions, and window management methods."
---

## General

**Browser Object Model (BOM)** memungkinkan JavaScript berkomunikasi langsung dengan peramban (*browser*). Objek **`window`** didukung oleh seluruh browser dan merepresentasikan jendela browser yang sedang aktif. Semua variabel global, fungsi global, dan objek global (termasuk `document`) otomatis menjadi bagian dari objek `window`.

Berikut adalah kode asli dari dokumentasi W3Schools untuk mengakses elemen DOM melalui `window` dan membaca ukuran layar browser:

```javascript
window.document.getElementById("header");

let w = window.innerWidth;
let h = window.innerHeight;
```

## Attribute

Properti dan metode utama pada objek `window` meliputi:

1. **`window.innerWidth` & `window.innerHeight`:** Mengembalikan lebar dan tinggi bagian dalam jendela browser (*viewport*) dalam satuan piksel (termasuk *scrollbar*, tetapi tidak termasuk *toolbar*).
2. **`window.open()`:** Membuka jendela atau tab browser baru.
3. **`window.close()`:** Menutup jendela aktif saat ini.
4. **`window.moveTo()` & `window.resizeTo()`:** Memindahkan posisi dan mengubah ukuran jendela (browser modern hanya mengizinkannya pada jendela yang dibuka sendiri oleh skrip melalui `window.open()`).

## Example

Berikut adalah lima contoh penerapan properti dan metode objek `window` di JavaScript beserta hasil keluarannya:

### code snipet 1

```javascript
let lebar = window.innerWidth;
let tinggi = window.innerHeight;

console.log("Lebar jendela: " + lebar + "px");
console.log("Tinggi jendela: " + tinggi + "px");
```

**Output:**
```text
Lebar jendela: 1366px
Tinggi jendela: 657px
```

### code snipet 2

```javascript
var mataKuliah = "Pemrograman Web";

function sapa() {
  return "Halo dari objek window!";
}

console.log(window.mataKuliah);
console.log(window.sapa());
```

**Output:**
```text
Pemrograman Web
Halo dari objek window!
```

### code snipet 3

```javascript
function bukaW3Schools() {
  window.open("https://w3schools.com", "_blank");
  console.log("Tab baru berhasil dibuka.");
}

bukaW3Schools();
```

**Output:**
```text
Tab baru berhasil dibuka.
```

### code snipet 4

```javascript
window.alert("Selamat datang di halaman tutorial JS Window!");
console.log("Dialog peringatan ditampilkan.");
```

**Output:**
```text
Dialog peringatan ditampilkan.
```

### code snipet 5

```javascript
let jendelaBaru = window.open("", "", "width=200,height=100");
jendelaBaru.resizeTo(500, 400);
console.log("Ukuran jendela baru diubah menjadi 500x400.");
```

**Output:**
```text
Ukuran jendela baru diubah menjadi 500x400.
```

## Security and Privacy

Browser modern menerapkan **Pop-up Blocker** untuk memblokir `window.open()` yang dipicu tanpa klik langsung dari pengguna, serta **Same-Origin Policy** agar halaman dari domain berbeda tidak saling membaca data DOM. Gunakan atribut `noopener` saat membuka tautan eksternal guna mencegah serangan *tabnabbing*.

## Technical Summary

Dalam arsitektur browser, objek `window` mengimplementasikan antarmuka **`Window`** yang mewarisi `EventTarget` dan bertindak sebagai `globalThis` di *main thread* browser. Variabel global `var` menempel sebagai properti `window`, sedangkan `let` dan `const` tetap berada di lingkup skrip tanpa mencemari objek `window`.

## Spesifications

* **Standar Spesifikasi:** HTML Living Standard (WHATWG) — The `Window` Object
* **Antarmuka WebIDL:** `interface Window : EventTarget`
* **Referensi Global:** `globalThis === window`

## Compability

| Browser / Lingkungan | Dukungan Objek `window` | Keterangan |
| :--- | :--- | :--- |
| **Google Chrome (1+)** | Didukung Penuh | Inti dari lingkungan eksekusi JavaScript browser. |
| **Mozilla Firefox (1+)** | Didukung Penuh | Mendukung seluruh properti ukuran dan metode jendela. |
| **Apple Safari (1+)** | Didukung Penuh | Beberapa metode seperti `resizeTo()` dibatasi pada tab. |
| **Microsoft Edge (12+)** | Didukung Penuh | Kompatibel penuh dengan standar WHATWG. |
| **Node.js (Server-Side)** | Tidak Didukung | Node.js tidak memiliki objek `window` (menggunakan `global`). |

## Reference

- Refsnes Data. (2024). *JavaScript Window - The Browser Object Model*. W3Schools. https://w3schools.com
- WHATWG. (2024). *The Window object — HTML Living Standard*. Web Hypertext Application Technology Working Group. https://whatwg.org
