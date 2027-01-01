---
date: 2026-12-29T19:00:00+07:00
title: JavaScript Cookies
group: javascript
sorts: 215
terms: programing
owner: Ammadhita Aurelia Putri
description: An explanation of cookies in JavaScript, covering their definition, creation, reading, modification, deletion, and the use of functions to manage them.
---

## General

Cookies merupakan data berukuran kecil yang disimpan dalam bentuk file teks pada komputer pengguna. Cookies digunakan untuk menyimpan informasi pengguna agar sebuah halaman web dapat mengenali pengguna ketika mereka kembali mengunjungi halaman tersebut.

Ketika server mengirimkan halaman web kepada browser, koneksi antara keduanya akan berakhir dan server tidak secara otomatis mengingat informasi pengguna. Cookies membantu mengatasi hal tersebut dengan menyimpan informasi, misalnya nama pengguna, sehingga dapat digunakan kembali pada kunjungan berikutnya.

Cookies disimpan dalam bentuk pasangan nama dan nilai (*name-value pairs*), contohnya `username=John Doe`. Ketika browser meminta halaman web dari server, cookies yang berkaitan dengan halaman tersebut akan ikut dikirimkan dalam permintaan. Dengan demikian, server dapat memperoleh informasi yang diperlukan untuk mengenali pengguna.

JavaScript menyediakan properti `document.cookie` untuk membuat, membaca, mengubah, dan menghapus cookies. Namun, contoh penggunaan cookies tidak akan berjalan apabila dukungan cookies pada browser dinonaktifkan.

## Attribute

Beberapa hal penting dalam penggunaan cookies menggunakan JavaScript adalah:

- **`document.cookie`:** Properti yang digunakan untuk mengelola cookies, termasuk membuat, membaca, mengubah, dan menghapusnya.
- **Name-value pairs:** Cookies disimpan dalam bentuk pasangan nama dan nilai, misalnya `username=John Doe`.
- **`expires`:** Parameter untuk menentukan tanggal kedaluwarsa cookies menggunakan waktu UTC. Jika tanggal kedaluwarsa tidak ditentukan, cookies secara default akan dihapus ketika browser ditutup.
- **`path`:** Parameter untuk menentukan jalur halaman tempat cookies berlaku. Secara default, cookies berlaku pada halaman saat ini.
- **`decodeURIComponent()`:** Digunakan untuk mengubah kembali teks cookie yang telah dikodekan, termasuk karakter khusus.
- **`split(';')`:** Digunakan untuk memisahkan kumpulan cookies berdasarkan tanda titik koma sehingga dapat diperiksa satu per satu.

### Membuat Cookie

Cookie dapat dibuat dengan memberikan nilai pada `document.cookie`. Contohnya:

```javascript
document.cookie = "username=John Doe";
```

Cookie juga dapat diberikan tanggal kedaluwarsa dan jalur tertentu:

```javascript
document.cookie = "username=John Doe; expires=Thu, 18 Dec 2042 12:00:00 UTC; path=/";
```

### Membaca Cookie

Untuk membaca cookies, gunakan `document.cookie`. Hasilnya berupa satu string yang berisi pasangan nama dan nilai dari seluruh cookies yang tersedia pada halaman tersebut.

```javascript
let x = document.cookie;
```

### Mengubah Cookie

Cookie dapat diubah dengan memberikan nilai baru menggunakan nama cookie yang sama. Nilai lama akan digantikan oleh nilai yang baru.

```javascript
document.cookie = "username=John Smith; expires=Thu, 18 Dec 2042 12:00:00 UTC; path=/";
```

### Menghapus Cookie

Cookie dapat dihapus dengan mengatur parameter `expires` ke tanggal yang sudah berlalu. Jalur cookie juga sebaiknya ditentukan agar cookie yang tepat dapat dihapus.

```javascript
document.cookie = "username=; expires=Thu, 01 Jan 1970 00:00:00 UTC; path=/;";
```

### Mengelola Cookie dengan Fungsi

Pengelolaan cookies dapat dibuat lebih mudah menggunakan tiga fungsi utama:

1. **`setCookie()`:** Menyimpan nama dan nilai cookie serta menentukan jumlah hari sebelum cookie kedaluwarsa.
2. **`getCookie()`:** Mencari dan mengambil nilai cookie berdasarkan nama yang diberikan.
3. **`checkCookie()`:** Memeriksa apakah cookie sudah tersedia. Jika tersedia, halaman menampilkan pesan sambutan. Jika belum, pengguna diminta memasukkan nama yang kemudian disimpan selama 365 hari.

## Example

### Code Snippet 1 – Membuat Cookie

Contoh berikut menunjukkan cara membuat cookie menggunakan `document.cookie`. Cookie disimpan dengan nama `username` dan nilai `Ammadhita`.

```javascript
document.cookie = "username=Ammadhita; path=/";

console.log(document.cookie);
```

**Output:**

```text
username=Ammadhita
```

Cookie tersebut akan tersimpan pada browser sesuai dengan jalur yang ditentukan.

### Code Snippet 2 – Membaca Cookie

Properti `document.cookie` dapat digunakan untuk membaca seluruh cookies yang tersedia pada halaman. Hasilnya berupa satu string berisi pasangan nama dan nilai.

```javascript
document.cookie = "username=Ammadhita; path=/";
document.cookie = "kelas=1A; path=/";

let dataCookie = document.cookie;

console.log(dataCookie);
```

**Output:**

```text
username=Ammadhita; kelas=1A
```

Urutan pasangan cookie dapat berbeda bergantung pada browser.

### Code Snippet 3 – Mengubah Nilai Cookie

