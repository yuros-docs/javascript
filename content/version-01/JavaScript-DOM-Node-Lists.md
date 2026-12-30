---
date: 2026-12-30T18:07:00+07:00
title: "NodeList JavaScript HTML DOM (JavaScript HTML DOM Node Lists)"
group: "JavaScript"
sorts: 3
terms: "programming, JavaScript, HTML DOM, NodeList, DOM, querySelectorAll, childNodes, Array"
owner: "Maulana Malik Ibrahim"
description: "explanation of NodeList in the JavaScript HTML DOM, including node access, the length property, the differences between static and live NodeLists, and converting a NodeList into an Array."
---

# NodeList di JavaScript HTML DOM (*JavaScript HTML DOM Node Lists*)

## General

`NodeList` adalah kumpulan objek `Node` yang berasal dari dokumen HTML. Kumpulan ini dapat berisi berbagai jenis node, seperti elemen HTML, teks, dan komentar. `NodeList` memiliki kemiripan dengan *array* karena menggunakan indeks yang dimulai dari `0` dan memiliki properti `length` untuk mengetahui jumlah node di dalamnya. Namun, `NodeList` bukan merupakan *Array* asli sehingga tidak memiliki seluruh metode bawaan *Array*.

NodeList umumnya diperoleh melalui `querySelectorAll()` atau properti `childNodes`.

### 1. Mengakses NodeList

Setiap node dalam `NodeList` dapat diakses menggunakan indeks. Indeks pertama dimulai dari `0`, sedangkan jumlah keseluruhan node dapat diketahui melalui properti `length`.

Contoh:

```html
<p>Paragraf pertama</p>
<p>Paragraf kedua</p>
<p>Paragraf ketiga</p>

<script>
const nodes = document.querySelectorAll("p");

console.log(nodes[0].textContent);
console.log(nodes.length);
</script>
```

Hasilnya:

```text
Paragraf pertama
3
```

### 2. Perulangan

`NodeList` dapat digunakan dalam perulangan untuk membaca setiap node yang terdapat di dalamnya.

Salah satu cara yang umum digunakan adalah perulangan `for`.

Contoh:

```javascript
const nodes = document.querySelectorAll("p");

for (let i = 0; i < nodes.length; i++) {
    console.log(nodes[i].textContent);
}
```

Perulangan akan berjalan selama nilai `i` lebih kecil daripada jumlah node yang terdapat dalam `NodeList`.

### 3. Static NodeList

`querySelectorAll()` menghasilkan `NodeList` yang bersifat statis (*static*). Artinya, kumpulan node tersebut tidak otomatis berubah ketika dokumen HTML mengalami perubahan.

Contoh:

```html
<p>Paragraf pertama</p>

<script>
const nodes = document.querySelectorAll("p");

const newParagraph = document.createElement("p");
newParagraph.textContent = "Paragraf kedua";

document.body.appendChild(newParagraph);

console.log(nodes.length);
</script>
```

Output:

```text
1
```

Meskipun paragraf baru telah ditambahkan ke dokumen, `NodeList` yang dibuat sebelumnya tetap memiliki jumlah satu node.

### 4. Live NodeList

Berbeda dengan `querySelectorAll()`, properti `childNodes` menghasilkan `NodeList` yang bersifat *live*. Artinya, kumpulan node akan mengikuti perubahan anak pada elemen induknya.

Contoh:

```html
<div id="container">
    <p>Paragraf pertama</p>
</div>

<script>
const container = document.getElementById("container");
const nodes = container.childNodes;

console.log(nodes.length);

const newParagraph = document.createElement("p");
container.appendChild(newParagraph);

console.log(nodes.length);
</script>
```

Output:

```text
3
4
```

Dalam contoh tersebut, spasi dan baris baru di dalam HTML juga dihitung sebagai node teks. Oleh karena itu, jumlah `NodeList` dapat mencakup node selain elemen HTML.

### 5. Perbedaan NodeList dan HTMLCollection

