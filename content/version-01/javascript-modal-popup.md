---
date: 2026-12-28T20:05:00+07:00
title: "Proyek - Modal Popup"
group: "JavaScript"
sorts: 1
terms: "JavaScript, modal popup, DOM, classList, event click, event keydown, Escape, opacity"
owner: "Maulana Malik Ibrahim"
description: "Learning how to create modal popups using JavaScript, CSS class manipulation, click events, keyboard events, and opacity transitions."
---

# Proyek - Modal Popup (*Project - Modal Popup*)

## General

### 1. Pengertian Modal Popup

Modal adalah jendela *popup* yang muncul di atas halaman web untuk menampilkan informasi atau meminta tindakan tertentu dari pengguna.

Ketika modal terbuka, pengguna dapat melihat kotak informasi yang berada di atas konten halaman utama. Modal biasanya dilengkapi tombol untuk menutup jendela tersebut.

Modal dapat ditutup melalui beberapa cara:

- Mengklik tombol tutup (`×`).
- Mengklik area di luar kotak modal.
- Menekan tombol `Escape` pada keyboard.

### 2. Fungsi Modal Popup

Modal popup memiliki beberapa fungsi dalam pengembangan website:

1. Menampilkan informasi tambahan tanpa berpindah halaman.
2. Menampilkan pesan konfirmasi kepada pengguna.
3. Menampilkan formulir atau informasi tertentu.
4. Meminta persetujuan sebelum menjalankan tindakan.
5. Membuat tampilan interaktif pada halaman web.

### 3. Cara Kerja Modal Popup

Modal popup bekerja dengan mengatur kondisi tampil dan sembunyi menggunakan JavaScript serta CSS.

Secara umum, prosesnya adalah:

1. Pengguna menekan tombol untuk membuka modal.
2. JavaScript menambahkan kelas CSS `show` pada elemen modal.
3. CSS menampilkan kotak modal di atas halaman.
4. Pengguna dapat menutup modal melalui tombol tutup, klik di luar kotak, atau tombol `Escape`.
5. JavaScript menghapus kelas `show` sehingga modal kembali tersembunyi.

### 4. Manipulasi Kelas CSS

JavaScript menyediakan `classList` untuk mengelola kelas CSS pada elemen HTML.

Beberapa metode yang sering digunakan:

| Metode | Fungsi |
|---|---|
| `classList.add()` | Menambahkan kelas CSS. |
| `classList.remove()` | Menghapus kelas CSS. |
| `classList.toggle()` | Menambahkan kelas jika belum ada atau menghapusnya jika sudah ada. |
| `classList.contains()` | Memeriksa apakah suatu kelas tersedia. |

Contoh:

```js
const modal = document.getElementById("modal");

modal.classList.add("show");
```

Kode tersebut menambahkan kelas `show` pada elemen modal.

### 5. Event pada Modal Popup

Modal menggunakan beberapa event JavaScript untuk mendeteksi tindakan pengguna.

| Event | Fungsi |
|---|---|
| `click` | Mendeteksi klik pada elemen. |
| `keydown` | Mendeteksi tombol keyboard yang ditekan. |
| `event.target` | Menunjukkan elemen yang menjadi target event. |
| `event.key` | Mengetahui tombol keyboard yang ditekan. |

Untuk mendeteksi klik di luar kotak modal, dapat digunakan kondisi:

```js
if (event.target === modal) {
    closeModal();
}
```

Kondisi tersebut memastikan modal hanya ditutup ketika area overlay menjadi target klik, bukan ketika pengguna mengklik isi kotak modal.

### 6. Transisi Opacity

Properti CSS `opacity` digunakan untuk mengatur tingkat transparansi elemen.

Nilai opacity berada dalam rentang `0` sampai `1`.

| Nilai | Keterangan |
|---|---|
| `0` | Elemen sepenuhnya transparan. |
| `0.5` | Elemen memiliki transparansi 50%. |
| `1` | Elemen sepenuhnya terlihat. |

