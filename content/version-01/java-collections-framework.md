---
date: 2026-12-29T09:00:00+07:00
title: "Java Collections Framework"
group: "Java Programming"
sorts: 124
terms: "programming"
owner: Dimas Adikara Syamsuddin
description: "Penjelasan dan contoh dari Java Collections Framework."
---

## General

**Java Collections Framework (JCF)** adalah kerangka kerja bawaan di Java yang menyediakan sekumpulan antarmuka (*interfaces*) dan kelas (*classes*) siap pakai untuk menyimpan, mengatur, serta memanipulasi sekumpulan data secara efisien. Seluruh komponen utama dalam kerangka kerja ini berada di dalam paket **`java.util`**.

Dengan menggunakan *Collections Framework*, pengembang tidak perlu lagi membangun struktur data dari awal. Kerangka kerja ini menyatukan berbagai cara penyimpanan data—seperti daftar berurutan, himpunan data unik, hingga pemetaan kunci dan nilai—di bawah arsitektur yang konsisten dan mudah digunakan ulang.

## Attribute

Komponen utama dalam *Java Collections Framework* terbagi menjadi beberapa antarmuka inti (*Core Interfaces*) dan kelas pendukung:

* **`List`:** Antarmuka untuk koleksi data yang **terurut** (*ordered*) dan **memperbolehkan elemen duplikat**. Setiap elemen dapat diakses berdasarkan posisi indeksnya. Implementasi utamanya adalah `ArrayList` dan `LinkedList`.
* **`Set`:** Antarmuka untuk koleksi data yang **tidak memperbolehkan duplikat** (setiap elemen bersifat unik). Implementasi utamanya meliputi `HashSet` (tidak terurut, cepat), `TreeSet` (terurut secara alami), dan `LinkedHashSet` (mempertahankan urutan penyisipan).
* **`Map`:** Antarmuka yang menyimpan data dalam pasangan **kunci dan nilai (*key-value*)**, di mana setiap kunci harus unik. Meskipun secara teknis `Map` bukan turunan langsung dari antarmuka `Collection`, ia merupakan bagian tak terpisahkan dari *Java Collections Framework*. Implementasi utamanya adalah `HashMap`, `TreeMap`, dan `LinkedHashMap`.
* **Kelas Utilitas `Collections`:** Kelas khusus (`java.util.Collections`) yang menyediakan berbagai metode statis untuk memproses koleksi, seperti mengurutkan (`sort`), membalik urutan (`reverse`), mengacak (`shuffle`), serta mencari nilai minimum atau maksimum (`min`/`max`).

## Example

Berikut adalah lima contoh implementasi *Java Collections Framework* yang sederhana dengan skenario yang berbeda-beda.

### code snipet 1

**Menggunakan Antarmuka `List` dengan `ArrayList`**

```java
import java.util.ArrayList;
import java.util.List;

public class ContohList {
    public static void main(String[] args) {
        List<String> mataPelajaran = new ArrayList<>();
        mataPelajaran.add("Matematika");
        mataPelajaran.add("Fisika");
        mataPelajaran.add("Matematika"); // Duplikat diperbolehkan

        System.out.println("Daftar pelajaran: " + mataPelajaran);
    }
}
```

### code snipet 2

**Menggunakan Antarmuka `Set` dengan `TreeSet` (Unik dan Terurut)**

```java
import java.util.Set;
import java.util.TreeSet;

public class ContohTreeSet {
    public static void main(String[] args) {
        Set<Integer> nomor = new TreeSet<>();
        nomor.add(30);
        nomor.add(10);
        nomor.add(20);
        nomor.add(10); // Duplikat otomatis diabaikan

        System.out.println("Nomor terurut dan unik: " + nomor);
    }
}
```

### code snipet 3

**Menggunakan Antarmuka `Map` dengan `LinkedHashMap` (Menjaga Urutan Masuk)**

```java
import java.util.LinkedHashMap;
import java.util.Map;

public class ContohMap {
    public static void main(String[] args) {
        Map<String, String> kodeNegara = new LinkedHashMap<>();
        kodeNegara.put("ID", "Indonesia");
        kodeNegara.put("JP", "Jepang");
        kodeNegara.put("KR", "Korea Selatan");

        System.out.println("Daftar kode negara: " + kodeNegara);
    }
}
```

### code snipet 4

**Mengurutkan dan Membalik Data dengan Kelas Utilitas `Collections`**

```java
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;

public class ContohUtilitasCollections {
    public static void main(String[] args) {
        List<String> kota = new ArrayList<>();
        kota.add("Surabaya");
        kota.add("Bandung");
        kota.add("Jakarta");

        Collections.sort(kota);
        System.out.println("Urutan A-Z: " + kota);

        Collections.reverse(kota);
        System.out.println("Urutan Z-A: " + kota);
    }
}
```

