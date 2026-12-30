---
date: 2026-12-28T09:00:00+07:00
title: "java algorithms"
group: "java"
sorts: 2
terms: "programming"
owner: Laras Kinanthi Annanto
description: "searching, sorting, iterating, dan algoritma collections di java"
---

## General
Pada bab sebelumnya mempelajari bagaimana struktur data (seperti `ArrayList`, `HashMap`, dll>) digunakan untuk menyimpan dan mengatur data.
Algoritma digunakan untuk memecahkan masalah dengan mengurutkan, mencari, dan memanipulasi struktur data.
Dalam Java, banyak algoritma berguna telah terintegrasi dalam kelas `Collections` (yang ditemukan dalam package `java.util`), jadi tidak perlu menulisnya dari awal. 

**Searching**

Untuk menemukan elemen dalam daftar, Java menyediakan metode bantu. Yang paling umum adalah, yang mencari dalam daftar yang diurutkan: `Collections.binarysearch()`
```java
import java.util.*;

public class Main {
  public static void main(String[] args) {
    ArrayList<String> names = new ArrayList<>();
    names.add("Liam");
    names.add("Jenny");
    names.add("Jenny");
    names.add("Angie");

    Collections.sort(names);
    int index = Collections.binarySearch(names, "Angie");
    System.out.println("Angie is at index: " + index);
  }
}
```

Hasil:
```
Angie is at index: 0
```
`Collections.binarySearch()` mencari posisi (index) sebuah elemen. **harus diurutkan dulu** dengan `Collection.sort()`. index dimulai dari 0.

**Sorting**

Pengurutan adalah salah satu algoritma yang paling umum. Dapat menggunakan elemen sort: `ArrayList Collections.sort()` 
```java
import java.util.*;
 public class Main {
   public static void main(String[] args) {
     ArrayList<Integer> numbers = new ArrayList<>();
     number.add(5);
     numbers.add(1);
     numbers.add(7);
     numbers.add(3);
     numbers.add(9);

     Collections.sort(numbers);
     System.out.println(numbers);
    }
  }
  ```
  Bisa juga diurutkan terbalik (dari besar ke kecil) dengan `Collections.sort(list, Collections.reserseOrder())`:
  ```java
  import java.util.*;

  public class Main {
    public static void main(String[] args) {
      ArrayList<Integer> numbers = new ArrayList<>();
      numbers.add(5);
      numbers.add(1);
      numbers.add(7);
      numbers.add(3);
      numbers.add(9);

      Collections.sort(numbers, Collections.reverseOrder());
      System.out.println(numbers);
    }
  }
  ```
  
**Iterating**

Iterating (looping) elemen algoritma umum lainnya. Dapat menggunakan loop **`doe-each`** atau antarmuka `Iterator`:
```java
import java.util.*;

public class Main {
  public static void main(String[] args) {
    ArrayList<String> colors = new ArrayList<>();
    colors.add("Red");
    colors.add("Green");
    colors.add("Blue");

    for (String c : colors) {
      System.out.println(c);
    }
  }
}
- contoh Iterator 
```java
import java.util.*;

public class Main {
  public static void main(String[] args) {
    ArrayList<String> colors = new ArrayList<>();
    colors.add("Red");
    colors.add("Green");
    colors.add("Blue");

    Iterator<String> it = colors.iterator();
    while (it.hasNext()) {
      System.out.println(it.next());
    }
  }
}
```
**Other Useful Algorithms**

Class `Collections` berisi banyak algoritma lainnya. Seperti:
* Collection.max() : menemukan elemen terbesar
* Collection.min() : menemukan elemen terkecil
* Collection.shuffle() : mengocok elemen secara acak
* Collection.frequency() : hitung berapa kali sebuah elemen muncul
* Collection.swap() : menukar dua elemen dalam daftar

Dalam contoh ini, menggunakan `Collection.max()`untuk menemukan elemen terbesar dan `Collection.min()`terkecil dalam `ArrayList`
- contoh
```java
import java.util.*;

public class Main {
  public static void main(String[] args) {
    ArrayList<Integer> numbers = new ArrayList<>();
    numbers.add(5);
    numbers.add(1);
    numbers.add(7);
    numbers.add(3);
    numbers.add(9);

    System.out.println("Max: " + Collections.max(numbers));
    System.out.println("Min: " + Collections.min(numbers));
  }
}
```
Kocok secara acak `ArrayList` :
```java
import java.util.*;

public class Main {
  public static void main(String[] args) {
    ArrayList<String> cards = new ArrayList<>();
    cards.add("Ace");
    cards.add("King");
    cards.add("Queen");
    cards.add("Jack");

    Collections.shuffle(cards);
    System.out.println(cards);
  }
}
```
`Collection.frequecy()` menghitung berapa kali sebuah elemen muncul dalam daftar: 
```java
import java.util.*;

public class Main {
  public static void main(String[] args) {
    ArrayList<String> fruits = new ArrayList<>();
    fruits.add("Apple");
    fruits.add("Banana");
    fruits.add("Orange");
    fruits.add("Banana");
    fruits.add("Mango");

    int count = Collections.frequency(fruits, "Banana");
    System.out.println("Banana appears: " + count + " times");
  }
}
```
`Collection.swap()` menukar dua elemen dalam daftar:
```java
import java.util.*;

public class Main {
  public static void main(String[] args) {
    ArrayList<String> fruits = new ArrayList<>();
    fruits.add("Apple");
    fruits.add("Banana");
    fruits.add("Orange");
    fruits.add("Mango");

    Collections.swap(fruits, 0, 2); // Swap first and third element
    System.out.println(fruits);
  }
}
```
Summary
- Algoritma adalah prosedur untuk memecahkan sebuah masalah.
- Java menyediakan algoritma bawaan dalam kelas `Collection` ini.
- Algoritma umum meliputi Searching, Sorting, Iteration, dan Searching min/max.
- Algoritma bekerja sama dengan struktur data (seperti `ArrayList`, `HashSer`, dll) untuk membuat program kita lebih kuat dan efisien.

## Attribute
- `binarySearch()`
- `sort()`
- `shuffle()`
- `frequency()`
- `max()` `min()`
- `swap()`
  
## Example
###  code snipet 1
mengurutkan
```java
Collections.sort(numbers);
```
###  code snipet 2
mengurutkan terbalik
```java
Collections.sort(numbers, Collections.reverseOrder());
```
###  code snipet 3
mencari
```java
Collections.sort(names);
System.out.println(Collections.binarySearch(names, "Angie"));
```
###  code snipet 4
terbesar
```java
System.out.println(Collections.max(numbers));
```
###  code snipet 5
terkecil
```java
System.out.println(Collections.min(numbers));
```

## Security and Privacy
`Collections.shuffle()` bawaan tidak cocok untuk kebutuhan keamanan. kalau urut acak harus sulit ditebak, pakai `SecureRandom`

## Technical Summary
Algoritma bawaan java ada di class `Collections`, di oakai untuk mencari, mengurutkan, mengacak, menghitung, dan menukar elemen.

## Spesifications
`binarySearch()` butuh daftar yang sudah diurutkan

## Compability
| struktur data | bisa dipakai dengan `Collections.sort()` |
| --- | --- |
| `ArrayList` | Ya |
| `LinkedLisr` | Ya |
| `HASHsET` | Tidak, karena bukan `List` |
| `HashMap` | Tidak, karena bukan `List` |

## Reference
- ref 1: W3Schools. (n.d.). *Java algorithms*. https://www.w3schools.com/java/java_algorithms.asp
