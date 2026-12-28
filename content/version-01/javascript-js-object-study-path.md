---
date: 2026-12-26 13:00:00+07:00
title: "JavaScript Objects Study Path"
group: "JavaScript"
sorts: 283
terms: "Programing"
owner: "Labib Agus Priambodo"
description: "Advanced guide to JavaScript objects covering definitions, this binding, iteration, accessors, management, protection, prototypes, and references."
---

## General
Materi lanjutan objek JavaScript mencakup delapan tahap pembelajaran:

1. **Object Definitions**: Membuat objek dengan literal `{}`, `new Object()`, `Object.assign()`, `Object.create()`, dan `Object.fromEntries()`.
2. **Object `this`**: Di dalam metode objek, `this` merujuk pada objek pemilik metode.
3. **Object Iterations**: Menggunakan `Object.keys()`, `Object.values()`, `Object.entries()`, dan `Object.groupBy()`.
4. **Object Get & Set**: Getter dan setter mendefinisikan *accessor* / *computed properties*.
5. **Object Management**: Mengakses *property descriptor* serta menambah/mengubah atribut properti dengan `Object.defineProperty()`.
6. **Object Protection**: `Object.preventExtensions()`, `Object.seal()`, dan `Object.freeze()` untuk mencegah perubahan objek.
7. **Object Prototypes**: Objek mewarisi properti dan metode dari prototipe melalui *prototype chain*.
8. **Object Reference**: Objek disalin berdasarkan referensi memori, bukan nilai.

## Attribute
Atribut, metode, dan konsep utama objek lanjutan:

- **`Object.assign(target, ...sources)`**: Menyalin properti enumerable ke objek target.
- **`Object.create(proto)`**: Membuat objek baru dengan prototipe tertentu.
- **`Object.fromEntries(iterable)`**: Mengubah pasangan `[key, value]` menjadi objek.
- **`Object.keys()` / `values()` / `entries()`**: Iterasi properti objek.
- **`Object.groupBy(iterable, callback)`**: Mengelompokkan elemen ke dalam objek berdasarkan hasil callback.
- **`get` / `set`**: Sintaks accessor properti.
- **`Object.defineProperty()` / `getOwnPropertyDescriptor()`**: Manajemen deskriptor (`value`, `writable`, `enumerable`, `configurable`).
- **`Object.preventExtensions()` / `seal()` / `freeze()`**: Tingkat perlindungan objek.
- **`Object.getPrototypeOf()` / `Object.prototype`**: Rantai prototipe.

## Example

###  code snipet 1

```javascript
const buku1 = { judul: "Logika", harga: 45000 };
const buku2 = new Object();
buku2.judul = "Algoritma";
buku2.harga = 60000;

const bukuGabungan = Object.assign({}, buku1, { penulis: "Rina" });
const pasangan = [["kode", "B01"], ["stok", 12]];
const buku3 = Object.fromEntries(pasangan);

const formatBuku = { info() { return this.judul + " - Rp" + this.harga; } };
const buku4 = Object.create(formatBuku);
buku4.judul = "Basis Data";
buku4.harga = 70000;

console.log(bukuGabungan.judul + " oleh " + bukuGabungan.penulis);
console.log(buku3.kode + " stok: " + buku3.stok);
console.log(buku4.info());
```

Output:

```text
Logika oleh Rina
B01 stok: 12
Basis Data - Rp70000
```

###  code snipet 2

```javascript
const rekening = {
    _saldo: 100000,
    pemilik: "Dewi",
    get saldo() {
        return "Rp" + this._saldo;
    },
    set saldo(jumlah) {
        if (jumlah >= 0) {
            this._saldo = jumlah;
        } else {
            console.log("Saldo tidak boleh negatif!");
        }
    },
    cekPemilik() {
        return "Rekening milik " + this.pemilik;
    }
};

console.log(rekening.cekPemilik());
console.log(rekening.saldo);
rekening.saldo = 250000;
console.log(rekening.saldo);
rekening.saldo = -5000;
```

Output:

```text
Rekening milik Dewi
Rp100000
Rp250000
Saldo tidak boleh negatif!
```

###  code snipet 3

```javascript
const daftarTugas = {
    desain: "Membuat sketsa UI",
    coding: "Menulis fungsi keranjang",
    review: "Mengecek bug halaman"
};

console.log("Keys:", Object.keys(daftarTugas));
console.log("Values:", Object.values(daftarTugas));

for (const [kategori, tugas] of Object.entries(daftarTugas)) {
    console.log(`${kategori} -> ${tugas}`);
}

const produk = [
    { nama: "Sabun", jenis: "kebersihan" },
    { nama: "Sampo", jenis: "kebersihan" },
    { nama: "Apel", jenis: "makanan" }
];

const kelompok = Object.groupBy(produk, (item) => item.jenis);
console.log("Kebersihan:", kelompok.kebersihan.map(p => p.nama));
console.log("Makanan:", kelompok.makanan.map(p => p.nama));
```

Output:

