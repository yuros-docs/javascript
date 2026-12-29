---
date: 2026-12-29T10:00:00+07:00
title: "JavaScript Loading JSON"
group: ""
sorts: 1
terms: "programing"
owner: Muhammad Hafidz Rahman Hakim
description: "Dokumentasi tentang cara memuat, membaca, memeriksa, dan mengirim data JSON menggunakan JavaScript Fetch API."
---

## General

**Loading JSON** adalah proses mengambil data berformat JSON dari sebuah file atau server, kemudian mengolahnya menggunakan JavaScript. JSON (*JavaScript Object Notation*) merupakan format pertukaran data yang umum digunakan untuk mengirim dan menerima informasi pada aplikasi web.

Cara modern untuk mengambil data tersebut adalah menggunakan fungsi `fetch()`. Fungsi ini mengirim permintaan ke alamat sumber data dan menghasilkan sebuah Promise. Setelah respons diterima, metode `response.json()` dapat digunakan untuk membaca isi respons, menguraikan teks JSON, lalu mengubahnya menjadi nilai JavaScript seperti objek atau array.

Selain membaca data, `fetch()` juga dapat digunakan untuk mengirim data ke server. Objek JavaScript perlu diubah menjadi teks JSON menggunakan `JSON.stringify()`, biasanya dengan metode HTTP `POST` dan header `Content-Type: application/json`.

## Attribute

| Komponen | Penjelasan |
|---|---|
| `fetch()` | Mengirim permintaan HTTP ke file atau server dan menghasilkan Promise berisi respons. |
| `response` | Objek yang memuat informasi hasil permintaan dari server. |
| `response.json()` | Membaca isi respons dan menguraikan JSON menjadi nilai JavaScript. |
| `response.ok` | Bernilai `true` jika respons memiliki status HTTP yang menunjukkan keberhasilan, dan `false` jika tidak. |
| `response.status` | Menyediakan kode status HTTP, misalnya `200`, `404`, atau `500`. |
| `async` | Menandai fungsi yang dapat menggunakan `await` untuk menangani operasi asynchronous. |
| `await` | Menunggu Promise selesai sebelum menjalankan langkah berikutnya di dalam fungsi `async`. |
| `try...catch` | Menangani kesalahan yang terjadi ketika permintaan atau pengolahan data dilakukan. |
| `Promise.all()` | Menjalankan beberapa Promise secara bersamaan dan menunggu semuanya selesai. |
| `JSON.stringify()` | Mengubah objek atau nilai JavaScript menjadi teks JSON. |
| `method` | Menentukan metode HTTP yang digunakan, misalnya `GET` atau `POST`. |
| `headers` | Mengirim informasi tambahan tentang permintaan, termasuk jenis konten. |
| `body` | Berisi data yang dikirim ke server. Untuk JSON, isinya berupa teks hasil `JSON.stringify()`. |
| `Content-Type` | Header yang menjelaskan format data pada isi permintaan; untuk JSON menggunakan `application/json`. |

## Example

Contoh berikut menggunakan kasus yang berbeda dari contoh pada sumber. Nama file dan alamat API hanya ilustrasi; sesuaikan dengan file atau layanan server yang tersedia. Jalankan contoh pemuatan file melalui server lokal, bukan sekadar membuka file HTML langsung, agar permintaan `fetch()` dapat berjalan dengan benar.

### code snipet 1

**Mengambil informasi jadwal kegiatan dari file JSON**

Misalnya tersedia file `jadwal.json`:

```json
{
  "kegiatan": "Seminar Teknologi",
  "lokasi": "Aula Utama",
  "jam": "09.00"
}
```

JavaScript untuk membaca nama kegiatannya:

```javascript
async function tampilkanJadwal() {
  const response = await fetch("jadwal.json");
  const jadwal = await response.json();

  console.log(jadwal.kegiatan);
}

tampilkanJadwal();
```

### code snipet 2

**Membaca daftar menu dari JSON berbentuk array**

Misalnya file `menu.json` berisi:

```json
[
  { "nama": "Nasi Goreng", "harga": 18000 },
  { "nama": "Mie Ayam", "harga": 15000 },
  { "nama": "Soto", "harga": 17000 }
]
```

Kode berikut menampilkan setiap menu:

```javascript
async function tampilkanMenu() {
  const response = await fetch("menu.json");
  const daftarMenu = await response.json();

  daftarMenu.forEach((menu) => {
    console.log(menu.nama + ": Rp" + menu.harga);
  });
}

tampilkanMenu();
```

### code snipet 3

**Memeriksa status respons sebelum membaca data**

Pemeriksaan `response.ok` diperlukan karena `fetch()` tidak otomatis menganggap status HTTP seperti 404 sebagai kegagalan Promise.

```javascript
async function ambilProfil() {
  const response = await fetch("profil.json");

  if (!response.ok) {
    console.log("Data gagal dimuat. Kode:", response.status);
    return;
  }

  const profil = await response.json();
  console.log("Nama pengguna:", profil.nama);
}

ambilProfil();
```

### code snipet 4

**Mengambil dua file JSON secara bersamaan**

Jika dua sumber data tidak saling bergantung, `Promise.all()` dapat digunakan agar permintaannya berjalan secara paralel.

