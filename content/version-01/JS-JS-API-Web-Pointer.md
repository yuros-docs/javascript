---
date: 2026-12-24T09:00:00+07:00
title: "Java Script Pointer Events API"
group: "JavaScript"
sorts: 209
terms: "programing"
owner: Insan Muliananda Hafiizh
description: "Guide to the JavaScript Pointer Events API for handling mouse, pen, and touch input unifiedly, with five extra examples."
---

# JavaScript Pointer Events API

## General
Pointer Events API adalah standar web modern yang menyediakan model input terpadu untuk menangani berbagai perangkat penunjuk seperti mouse, pena/stylus, dan sentuhan jari (*touch*) dalam satu sistem event yang konsisten[cite: 3].

## Attributes
| Event / Properti / Fitur | Pengertian |
|---|---|
| `pointerdown` | Dipicu saat pointer aktif (tombol ditekan atau kontak fisik dimulai)[cite: 3] |
| `pointerup` | Dipicu saat pointer tidak lagi aktif (tombol dilepas atau kontak berakhir)[cite: 3] |
| `pointermove` | Dipicu saat koordinat posisi pointer berubah[cite: 3] |
| `pointerover` | Dipicu saat pointer masuk ke area suatu elemen[cite: 3] |
| `pointerout` | Dipicu saat pointer keluar dari area suatu elemen[cite: 3] |
| `pointerenter` | Mirip `pointerover`, tetapi tidak melakukan *bubbling* pada hierarki DOM[cite: 3] |
| `pointerleave` | Mirip `pointerout`, tetapi tidak melakukan *bubbling* pada hierarki DOM[cite: 3] |
| `pointercancel` | Dipicu saat interaksi pointer dibatalkan oleh sistem (misalnya muncul menu sistem OS)[cite: 3] |
| `pointerId` | ID unik untuk tiap pointer, berguna untuk melacak multi-sentuh[cite: 3] |
| `pointerType` | String jenis perangkat input: `"mouse"`, `"pen"`, atau `"touch"`[cite: 3] |
| `isPrimary` | Nilai boolean `true` untuk pointer utama (misalnya jari pertama pada multi-touch)[cite: 3] |
| `pressure` | Nilai ternormalisasi (`0` sampai `1`) yang menunjukkan tekanan pointer[cite: 3] |
| `setPointerCapture()` | Metode agar elemen tetap menerima event pointer meski pointer bergerak keluar batas elemen[cite: 3] |
| `pointer-events` (CSS) | Properti CSS (`none` atau `auto`) untuk mengatur apakah elemen bisa menjadi target interaksi pointer[cite: 3] |

## Examples

### Mendeteksi Jenis dan Posisi Pointer Saat Ditekan, Digerakkan, dan Dilepas
Event `pointerdown`, `pointermove`, dan `pointerup` dapat dipasang pada elemen untuk membaca koordinat serta jenis perangkat (`event.pointerType`)[cite: 3].

#### Contoh asli
```javascript
const box = document.getElementById("box");
const demo = document.getElementById("demo");

box.addEventListener("pointerdown", function(event) {
  demo.innerHTML = "pointerdown at " + event.offsetX + ", " + event.offsetY +
  " (" + event.pointerType + ")";
});

box.addEventListener("pointermove", function(event) {
  demo.innerHTML = "pointermove at " + event.offsetX + ", " + event.offsetY +
  " (" + event.pointerType + ")";
});

box.addEventListener("pointerup", function(event) {
  demo.innerHTML = "pointerup at " + event.offsetX + ", " + event.offsetY +
  " (" + event.pointerType + ")";
});
```

#### 5 contoh tambahan
**1.**
```javascript
const area = document.getElementById("area");
area.addEventListener("pointerdown", function(event) {
  console.log("Jenis pointer:", event.pointerType);
});
```

**2.**
```javascript
const papan = document.getElementById("papan");
papan.addEventListener("pointermove", function(event) {
  console.log("Posisi X:", event.offsetX, "Posisi Y:", event.offsetY);
});
```

**3.**
```javascript
const tombol = document.getElementById("tombol");
tombol.addEventListener("pointerup", function(event) {
  console.log("Pointer dilepas dengan ID:", event.pointerId);
});
```

**4.**
```javascript
const kanvas = document.getElementById("kanvas");
kanvas.addEventListener("pointerdown", function(event) {
  console.log("Tekanan pointer:", event.pressure);
});
```

**5.**
```javascript
const kartu = document.getElementById("kartu");
kartu.addEventListener("pointerenter", function(event) {
  console.log("Pointer utama masuk:", event.isPrimary);
});
```

## Security and Privacy
Event pointer berjalan di sisi klien pada halaman web; berhati-hatilah agar pencatatan koordinat atau aktivitas sentuhan tidak merekam informasi sensitif pengguna tanpa keperluan yang jelas.

## Technical Summary
Antarmuka `PointerEvent` mewarisi properti dari `MouseEvent` dan menambahkan atribut spesifik seperti `pointerId`, `pointerType`, `isPrimary`, `pressure`, `tiltX`, `tiltY`, `width`, dan `height`, serta mendukung pelacakan multi-sentuh[cite: 3].

## Specifications
Standar W3C Pointer Events API (Web API) dan properti CSS `pointer-events`[cite: 3].

## Compatibility
Didukung luas pada browser web modern untuk perangkat desktop maupun layar sentuh/pena; menggunakan properti CSS `touch-action` umumnya membantu mengatur perilaku gulir/gestur sentuh di browser.

## References
W3Schools Pointer Events API: https://www.w3schools.com/js/js_api_pointer_events.asp[cite: 3]