```text
Keys: [ 'desain', 'coding', 'review' ]
Values: [ 'Membuat sketsa UI', 'Menulis fungsi keranjang', 'Mengecek bug halaman' ]
desain -> Membuat sketsa UI
coding -> Menulis fungsi keranjang
review -> Mengecek bug halaman
Kebersihan: [ 'Sabun', 'Sampo' ]
Makanan: [ 'Apel' ]
```

###  code snipet 4

```javascript
const pengaturan = {};
Object.defineProperty(pengaturan, "modeGelap", {
    value: true,
    writable: false,
    enumerable: true,
    configurable: false
});

console.log("Deskriptor writable:", Object.getOwnPropertyDescriptor(pengaturan, "modeGelap").writable);
pengaturan.modeGelap = false;
console.log("Mode gelap:", pengaturan.modeGelap);

const profilA = { nama: "Andi", umur: 25 };
Object.seal(profilA);
profilA.umur = 26;
delete profilA.nama;
profilA.kota = "Medan";
console.log("Profil A:", profilA, "Sealed:", Object.isSealed(profilA));

const profilB = { nama: "Budi" };
Object.freeze(profilB);
profilB.nama = "Bukan Budi";
console.log("Profil B:", profilB, "Frozen:", Object.isFrozen(profilB));
```

Output:

```text
Deskriptor writable: false
Mode gelap: true
Profil A: { nama: 'Andi', umur: 26 } Sealed: true
Profil B: { nama: 'Budi' } Frozen: true
```

###  code snipet 5

```javascript
const kendaraan = {
    roda: 4,
    infoRoda() {
        return "Jumlah roda: " + this.roda;
    }
};

const truk = Object.create(kendaraan);
truk.roda = 6;
console.log(truk.infoRoda());
console.log("Prototipe truk adalah kendaraan?", Object.getPrototypeOf(truk) === kendaraan);

const alamatA = { jalan: "Melati", nomor: 10 };
const alamatB = alamatA;
alamatB.nomor = 25;
console.log("Nomor alamat A ikut berubah:", alamatA.nomor);
console.log("Apakah referensi sama?", alamatA === alamatB);

const alamatC = { ...alamatA };
alamatC.nomor = 99;
console.log("Alamat A tetap:", alamatA.nomor, "| Alamat C:", alamatC.nomor);
```

Output:

```text
Jumlah roda: 6
Prototipe truk adalah kendaraan? true
Nomor alamat A ikut berubah: 25
Apakah referensi sama? true
Alamat A tetap: 25 | Alamat C: 99
```

## Security and Privacy
- **Prototype Pollution**: Hindari menggabungkan objek dari input pengguna secara langsung dengan `Object.assign` atau spread ke objek target tanpa menyaring kunci `__proto__`, `constructor`, dan `prototype`.
- **Immutability**: Gunakan `Object.freeze()` pada objek konfigurasi atau konstanta keamanan agar tidak dapat dimodifikasi saat runtime.
- **Kebocoran Referensi**: Saat mengembalikan objek internal dari fungsi/modul, buat salinan (`{ ...obj }`) agar pemanggil tidak bisa memodifikasi state internal secara langsung.

## Technical Summary
- Objek disimpan dan dibandingkan berdasarkan referensi (`===` mengecek identitas referensi).
- `Object.seal()` mengubah `configurable` menjadi `false`, tetapi `writable` tetap.
- `Object.freeze()` membuat properti menjadi *non-writable* dan *non-configurable* (hanya dangkal / *shallow*).
- `Object.groupBy()` mengembalikan objek dengan prototipe `null`.
- `Object.create(null)` membuat objek tanpa prototipe (berguna sebagai kamus murni).
- `this` pada metode ditentukan oleh cara pemanggilan, bukan lokasi definisi.

## Spesifications
- **Spesifikasi**: ECMAScript Object Internal Methods & Properties (ES5–ES2024).
- **Deskriptor Properti**: `value`, `writable`, `get`, `set`, `enumerable`, `configurable`.
- **Metode Modern**: `Object.groupBy()` dan `Map.groupBy()` (ES2024).
- **Urutan Iterasi**: Properti string diiterasi berdasarkan urutan penyisipan (integer keys lebih dulu).

## Compability

| Fitur | Dukungan Engine | Catatan |
|---|---|---|
| `Object.assign` / `create` / `defineProperty` | ES5+ | Didukung luas di semua browser modern. |
| `Object.entries` / `values` / `fromEntries` | ES2017–ES2019 | Butuh polyfill untuk IE11. |
| `Object.groupBy` | ES2024 (Chrome 117+, Firefox 119+, Safari 17.4+) | Belum didukung di lingkungan lama. |
| `Object.freeze` / `seal` | ES5+ | Perlindungan dangkal (tidak rekursif untuk objek bersarang). |
| Spread `{ ...obj }` | ES2018+ | Salinan dangkal (shallow copy). |
| `Object.hasOwn` | ES2022+ | Pengganti aman dari `hasOwnProperty()`. |

## Reference

- W3Schools. (n.d.). *JavaScript objects - Advanced*. W3Schools. https://www.w3schools.com/js/js_object_advanced.asp
