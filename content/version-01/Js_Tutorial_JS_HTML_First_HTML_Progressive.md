---
date: 2026-12-29T19:00:00+07:00
title: JavaScript HTML Progressive Enhancement
group: javascript
sorts: 74
terms: programing
owner: Ammadhita Aurelia Putri
description: An explanation of Progressive Enhancement—a web development approach that begins with basic HTML and is subsequently enhanced using CSS and JavaScript.
---

## General

Progressive Enhancement merupakan strategi pengembangan web yang mengutamakan pembuatan versi dasar sebuah situs agar dapat berfungsi terlebih dahulu. Setelah itu, fitur tambahan dapat diberikan untuk browser yang mendukungnya.

Pendekatan ini membantu membuat situs web lebih mudah diakses, dapat diandalkan, dan memiliki waktu pemuatan yang baik. Halaman web sebaiknya tetap dapat digunakan meskipun CSS atau JavaScript tidak berhasil dimuat.

Pengembangan dengan Progressive Enhancement dilakukan secara bertahap, dimulai dari HTML sebagai dasar konten, kemudian CSS untuk memperbaiki tampilan, dan JavaScript untuk menambahkan fitur interaktif.

## Attribute

Beberapa bagian penting dalam penerapan Progressive Enhancement adalah:

- **HTML sebagai dasar:** Langkah pertama adalah membuat konten HTML yang memiliki struktur dan makna jelas. Halaman harus tetap berfungsi meskipun CSS atau JavaScript mengalami kegagalan.
- **CSS untuk tampilan:** Setelah HTML dapat digunakan, CSS ditambahkan untuk memperbaiki desain dan tampilan halaman.
- **JavaScript sebagai peningkatan:** JavaScript digunakan untuk menambahkan pengalaman yang lebih baik bagi pengguna, seperti validasi secara langsung dan animasi. Namun, fungsi utama halaman tidak boleh sepenuhnya bergantung pada JavaScript.
- **Aksesibilitas:** Pendekatan ini membantu memastikan konten tetap dapat diakses oleh pengguna dengan perangkat, browser, kecepatan internet, dan teknologi bantuan yang berbeda.

### Mengapa Progressive Enhancement Penting?

Pengguna internet memiliki kondisi perangkat dan browser yang beragam. Sebagian pengguna mungkin menonaktifkan JavaScript, menggunakan browser lama, atau mengakses situs melalui teknologi bantuan. Dengan Progressive Enhancement, konten utama tetap dapat digunakan oleh berbagai jenis pengguna.

Salah satu cara menguji penerapan pendekatan ini adalah dengan mencoba membuka situs web ketika JavaScript dinonaktifkan.

### Progressive Enhancement dan Graceful Degradation

Keduanya merupakan pendekatan pengembangan web, tetapi memiliki cara kerja yang berbeda.

| Progressive Enhancement | Graceful Degradation |
|---|---|
| Dimulai dari fitur sederhana. | Dimulai dari situs dengan fitur yang lebih kompleks. |
| Fitur tambahan diberikan secara bertahap. | Fitur yang tidak didukung akan dikurangi. |
| Lebih berfokus pada aksesibilitas. | Lebih berfokus pada kompatibilitas. |

### Fitur HTML Modern

Browser modern telah mendukung berbagai fitur yang sebelumnya membutuhkan JavaScript. Beberapa contohnya adalah:

- `required`: Digunakan untuk membuat validasi formulir agar kolom tertentu wajib diisi.
- `<details>`: Digunakan untuk membuat konten yang dapat dibuka dan ditutup.
- `loading="lazy"`: Digunakan untuk mengatur pemuatan gambar secara bertahap ketika diperlukan.
- CSS animations dan transitions: Digunakan untuk menambahkan animasi dan perubahan tampilan.

Fitur-fitur tersebut membuat penerapan Progressive Enhancement menjadi lebih mudah.

## Example

### Code Snippet 1 – Membuat Formulir HTML Dasar

Contoh berikut menunjukkan penggunaan HTML untuk membuat formulir pendaftaran newsletter. Formulir ini dapat digunakan tanpa bantuan JavaScript.

```html
<h1>Newsletter Signup</h1>

<form action="/signup" method="post">
  <label for="email">Email:</label>
  <input
    type="email"
    id="email"
    name="email"
    required
  >
  <button type="submit">Join</button>
</form>
```

**Output:**

```text
Newsletter Signup

Email: [Kolom untuk memasukkan email]

[Join]
```

Formulir akan ditampilkan di halaman web dan tetap memiliki fungsi dasar tanpa JavaScript.

### Code Snippet 2 – Menambahkan CSS untuk Memperbaiki Tampilan

Setelah HTML berfungsi, CSS dapat digunakan untuk memperindah tampilan elemen halaman, seperti mengubah warna, ukuran, dan jarak tombol.

```html
<style>
button {
  background-color: #04AA6D;
  color: white;
  padding: 10px;
  border: none;
}
</style>

<button type="button">Join</button>
```

