---
date: 2026-12-28T09:00:00+07:00
title: "HTML Form Validation (JavaScript DOM)"
group: "JS HTML DOM"
sorts: 58
terms: "programing"
owner: Leon Razan Armani
description: "Guide to HTML form validation with JavaScript DOM, automatic HTML5 validation, constraint validation input attributes and CSS pseudo selectors, plus 5 code examples and outputs."
---

## General

Validasi formulir HTML bertujuan memastikan masukan pengguna bersih, akurat, dan berguna sebelum diproses lebih lanjut. Validasi ini dapat dilakukan melalui JavaScript maupun secara otomatis oleh browser menggunakan fitur bawaan HTML5.

### Validasi Formulir dengan JavaScript (JavaScript Form Validation)

Jika sebuah kolom formulir (misalnya `fname`) masih kosong, fungsi JavaScript dapat menampilkan pesan peringatan (`alert`) lalu mengembalikan `false` untuk mencegah pengiriman formulir:

```javascript
function validateForm() {
  let x = document.forms["myForm"]["fname"].value;
  if (x == "") {
    alert("Name must be filled out");
    return false;
  }
}
```

Fungsi tersebut dipanggil melalui atribut `onsubmit` pada elemen `<form>`:

```html
<form name="myForm" action="/action_page.php" onsubmit="return validateForm()" method="post">
  Name: <input type="text" name="fname">
  <input type="submit" value="Submit">
</form>
```

JavaScript juga sering digunakan untuk memvalidasi masukan numerik—misalnya memeriksa apakah angka yang dimasukkan pengguna berada pada rentang `1` hingga `10` dan benar-benar berupa angka (`!isNaN()`).

### Validasi Formulir HTML Secara Otomatis (Automatic HTML Form Validation)

Browser modern mendukung validasi otomatis tanpa JavaScript. Cukup tambahkan atribut `required` agar formulir dicegah terkirim saat kolom masih kosong:

```html
<form action="/action_page.php" method="post">
  <input type="text" name="fname" required>
  <input type="submit" value="Submit">
</form>
```

### Validasi Data & HTML Constraint Validation

Tugas umum validasi data meliputi memeriksa apakah seluruh kolom wajib telah diisi, apakah tanggal yang dimasukkan valid, serta apakah pengguna memasukkan teks pada kolom angka. Berdasarkan lokasinya, validasi terbagi dua:
- **Validasi Sisi Server (*Server-side validation*):** Dilakukan oleh *web server* **setelah** data dikirimkan ke server.
- **Validasi Sisi Klien (*Client-side validation*):** Dilakukan oleh *web browser* **sebelum** data dikirimkan ke *web server*.

HTML5 memperkenalkan konsep **constraint validation** yang bertumpu pada tiga pilar:
1. Atribut Input HTML (*HTML Input Attributes*)
2. Pseudo-Selector CSS (*CSS Pseudo Selectors*)
3. Properti dan Metode DOM (*DOM Properties and Methods*)

### Latihan (Exercise)

**Soal:** Sintaks mana yang sah untuk mengembalikan seluruh elemen formulir di dalam sebuah dokumen (`document.forms;`, `document.all('form');`, atau `document.getForms();`)?  
**Jawaban:** **`document.forms;`** — properti DOM standar yang mengembalikan koleksi seluruh elemen `<form>` dalam dokumen.

## Attribute

### Atribut Input HTML untuk Constraint Validation

| Atribut | Deskripsi |
| :--- | :--- |
| `disabled` | Menentukan bahwa elemen input dinonaktifkan |
| `max` | Menentukan nilai maksimum yang diperbolehkan pada elemen input |
| `min` | Menentukan nilai minimum yang diperbolehkan pada elemen input |
| `pattern` | Menentukan pola (*regular expression*) nilai yang harus dipenuhi |
| `required` | Menentukan bahwa kolom input wajib diisi |
| `type` | Menentukan tipe data elemen input (misalnya `email`, `number`, `date`) |

### Pseudo-Selector CSS untuk Constraint Validation

| Selector | Deskripsi |
| :--- | :--- |
| `:disabled` | Memilih elemen input yang memiliki atribut `disabled` |
| `:invalid` | Memilih elemen input yang nilainya tidak valid |
| `:optional` | Memilih elemen input yang tidak memiliki atribut `required` |
| `:required` | Memilih elemen input yang memiliki atribut `required` |
| `:valid` | Memilih elemen input yang nilainya valid |