Untuk mengubah cookie, gunakan nama yang sama dengan cookie sebelumnya, kemudian berikan nilai baru. Nilai lama akan digantikan.

```javascript
document.cookie = "username=Ammadhita; path=/";

document.cookie = "username=Aurelia; path=/";

console.log(document.cookie);
```

**Output:**

```text
username=Aurelia
```

Cookie `username` yang sebelumnya berisi `Ammadhita` telah diubah menjadi `Aurelia`.

### Code Snippet 4 – Menghapus Cookie

Cookie dapat dihapus dengan mengatur tanggal kedaluwarsa ke tanggal yang sudah berlalu. Pada contoh ini, cookie `username` dihapus menggunakan parameter `expires`.

```javascript
document.cookie = "username=Ammadhita; path=/";

document.cookie = "username=; expires=Thu, 01 Jan 1970 00:00:00 UTC; path=/";

console.log(document.cookie);
```

**Output:**

```text
```

Hasilnya kosong karena cookie `username` telah dihapus.

### Code Snippet 5 – Membuat dan Memeriksa Cookie Pengguna

Contoh berikut menggabungkan fungsi `setCookie()`, `getCookie()`, dan `checkCookie()` untuk menyimpan nama pengunjung serta menampilkan pesan sambutan ketika pengunjung kembali.

```javascript
function setCookie(cname, cvalue, exdays) {
  const d = new Date();
  d.setTime(d.getTime() + (exdays * 24 * 60 * 60 * 1000));

  let expires = "expires=" + d.toUTCString();

  document.cookie =
    cname + "=" + cvalue + ";" + expires + ";path=/";
}

function getCookie(cname) {
  let name = cname + "=";
  let decodedCookie = decodeURIComponent(document.cookie);
  let ca = decodedCookie.split(';');

  for (let i = 0; i < ca.length; i++) {
    let c = ca[i];

    while (c.charAt(0) == ' ') {
      c = c.substring(1);
    }

    if (c.indexOf(name) == 0) {
      return c.substring(name.length, c.length);
    }
  }

  return "";
}

function checkCookie() {
  let username = getCookie("username");

  if (username != "") {
    alert("Welcome again " + username);
  } else {
    username = prompt("Please enter your name:", "");

    if (username != "" && username != null) {
      setCookie("username", username, 365);
    }
  }
}

checkCookie();
```

**Output:**

```text
Jika belum memiliki cookie:
Muncul kotak permintaan nama:
"Please enter your name:"

Jika pengguna memasukkan nama "Ammadhita":
Cookie username=Ammadhita disimpan selama 365 hari.

Jika pengguna mengunjungi halaman kembali:
Muncul pesan:
"Welcome again Ammadhita"
```

Contoh tersebut menggunakan cookie untuk mengingat nama pengunjung. Ketika nama belum tersimpan, pengguna diminta memasukkannya. Jika nama sudah tersimpan, halaman akan menampilkan pesan sambutan.

## Security and Privacy

Informasi yang disimpan dalam cookies sebaiknya tidak berupa data rahasia atau informasi pribadi yang tidak boleh diketahui pihak lain karena cookies dapat ikut dikirimkan ketika browser meminta halaman dari server.

## Technical Summary

Cookies merupakan data kecil berbentuk file teks yang digunakan untuk menyimpan informasi pengguna pada browser. JavaScript mengelola cookies melalui properti `document.cookie`, yang dapat digunakan untuk membuat, membaca, mengubah, dan menghapus data. Pengelolaan cookies juga dapat dilakukan menggunakan fungsi `setCookie()`, `getCookie()`, dan `checkCookie()` agar informasi pengguna dapat disimpan serta dikenali ketika kembali mengunjungi halaman web.

## Spesifications

| Komponen | Keterangan |
|---|---|
| Cookies | Data kecil berbentuk file teks untuk menyimpan informasi pengguna. |
| `document.cookie` | Properti untuk membuat, membaca, mengubah, dan menghapus cookies. |
| Name-value pairs | Bentuk penyimpanan cookies berupa pasangan nama dan nilai. |
| `expires` | Parameter untuk menentukan tanggal kedaluwarsa cookie dalam waktu UTC. |
| `path` | Parameter untuk menentukan jalur halaman tempat cookie berlaku. |
| `decodeURIComponent()` | Fungsi untuk mengembalikan teks yang telah dikodekan. |
| `split(';')` | Memisahkan string cookies berdasarkan tanda titik koma. |
| `setCookie()` | Fungsi untuk menyimpan cookie dengan waktu kedaluwarsa tertentu. |
| `getCookie()` | Fungsi untuk mengambil nilai cookie berdasarkan namanya. |
| `checkCookie()` | Fungsi untuk memeriksa cookie dan menampilkan pesan sambutan atau meminta nama pengguna. |

## Compability

| Penggunaan | Keterangan |
|---|---|
| Membuat cookie | Menggunakan `document.cookie` dengan pasangan nama dan nilai. |
| Membaca cookie | Mengambil seluruh pasangan cookie melalui `document.cookie`. |
| Mengubah cookie | Memberikan nilai baru dengan nama cookie yang sama. |
| Menghapus cookie | Mengatur `expires` ke tanggal yang sudah berlalu. |
| Mengatur masa berlaku | Menggunakan parameter `expires` dengan waktu UTC. |
| Mengatur jalur cookie | Menggunakan parameter `path`. |
| Dukungan browser | Cookies harus diaktifkan pada browser agar contoh dapat berjalan. |

## Reference

W3Schools. (n.d.). *JavaScript cookies*. https://www.w3schools.com/js/js_cookies.asp