`NodeList` dan `HTMLCollection` sama-sama digunakan untuk mengumpulkan node dari dokumen HTML, tetapi keduanya memiliki beberapa perbedaan.

| Aspek | NodeList | HTMLCollection |
|---|---|---|
| Isi koleksi | Berbagai jenis node | Elemen HTML |
| Indeks | Dimulai dari `0` | Dimulai dari `0` |
| Properti jumlah | `length` | `length` |
| Akses berdasarkan indeks | Ya | Ya |
| Akses berdasarkan nama/ID | Tidak secara umum | Didukung |
| Sifat koleksi | Bisa statis atau *live* | Umumnya *live* |
| Contoh | `querySelectorAll()` | `getElementsByTagName()` |

### 6. Mengubah NodeList Menjadi Array

Karena `NodeList` bukan *Array* asli, beberapa metode seperti `push()`, `pop()`, dan `join()` tidak tersedia secara langsung.

Untuk menggunakan metode bawaan *Array*, `NodeList` dapat dikonversi menggunakan `Array.from()` atau *spread syntax* (`...`).

Contoh:

```javascript
const nodes = document.querySelectorAll("p");

const arr = Array.from(nodes);

console.log(Array.isArray(arr));
```

Output:

```text
true
```

Setelah dikonversi, hasilnya menjadi *Array* biasa yang dapat menggunakan metode seperti `push()`, `pop()`, dan `join()`.

---

## Attribute

`NodeList` bukan elemen HTML sehingga tidak menggunakan atribut HTML seperti `id`, `class`, atau `style` secara langsung.

Namun, `NodeList` memiliki beberapa properti dan metode yang digunakan untuk mengakses serta mengelola kumpulan node.

| Properti/Metode | Fungsi | Contoh |
|---|---|---|
| `length` | Menghitung jumlah node | `nodes.length` |
| `item(index)` | Mengambil node berdasarkan indeks | `nodes.item(0)` |
| `[index]` | Mengakses node berdasarkan indeks | `nodes[0]` |
| `forEach()` | Menjalankan fungsi untuk setiap node | `nodes.forEach()` |
| `entries()` | Menghasilkan iterator pasangan indeks dan node | `nodes.entries()` |
| `keys()` | Menghasilkan iterator indeks | `nodes.keys()` |
| `values()` | Menghasilkan iterator node | `nodes.values()` |

Catatan: `forEach()`, `entries()`, `keys()`, dan `values()` tersedia pada implementasi `NodeList` modern.

---

## Example

### 1. Akses Node dan Properti `length`

Indeks digunakan untuk mengambil node tertentu, sedangkan `length` digunakan untuk mengetahui jumlah node dalam koleksi.

**Code Snippet:**

```html
<p>Paragraf pertama</p>
<p>Paragraf kedua</p>
<p>Paragraf ketiga</p>

<script>
const nodes = document.querySelectorAll("p");

console.log(nodes[1].textContent);
console.log(nodes.length);
</script>
```

**Output:**

```text
Paragraf kedua
3
```

### 2. Loop Melalui NodeList

Perulangan `for` dapat digunakan untuk membaca seluruh node yang terdapat di dalam `NodeList`.

**Code Snippet:**

```html
<p>A</p>
<p>B</p>
<p>C</p>

<script>
const list = document.querySelectorAll("p");

for (let i = 0; i < list.length; i++) {
    console.log(list[i].textContent);
}
</script>
```

**Output:**

```text
A
B
C
```

### 3. Static vs Live NodeList

`querySelectorAll()` menghasilkan koleksi statis, sedangkan `childNodes` menghasilkan koleksi *live*. Perubahan dokumen tidak otomatis memperbarui koleksi statis, tetapi dapat memperbarui koleksi *live*.

**Code Snippet:**

```html
<div id="container">
    <p>Item pertama</p>
</div>

<script>
const container = document.getElementById("container");

const snap = container.querySelectorAll("p");
const live = container.childNodes;

const newItem = document.createElement("p");
newItem.textContent = "Item kedua";

container.appendChild(newItem);

console.log(snap.length);
console.log(live.length);
</script>
```

