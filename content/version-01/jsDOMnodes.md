---
date: 2026-12-28T18:28:00+07:00
title: "JavaScript HTML DOM nodes"
group: "JavaScript"
sorts: 244
terms: "programing"
owner: Sinta Nurjannah 
description: "Documentation on HTML DOM node manipulation in JavaScript (createElement, createTextNode, appendChild, insertBefore, remove, removeChild, and replaceChild) along with five simple code examples and out."
---

## General
**HTML DOM Nodes** merujuk pada struktur pohon objek yang merepresentasikan dokumen HTML di peramban web. Setiap tag, teks, maupun atribut di dalam halaman dipandang sebagai *node* yang dapat dibuat, disisipkan, diganti, atau dihapus secara dinamis menggunakan JavaScript.

Pada halaman dokumentasi W3Schools *JavaScript HTML DOM Elements (Nodes)*, alur utamanya mencakup pembuatan elemen baru (`createElement` dan `createTextNode`), penempatan sebagai anak terakhir (`appendChild`) atau sebelum node tertentu (`insertBefore`), penghapusan langsung (`remove`), penghapusan melalui induk (`removeChild`), serta penggantian node (`replaceChild`).

## Attribute
Properti dan metode utama yang berkaitan dengan pengelolaan *node* HTML DOM meliputi:

- **`document.createElement(tagName)`**: Membuat *element node* baru sesuai nama tag HTML yang diberikan.
- **`document.createTextNode(text)`**: Membuat *text node* baru berisi string teks sebelum ditempelkan ke elemen.
- **`parent.appendChild(node)`**: Menambahkan *node* baru sebagai anak terakhir di dalam elemen induk.
- **`parent.insertBefore(newNode, referenceNode)`**: Menyisipkan *node* baru tepat sebelum *referenceNode* di dalam elemen induk.
- **`element.remove()`**: Menghapus elemen secara langsung dari pohon DOM pada peramban modern.
- **`parent.removeChild(childNode)`**: Menghapus *child node* tertentu melalui referensi elemen induknya.
- **`child.parentNode`**: Properti *read-only* yang mengembalikan referensi ke elemen induk dari *node* tersebut.
- **`parent.replaceChild(newChild, oldChild)`**: Mengganti *child node* yang sudah ada dengan *node* baru di dalam elemen induk.

## Example

### Contoh 1
Membuat elemen paragraf dan *text node* baru, lalu menambahkannya ke akhir wadah `div1` menggunakan `appendChild()`.
```html
<div id="div1">
  <p id="p1">Paragraf pertama.</p>
  <p id="p2">Paragraf kedua.</p>
</div>

<script>
  const para = document.createElement("p");
  const node = document.createTextNode("Paragraf baru di akhir.");
  para.appendChild(node);

  const element = document.getElementById("div1");
  element.appendChild(para);

  console.log(element.children.length);
  console.log(element.lastElementChild.textContent);
</script>
```

**Output:**
```text
3
Paragraf baru di akhir.
```

### Contoh 2
Menyisipkan elemen baru sebelum anak tertentu di dalam induk menggunakan `insertBefore()`.
```html
<div id="div1">
  <p id="p1">Paragraf pertama.</p>
  <p id="p2">Paragraf kedua.</p>
</div>

<script>
  const parent = document.getElementById("div1");
  const p1 = document.getElementById("p1");

  const para = document.createElement("p");
  para.appendChild(document.createTextNode("Paragraf sisipan."));

  parent.insertBefore(para, p1);
  console.log(parent.firstElementChild.textContent);
</script>
```

**Output:**
```text
Paragraf sisipan.
```

### Contoh 3
Menghapus elemen secara langsung dari dokumen menggunakan `remove()`.
```html
<div id="div1">
  <p id="p1">Paragraf pertama.</p>
  <p id="p2">Paragraf kedua.</p>
</div>

<script>
  const elmnt = document.getElementById("p1");
  elmnt.remove();

  const div1 = document.getElementById("div1");
  console.log(div1.children.length);
  console.log(div1.firstElementChild.id);
</script>
```

**Output:**
```text
1
p2
```

