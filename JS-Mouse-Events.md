---
date: 2026-12-29T05:40:00+07:00
title: "JS Mouse Events"
group: "JavaScript Tutorial"
sorts: 69
terms: ["programming"]
owner: ["Kayla Muthmainnah"]
description: "Translation and Documentation regarding Mouse Events in JavaScript"
---

## General
MouseEvent Object mewakili peristiwa (event) yang terjadi akibat interaksi pengguna dengan perangkat penunjuk (seperti mouse atau touchpad) 
pada elemen HTML, misalnya mengklik, mengklik ganda, menekan tombol mouse, atau menggerakkan kursor di atas elemen. 

## Attribute

| Event	      | Deskripsi
|-------------|--------------------------------------------------| 
| onclick     |	Terjadi saat pengguna mengklik elemen HTML       |
| ondblclick  |	Terjadi saat pengguna mengklik ganda elemen HTML |
| onmousedown |	Terjadi saat tombol mouse ditekan pada elemen    |
| onmouseup   |	Terjadi saat tombol mouse dilepas di atas elemen |
| onmouseover |	Terjadi saat kursor diarahkan ke atas elemen     |
| onmouseout  |	Terjadi saat kursor meninggalkan elemen          |
| onmousemove |	Terjadi saat kursor bergerak di atas elemen      |

## Example

### code snippet 1

Menangani klik tombol dengan `onclick`:

```html
<button onclick="alert('Tombol diklik!')">Klik Saya</button>
```

### code snippet 2

Menggunakan `addEventListener` untuk `click`:

```javascript
const btn = document.getElementById("myBtn");
btn.addEventListener("click", function() {
  console.log("Diklik!");
});
```

### code snippet 3

Mendeteksi kursor masuk (`mouseover`) dan keluar (`mouseout`):

```javascript
const box = document.getElementById("myBox");
box.addEventListener("mouseover", () => box.style.backgroundColor = "yellow");
box.addEventListener("mouseout", () => box.style.backgroundColor = "white");
```

### code snippet 4

Membaca koordinat posisi mouse (`clientX`, `clientY`):

```javascript
document.addEventListener("mousemove", function(event) {
  console.log("X: " + event.clientX + ", Y: " + event.clientY);
});
```

### code snippet 5

Mencegah menu klik kanan default dengan `contextmenu`:

```javascript
document.addEventListener("contextmenu", function(event) {
  event.preventDefault();
});
```

## Security and Privacy
Browser memproses event mouse di sisi klien. Jangan melacak pengguna lewat event ini tanpa persetujuan mereka.

## Technical Summary
- Event Object: Setiap fungsi handler menerima objek event yang memuat detail seperti koordinat (clientX, clientY) dan tombol mouse (button).

## Specifications
- API: HTML DOM / UI Events (MouseEvent)

## Compatibility

| Teknologi / Browser  | Status Kompatibilitas | Keterangan                            |
|----------------------|-----------------------|---------------------------------------|
| Semua Browser Modern | Kompatibel penuh      | Mendukung seluruh event mouse standar |

## Reference
W3Schools. (2026). Mouse Events. W3Schools. https://www.w3schools.com/jsref/obj_mouseevent.asp
