---
date: 2026-12-24T09:00:00+07:00
title: "Java HOME"
group: "Java Programming"
sorts: 1
terms: "programming"
owner: Ideta Aicida Nurhaliza
description: "Dokumentasi pengenalan dasar bahasa pemrograman Java, cakupan materi, serta contoh program sederhana."
---

## General
Java merupakan salah satu bahasa pemrograman yang paling banyak digunakan di dunia. Java dapat dijalankan pada berbagai platform, seperti Windows, Mac, dan Linux. Java juga menyediakan editor online yang memungkinkan pengguna menulis kode dan melihat hasilnya secara langsung tanpa harus memasang aplikasi tambahan.

Materi Java mencakup dasar-dasar pemrograman, seperti sintaks, variabel, tipe data, operator, percabangan, perulangan, metode, array, dan konsep pemrograman berorientasi objek (OOP).

## Attribute
- **Platform Independent:** Kode dapat ditulis sekali dan dijalankan di berbagai sistem operasi (*Write Once, Run Anywhere*).
- **Object-Oriented:** Menggunakan konsep kelas dan objek untuk membangun struktur program yang rapi.
- **High-Level Language:** Sintaks dirancang agar mudah dibaca dan dipahami manusia.
- **Online Editor Support:** Dapat dipraktikkan langsung melalui browser tanpa instalasi awal.

## Example

### code snippet 1
Menampilkan tulisan Hello World.
```
public class Main {
  public static void main(String[] args) {
    System.out.println("Hello World");
  }
} 
```

### code snippet 2
Menampilkan nama menggunakan perintah println.

```
public class Main {
  public static void main(String[] args) {
    System.out.println("Nama saya Aicida");
  }
}
```

### code snippet 3
Menghitung dan menampilkan hasil penjumlahan.
```
public class Main {
  public static void main(String[] args) {
    System.out.println(10 + 5);
  }
}
```

### code snippet 4
Menampilkan dua informasi secara berurutan.
```
public class Main {
  public static void main(String[] args) {
    System.out.println("Universitas Islam Negeri Jakarta");
    System.out.println("Fakultas Adab dan Humaniora");
  }
}
```

### code snippet 5
Mengurangi dua angka menggunakan Java.
```
public class Main {
  public static void main(String[] args) {
    int angka1 = 20;
    int angka2 = 8;
    System.out.println(angka1 - angka2);
  }
}
```

## Security and Privacy
- Saat menggunakan editor Java online, hindari memasukkan data sensitif atau kredensial pribadi (seperti kata sandi atau kunci API) ke dalam kode karena eksekusi berlangsung di server pihak ketiga.

- Java secara bawaan memiliki mekanisme sandboxing dan pengelolaan memori otomatis yang membantu mengurangi risiko kerentanan memori seperti buffer overflow.

- ## Technical Summary
Java menggunakan pendekatan hibrida antara kompilasi dan interpretasi. Kode sumber berekstensi .java dikompilasi menjadi bytecode (.class), yang kemudian dieksekusi oleh Java Virtual Machine (JVM). Untuk pembelajaran awal, editor online langsung menangani proses kompilasi dan eksekusi di belakang layar.

## Spesifications
- Paradigma: Berorientasi Objek (Object-Oriented Programming)
- Ekstensi File Sumber: .java
- Ekstensi File Bytecode: .class
- Eksekusi Dasar: Memerlukan metode utama public static void main(String[] args)
- Output Standar: System.out.println()

## Compability
| Platfrom/Lingkungan | Status Kompatibilitas |Keterangan |
|----------|----------|--------|
|Windows|	Didukung|	Berjalan melalui JVM untuk Windows|
|macOS	|Didukung|	Berjalan melalui JVM untuk macOS|
|Linux|	Didukung|	Berjalan melalui JVM untuk Linux|
|Web Browser (Editor Online)|Didukung |Tidak memerlukan instalasi lokal|

## Reference
- Oracle. (2024). The Java Tutorials. Oracle Documentation. https://docs.oracle.com/javase/tutorial/
- W3Schools. (2024). Java Tutorial. Refsnes Data. https://www.w3schools.com/java/
