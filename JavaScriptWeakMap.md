---
date: 2026-12-24T09:00:00+07:00
title: "JavaScript WeakMap"
group: ""
sorts: 1
terms: "programing"
owner: Muhammad Hafidz Rahman Hakim
description: "Penjelasan JavaScript WeakMap, cara menyimpan pasangan kunci dan nilai dengan referensi lemah, pengelolaan memori, serta contoh penerapannya."
---

## General

`WeakMap` adalah struktur data JavaScript yang menyimpan pasangan **kunci dan nilai (key-value)**. Berbeda dari `Map` biasa, kunci pada `WeakMap` harus berupa objek atau simbol yang tidak terdaftar (*non-registered symbol*). Nilai yang disimpan dapat berupa berbagai tipe data.

WeakMap menggunakan referensi lemah terhadap kuncinya. Artinya, keberadaan sebuah kunci di dalam WeakMap tidak membuat objek tersebut tetap berada di memori. Jika objek itu sudah tidak memiliki referensi lain di dalam program, JavaScript dapat membersihkannya melalui proses *garbage collection*. Pasangan kunci dan nilainya kemudian ikut dihapus secara otomatis.

Struktur ini berguna untuk menyimpan informasi tambahan yang berkaitan dengan suatu objek tanpa menghalangi proses pembersihan memori.

## Attribute

Karakteristik dan metode utama `WeakMap`:

| Atribut/Metode | Keterangan |
|---|---|
| `new WeakMap()` | Membuat objek WeakMap baru. |
| Kunci berupa objek | Kunci harus berupa objek atau non-registered symbol; nilai primitif seperti string dan angka tidak dapat digunakan sebagai kunci. |
| `set(key, value)` | Menambahkan pasangan kunci dan nilai atau memperbarui nilai pada kunci tersebut. |
| `get(key)` | Mengambil nilai yang terhubung dengan kunci tertentu. |
| `has(key)` | Memeriksa apakah suatu kunci tersedia di dalam WeakMap. |
| `delete(key)` | Menghapus pasangan berdasarkan kunci yang diberikan. |
| Referensi lemah | WeakMap tidak mempertahankan objek kunci agar tetap hidup hanya karena objek itu digunakan sebagai kunci. |
| Pembersihan otomatis | Entri dapat dibersihkan ketika objek kunci tidak lagi memiliki referensi yang dapat dijangkau. |
| Tidak dapat diiterasi | Isi WeakMap tidak dapat ditelusuri menggunakan `for...of`, `forEach()`, atau metode `keys()`. |
| Tidak memiliki `size` | Jumlah entri tidak dapat diperoleh melalui properti `size`. |

## Example

Contoh berikut menggunakan skenario berbeda dari contoh pada sumber. Setiap potongan kode dapat dijalankan secara terpisah di lingkungan JavaScript.

### code snipet 1

**Menyimpan kategori produk**

```javascript
const productInfo = new WeakMap();

const product = { name: "Buku" };
productInfo.set(product, "Alat tulis dan bacaan");

console.log(productInfo.get(product));
```

**Penjelasan:** Objek `product` dipakai sebagai kunci, sedangkan kategori produk menjadi nilainya. `get()` mengambil kategori yang tersimpan.

### code snipet 2

**Memeriksa data pengguna**

```javascript
const userStatus = new WeakMap();

const user = { username: "rani" };
userStatus.set(user, "aktif");

console.log(userStatus.has(user));
```

**Penjelasan:** `has()` menghasilkan `true` karena objek `user` sudah ditambahkan ke WeakMap.

### code snipet 3

**Mengubah nilai yang tersimpan**

```javascript
const orderData = new WeakMap();

const order = { id: 101 };
orderData.set(order, "diproses");
orderData.set(order, "dikirim");

console.log(orderData.get(order));
```

**Penjelasan:** Pemanggilan `set()` kedua memperbarui nilai untuk kunci `order`, sehingga hasilnya adalah `dikirim`.

### code snipet 4

**Menghapus data objek**

```javascript
const employeeNotes = new WeakMap();

const employee = { name: "Dina" };
employeeNotes.set(employee, "Bagian administrasi");

employeeNotes.delete(employee);
console.log(employeeNotes.has(employee));
```

