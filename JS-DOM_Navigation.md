---
date: 2026-12-29T07:36:00+07:00
title: "JS DOM Navigation"
group: "JS Advanced"
sorts: 242
terms: "programming"
owner: "Kayla Muthmainnah"
description: "Translation and documentation on navigating between nodes in the HTML DOM using JavaScript"
---


## General

Menurut standar W3C HTML DOM, segala sesuatu di dalam dokumen HTML adalah sebuah node:

Seluruh dokumen adalah document node.
Setiap elemen HTML adalah element node.
Teks di dalam elemen HTML adalah text node.
Setiap atribut HTML adalah attribute node.
Komentar adalah comment node.

Node-node dalam pohon DOM (node tree) memiliki hubungan hierarkis: parent, child, dan sibling.

## Attribute

| Properti Navigasi     | Deskripsi                              |
|-----------------------|----------------------------------------|
| parentNode	        | Mengakses node induk                   |
| childNodes[nodenumber]| Mengakses node anak berdasarkan indeks |
| firstChild	        | Mengakses node anak pertama            |
| lastChild	        | Mengakses node anak terakhir           |
| nextSibling           | Mengakses node saudara berikutnya      |
| previousSibling	| Mengakses node saudara sebelumnya      |

## Example

### code snippet 1

Mengambil teks dari elemen `<h1 id="id01">` menggunakan `firstChild.nodeValue`:

```javascript
document.getElementById("id02").innerHTML =
  document.getElementById("id01").firstChild.nodeValue;
```

### code snippet 2

Menggunakan `childNodes[0].nodeValue`:

```javascript
document.getElementById("id02").innerHTML =
  document.getElementById("id01").childNodes[0].nodeValue;
```

### code snippet 3

Mengakses seluruh isi `<body>` dokumen:

```javascript
document.getElementById("demo").innerHTML = document.body.innerHTML;
```

### code snippet 4

Mengakses seluruh dokumen root (`document.documentElement`):

```javascript
document.getElementById("demo").innerHTML = document.documentElement.innerHTML;
```

### code snippet 5

Memeriksa nama tag node dengan `nodeName`:

```javascript
document.getElementById("id02").innerHTML =
  document.getElementById("id01").nodeName;
```
 
## Security and Privacy
Browser menjalankan manipulasi DOM di perangkat pengguna.

## Technical Summary
- Node vs Element: Browser dapat membaca spasi atau line break di HTML sebagai text node, sehingga firstChild kadang mengembalikan node berisi whitespace. Untuk mengambil elemen anak pertama, gunakan firstElementChild.

## Specification
- API: W3C HTML DOM

## Compatibility

| Teknologi / Browser  | Status Kompatibilitas|	Keterangan             |
|----------------------|----------------------|------------------------|
| Semua browser modern | Kompatibel penuh     |	Standar inti DOM Web   |

## Reference
W3Schools. (2026). JavaScript DOM Navigation. W3Schools. https://www.w3schools.com/js/js_htmldom_navigation.asp
