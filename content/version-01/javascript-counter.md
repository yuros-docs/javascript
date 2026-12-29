---
date: 2026-12-29T20:22:00+07:00
title: "Penghitung dengan Reset dan Simpan (A Counter with Reset and Save)"
group: "JavaScript"
sorts: 1
terms: "programming, JavaScript, counter, DOM, onclick, localStorage, setItem, getItem, functions"
owner: "Maulana Malik Ibrahim"
description: "A simple project to create an interactive counter using JavaScript, DOM manipulation, onclick events, and localStorage to save and load the counter value."
---

# Penghitung dengan Reset dan Simpan (*A Counter with Reset and Save*)

## General

"*Counter*" atau penghitung merupakan program sederhana yang digunakan untuk menghitung perubahan nilai berdasarkan tindakan pengguna. Dalam proyek ini, penghitung dibuat menggunakan JavaScript dengan beberapa tombol interaktif, yaitu tambah (`+`), kurang (`-`), reset (`Reset`), simpan (`Save`), dan muat (`Load`).

Proyek ini menggabungkan beberapa konsep dasar JavaScript, seperti variabel, fungsi, manipulasi DOM, event, dan penyimpanan data menggunakan `localStorage`.

### 1. Variabel Penghitung (*Counter Variable*)

Variabel digunakan untuk menyimpan nilai penghitung. Pada proyek ini, variabel `count` digunakan untuk menyimpan angka yang sedang dihitung.

Nilai awal penghitung ditentukan sebesar `10`.

Contoh:

```javascript
let count = 10;

console.log(count);
```

Output:

```text
10
```

### 2. Fungsi Tambah dan Kurang

Fungsi digunakan untuk menjalankan perintah tertentu ketika tombol ditekan.

- Fungsi `inc()` digunakan untuk menambah nilai penghitung.
- Fungsi `dec()` digunakan untuk mengurangi nilai penghitung.

Contoh:

```javascript
let count = 10;

function inc() {
    count++;
}

function dec() {
    if (count > 0) {
        count--;
    }
}
```

Pada fungsi `dec()`, kondisi `count > 0` digunakan agar nilai penghitung tidak menjadi negatif.

### 3. Fungsi Reset

Fungsi `reset()` digunakan untuk mengembalikan nilai penghitung ke angka awal, yaitu `10`.

Contoh:

```javascript
let count = 25;

function reset() {
    count = 10;
}

reset();

console.log(count);
```

Output:

```text
10
```

### 4. Manipulasi DOM

DOM (*Document Object Model*) merupakan representasi struktur dokumen HTML yang memungkinkan JavaScript mengakses dan mengubah elemen halaman.

Metode `document.getElementById()` digunakan untuk mengambil elemen HTML berdasarkan nilai atribut `id`.

Sementara itu, properti `innerHTML` dapat digunakan untuk mengubah konten HTML di dalam elemen.

Contoh:

```html
<p id="counter">10</p>

<script>
let count = 15;

document.getElementById("counter").innerHTML = count;
</script>
```

Output:

```text
15
```

Untuk menampilkan angka biasa, `textContent` juga dapat digunakan sebagai alternatif yang lebih sesuai karena tidak menafsirkan isi sebagai HTML.

### 5. Event onclick

Event `onclick` digunakan untuk menjalankan fungsi ketika pengguna mengeklik suatu elemen, seperti tombol.

Contoh:

```html
<button onclick="inc()">+</button>
<button onclick="dec()">-</button>

<script>
let count = 10;

function inc() {
    count++;
}

function dec() {
    if (count > 0) {
        count--;
    }
}
</script>
```

Ketika tombol ditekan, fungsi yang terhubung akan dijalankan.

### 6. Menyimpan Data dengan localStorage

`localStorage` merupakan fitur browser yang digunakan untuk menyimpan data dalam bentuk pasangan kunci dan nilai (*key-value pairs*).

Data yang disimpan tetap tersedia setelah halaman dimuat ulang atau browser ditutup, selama data tersebut tidak dihapus.

Dua metode utama yang digunakan:

- `localStorage.setItem()`: menyimpan data.
- `localStorage.getItem()`: mengambil data.

Contoh:

```javascript
localStorage.setItem("count", "42");

let loaded = localStorage.getItem("count");

console.log(loaded);
```

Output:

```text
42
```

### 7. Konversi Data dengan Number()

Nilai yang disimpan dalam `localStorage` selalu berbentuk string. Oleh karena itu, data perlu dikonversi menggunakan `Number()` ketika akan digunakan kembali sebagai angka.

Contoh:

```javascript
localStorage.setItem("count", "42");

let loaded = Number(localStorage.getItem("count"));

console.log(loaded, typeof loaded);
```

