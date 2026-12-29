---
date: 2026-12-28T10:00:00+07:00
title: "Java: ArrayList"
group: "Java"
sorts: 70
terms: "programming"
owner: "Shalwa Hilma"
description: "ArrayList dalam bahasa pemrograman Java."
---

## General

`ArrayList` adalah array yang ukurannya bisa berubah. Class ini berada di package `java.util` dan mengimplementasikan interface `List`. Ukuran array biasa tidak bisa diubah. Untuk menambah atau mengurangi isinya, harus dibuat array baru. Pada ArrayList, elemen bisa ditambah dan dihapus kapan saja.

## Attribute

Beberapa karakteristik ArrayList:
1. Ukurannya dapat berubah.
2. Elemen dapat diakses menggunakan indeks.
3. Elemen dapat ditambah dan dihapus kapan saja.
4. Dapat menyimpan berbagai tipe data objek.
5. Dapat diurutkan menggunakan `Collections.sort()`.

### Method yang Sering Dipakai

| Method | Fungsi |
|---|---|
| `add()` | Menambah elemen. |
| `get()` | Mengambil elemen pada posisi tertentu. |
| `set()` | Mengganti elemen pada posisi tertentu. |
| `remove()` | Menghapus elemen. |
| `clear()` | Menghapus semua elemen. |
| `size()` | Menghitung jumlah elemen. |

## Example

### Code Snippet 1: Membuat ArrayList dan Menambah Elemen

```java
import java.util.ArrayList;

public class Main {
    public static void main(String[] args) {
        ArrayList<String> buah = new ArrayList<String>();

        buah.add("Apel");
        buah.add("Jeruk");
        buah.add("Mangga");

        System.out.println(buah);
    }
}
```

**Output:**

```text
[Apel, Jeruk, Mangga]
```

Method `add()` digunakan untuk menambahkan elemen di akhir ArrayList.

### Code Snippet 2: Menyisipkan Elemen

```java
import java.util.ArrayList;

public class Main {
    public static void main(String[] args) {
        ArrayList<String> buah = new ArrayList<String>();

        buah.add("Apel");
        buah.add("Jeruk");
        buah.add(0, "Mangga");

        System.out.println(buah);
    }
}
```

**Output:**

```text
[Mangga, Apel, Jeruk]
```

Elemen dapat disisipkan pada posisi tertentu dengan menuliskan indeksnya.

### Code Snippet 3: Mengambil, Mengganti, dan Menghapus Elemen

```java
import java.util.ArrayList;

public class Main {
    public static void main(String[] args) {
        ArrayList<String> buah = new ArrayList<String>();

        buah.add("Apel");
        buah.add("Jeruk");
        buah.add("Mangga");

        System.out.println("Elemen pertama: " + buah.get(0));

        buah.set(0, "Pisang");
        System.out.println("Setelah set   : " + buah);

        buah.remove(0);
        System.out.println("Setelah remove: " + buah);

        System.out.println("Jumlah        : " + buah.size());

        buah.clear();
        System.out.println("Setelah clear : " + buah);
    }
}
```

**Output:**

```text
Elemen pertama: Apel
Setelah set   : [Pisang, Jeruk, Mangga]
Setelah remove: [Jeruk, Mangga]
Jumlah        : 2
Setelah clear : []
```

### Code Snippet 4: Perulangan pada ArrayList

```java
import java.util.ArrayList;

public class Main {
    public static void main(String[] args) {
        ArrayList<String> hari = new ArrayList<String>();

        hari.add("Senin");
        hari.add("Selasa");
        hari.add("Rabu");

        for (String h : hari) {
            System.out.println(h);
        }
    }
}
```

**Output:**

```text
Senin
Selasa
Rabu
```

Perulangan `for-each` digunakan untuk menampilkan seluruh elemen tanpa perlu menggunakan indeks.

### Code Snippet 5: Menyimpan Tipe Data Lain

```java
import java.util.ArrayList;

public class Main {
    public static void main(String[] args) {
        ArrayList<Integer> nilai = new ArrayList<Integer>();

        nilai.add(80);
        nilai.add(75);
        nilai.add(90);

        int total = 0;

        for (int n : nilai) {
            total += n;
        }

        System.out.println("Total nilai: " + total);
    }
}
```

**Output:**

```text
Total nilai: 245
```

ArrayList menggunakan wrapper class untuk menyimpan tipe data primitif.

