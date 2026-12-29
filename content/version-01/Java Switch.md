---
date: 2026-12-25T19:36:00+0700
title: Java Switch
group: Java
sorts: 15
terms: programing
owner: Aliffia Fitri Syaqillah
description: Penggunaan pernyataan switch, break, dan default pada Java
---

## General
Pernyataan switch digunakan untuk memilih satu dari beberapa blok kode yang akan dijalankan berdasarkan nilai suatu variabel. Switch dapat digunakan sebagai alternatif dari banyak pernyataan if...else, sehingga kode menjadi lebih sederhana dan mudah dibaca.
- Java Switch Statements: Switch bekerja dengan membandingkan nilai dari sebuah variabel dengan beberapa pilihan yang tersedia. Jika terdapat nilai yang sesuai, program akan menjalankan blok kode pada pilihan tersebut.

Sintaks:

```java
switch(expression) {
  case x:
    // code block
    break;
  case y:
    // code block
    break;
  default:
    // code block
}
```

- The break Keyword: Kata kunci break digunakan untuk menghentikan proses switch setelah menemukan pilihan yang sesuai. Dengan demikian, program tidak akan melanjutkan pemeriksaan atau menjalankan blok kode berikutnya dalam switch. Pada contoh-contoh sebelumnya, break digunakan setelah setiap pilihan case agar program langsung berhenti ketika menemukan nilai yang sesuai.
- The default Keyword: Kata kunci default digunakan untuk menjalankan perintah apabila nilai yang diperiksa tidak sesuai dengan pilihan case yang tersedia. Dengan demikian, program tetap dapat memberikan hasil meskipun tidak ada pilihan yang cocok.

## Attribute

Berikut penjelasan dari sintaks switch.

| Perintah | Penjelasan |
| --- | --- |
| `switch` | Pada sintaks tersebut, perintah switch digunakan untuk memulai pernyataan pemilihan. |
| `expression` | Perintah expression merupakan nilai atau variabel yang akan diperiksa. |
| `case` | Perintah case digunakan untuk menentukan pilihan nilai yang akan dibandingkan. |
| `break` | Perintah break digunakan untuk menghentikan proses switch setelah pilihan yang sesuai dijalankan. |
| `default` | Perintah default digunakan jika tidak ada nilai yang cocok dengan pilihan case. |

## Example

## code snipet 1
```java
public class Main {
  public static void main(String[] args) {
    int menu = 2;

    switch (menu) {
      case 1:
        System.out.println("Fried Rice");
        break;
      case 2:
        System.out.println("Chicken Soup");
        break;
      case 3:
        System.out.println("Fried Noodles");
        break;
      case 4:
        System.out.println("Chicken Satay");
        break;
      default:
        System.out.println("Menu Not Available");
    }
  }
}
```

Pada kode tersebut, public class Main digunakan untuk membuat kelas bernama Main, sedangkan public static void main(String[] args) merupakan fungsi utama yang pertama kali dijalankan ketika program dimulai. Selanjutnya, int menu = 2 digunakan untuk membuat variabel menu dengan nilai 2. Perintah switch (menu) digunakan untuk memeriksa nilai variabel dan mencocokkannya dengan pilihan case yang tersedia. Karena nilai menu adalah 2, program menjalankan case 2 dan menampilkan Chicken Soup melalui System.out.println(). Kemudian, break digunakan untuk menghentikan proses switch setelah pilihan yang sesuai dijalankan.

## code snipet 2
```java
public class Main {
  public static void main(String[] args) {
    int room = 3;

    switch (room) {
      case 1:
        System.out.println("Room A");
        break;
      case 2:
        System.out.println("Room B");
        break;
      case 3:
        System.out.println("Room C");
        break;
      case 4:
        System.out.println("Room D");
        break;
    }
  }
}
```

Pada kode tersebut, int room = 3 digunakan untuk membuat variabel room dengan nilai 3. Selanjutnya, switch (room) digunakan untuk memeriksa nilai variabel dan mencocokkannya dengan pilihan case yang tersedia. Karena nilainya 3, program menjalankan case 3 dan menampilkan Room C. Kemudian, break digunakan untuk menghentikan proses switch setelah pilihan yang sesuai dijalankan.