## Example

### code snipet 1

**Validasi Kolom Kosong dengan `onsubmit` dan `document.forms`**

```html
<!DOCTYPE html>
<html lang="id">
<body>
  <form name="formMahasiswa" onsubmit="return cekNama()">
    Nama: <input type="text" name="nama">
    <input type="submit" value="Kirim">
  </form>
  <p id="status"></p>

  <script>
    function cekNama() {
      const nama = document.forms["formMahasiswa"]["nama"].value.trim();
      const status = document.getElementById("status");
      if (nama === "") {
        status.textContent = "Nama wajib diisi! Pengiriman formulir dibatalkan.";
        return false;
      }
      status.textContent = "Formulir berhasil dikirim atas nama: " + nama;
      return false;
    }
  </script>
</body>
</html>
```

Output:
```text
Saat input kosong ("") atau spasi ("   ") lalu klik Kirim:
Nama wajib diisi! Pengiriman formulir dibatalkan.

Saat input diisi "Leon" lalu klik Kirim:
Formulir berhasil dikirim atas nama: Leon
```

### code snipet 2

**Validasi Input Numerik dalam Rentang `1` hingga `10`**

```javascript
function validasiAngka(nilai) {
  if (nilai === "" || isNaN(nilai) || Number(nilai) < 1 || Number(nilai) > 10) {
    return "Input tidak valid (masukkan angka 1 sampai 10)";
  }
  return `Input valid: ${Number(nilai)}`;
}

for (const uji of ["abc", "0", "15", "7"]) {
  console.log(`Input "${uji}" -> ${validasiAngka(uji)}`);
}
```

Output:
```text
Input "abc" -> Input tidak valid (masukkan angka 1 sampai 10)
Input "0" -> Input tidak valid (masukkan angka 1 sampai 10)
Input "15" -> Input tidak valid (masukkan angka 1 sampai 10)
Input "7" -> Input valid: 7
```

### code snipet 3

**Validasi Otomatis HTML5 dengan Atribut *Constraint Validation***

```html
<!DOCTYPE html>
<html lang="id">
<body>
  <form action="/daftar.php" method="post">
    <label>Email (wajib):
      <input type="email" name="email" required>
    </label><br><br>

    <label>Semester (1-8):
      <input type="number" name="semester" min="1" max="8" required>
    </label><br><br>

    <label>Kode Kelas (huruf besar + 2 angka, mis. A01):
      <input type="text" name="kode" pattern="[A-Z][0-9]{2}" required>
    </label><br><br>

    <label>Status:
      <input type="text" value="Aktif" disabled>
    </label><br><br>

    <button type="submit">Daftar</button>
  </form>
</body>
</html>
```

Output:
```text
- Jika Email kosong/tanpa "@": browser memblokir submit dengan pesan validasi bawaan.
- Jika Semester diisi 10: browser memblokir submit ("Value must be less than or equal to 8").
- Jika Kode Kelas diisi "a1": browser memblokir submit ("Please match the requested format").
- Kolom Status terkunci (disabled) dan tidak ikut dikirim.
- Jika semua kolom valid (mis. leon@mail.com, semester 4, kode A01): formulir dikirim ke /daftar.php.
```

### code snipet 4

**Umpan Balik Visual dengan *CSS Constraint Validation Pseudo Selectors***

```html
<!DOCTYPE html>
<html lang="id">
<head>
  <style>
    input:required { border-left: 4px solid #2563eb; }
    input:optional { border-left: 4px solid #9ca3af; }
    input:valid    { border-color: #16a34a; background-color: #f0fdf4; }
    input:invalid  { border-color: #dc2626; background-color: #fef2f2; }
    input:disabled { background-color: #e5e7eb; color: #6b7280; }
  </style>
</head>
<body>
  <form>
    Username (wajib, min 3 huruf):
    <input type="text" pattern="[A-Za-z]{3,}" required><br><br>

    Catatan (opsional):
    <input type="text"><br><br>

    ID Otomatis (nonaktif):
    <input type="text" value="USR-028" disabled>
  </form>
</body>
</html>
```

