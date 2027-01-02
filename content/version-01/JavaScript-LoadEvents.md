---
date: 2026-12-27T13:20:00+07:00
title: "Load Events"
group: "JS HTML Events"
sorts: 67
terms: "programing"
owner: Azmia El Fakhira Averus
description: “Explanation of JavaScript HTML events and load events based on the attached W3Schools screenshot.”
---

## General
Dalam JavaScript, **HTML Events** adalah kejadian yang terjadi pada elemen HTML—seperti tombol diklik, halaman selesai dimuat, mouse digerakkan ke atas elemen, tombol keyboard ditekan, atau kolom input berubah—dan dapat direspons melalui *event handler* atau *event listener*. Pada bagian **Load Events**, fokusnya pada saat browser selesai memuat elemen atau dokumen: `DOMContentLoaded` (saat HTML siap/DOM terbentuk), `load` pada `window` (menunggu seluruh halaman termasuk gambar, CSS, dan sub-frame), serta `load` pada elemen pemuat aset (`<img>`, `<script>`, `<link>`, `<video>`.

## Attribute
| Atribut / Elemen | Deskripsi |
| :--- | :--- |
| **`DOMContentLoaded`** | Aktif saat HTML selesai dimuat dan pohon DOM terbentuk (cocok untuk inisialisasi UI) |
| **`load` (`window`)** | Aktif saat seluruh halaman dan aset pendukungnya selesai dimuat |
| **`<img>` / `<script>` / `<link>` / `<video>`** | Elemen pemuat aset yang juga memiliki event terkait pemuatan |
| **Event Handler Attribute** | Sintaks atribut HTML dengan kutip tunggal atau ganda (misalnya `onclick`) |
| **`addEventListener()`** | Metode pendaftaran event |

## Example

### code snipet 1
```html
<div id="status-ui">Menyiapkan antarmuka...</div>
<script>
  document.addEventListener("DOMContentLoaded", () => {
    document.getElementById("status-ui").textContent = "DOM siap digunakan";
  });
</script>
```

### code snipet 2
```html
<script>
  window.addEventListener("load", () => {
    console.log("Semua aset halaman telah selesai dimuat");
  });
</script>
```

### code snipet 3
```html
<img id="banner" src="/assets/banner.webp" alt="Banner">
<script>
  const banner = document.getElementById("banner");
  banner.addEventListener("load", () => {
    console.log(`Lebar banner: ${banner.naturalWidth}px`);
  });
</script>
```

### code snipet 4
```html
<link id="tema-css" rel="stylesheet" href="/css/tema.css">
<script>
  document.getElementById("tema-css").addEventListener("load", () => {
    document.body.dataset.themeReady = "true";
  });
</script>
```

### code snipet 5
```html
<video id="preview" src="/media/intro.mp4" controls></video>
<script>
  document.getElementById("preview").addEventListener("load", () => {
    console.log("Metadata/media video siap diproses");
  });
</script>
```

## Security and Privacy
- Memisahkan penanganan event dari markup membantu menjaga keterbacaan dan kontrol skrip.
- Operasi yang bergantung pada dimensi atau kelengkapan aset sebaiknya menunggu event pemuatan yang sesuai.

## Technical Summary
- `DOMContentLoaded` tidak menunggu *resource* eksternal seperti gambar dan *stylesheet* selesai diunduh.
- `load` pada `window` menunggu seluruh dependensi halaman selesai, sedangkan `load` pada elemen media menandai kesiapan aset spesifik.

## Spesifications
- Cakupan: HTML Events (Intro to Events) dan Load Events.
- Event utama: `DOMContentLoaded` dan `load`.

## Compatibility

| Browser | `DOMContentLoaded` | `load` (`window` & media) | Notes |
| :--- | :---: | :---: | :--- |
| Chrome | Supported | Supported | Mengacu pada mekanisme DOM & Event standar pada browser modern (W3Schools). |
| Edge | Supported | Supported | Didukung penuh pada Chromium/modern Edge. |
| Firefox | Supported | Supported | Didukung penuh pada versi modern. |
| Safari | Supported | Supported | Didukung penuh pada versi modern. |
| Opera | Supported | Supported | Didukung penuh pada versi modern. |

## Reference
- W3Schools. (n.d.). JavaScript load events. W3Schools. [https://www.w3schools.com/js/js_load_events.asp]
