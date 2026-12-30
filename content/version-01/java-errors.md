---
date: 2026-12-24T09:00:00+07:00.
title: "Java Errors"
group: "Java"
sorts: 47
terms: "Programing"
owner: Mutia Irzaini Rahma
description: "Pengenalan jenis-jenis error pada Java, contoh, dan cara memperbaikinya"
---
 
## General
 
Error adalah masalah yang membuat program Java gagal dikompilasi, berhenti saat berjalan, atau memberikan hasil yang salah. Programmer berpengalaman pun mengalaminya. Yang penting adalah mampu menemukan penyebabnya lalu memperbaikinya.
 
## Attribute
 
| Jenis error | Kapan muncul | Dampak | Cara menemukan |
|---|---|---|---|
| Compile-time error | Saat kompilasi | Program tidak bisa dijalankan | Pesan dari compiler (`javac`) |
| Runtime error | Saat program berjalan | Program dapat berhenti mendadak | Pesan exception dan stack trace |
| Logical error | Saat program berjalan | Program jalan, tetapi hasilnya salah | Pengujian dan debugging |
 
## Example
 
Lima contoh berikut mencakup ketiga jenis error. Setiap contoh berupa potongan kode yang diletakkan di dalam method `main`.
 
### code snipet 1
 
**Titik koma hilang** (compile-time)
 
```java
int umur = 20            // salah: tidak ada ;
System.out.println(umur);
```
 
Pesan: `error: ';' expected`
 
Perbaikan: `int umur = 20;`
 
### code snipet 2
 
**Variabel belum dideklarasikan** (compile-time)
 
```java
System.out.println(total);   // salah: total belum dibuat
```
 
Pesan: `error: cannot find symbol`
 
Perbaikan: tulis `int total = 100;` sebelum baris tersebut.
 
### code snipet 3
 
**Tipe data tidak cocok** (compile-time)
 
```java
int harga = "5000";      // salah: String dimasukkan ke int
```
 
Pesan: `error: incompatible types: String cannot be converted to int`
 
Perbaikan: `int harga = 5000;`
 
### code snipet 4
 
**Indeks array di luar batas** (runtime)
 
```java
int[] nilai = {80, 90, 75};
System.out.println(nilai[3]);   // indeks yang tersedia hanya 0 sampai 2
```
 
Pesan: `java.lang.ArrayIndexOutOfBoundsException: Index 3 out of bounds for length 3`
 
Perbaikan: `System.out.println(nilai[2]);`
 
### code snipet 5
 
**Rumus keliru** (logical)
 
```java
int a = 80;
int b = 90;
int rata = a + b / 2;        // hasil 125, seharusnya 85
System.out.println(rata);
```
 
Pesan: tidak ada, karena kode valid menurut Java.
 
Perbaikan: `int rata = (a + b) / 2;`
 
## Security and Privacy
 
- Jangan tampilkan stack trace kepada pengguna akhir karena dapat membocorkan struktur internal aplikasi.
- Jangan catat data sensitif, seperti kata sandi atau token, di dalam log error.
- Validasi input pengguna untuk mencegah runtime error yang dapat dipicu secara sengaja.
 
## Technical Summary
 
- Compile-time error harus diperbaiki sebelum program bisa dijalankan.
- Runtime error umumnya muncul sebagai exception yang dapat ditangani dengan `try-catch`. Bug pada kode sebaiknya tetap diperbaiki, bukan hanya ditangkap.
- Logical error tidak selalu menghasilkan pesan, sehingga perlu diuji dengan berbagai input.
- Kebiasaan baik: gunakan nama variabel yang jelas, baca pesan error beserta nomor barisnya, periksa titik koma dan kurung kurawal, serta periksa salah ketik.
 
## Spesifications
 
| Komponen | Keterangan |
|---|---|
| Bahasa | Java |
| Kebutuhan | Java Development Kit (JDK) |
| Kompilasi | `javac NamaFile.java` |
| Menjalankan | `java NamaFile` |
| Kelas induk error dan exception | `java.lang.Throwable` |
 
# Compability
 
Perbandingan konsep error Java dengan teknologi lain:
 
| Teknologi | Error saat kompilasi | Penanganan runtime error | Contoh pembagian bilangan bulat dengan nol |
|---|---|---|---|
| Java | Ya | `try-catch` | `ArithmeticException` |
| Kotlin (JVM) | Ya | `try-catch` | `ArithmeticException` |
| C# | Ya | `try-catch` | `DivideByZeroException` |
| Python | Hanya error sintaks sebelum eksekusi | `try-except` | `ZeroDivisionError` |
| JavaScript | Hanya error sintaks sebelum eksekusi | `try...catch` | Hasil `Infinity` untuk tipe `Number` |
 
## Reference
 
- Oracle. (n.d.). *Lesson: Exceptions*. The Java Tutorials. https://docs.oracle.com/javase/tutorial/essential/exceptions/
- Oracle. (n.d.). *Chapter 11. Exceptions*. The Java language specification, Java SE 21 edition. https://docs.oracle.com/javase/specs/jls/se21/html/jls-11.html
- W3Schools. (n.d.). *Java errors*. Retrieved December 28, 2026, from https://www.w3schools.com/java/java_errors.asp
 
