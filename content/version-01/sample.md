## 3.1. JAVA HOME

**Sumber:** [https://www.w3schools.com/java/default.asp](https://www.w3schools.com/java/default.asp)

Java adalah bahasa pemrograman yang banyak digunakan, gratis, dan berjalan pada berbagai platform. Tutorial W3Schools membahas sintaks, variabel, kondisi, perulangan, array, OOP, exception, file, dan collections.


### Contoh 1 — Hello World

```java
public class Main {
  public static void main(String[] args) {
    System.out.println("Hello World");
  }
```

> Penjelasan: Program Java dimulai dari method main.


### Contoh 2 — Mencetak beberapa baris

```java
public class Main {
  public static void main(String[] args) {
    System.out.println("Baris 1");
    System.out.println("Baris 2");
  }
```

> Penjelasan: println mencetak teks dan pindah baris.


### Contoh 3 — Variabel

```java
public class Main {
  public static void main(String[] args) {
    String nama = "Alya";
    int umur = 17;
    System.out.println(nama + " " + umur);
  }
```

> Penjelasan: String menyimpan teks dan int menyimpan bilangan bulat.


### Contoh 4 — Perulangan

```java
public class Main {
  public static void main(String[] args) {
    for (int i=1; i<=3; i++) System.out.println(i);
  }
```

> Penjelasan: for mengulang perintah tiga kali.


### Contoh 5 — Class objek

```java
class Buku { String judul = "Java"; }
public class Main {
  public static void main(String[] args) {
    Buku b = new Buku();
    System.out.println(b.judul);
  }
```

> Penjelasan: Objek dibuat dari class menggunakan new.


## 3.2. JAVA INTRO

**Sumber:** [https://www.w3schools.com/java/java_intro.asp](https://www.w3schools.com/java/java_intro.asp)

Java dibuat pada 1995, dimiliki Oracle, dan digunakan pada aplikasi mobile, desktop, web, server, game, serta koneksi database. Java bersifat object-oriented, secure, cepat, dan portable.


### Contoh 1 — Sapaan pengguna

```java
public class Main {
  public static void main(String[] args) {
    String name = "John";
    System.out.println("Hello " + name);
  }
```

> Penjelasan: Contoh menggabungkan teks dengan variabel.


### Contoh 2 — Konstanta final

```java
public class Main {
  public static void main(String[] args) {
    final double PI = 3.14159;
    System.out.println(PI);
  }
```

> Penjelasan: final membuat nilai tidak dapat diubah.


### Contoh 3 — Perbandingan

```java
public class Main {
  public static void main(String[] args) {
    int nilai = 80;
    System.out.println(nilai >= 75);
  }
```

> Penjelasan: Operator >= menghasilkan nilai boolean.


### Contoh 4 — Method

```java
public class Main {
  static int tambah(int a, int b) { return a+b; }
  public static void main(String[] args) { System.out.println(tambah(2,3)); }
}
```

> Penjelasan: Method mengelompokkan logika yang dapat digunakan ulang.


### Contoh 5 — Array

```java
public class Main {
  public static void main(String[] args) {
    String[] kota = {"Jakarta", "Bandung"};
    System.out.println(kota[1]);
  }
```

> Penjelasan: Array menyimpan beberapa nilai bertipe sama.


## 3.3. JAVA GET STARTED

**Sumber:** [https://www.w3schools.com/java/java_getstarted.asp](https://www.w3schools.com/java/java_getstarted.asp)

Java dapat dicoba melalui online editor. Untuk komputer lokal, instal JDK, periksa versi Java, simpan kode dalam Main.java, kompilasi dengan javac, dan jalankan dengan java.

```powershell
winget install EclipseAdoptium.Temurin.21.JDK
java -version
javac -version
```

Unduh JDK dari situs penyedia resmi atau gunakan Windows Package Manager (winget), lalu buka terminal baru agar PATH terbaca.


### Instalasi Windows — JDK


### Contoh 1 — Mengecek Java

```java
java -version
```

> Penjelasan: Menampilkan versi Java yang terpasang.


### Contoh 2 — File Main.java

```java
public class Main {
  public static void main(String[] args) {
    System.out.println("Hello World");
  }
```

> Penjelasan: Nama class public harus sama dengan nama file.


### Contoh 3 — Kompilasi

```java
javac Main.java
```

> Penjelasan: Compiler javac mengubah source menjadi bytecode Main.class.


### Contoh 4 — Menjalankan program

```java
java Main
```

> Penjelasan: JVM menjalankan class Main tanpa menulis ekstensi .class.


### Contoh 5 — Membuat folder project

```java
mkdir JavaBelajar
cd JavaBelajar
notepad Main.java
```

> Penjelasan: Folder terpisah membantu mengelola file latihan Java.