**Penjelasan:** `delete()` menghapus entri yang menggunakan objek `employee` sebagai kunci. Setelah dihapus, `has()` menghasilkan `false`.

### code snipet 5

**Menyimpan informasi tambahan pada objek kendaraan**

```javascript
const vehicleDetails = new WeakMap();

function addVehicle(brand, year) {
  const vehicle = { brand: brand };
  vehicleDetails.set(vehicle, year);
  return vehicle;
}

const myVehicle = addVehicle("Honda", 2022);
console.log(vehicleDetails.get(myVehicle));
```

**Penjelasan:** Fungsi membuat objek kendaraan lalu menyimpan tahun produksinya di WeakMap. Informasi tahun dapat diambil menggunakan objek kendaraan tersebut sebagai kunci.

## Security and Privacy

WeakMap bukan alat enkripsi atau mekanisme keamanan data. Referensi lemah hanya berkaitan dengan pengelolaan memori, bukan perlindungan kerahasiaan informasi.

Hal yang perlu diperhatikan:

- Jangan menyimpan kata sandi, token akses, atau informasi rahasia dengan anggapan bahwa WeakMap otomatis mengamankannya.
- Data yang disimpan tetap dapat diakses oleh kode yang memiliki referensi ke WeakMap dan kunci yang sesuai.
- Gunakan kontrol akses, validasi, dan mekanisme keamanan lain sesuai kebutuhan aplikasi.
- Hindari mencetak informasi sensitif ke konsol atau log.
- Penghapusan otomatis bergantung pada keterjangkauan referensi objek dan waktu kerja *garbage collector*; prosesnya tidak dapat dijadikan jadwal penghapusan yang pasti.

## Technical Summary

`WeakMap` merupakan objek bawaan JavaScript untuk menghubungkan kunci objek dengan suatu nilai melalui referensi lemah. Objek dibuat menggunakan `new WeakMap()`. Data dikelola dengan empat metode utama: `set()`, `get()`, `has()`, dan `delete()`.

Karena kuncinya direferensikan secara lemah, WeakMap cocok untuk metadata atau informasi tambahan yang mengikuti siklus hidup objek. Ketika objek kunci tidak lagi dapat dijangkau dari bagian program lainnya, entri terkait dapat dibersihkan oleh *garbage collector*.

WeakMap tidak menyediakan fasilitas untuk menghitung jumlah entri atau menelusuri seluruh isinya. Jika aplikasi membutuhkan iterasi, daftar kunci, atau properti `size`, gunakan `Map` biasa sebagai alternatif.

## Spesifications

| Spesifikasi | Keterangan |
|---|---|
| Nama teknologi | JavaScript `WeakMap` |
| Jenis | Struktur data koleksi key-value |
| Pembuatan | `new WeakMap()` |
| Tipe kunci | Objek atau non-registered symbol |
| Tipe nilai | Semua tipe nilai JavaScript |
| Metode inti | `set()`, `get()`, `has()`, `delete()` |
| Pengelolaan memori | Menggunakan referensi lemah dan mendukung garbage collection pada kunci yang tidak lagi terjangkau |
| Iterasi | Tidak didukung |
| Properti jumlah elemen | Tidak memiliki `size` |
| Lingkungan penggunaan | JavaScript pada browser modern dan lingkungan runtime JavaScript yang mendukung WeakMap |

## Compability

| Teknologi/Lingkungan | Kompatibilitas dan keterangan |
|---|---|
| Browser modern | Mendukung WeakMap pada browser yang menyediakan implementasi JavaScript modern. |
| Node.js | Dapat digunakan pada runtime Node.js yang mendukung fitur WeakMap. |
| JavaScript ES6 (ES2015) | WeakMap merupakan fitur standar JavaScript yang diperkenalkan pada ES2015. |
| `Map` | Sama-sama menyimpan pasangan key-value, tetapi Map dapat menggunakan berbagai tipe kunci dan dapat diiterasi. |
| `WeakSet` | Sama-sama menggunakan referensi lemah pada objek, tetapi WeakSet hanya menyimpan objek tanpa pasangan nilai. |
| TypeScript | Dapat menggunakan WeakMap melalui pustaka standar JavaScript dengan konfigurasi target dan library yang sesuai. |

## Reference

- https://www.w3schools.com/js/js_maps_weak.asp
