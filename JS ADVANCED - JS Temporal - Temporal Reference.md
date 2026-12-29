---
date: 2026-12-28T10:37:00+07:00
title: "JavaScript Temporal Reference"
group: "JavaScript"
sorts: 5
terms: "programming"
owner: "Firsya Faridah"
description: "Temporal objects, methods, and properties for handling dates and times."
---

*General
Temporal adalah kumpulan objek di JavaScript untuk mengolah tanggal, waktu, dan
durasi

Objek utama
- Temporal.Duration: lamanya waktu
- Temporal.Now: waktu saat ini
- Temporal.Instant: satu titik waktu yang pasti, tidak bergantung zona waktu
- Temporal.ZonedDateTime: tanggal dan waktu pada zona waktu tertentu
- Temporal.PlainDate: tanggal saja
- Temporal.PlainTime: jam saja
- Temporal.PlainDateTime: tanggal dan jam
- Temporal.PlainYearMonth: tahun dan bulan
- Temporal.PlainMonthDay: bulan dan tanggal

Operasi yang umum
- Membuat objek: from() atau new
- Menghitung: add(), subtract(), round() menghasilkan objek baru
- Membandingkan: compare(), equals(), since(), until()
- Mengubah jadi teks: toString(), toJSON(), toLocaleString()

*referensi w3school
const z = Temporal.ZonedDateTime.from("2026-05-17T14:30:00[Europe/Oslo]");
console.log(z.toString());

Output:
2026-05-17T14:30:00+02:00[Europe/Oslo]

*Attribute
- Duration: years, months, weeks, hours, minutes, seconds, 
milliseconds, microseconds, nanoseconds, sign, blank
- PlainDate: year, month, day, dayOfWeek, dayOfYear, weekOFYear,
daysInMonth, dayInYear, inLeapYear
- PlainTime: hour, minute, second, millisecond, microsecond, nanosecond
- PlainDateTime: gabungan properti tanggal dan jam 
- ZonedDateTime: properti tanggal dan jam, ditambah timeZoneId, offset, epochMilliseconds
- PlainYearMonth: year, month, daysInMonth, inLeapYear
- PlainMonthDay: monthCode, day

*Example
1. Code snippet 1: Menghitung sisa hari 
const hariIni = Temporal.PlainDate.from("2026-12-28");
const tahunBaru = Temporal.PlainDate.from("2027-01-01");
console.log(hariIni.until(tahunBaru).days);

Output:
4

2. Code snippet 2: Batas pengembalian buku 
const pinjam = Temporal.PlainDate.from("2026-12-28");
console.log(pinjam.add({ days: 7 }).toString());

Output:
2027-01-04

3. Code snippet 3: Membandingkan tenggat
const kumpul = Temporal.PlainDate.from("2026-12-30");
const batas = Temporal.PlainDate.from("2026-12-31");
console.log(Temporal.PlainDate.compare(kumpul, batas));

Output:
-1

4. Code snippet 4: Informasi sebuah tanggal
const d = Temporal.PlainDate.from("2028-02-10");
console.log(d.inLeapYear);
console.log(d.daysInMonth);

Output:
true
29

5. Code snippet 5: Mengubah durasi ke menit
const belajar = Temporal.Duration.from({ hours: 2, minutes: 30 });
console.log(belajar.total({ unit: "minutes" }));

Output:
150 

*Security and Privacy
Zona waktu pengguna (Temporal.Now.timeZoneId()) dapat memberi petunjuk tentang lokasinya. Kumpulkan hanya jika diperlukan.

*Technical Summary
- Objek Temporal tidak bisa diubah (immutable).
- Tipe Plain tidak menyimpan zona waktu.
- Tipe Plain tidak menyimpan zona waktu.

*Spesifications
Temporal adalah bagian dari standar ECMAScript yang dikembangkan lewat proposal TC39.

