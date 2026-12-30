---
date: 2026-12-24T09:00:00+07:00
title: Java LinkedList
group: Java
sorts: 3
terms: programing
owner: Selly Chandra Kirana
description: Dokumentasi dan contoh penggunaan LinkedList di Java.
---

## General

`LinkedList` adalah class koleksi di Java (bagian dari package `java.util`) yang menyimpan data dengan struktur *container* (node) yang saling terhubung satu sama lain. Karena sama-sama mengimplementasikan interface `List`, `LinkedList` punya method yang sama dengan `ArrayList`. Selain itu, class ini juga mengimplementasikan interface `Deque`, sehingga bisa dipakai untuk antrean (*queue*) maupun tumpukan (*stack*).

Secara umum, `LinkedList` lebih cocok dipakai saat program sering melakukan tambah atau hapus data di awal/akhir list, sedangkan `ArrayList` lebih nyaman kalau fokus utamanya untuk menyimpan dan mengakses data berdasarkan indeks.

## Attribute

Beberapa method khusus yang sering dipakai pada `LinkedList` untuk manipulasi data secara cepat:

* `addFirst()` — Menambahkan elemen di awal list.
* `addLast()` — Menambahkan elemen di akhir list.
* `removeFirst()` — Menghapus sekaligus mengembalikan elemen pertama.
* `removeLast()` — Menghapus sekaligus mengembalikan elemen terakhir.
* `getFirst()` — Mengambil elemen pertama di dalam list.
* `getLast()` — Mengambil elemen terakhir di dalam list.
* `size()` — Mengecek jumlah elemen dalam list.
* `contains()` — Mengecek apakah suatu elemen ada di dalam list.

## Example

### code snipet 1
Membuat `LinkedList` sederhana dan menambahkan elemen dengan `add()`.

```java
import java.util.LinkedList;

public class Main {
  public static void main(String[] args) {
    LinkedList<String> mobil = new LinkedList<String>();
    mobil.add("Volvo");
    mobil.add("BMW");
    mobil.add("Ford");
    mobil.add("Mazda");
    System.out.println(mobil);
  }
}
```

### code snipet 2
Menambahkan elemen di posisi paling awal dan paling akhir menggunakan `addFirst()` dan `addLast()`.

```java
import java.util.LinkedList;

public class Main {
  public static void main(String[] args) {
    LinkedList<String> mobil = new LinkedList<String>();
    mobil.add("Volvo");
    mobil.add("BMW");
    mobil.addFirst("Toyota");
    mobil.addLast("Honda");
    System.out.println(mobil);
  }
}
```

### code snipet 3
Menghapus elemen pertama dan terakhir menggunakan `removeFirst()` dan `removeLast()`.

```java
import java.util.LinkedList;

public class Main {
  public static void main(String[] args) {
    LinkedList<String> mobil = new LinkedList<String>();
    mobil.add("Volvo");
    mobil.add("BMW");
    mobil.add("Ford");
    mobil.add("Mazda");

    mobil.removeFirst();
    mobil.removeLast();
    System.out.println(mobil);
  }
}
```

### code snipet 4
Mengambil elemen pertama dan terakhir tanpa menghapusnya dengan `getFirst()` dan `getLast()`.

```java
import java.util.LinkedList;

public class Main {
  public static void main(String[] args) {
    LinkedList<String> mobil = new LinkedList<String>();
    mobil.add("Volvo");
    mobil.add("BMW");
    mobil.add("Ford");

    System.out.println("Pertama: " + mobil.getFirst());
    System.out.println("Terakhir: " + mobil.getLast());
  }
}
```

### code snipet 5
Mengecek jumlah data dan apakah sebuah elemen ada di dalam list dengan `size()` dan `contains()`.

```java
import java.util.LinkedList;

public class Main {
  public static void main(String[] args) {
    LinkedList<String> mobil = new LinkedList<String>();
    mobil.add("Volvo");
    mobil.add("BMW");
    mobil.add("Ford");

    System.out.println("Jumlah: " + mobil.size());
    System.out.println("Ada BMW? " + mobil.contains("BMW"));
  }
}
```

## Security and Privacy

`LinkedList` sendiri tidak menyimpan mekanisme keamanan atau enkripsi bawaan. Kalau dipakai untuk menyimpan data sensitif, pastikan validasi input dan akses data tetap ditangani di level aplikasi. Selain itu, hindari memanggil `getFirst()`, `getLast()`, `removeFirst()`, atau `removeLast()` saat list kosong karena bisa memicu `NoSuchElementException`.

## Technical Summary

* **Package:** `java.util.LinkedList`
* **Struktur data:** *Doubly-linked list* (tiap node menyimpan nilai serta referensi ke node sebelumnya dan berikutnya).
* **Kompleksitas waktu:** Operasi `addFirst()` dan `addLast()` berjalan konstan `O(1)`, sedangkan penyisipan atau pencarian berdasarkan indeks bisa memakan waktu `O(n)`.
* **Interface utama:** `List` dan `Deque` (serta `Queue`, dan `SequencedCollection` mulai Java SE 21).

## Spesifications

* Membutuhkan JDK (Java Development Kit) untuk kompilasi dan eksekusi.
* Bisa menyimpan elemen duplikat dan nilai `null`.
* Urutan elemen dipertahankan sesuai urutan masuk atau posisi penyisipan.
* Tidak *thread-safe* secara bawaan (bisa dibungkus dengan `Collections.synchronizedList` jika diakses banyak thread sekaligus).

## Compability

| Teknologi / Platform | Status | Keterangan |
| :--- | :--- | :--- |
| Java SE 8 & Java SE 17 | Didukung | Class `LinkedList` sudah tersedia dan stabil dengan dukungan `List` serta `Deque`. |
| Java SE 21+ (termasuk Java SE 25) | Didukung | Juga mengimplementasikan interface `SequencedCollection`. |
| Windows / macOS / Linux | Didukung | Berjalan lintas sistem operasi selama JVM terpasang. |

## Reference

* W3Schools. (n.d.). *Java LinkedList*. https://www.w3schools.com/java/java_linkedlist.asp
* Oracle. (2025). *Class LinkedList (Java SE 25 & JDK 25)*. https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/LinkedList.html
* Oracle. (n.d.). *Class LinkedList (Java Platform SE 8)*. https://docs.oracle.com/javase/8/docs/api/java/util/LinkedList.html
