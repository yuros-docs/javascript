---
date: 2026-12-28T15:00:00+07:00
title: "JavaScript Web Storage API"
group: "JavaScript"
sorts: 210
terms: "programing"
owner: Sinta Nurjannah 
description: "Complete documentation regarding Web Storage API in JavaScript (localStorage and sessionStorage)."
---

## General
**Web Storage API** adalah sintaks sederhana pada JavaScript yang memungkinkan peramban web (*browser*) untuk menyimpan dan mengambil data dalam bentuk pasangan *key-value* (kunci dan nilai) secara lokal di perangkat pengguna. Berbeda dengan *cookie*, data yang disimpan menggunakan Web Storage tidak dikirimkan secara otomatis ke server pada setiap permintaan HTTP, serta memiliki kapasitas penyimpanan yang jauh lebih besar (umumnya minimal 5 MB per asal/*origin*).

Terdapat dua mekanisme utama dalam Web Storage API:
1. **`localStorage`**: Menyimpan data tanpa batas waktu kedaluwarsa. Data akan tetap tersimpan meskipun tab atau jendela peramban ditutup, dan baru hilang jika dihapus secara manual oleh pengguna atau melalui kode JavaScript.
2. **`sessionStorage`**: Menyimpan data hanya selama satu sesi tab peramban berlangsung. Data akan tetap ada saat halaman di-*refresh*, namun akan otomatis terhapus ketika tab atau jendela peramban tersebut ditutup.

## Attribute
Properti dan metode utama yang dimiliki oleh objek `localStorage` dan `sessionStorage` adalah sebagai berikut:

- **`length`**: Properti (*read-only*) yang mengembalikan jumlah pasangan *key-value* yang saat ini tersimpan di dalam objek penyimpanan.
- **`key(index)`**: Metode yang mengembalikan nama kunci (*key*) pada urutan indeks tertentu.
- **`getItem(key)`**: Metode untuk mengambil nilai (*value*) yang terhubung dengan nama kunci tertentu. Mengembalikan `null` jika kunci tidak ditemukan.
- **`setItem(key, value)`**: Metode untuk menambahkan pasangan *key-value* baru, atau memperbarui nilainya jika kunci tersebut sudah ada. Semua data disimpan dalam bentuk *string*.
- **`removeItem(key)`**: Metode untuk menghapus pasangan *key-value* tertentu berdasarkan nama kuncinya.
- **`clear()`**: Metode untuk menghapus seluruh data yang ada di dalam objek penyimpanan untuk asal (*origin*) tersebut.

## Example

### Contoh  1
Menyimpan dan mengambil data menggunakan `localStorage` dengan metode `setItem()` dan `getItem()`.
```javascript
// Menyimpan data ke localStorage
localStorage.setItem("namaPengguna", "Andi");

// Mengambil data dari localStorage
const nama = localStorage.getItem("namaPengguna");
console.log("Halo, " + nama);
```

**Output:**
```text
Halo, Andi
```

### Contoh 2
Menyimpan dan mengambil data sementara selama satu sesi menggunakan `sessionStorage`.
```javascript
// Menyimpan status login sementara di tab ini
sessionStorage.setItem("statusLogin", "Aktif");

// Membaca nilai dari sessionStorage
const status = sessionStorage.getItem("statusLogin");
console.log("Status Sesi:", status);
```

**Output:**
```text
Status Sesi: Aktif
```

### Contoh 3
Menyimpan objek JavaScript ke dalam `localStorage` menggunakan `JSON.stringify()` dan membacanya kembali dengan `JSON.parse()` (karena Web Storage hanya mendukung tipe data *string*).
```javascript
const pengaturan = { tema: "gelap", bahasa: "id" };

// Konversi objek ke string JSON sebelum disimpan
localStorage.setItem("pengaturan", JSON.stringify(pengaturan));

// Ambil string dan konversi kembali ke objek
const hasil = JSON.parse(localStorage.getItem("pengaturan"));
console.log("Tema aktif:", hasil.tema);
```

**Output:**
```text
Tema aktif: gelap
```

### Contoh 4
Memeriksa jumlah data dengan properti `length` dan mengambil nama kunci menggunakan `key(index)`.
```javascript
localStorage.clear();
localStorage.setItem("kota", "Jakarta");
localStorage.setItem("kodePos", "13310");

console.log("Jumlah data:", localStorage.length);
console.log("Kunci pertama:", localStorage.key(0));
```

**Output:**
```text
Jumlah data: 2
Kunci pertama: kota
```

### Contoh 5
Menghapus satu data tertentu menggunakan `removeItem()` dan menghapus seluruh data dengan `clear()`.
```javascript
localStorage.setItem("itemA", "Buku");
localStorage.setItem("itemB", "Pena");

// Menghapus satu item saja
localStorage.removeItem("itemA");
console.log("itemA:", localStorage.getItem("itemA"));
console.log("itemB:", localStorage.getItem("itemB"));

// Menghapus semua sisa item
localStorage.clear();
console.log("Sisa data:", localStorage.length);
```

**Output:**
```text
itemA: null
itemB: Pena
Sisa data: 0
```

## Security and Privacy
- **Rentan terhadap Serangan XSS (*Cross-Site Scripting*)**: Data di dalam `localStorage` dan `sessionStorage` dapat diakses oleh seluruh skrip JavaScript yang berjalan pada domain yang sama. Jika situs rentan terhadap XSS, penyerang dapat mencuri data yang tersimpan.
- **Hindari Menyimpan Data Sensitif**: Jangan pernah menyimpan kata sandi, nomor kartu kredit, informasi pribadi yang rahasia, atau token autentikasi kritis di dalam Web Storage. Gunakan *cookie* dengan atribut `HttpOnly` dan `Secure` untuk data sesi yang sensitif.
- **Isolasi *Same-Origin Policy***: Peramban membatasi akses penyimpanan berdasarkan *origin* (kombinasi protokol, domain, dan *port*). Situs `https://a.com` tidak dapat membaca data milik `https://b.com`.
- **Kendali Pengguna**: Pengguna dapat melihat, mengubah, atau menghapus data Web Storage kapan saja melalui *Developer Tools* atau pengaturan riwayat peramban.

## Technical Summary
- **Struktur Data**: Penyimpanan berbasis *key-value* di mana kunci maupun nilai wajib berupa *string* (UTF-16). Tipe data lain seperti angka, boolean, array, atau objek akan dikonversi menjadi *string*.
- **Eksekusi Sinkronus**: Semua operasi baca dan tulis pada Web Storage bersifat sinkronus (*synchronous*), yang berarti operasi dalam jumlah besar atau data berukuran sangat besar dapat memblokir *main thread* dan memperlambat antarmuka pengguna.
- **Kapasitas Penyimpanan**: Sebagian besar peramban modern menyediakan kuota penyimpanan sekitar 5 MB per *origin* untuk masing-masing `localStorage` dan `sessionStorage`.
- **Event `storage`**: Perubahan yang terjadi pada `localStorage` akan memicu `storage` *event* pada tab atau jendela lain yang membuka *origin* yang sama, sehingga memungkinkan sinkronisasi data antar-tab.

## Spesifications
| Spesifikasi | Status / Standar | Keterangan |
| --- | --- | --- |
| **HTML Living Standard** | Standard | Mendefinisikan antarmuka `Storage`, `window.localStorage`, dan `window.sessionStorage`. |
| **W3C Web Storage (Second Edition)** | Recommendation (sebelumnya) | Standar historis yang kini pemeliharaannya disatukan ke dalam WHATWG HTML Living Standard. |

## Compability
| Peramban Web | `localStorage` | `sessionStorage` | Versi Minimum Dukungan |
| --- | --- | --- | --- |
| **Google Chrome** | Didukung | Didukung | Versi 4+ |
| **Mozilla Firefox** | Didukung | Didukung | Versi 3.5+ |
| **Apple Safari** | Didukung | Didukung | Versi 4+ |
| **Microsoft Edge** | Didukung | Didukung | Versi 12+ |
| **Opera** | Didukung | Didukung | Versi 10.5+ |
| **Internet Explorer** | Didukung | Didukung | Versi 8+ |

## Reference
- W3Schools. (2026). *Web Storage API*. Refsnes Data. Diakses pada 28  Desember 2026 dari https://www.w3schools.com/js/js_api_web_storage.asp