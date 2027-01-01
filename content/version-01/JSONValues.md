---
date: 2026-12-29T09:00:00+07:00
title: "JavaScript JSON Values: Tipe Nilai dalam JSON"
group: "JavaScript"
sorts: 205
terms: "programing"
owner: Mutiara Rengganis
description: "Penjelasan fitur JSON Values beserta contoh kode dan outputnya"
---

## General

JSON hanya menerima enam jenis nilai: **string, number, object, array, boolean, dan null**.

- **Object** dibungkus `{ }` dan berisi nol atau lebih pasangan nama/nilai. Nama wajib berupa string berkutip ganda.
- **Array** dibungkus `[ ]` dan berisi daftar nilai yang berurutan.
- **Nested value**: object dan array bisa saling bersarang untuk menyusun data kompleks.
- **String** adalah deretan karakter Unicode berkutip ganda. Karakter khusus ditulis dengan *backslash*.
- **Number** mencakup bilangan bulat, desimal, dan eksponen dalam satu tipe.
- **Boolean** hanya `true` atau `false`, huruf kecil dan tanpa kutip.
- **Null** menandai nilai kosong. `undefined` bukan nilai JSON.
- **Nilai JavaScript** seperti function, Date, Symbol, BigInt, NaN, dan Infinity tidak punya padanan di JSON, sehingga perlu dikonversi.

## Attribute

| Tipe | Contoh | Catatan |
|---|---|---|
| String | `"Budi"` | Wajib kutip ganda |
| Number | `30`, `-0.5`, `2.5E3` | Tanpa nol di depan atau tanda `+` |
| Object | `{"nama":"Budi"}` | Pasangan nama/nilai |
| Array | `["merah","hijau"]` | Berurutan |
| Boolean | `true` | Bukan `1` atau `0` |
| Null | `null` | Nilai kosong |

Escape string: `\"`, `\/`, `\\`, `\b`, `\f`, `\n`, `\r`, `\t`, `\uXXXX`.

## Example

Semua contoh dijalankan dengan Node.js v22.24.0.

###  code snipet 1: Object, array, dan nested value

Membaca data bersarang.

```javascript
const text = `{
  "nama": "Budi",
  "alamat": { "kota": "Bekasi" },
  "hobi": ["Membaca", "Bersepeda"]
}`;
const data = JSON.parse(text);
console.log(data.nama);
console.log(data.alamat.kota);
console.log(data.hobi[1]);
console.log(Array.isArray(data.hobi), typeof data.alamat);
```

Output:

```text
Budi
Bekasi
Bersepeda
true object
```

###  code snipet 2: String

Escape dibaca menjadi karakter aslinya, sedangkan kutip tunggal ditolak.

```javascript
const text = String.raw`{"kutipan": "Dia berkata \"Halo\"", "simbol": "\u00A9 2026", "baris": "A\nB"}`;
const data = JSON.parse(text);
console.log(data.kutipan);
console.log(data.simbol);
console.log(data.baris);

try {
  JSON.parse("{'nama': 'Budi'}");
} catch (e) {
  console.log(e.name + ": kutip tunggal tidak valid");
}
```

Output:

```text
Dia berkata "Halo"
© 2026
A
B
SyntaxError: kutip tunggal tidak valid
```

###  code snipet 3: Number

`"42"` berkutip tetap menjadi string.

```javascript
const data = JSON.parse('{"bulat": -7, "desimal": 1.82, "eksponen": 2.5e3, "teks": "42"}');
console.log(data);

for (const salah of ["05", "+42", "NaN", "Infinity", "0x7A"]) {
  try {
    JSON.parse(salah);
    console.log(salah, "-> valid");
  } catch (e) {
    console.log(salah, "->", e.name);
  }
}
```

Output:

```text
{ bulat: -7, desimal: 1.82, eksponen: 2500, teks: '42' }
05 -> SyntaxError
+42 -> SyntaxError
NaN -> SyntaxError
Infinity -> SyntaxError
0x7A -> SyntaxError
```

