---
date: 2026-12-24T09:00:00+07:00.
title: "Java Debugging"
group: "Java"
sorts: 48
terms: "Programing"
owner: Mutia Irzaini Rama
description: "Teknik dasar menemukan dan memperbaiki bug pada program Java"
---
 
## General
 
Debugging adalah proses menemukan penyebab kesalahan (bug) lalu memperbaikinya. Kegiatannya antara lain membaca pesan error, melacak nilai variabel langkah demi langkah, dan menguji bagian kecil kode secara terpisah. Kemampuan ini berkembang seiring latihan.
 
## Attribute
 
| Teknik | Kegunaan | Kapan dipakai |
|---|---|---|
| Print statement | Melihat nilai variabel dan alur program | Masalah sederhana |
| Stack trace | Mengetahui jenis exception dan baris penyebabnya | Program berhenti karena exception |
| Breakpoint | Menjeda program pada baris tertentu | Alur kode rumit |
| Step through | Menjalankan kode baris demi baris | Mencari titik awal nilai yang salah |
| Uji terpisah | Memeriksa satu method dengan input tertentu | Hasil perhitungan salah |
 
## Example
 
Potongan kode diletakkan di dalam method `main`, kecuali disebutkan lain.
 
### code snipet 1
 
**Melacak alur dengan print**
 
```java
int stok = 10;
int kotak = 0;
 
System.out.println("Sebelum membagi");
int isi = stok / kotak;              // ArithmeticException: / by zero
System.out.println("Setelah membagi"); // tidak pernah tampil
```
 
Analisis: hanya pesan pertama yang tampil, jadi masalah ada di antara kedua print.
 
### code snipet 2
 
**Memeriksa nilai variabel**
 
```java
int total = 7;
int jumlah = 2;
double rata = total / jumlah;
System.out.println("rata = " + rata);   // rata = 3.0
```
 
Analisis: pembagian dua `int` membuang angka desimal.
 
Perbaikan: `double rata = (double) total / jumlah;` (hasil 3.5)
 
### code snipet 3
 
**Membaca stack trace**
 
```java
String nama = null;
System.out.println(nama.length());
```
 
Pesan: `java.lang.NullPointerException`
 
Analisis: cari nomor baris pada stack trace, lalu periksa objek yang bernilai `null`.
 
Perbaikan: beri nilai pada `nama`, atau periksa `if (nama != null)` sebelum dipakai.
 
### code snipet 4
 
**Kesalahan off-by-one**
 
```java
int[] data = {1, 2, 3};
for (int i = 0; i <= data.length; i++) {   // salah: <=
  System.out.println(data[i]);
}
```
 
Pesan: `ArrayIndexOutOfBoundsException: Index 3 out of bounds for length 3`
 
Perbaikan: gunakan `i < data.length`.
 
### code snipet 5
 
**Menguji method secara terpisah**
 
```java
public class Uji {
  static int luas(int p, int l) {
    return p + l;   // salah: seharusnya p * l
  }
 
  public static void main(String[] args) {
    assert luas(3, 4) == 12 : "hasil: " + luas(3, 4);
  }
}
```
 
Jalankan: `javac Uji.java` lalu `java -ea Uji`
 
Pesan: `java.lang.AssertionError: hasil: 7`
 
Perbaikan: `return p * l;`
 
## Security and Privacy
 
- Jangan mencetak kata sandi, token, atau data pribadi saat debugging.
- Hapus print debugging sebelum rilis, atau ganti dengan logging yang levelnya dapat diatur.
- Jangan membuka port remote debugging (JDWP) ke jaringan publik karena dapat dipakai untuk mengambil alih aplikasi.
 
## Technical Summary
 
- Baca seluruh pesan error terlebih dahulu.
- Pastikan variabel sudah diberi nilai sebelum dipakai.
- Waspadai off-by-one pada loop dan array.
- Nonaktifkan sebagian kode dengan komentar untuk mempersempit lokasi bug.
- Debugger pada IDE memungkinkan pemeriksaan nilai variabel secara langsung tanpa menambah print.
 
## Spesifications
 
| Komponen | Keterangan |
|---|---|
| Bahasa | Java |
| Kebutuhan | Java Development Kit (JDK) |
| Debugger bawaan | `jdb` (command line) |
| Protokol debugging | Java Debug Wire Protocol (JDWP) |
| Mengaktifkan assertion | opsi `-ea` |
 
## Compability
 
| Alat | Breakpoint | Step through | Antarmuka |
|---|---|---|---|
| IntelliJ IDEA | Ya | Ya | Grafis |
| Eclipse | Ya | Ya | Grafis |
| NetBeans | Ya | Ya | Grafis |
| Visual Studio Code (dengan ekstensi Java) | Ya | Ya | Grafis |
| jdb | Ya | Ya | Command line |
 
## Reference
 
- JetBrains. (n.d.). *Debug code*. IntelliJ IDEA documentation. https://www.jetbrains.com/help/idea/debugging-code.html
- Oracle. (n.d.). *The jdb command*. Java SE 21 tool specifications. https://docs.oracle.com/en/java/javase/21/docs/specs/man/jdb.html
- W3Schools. (n.d.). *Java debugging*. Retrieved December 28, 2026, from https://www.w3schools.com/java/java_debugging.asp
 