### code snipet 5

**Mencari Nilai Tertinggi dan Terendah dengan `Collections.max()` dan `Collections.min()`**

```java
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;

public class ContohMinMax {
    public static void main(String[] args) {
        List<Integer> skor = new ArrayList<>();
        skor.add(75);
        skor.add(92);
        skor.add(60);
        skor.add(88);

        System.out.println("Skor tertinggi: " + Collections.max(skor));
        System.out.println("Skor terendah: " + Collections.min(skor));
    }
}
```

## Security and Privacy

Penerapan *Java Collections Framework* yang tepat membantu menjaga keamanan dan integritas data dalam aplikasi:

* **Koleksi Tidak Dapat Diubah (*Unmodifiable Collections*):** Untuk mencegah modifikasi data sensitif secara tidak sengaja oleh bagian kode lain, gunakan metode seperti `Collections.unmodifiableList()` atau `List.of()` (Java 9+) agar koleksi bersifat *read-only*.
* **Keamanan Tipe (*Type Safety*):** Selalu deklarasikan tipe data menggunakan *Generics* (misalnya `List<String>`) untuk mencegah kesalahan tipe data saat *runtime* (*ClassCastException*).
* **Perlindungan Konkurensi:** Sebagian besar kelas koleksi standar tidak bersifat *thread-safe*. Pada aplikasi yang berjalan secara paralel (*multi-threaded*), gunakan kelas dari paket `java.util.concurrent` (seperti `CopyOnWriteArrayList` atau `ConcurrentHashMap`) untuk mencegah kebocoran atau kerusakan data.

## Technical Summary

Secara teknis, *Java Collections Framework* dirancang menggunakan prinsip pemrograman berorientasi objek berbasis antarmuka (*programming to an interface*):

1. **Hierarki Antarmuka:** `List` dan `Set` mewarisi antarmuka induk `Collection` (yang mewarisi `Iterable`), sedangkan `Map` memiliki hierarki terpisah karena menyimpan pasangan kunci-nilai.
2. **Fleksibilitas Implementasi:** Dengan mendeklarasikan variabel menggunakan tipe antarmuka (misalnya `List<String> data = new ArrayList<>();`), pengembang dapat dengan mudah mengganti kelas implementasinya (misalnya ke `LinkedList`) tanpa harus mengubah sisa kode yang menggunakannya.
3. **Algoritma Standar:** Kelas `Collections` menyediakan implementasi algoritma teruji (seperti *TimSort* pada `Collections.sort()`) dengan efisiensi waktu rata-rata $O(n \log n)$.

## Spesifications

* **Kategori Teknologi:** Kerangka Kerja Struktur Data & Algoritma Standar Java.
* **Paket Utama:** `java.util` (dan `java.util.concurrent` untuk koleksi *thread-safe*).
* **Antarmuka Inti:** `Collection`, `List`, `Set`, `Queue`, `Deque`, dan `Map`.
* **Kelas Utilitas:** `java.util.Collections`.
* **Versi Pengenalan:** Diperkenalkan sejak JDK 1.2 dan terus diperbarui (dukungan *Generics* di Java 5, *Stream API* di Java 8, serta *Factory Methods* seperti `List.of()` di Java 9).

## Compability

Tabel berikut merangkum perbandingan antarmuka inti dan kelas implementasi populer di dalam *Java Collections Framework*:

| Antarmuka Inti | Kelas Implementasi | Mengizinkan Duplikat | Urutan Elemen | Keterangan Penggunaan |
| :--- | :--- | :--- | :--- | :--- |
| **`List`** | `ArrayList`, `LinkedList` | Ya | Terurut sesuai indeks | Cocok untuk menyimpan daftar data berurutan yang sering diakses atau dimodifikasi. |
| **`Set`** | `HashSet` | Tidak | Tidak terurut | Sangat cepat untuk pengecekan dan penyimpanan elemen unik. |
| **`Set`** | `TreeSet`, `LinkedHashSet` | Tidak | Terurut (alami / urutan masuk) | Cocok untuk data unik yang harus tetap tersusun rapi. |
| **`Map`** | `HashMap` | Kunci unik, nilai boleh sama | Tidak terurut | Pencarian data sangat cepat berdasarkan kunci (*key*). |
| **`Map`** | `TreeMap`, `LinkedHashMap` | Kunci unik, nilai boleh sama | Terurut (berdasarkan kunci / urutan masuk) | Cocok untuk pemetaan kunci-nilai yang memerlukan urutan tertentu. |

## Reference

- W3Schools. (2026). *Java Collections Framework*. W3Schools Online Web Tutorials. https://www.w3schools.com/java/java_collections.asp
