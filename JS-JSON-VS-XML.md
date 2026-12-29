| **date**       | 2026-12-29 06:22:00 +0700
|----------------|------------------------------------------------------------| 
| **title**      | JSON vs XML                                                |
| **group**      | JS Web API                                                 |
| **sorts**      | 206                                                        |
| **terms**      | programming                                                |
| **owner**      | Kayla Muthmainnah                                          |
| **description**| A Comparison of the JSON dan XML Data Formats in JavaScript|

## General
Anda bisa memakai JSON atau XML untuk menerima data dari server web. Keduanya bersifat self-describing (mudah dibaca manusia) dan hierarkis (nilai di dalam nilai), dan banyak bahasa pemrograman bisa menguraikannya.

Keunggulan JSON dibanding XML:

- JSON tidak menggunakan end tag.
- JSON lebih ringkas, sehingga lebih cepat dibaca dan ditulis.
- JSON mendukung array secara bawaan.
- JavaScript bisa mengurai JSON dengan fungsi standar JSON.parse(), sedangkan XML memerlukan XML parser.

## Atribute 

| Aspek	JSON	    | JSON                 | XML                   |
|-------------------|----------------------|-----------------------|
| Tag Penutup	    | Tidak ada	           | Wajib ada             |
| Ukuran Data	    | Lebih ringkas        | Lebih Panjang         |
| Dukungan Array    | Ya	           | Tidak secara native   |
| Cara Parsing di JS| JSON.parse()	   | DOMParser / XML Parser|
                 

## Example

### code snipet 1

Contoh data karyawan dalam format JSON:

{"employees":[
  { "firstName":"John", "lastName":"Doe" },
  { "firstName":"Anna", "lastName":"Smith" }
]}

### code snipet 2

Contoh data karyawan yang sama dalam format XML:

<employees>
  <employee>
    <firstName>John</firstName> <lastName>Doe</lastName>
  </employee>
  <employee>
    <firstName>Anna</firstName> <lastName>Smith</lastName>
  </employee>
</employees>

### code snipet 3

Parsing JSON di JavaScript:

const data = JSON.parse('{"name":"John"}');

### code snipet 4

Parsing XML di JavaScript dengan DOMParser:

const parser = new DOMParser();
const xmlDoc = parser.parseFromString("<name>John</name>", "text/xml");

### code snipet 5

Akses nilai hasil parsing:

console.log(data.name); // John
console.log(xmlDoc.getElementsByTagName("name")[0].childNodes[0].nodeValue); // John

## Security and Privacy
Pastikan input XML dari sumber tidak tepercaya tidak memicu serangan XXE (XML External Entity).

## Technical Summary
Kesimpulan: JSON jauh lebih populer untuk AJAX dan REST API modern karena lebih ringan dan terintegrasi langsung dengan JavaScript.

## Spesifications
Format: JSON & XML

## Compability

| Teknologi / Browser |	Status Kompatibilitas |	Keterangan                   |
|---------------------|-----------------------|------------------------------| 
| Semua browser modern|	Kompatibel penuh      |	Mendukung parsing JSON & XML |


## Reference
W3Schools. (2026). JavaScript JSON vs XML. W3Schools. https://www.w3schools.com/js/js_json_xml.asp