###  code snipet 4: Boolean, null, dan undefined

`JSON.stringify` membuang properti `undefined`, tetapi mengubahnya menjadi `null` di dalam array.

```javascript
const data = JSON.parse('{"anggota": true, "pelajar": false, "namaTengah": null}');
console.log(data.anggota, data.pelajar, data.namaTengah);

for (const salah of ["TRUE", "True", "undefined"]) {
  try {
    JSON.parse(salah);
  } catch (e) {
    console.log(salah, "->", e.name);
  }
}
console.log(JSON.stringify({ kota: undefined, desa: null }));
console.log(JSON.stringify([undefined]));
```

Output:

```text
true false null
TRUE -> SyntaxError
True -> SyntaxError
undefined -> SyntaxError
{"desa":null}
[null]
```

###  code snipet 5: Nilai JavaScript yang tidak didukung

Date otomatis menjadi string, function dan Symbol dibuang, NaN dan Infinity menjadi `null`, BigInt memicu error.

```javascript
console.log(JSON.stringify({
  tanggal: new Date("1986-12-14"),
  fungsi: function () {},
  simbol: Symbol("x"),
  nan: NaN,
  tak: Infinity
}));

try {
  JSON.stringify({ besar: 10n });
} catch (e) {
  console.log(e.name + ": BigInt tidak didukung");
}
console.log(JSON.stringify({ besar: (10n).toString() }));

const orang = JSON.parse('{"lahir": "1986-12-14"}');
const lahir = new Date(orang.lahir);
console.log(typeof orang.lahir, lahir.getUTCFullYear());

// Fungsi: simpan namanya saja, jangan pakai eval()
const aksi = { salam: () => "Halo" };
const cfg = JSON.parse('{"aksi": "salam"}');
console.log(aksi[cfg.aksi]());
```

Output:

```text
{"tanggal":"1986-12-14T00:00:00.000Z","nan":null,"tak":null}
TypeError: BigInt tidak didukung
{"besar":"10"}
string 1986
Halo
```

## Security and Privacy

- Gunakan `JSON.parse()`, jangan `eval()`, karena `eval()` dapat menjalankan kode berbahaya.
- Validasi struktur dan tipe data dari sumber luar, dan batasi ukurannya.
- Bungkus `JSON.parse()` dengan `try...catch`.
- JSON tidak mengenkripsi data. Gunakan HTTPS, dan jangan menyertakan data sensitif yang tidak perlu.

## Technical Summary

- `JSON.parse()` mengubah teks menjadi nilai JavaScript; `JSON.stringify()` sebaliknya.
- Parameter *reviver* (parse) dan *replacer* (stringify) dapat mengatur konversi.
- Angka besar bisa kehilangan presisi di JavaScript; simpan sebagai string bila perlu.

## Spesifications

| Item | Spesifikasi |
|---|---|
| Format JSON | RFC 8259 dan ECMA-404 |
| Objek `JSON` di JavaScript | ECMAScript (ECMA-262) |
| Media type | `application/json` |
| Encoding pertukaran data | UTF-8 |

## Compability

| Teknologi | Cara membaca JSON | Cara membuat JSON |
|---|---|---|
| JavaScript / Node.js | `JSON.parse()` | `JSON.stringify()` |
| Python | `json.loads()` | `json.dumps()` |
| PHP | `json_decode()` | `json_encode()` |
| Java | Library (mis. Jackson) | Library (mis. Jackson) |
| Rust | Crate `serde_json` | Crate `serde_json` |

## Reference

- Bray, T. (Ed.). (2017). *The JavaScript Object Notation (JSON) data interchange format* (RFC 8259). RFC Editor. https://doi.org/10.17487/RFC8259
- Ecma International. (2017). *The JSON data interchange syntax* (ECMA-404, 2nd ed.). https://ecma-international.org/publications-and-standards/standards/ecma-404/
- W3Schools. (n.d.). *JavaScript JSON values*. Retrieved December 28, 2026, from https://www.w3schools.com/js/js_json_datatypes.asp
