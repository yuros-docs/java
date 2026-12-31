---
date: 2026-12-24T09:00:00+07:00
title: Java List Sorting
group: Java 
sorts: 3
terms: programing
owner: Selly Chandra Kirana
description: Cara mengurutkan elemen pada List di Java menggunakan kelas Collections.
---

## General

Di Java, elemen di dalam `List` (seperti `ArrayList` atau `LinkedList`) bisa diurutkan secara alfabetis maupun numerik menggunakan kelas utilitas `Collections` dari paket `java.util`.

Method utama yang dipakai adalah `Collections.sort()`. Secara default, method ini mengurutkan data secara menaik (*ascending*, yaitu A–Z atau angka kecil ke besar). Kalau ingin mengurutkan secara menurun (*descending*), tinggal tambahkan `Collections.reverseOrder()` sebagai parameter kedua.

## Attribute

Beberapa komponen penting yang digunakan dalam pengurutan `List`:

* **Package**: `java.util` (berisi `ArrayList`, `LinkedList`, `Collections`, dan lainnya).
* **Kelas**: `Collections` (menyediakan method statis untuk operasi koleksi).
* **Method**:
  * `sort(List<T> list)` — mengurutkan elemen secara menaik (*ascending*).
  * `sort(List<T> list, Comparator<? super T> c)` — mengurutkan elemen berdasarkan aturan pembanding tertentu.
  * `reverseOrder()` — mengembalikan `Comparator` untuk membalik urutan (menurun/*descending*).

## Example

### code snipet 1

Mengurutkan `ArrayList` berisi teks (`String`) secara alfabetis (A–Z).

```java
import java.util.ArrayList;
import java.util.Collections;

public class Main {
  public static void main(String[] args) {
    ArrayList<String> cars = new ArrayList<String>();
    cars.add("Volvo");
    cars.add("BMW");
    cars.add("Ford");
    cars.add("Mazda");

    Collections.sort(cars);

    for (String i : cars) {
      System.out.println(i);
    }
  }
}
```

### code snipet 2

Mengurutkan `ArrayList` berisi angka (`Integer`) dari kecil ke besar (*ascending*).

```java
import java.util.ArrayList;
import java.util.Collections;

public class Main {
  public static void main(String[] args) {
    ArrayList<Integer> myNumbers = new ArrayList<Integer>();
    myNumbers.add(33);
    myNumbers.add(15);
    myNumbers.add(20);
    myNumbers.add(34);
    myNumbers.add(8);
    myNumbers.add(12);

    Collections.sort(myNumbers);

    for (int i : myNumbers) {
      System.out.println(i);
    }
  }
}
```

### code snipet 3

Mengurutkan `ArrayList` berisi teks (`String`) secara terbalik (Z–A) dengan `Collections.reverseOrder()`.

```java
import java.util.ArrayList;
import java.util.Collections;

public class Main {
  public static void main(String[] args) {
    ArrayList<String> cars = new ArrayList<String>();
    cars.add("Volvo");
    cars.add("BMW");
    cars.add("Ford");
    cars.add("Mazda");

    Collections.sort(cars, Collections.reverseOrder());

    for (String i : cars) {
      System.out.println(i);
    }
  }
}
```

### code snipet 4

Mengurutkan `ArrayList` berisi angka (`Integer`) dari besar ke kecil (*descending*).

```java
import java.util.ArrayList;
import java.util.Collections;

public class Main {
  public static void main(String[] args) {
    ArrayList<Integer> myNumbers = new ArrayList<Integer>();
    myNumbers.add(33);
    myNumbers.add(15);
    myNumbers.add(20);
    myNumbers.add(34);
    myNumbers.add(8);
    myNumbers.add(12);

    Collections.sort(myNumbers, Collections.reverseOrder());

    for (int i : myNumbers) {
      System.out.println(i);
    }
  }
}
```

### code snipet 5

Mengurutkan `LinkedList` berisi nama buah secara alfabetis (cara pakainya sama persis dengan `ArrayList` karena sama-sama turunan `List`).

```java
import java.util.LinkedList;
import java.util.Collections;

public class Main {
  public static void main(String[] args) {
    LinkedList<String> fruits = new LinkedList<String>();
    fruits.add("Mangga");
    fruits.add("Apel");
    fruits.add("Jeruk");
    fruits.add("Pisang");

    Collections.sort(fruits);

    for (String fruit : fruits) {
      System.out.println(fruit);
    }
  }
}
```

## Security and Privacy

Pengurutan `List` dengan `Collections.sort()` sepenuhnya berjalan di memori lokal dan tidak mengirim data ke luar. Hal yang perlu diperhatikan hanyalah memastikan elemen di dalam `List` tidak bernilai `null` karena bisa memicu `NullPointerException`, serta memastikan tipe data bisa dibandingkan agar tidak muncul `ClassCastException`.

## Technical Summary

* `Collections.sort()` mengubah urutan elemen langsung di dalam `List` aslinya (*in-place*).
* Tipe data yang diurutkan harus mengimplementasikan interface `Comparable` (tipe bawaan seperti `String` dan `Integer` sudah mendukung ini).
* Jika menggunakan `ArrayList<String>`, urutan huruf sensitif terhadap huruf besar/kecil (*case-sensitive*) sesuai urutan Unicode.

## Spesifications

* **Bahasa**: Java
* **Paket Standar**: `java.util`
* **Kelas Utilitas**: `java.util.Collections`
* **Interface Terkait**: `java.util.List`, `java.lang.Comparable`, `java.util.Comparator`

## Compability

| Komponen / Kelas | Dukungan `Collections.sort()` | Keterangan |
| :--- | :--- | :--- |
| `ArrayList` | Ya | Mendukung penuh secara langsung |
| `LinkedList` | Ya | Mendukung penuh secara langsung |
| `Vector` | Ya | Mendukung karena mengimplementasikan `List` |
| `String` / `Integer` | Ya | Sudah mengimplementasikan `Comparable` |
| Array biasa (`[]`) | Tidak | Gunakan `Arrays.sort()` untuk array standar |

## Reference

* W3Schools. (n.d.). *Java List Sorting*. https://www.w3schools.com/java/java_sort_list.asp
* Oracle. (n.d.). *Class Collections (Java Platform SE Documentation)*. https://docs.oracle.com/javase/8/docs/api/java/util/Collections.html
