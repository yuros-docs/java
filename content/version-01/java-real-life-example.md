---
date: 2026-12-28T20:38:00+07:00
title: "Real-Life Example"
group: "Java"
sorts: 19
terms: "programing"
owner: Alisa Andini Berliana Fitri
description: "Practical uses of arrays in Java, such as finding averages and minimum or maximum values"
---

## General

Array dapat digunakan bersama perulangan untuk melakukan berbagai pengolahan data, seperti menghitung rata-rata, mencari nilai tertinggi dan terendah, melewati nilai tertentu, serta menampilkan elemen berdasarkan indeksnya.

**1. Menghitung Rata-Rata (Average)**

Program ini digunakan untuk menghitung rata-rata seluruh nilai usia yang tersimpan dalam array.

Contoh:

```java
// Array yang menyimpan berbagai usia
int ages[] = {20, 22, 18, 35, 48, 26, 87, 70};

float avg, sum = 0;

// Mengambil panjang array
int length = ages.length;

// Melakukan perulangan pada setiap elemen array
for (int age : ages) {
    sum += age;
}

// Menghitung rata-rata
avg = sum / length;

// Menampilkan hasil
System.out.println("The average age is: " + avg);
```

Output:

```plaintext
The average age is: 40.75
```

**Penjelasan:**

- `sum = 0`: Menyiapkan variabel untuk menampung hasil penjumlahan.
- `ages.length`: Mengambil jumlah seluruh elemen dalam array.
- `for (int age : ages)`: Mengambil setiap nilai usia secara bergantian.
- `sum += age`: Menambahkan setiap usia ke dalam variabel `sum`.
- `avg = sum / length`: Menghitung rata-rata dengan membagi total usia dengan jumlah elemen.

**2. Mencari Nilai Terendah (Lowest Value)**

Program ini digunakan untuk mencari usia paling rendah dari seluruh nilai yang tersimpan dalam array.

Contoh:

```java
// Array yang menyimpan berbagai usia
int ages[] = {20, 22, 18, 35, 48, 26, 87, 70};

// Mengambil panjang array
int length = ages.length;

// Menjadikan elemen pertama sebagai nilai terendah sementara
int lowestAge = ages[0];

// Melakukan perulangan pada setiap elemen array
for (int age : ages) {

    // Memeriksa apakah usia saat ini lebih kecil
    if (lowestAge > age) {
        lowestAge = age;
    }
}

// Menampilkan usia terendah
System.out.println("The lowest age in the array is: " + lowestAge);
```

Output:

```plaintext
The lowest age in the array is: 18
```

**Penjelasan:**

- `lowestAge = ages[0]`: Menjadikan elemen pertama sebagai nilai terendah sementara.
- `for (int age : ages)`: Memeriksa setiap nilai dalam array.
- `if (lowestAge > age)`: Membandingkan nilai saat ini dengan nilai terendah sementara.
- `lowestAge = age`: Jika ditemukan nilai yang lebih kecil, nilai terendah sementara diperbarui.

Proses tersebut terus berjalan sampai seluruh elemen diperiksa dan ditemukan nilai terendah.

**3. Menggunakan `continue` dan `break`**

Dalam perulangan, terdapat dua perintah yang dapat digunakan untuk mengatur jalannya proses, yaitu:

- `continue`: Melewati proses pada iterasi saat ini dan melanjutkan ke iterasi berikutnya.
- `break`: Menghentikan seluruh perulangan secara langsung.

Contoh:

```java
int[] numbers = {3, -1, 7, 0, 9};

for (int n : numbers) {

    if (n < 0) {
        continue; // Melewati angka negatif
    }

    if (n == 0) {
        break; // Menghentikan perulangan jika menemukan nol
    }

    System.out.println(n);
}
```

Output:

```plaintext
3
7
```

**4. Mencari Nilai Tertinggi dan Terendah (Max and Min)**

Program ini digunakan untuk mencari dua nilai sekaligus dalam sebuah array, yaitu nilai tertinggi (*maximum*) dan nilai terendah (*minimum*).

Contoh:

```java
int[] numbers = {45, 12, 98, 33, 27};

int max = numbers[0];
int min = numbers[0];

for (int n : numbers) {

    if (n > max) {
        max = n;
    }

    if (n < min) {
        min = n;
    }
}

System.out.println("Max: " + max);
System.out.println("Min: " + min);
```

Output:

```plaintext
Max: 98
Min: 12
```

**5. Menampilkan Nomor Kursi dan Nama Penumpang**

Program ini menggunakan perulangan `for` untuk menampilkan nomor kursi sekaligus nama orang yang menempatinya. Karena membutuhkan indeks dan nilai elemen, program menggunakan perulangan `for` biasa.

Contoh:

```java
String[] seats = {"Jenny", "Liam", "Angie", "Bo"};

for (int i = 0; i < seats.length; i++) {
    System.out.println("Seat number " + i + " is taken by " + seats[i]);
}
```

Output:

```plaintext
Seat number 0 is taken by Jenny
Seat number 1 is taken by Liam
Seat number 2 is taken by Angie
Seat number 3 is taken by Bo
```

**Penjelasan:**

- `int i = 0`: Perulangan dimulai dari indeks `0`.
- `i < seats.length`: Perulangan berjalan selama indeks masih berada dalam batas array.
- `i++`: Indeks bertambah satu setiap perulangan.
- `seats[i]`: Mengambil nama berdasarkan indeks yang sedang diperiksa.
- `"Seat number " + i`: Menampilkan nomor indeks kursi.

## Attribute

---

## Example

### code snipet 1

**Rata-rata nilai ujian.**

```java
int[] nilai = {80, 90, 70};
double total = 0;
for (int n : nilai) {
  total += n;
}
System.out.println(total / nilai.length); // 80.0
```

### code snipet 2

**Usia termuda.**

```java
int[] usia = {25, 17, 30};
int termuda = usia[0];
for (int u : usia) {
  if (u < termuda) {
    termuda = u;
  }
}
System.out.println(termuda); // 17
```

### code snipet 3

**Harga termahal.**

```java
int[] harga = {5000, 12000, 8000};
int termahal = harga[0];
for (int h : harga) {
  if (h > termahal) {
    termahal = h;
  }
}
System.out.println(termahal); // 12000
```

### code snipet 4

**Menghitung siswa yang lulus.** Batas lulus pada contoh ini adalah 70.

```java
int[] nilai = {80, 55, 90, 65};
int lulus = 0;
for (int n : nilai) {
  if (n >= 70) {
    lulus++;
  }
}
System.out.println(lulus); // 2
```

### code snipet 5

**Melewati dan menghentikan perulangan.** Angka negatif dilewati, dan perulangan berhenti saat menemukan nol.

```java
int[] angka = {4, -2, 6, 0, 8};
for (int n : angka) {
  if (n < 0) {
    continue;
  }
  if (n == 0) {
    break;
  }
  System.out.println(n);
}
// 4, 6
```

## Security and Privacy

---

## Technical Summary

Kombinasi array, perulangan, dan percabangan dapat dipakai untuk mengolah sekumpulan data.

## Spesifications

---

## Compability

| Teknologi | Kompatibilitas |
| --- | --- |
| - | Tidak dibahas dalam materi |

## Reference

W3Schools.Com . (2024). W3schools.Com. https://www.w3schools.com/java/java_arrays_reallife.asp
