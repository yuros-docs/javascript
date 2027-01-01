---
date: 2026-12-28T00:23:00+07:00
title: "JavaScript Popup Alert"
group: "JavaScript"
sorts: 219
terms: "programming"
owner: "Awan Oktakirana Sasi"
description: "A complete guide to using dialog boxes (popup boxes) in JavaScript, covering Alert Box, Confirm Box, Prompt Box, as well as using line breaks."
---

## General

JavaScript menyediakan tiga jenis kotak dialog (*popup boxes*) untuk berinteraksi dengan pengguna di dalam *browser*:
- **Alert box**
- **Confirm box**
- **Prompt box**

## Attribute

Berikut adalah rincian sintaks dan perilaku dari setiap jenis *popup box* di JavaScript:

1. **Alert Box**
   Digunakan apabila Anda ingin memastikan suatu informasi sampai atau terbaca oleh pengguna. Ketika *alert box* muncul, pengguna wajib mengklik tombol **"OK"** untuk melanjutkan. Sintaksnya adalah `window.alert("sometext");`, namun metode ini dapat ditulis singkat tanpa awalan `window.` menjadi `alert("sometext");`.

2. **Confirm Box**
   Digunakan apabila Anda ingin pengguna memverifikasi atau menyetujui suatu tindakan. Ketika *confirm box* muncul, pengguna harus mengklik tombol **"OK"** atau **"Cancel"** untuk melanjutkan. Jika pengguna mengklik **"OK"**, kotak ini mengembalikan nilai **`true`**. Jika mengklik **"Cancel"**, kotak ini mengembalikan nilai **`false`**. Sintaksnya adalah `window.confirm("sometext");` (dapat ditulis tanpa `window.`).

3. **Prompt Box**
   Digunakan apabila Anda ingin pengguna memasukkan sebuah nilai sebelum masuk atau melanjutkan pada suatu halaman. Ketika *prompt box* muncul, pengguna harus mengklik **"OK"** atau **"Cancel"** setelah mengetikkan nilai. Jika mengklik **"OK"**, kotak mengembalikan nilai yang diketik. Jika mengklik **"Cancel"**, kotak mengembalikan nilai **`null`**. Sintaksnya adalah `window.prompt("sometext", "defaultText");` (dapat ditulis tanpa `window.`).

4. **Line Breaks (Baris Baru)**
   Untuk menampilkan baris baru di dalam sebuah *popup box*, gunakan tanda garis miring terbalik (*backslash*) diikuti huruf `n` (`\n`).

## Example

Berikut adalah 5 contoh kode JavaScript yang mendemonstrasikan penggunaan *popup boxes* beserta output/hasil interaksinya:

### code snipet 1

Menampilkan pesan sederhana menggunakan *Alert Box*:

```javascript
alert("I am an alert box!");
```

**Output:**
```text
[Popup Dialog]: I am an alert box!
(Tombol: OK)
```

### code snipet 2

Meminta konfirmasi pengguna menggunakan *Confirm Box*:

```javascript
let txt;
if (confirm("Press a button!")) {
  txt = "You pressed OK!";
} else {
  txt = "You pressed Cancel!";
}

console.log(txt);
```

**Output:**
```text
Jika pengguna menekan OK:
You pressed OK!

Jika pengguna menekan Cancel:
You pressed Cancel!
```

### code snipet 3

Meminta input nama pengguna menggunakan *Prompt Box*:

```javascript
let person = prompt("Please enter your name", "Harry Potter");
let text;
if (person == null || person == "") {
  text = "User cancelled the prompt.";
} else {
  text = "Hello " + person + "! How are you today?";
}

console.log(text);
```

**Output:**
```text
Jika pengguna menekan OK dengan nilai default:
Hello Harry Potter! How are you today?

Jika pengguna menekan Cancel atau mengosongkan input:
User cancelled the prompt.
```

### code snipet 4

Menampilkan baris baru (*line breaks*) di dalam *Alert Box* menggunakan `\n`:

```javascript
alert("Hello\nHow are you?");
```

**Output:**
```text
[Popup Dialog]:
Hello
How are you?
(Tombol: OK)
```

### code snipet 5

Kombinasi `prompt()` dan `confirm()` untuk memverifikasi input pengguna:

```javascript
let nama = prompt("Masukkan nama Anda:", "Awan");
if (nama != null && nama != "") {
  let yakin = confirm("Apakah nama Anda benar: " + nama + "?");
  if (yakin) {
    alert("Selamat datang,\n" + nama + "!");
  } else {
    alert("Silakan ulangi pengisian nama.");
  }
}
```

**Output:**
```text
Jika input "Awan" lalu klik OK pada confirm:
[Popup Dialog]:
Selamat datang,
Awan!
```

## Security and Privacy

Input yang berasal dari *prompt box* selalu berbentuk teks (*string*) atau `null` dan harus divalidasi terlebih dahulu (seperti memeriksa `person == null || person == ""`) sebelum diproses atau ditampilkan ke halaman web agar tidak menyebabkan bug atau kerentanan injeksi konten. Selain itu, penyalahgunaan *popup box* secara berulang dapat mengganggu kenyamanan pengguna (*annoying dialog loops*) sehingga *browser* modern menyediakan opsi untuk memblokir dialog lanjutan.

## Technical Summary

Ketiga metode dialog (`alert()`, `confirm()`, `prompt()`) merupakan bagian dari objek global `window`, sehingga dapat dipanggil langsung tanpa menuliskan awalan `window.`. *Popup box* bersifat memblokir (*synchronous/blocking*), artinya eksekusi skrip di halaman akan berhenti sementara hingga pengguna menekan tombol yang tersedia.

## Spesifications

| Jenis Popup | Sintaks | Nilai Kembalian |
| :--- | :--- | :--- |
| `Alert Box` | `window.alert("sometext");` | Tidak ada (`undefined`) |
| `Confirm Box` | `window.confirm("sometext");` | `true` (OK) atau `false` (Cancel) |
| `Prompt Box` | `window.prompt("sometext", "defaultText");` | Nilai input (OK) atau `null` (Cancel) |
| `Line Break` | `\n` | Memindahkan teks ke baris baru di dalam dialog |

## Compability

| Fitur Popup Box | Dukungan Browser Modern | Catatan |
| :--- | :--- | :--- |
| `alert()` | Didukung penuh | Tidak dapat dikustomisasi tampilannya |
| `confirm()` | Didukung penuh | Mengembalikan nilai boolean |
| `prompt()` | Didukung penuh | Mengembalikan `string` atau `null` |
| `\n` (*Line Break*) | Didukung penuh | Berfungsi di `alert`, `confirm`, dan `prompt` |

## Reference

- W3Schools. (n.d.). *JavaScript Popup Boxes*. Retrieved December 28, 2026, from https://www.w3schools.com/js/js_popup.asp