Output:
```text
1. Input Username (saat kosong / "ab"): latar merah muda & border merah (:invalid) dengan garis kiri biru (:required). Saat diisi "Leon": berubah menjadi hijau muda (:valid).
2. Input Catatan: garis kiri abu-abu (:optional) dan latar hijau muda (:valid).
3. Input ID Otomatis ("USR-028"): tampil abu-abu dan terkunci (:disabled).
```

### code snipet 5

**Validasi Multi-Kolom Sisi Klien (Kolom Wajib, Angka, dan Tanggal)**

```javascript
function validasiPendaftaran({ nama, usia, tanggalLahir }) {
  const errors = [];

  if (!nama || nama.trim() === "") {
    errors.push("Nama lengkap tidak boleh kosong.");
  }
  if (usia === "" || isNaN(usia) || Number(usia) < 17 || Number(usia) > 60) {
    errors.push("Usia harus berupa angka antara 17 hingga 60.");
  }
  const polaTanggal = /^\d{4}-\d{2}-\d{2}$/;
  if (!polaTanggal.test(tanggalLahir) || isNaN(Date.parse(tanggalLahir))) {
    errors.push("Tanggal lahir tidak valid (gunakan format YYYY-MM-DD).");
  }

  if (errors.length > 0) {
    return "GAGAL: " + errors.join(" | ");
  }
  return `BERHASIL: Data ${nama} siap dikirim ke server.`;
}

console.log("Kasus 1 ->", validasiPendaftaran({
  nama: "",
  usia: "dua puluh",
  tanggalLahir: "99-99-2000"
}));

console.log("Kasus 2 ->", validasiPendaftaran({
  nama: "Leon Razan",
  usia: "20",
  tanggalLahir: "2006-05-14"
}));
```

Output:
```text
Kasus 1 -> GAGAL: Nama lengkap tidak boleh kosong. | Usia harus berupa angka antara 17 hingga 60. | Tanggal lahir tidak valid (gunakan format YYYY-MM-DD).
Kasus 2 -> BERHASIL: Data Leon Razan siap dikirim ke server.
```

## Security and Privacy

- **Validasi sisi klien tidak boleh berdiri sendiri:** Atribut HTML (`required`, `pattern`) maupun skrip JavaScript mudah dilewati melalui DevTools atau permintaan HTTP langsung (`curl`). **Selalu lakukan validasi ulang di sisi server** (*server-side validation*).
- **Pencegahan Cross-Site Scripting (XSS):** Saat menampilkan kembali input pengguna atau pesan error ke halaman, gunakan `textContent` alih-alih `innerHTML` agar kode skrip berbahaya tidak tereksekusi.
- **Keamanan pola regex (`pattern`):** Hindari ekspresi reguler yang terlalu kompleks (*catastrophic backtracking*) agar input panjang tidak memperlambat browser (*ReDoS*).

## Technical Summary

Validasi formulir di sisi klien menggabungkan HTML5 *Constraint Validation API* (atribut deklaratif seperti `required`, `min`, `max`, `pattern`, `type` dan *pseudo-class* CSS `:valid`/`:invalid`) dengan logika kustom JavaScript melalui event `onsubmit` dan akses `document.forms`. Pendekatan ini memberikan umpan balik instan bagi pengguna sekaligus mengurangi beban permintaan tidak valid ke server.

## Spesifications

- **Standar:** WHATWG HTML Living Standard — *Forms & Client-side form validation (Constraint Validation)*.
- **CSS:** W3C Selectors Level 4 (`:valid`, `:invalid`, `:required`, `:optional`, `:disabled`).
- **DOM:** HTML DOM `document.forms` dan Constraint Validation API (`checkValidity()`, `setCustomValidity()`).

## Compability

| Browser | Dukungan Validasi Otomatis HTML5 & CSS Pseudo-Class | Keterangan |
| :--- | :--- | :--- |
| Chrome | 10+ | Didukung penuh di seluruh versi modern |
| Edge | 12+ | Didukung penuh |
| Firefox | 4+ | Didukung penuh |
| Safari | 10.1+ | Didukung penuh (termasuk dialog pesan validasi) |
| Opera | 10.6+ | Didukung penuh |

## Reference

- W3Schools. (n.d.). *JavaScript Form Validation*. W3Schools Online Web Tutorials. https://www.w3schools.com/js/js_validation.asp
