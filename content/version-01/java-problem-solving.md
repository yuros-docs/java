---
date: 2026-12-28T09:00:00+07:00
title: "Java Problem Solving"
group: "Java"
sorts: 52 
terms: "programming"
owner: Susilawati
description: "Pembahasan mengenai java problem solving"
---

## General
### 1. Pengertian Problem Solving
`Problem Solving` adalah proses menyelesaikan masalah menggunakan program.
Dalam Java, kita dapat menggunakan variabel, operator, kondisi, perulangan, array, dan method untuk menyelesaikan masalah.
Ada empat langkah utama dalam menyelesaikan masalah:
1. Memahami masalah.
2. Merencanakan solusi.
3. Menulis kode.
4. Menguji kode.

### 2. Contoh Permasalahan
Contoh masalah yang digunakan adalah mengubah suhu Celsius menjadi Fahrenheit.
Rumus yang digunakan:
`fahrenheit = celsius * 9 / 5 + 32`
Misalnya, suhu 25 Celsius menghasilkan 77.0 Fahrenheit.

### 3. Langkah 1: Memahami Masalah
Sebelum membuat kode, kita perlu mengetahui input dan output yang diinginkan.
- **Input:** Suhu Celsius, misalnya 25.
- **Output:** Hasil konversi menjadi Fahrenheit.
Perhitungan:
25 × 9 = 225
225 ÷ 5 = 45
45 + 32 = 77
Jadi, 25 Celsius sama dengan 77 Fahrenheit.

### 4. Langkah 2: Merencanakan Solusi
Sebelum menulis kode Java, kita dapat membuat langkah-langkah sederhana yang disebut `pseudocode`.
**Contoh:**
```text
Baca suhu Celsius
Hitung Fahrenheit = Celsius * 9 / 5 + 32
Tampilkan hasil
```
`Pseudocode` digunakan untuk merencanakan program sebelum menulis kode sebenarnya.

### 5. Langkah 3: Menulis Kode
Setelah membuat rencana, langkah berikutnya adalah menulis kode Java.
**Contoh:**
```java
public class Main {
  public static void main(String[] args) {
    int celsius = 25;
    double fahrenheit = celsius * 9 / 5 + 32;
    System.out.println(celsius + " Celsius = " + fahrenheit + " Fahrenheit");
  }
}
```
**Hasil:**
```text
25 Celsius = 77.0 Fahrenheit
```
### 6. Langkah 4: Menguji Kode
Setelah kode dibuat, program perlu diuji menggunakan beberapa nilai berbeda.
Pengujian dilakukan untuk memastikan hasil program sudah benar.
Pada contoh sebelumnya, terdapat masalah ketika suhu yang digunakan adalah 37 Celsius karena pembagian bilangan bulat dapat menghilangkan angka desimal.
Untuk memperbaikinya, angka `9` diubah menjadi `9.0`.
**Contoh:**
```java
public class Main {
  static void convert(int celsius) {
    double fahrenheit = celsius * 9.0 / 5 + 32;
    System.out.println(celsius + " Celsius = " + fahrenheit + " Fahrenheit");
  }
  public static void main(String[] args) {
    convert(25);
    convert(0);
    convert(100);
    convert(-40);
    convert(37);
  }
}
```
**Hasil:**
```text
25 Celsius = 77.0 Fahrenheit
0 Celsius = 32.0 Fahrenheit
100 Celsius = 212.0 Fahrenheit
-40 Celsius = -40.0 Fahrenheit
37 Celsius = 98.6 Fahrenheit
```
Setelah diperbaiki, program dapat menghasilkan nilai yang benar untuk semua pengujian tersebut.

## Attribute
- Input dan output: data masuk dan hasil.
- *Pseudocode*: rencana dalam bahasa biasa.
- `int` dan `double`: tipe angka.
- Method: memudahkan pengujian berulang.
- 
## Example
### code snipet 1: Coungting books

```java
public class Main {
  public static void main(String[] args) {
    int buku = 10;
    System.out.println(buku);
  }
}
```
**Hasil:**
```text
10
```

**Penjelasan:**
Program digunakan untuk menampilkan jumlah buku.

### code snipet 2: Calculating total books

```java
public class Main {
  public static void main(String[] args) {
    int bukuA = 5;
    int bukuB = 3;
    System.out.println(bukuA + bukuB);
  }
}
```
**Hasil:**
```text
8
```

**Penjelasan:**
Program digunakan untuk menghitung total buku.

### code snipet 3: Calculating remaining books

```java
public class Main {
  public static void main(String[] args) {
    int buku = 10;
    int dipinjam = 4;
    System.out.println(buku - dipinjam);
  }
}
```
**Hasil:**
```text
6
```

**Penjelasan:**
Program digunakan untuk menghitung jumlah buku yang tersisa setelah dipinjam.

### code snipet 4: Checking book availability

```java
public class Main {
  public static void main(String[] args) {
    int buku = 5;
    if (buku > 0) {
      System.out.println("Buku tersedia");
    }
  }
}
```
**Hasil:**
```text
Buku tersedia
```

**Penjelasan:**
Program digunakan untuk memeriksa apakah buku masih tersedia.

### code snipet 5: Calculating average book loans

```java
public class Main {
  public static void main(String[] args) {
    int total = 20;
    int hari = 5;
    double rataRata = (double) total / hari;
    System.out.println(rataRata);
  }
}
```
**Hasil:**
```text
4.0
```

**Penjelasan:**
Program digunakan untuk menghitung rata-rata jumlah peminjaman buku per hari.

## Security and Privacy

Validasi input penting agar program tidak salah menghitung data perpustakaan.

## Technical Summary

Empat langkah: pahami, rencanakan, kodekan, dan uji. Gunakan tipe angka yang tepat.

## Spesifications

Methods: main() dan convert().
Formula: fahrenheit = celsius * 9.0 / 5 + 32
Testing: Pengujian menggunakan beberapa nilai suhu untuk memastikan hasil perhitungan benar.

## Compability

| Teknologi | Keterangan |
|---|---|
| JDK | Diperlukan untuk kompilasi dan menjalankan Java. |
| IDE | Dapat ditulis di VS Code atau IntelliJ IDEA. |
| Scanner | Dapat membaca input pengguna. |

## Reference
W3Schools. (n.d.). *Java Problem Solving*. Retrieved December 28, 2026 from https://www.w3schools.com/java/java_problem_solving.asp
