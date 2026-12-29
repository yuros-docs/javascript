---
date: 2026-12-27T11:15:00+07:00
title: "JavaScript HTML DOM Event Listener"
group: "JavaScript"
sorts: 3
terms: "programming"
owner: "Firsya Faridah"
description: "Using addEventListener to respond to user actions on a web page."
---

*General
addEventListener() adalah method untuk memasang penanggap (handler) pada suatu
elemen. Saat kejadian tertentu berlangsung, misalnya tombol diklik, fungsi yang 
dipasang akan dijalankan.

 elemen.addEventListener(event, fungsi, useCapture);

 - event: nama kejadian tanpa awalan on, misalnya click
 - fungsi: perintah yang dijalankan
 - useCapture: opsional, true atau false

 hal yang perlu diketahui:
 - satu elemen boleh punya banyak handler, termasuk untuk uvent yang sama, tanpa saling Menimpa
 - Listener juga bisa dipasang pada objek lain, seperti window
 - untuk mengirim parameter, panggil fungsimu dari dalam fungsi anonim
 - bubbling (bawaan, false): elemen terdalam ditanggapi lebih dulu. Capturing (true): elemen terluar lebih dulu
- removeEventListener(): melepas handler yang sebelumnya dipasang

*Contoh dari w3school:
Menanggapi klik
<button id="tombol">Klik</button>
<p id="hasil"></p>

const tombol = document.getElemenById("tombol");
tombol.addEventListener("click", function () {
    alert("Halo!");
})

Hasil: 
Muncul pesan Halo! saat tombol diklik

*Attribute
- Prasyarat: HTML, fungsi, dan DOM
- parameter: event, fungsi, useCapture (opsional)
-Tingkat materi: menengah

*Example
1. Code snippet 1: Penghitung klik
<button id="tombol">Klik</button>
<p id="hasil"></p>

const tombol = document.getElemenById("tombol");
const hasil = document.getElemenById("hasil");
let jumlah = 0;
tombol.addEventListener("click", function() {
    jumlah++;
    hasil.textContent = "Jumlah: " + jumlah;
})

Hasil:
Angka bertambah 1 setiap tombol diklik

2. Code snippet 2: Mode gelap 
<button id="tombol">Ganti tema</button>

const tombol = document.getElemenById("tombol");
tombol.addEventListener("click", function () {
    const gelap = document.body.style.backgroundColor === "black";
    document.body.style.backgroundColor = gelap ? "white" : "black";
});

Hasil: Latar halaman bergantian hitam dan putih

3. Code snippet 3: Menghitung karakter 
<input id="pesan">
<p id="hasil"></p>

const pesan = document.getElemenById("pesan");
const hasil = document.getElemenById('hasil");
pesan.addEventListener("input", function () {
    hasil.textContent = pesan.value.length + " karakter";
});

Hasil:
Jumlah karakter berubah saat pengguna mengetik

4. Code snippet 4: Efek sorot
< p id="teks">Arahkan kurkor ke sini</p>

const teks = document.getElemenById("teks");
teks.addEventListener("mouseover", function () {
    teks.style.color = "red";
});
teks.addEventListener(mouseout", function () {
    teks.style.color = "black";
});

Hasil: 
Teks menjadi merah saat disorot, lalu kembali hitam 

5. Code snippet 5: Sapaan dari form
<form id="form">
    <input id="nama">
    <button>Kirim</button>
</form>
<p id="hasil"></p>

const hasil = document.getElemenById("hasil");
document.getElemenById("form).addEventListener("submit", function (e) {
    e.prevebtDefault();
    hasil.textContent = "Halo, " + document.getElemenById("nama") .value;
});

Hasil:
Sapaan muncul tanpa halaman dimuat ulang. 

*Security and Privacy
- Satu elemen dapat memiliki banyak listener
- removeEventListener() memerlukan referensi fungsi yang sama

*Spesifications
Mengikuti standar DOM (bagian Events)

*Compability
- Chrome, Edge: Didukung
- Firefox: Didukung
- Safari: Didukung

*Reference:-

*JS WEB API - JS Window API - Code Challenge

*General
Objek window mewakili jendela browser yang sedang membuka halaman. Lewat objek
ini, JavaScript bisa membaca ukuran jendela, alamat halaman, menampilkan kotak 
dialog, dan menunda perintah. 
Tantangan ini menguji pemahaman JavaScript lewat latihan kode singkat bertema 
window.

*Contoh kode 
Menampilkan ukuran jendela
const lebar = window.innerWidth;
const tinggi = window.innerHeight;
console.log(lebar + " x " + tinggi);

Output:
1024 x 768

*Attribute
- Objek utama: window
- Properti yang dipakai: innerWidth, innerHeight, location
- Method yang dipakai: setTimeout(), confirm()
- Tingkat materi: pemula

*Example
1. Code snippet 1: Membaca ukuran jendela
console.log("Lebar: " + window.innerWidth);
console.loh("Tinggi: " + window.innerHeight);

Output:
Lebar: 1024
Tinggi: 768 

2. Code snippet 2: Menentukan Jenis tampilan
const tampilan = window.innerWidth < 600 ? "ponsel" : "layar lebar";
console.log(tampilan);

Output:
layar lebar

3. Code snippet 3: Membaca alamat halaman
console.log(window.location.hostname);
console.log(window.location.pathname);

Output:
example.com
/belajar

4. Code snippet 4: menjalankan perintah setelah jendela
window.setTimeout(function () {
    console.log("Dua detik berlalu");
}, 2000);
console.log("Mulai");

Output
Mulai
Dua detik berlalu

5. Code snippet 5: Konfirmasi pengguna
const setuju = window.confirm("Lanjutkan?");
console.log(setuju ? "Dilanjutkan" : "Dibatalkan");

Output:
Dilanjutkan

*Security and Privacy
Informasi seperti ukuran layar dan alamat sebaiknya tidak dikumpulkan tanpa 
keperluan yang jelas. Alamat halaman juga bisa memuat data sensitif pada parameternya.

*Technical Summary
- Di browser, window. boleh tidak ditulis untuk banyak properti dan method.
- setTimeout() tidak menghentikan baris kode berikutnya. 
- Kode ini dijalankan di browser. Node.js tidak memiliki objek window.

*Spesifications
Objek window diatur dalam HTML Standard

*Compability
- Chrome, Edge: Didukung
- Firefox: Didukung
- Safari: Didukung
- Node.js: Tidak Didukung

*Reference: W3Schools. (n.d.). *JavaScript HTML DOM EventListener*. https://www.w3schools.com/js/js_htmldom_eventlistener.asp

  





