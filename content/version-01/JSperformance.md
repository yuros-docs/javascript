---
date: 2026-12-24T09:00:00+07:00
title: "js-performance"
group: "JavaScript"
sorts: 168
terms: "programming"
owner: Divania choirunnisa
description: "menjelaskan teknik untuk meningkatkan performa javascript. mencakup mengoptimalkan perulangan, mengurangi akses dan ukuran DOM, menghindari penggunaan variabel yang tidak perlu, menunda pemuatan javascript, dan menghindari penggunaan `with`"
---

## General
### JavaScript Performance
#### **Mengurangi Aktivitas dalam Perulangan**
Perulangan sering gilakukan dalam pemrograman. Setiap pernyataan dalam perulangan, termasuk pernyataan `for`, akan dieksekusi di setiap iterasi perulangan.  
Pernyataan atau penugasan yang bisa ditempatkan di luar perulangan akan mempercepat proses perulangan.  
**Kode yang kurang baik:**
`for (let i = 0; i < arr.length; i++) {`  
**Kode yang benar:**
```
let l = arr.length;
for (let i = 0; i < 1; i++) {
```
Kode yang kurang baik mengakses `length` dari suatu array setiap perulangan dilakukan. Sementara itu, kode yang lebih baik mengakses properti `length` di luar perulangan sehingga prosesnya berjalan lebih cepat.
#### **Mengurangi Akses DOM**
Mengakses HTML DOM (*Document Object Model*) lebih lambat dibandingkan menjalankan pernyataan JavaScript lainnya.  

Jika memang perlu mengakses elemen DOM sebanyak beberapa kali, sebaiknya cukup akses helemen tersebut satu kali, lalu gunakan variabel lokal.
**Contoh:**
```
const obj = document.getElementById("demo");
obj.innerHTML = "Hello";
obj.style.color = "red";
```
#### **Mengurangi Jumlah Elemen DOM**
Pastikan jumlah elemen di dalam HTML DOM tetap sedikit. Hal ini dapat mempercepat pemuatan halaman (*page loading*), dan mempercepat rendering (tampilan halaman)(*page display*), terutama di perangkat yang lebih kecil.

#### **Menghindari variabel yang tidak diperlukan**
Jangan membuat variabel baru jika tidak berencana untuk menyimpan nilainya.  
Seringkali kode seperti ini:  
```
let fullName = firstName + " " + lastName;
document.getElementById("demo").innerHTML = fullName;  
```
Bisa diganti dengan ini:
```
document.getElementById("demo").innerHTML = firstName + " " + lastName;
```
#### **Menunda pemuatan JavaScript**
Menaruh script di bagian bawah `body` membuat browser memuat halaman terlebih dahulu.  
Ketika sebuah script sedang diunduh, seluruh proses penguraian kode (*parsing*) dan penggambaran halaman (*rendering*) mungkin akan terhenti. 

Solusi alternatifnya yaitu dengan menggunakan `defer` pada tag `script`. Atribut `defer` menentukan apakah script akan dijalankan setelah halaman selesai di proses oleh browser. Tetapi, atribut ini hanya berlaku untuk script eksternal.

Jika memungkinkan, bisa juga menambahkan script ke halaman melalui kode, setelah halaman selesai dimuat:
**Contoh:**
```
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
###  code snipet 1 - Mengurangi Aktivitas dalam Perulangan
 **Kode yang kurang baik:**
`for (let i = 0; i < country.length; i++)`
**Kode yang benar:**
```
let l = country.length;
for (let i = 0; i < 1; i++) {
```
`length` sebaiknya diakses di luar perulangan supaya aksesnya tidak dilakukan berulang kali.

###  code snipet 2 - Mengurangi Akses DOM
```
const boygrup  = document.getElementById("kpop");
boygrup.innerHTML = "LNGSHOT";
boygrup.style.color = "red";
```
###  code snipet 3 - Mengurangi Akses DOM
```
const playlist  = document.getElementById("music");
playlist.innerHTML = "BeepBeep, Saucin, Moya";
playlist.style.color = "red";
```

###  code snipet 4 - Menghindari variabel yang tidak diperlukan  
**kode seperti ini:**

```
let fullName = firstName + " " + lastName;
document.getElementById("member").innerHTML = fullName;  
```
**Bisa diganti dengan ini:**
```
document.getElementById("member").innerHTML = firstName + " " + lastName;
```
###  code snipet 5 - Menunda pemuatan JavaScript 
```
<script>
window.onload = function() {
    const element = document.createElement("script");
    element.src = "music.js";
    document.body.appendChild(element);
};
</script>
```
## Security and Privacy

Tidak ada pembahasan khusus pada halaman ini

## Technical Summary

Performa JavaScript dapat ditingkatkan dengan mengoptimalkan penggunaan perulangan, DOM, variabel, dan pemuatan script. Penggunaan variabel lokal untuk menyimpan elemen DOM dapat mengurangi akses DOM berulang. Atribut `defer` dapat digunakan untuk menunda eksekusi script eksternal hingga proses parsing halaman selesai.


## Spesifications

Tidak ada pembahasan khusus pada halaman ini.

## Compability

Tidak ada pembahasan khusus pada halaman ini. 

## Reference

- W3Schools. (n.d.). *JS Performance*. https://www.w3schools.com/js/js_performance.asp



