---
date: 2026-12-27T21:07:00+07:00
title: "JavaScript Style Guide and Coding Conventions"
group: "JavaScript"
sorts: 169
terms: "programing"
owner: Aisha Kamila
description: "Documentation on the style guide and JavaScript coding conventions to improve code readability and maintainability."
---

## General
**Coding conventions** adalah panduan gaya penulisan (*style guidelines*) dalam pemrograman yang sebaiknya digunakan secara konsisten di seluruh proyek JavaScript. Konvensi ini umumnya mencakup aturan penamaan serta deklarasi variabel dan fungsi, penggunaan spasi, indentasi, komentar, serta prinsip dan praktik pemrograman. Penerapan konvensi kode secara konsisten sangat penting untuk menjaga kualitas perangkat lunak karena mampu meningkatkan keterbacaan kode (*code readability*) dan memudahkan pemeliharaan (*code maintenance*), baik dalam kerja tim maupun pengembangan individu[cite: 16].

## Attribute
Berikut adalah atribut dan aturan utama dalam panduan gaya penulisan JavaScript:
- **Variable Names (`camelCase`)**: Gunakan format *camelCase* untuk nama *identifier* (variabel dan fungsi), dan semua nama diawali dengan huruf.
- **Spaces Around Operators**: Selalu berikan spasi di sekitar operator (`=`, `+`, `-`, `*`, `/`) serta setelah tanda koma.
- **Code Indentation**: Selalu gunakan **2 spasi** untuk indentasi blok kode. Hindari penggunaan karakter *tab* karena berbagai editor teks dapat menginterpretasikannya secara berbeda.
- **Statement Rules**:
  - *Simple Statements*: Selalu akhiri pernyataan sederhana dengan titik koma (`;`).
  - *Complex (Compound) Statements*: Letakkan kurung kurawal pembuka (`{`) di akhir baris pertama dengan satu spasi sebelumnya, letakkan kurung kurawal penutup (`}`) di baris baru tanpa spasi di depan, dan jangan akhiri dengan titik koma.
- **Object Rules**:
  - Letakkan kurung kurawal pembuka pada baris yang sama dengan nama objek.
  - Gunakan titik dua diikuti satu spasi di antara properti dan nilainya.
  - Gunakan tanda kutip untuk nilai *string*, bukan untuk nilai numerik.
  - Jangan tambahkan koma setelah pasangan properti-nilai terakhir.
  - Letakkan kurung kurawal penutup pada baris baru tanpa spasi di depan dan akhiri dengan titik koma.
- **Line Length (< 80)**: Hindari baris kode yang melebihi 80 karakter; jika harus dipotong, potong setelah operator atau tanda koma.
- **Naming Conventions**:
  - Variabel dan fungsi menggunakan *camelCase*.
  - Konstanta (seperti `PI`) dan variabel global umumnya ditulis dalam **UPPERCASE**.
  - Hindari *hyphens* (`-`) karena dapat dianggap sebagai operasi pengurangan dan tidak diizinkan dalam nama JavaScript.
  - Jangan mengawali nama dengan tanda `$` agar tidak bentrok dengan pustaka JavaScript lainnya.
- **Loading & Accessing HTML**: Gunakan sintaks sederhana `<script src="myscript.js"></script>` tanpa atribut `type`, serta perhatikan konsistensi huruf besar-kecil (*case-sensitivity*) saat mengakses elemen HTML seperti `getElementById()`.
- **File Extensions & Lower Case File Names**: Gunakan ekstensi `.html` (atau `.htm`), `.css`, dan `.js`. Selalu gunakan huruf kecil untuk nama file agar tidak terjadi masalah saat berpindah antar server web yang *case-sensitive* (Apache/Unix) dan tidak *case-sensitive* (Microsoft/IIS).
- **Performance**: Konvensi kode tidak memengaruhi eksekusi komputer secara signifikan pada skrip kecil; utamakan keterbacaan saat pengembangan dan lakukan minifikasi (*minification*) untuk skrip produksi berukuran besar[cite: 16].

## Example

### code snipet 1
**Penamaan Variabel `camelCase` dan Spasi di Sekitar Operator**
```javascript
const UNIT_PRICE = 25000;
let itemQuantity = 4;
let discountRate = 0.10;

let finalTotal = (UNIT_PRICE * itemQuantity) * (1 - discountRate);
const shoppingList = ["Buku", "Pena", "Penggaris"];
```

### code snipet 2
**Indentasi 2 Spasi dan Aturan *Compound Statements* (Fungsi & Kondisi)**
```javascript
function checkAttendance(hoursWorked) {
  let statusMessage = "";
  if (hoursWorked >= 8) {
    statusMessage = "Hadir Penuh";
  } else {
    statusMessage = "Kurang Jam Kerja";
  }
  return statusMessage;
}
```

### code snipet 3
**Aturan Penulisan Objek Multi-baris dan Satu Baris (*Compressed*)**
```javascript
const studentProfile = {
  studentId: 202601,
  fullName: "Rina Wijaya",
  department: "Informatika",
  gpa: 3.85
};

const pointCoord = {x:10, y:20, z:5};
```

