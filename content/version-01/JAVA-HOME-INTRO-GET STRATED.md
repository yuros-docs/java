
|date: |2026-12-24T09:00:00+07:00|
|---------|---------|
|title: |"Java HOME, Java INTRO, dan Java GET STARTED"|
|group:| "Java Programming"|
|sorts:| 1|
|terms:| "programing"|
|owner:| Ideta Aicida Nurhaliza|
|description:|Dokumentasi mengenai pengenalan bahasa pemrograman Java, sejarah dan fungsi Java, serta langkah awal memulai pemrograman Java, dilengkapi dengan penjelasan atribut dan contoh kode.|

## JAVA HOME
Java merupakan salah satu bahasa pemrograman yang paling banyak digunakan di dunia. Java dapat dijalankan pada berbagai platform, seperti Windows, Mac, dan Linux.Java menyediakan editor online yang memungkinkan pengguna menulis kode dan melihat hasilnya secara langsung tanpa harus memasang aplikasi tambahan.

Materi Java mencakup dasar-dasar pemrograman, seperti sintaks, variabel, tipe data, operator, percabangan, perulangan, metode, array, dan konsep pemrograman berorientasi objek.

### 5 Contoh:
1. Menampilkan tulisan Hello World.

public class Main {

  public static void main(String[] args) {
  
    System.out.println("Hello World");
    
  }
  
}

2. Menampilkan nama menggunakan perintah println

public class Main {

  public static void main(String[] args) {
  
    System.out.println("Nama saya Aicida");
    
  }
  
}

3. Menghitung dan menampilkan hasil penjumlahan

public class Main {

  public static void main(String[] args) {
  
    System.out.println(10 + 5);
    
  }
  
}

4. Menampilkan dua informasi secara berurutan

public class Main {

  public static void main(String[] args) {
  
    System.out.println("Universitas Islam Negeri Jakarta");
    
    System.out.println("Fakultas Adab dan Humaniora");
    
  }
  
}

5. Mengurangi dua angka menggunakan Java

public class Main {

  public static void main(String[] args) {
  
    int angka1 = 20;
    
    int angka2 = 8;
    
    System.out.println(angka1 - angka2);
    
  }
  
}

## JAVA INTRO
Java adalah bahasa pemrograman yang populer dan kuat, dibuat pada tahun 1995.Perangkat ini dimiliki oleh Oracle, dan lebih dari 3 miliar perangkat menjalankan Java.

Digunakan untuk:
- Aplikasi mobile (terutama aplikasi Android)
- Aplikasi desktop
- Aplikasi web
- Server web dan server aplikasi
- Permainan
- Koneksi basis data
- Dan masih banyak lagi!

### Alasan menggunakan Java
- Java dapat digunakan di berbagai platform (Windows, Mac, Linux, Raspberry Pi, dll.)
- Ini adalah salah satu bahasa pemrograman paling populer di dunia
- Permintaan di pasar kerja saat ini sangat tinggi
- Mudah dipelajari dan mudah digunakan
- Aplikasi ini open-source dan gratis
- Perangkat ini aman, cepat, dan kuat
- Komunitas ini sangat mendukung (puluhan juta pengembang)
- Java adalah bahasa berorientasi objek yang memberikan struktur jelas pada program dan memungkinkan penggunaan ulang kode, sehingga menurunkan biaya pengembangan
- Karena Java mirip dengan C++ dan C#, ini memudahkan programmer untuk beralih ke Java atau sebaliknya

### 5 Contoh:
1.Menyimpan dan menampilkan nama menggunakan String

public class Main {

  public static void main(String[] args) {
  
    String nama = "Aicida";
    
    System.out.println(nama);
    
  }
  
}

2.Menyimpan dan menampilkan bilangan bulat

public class Main {

  public static void main(String[] args) {
  
    int umur = 20;
    
    System.out.println(umur);
    
  }
  
}

3. Menghitung perkalian dua bilangan

public class Main {

  public static void main(String[] args) {
  
    int hasil = 5 * 4;
    
    System.out.println(hasil);
    
  }
  
}

4. Menggabungkan teks dengan isi variabel

public class Main {

  public static void main(String[] args) {
  
    String nama = "Aicida";
    
    System.out.println("Halo, " + nama);
    
  }
  
}

5.Menyimpan nilai benar atau salah menggunakan Boolean 

public class Main {

  public static void main(String[] args) {
  
    boolean mahasiswaAktif = true;
    
    System.out.println(mahasiswaAktif);
    
  }
  
}

## JAVA GET STARTED
Untuk memulai pemrograman Java, pengguna dapat menggunakan editor Java online dari W3Schools tanpa melakukan instalasi.Namun, jika ingin menjalankan Java pada komputer sendiri, pengguna perlu menginstal Java Development Kit (JDK).Sebelum melakukan instalasi, pengguna dapat memeriksa apakah Java sudah tersedia melalui Command Prompt dengan mengetikkan perintah java -version.

Setelah Java terinstal, pengguna dapat membuat program pertama menggunakan file bernama Main.java. Program kemudian dapat dikompilasi dan dijalankan melalui terminal.

### 5 Contoh;
1. Program dasar untuk memulai penggunaan Java

public class Main {

  public static void main(String[] args) {
  
    System.out.println("Hello World");
    
  }
  
}

2. Memeriksa versi Java yang terinstal pada komputer

java -version

3. Memeriksa versi Java Compiler

javac -version

4. Mengubah kode Main.java menjadi file bytecode Main.class

javac Main.java

5. Menjalankan program Java yang sudah dikompilasi

java Main