Transisi dapat ditambahkan menggunakan properti CSS `transition`.

Contoh:

```css
.modal {
    opacity: 0;
    transition: opacity 0.3s ease;
}

.modal.show {
    opacity: 1;
}
```

Pengaturan tersebut membuat perubahan opacity berlangsung secara bertahap.

## Attributes

Berikut beberapa elemen HTML, properti CSS, dan fitur JavaScript yang umum digunakan dalam pembuatan modal popup.

### 1. Elemen HTML

| Elemen | Fungsi |
|---|---|
| `<button>` | Membuat tombol untuk membuka atau menutup modal. |
| `<div>` | Membuat wadah untuk overlay dan kotak modal. |
| `<h2>` | Menampilkan judul modal. |
| `<p>` | Menampilkan isi informasi modal. |

### 2. Properti CSS

| Properti | Fungsi |
|---|---|
| `display` | Mengatur apakah elemen ditampilkan atau disembunyikan. |
| `position` | Mengatur posisi elemen. |
| `opacity` | Mengatur tingkat transparansi. |
| `transition` | Membuat perubahan tampilan berlangsung secara bertahap. |
| `z-index` | Mengatur urutan lapisan elemen. |
| `background-color` | Mengatur warna latar belakang. |
| `visibility` | Mengatur apakah elemen terlihat atau tidak. |

### 3. Metode JavaScript

| Metode / Properti | Fungsi |
|---|---|
| `document.getElementById()` | Mengambil elemen berdasarkan ID. |
| `classList.add()` | Menambahkan kelas CSS. |
| `classList.remove()` | Menghapus kelas CSS. |
| `addEventListener()` | Memasang event listener pada elemen. |
| `event.target` | Mengidentifikasi target event. |
| `event.key` | Mengidentifikasi tombol keyboard. |
| `getComputedStyle()` | Membaca nilai CSS yang sedang diterapkan pada elemen. |

## Example

### 1. Buka dan Tutup Kelas `.show`

Contoh ini menunjukkan cara mengubah status elemen menggunakan fungsi `open()` dan `close()`.

Variabel `shown` digunakan untuk mengetahui apakah elemen sedang ditampilkan atau disembunyikan.

**Code Snippet:**

```js
const el = { shown: false };

const open = () => (el.shown = true);
const close = () => (el.shown = false);

open();
console.log(el.shown);

close();
console.log(el.shown);
```

**Output:**

```text
true
false
```

### 2. Klik di Luar Kotak Modal

Contoh ini menunjukkan cara membedakan klik pada area overlay dan klik pada kotak modal.

Jika target klik adalah overlay, modal akan ditutup. Jika target klik adalah kotak modal, modal tetap terbuka.

**Code Snippet:**

```js
const modal = "overlay";
const box = "box";

const onClick = (target) =>
    target === modal ? "tutup" : "tetap buka";

console.log(onClick(modal), onClick(box));
```

**Output:**

```text
tutup tetap buka
```

### 3. Tutup Hanya Saat Terbuka (`Escape`)

Contoh ini menunjukkan penggunaan event keyboard untuk menutup modal ketika tombol `Escape` ditekan.

Variabel `isOpen` digunakan untuk menyimpan status modal.

**Code Snippet:**

```js
let isOpen = true;

const onKey = (key) => {
    if (key === "Escape" && isOpen) {
        isOpen = false;
    }
};

onKey("Escape");

console.log(isOpen);
```

**Output:**

```text
false
```

### 4. Toggle Kelas via `classList`

Contoh ini menggunakan objek `Set` untuk menyimulasikan perilaku `classList.toggle()`.

Jika kelas `show` belum tersedia, kelas tersebut akan ditambahkan. Jika sudah tersedia, kelas akan dihapus.

**Code Snippet:**

