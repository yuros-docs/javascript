---
date: 2026-12-27T17:16:00+07:00
title: "JS Navigator"
group: "JS Window API"
sorts: 218
terms: "programing"
owner: Azmia El Fakhira Averus
description: "Explanation of the JavaScript navigator object in the Web API, covering active properties, connection status, language, and deprecated or misleading properties based on W3Schools."
---

## General
Objek `navigator` (dapat ditulis sebagai `window.navigator` atau langsung `navigator`) menyimpan informasi mengenai browser pengunjung pada JavaScript Web API[cite: 11]. Beberapa properti masih relevan untuk kebutuhan antarmuka dasar—seperti `cookieEnabled`, `language`, dan `onLine`—sementara sejumlah properti lama seperti `appCodeName`, `product`, `appVersion`, serta metode `javaEnabled()` sudah dihapus/deprecated pada standar web terbaru, dan `userAgent` maupun `platform` sering kali menyesatkan sehingga tidak disarankan untuk deteksi versi browser secara mutlak.

## Attribute
| Atribut / Elemen | Deskripsi |
| :--- | :--- |
| **`cookieEnabled`** | Mengembalikan `true` jika cookie aktif, atau `false` jika tidak |
| **`language`** | Mengembalikan bahasa browser yang digunakan |
| **`onLine`** | Mengembalikan `true` jika browser sedang terhubung ke jaringan |
| **`userAgent`** | Mengembalikan header user-agent yang dikirim browser (sering menyesatkan untuk deteksi versi) |
| **`platform`** | Mengembalikan informasi platform/OS browser (tidak disarankan untuk diandalkan di semua browser) |
| **`appCodeName` / `product` / `appVersion` / `javaEnabled()`** | Properti dan metode lama yang sudah deprecated/dihapus pada standar web terbaru |

## Example

### code snipet 1
```javascript
const statusCookie = navigator.cookieEnabled ? "Aktif" : "Nonaktif";
console.log(`Status cookie: ${statusCookie}`);
```

### code snipet 2
```javascript
const bahasaUI = navigator.language || "id-ID";
console.log(`Bahasa pilihan browser: ${bahasaUI}`);
```

### code snipet 3
```javascript
function cekKoneksi() {
  return navigator.onLine ? "Terhubung ke internet" : "Mode offline";
}
console.log(cekKoneksi());
```

### code snipet 4
```javascript
window.addEventListener("offline", () => {
  console.warn(`Koneksi terputus (${navigator.onLine})`);
});
```

### code snipet 5
```javascript
const infoDiagnostik = {
  bahasa: navigator.language,
  online: navigator.onLine,
  agent: navigator.userAgent
};
console.log(infoDiagnostik);
```

## Security and Privacy
- Informasi dari `navigator` (terutama `userAgent` dan `platform`) berpotensi dimanfaatkan untuk *browser fingerprinting*, sehingga tidak perlu dikumpulkan berlebihan.
- Jangan memakai nilai `navigator` sebagai dasar autentikasi atau verifikasi keamanan sisi server.

## Technical Summary
- `navigator.onLine` mencerminkan status konektivitas browser secara cepat, namun tetap perlu divalidasi dengan penanganan error saat melakukan request jaringan.
- Deteksi fitur (*feature detection*) lebih aman dibanding mengandalkan nama, mesin, atau versi browser dari `navigator`.

## Spesifications
- API: `Window.navigator` (JS Web API).
- Tipe kembalian umum: boolean (`cookieEnabled`, `onLine`) dan string (`language`, `userAgent`).

## Compability
- Didukung di browser modern untuk properti aktif (`cookieEnabled`, `language`, `onLine`), sedangkan `appCodeName`, `product`, `appVersion`, dan `javaEnabled()` bersifat deprecated/tidak konsisten.

## Reference
- W3Schools. (n.d.). JavaScript window navigator. W3Schools. [https://www.w3schools.com/js/js_window_navigator.asp]
