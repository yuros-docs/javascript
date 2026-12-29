| **date**        | 2026-12-29 07:36:00 +0700                                                                  |
|-----------------|--------------------------------------------------------------------------------------------|
| **title**       | JS DOM Navigation                                                                          |
| **group**       | JS Advanced                                                                                |
| **sorts**       | 242                                                                                        |
| **terms**       | programming                                                                                |
| **owner**       | Kayla Muthmainnah                                                                          |
| **description** | Trasnlate and documentation on navigating between nodes in the HTML DOM  using JavaScript  |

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

###  code snipet 1

Mengambil teks dari elemen <h1 id="id01"> menggunakan firstChild.nodeValue:

document.getElementById("id02").innerHTML =
  document.getElementById("id01").firstChild.nodeValue;

### code snipet 2

Menggunakan childNodes[0].nodeValue:

document.getElementById("id02").innerHTML =
  document.getElementById("id01").childNodes[0].nodeValue;

### code snipet 3

Mengakses seluruh isi <body> dokumen:

document.getElementById("demo").innerHTML = document.body.innerHTML;

### code snipet 4

Mengakses seluruh dokumen root (document.documentElement):

document.getElementById("demo").innerHTML = document.documentElement.innerHTML;

### code snipet 5

Memeriksa nama tag node dengan nodeName:

document.getElementById("id02").innerHTML =
  document.getElementById("id01").nodeName; 

## Security and Privacy
Browser menjalankan manipulasi DOM di perangkat pengguna.

## Technical Summary
- Node vs Element: Browser dapat membaca spasi atau line break di HTML sebagai text node, sehingga firstChild kadang mengembalikan node berisi whitespace. Untuk mengambil elemen anak pertama, gunakan firstElementChild.

## Spesification
- API: W3C HTML DOM

## Compability

| Teknologi / Browser  | Status Kompatibilitas|	Keterangan             |
|----------------------|----------------------|------------------------|
| Semua browser modern | Kompatibel penuh     |	Standar inti DOM Web   |

## Reference
W3Schools. (2026). JavaScript DOM Navigation. W3Schools. https://www.w3schools.com/js/js_htmldom_navigation.asp