## code snipet 3
```java
public class Main {
  public static void main(String[] args) {
    int level = 2;

    switch (level) {
      case 1:
        System.out.println("Beginner");
        break;
      case 2:
        System.out.println("Intermediate");
        break;
      case 3:
        System.out.println("Advanced");
        break;
      case 4:
        System.out.println("Expert");
        break;
    }
  }
}
```

Pada kode tersebut, int level = 2 digunakan untuk membuat variabel level dengan nilai 2. Kemudian, switch (level) digunakan untuk memeriksa nilai variabel dan membandingkannya dengan pilihan case yang tersedia. Karena nilai level adalah 2, program menjalankan case 2 dan menampilkan Intermediate. Setelah itu, break menghentikan proses switch sehingga pilihan lainnya tidak dijalankan.

## code snipet 4
```java
public class Main {
  public static void main(String[] args) {
    int payment = 5;

    switch (payment) {
      case 1:
        System.out.println("Cash");
        break;
      case 2:
        System.out.println("Debit Card");
        break;
      case 3:
        System.out.println("Credit Card");
        break;
      default:
        System.out.println("Payment Method Not Available");
    }
  }
}
```

Pada kode tersebut, int payment = 5 digunakan untuk membuat variabel payment dengan nilai 5. Selanjutnya, switch (payment) memeriksa nilai variabel dan mencocokkannya dengan pilihan case yang tersedia. Karena nilai 5 tidak sesuai dengan case 1, 2, maupun 3, program menjalankan perintah default dan menampilkan Payment Method Not Available.

## code snipet 5
```java
public class Main {
  public static void main(String[] args) {
    int category = 5;

    switch (category) {
      case 1:
        System.out.println("Books");
        break;
      case 2:
        System.out.println("Magazines");
        break;
      case 3:
        System.out.println("Newspapers");
        break;
      default:
        System.out.println("Category Not Found");
    }
  }
}
```

Pada kode tersebut, int category = 5 digunakan untuk membuat variabel category dengan nilai 5. Selanjutnya, switch (category) digunakan untuk memeriksa nilai variabel dan mencocokkannya dengan pilihan case yang tersedia. Karena nilai 5 tidak sesuai dengan case 1, 2, maupun 3, program menjalankan default dan menampilkan Category Not Found. Dengan demikian, default berfungsi sebagai pilihan alternatif ketika tidak ditemukan nilai yang sesuai.

## Security and Privacy
Materi ini tidak memproses data pribadi. Namun, ada dua hal yang perlu diperhatikan saat menerapkan `switch`:
- Jika `break` terlupa, eksekusi berlanjut ke `case` berikutnya (*fall-through*). Pada logika seperti hak akses atau pembayaran, hal ini dapat menjalankan perintah yang tidak seharusnya.
- Gunakan `default` untuk menangani masukan yang tidak dikenal, terutama jika nilainya berasal dari pengguna. Untuk keputusan hak akses, `default` sebaiknya menolak akses.

## Technical Summary
Pernyataan `switch` memilih blok kode yang akan dijalankan berdasarkan nilai `expression`, yang dievaluasi satu kali. Kata kunci `break` mencegah eksekusi berlanjut ke `case` berikutnya (*fall-through*). Kata kunci `default` bersifat opsional dan digunakan untuk menangani nilai yang tidak cocok dengan `case` mana pun.

## Spesifications
Pernyataan `switch` terdiri dari `expression`, `case`, `break`, dan `default`. Nilai `expression` dibandingkan dengan setiap `case`, lalu blok kode yang sesuai dijalankan. Pada seluruh contoh, nilai yang diperiksa bertipe `int`.

## Compatibility
| Platform | Mendukung `switch` | Keterangan |
|---|---|---|
| Desktop | Ya | Aplikasi desktop berbasis Java |
| Server | Ya | Aplikasi server berbasis Java |
| Android | Ya | Aplikasi Android yang menggunakan Java |

## Reference
W3Schools. (n.d.). *Java switch*. Retrieved December 25, 2026, from https://www.w3schools.com/java/java_switch.asp
