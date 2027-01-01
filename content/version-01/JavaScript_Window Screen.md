---
date: 2026-12-26T10:35:00+07:00
title: "JavaScript Window Screen"
group: "JavaScript"
sorts: 220
terms: "programing"
owner: Rio Surya Saputra
description: "Informasi layar dengan window.screen"
---

## General
Objek `window.screen` menyimpan informasi tentang layar pengguna. Awalan `window` boleh tidak ditulis.

- `screen.width` dan `screen.height`: ukuran layar.
- `screen.availWidth` dan `screen.availHeight`: ukuran yang tersedia setelah dikurangi elemen sistem seperti taskbar.
- `screen.colorDepth` dan `screen.pixelDepth`: kedalaman warna dalam bit.

## Attribute
- `width`, `height`
- `availWidth`, `availHeight`
- `colorDepth`
- `pixelDepth`

## Example

### code snipet 1: Ukuran layar

```javascript
console.log("Lebar: " + screen.width);
console.log("Tinggi: " + screen.height);
```

**Output:**

```text
Lebar: 1366
Tinggi: 768
```

### code snipet 2: Area yang tersedia

```javascript
console.log(screen.availWidth + " x " + screen.availHeight);
```

**Output:**

```text
1366 x 728
```

### code snipet 3: Tinggi taskbar

```javascript
console.log("Terpakai sistem: " + (screen.height - screen.availHeight) + " px");
```

**Output:**

```text
Terpakai sistem: 40 px
```

### code snipet 4: Kedalaman warna

```javascript
console.log("Color depth: " + screen.colorDepth);
console.log("Pixel depth: " + screen.pixelDepth);
```

**Output:**

```text
Color depth: 24
Pixel depth: 24
```

### code snipet 5: Menentukan jenis layar

```javascript
console.log(screen.width >= 1024 ? "Layar lebar" : "Layar kecil");
```

**Output:**

```text
Layar lebar
```

## Security and Privacy
Data layar dapat dipakai untuk fingerprinting, jadi kumpulkan hanya bila perlu.

## Technical Summary
Nilainya bergantung pada perangkat. Untuk tata letak responsif, gunakan CSS media query.

## Spesifications
Bagian dari CSSOM View, hanya tersedia di browser.

## Compability
| Teknologi | Dukungan / padanan |
|---|---|
| Chrome | didukung |
| Firefox | didukung |
| Safari | didukung |
| Node.js | tidak tersedia |

## Reference
- W3Schools. (2026). *JavaScript Window Screen*. https://www.w3schools.com/js/js_window_screen.asp