**Output:**

```text
1
4
```

Catatan: `live.length` menghitung seluruh node anak, termasuk node teks akibat spasi dan baris baru pada HTML.

### 4. NodeList Bukan Array Asli

`NodeList` bukan *Array* sehingga tidak memiliki seluruh metode bawaan *Array*, seperti `push()`.

**Code Snippet:**

```html
<p>Contoh pertama</p>
<p>Contoh kedua</p>

<script>
const nodes = document.querySelectorAll("p");

console.log(Array.isArray(nodes));
console.log(typeof nodes.push);
</script>
```

**Output:**

```text
false
undefined
```

### 5. Mengubah NodeList Menjadi Array

`Array.from()` digunakan untuk mengubah `NodeList` menjadi *Array* sehingga metode bawaan *Array* dapat digunakan.

**Code Snippet:**

```html
<p>Satu</p>
<p>Dua</p>

<script>
const nodes = document.querySelectorAll("p");

const arr = Array.from(nodes);

console.log(arr.map(node => node.textContent).join(" - "));
</script>
```

**Output:**

```text
Satu - Dua
```

---

## Security and Privacy

Penggunaan `NodeList` pada dasarnya tidak menimbulkan risiko keamanan secara langsung. Namun, pengolahan node HTML tetap perlu memperhatikan beberapa hal berikut:

1. **Validasi input:** Pastikan data dari pengguna diperiksa sebelum dimasukkan ke dalam dokumen HTML.
2. **Hindari `innerHTML` untuk data tidak tepercaya:** Penggunaan `innerHTML` dengan input yang tidak divalidasi dapat menimbulkan risiko Cross-Site Scripting (XSS).
3. **Gunakan `textContent`:** Untuk menampilkan teks biasa, gunakan `textContent` agar data tidak diperlakukan sebagai kode HTML.
4. **Perhatikan perubahan DOM:** Manipulasi node harus dilakukan dengan benar agar tidak menyebabkan kesalahan tampilan atau perilaku halaman.
5. **Batasi sumber data:** Hindari memproses elemen atau data dari sumber yang tidak tepercaya tanpa pemeriksaan.

---

## Technical Summary

| Aspek | Keterangan |
|---|---|
| Teknologi | JavaScript |
| Bagian | HTML DOM |
| Jenis objek | DOM Collection |
| Fungsi | Menyimpan kumpulan node |
| Indeks | Dimulai dari `0` |
| Properti jumlah | `length` |
| Contoh static | `querySelectorAll()` |
| Contoh live | `childNodes` |
| Metode perulangan | `for`, `forEach()` |
| Konversi Array | `Array.from()`, spread syntax |
| Bukan Array asli | Ya |

---

## Spesifications

`NodeList` merupakan bagian dari standar DOM yang digunakan untuk merepresentasikan kumpulan node dalam dokumen.

Spesifikasi yang berkaitan:

1. **DOM Standard:** Menjelaskan antarmuka `NodeList`, termasuk properti dan metode yang tersedia.
2. **HTML Standard:** Menjelaskan struktur dokumen HTML dan hubungan antara elemen serta node.
3. **ECMAScript Language Specification:** Menjelaskan objek `Array` dan metode seperti `Array.from()` yang dapat digunakan untuk mengonversi `NodeList`.

---

## Compability

`NodeList` didukung oleh browser modern yang memiliki implementasi JavaScript dan DOM.

| Browser | Dukungan |
|---|---|
| Google Chrome | Didukung |
| Mozilla Firefox | Didukung |
| Microsoft Edge | Didukung |
| Safari | Didukung |
| Opera | Didukung |

Catatan: Metode modern seperti `forEach()` pada `NodeList` didukung oleh browser modern. Untuk kebutuhan kompatibilitas dengan browser lama, perulangan `for` dapat digunakan sebagai alternatif.

---

## Reference

W3Schools. (n.d.). W3Schools online web tutorials. https://www.w3schools.com
