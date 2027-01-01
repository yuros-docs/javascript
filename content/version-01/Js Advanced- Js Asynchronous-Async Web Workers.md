---
date: 2026-12-28T18:07:00+07:00
title: "JavaScript Async Web Workers"
group: "JS Asynchronous"
sorts: 234
terms: "programing"
owner: Safarah Nadia Shifa
description: "How to run background JavaScript tasks in separate threads using the Web Workers API to keep the browser UI responsive."
---

## General
Secara bawaan, JavaScript di browser berjalan di satu thread utama (*main thread*). Artinya, jika ada proses komputasi berat—seperti mengolah gambar besar atau perulangan jutaan data—halaman web bisa terasa macet atau tidak merespons klik pengguna sampai proses itu selesai.

**Web Worker** hadir untuk memecahkan masalah ini. Ia memungkinkan kita menjalankan file JavaScript terpisah di *background thread* tanpa mengganggu kelancaran antarmuka pengguna (UI). Komunikasi antara thread utama dan worker dilakukan dengan mengirim pesan secara asinkron.

## Attribute
- **`new Worker("file.js")`**: Membuat instance worker baru dari file skrip terpisah.
- **`postMessage()`**: Mengirim data antara halaman utama dan worker.
- **`onmessage`**: Event handler untuk menerima pesan yang dikirim.
- **`terminate()`**: Menghentikan worker dari halaman utama untuk membebaskan memori.
- **Keterbatasan DOM**: Worker tidak punya akses langsung ke objek `window`, `document`, atau elemen DOM halaman.

## Example

### code snipet 1
Membuat dan menjalankan worker dari halaman utama.
```javascript
if (typeof Worker !== "undefined") {
  const worker = new Worker("worker.js");
  worker.onmessage = function(event) {
    console.log("Pesan dari worker:", event.data);
  };
  worker.postMessage(100000);
}
```

### code snipet 2
Isi file `worker.js` yang menerima data dan mengirim kembali hasil perhitungan.
```javascript
self.onmessage = function(event) {
  let total = 0;
  for (let i = 1; i <= event.data; i++) {
    total += i;
  }
  self.postMessage(total);
};
```

### code snipet 3
Menghentikan worker setelah tugas selesai menggunakan `terminate()`.
```javascript
const worker = new Worker("worker.js");
worker.onmessage = function(event) {
  console.log("Hasil:", event.data);
  worker.terminate();
};
worker.postMessage(500);
```

### code snipet 4
Menangani error dari dalam worker menggunakan `onerror`.
```javascript
const worker = new Worker("worker.js");
worker.onerror = function(err) {
  console.error("Terjadi error di worker:", err.message);
};
```

### code snipet 5
Mengirim objek terstruktur ke worker.
```javascript
const worker = new Worker("worker.js");
worker.postMessage({ tugas: "hitung", angka: [10, 20, 30] });
```

## Security and Privacy
Web Worker menerapkan kebijakan *Same-Origin Policy*. File skrip worker harus berasal dari domain, protokol, dan port yang sama dengan halaman pemanggilnya. Selain itu, browser biasanya membatasi jalannya worker ketika file HTML dibuka langsung melalui protokol lokal `file://`—gunakan server lokal (seperti Live Server atau XAMPP) saat mengujinya.

## Technical Summary
Data yang dikirim melalui `postMessage()` disalin menggunakan *Structured Clone Algorithm* (kecuali jika menggunakan *Transferable Objects* seperti `ArrayBuffer` untuk transfer memori tanpa salinan). Hal ini mencegah kondisi *race condition* karena thread utama dan worker tidak berbagi ruang memori secara langsung.

## Spesifications
- **API**: HTML Web Workers API
- **Komunikasi**: Berbasis pesan asinkron (`postMessage` / `onmessage`)
- **Akses yang diblokir**: `document`, `window`, `parent`
- **Akses yang tersedia**: `self`, `fetch()`, `setTimeout()`, `IndexedDB`

## Compability

| Browser | Status Dukungan | Versi Minimal |
| --- | --- | --- |
| Chrome | Didukung penuh | Chrome 4+ |
| Firefox | Didukung penuh | Firefox 3.5+ |
| Edge | Didukung penuh | Edge 12+ |
| Safari | Didukung penuh | Safari 4+ |

## Reference
- MDN Web Docs. (n.d.). *Using web workers—Web APIs*. Retrieved December 28, 2026, from https://developer.mozilla.org/en-US/docs/Web/API/Web_Workers_API/Using_web_workers
- W3Schools. (n.d.). *HTML web workers API*. Retrieved December 28, 2026, from https://www.w3schools.com/html/html5_webworkers.asp