```javascript
async function muatInformasi() {
  try {
    const [beritaResponse, acaraResponse] = await Promise.all([
      fetch("berita.json"),
      fetch("acara.json")
    ]);

    if (!beritaResponse.ok || !acaraResponse.ok) {
      throw new Error("Salah satu file tidak berhasil dimuat");
    }

    const berita = await beritaResponse.json();
    const acara = await acaraResponse.json();

    console.log("Jumlah berita:", berita.length);
    console.log("Jumlah acara:", acara.length);
  } catch (error) {
    console.log("Terjadi kesalahan:", error.message);
  }
}

muatInformasi();
```

### code snipet 5

**Mengirim data pendaftaran ke server dalam format JSON**

Contoh ini mengirim data ke endpoint API ilustratif `/api/pendaftaran`. Endpoint tersebut harus disediakan oleh server yang digunakan.

```javascript
async function kirimPendaftaran() {
  const pendaftar = {
    nama: "Rani",
    program: "Desain Grafis"
  };

  try {
    const response = await fetch("/api/pendaftaran", {
      method: "POST",
      headers: {
        "Content-Type": "application/json"
      },
      body: JSON.stringify(pendaftar)
    });

    if (!response.ok) {
      throw new Error("Permintaan gagal: " + response.status);
    }

    const hasil = await response.json();
    console.log("Respons server:", hasil);
  } catch (error) {
    console.log("Gagal mengirim data:", error.message);
  }
}

kirimPendaftaran();
```

## Security and Privacy

- **Gunakan HTTPS:** Saat mengambil atau mengirim data yang melewati jaringan, gunakan HTTPS agar komunikasi antara browser dan server terenkripsi selama perjalanan.
- **Validasi data dari server:** Jangan langsung menganggap isi JSON selalu benar. Periksa tipe, format, dan kelengkapan data sebelum menggunakannya.
- **Tangani kegagalan permintaan:** Periksa `response.ok` dan gunakan `try...catch` agar kesalahan jaringan maupun respons HTTP dapat ditangani dengan baik.
- **Hindari menyimpan rahasia di kode sisi klien:** Token rahasia, kata sandi, dan kunci privat tidak boleh ditanamkan dalam JavaScript yang dikirim ke browser.
- **Jangan memasukkan data secara sembarangan ke HTML:** Jika data JSON ditampilkan pada halaman, gunakan `textContent` untuk teks biasa. Hindari memasukkan data tidak tepercaya melalui `innerHTML` karena dapat membuka risiko injeksi HTML atau skrip.
- **Batasi data pribadi:** Kirim dan tampilkan hanya informasi yang diperlukan. Atur autentikasi, otorisasi, dan kebijakan akses pada sisi server.

## Technical Summary

| Aspek | Ringkasan |
|---|---|
| Teknologi | JavaScript dan JSON |
| API utama | Fetch API |
| Membaca data | `fetch()` dilanjutkan dengan `response.json()` |
| Mengirim data | `fetch()` dengan opsi permintaan dan `JSON.stringify()` |
| Pola asynchronous | `async` dan `await` |
| Penanganan kesalahan | `response.ok`, `response.status`, dan `try...catch` |
| Permintaan paralel | `Promise.all()` |
| Format header JSON | `Content-Type: application/json` |
| Metode HTTP umum | `GET` untuk mengambil data dan `POST` untuk mengirim data baru |

Alur umum pemuatan JSON:

1. Jalankan `fetch()` dengan alamat file atau endpoint API.
2. Tunggu respons menggunakan `await`.
3. Periksa `response.ok` untuk memastikan respons HTTP berhasil.
4. Uraikan isi respons dengan `response.json()`.
5. Gunakan objek atau array hasil penguraian sesuai kebutuhan aplikasi.

Untuk pengiriman data, siapkan objek JavaScript, ubah menjadi teks JSON dengan `JSON.stringify()`, lalu kirim melalui `fetch()` menggunakan metode dan header yang sesuai.

## Spesifications

| Spesifikasi | Keterangan |
|---|---|
| Bahasa pemrograman | JavaScript |
| Format pertukaran data | JSON (*JavaScript Object Notation*) |
| Antarmuka permintaan jaringan | Fetch API |
| Model operasi | Asynchronous berbasis Promise |
| Fungsi penguraian | `Response.json()` |
| Fungsi serialisasi | `JSON.stringify()` |
| Protokol komunikasi | Umumnya HTTP atau HTTPS |
| Jenis respons | Dapat berupa objek, array, string, angka, boolean, atau `null` sesuai JSON yang diterima |
| Ekstensi file umum | `.json` |

## Compability

| Teknologi / Lingkungan | Kompatibilitas dan Keterangan |
|---|---|
| Browser modern | Mendukung Fetch API dan JSON secara langsung. |
| HTML | Dapat menampilkan data hasil pemuatan JSON melalui manipulasi DOM dengan JavaScript. |
| CSS | Dapat digunakan untuk mengatur tampilan elemen yang diisi berdasarkan data JSON. |
| REST API | Umumnya menggunakan JSON sebagai format data permintaan dan respons. |
| Node.js | Menyediakan dukungan `fetch()` pada versi modern; ketersediaan dan detailnya bergantung pada versi runtime. |
| Server web | Dapat menerima JSON melalui endpoint yang mendukung metode HTTP dan header yang sesuai. |
| TypeScript | Dapat menggunakan Fetch API, tetapi tipe data respons perlu didefinisikan atau diperiksa karena hasil JSON tidak otomatis aman secara tipe. |

## Reference

- https://www.w3schools.com/js/js_json_server.asp