| Primitif | Wrapper Class |
|---|---|
| `int` | `Integer` |
| `double` | `Double` |
| `boolean` | `Boolean` |
| `char` | `Character` |

### Mengurutkan ArrayList

```java
import java.util.ArrayList;
import java.util.Collections;

public class Main {
    public static void main(String[] args) {
        ArrayList<String> nama = new ArrayList<String>();

        nama.add("Dewi");
        nama.add("Andi");
        nama.add("Citra");

        Collections.sort(nama);

        System.out.println(nama);
    }
}
```

**Output:**

```text
[Andi, Citra, Dewi]
```

`Collections.sort()` digunakan untuk mengurutkan elemen berdasarkan abjad. Untuk angka, pengurutan dilakukan dari nilai terkecil.

### Kata Kunci var

Sejak Java 10, `var` dapat digunakan agar tipe data tidak perlu ditulis dua kali.

```java
// Tanpa var
ArrayList<String> buah = new ArrayList<String>();

// Dengan var
var buah = new ArrayList<String>();
```

Compiler menentukan tipe data berdasarkan nilai yang diberikan. Namun, banyak programmer tetap menulis tipe lengkap agar kode lebih jelas dibaca.

### Mendeklarasikan sebagai List

```java
import java.util.List;
import java.util.ArrayList;

List<String> buah = new ArrayList<>();
```

Variabel menggunakan tipe `List` (interface), tetapi objek yang dibuat adalah `ArrayList`. Hal ini dapat dilakukan karena ArrayList mengimplementasikan List. Cara ini memudahkan penggantian jenis List di kemudian hari.

### Contoh Program: Daftar Belanja

```java
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List<String> belanja = new ArrayList<>();

        belanja.add("Telur");
        belanja.add("Beras");
        belanja.add("Gula");
        belanja.add(0, "Minyak");

        System.out.println("Awal       : " + belanja);

        belanja.set(1, "Susu");
        belanja.remove("Gula");

        System.out.println("Diubah     : " + belanja);

        Collections.sort(belanja);

        System.out.println("Diurutkan  : " + belanja);
        System.out.println("Jumlah     : " + belanja.size());

        for (String barang : belanja) {
            System.out.println("- " + barang);
        }
    }
}
```

**Output:**

```text
Awal       : [Minyak, Telur, Beras, Gula]
Diubah     : [Minyak, Susu, Beras]
Diurutkan  : [Beras, Minyak, Susu]
Jumlah     : 3
- Beras
- Minyak
- Susu
```
**Penjelasan:**
- `add(0, "Minyak")` menyisipkan data di posisi paling depan.
- `set(1, "Susu")` mengganti Telur yang berada di indeks 1.
- `remove("Gula")` menghapus elemen berdasarkan isinya.
- `Collections.sort()` mengurutkan List berdasarkan abjad.

## Security and Privacy

ArrayList belum dilengkapi enkripsi data. Apabila digunakan untuk menampung data sensitif, pastikan ada lapisan keamanan tambahan agar data tetap aman dari akses maupun perubahan yang tidak sah.

## Technical Summary

ArrayList adalah class bawaan Java Collections Framework yang dipakai untuk menyimpan banyak data dengan ukuran yang bisa berubah-ubah.

## Spesifications

- Bahasa pemrograman: Java.
- Framework: Java Collections Framework.
- Jenis: Class.
- Package: `java.util`.
- Interface: List.
- Ukuran: Dapat berubah.
- Pengaksesan elemen: Menggunakan indeks.
- Wrapper class: Integer, Double, Boolean, dan Character.
- Pengurutan: Collections.sort().
- Kata kunci var: Tersedia sejak Java 10.

## Compability

ArrayList dapat digunakan bersama beberapa komponen Java berikut:

| Komponen | Keterangan |
|---|---|
| List | Interface yang diimplementasikan ArrayList. |
| Collections | Digunakan untuk mengurutkan elemen. |
| String | Digunakan untuk menyimpan teks. |
| Integer | Wrapper class untuk int. |
| Double | Wrapper class untuk double. |
| Boolean | Wrapper class untuk boolean. |
| Character | Wrapper class untuk char. |
| var | Digunakan sejak Java 10 untuk menentukan tipe variabel secara otomatis. |

## Reference

W3Schools. (n.d.). *Java ArrayList*. https://www.w3schools.com/java/java_arraylist.asp