Output:

```text
42 number
```

### 8. Memuat Data Secara Otomatis

Penghitung dapat dibuat agar memuat nilai terakhir yang tersimpan ketika halaman dibuka.

Proses ini dapat dilakukan menggunakan event `DOMContentLoaded`, yaitu event yang berjalan ketika struktur HTML telah selesai diproses oleh browser.

Contoh:

```javascript
document.addEventListener("DOMContentLoaded", function() {
    let saved = localStorage.getItem("count");

    if (saved !== null) {
        count = Number(saved);
    }

    render();
});
```

Dengan cara ini, nilai penghitung dapat dipulihkan tanpa pengguna harus menekan tombol `Load` terlebih dahulu.

### 9. Menggabungkan Seluruh Fungsi

Berikut contoh penerapan lengkap penghitung dengan tombol tambah, kurang, reset, simpan, dan muat.

**HTML:**

```html
<h2 id="counter">10</h2>

<button onclick="inc()">+</button>
<button onclick="dec()">-</button>
<button onclick="reset()">Reset</button>
<button onclick="save()">Save</button>
<button onclick="load()">Load</button>
```

**JavaScript:**

```javascript
let count = 10;

function render() {
    document.getElementById("counter").textContent = count;
}

function inc() {
    count++;
    render();
}

function dec() {
    if (count > 0) {
        count--;
    }

    render();
}

function reset() {
    count = 10;
    render();
}

function save() {
    localStorage.setItem("count", count);
}

function load() {
    const saved = localStorage.getItem("count");

    if (saved !== null) {
        const value = Number(saved);

        if (Number.isSafeInteger(value) && value >= 0) {
            count = value;
        }
    }

    render();
}

document.addEventListener("DOMContentLoaded", function() {
    load();
});
```

---

## Attributes

Proyek penghitung menggunakan beberapa metode, properti, dan event JavaScript untuk mengelola nilai serta memperbarui tampilan halaman.

### A. Variabel dan Fungsi

| Komponen | Fungsi |
|---|---|
| `let count` | Menyimpan nilai penghitung |
| `inc()` | Menambah nilai penghitung |
| `dec()` | Mengurangi nilai penghitung |
| `reset()` | Mengembalikan nilai ke angka awal |
| `render()` | Memperbarui tampilan angka pada halaman |
| `save()` | Menyimpan nilai ke `localStorage` |
| `load()` | Mengambil nilai dari `localStorage` |

### B. DOM Methods dan Properties

| Metode/Properti | Fungsi |
|---|---|
| `document.getElementById()` | Mengambil elemen berdasarkan ID |
| `innerHTML` | Mengubah atau membaca konten HTML |
| `textContent` | Mengubah atau membaca konten teks |
| `DOMContentLoaded` | Event ketika dokumen HTML selesai diproses |

### C. localStorage Methods

| Metode | Fungsi |
|---|---|
| `localStorage.setItem()` | Menyimpan data |
| `localStorage.getItem()` | Mengambil data |
| `localStorage.removeItem()` | Menghapus data berdasarkan kunci |
| `localStorage.clear()` | Menghapus seluruh data pada localStorage untuk origin tersebut |

### D. Event

| Event | Fungsi |
|---|---|
| `onclick` | Menjalankan fungsi ketika elemen diklik |
| `DOMContentLoaded` | Menjalankan kode setelah struktur HTML selesai diproses |

---

## Example

### 1. Tambah dan Kurang Dasar

Fungsi `inc()` digunakan untuk menambah nilai, sedangkan `dec()` digunakan untuk menguranginya.

**Code Snippet:**

```javascript
let count = 0;

function inc() {
    count++;
}

function dec() {
    count--;
}

inc();
inc();
dec();

console.log(count);
```

**Output:**

```text
1
```

### 2. Reset ke Nilai Awal (`10`)

Fungsi reset digunakan untuk mengembalikan penghitung ke nilai awal meskipun sebelumnya sudah mengalami perubahan.

**Code Snippet:**

```javascript
let count = 10;

count = 25;
count = 10;

console.log(count);
```

**Output:**

```text
10
```

### 3. Batas Minimum Nol

Kondisi `if` digunakan untuk mencegah nilai penghitung menjadi negatif.

**Code Snippet:**

```javascript
let count = 0;

if (count > 0) {
    count--;
}

console.log(count);
```

**Output:**

```text
0
```

### 4. Simpan dan Muat dengan localStorage

`setItem()` digunakan untuk menyimpan nilai, sedangkan `getItem()` digunakan untuk mengambilnya kembali. `Number()` mengubah string menjadi angka.

