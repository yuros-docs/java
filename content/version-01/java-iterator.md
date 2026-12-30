---
date: 2026-12-28T09:00:00+07:00
title: "java iterator"
group: "java"
sorts: 1
terms: "programming"
owner: Laras Kinanthi Annanto
description: "menulusuri dan menghapus isi koleksi dengan Iterator di Java"
---

## General
An adalah objek yang digunakan untuk melakukan loop lewat collection, seperti `ArrayList`, dan HashSet. 
`Iterator` istilah ini disebut "iterator" karena "iterasi adalah istilah teknis untuk looping. Untuk menggunakan Iterator, kita harus mengimpornya dari package `java.util`

**Getting an Iterator**

Metode ini digunakan untuk mendapatkan sebuah untuk koleksi apapun: `iterator()` `Iterator`
```java
// Import the ArrayList class and the Iterator class
import java.util.ArrayList;
import java.util.Iterator;

public class Main {
  public static void main(String[] args) {

    // Make a collection
    ArrayList<String> cars = new ArrayList<String>();
    cars.add("Volvo");
    cars.add("BMW");
    cars.add("Ford");
    cars.add("Mazda");

    // Get the iterator
    Iterator<String> it = cars.iterator();

    // Print the first item
    System.out.println(it.next());
  }
}
```
**Looping Through a Collection**

Untuk memutar sebuah koleksi, kita gunakan metode`hasNext() next() Iterator dan dari :
```java
while(it.hasNext()) {
  System.out.println(it.next());
}
```
**Removing items from a collection**

`Iterator` dirancang supaya koleksi yang sedang ditelusuri bisa diubah dengan mudah. Method `remove() bisa menghapus item dari koleksi saat looping.
```java
import java.util.ArrayList;
import java.util.Iterator;

public class Main {
  public static void main(String[] args) {
    ArrayList<Integer> numbers = new ArrayList<Integer>();
    numbers.add(12);
    numbers.add(8);
    numbers.add(2);
    numbers.add(23);
    Iterator<Integer> it = numbers.iterator();
    while(it.hasNext()) {
      Integer i = it.next();
      if(i < 10) {
        it.remove();
      }
    }
    System.out.println(numbers);
  }
}
```
**Note:** mencoba menghapus item menggunakan loop for atau loop for-each tidak akan berfungsi dengan benar karena koleksi berubah ukuran bersamaan dengan kode yang mencoba melakukan loop.

## Attribute
- `iterator()`
- `hasNext`
- `next()`
- `remove()`

## Example
###  code snipet 1
mendapatkan iterator
```java
Iterator<String> it = books.iterator();
```
###  code snipet 2
mengambil item
```java
System.out.println(it.next());
```
###  code snipet 3
mengecek item berikutnya
```java
System.out.println(it.hasnext());
```
###  code snipet 4
menampilkan semua item
```java
while (it.hasNext()) {
  System.out.println(it.next());
}
```
###  code snipet 5
menghapus item
```java
while (it.hasNext()) {
  if (it.next().equals("Atlas")) {
    it.remove();
  }
}
```

## Security and Privacy
`remove()` mengubah isi koleksi asli, bukan salinannya. Jadi pastikan kondisi benar supaya data tidak terhapus tanpa sengaja.

## Technical Summary
Iterator() menghasilkan `iterator`, lalu `hasNext()` mengecek item, `next()` mengambil, dan `remove()` menghapusnya.

## Spesifications
-

## Compability
| Struktur data | `iterator` |
| --- | --- |
| `ArrayList` | bisa |
| `LinkedList` | bisa |
| `HashSet` | bisa |
| `HashMap` | tidak bisa langsung, lewat `keySet()`, `values()`, atau `entrySet()` |

## Reference
- ref 1: W3Schools. (n.d.). *Java iterator*. https://www.w3schools.com/java/java_iterator.asp