**Output:**

```text
[Join]
```

Tombol ditampilkan dengan latar belakang berwarna hijau, teks putih, jarak dalam 10 piksel, dan tanpa garis tepi.

### Code Snippet 3 – Menambahkan JavaScript pada Formulir

JavaScript dapat digunakan untuk memberikan respons tambahan ketika pengguna mengirimkan formulir, misalnya dengan menampilkan pesan pemberitahuan.

```html
<form id="signup">
  <label for="email">Email:</label>
  <input
    type="email"
    id="email"
    required
  >
  <button type="submit">Join</button>
</form>

<script>
const form = document.querySelector("form");

form.addEventListener("submit", function() {
  alert("Form submitted!");
});
</script>
```

**Output:**

```text
Ketika formulir dikirim:
Muncul pesan peringatan "Form submitted!"
```

Fitur JavaScript tersebut menjadi tambahan untuk meningkatkan pengalaman pengguna. Fungsi dasar formulir tetap tersedia meskipun script tidak berhasil dimuat.

### Code Snippet 4 – Menggunakan Atribut required pada Formulir

HTML modern menyediakan atribut `required` untuk memastikan kolom formulir wajib diisi sebelum dikirimkan.

```html
<form>
  <label for="nama">Nama:</label>
  <input
    type="text"
    id="nama"
    required
  >

  <button type="submit">Kirim</button>
</form>
```

**Output:**

```text
Nama: [Kolom untuk memasukkan nama]

[Kirim]
```

Jika pengguna mencoba mengirimkan formulir tanpa mengisi kolom nama, browser akan menampilkan pemberitahuan bahwa kolom tersebut harus diisi.

### Code Snippet 5 – Menggunakan details dan loading="lazy"

HTML modern juga menyediakan elemen `<details>` untuk menampilkan konten yang dapat dibuka dan ditutup, serta atribut `loading="lazy"` untuk mengatur pemuatan gambar.

```html
<h2>Informasi Tambahan</h2>

<details>
  <summary>Lihat informasi</summary>
  <p>Ini adalah informasi tambahan.</p>
</details>

<img
  src="gambar.jpg"
  alt="Gambar informasi"
  loading="lazy"
>
```

**Output:**

```text
Informasi Tambahan

[>] Lihat informasi

Gambar dimuat ketika diperlukan.
```

Pengguna dapat membuka bagian informasi tambahan dengan memilih tulisan "Lihat informasi". Sementara itu, gambar menggunakan pemuatan bertahap melalui atribut `loading="lazy"`.

## Security and Privacy

Dalam menerapkan Progressive Enhancement, pastikan informasi yang ditampilkan tetap dapat diakses dengan baik oleh berbagai pengguna tanpa bergantung sepenuhnya pada fitur tambahan dari CSS dan JavaScript.

## Technical Summary

Progressive Enhancement merupakan pendekatan pengembangan web yang dimulai dengan HTML sebagai dasar, kemudian ditingkatkan menggunakan CSS dan JavaScript. HTML memastikan konten utama tetap tersedia, CSS memperbaiki tampilan, sedangkan JavaScript memberikan fitur tambahan seperti validasi langsung dan animasi. Pendekatan ini membantu meningkatkan aksesibilitas, keandalan, dan kecepatan situs web bagi pengguna dengan kondisi perangkat dan browser yang berbeda.

## Spesifications

| Komponen | Keterangan |
|---|---|
| Progressive Enhancement | Strategi pengembangan web yang dimulai dari versi dasar sebelum menambahkan fitur tambahan. |
| HTML | Digunakan untuk membuat struktur dan konten utama halaman. |
| CSS | Digunakan untuk memperbaiki desain dan tampilan halaman. |
| JavaScript | Digunakan untuk menambahkan fitur interaktif dan meningkatkan pengalaman pengguna. |
| `required` | Atribut untuk membuat kolom formulir wajib diisi. |
| `<details>` | Elemen untuk membuat konten yang dapat dibuka dan ditutup. |
| `loading="lazy"` | Atribut untuk mengatur pemuatan gambar secara bertahap. |
| CSS animations dan transitions | Digunakan untuk menambahkan animasi dan perubahan tampilan. |

## Compability

| Pendekatan | Karakteristik |
|---|---|
| Progressive Enhancement | Memulai pengembangan dari fitur dasar, kemudian menambahkan fitur secara bertahap. |
| Graceful Degradation | Memulai pengembangan dari fitur kompleks, kemudian mengurangi fitur yang tidak didukung. |

Progressive Enhancement membantu halaman web tetap dapat diakses oleh pengguna yang menggunakan perangkat berbeda, browser lama, koneksi internet dengan kecepatan berbeda, maupun teknologi bantuan. Pengujian juga dapat dilakukan dengan menonaktifkan JavaScript untuk memastikan konten utama tetap berfungsi.

## Reference

W3Schools. (n.d.). *Progressive enhancement*. https://www.w3schools.com/js/js_htmlfirst_progressive.asp