**Code Snippet:**

```javascript
const store = {};

store.count = String(42);

const loaded = store.count !== undefined
    ? Number(store.count)
    : 0;

console.log(loaded, typeof loaded);
```

**Output:**

```text
42 number
```

Catatan: Contoh ini hanya mensimulasikan proses penyimpanan menggunakan objek biasa. Pada browser, gunakan `localStorage.setItem()` dan `localStorage.getItem()`.

### 5. Render Teks DOM (`innerHTML`)

Properti `innerHTML` dapat digunakan untuk mengubah isi elemen HTML berdasarkan nilai variabel.

**Code Snippet:**

```javascript
const el = { innerHTML: "0" };

let count = 7;

el.innerHTML = count;

console.log(el.innerHTML);
```

**Output:**

```text
7
```

Catatan: Contoh ini menggunakan objek JavaScript biasa sebagai simulasi. Pada halaman HTML sebenarnya, elemen dapat diambil menggunakan `document.getElementById()`.

---

## Security and Privacy

Penggunaan `localStorage` dan manipulasi DOM perlu memperhatikan keamanan data serta perilaku browser.

Beberapa hal yang perlu diperhatikan:

1. **Jangan menyimpan informasi sensitif:** Hindari menyimpan kata sandi, token autentikasi, atau informasi pribadi penting dalam `localStorage`.
2. **Validasi data:** Periksa data yang diambil menggunakan `getItem()` sebelum menggunakannya.
3. **Gunakan Number.isSafeInteger():** Pastikan nilai yang dimuat merupakan bilangan bulat aman apabila aplikasi hanya menerima angka bulat.
4. **Hindari innerHTML untuk data tidak tepercaya:** Gunakan `textContent` untuk menampilkan teks biasa agar tidak menafsirkan input sebagai kode HTML.
5. **Perhatikan batas penyimpanan:** `localStorage` memiliki kapasitas penyimpanan terbatas dan dapat menimbulkan kesalahan ketika ruang penyimpanan tidak tersedia.
6. **Perhatikan akses browser:** Data `localStorage` terikat pada origin situs dan dapat dibaca oleh JavaScript yang berjalan pada origin tersebut.
7. **Tangani kegagalan penyimpanan:** Operasi penyimpanan dapat gagal karena pengaturan privasi browser atau kondisi lingkungan pengguna.

---

## Technical Summary

| Aspek | Keterangan |
|---|---|
| Teknologi | HTML, CSS, JavaScript |
| Jenis proyek | Interactive Counter |
| Variabel utama | `count` |
| Nilai awal | `10` |
| Tombol tambah | `+` |
| Tombol kurang | `-` |
| Tombol reset | `Reset` |
| Tombol simpan | `Save` |
| Tombol muat | `Load` |
| Manipulasi DOM | `document.getElementById()` |
| Pembaruan tampilan | `textContent` atau `innerHTML` |
| Event | `onclick` |
| Penyimpanan | `localStorage` |
| Penyimpanan data | `setItem()` |
| Pengambilan data | `getItem()` |
| Konversi angka | `Number()` |
| Batas minimum | `0` |
| Pemuatan otomatis | `DOMContentLoaded` |

---

## Specifications

Proyek ini menggunakan standar HTML dan JavaScript serta Web Storage API untuk menyimpan data pada browser.

Spesifikasi yang berkaitan:

1. **HTML Living Standard:** Menjelaskan struktur dokumen HTML dan event yang berkaitan dengan pemuatan dokumen.
2. **ECMAScript Language Specification:** Menjelaskan variabel, fungsi, kondisi, dan konversi tipe data dalam JavaScript.
3. **DOM Standard:** Menjelaskan antarmuka untuk mengakses dan memanipulasi struktur dokumen.
4. **HTML Web Storage:** Menjelaskan penggunaan `localStorage` dan `sessionStorage` untuk menyimpan data pada browser.

---

## Compatibility

Fitur dasar proyek penghitung didukung oleh browser modern yang menyediakan JavaScript, DOM, dan Web Storage API.

| Browser | Dukungan |
|---|---|
| Google Chrome | Didukung |
| Mozilla Firefox | Didukung |
| Microsoft Edge | Didukung |
| Safari | Didukung |
| Opera | Didukung |

Catatan: `localStorage` umumnya tersedia pada browser modern, tetapi penggunaannya dapat dibatasi oleh pengaturan privasi, mode tertentu, atau kebijakan penyimpanan browser.

---

## Reference
W3Schools. (n.d.). W3Schools online web tutorials. [https://www.w3schools.com/](https://www.w3schools.com/?utm_source=chatgpt.com)
