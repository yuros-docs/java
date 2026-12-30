---
date: 2026-12-28T20:38:00+07:00
title: "Loop Through an Array"
group: "Java"
sorts: 19
terms: "programing"
owner: Alisa Andini Berliana Fitri
description: "Iterating over array elements with for and for-each loops in Java"
---

## General

Perulangan (*looping*) pada array digunakan untuk mengakses dan memproses setiap elemen secara berurutan. Java menyediakan perulangan `for` dan `for-each` untuk melakukan hal tersebut.

**1. Menggunakan Perulangan `for`**

Perulangan `for` digunakan untuk mengakses setiap elemen array berdasarkan nomor indeksnya. Properti `length` digunakan untuk menentukan jumlah elemen yang akan diperiksa.

Contoh Array String:

```java
String[] cars = {"Volvo", "BMW", "Ford", "Mazda"};

for (int i = 0; i < cars.length; i++) {
    System.out.println(cars[i]);
}
```

Contoh Array Integer:

```java
int[] numbers = {10, 20, 30, 40};

for (int i = 0; i < numbers.length; i++) {
    System.out.println(numbers[i]);
}
```

Penjelasan:
- `int i = 0`: Perulangan dimulai dari indeks `0`.
- `i < cars.length`: Perulangan berjalan selama nilai `i` masih lebih kecil dari jumlah elemen array.
- `i++`: Nilai indeks bertambah satu setiap perulangan.
- `cars[i]`: Mengakses elemen berdasarkan indeks yang sedang diperiksa.

Nantinya setiap elemen array akan ditampilkan satu per satu sampai seluruh elemen selesai diakses.

**2. Menghitung Jumlah Elemen Array (Calculate the Sum of Elements)**

Perulangan dapat digunakan untuk menghitung jumlah seluruh nilai yang terdapat dalam array dengan menjumlahkan setiap elemen ke dalam sebuah variabel penampung.

Contoh:

```java
int[] numbers = {1, 5, 10, 25};

int sum = 0;

for (int i = 0; i < numbers.length; i++) {
    sum += numbers[i];
}

System.out.println("The sum is: " + sum);
```

Output:

```plaintext
The sum is: 41
```
Penjelasan:
- `int sum = 0`: Membuat variabel penampung dengan nilai awal `0`.
- `sum += numbers[i]`: Menambahkan setiap nilai elemen array ke dalam `sum`.
- Setelah seluruh elemen dijumlahkan, hasil akhirnya ditampilkan.

**3. Menggunakan Perulangan `for-each`**

`for-each` merupakan bentuk perulangan yang digunakan untuk mengakses setiap elemen array secara langsung tanpa perlu menggunakan nomor indeks.

**Sintaks:**
```java
for (type variable : arrayname) {
    // blok kode yang dijalankan
}
```

Tanda titik dua (`:`) dapat dibaca sebagai *di dalam*. Artinya, perulangan akan mengambil setiap elemen di dalam array dan menyimpannya sementara ke dalam variabel yang ditentukan.

Contoh:
```java
String[] cars = {"Volvo", "BMW", "Ford", "Mazda"};

for (String car : cars) {
    System.out.println(car);
}
```

Output:

```plaintext
Volvo
BMW
Ford
Mazda
```

Penjelasan:

- `String car`: Variabel untuk menampung setiap elemen bertipe String.
- `: cars`: Mengambil elemen dari array `cars` satu per satu.
- `System.out.println(car)`: Menampilkan nilai elemen yang sedang diambil.

**Kelebihan:** `for-each` lebih sederhana dan mudah dibaca karena tidak membutuhkan variabel penghitung seperti `i` maupun kondisi `i < cars.length`.

Namun, `for-each` hanya memberikan nilai elemennya secara langsung, bukan nomor indeksnya.

**4. Mengakses Indeks dan Nilai Array Sekaligus**

Jika ingin mengetahui posisi (indeks) sekaligus nilai setiap elemen, gunakan perulangan `for` biasa.

Contoh:

```java
String[] seats = {"John", "Jenny", "Liam", "Bo"};

for (int i = 0; i < seats.length; i++) {
    System.out.println("Seat " + (i + 1) + ": " + seats[i]);
}
```

Output:

```plaintext
Seat 1: John
Seat 2: Jenny
Seat 3: Liam
Seat 4: Bo
```

Penjelasan:

- `i` digunakan untuk mengetahui indeks setiap elemen.
- `i + 1` digunakan agar nomor kursi dimulai dari `1`, bukan `0`.
- `seats[i]` mengambil nama orang berdasarkan indeks tersebut.

kemudian nanti program dapat menampilkan nomor kursi sekaligus nama orang yang menempatinya.

**Catatan penting:**

- Gunakan `for-each` jika hanya ingin membaca atau menampilkan setiap elemen array.
- Gunakan `for` biasa jika membutuhkan indeks, ingin mengakses elemen berdasarkan posisi, atau mengubah nilai elemen secara langsung melalui indeks.

## Attribute
---

## Example

### code snipet 1

**Menampilkan teks dengan for.**

```java
String[] buah = {"Apel", "Pisang", "Ceri"};
for (int i = 0; i < buah.length; i++) {
  System.out.println(buah[i]);
}
// Apel, Pisang, Ceri (masing-masing satu baris)
```

### code snipet 2

**Menampilkan angka dengan for.**

```java
int[] angka = {5, 10, 15};
for (int i = 0; i < angka.length; i++) {
  System.out.println(angka[i]);
}
// 5, 10, 15
```

### code snipet 3

**Menghitung jumlah.**

```java
int[] angka = {2, 4, 6};
int total = 0;
for (int i = 0; i < angka.length; i++) {
  total += angka[i];
}
System.out.println(total); // 12
```

### code snipet 4

**Perulangan for-each.**

```java
String[] warna = {"Merah", "Hijau", "Biru"};
for (String w : warna) {
  System.out.println(w);
}
// Merah, Hijau, Biru
```

### code snipet 5

**Menampilkan nomor urut.**

```java
String[] siswa = {"Andi", "Budi"};
for (int i = 0; i < siswa.length; i++) {
  System.out.println((i + 1) + ". " + siswa[i]);
}
// 1. Andi
// 2. Budi
```

## Security and Privacy

---

## Technical Summary

Perulangan `for` memberikan akses ke indeks dan nilai, sedangkan `for-each` hanya memberikan nilai.

## Spesifications

---

## Compability

| Teknologi | Kompatibilitas |
| --- | --- |
| - | Tidak dibahas dalam materi |

## Reference

Java loop through an array. (t.t.). Www.W3schools.Com. Diakses pada 28 Desember 2026, dari https://www.w3schools.com/java/java_arrays_loop.asp
