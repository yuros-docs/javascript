---
date: 2026-12-27T01:02:00+07:00
title: "JavaScript async and await"
group: "javascript"
sorts: 244
terms: "programming"
owner: Aylaffaiqa
description: "Terjemahan materi JavaScript async and await beserta lima contoh penerapan kode dan output-nya."
---

## General

**JavaScript async and await** membahas sintaks pemrograman asinkron berbasis *Promise* yang memungkinkan alur eksekusi ditulis secara berurutan tanpa *nesting* berlebih. Fungsi `async` selalu mengembalikan *Promise*, sedangkan `await` menjeda eksekusi fungsi `async` tersebut hingga *Promise* selesai (*fulfilled* atau *rejected*).

## Attribute

- **Judul Halaman:** JavaScript async and await
- **Bahasa Pemrograman:** JavaScript
- **Topik Utama:** `async`, `await`, *Promise*, `try...catch`, *top-level await*
- **Penulis / Penguji:** Aylaffaiqa
- **Tanggal Pembaruan:** 2026-12-27
- **Format Keluaran:** Markdown (`.md`) dengan blok kode dan blok `**Output**`

## Example

### code snipet 1

Fungsi `async` mengembalikan nilai yang otomatis dibungkus menjadi `Promise`:

```javascript
async function ambilSalam() {
  return "Halo dari JavaScript";
}

ambilSalam().then((pesan) => {
  console.log(pesan);
});
```

**Output**

```text
Halo dari JavaScript
```

### code snipet 2

Urutan eksekusi *event loop* saat `await` menjeda fungsi `async`:

```javascript
console.log("Mulai");

async function muatData() {
  await Promise.resolve("data siap");
  console.log("Selesai");
}

muatData();
console.log("Lanjut");
```

**Output**

```text
Mulai
Lanjut
Selesai
```

### code snipet 3

Menangani *rejected Promise* menggunakan `try...catch`:

```javascript
async function cekKoneksi(berhasil) {
  try {
    const hasil = await (berhasil
      ? Promise.resolve("Server terhubung")
      : Promise.reject(new Error("Koneksi terputus")));
    console.log(hasil);
  } catch (err) {
    console.log("Gagal:", err.message);
  }
}

cekKoneksi(false);
```

**Output**

```text
Gagal: Koneksi terputus
```

### code snipet 4

Menjalankan beberapa operasi asinkron secara berurutan dengan `await`:

```javascript
const langkah1 = () => Promise.resolve("Unduh");
const langkah2 = (nilai) => Promise.resolve(`${nilai} -> Proses`);
const langkah3 = (nilai) => Promise.resolve(`${nilai} -> Simpan`);

async function jalankan() {
  const r1 = await langkah1();
  const r2 = await langkah2(r1);
  const r3 = await langkah3(r2);
  console.log(r3);
}

jalankan();
```

**Output**

```text
Unduh -> Proses -> Simpan
```

### code snipet 5

Mengembalikan nilai *fallback* saat *Promise* ditolak di dalam blok `try...catch`:

```javascript
async function bacaCatatan() {
  try {
    return await Promise.reject(new Error("Arsip kosong"));
  } catch {
    return "Catatan cadangan";
  }
}

bacaCatatan().then((isi) => console.log(isi));
```

**Output**

```text
Catatan cadangan
```

## Security and Privacy

Menyimpan pesan error mentah dari *rejected Promise* atau panggilan jaringan ke UI dapat membocorkan detail infrastruktur maupun kredensial. Selalu tangkap error dengan `try...catch`, hindari *unhandled rejection*, dan sanitasi data sensitif sebelum ditampilkan atau dicatat.

## Technical Summary

Di balik layar, `async/await` merupakan gula sintaksis di atas *Promise* dan *microtask queue*. Saat menemui `await`, fungsi menangguhkan kelanjutannya dan menjadwalkan sisa tubuh fungsi sebagai *microtask* setelah *Promise* terselesaikan, sementara *thread* utama tetap melayani *event* lain.

## Spesifications

* **Deklarasi Fungsi:** `async function`, `async () => {}`
* **Operator Penantian:** `await <Promise | Thenable | Value>`
* **Penanganan Error:** `try { ... } catch (error) { ... } finally { ... }`
* **Konteks Valid:** Fungsi `async` dan *top-level* modul ES

## Compability

| Teknologi / Target | Tingkat Kompatibilitas | Catatan |
| --- | --- | --- |
| Browser Modern (Chrome, Firefox, Safari, Edge) | Penuh | `async/await` sejak ES2017; *top-level await* sejak ES2022 |
| Node.js, Deno & Bun | Penuh | Didukung penuh pada versi LTS/modern |
| Lingkungan *Legacy* (ES5 / IE) | Tidak Didukung | Memerlukan *transpiler* (misalnya Babel) dan *polyfill* `Promise` |

## Reference

* Ecma International. (2024). *ECMAScript Language Specification: Async Functions*. https://tc39.es/ecma262/
* MDN Web Docs. (2025). *async function*. Mozilla. https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/async_function
* W3Schools. (2025). *JavaScript async/await*. W3Schools Online Web Tutorials. https://www.w3schools.com/js/js_async.asp