### Contoh 4
Menghapus *child node* melalui induknya dengan `removeChild()` serta pola alternatif menggunakan `parentNode`.
```html
<div id="div1">
  <p id="p1">Paragraf pertama.</p>
  <p id="p2">Paragraf kedua.</p>
</div>

<script>
  const parent = document.getElementById("div1");
  const child = document.getElementById("p1");
  parent.removeChild(child);

  const p2 = document.getElementById("p2");
  p2.parentNode.removeChild(p2);

  console.log(parent.children.length);
</script>
```

**Output:**
```text
0
```

### Contoh 5
Mengganti elemen paragraf yang sudah ada dengan elemen baru menggunakan `replaceChild()`.
```html
<div id="div1">
  <p id="p1">Paragraf lama.</p>
  <p id="p2">Paragraf kedua.</p>
</div>

<script>
  const parent = document.getElementById("div1");
  const oldPara = document.getElementById("p1");

  const newPara = document.createElement("p");
  newPara.id = "p1-baru";
  newPara.textContent = "Paragraf pengganti.";

  parent.replaceChild(newPara, oldPara);
  console.log(parent.firstElementChild.id);
  console.log(parent.firstElementChild.textContent);
</script>
```

**Output:**
```text
p1-baru
Paragraf pengganti.
```

## Security and Privacy
- **Risiko XSS (*Cross-Site Scripting*)**: Menggunakan `createElement()` dan `createTextNode()` (atau `textContent`) jauh lebih aman dibanding menyuntikkan string mentah ke `innerHTML`, karena teks diperlakukan sebagai literal dan bukan kode HTML yang dieksekusi.
- **Validasi Input Pengguna**: Jika teks atau atribut *node* berasal dari input pengguna atau API eksternal, tetap lakukan validasi dan pembatasan skema (misalnya mencegah `javascript:` URI pada atribut `href`).
- **Keamanan Referensi DOM**: Pastikan *node* yang dilewatkan ke `insertBefore()`, `removeChild()`, atau `replaceChild()` benar-benar merupakan anak yang valid dari induk tersebut agar tidak memicu *exception* atau memindahkan elemen tak terduga.

## Technical Summary
- **Pemindahan *Node* Otomatis**: Dalam DOM, sebuah *node* hanya dapat berada di satu lokasi dalam pohon. Memanggil `appendChild()` atau `insertBefore()` pada *node* yang sudah ada akan memindahkannya, bukan menggandakannya.
- **Perbedaan `remove()` vs `removeChild()`**: `remove()` tidak memerlukan referensi ke elemen induk, sedangkan `removeChild()` mengembalikan *node* yang dihapus sehingga masih dapat disimpan dan dipakai ulang.
- **Sinkronisasi Tata Letak**: Penambahan, penggantian, atau penghapusan *node* memicu pembaruan pohon DOM dan dapat memicu *reflow/repaint* pada tata letak halaman.

## Spesifications
| Spesifikasi | Status / Standar | Keterangan |
| --- | --- | --- |
| **DOM Living Standard (WHATWG)** | Living Standard | Mendefinisikan antarmuka `Node`, `Element`, `ChildNode.remove()`, dan metode mutasi pohon. |
| **HTML Living Standard (WHATWG)** | Living Standard | Mendefinisikan integrasi dokumen HTML, `document.createElement()`, dan `document.createTextNode()`. |

## Compability
| Teknologi / Peramban | `createElement` / `appendChild` / `replaceChild` | `remove()` | Catatan Kompatibilitas |
| --- | --- | --- | --- |
| **Google Chrome** | Didukung | Didukung | Dukungan penuh pada versi modern |
| **Mozilla Firefox** | Didukung | Didukung | Dukungan penuh pada versi modern |
| **Apple Safari** | Didukung | Didukung | Dukungan penuh pada versi modern |
| **Microsoft Edge** | Didukung | Didukung | Dukungan penuh pada versi modern |
| **Internet Explorer** | Didukung (IE8+) | Tidak didukung | Gunakan `removeChild()` sebagai fallback pada IE |

## Reference
- W3Schools. (2026). *JavaScript HTML DOM Elements (Nodes). Refsnes Data*. Diakses pada 28 Desember 2026 dari https://www.w3schools.com/js/js_htmldom_nodes.asp