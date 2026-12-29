| **date**       | 2026-12-29 06:04:00 +0700
|----------------|-----------------------------------------------------------------------------------------------------------------------------| 
| **title**      | JSON HTML                                                                                                                   |
| **group**      | JS Web API                                                                                                                  |
| **sorts**      | 200                                                                                                                         |
| **terms**      | programming                                                                                                                 |
| **owner**      | Kayla Muthmainnah                                                                                                           |
| **description**| Translation and Documentation on how to display JSON Data in HTML Elements such as tables or dropdown menus using JavaScript|

## General
JSON sangat mudah diubah menjadi objek JavaScript menggunakan JSON.parse(). Setelah menjadi objek atau array JavaScript, data tersebut dapat diulang (loop) dan disisipkan ke dalam elemen HTML (misalnya <table> atau <select>) menggunakan innerHTML.

## Atribute

| Properti / Metode        | Deskripsi
|--------------------------|-----------------------------------------------------------| 
| JSON.parse()             | Untuk mengubah string JSON menjadi objek JavaScript       |
| innerHTML                | Untuk mengisi atau mengubah konten HTML dari sebuah elemen|
| document.getElementById()| Untuk memilih elemen HTML berdasarkan id                  |

## Example

### code snipet 1

Membuat tabel HTML dari data JSON:

let text = "<table border='1'>";
for (let x in myObj) {
  text += "<tr><td>" + myObj[x].name + "</td></tr>";
}
text += "</table>";
document.getElementById("demo").innerHTML = text;

### code snipet 2

Membuat daftar dropdown (<select>) dari data JSON:

let text = "<select>";
for (let x in myObj) {
  text += "<option>" + myObj[x].name + "</option>";
}
text += "</select>";
document.getElementById("demo").innerHTML = text;

### code snipet 3

Mengambil data JSON dari server menggunakan fetch():

fetch("data.json")
  .then(response => response.json())
  .then(data => {
    document.getElementById("demo").innerHTML = data.name;
  });

### code snipet 4

Menampilkan satu properti dari objek hasil JSON.parse():

const obj = JSON.parse('{"name":"John", "age":30}');
document.getElementById("demo").innerHTML = obj.name;

### code snipet 5

Membuat daftar <ul> dari array objek JSON:

let list = "<ul>";
items.forEach(item => { list += `<li>${item}</li>`; });
list += "</ul>";

## Security and Privacy
Jangan masukkan data JSON mentah dari pengguna ke innerHTML tanpa sanitasi, karena cara itu membuka celah XSS (Cross-Site Scripting). Untuk menampilkan teks biasa, gunakan textContent.

## Technical Summary
- Alur Umum: Ambil JSON → JSON.parse() → Looping data → Render ke DOM HTML.

## Spesifications
- Format Data: JSON (RFC 8259)
- API: HTML DOM

## Compability

| Teknologi / Browser |	Status Kompatibilitas |	Keterangan                         |
|---------------------|-----------------------|------------------------------------|
| Semua Browser Modern|	Kompatibel penuh      |	Mendukung JSON.parse() dan DOM API |

Reference
W3Schools. (2026). JavaScript JSON HTML. W3Schools. https://www.w3schools.com/js/js_json_html.asp


 