### code snipet 4
**Pemotongan Baris Panjang (< 80 Karakter) Setelah Operator**
```javascript
const welcomeBanner =
  "Selamat datang di portal dokumentasi pemrograman JavaScript modern.";

document.getElementById("bannerTitle").innerHTML =
  welcomeBanner;
```

### code snipet 5
**Perulangan dengan Spasi Rapi dan Pemuatan Skrip HTML yang Bersih**
```html
<!DOCTYPE html>
<html>
<body>
  <p id="demoText"></p>
  <script>
    let totalScore = 0;
    for (let i = 1; i <= 5; i++) {
      totalScore += i * 10;
    }
    document.getElementById("demoText").innerHTML = totalScore;
  </script>
  <script src="app-main.js"></script>
</body>
</html>
```

## Security and Privacy
- **Pencegahan Kesalahan Logika & Konflik Pustaka**: Menghindari penggunaan awalan `$` pada nama variabel mencegah tabrakan (*naming collision*) dengan pustaka pihak ketiga yang dapat memicu bug atau perilaku aplikasi yang tidak terduga[cite: 16]. - **Konsistensi *Case-Sensitivity***: Penggunaan nama file huruf kecil secara konsisten mencegah kegagalan pemuatan aset atau kebocoran struktur direktori ketika aplikasi dipindahkan dari lingkungan pengembangan lokal ke server produksi berbasis Linux/Unix[cite: 16]. - **Minifikasi di Produksi**: Melakukan minifikasi pada file JavaScript produksi tidak hanya meningkatkan performa waktu muat, tetapi juga menghapus komentar internal dan spasi agar tidak mengekspos catatan pengembang kepada publik[cite: 16].  

## Technical Summary 
Konvensi gaya penulisan (*coding conventions*) bukan merupakan aturan yang dieksekusi oleh mesin JavaScript, melainkan standar organisasi kode untuk manusia. Oleh karena itu, indentasi 2 spasi, pemisahan spasi di sekitar operator, serta pemotongan baris di bawah 80 karakter tidak memberikan beban performa berarti pada *runtime*. Pada tahap pengembangan (*development*), fokus utama adalah keterbacaan dan kemudahan *debugging*. Memasuki tahap produksi (*production*), kode yang sudah terstruktur rapi akan melalui proses *minification* dan *bundling* agar ukurannya lebih kecil dan cepat diunduh oleh browser[cite: 16].  

## Spesifications 
- **Bahasa Pemrograman**: JavaScript (ECMAScript) 
- **Indentasi Standar**: 2 Spasi (tanpa *tab*) 
- **Batas Panjang Baris**: Maksimal `< 80` karakter 
- **Konvensi Penamaan**: `camelCase` (variabel & fungsi), `UPPERCASE` (konstanta) 
- **Akhiran Pernyataan**: Titik koma (`;`) untuk *simple statements* dan definisi objek; tanpa titik koma untuk blok *compound statements* 
- **Ekstensi File Standar**: `.html` (atau `.htm`), `.css`, `.js` (semua huruf kecil)[cite: 16] 

## Compability  
\vert{} Teknologi / Lingkungan \vert{} Tingkat Kompatibilitas \vert{} Keterangan \vert{} \vert{} :--- \vert{} :--- \vert{} :--- \vert{} \vert{} **Server Apache / Unix (Linux)** \vert{} Penuh (100\%) \vert{} Bersifat *case-sensitive*; mengharuskan penggunaan nama file huruf kecil secara konsisten. \vert{} \vert{} **Server Microsoft / IIS (Windows)** \vert{} Penuh (100\%) \vert{} Tidak bersifat *case-sensitive*, namun tetap direkomendasikan memakai huruf kecil agar portabel. \vert{} \vert{} **Editor Kode (VS Code, Sublime, WebStorm)** \vert{} Penuh (100\%) \vert{} Penggunaan 2 spasi memastikan tampilan indentasi identik di semua editor (berbeda dengan *tab*). \vert{} \vert{} **HTML5 & CSS3** \vert{} Tinggi \vert{} HTML5 memakai `data-` dan CSS memakai *hyphens* (`font-size`), sedangkan JavaScript tidak mengizinkan *hyphens* pada nama variabel. \vert{} \vert{} **jQuery & Pustaka JS Lainnya** \vert{} Tinggi \vert{} Konvensi *camelCase* selaras dengan standar pustaka JavaScript; hindari awalan `$` agar tidak bentrok. |

## Reference
- Mozilla Developer Network (MDN). (n.d.). *Guidelines for writing JavaScript code examples*. MDN Web Docs. https://developer.mozilla.org/en-US/docs/MDN/Writing_guidelines/Writing_style_guide/Code_style_guide/JavaScript
- W3Schools. (n.d.). *JavaScript Style Guide*. W3Schools Online Web Tutorials. https://www.w3schools.com/js/js_conventions.asp