```js
const classes = new Set();

const toggle = (c) =>
    classes.has(c) ? classes.delete(c) : classes.add(c);

toggle("show");
console.log([...classes]);

toggle("show");
console.log([...classes]);
```

**Output:**

```text
[ 'show' ]
[]
```

### 5. Status Transisi `opacity`

Contoh ini menunjukkan perubahan nilai opacity ketika modal dibuka dan ditutup.

Nilai `1` menunjukkan elemen terlihat, sedangkan nilai `0` menunjukkan elemen transparan.

**Code Snippet:**

```js
let opacity = 0;

opacity = 1;
console.log("buka:", opacity);

opacity = 0;
console.log("tutup:", opacity);
```

**Output:**

```text
buka: 1
tutup: 0
```

## Security and Privacy

Dalam pembuatan modal popup, terdapat beberapa hal yang perlu diperhatikan untuk menjaga keamanan dan kenyamanan pengguna.

1. **Input Validation:** data yang dimasukkan melalui formulir modal harus diperiksa sebelum diproses.
2. **Safe Content:** gunakan `textContent` untuk menampilkan teks dari pengguna agar tidak langsung diperlakukan sebagai HTML.
3. **Event Handling:** pastikan event listener bekerja sesuai kebutuhan dan tidak menyebabkan tindakan yang tidak diinginkan.
4. **Accessibility:** gunakan atribut `role="dialog"` dan `aria-modal="true"` agar modal lebih mudah dikenali oleh teknologi bantu.
5. **Keyboard Navigation:** pengguna harus dapat membuka, menggunakan, dan menutup modal melalui keyboard.
6. **Focus Management:** ketika modal terbuka, fokus keyboard sebaiknya diarahkan ke dalam modal dan dikembalikan ke tombol pembuka setelah modal ditutup.

Modal yang baik juga perlu menyediakan nama atau judul yang dapat dikenali oleh pembaca layar.

## Technical Summary

Modal popup merupakan komponen antarmuka website yang digunakan untuk menampilkan informasi di atas halaman utama.

Ringkasan materi:

- Modal digunakan untuk menampilkan informasi tanpa berpindah halaman.
- JavaScript mengatur kondisi tampil dan sembunyi modal.
- `classList.add()` digunakan untuk menambahkan kelas CSS.
- `classList.remove()` digunakan untuk menghapus kelas CSS.
- `classList.toggle()` digunakan untuk mengganti status kelas.
- Event `click` digunakan untuk mendeteksi klik pengguna.
- Event `keydown` digunakan untuk mendeteksi tombol keyboard.
- `event.target` digunakan untuk mengetahui target event.
- `event.key` digunakan untuk mengetahui tombol yang ditekan.
- CSS `opacity` digunakan untuk mengatur transparansi.
- CSS `transition` digunakan untuk membuat perubahan tampilan lebih halus.

## Specifications

| Spesifikasi | Keterangan |
|---|---|
| Nama Materi | Project - Modal Popup |
| Bahasa Pemrograman | JavaScript |
| Teknologi Pendukung | HTML dan CSS |
| Manipulasi DOM | `classList` |
| Event Utama | `click` dan `keydown` |
| Tombol Penutup | `Escape` |
| Efek Tampilan | `opacity` dan `transition` |
| Tujuan | Membuat jendela popup interaktif |
| Lingkungan Pengembangan | Browser Web |

## Compatibility

Fitur modal popup dapat digunakan pada browser modern yang mendukung JavaScript, DOM API, dan CSS.

| Browser | Dukungan |
|---|---|
| Google Chrome | Didukung |
| Mozilla Firefox | Didukung |
| Microsoft Edge | Didukung |
| Safari | Didukung |
| Opera | Didukung |

Dukungan terhadap fitur dasar seperti `classList`, `addEventListener()`, `opacity`, dan `transition` tersedia pada browser modern.

## Reference

W3Schools. (n.d.). W3Schools online web tutorials. https://www.w3schools.com/
