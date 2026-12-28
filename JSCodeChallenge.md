---
date: 2026-12-28T14:00:00+07:00
title: "JavaScript Objects Code Challenge"
group: "JavaScript"
sorts: 1
terms: "programing"
owner: Sinta Nurjannah 
description: "Panduan ringkas dan sederhana untuk latihan tantangan objek (Objects Code Challenge) di JavaScript beserta contoh kode dan output."
---

## General
Halaman tantangan objek di JavaScript dirancang untuk menguji pemahaman dasar tentang cara membuat, membaca, mengubah, dan memakai objek sebagai wadah data berbentuk pasangan kunci-nilai (*key-value pairs*). Pada praktik latihan ini, fokus utamanya adalah memastikan struktur objek sesuai instruksi soal, nama properti tepat, serta nilai atau *method* yang dihasilkan dapat diverifikasi.

## Attribute
- Literal Objek: `{ kunci: nilai }` untuk mendefinisikan data terstruktur.
- Akses Properti: *Dot notation* (`obj.kunci`) dan *bracket notation* (`obj["kunci"]`).
- Mutasi Data: Menambah, mengubah, atau menghapus properti (`delete obj.kunci`).
- Method Objek: Fungsi yang disimpan di dalam properti objek.
- Utilitas Inti: `Object.keys()`, `Object.values()`, dan *destructuring*.

## Example

### Contoh 1
Membuat dan Membaca Objek Profil Buku
```javascript
const buku = {
  judul: "Dasar Katalogisasi",
  tahun: 2025,
  tersedia: true
};

console.log(buku.judul);

```

**Output:**
```text
Dasar Katalogisasi
```

### Contoh 2
Mengubah dan Menambah Properti Objek
```javascript
const anggota = { nama: "Dina", aktif: false };
anggota.aktif = true;
anggota["nomorKartu"] = "LIB-042";

console.log(anggota);

```

**Output:**
```text
{ nama: 'Dina', aktif: true, nomorKartu: 'LIB-042' }
```

### Contoh 3
Method Sederhana di Dalam Objek
```javascript
const rak = {
  lokasi: "Lantai 2",
  jumlahBuku: 120,
  ringkasan() {
    return `${this.lokasi}: ${this.jumlahBuku} buku`;
  }
};

console.log(rak.ringkasan());

```

**Output:**
```text
Lantai 2: 120 buku
```

### Contoh 4
Destructuring Properti Objek
```javascript
const koleksi = { kode: "DDC-025", bahasa: "id" };
const { kode, bahasa } = koleksi;

console.log(kode, "-", bahasa);

```

**Output:**
```text
DDC-025 - id
```

### Contoh 5
Mengambil Daftar Kunci dengan `Object.keys()`
```javascript
const metadata = { pencipta: "Arsip Kota", format: "MARC21" };
console.log(Object.keys(metadata));
```

**Output:**
```text
[ 'pencipta', 'format' ]
```

## Security and Privacy

- Prototype Pollution: Hindari menyalin objek dari input pengguna secara langsung tanpa validasi kunci (seperti `__proto__`, `constructor`, atau `prototype`) agar struktur objek inti tidak tercemar.
- Data Sensitif pada Objek Klien: Jangan menyimpan token rahasia atau kredensial di dalam objek yang mudah diakses lewat *console* atau *global scope* peramban.

## Technical Summary
Objek di JavaScript adalah koleksi properti yang dipetakan ke referensi memori; mendeklarasikan objek dengan `const` menjaga *binding* variabelnya tetap, tetapi isi propertinya masih dapat diubah kecuali dibekukan dengan `Object.freeze()`. Pemanggilan *method* bergantung pada cara fungsi dipanggil (`call-site`) yang menentukan nilai `this`.

## Spesifications
- Standar: ECMAScript (ES5 untuk `Object.keys()`, ES6/ES2015 untuk *shorthand method* dan *destructuring*).
- Tipe Nilai: Object (`typeof {} === "object"`).
- Kunci Properti: String atau `Symbol` (kunci non-string akan dikonversi ke string).

## Compability
| Teknologi / Browser | Dukungan Minimum | Keterangan |
| --- | --- | --- |
| Google Chrome | Versi 51 | Mendukung literal, method shorthand, dan destructuring |
| Mozilla Firefox | Versi 55 | Mendukung penuh fitur pada contoh |
| Safari | Versi 10 | Mendukung penuh fitur pada contoh |
| Microsoft Edge | Versi 15 | Mendukung penuh fitur pada contoh |
| Node.js | Versi 6.5.0 | Mendukung penuh fitur pada contoh |

## Reference
- W3Schools. (n.d.). *JavaScript Objects Code Challenge*. Diakses pada 28 Desember 2026 dari https://www.w3schools.com/js/js_challenges_objects.asp