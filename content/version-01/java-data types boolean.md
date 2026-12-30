---
date: 2026-12-30T09:00:00+07:00
title: Java data types boolean
group: Java
sorts: 7
terms: programming 
owner: Fiona Ardelia Syafa 
description: Penjelasan mengenai penggunaan tipe data boolean dalam java
---

## General
Boolean adalah tipe data yang hanya memiliki dua kemungkinan, yaitu true dan false. Tipe data ini digunakan untuk menentukan apakah suatu kondisi benar atau salah.

## Attribute
- **boolean:** tipe data buat nyimpen nilai logika.
- **true:** menunjukkan kondisi benar.
- **false:** menunjukkan kondisi salah.
- **conditional testing:** pengujian suatu kondisi menggunakan nilai logika.

## Example

### Code Snipet 1
```java
public class Main {
    public static void main(String[] args) {
        boolean isJavaFun = true;
        boolean isFishTasty = false;
        System.out.println(isJavaFun);
        System.out.println(isFishTasty);
    }
}
```

### Code Snipet 2
```java
public class Main {
    public static void main(String[] args) {
        boolean lampuMenyala = true;
        System.out.println(lampuMenyala);
    }
}
```

### Code Snipet 3
```java
public class Main {
    public static void main(String[] args) {
        int nilai = 85;
        boolean lulus = nilai >= 75;
        System.out.println(lulus);
    }
}
```

### Code Snipet 4
```java
public class Main {
    public static void main(String[] args) {
        int umur = 20;
        boolean cukupUmur = umur >= 17;
        System.out.println(cukupUmur);
    }
}
```

### Code Snipet 5
```java
public class Main {
    public static void main(String[] args) {
        boolean memilikiKartu = true;
        boolean bolehMasuk = memilikiKartu;
        System.out.println(bolehMasuk);
    }
}
```

## Security and Privacy

Beberapa hal yang perlu diperhatikan:
1. status akses harus diperiksa dengan benar.
2. jangan hanya mengandalkan nilai Boolean dari input pengguna untuk memberikan hak akses.
3. informasi persetujuan pengguna harus dikelola secara tepat.
4. status autentikasi harus diperiksa melalui mekanisme keamanan yang sesuai.

## Specifications
tidak ditemukan

## Technical Summary

boolean adalah tipe data primitif dalam java yang hanya memiliki nilai true dan false.

## Compatibility

| No. | Boolean dapat digunakan bersama |
|---|---|
| 1. | Java If Else untuk membuat keputusan |
| 2. | Java While Loop untuk mengatur perulangan |
| 3. | Java Operators untuk membandingkan kondisi |
| 4. | Java Logical Operators untuk menggabungkan kondisi |
| 5. | Java Variables untuk menyimpan nilai logika |

## Reference

W3Schools. (n.d.). *Java Boolean Data Types*. Retrieved December 27, 2026, from https://www.w3schools.com/java/java_data_types_boolean.asp
