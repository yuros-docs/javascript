| **date**       | 2026-12-29 07:17:00 +0700
|----------------|-----------------------------------------------------------------------|
| **title**      | JS Function apply                                                     |
| **group**	 | JS Advanced                                                           |
| **sorts**      | 246                                                                   |
| **terms**      | programming                                                           |
| **owner**      | Kayla Muthmainnah                                                     |
| **description**| Translate and dokumentation Regarding the Apply Function in JavaScript|

## General

Metode apply() memungkinkan Anda menulis metode yang dapat digunakan pada objek yang berbeda. Perbedaan utama antara call() dan apply():
- Metode call() menerima argumen secara terpisah (dipisahkan koma).
- Metode apply() menerima argumen dalam bentuk array.

## Attribute

| Metode	             | Format Argumen  | Fungsi                                                             |
|----------------------------|-----------------|--------------------------------------------------------------------| 
| call(thisArg, arg1, arg2)  | Terpisah	       | Untuk memanggil fungsi dengan nilai this tertentu                  |
| apply(thisArg, [argsArray])| Array           | Untuk memanggil fungsi dengan nilai this tertentu dan array argumen|

## Example

### code snipet 1

Penggunaan dasar apply() tanpa argumen tambahan:

const person = {
  fullName: function() {
    return this.firstName + " " + this.lastName;
  }
};
const person1 = { firstName: "Mary", lastName: "Doe" };
person.fullName.apply(person1); // "Mary Doe"

### code snipet 2

Penggunaan apply() dengan argumen dalam bentuk array:

const person = {
  fullName: function(city, country) {
    return this.firstName + " " + this.lastName + "," + city + "," + country;
  }
};
const person1 = { firstName: "John", lastName: "Doe" };
person.fullName.apply(person1, ["Oslo", "Norway"]);

### code snipet 3

Perbandingan dengan call():

person.fullName.call(person1, "Oslo", "Norway");

### code snipet 4

Menemukan nilai maksimum di dalam array menggunakan Math.max.apply():

Math.max.apply(null, [1, 2, 3]); // Mengembalikan 3

### code snipet 5

Alternatif modern di ES6 dengan spread operator (...):

Math.max(...[1, 2, 3]); // Mengembalikan 3

## Security and Privacy
JavaScript menjalankan apply() secara lokal di memori.

## Technical Summary
- Konteks this: Argumen pertama apply() selalu menjadi nilai this di dalam fungsi yang dipanggil.

## Spesifications
- Bahasa: JavaScript (Function.prototype.apply)

## Compability

| Teknologi / Browser |	Status Kompatibilitas  | Keterangan                  |
|---------------------|------------------------|-----------------------------|
| Semua browser	      | Kompatibel penuh       | Didukung sejak ECMAScript 3 |

# Reference
W3Schools. (2026). JavaScript Function apply() Method. W3Schools. https://www.w3schools.com/js/js_function_apply.asp