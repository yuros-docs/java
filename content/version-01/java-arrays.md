---
date: 2026-12-28T20:38:00+07:00
title: "Java Arrays"
group: "Java"
sorts: 19
terms: "programing"
owner: Alisa Andini Berliana Fitri
description: "Declaring, accessing and changing arrays in Java"
---

## General

Array adalah struktur data yang digunakan untuk menyimpan beberapa nilai dalam satu variabel, sehingga tidak perlu mendeklarasikan variabel terpisah untuk setiap nilai.

**1. Mendeklarasikan Array (Array Declaration)**

Untuk mendeklarasikan array di Java, tentukan tipe data yang akan disimpan, kemudian tambahkan tanda kurung siku `[]` setelah tipe data.

Contoh:

```java
String[] cars;
```

Penjelasan: Kode tersebut mendeklarasikan variabel `cars` yang nantinya dapat menyimpan beberapa nilai bertipe `String`.

Untuk langsung mengisi array dengan beberapa nilai, gunakan tanda kurung kurawal `{}` dan pisahkan setiap nilai menggunakan koma.

Contoh Array String:

```java
String[] cars = {"Volvo", "BMW", "Ford", "Mazda"};
```

Contoh Array Integer:

```java
int[] myNum = {10, 20, 30, 40};
```

**2. Mengakses Elemen Array (Access the Elements of an Array)**

Untuk mengakses elemen dalam array, gunakan nomor indeks (`index`) dari elemen yang ingin diambil.

Contoh:

```java
String[] cars = {"Volvo", "BMW", "Ford", "Mazda"};

System.out.println(cars[0]);
```

Output:

```plaintext
Volvo
```

Penjelasan: `cars[0]` digunakan untuk mengambil elemen pada indeks `0`, yaitu `Volvo`.

Catatan: Indeks array selalu dimulai dari `0`, bukan `1`.

| Indeks | Elemen |
| ------ | ------ |
| 0      | Volvo  |
| 1      | BMW    |
| 2      | Ford   |
| 3      | Mazda  |

**3. Mengubah Elemen Array (Change an Array Element)**

Untuk mengubah nilai elemen tertentu, gunakan indeks elemen tersebut dan berikan nilai baru.

Contoh:

```java
String[] cars = {"Volvo", "BMW", "Ford", "Mazda"};

cars[0] = "Opel";

System.out.println(cars[0]);
```

Output:

```plaintext
Opel
```

penjelasan: Nilai `Volvo` pada indeks `0` diganti menjadi `Opel`. Dengan demikian, ketika `cars[0]` dipanggil, hasilnya adalah `Opel`, bukan `Volvo`.

**4. Mengetahui Panjang Array (Array Length)**

Untuk mengetahui jumlah elemen yang terdapat dalam array, gunakan properti `length`.

Contoh:

```java
String[] cars = {"Volvo", "BMW", "Ford", "Mazda"};

System.out.println(cars.length);
```

Output:

```plaintext
4
```

Penjelasan: Properti `length` menghasilkan jumlah keseluruhan elemen dalam array. Karena `cars` memiliki empat elemen, hasilnya adalah `4`.

**5. Membuat Array Menggunakan Keyword `new`**

Selain menggunakan tanda kurung kurawal `{}`, array juga dapat dibuat menggunakan keyword `new` dengan menentukan ukuran atau jumlah slot yang tersedia.

Cara ini menghasilkan array dengan jumlah elemen tetap, tetapi nilai setiap elemennya dapat diisi kemudian.

Contoh

```java
String[] cars = new String[4];

cars[0] = "Volvo";
cars[1] = "BMW";
cars[2] = "Ford";
cars[3] = "Mazda";

System.out.println(cars[0]);
```

Output:

```plaintext
Volvo
```

Penjelasan:

- `new String[4]` membuat array bertipe `String` dengan kapasitas empat elemen.
- Setiap elemen kemudian diisi menggunakan indeksnya masing-masing.
- `cars[0]` mengambil nilai pertama, yaitu `Volvo`.

**6. Perbedaan Penggunaan `new` dan Shortcut Syntax**

Java menyediakan dua cara untuk membuat array sekaligus mengisi nilainya.

**a. Menggunakan `new`:**

```java
String[] cars = new String[] {"Volvo", "BMW", "Ford", "Mazda"};
```

**b. Menggunakan Shortcut Syntax:**

```java
String[] cars = {"Volvo", "BMW", "Ford", "Mazda"};
```

Keduanya menghasilkan array yang sama. Perbedaannya terletak pada penulisan sintaksnya.

**Catatan penting:** Java tidak mengizinkan penulisan ukuran array sekaligus daftar nilainya dalam bentuk berikut:

```java
String[] cars = new String[4] {"Volvo", "BMW", "Ford", "Mazda"};
```

Jika menggunakan `new`, pilih salah satu dari dua bentuk berikut:

- `new String[4]` untuk membuat array dengan empat slot kosong yang nilainya akan diisi kemudian.
- `new String[] {"Volvo", "BMW", "Ford", "Mazda"}` untuk membuat array sekaligus mengisi nilainya.

**Tips:** Gunakan *shortcut syntax* jika nilai elemen sudah diketahui sejak awal. Sebaliknya, gunakan `new` beserta ukuran array jika ingin menentukan jumlah slot terlebih dahulu dan mengisi nilainya kemudian.

## Attribute
---

## Example

### code snipet 1

**Membuat dan mengakses array.**

```java
String[] buah = {"Apel", "Pisang", "Ceri"};
System.out.println(buah[0]); // Apel
```

### code snipet 2

**Mengambil elemen terakhir.**

```java
int[] angka = {10, 20, 30, 40};
System.out.println(angka[angka.length - 1]); // 40
```

### code snipet 3

**Mengubah elemen.**

```java
String[] buah = {"Apel", "Pisang", "Ceri"};
buah[1] = "Mangga";
System.out.println(buah[1]); // Mangga
```

### code snipet 4

**Panjang array.**

```java
String[] hewan = {"Kucing", "Ayam"};
System.out.println(hewan.length); // 2
```

### code snipet 5

**Membuat array dengan new.**

```java
String[] warna = new String[2];
warna[0] = "Merah";
warna[1] = "Biru";
System.out.println(warna[1]); // Biru
```

## Security and Privacy

---

## Technical Summary

---

## Spesifications

---

## Compability

| Teknologi | Kompatibilitas |
| --- | --- |
| - | Tidak dibahas dalam materi |

## Reference

W3Schools. (2019). Array Java . W3schools.Com. https://www.w3schools.com/java/java_arrays.asp
