---
date: 2026-12-24T09:00:00+07:00
title: "Java GET STARTED"
group: "Java Programming"
sorts: 3
terms: "programming"
owner: Ideta Aicida Nurhaliza
description: "Panduan langkah awal memulai pemrograman Java, mulai dari pengecekan instalasi JDK, kompilasi, hingga menjalankan program di terminal."
---

## General
Untuk memulai pemrograman Java, pengguna dapat menggunakan editor Java online dari W3Schools tanpa melakukan instalasi. Namun, jika ingin menjalankan Java secara lokal pada komputer sendiri, pengguna perlu menginstal Java Development Kit (JDK).

Sebelum melakukan instalasi, pengguna dapat memeriksa apakah Java sudah tersedia melalui Command Prompt atau terminal dengan mengetikkan perintah `java -version`. Setelah Java terinstal, pengguna dapat membuat program pertama menggunakan file bernama `Main.java`, lalu mengompilasi dan menjalankannya melalui terminal.

## Attribute
- **JDK (Java Development Kit):** Paket pengembangan utama yang dibutuhkan untuk membuat dan menjalankan aplikasi Java secara lokal.
- **javac:** Perintah *Java Compiler* untuk mengubah kode sumber `.java` menjadi *bytecode* `.class`.
- **java:** Perintah untuk menjalankan *bytecode* Java di dalam JVM.
- **Aturan Penamaan File:** Nama file harus sama persis dengan nama *public class* di dalamnya (misalnya `public class Main` disimpan sebagai `Main.java`).

## Example

### code snippet 1
Program dasar untuk memulai penggunaan Java (`Main.java`).
```
public class Main {
  public static void main(String[] args) {
    System.out.println("Hello World");
  }
}
```

### code snippet 2
Memeriksa versi Java yang terinstal pada komputer.

```java -version ```

### code snippet 3
Memeriksa versi Java Compiler.

```javac -version```

### code snippet 4
Mengubah kode ```Main.java``` menjadi file bytecode ```Main.class```.

```javac Main.java```

### code snippet 5
Menjalankan program Java yang sudah dikompilasi.

```java Main```

## Security and Privacy
- Selalu unduh installer JDK hanya dari situs resmi (seperti Oracle atau distribusi OpenJDK tepercaya) untuk menghindari risiko malware atau berkas yang telah dimodifikasi.
- Perbarui versi JDK secara berkala agar sistem mendapatkan patch keamanan terbaru.

## Technical Summary
Proses menjalankan Java secara lokal terdiri dari dua tahap utama di terminal:
1. Kompilasi: Perintah ``` javac Main.java``` memeriksa sintaks dan menghasilkan file bytecode bernama ```Main.class```.
2. Eksekusi: Perintah ```java Main``` (tanpa ekstensi .```class```) memanggil JVM untuk membaca dan menjalankan instruksi dalam ```Main.class```.
  
## Spesifications
- Perangkat Lunak Wajib (Lokal): Java Development Kit (JDK)
- Alat Alternatif (Online): W3Schools Java Online Compiler
- Antarmuka Eksekusi: Command Prompt (Windows) atau Terminal (macOS/Linux)
- Nama File Contoh: Main.java
- Output Kompilasi: Main.class

## Compability
|Alat / Lingkungan|Status Kompatibilitas|Keterangan|
|---------|---------|---------|
|Windows Command Prompt / PowerShell |Didukung|Menjalankan perintah java dan javac setelah PATH dikonfigurasi|
|macOS Terminal|Didukung|Mendukung instalasi JDK dan kompilasi CLI|
|Linux Terminal (Bash/Zsh)|Didukung|Mendukung instalasi OpenJDK melalui package manager|
|W3Schools Online Editor|Didukung|Alternatif tanpa perlu instalasi JDK lokal|

## Reference
- Oracle. (2024). JDK Installation Guide. Oracle Documentation. https://docs.oracle.com/en/java/javase/
- W3Schools. (2024). Java Getting Started. Refsnes Data. https://www.w3schools.com/java/java_getstarted.asp