*Compability
Halaman referensi W3Schools tidak mencantumkan dukungan browser. Data berikut dari sumber kedua di bagian Reference:
- Chrome, Edge: 144 ke atas
- Firefox: 139 ke atas
- Safari: 27.3 ke atas
- Node.js: 26 ke atas
- Versi lebih lama: memerlukan polyfill, misalnya @js-temporal/polyfill

*Reference: - 

*JS ADVANCED - JS Meta & Proxy - Meta Reflect 

*General
Reflect adalah objek bawaan JavaScript berisi method untuk melakukan operasi dasar pada objek, seperti membaca, mengisi, atau menghapus properti. Fitur ini hadir sejak ES6 (2015) dan dirancang untuk dipakai berpasangan dengan Proxy.

Daftar method
- has(): mengecek keberadaan properti.
- get(): membaca nilai properti.
- set(): mengisi nilai properti.
- deleteProperty(): menghapus properti.
- apply(): memanggil fungsi dengan this dan daftar argumen tertentu.
- construct(): membuat objek dari constructor.
 - defineProperty(): menambah atau mengatur properti.
- ownKeys(): mendaftar semua properti milik objek, termasuk Symbol.
- isExtensible(): mengecek apakah objek masih bisa diberi properti baru.
Banyak method Reflect memberi hasil true atau false ketika berhasil atau gagal, bukan melempar error. Error tetap muncul jika targetnya bukan objek. Reflect.defineProperty() mengembalikan boolean, sedangkan Object.defineProperty() mengembalikan objeknya.

*Referensi 
cek, ambil, ubah, dan hapus properti
const orang = { nama: "Jan", umur: 40 };
console.log(Reflect.has(orang, "nama"));
console.log(Reflect.get(orang, "umur"));
Reflect.set(orang, "umur", 41);
console.log(orang.umur);
console.log(Reflect.deleteProperty(orang, "nama"));

Output:
true
40
41
true

*Attribute
- Objek utama: Reflect
- Parameter umum: target, property, value, receiver (opsional)
- Pasangan: Proxy
- Tingkat materi: lanjutan

*Example
Code snippet 1: Cek stok barang
const stok = { buku: 5 };
console.log(Reflect.has(stok, "buku"));
console.log(Reflect.has(stok, "pensil"));

Output:
true
false

2. Code snippet 2: Membaca nilai secara dinamis
const nilai = { matematika: 90, biologi: 85 };
const mapel = "biologi";
console.log(Reflect.get(nilai, mapel));

Output:
85

3. Code snippet 3: Objek yang dibekukan
const pengaturan = Object.freeze({ tema: "terang" });
console.log(Reflect.set(pengaturan, "tema", "gelap"));
console.log(pengaturan.tema);

Output:
false
terang

4. Code snippet 4: Validasi dengan proxy 
const akun = new Proxy({ saldo: 0 }, {
  set(obj, prop, value) {
    if (value < 0) return false;
    return Reflect.set(obj, prop, value);
  }
});
console.log(Reflect.set(akun, "saldo", -100));
console.log(Reflect.set(akun, "saldo", 5000));
console.log(akun.saldo);

Output:
false
true
5000

5. Code snippet 5: Menjumlahkan dengan apply 
const angka = [4, 9, 2];
console.log(Reflect.apply(Math.max, null, angka));

Output: 
9 

*Security and Privacy
Jika nama properti berasal dari masukan pengguna, batasi dengan daftar yang diizinkan agar properti sensitif tidak bisa dibaca atau diubah.

*Technical Summary
- Reflect bukan constructor, jadi tidak dipakai dengan new.
- Cocok dipakai di dalam trap milik Proxy.

*Spesifications
Bagian dari standar ECMAScript sejak ES2015.

*Compability
- Chrome, Edge: Didukung
- Firefox: Didukung
- Safari: Didukung
- Node.js: Didukung
- Internet Explorer: Tidak didukung

*Reference
W3Schools. (n.d.). *JavaScript Temporal reference*. Retrieved December 28, 2026, from https://www.w3schools.com/js/js_temporal_reference.asp
