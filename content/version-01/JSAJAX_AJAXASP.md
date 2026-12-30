---
date: 2026-12-28T09:00:00+07:00
title: "JavaScript AJAX ASP"
group: "JavaScript"
sorts: 315
terms: "programing"
owner: Syifa Nayla Putri
description: "Dokumentasi komunikasi AJAX antara halaman web dan server ASP"
---

## General

AJAX membuat halaman web bisa meminta data ke server tanpa memuat ulang seluruh halaman. Contohnya fitur saran nama: setiap kali pengguna mengetik, JavaScript mengirim huruf tersebut ke file ASP, lalu server membalas dengan nama yang cocok.

## Attribute

| Atribut | Penjelasan |
|---|---|
| `onkeyup` | *Event* yang berjalan saat tombol keyboard dilepas |
| `XMLHttpRequest` | Objek untuk mengirim permintaan ke server |
| `onload` | Fungsi yang dipanggil saat balasan diterima |
| `open()` | Menentukan metode dan alamat permintaan |
| `send()` | Mengirim permintaan |
| `q` | Parameter berisi teks yang diketik pengguna |
| `gethint.asp` | File di server yang mencari nama |

## Example

### code snipet 1

Halaman saran nama dengan `XMLHttpRequest`.

```html
<p>Nama: <input type="text" onkeyup="showHint(this.value)"></p>
<p>Saran: <span id="txtHint"></span></p>

<script>
function showHint(str) {
  const target = document.getElementById("txtHint");
  if (str.length == 0) {
    target.textContent = "";
    return;
  }
  const xhr = new XMLHttpRequest();
  xhr.onload = function () {
    target.textContent = this.status === 200 ? this.responseText : "Gagal memuat";
  };
  xhr.open("GET", "gethint.asp?q=" + encodeURIComponent(str));
  xhr.send();
}
</script>
```

Output (isi bagian "Saran" untuk tiap ketikan):

```text
"an" -> "Andi , Anisa"
"z" -> "no suggestion"
"" -> ""
```

### code snipet 2

Logika pencarian nama, ditulis ulang dalam JavaScript.

```javascript
const nama = ["Andi", "Anisa", "Budi", "Citra", "Dewi"];
const cari = (q) =>
  nama.filter((n) => n.toLowerCase().startsWith(q.toLowerCase())).join(" , ") || "no suggestion";

console.log(cari("an"));
console.log(cari("z"));
```

Output:

```text
Andi , Anisa
no suggestion
```

### code snipet 3

Mengamankan karakter khusus pada URL.

```javascript
const str = "a&b c";
console.log("gethint.asp?q=" + encodeURIComponent(str));
```

Output:

```text
gethint.asp?q=a%26b%20c
```

### code snipet 4

Cara lain mengirim permintaan dengan `fetch()`.

```javascript
const http = require("http");
const server = http.createServer((req, res) => res.end("Budi"));

server.listen(0, async () => {
  const url = `http://localhost:${server.address().port}/gethint.asp?q=bu`;
  const response = await fetch(url);
  console.log(response.status);
  console.log(await response.text());
  server.close();
});
```

Output:

```text
200
Budi
```

### code snipet 5

File `gethint.asp` di sisi server (VBScript).

```asp
<%
Response.Expires = -1
Dim nama, q, hint, i
nama = Array("Andi", "Anisa", "Budi", "Citra", "Dewi")
q = UCase(Request.QueryString("q"))
hint = ""

If Len(q) > 0 Then
  For i = 0 To UBound(nama)
    If q = UCase(Left(nama(i), Len(q))) Then
      If hint <> "" Then hint = hint & " , "
      hint = hint & nama(i)
    End If
  Next
End If

If hint = "" Then hint = "no suggestion"
Response.Write(hint)
%>
```

Output yang diharapkan untuk `gethint.asp?q=an` (belum dijalankan):

```text
Andi , Anisa
```

## Security and Privacy

- Validasi dan batasi panjang parameter `q` di server.
- Gunakan `textContent`, bukan `innerHTML`, agar balasan server tidak dijalankan sebagai HTML.
- Kirim data lewat HTTPS, dan jangan menaruh data sensitif pada URL.
- Jangan menampilkan data pribadi pengguna lain sebagai saran.

## Technical Summary

- Pengguna mengetik, lalu `showHint()` berjalan.
- Jika kolom kosong, saran dihapus tanpa menghubungi server.
- Jika terisi, permintaan `GET` dikirim ke `gethint.asp`.
- Server mencocokkan awalan nama, kemudian hasilnya ditampilkan di halaman.

## Spesifications

| Spesifikasi | Keterangan |
|---|---|
| Sisi klien | HTML dan JavaScript |
| Sisi server | Classic ASP dengan VBScript |
| Metode HTTP | `GET` |
| Format balasan | Teks |
| Ekstensi file | `.html`, `.js`, `.asp` |

## Compability

| Teknologi | Keterangan |
|---|---|
| Browser modern | Mendukung `XMLHttpRequest` dan `fetch()` |
| IIS (Windows) | Menjalankan Classic ASP jika fiturnya diaktifkan |
| Node.js | Mendukung `fetch()` sejak versi 18, tetapi tidak menjalankan file ASP |
| PHP | Bisa menggantikan ASP sebagai pengolah permintaan AJAX |

## Reference

- W3Schools. (n.d.). *AJAX ASP*. Retrieved December 28, 2026, from https://www.w3schools.com/js/js_ajax_asp.asp
