---
date: 2026-12-28T09:00:00+07:00
title: Java data types
group: Java
sorts: 7
terms: Programming
owner: Fiona Ardelia Syafa
description: Penjelasan mengenai jenis-jenis tipe data dalam bahasa pemrograman java
---

## General

Tipe data adalah jenis data yang digunakan untuk menentukan nilai yang dapat disimpan didalam sebuah variabel. Dalam bahasa pemrograman Java, setiap variabel harus memiliki tipe data tertentu.

**Tipe Data Java Terbagi Jadi 2 Kelompok**

1. **Primitive Data Types:** merupakan tipe data dasar yang udah tersedia dalam java.

   Terdapat delapan tipe data primitif:

   - `byte`
   - `short`
   - `int`
   - `long`
   - `float`
   - `double`
   - `boolean`
   - `char`

2. **Non Primitive Data Types:** merupakan tipe data yang berhubungan dengan objek.

   Contohnya:

   - String
   - Array
   - Classes

## Attribute

- **byte:** nyimpen bilangan bulat berukuran kecil
- **short:** nyimpen bilangan bulat
- **int:** nyimpen bilangan bulat yang umum digunakan
- **long:** nyimpen bilangan bulat berukuran besar
- **float:** nyimpen angka desimal
- **double:** nyimpen angka desimal dengan ketelitian lebih tinggi
- **boolean:** nyimpen nilai true atau false
- **char:** nyimpen satu karakter
- **string:** nyimpen kumpulan karakter

## Example

### Code Snipet 1

**Menunjukkan penggunaan beberapa tipe data java, kaya int, float, char, boolean, dan string.**

```java
public class Main {
    public static void main(String[] args) {
        int myNum = 5;
        float myFloatNum = 5.99f;
        char myLetter = 'D';
        boolean myBool = true;
        String myText = "Hello";

        System.out.println(myNum);
        System.out.println(myFloatNum);
        System.out.println(myLetter);
        System.out.println(myBool);
        System.out.println(myText);
    }
}
```

### Code Snipet 2

**Program menggunakan byte, short, dan int buat nyimpen bilangan bulat.**

```java
public class Main {
    public static void main(String[] args) {
        byte umur = 20;
        short jumlah = 1500;
        int tahun = 2026;

        System.out.println(umur);
        System.out.println(jumlah);
        System.out.println(tahun);
    }
}
```

### Code Snipet 3

**Tipe data long buat nyimpen bilangan bulat yang nilainya besar.**

```java
public class Main {
    public static void main(String[] args) {
        long populasi = 8000000000L;

        System.out.println(populasi);
    }
}
```

### Code Snipet 4

**Float dan double buat nyimpen angka desimal.**

```java
public class Main {
    public static void main(String[] args) {
        float tinggi = 165.5f;
        double harga = 12500.75;

        System.out.println(tinggi);
        System.out.println(harga);
    }
}
```

### Code Snipet 5

**Program ini boolean buat nyimpen nilai true or false, dan char nyimpen satu karakter.**

```java
public class Main {
    public static void main(String[] args) {
        boolean aktif = true;
        char kelas = 'A';

        System.out.println(aktif);
        System.out.println(kelas);
    }
}
```

## Security and Privacy

Beberapa hal yang perlu diperhatikan:

1. gunakan tipe data yang sesuai biar nilai tidak disimpan secara keliru
2. hindari menampilkan informasi pribadi secara sembarangan
3. periksa nilai yang dimasukkan pengguna sebelum digunakan oleh program
4. jangan anggap penggunaan tipe data tertentu sudah cukup untuk melindungi informasi sensitif

## Technical Summary

Java punya delapan tipe data primitif dan bebrapa tipe data non primitif.

## Spesifications

Java punya delapan tipe data primitif dengan ukuran yang berbeda-beda. String, array, dan class termasuk contoh tipe data non primitif.

## Compatibility

| No. | Tipe data Java digunakan dalam berbagai bagian program Java, seperti |
|---|---|
| 1. | Java Variables untuk membuat variabel |
| 2. | Java Operators untuk melakukan operasi terhadap nilai |
| 3. | Java Conditions untuk menentukan kondisi |
| 4. | Java Arrays untuk menyimpan kumpulan data |
| 5. | Java Classes untuk membuat objek |

## Reference

W3Schools. (n.d.). *Java Data Types*. Retrieved December 27, 2026, from https://www.w3schools.com/java/java_data_types.asp
