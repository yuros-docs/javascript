---
date: 2026-12-29T13:07:00+07:00
title: "JavaScript Meta Reference"
group: "JavaScript"
sorts: 267
terms: "programing"
owner: Sarah Nabila Ramadhanti
description: "Reference documentation for JavaScript Reflect API, Proxy handler traps, and the 13 internal object methods revised December 2025."
---

## General
Referensi ini merangkum metaprogramming di JavaScript melalui **Reflect**, **Proxy handler**, serta **Internal Methods** yang dimiliki seluruh objek JavaScript[cite: 21, 22, 23, 24, 25, 26, 27]. Setiap operasi internal objek memiliki *Proxy trap* yang bersesuaian dan metode `Reflect` dengan nama serta tanda tangan yang sama[cite: 25, 26, 27].

## Attribute
Berikut adalah komponen utama yang terdokumentasi pada halaman referensi ini:
* **Reflect Methods**: `Reflect.apply()`, `Reflect.construct()`, `Reflect.defineProperty()`, `Reflect.deleteProperty()`, `Reflect.get()`, `Reflect.getOwnPropertyDescriptor()`, `Reflect.getPrototypeOf()`, `Reflect.has()`, `Reflect.isExtensible()`, `Reflect.ownKeys()`, `Reflect.preventExtensions()`, `Reflect.set()`, `Reflect.setPrototypeOf()`
* **Proxy Handler Traps**: `handler.apply()`, `handler.construct()`, `handler.defineProperty()`, `handler.deleteProperty()`, `handler.get()`, `handler.getOwnPropertyDescriptor()`, `handler.getPrototypeOf()`, `handler.has()`, `handler.isExtensible()`, `handler.ownKeys()`, `handler.preventExtensions()`, `handler.set()`, `handler.setPrototypeOf()`
* **Internal Operations**: `[[Construct]]`, `[[Call]]`, `[[Get]]`, `[[Set]]`, `[[HasProperty]]`, `[[Delete]]`, `[[DefineProperty]]`, `[[GetOwnProperty]]`, `[[OwnPropertyKeys]]`, `[[IsExtensible]]` / `[[IsExstensible]]`, `[[PreventExtensions]]` / `[[PreventExstensions]]`, `[[GetPrototypeOf]]`, `[[SetPrototypeOf]]`[cite: 21, 22, 23, 24, 25, 26, 27]

## Security and Privacy
Penggunaan `Proxy` dan `Reflect` memungkinkan intersepsi akses properti, pemanggilan fungsi, serta perubahan prototipe secara dinamis[cite: 21, 22, 23, 24, 25, 26, 27]. Jika *handler* membocorkan referensi objek target internal atau mengizinkan mutasi tak tervalidasi pada `set`, `defineProperty`, maupun `setPrototypeOf`, aplikasi dapat menghadapi risiko *privilege escalation*, *prototype pollution*, atau kebocoran data sensitif. Memanfaatkan `Reflect` di dalam *trap* membantu menjaga konsistensi perilaku standar, namun tetap harus disertai pembatasan akses dan validasi input.

## Technical Summary
Semua objek JavaScript memiliki 13 metode internal yang memetakan langsung ke *Proxy trap* dan metode `Reflect`[cite: 22, 23, 24, 25, 26, 27]. `Reflect` bersifat aman dan fleksibel terutama saat dipanggil di dalam *handler* `Proxy` untuk meneruskan operasi standar ke objek target[cite: 23, 26, 27]. Pada tangkapan layar referensi ini, ejaan internal pada tabel W3Schools memuat beberapa typo (`[[IsExstensible]]` dan `[[PreventExstensions]]`)[cite: 21, 26, 27].

## Spesifications
* **Bahasa**: JavaScript (ECMAScript)
* **Catatan Revisi Referensi**: Revised December 2025
* **Jumlah Metode Internal**: 13 operasi internal per objek
* **Cakupan API**: `Reflect`, `Proxy` handler traps, pemetaan internal `[[...]]`[cite: 21, 22, 23, 24, 25, 26, 27]

## Compability
Berikut adalah kompatibilitas referensi Reflect & Proxy dengan teknologi dan lingkungan terkait:

| Teknologi / Komponen | Status Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| JavaScript Runtime (ES6+ / Modern) | Kompatibel | Mendukung objek global `Reflect` dan `Proxy` |
| Web Browser Client-Side | Kompatibel | Dapat digunakan di dalam skrip *browser* modern |
| Node.js Runtime | Kompatibel | Mendukung metaprogramming berbasis `Reflect` dan `Proxy` |
| Mesin JavaScript Pra-ES6 (Legacy) | Tidak Kompatibel | Tidak memiliki dukungan bawaan untuk `Proxy` dan `Reflect`[cite: 22, 23, 24, 25, 26, 27] |

## Reference
- W3Schools. (n.d.). JavaScript Reflect & Proxy Reference. W3Schools Online Web Tutorials. https://www.w3schools.com/js/js_meta_reference.asp
- MDN Web Docs. (n.d.). Meta programming. Mozilla. https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Meta_programming
  
