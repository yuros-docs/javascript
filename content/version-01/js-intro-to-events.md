---
date: 2026-12-29T09:01:00+07:00
title: "HTML Events"
group: "javascript"
sorts: 1
terms: "programing"
owner: Rizziq Akbar
description: "Documentation for HTML Events and inline event handler attributes in JavaScript, including single and double quotes, this.innerHTML, and calling functions."
---

## General
HTML Events adalah peristiwa yang terjadi pada elemen HTML atau dokumen—seperti tombol diklik, halaman selesai dimuat, kursor bergerak ke atas elemen, tombol papan ketik ditekan, atau nilai *input* berubah. Melalui HTML DOM, JavaScript dapat merespons peristiwa tersebut menggunakan atribut *event handler* *inline* (dengan kutip tunggal `<element event='...'>` atau kutip ganda `<element event="...">`), memperbarui elemen itu sendiri melalui `this.innerHTML`, atau memanggil fungsi JavaScript terpisah.

## Attribute

| Atribut / Anggota | Jenis | Deskripsi |
| :--- | :--- | :--- |
| `onclick` | Event attribute | Menjalankan kode atau fungsi JavaScript saat elemen diklik. |
| `onmouseover` | Event | Terjadi saat penunjuk tetikus digerakkan ke atas elemen. |
| `onload` | Event | Terjadi saat halaman web selesai dimuat. |
| `onkeydown` | Event | Terjadi saat tombol papan ketik ditekan. |
| `onchange` | Event | Terjadi saat nilai *input* HTML berubah. |
| `this.innerHTML` | DOM property | Mengubah konten HTML dari elemen yang memicu *event* itu sendiri. |

## Example

### 1. Handler Inline Mengubah Elemen Lain
Menampilkan waktu saat ini ke `#demo` saat tombol diklik.

```html
<button onclick="document.getElementById('demo').innerHTML = Date()">The time is?</button>
<p id="demo"></p>
```

### 2. Mengubah Konten Elemen Sendiri dengan `this`
Memperbarui teks di dalam tombol yang diklik secara langsung.

```html
<button onclick="this.innerHTML = Date()">The time is?</button>
```

### 3. Memanggil Fungsi JavaScript (`displayDate()`)
Memindahkan logika beberapa baris ke dalam fungsi di blok `<script>`.

```html
<button onclick="displayDate()">The time is?</button>
<p id="demo"></p>

<script>
function displayDate() {
  document.getElementById("demo").innerHTML = Date();
}
</script>
```

### 4. Sintaks Kutip Ganda di Dalam Atribut
Menulis ekspresi JavaScript dengan tanda kutip ganda yang di-*escape* di atribut *event*.

```html
<button onclick="document.getElementById(&quot;demo&quot;).innerHTML = Date()">Cek Waktu</button>
<p id="demo"></p>
```

### 5. Menggunakan `textContent` untuk Pembaruan Teks Aman
Alternatif fungsi *handler* yang menulis teks polos tanpa mem-parsing *markup* HTML.

```html
<button onclick="showSafeTime()">Cek Waktu Aman</button>
<p id="demo"></p>

<script>
function showSafeTime() {
  document.getElementById("demo").textContent = Date();
}
</script>
```

## Security and Privacy
Menulis data dinamis ke `innerHTML` pada *handler* *inline* berisiko memicu XSS jika nilainya berasal dari input pengguna; gunakan `addEventListener()` dan `textContent` pada kode produksi serta hindari menyisipkan rahasia di atribut HTML.

## Technical Summary
Atribut *event* HTML membungkus ekspresi atau pemanggilan fungsi menjadi *handler* yang dijalankan oleh *event loop* DOM, dengan `this` menunjuk ke elemen target saat peristiwa terjadi.

## Spesifications
HTML Living Standard Event Handlers & WHATWG DOM Events.

## Compability

| Teknologi / Target | Status Kompatibilitas | Catatan |
| :--- | :--- | :--- |
| Chrome / Edge | Didukung penuh | Atribut *event* *inline* dan DOM Events standar aktif. |
| Firefox / Safari | Didukung penuh | Perilaku `this` dan `onclick` konsisten. |
| Node.js / Non-DOM | Tidak tersedia | Memerlukan lingkungan peramban atau DOM. |

## Reference
- W3Schools. (n.d.). *JavaScript Events*. Retrieved December 29, 2026, from https://www.w3schools.com/js/js_events.asp
- MDN Web Docs. (n.d.). *Event reference*. Retrieved December 29, 2026, from https://developer.mozilla.org/en-US/docs/Web/Events
