---
date: 2026-12-24T09:00:00+07:00
title: "js-performance"
group: "JavaScript"
sorts: "168"
terms: "programming"
owner: "Divania choirunnisa"
description: "menjelaskan teknik untuk meningkatkan performa javascript. mencakup mengoptimalkan perulangan, mengurangi akses dan ukuran DOM, menghindari penggunaan variabel yang tidak perlu, menunda pemuatan javascript, dan menghindari penggunaan `with`"
---

## General
### JavaScript Performance
#### **Mengurangi Aktivitas dalam Perulangan**

Perulangan sering dilakukan dalam pemrograman. Setiap pernyataan dalam perulangan, termasuk pernyataan `for`, akan dieksekusi di setiap iterasi perulangan.

Pernyataan atau penugasan yang bisa ditempatkan di luar perulangan akan mempercepat proses perulangan.

**Kode yang kurang baik:**
```javascript
for (let i = 0; i < arr.length; i++) {
  // kode yang dijalankan
}
`for (let i = 0; i < arr.length; i++) {`  

**Kode yang benar:**
```javascript
let l = arr.length;
for (let i = 0; i < 1; i++) {
```
Kode yang kurang baik mengakses `length` dari suatu array setiap perulangan dilakukan. Sementara itu, kode yang lebih baik mengakses properti `length` di luar perulangan sehingga prosesnya berjalan lebih cepat.

#### **Mengurangi Akses DOM**
Mengakses HTML DOM (*Document Object Model*) lebih lambat dibandingkan menjalankan pernyataan JavaScript lainnya.  

Jika memang perlu mengakses elemen DOM sebanyak beberapa kali, sebaiknya cukup akses helemen tersebut satu kali, lalu gunakan variabel lokal.
**Contoh:**
```javascript
const obj = document.getElementById("demo");
obj.innerHTML = "Hello";
obj.style.color = "red";
```
#### **Mengurangi Jumlah Elemen DOM**
Pastikan jumlah elemen di dalam HTML DOM tetap sedikit. Hal ini dapat mempercepat pemuatan halaman (*page loading*), dan mempercepat rendering (tampilan halaman)(*page display*), terutama di perangkat yang lebih kecil.

#### **Menghindari variabel yang tidak diperlukan**
Jangan membuat variabel baru jika tidak berencana untuk menyimpan nilainya.  
Seringkali kode seperti ini:  
```javascript
let fullName = firstName + " " + lastName;
document.getElementById("demo").innerHTML = fullName;  
```
Bisa diganti dengan ini:
```javascript
document.getElementById("demo").innerHTML = firstName + " " + lastName;
```
#### **Menunda Pemuatan JavaScript**
Menaruh script di bagian bawah `body` membuat browser memuat halaman terlebih dahulu.

Ketika sebuah script sedang diunduh, proses penguraian kode (*parsing*) dan penggambaran halaman (*rendering*) mungkin akan terhenti.

Solusi alternatifnya yaitu dengan menggunakan `defer` pada tag `script`. Atribut `defer` menentukan bahwa script akan dijalankan setelah proses parsing HTML selesai. Atribut ini hanya berlaku untuk script eksternal.

Jika memungkinkan, script juga dapat ditambahkan ke halaman setelah halaman selesai dimuat:

**Contoh:**
```html
<script>
window.onload = function() {
    const element = document.createElement("script");
    element.src = "myScript.js";
    document.body.appendChild(element);
};
</script>
```
#### **Hindari penggunaan `with`**
Hindari penggunaan kata kunci `with` karena bisa memperlambat kinerja kode. Penggunaannya juga membuat ruang lingkup variabel di JavaScript menjadi kurang teratur.  
Kata kunci `with` tidak diizinkan dalam mode ketat (*strict mode*).

## Attribute
Beberapa cara untuk meningkatkan performa JavaScript meliputi mengurangi aktivitas dalam perulangan, mengurangi akses dan jumlah elemen DOM, menghindari variabel yang tidak diperlukan, menunda pemuatan JavaScript, serta menghindari penggunaan kata kunci `with`.

## Example Contoh Kode
###  code snippet 1 - Mengurangi Aktivitas dalam Perulangan
 **Kode yang kurang baik:**
```javascript
for (let i = 0; i < country.length; i++)
```
**Kode yang benar:**
```javascript
let l = country.length;
for (let i = 0; i < 1; i++) {
```
`length` sebaiknya diakses di luar perulangan supaya aksesnya tidak dilakukan berulang kali.

###  code snippet 2 - Mengurangi Akses DOM
```javascript
const boygrup  = document.getElementById("kpop");
boygrup.innerHTML = "LNGSHOT";
boygrup.style.color = "red";
```
###  code snippet 3 - Mengurangi Akses DOM
```javascript
const playlist  = document.getElementById("music");
playlist.innerHTML = "BeepBeep, Saucin, Moya";
playlist.style.color = "red";
```

###  code snippet 4 - Menghindari variabel yang tidak diperlukan  
**kode seperti ini:**

```javascript
let fullName = firstName + " " + lastName;
document.getElementById("member").innerHTML = fullName;  
```
**Bisa diganti dengan ini:**
```javascript
document.getElementById("member").innerHTML = firstName + " " + lastName;
```
###  code snippet 5 - Menunda pemuatan JavaScript 
```javascript
<script>
window.onload = function() {
    const element = document.createElement("script");
    element.src = "music.js";
    document.body.appendChild(element);
};
</script>
```
## Security and Privacy

Penggunaan JavaScript perlu memperhatikan keamanan kode dan pengelolaan sumber daya halaman. Kata kunci `with` tidak diperbolehkan dalam *strict mode* karena dapat menyebabkan ketidakjelasan dalam pencarian variabel. Selain itu, script eksternal sebaiknya dimuat dari sumber yang tepercaya untuk mengurangi risiko keamanan.

## Technical Summary

Performa JavaScript dapat ditingkatkan dengan mengoptimalkan penggunaan perulangan, DOM, variabel, dan pemuatan script. Penggunaan variabel lokal untuk menyimpan elemen DOM dapat mengurangi akses DOM berulang. Atribut `defer` dapat digunakan untuk menunda eksekusi script eksternal hingga proses parsing halaman selesai.


## Spesifications
- Bahasa pemrograman: JavaScript.
- Pengoptimalan perulangan menggunakan penyimpanan nilai `length` di luar perulangan.
- Pengurangan akses DOM dengan menggunakan variabel lokal.
- Pengurangan jumlah elemen DOM untuk membantu mempercepat rendering halaman.
- Penggunaan variabel sesuai kebutuhan.
- Penundaan pemuatan script menggunakan atribut `defer` atau pemuatan script secara dinamis.
- Menghindari penggunaan kata kunci `with`.
- 
## Compatibility
| **Aspek** | **Kompatibilitas** |
|-----------|--------------------|
| `for` | Dapat digunakan dengan sintaks dasar JavaScript tanpa library tambahan. |
| `length` | Dapat digunakan untuk mengetahui panjang array tanpa library tambahan. |
| `document.getElementById()` | Didukung oleh browser modern untuk mengakses elemen HTML. |
| `innerHTML` | Didukung oleh browser modern untuk mengubah konten HTML. |
| `defer` | Didukung oleh browser modern untuk menunda eksekusi script eksternal hingga parsing HTML selesai. |
| `window.onload` | Didukung oleh browser modern untuk menjalankan fungsi setelah halaman dan sumber daya terkait selesai dimuat. |
| `with` | Tidak dapat digunakan dalam *strict mode* JavaScript. |
## Reference

- W3Schools. (n.d.). *JS Performance*. https://www.w3schools.com/js/js_performance.asp



