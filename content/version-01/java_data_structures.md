---
date: 2026-12-29T09:00:00+07:00
title: "Java Data Structures"
group: "Java"
sorts: 123
terms: "programming"
owner: Dimas Adikara Syamsuddin
description: "Penjelasan dan contoh dari Java Data Structures."
---

## General

**Struktur Data (*Data Structures*)** adalah cara untuk menyimpan dan mengatur kumpulan data agar dapat digunakan, dicari, serta dimodifikasi secara efisien. Salah satu contoh struktur data paling dasar di Java adalah *array*, yang memungkinkan kita menyimpan banyak nilai di dalam satu variabel tunggal.

Selain *array* standar yang ukurannya tetap, Java menyediakan berbagai struktur data bawaan yang lebih fleksibel di dalam paket **`java.util`** (bagian dari *Java Collections Framework*). Setiap jenis struktur data dirancang untuk menangani kebutuhan pengelolaan data yang berbeda-beda, seperti daftar yang ukurannya dapat berubah dinamis, kumpulan data unik tanpa duplikat, hingga penyimpanan data berbasis pasangan kunci dan nilai (*key-value pairs*).

## Attribute

Beberapa struktur data utama dan alat bantu yang paling sering digunakan di Java meliputi:

* **`ArrayList`:** Daftar berbentuk *array* yang ukurannya dapat bertambah atau berkurang secara otomatis (*resizable*). Elemen di dalamnya tersimpan secara berurutan dan dapat diakses menggunakan indeks angka.
* **`HashSet`:** Kumpulan data yang menjamin setiap elemennya bersifat **unik**. Jika ada nilai yang sama dimasukkan lebih dari satu kali, duplikat tersebut akan otomatis diabaikan.
* **`HashMap`:** Struktur data yang menyimpan informasi dalam bentuk pasangan **kunci dan nilai (*key-value*)**. Sangat ideal untuk pencarian data secara cepat berdasarkan kunci tertentu (misalnya mencari nomor telepon berdasarkan nama).
* **`Iterator`:** Objek yang digunakan untuk menelusuri (*looping*) elemen satu per satu di dalam koleksi data seperti `ArrayList` atau `HashSet`, sekaligus memungkinkan penghapusan elemen secara aman saat perulangan berlangsung.

## Example

Berikut adalah lima contoh implementasi struktur data di Java yang sederhana dengan skenario yang berbeda-beda.

### code snipet 1

**Menyimpan Daftar Buah dengan `ArrayList`**

```java
import java.util.ArrayList;

public class ContohArrayList {
    public static void main(String[] args) {
        ArrayList<String> buah = new ArrayList<String>();
        buah.add("Apel");
        buah.add("Mangga");
        buah.add("Jeruk");

        System.out.println("Daftar buah: " + buah);
        System.out.println("Buah pertama: " + buah.get(0));
    }
}
```

### code snipet 2

**Menyimpan Data Unik dengan `HashSet`**

```java
import java.util.HashSet;

public class ContohHashSet {
    public static void main(String[] args) {
        HashSet<String> hobi = new HashSet<String>();
        hobi.add("Membaca");
        hobi.add("Berenang");
        hobi.add("Membaca"); // Duplikat akan diabaikan

        System.out.println("Hobi unik: " + hobi);
    }
}
```

### code snipet 3

**Menyimpan Pasangan Kunci dan Nilai dengan `HashMap`**

```java
import java.util.HashMap;

public class ContohHashMap {
    public static void main(String[] args) {
        HashMap<String, Integer> hargaMenu = new HashMap<String, Integer>();
        hargaMenu.put("Nasi Goreng", 20000);
        hargaMenu.put("Es Teh", 5000);
        hargaMenu.put("Mie Ayam", 15000);

        System.out.println("Harga Nasi Goreng: Rp" + hargaMenu.get("Nasi Goreng"));
    }
}
```

### code snipet 4

**Menelusuri Elemen Koleksi dengan `Iterator`**

```java
import java.util.ArrayList;
import java.util.Iterator;

public class ContohIterator {
    public static void main(String[] args) {
        ArrayList<String> warna = new ArrayList<String>();
        warna.add("Merah");
        warna.add("Biru");
        warna.add("Hijau");

        Iterator<String> it = warna.iterator();
        while (it.hasNext()) {
            System.out.println(it.next());
        }
    }
}
```

### code snipet 5

**Menambah dan Mengambil Data di Awal/Akhir dengan `LinkedList`**

```java
import java.util.LinkedList;

public class ContohLinkedList {
    public static void main(String[] args) {
        LinkedList<String> antrean = new LinkedList<String>();
        antrean.add("Budi");
        antrean.add("Siti");
        antrean.addFirst("Andi");

        System.out.println("Antrean saat ini: " + antrean);
        System.out.println("Urutan pertama: " + antrean.getFirst());
    }
}
```

## Security and Privacy

Penggunaan struktur data di Java juga berkaitan dengan aspek keamanan dan integritas data aplikasi:

* **Keamanan Tipe Data (*Type Safety*):** Selalu gunakan *Generics* (seperti `ArrayList<String>` atau `HashMap<String, Integer>`) agar kompilator dapat mencegah masuknya tipe data yang salah sebelum program dijalankan.
* **Perlindungan Data Sensitif:** Hindari mencetak seluruh isi struktur data (misalnya `System.out.println(dataPengguna)`) ke dalam *log* produksi apabila koleksi tersebut menyimpan informasi sensitif seperti kata sandi, token, atau data pribadi pengguna.
* **Keamanan Konkurensi (*Thread Safety*):** Struktur data standar seperti `ArrayList`, `HashSet`, dan `HashMap` tidak bersifat *thread-safe*. Pada aplikasi *multi-threaded*, gunakan alternatif yang aman seperti `ConcurrentHashMap` atau `Collections.synchronizedList()` untuk mencegah kerusakan data (*race condition*).

## Technical Summary

Secara teknis, seluruh struktur data modern di Java dibangun di atas **Java Collections Framework (JCF)** dalam paket `java.util`.

1. **Penyimpanan Objek:** Koleksi Java hanya dapat menyimpan objek (*reference types*), bukan tipe data primitif secara langsung. Oleh karena itu, tipe primitif seperti `int` atau `double` harus dibungkus menggunakan *Wrapper Class* (`Integer`, `Double`).
2. **Kompleksitas Waktu:** Pemilihan struktur data sangat memengaruhi performa. `ArrayList` unggul dalam akses acak berdasarkan indeks ($O(1)$), sedangkan `HashSet` dan `HashMap` menggunakan tabel hash (*hashing*) untuk pencarian, penambahan, dan penghapusan data dengan rata-rata waktu konstan ($O(1)$).

## Spesifications

* **Kategori Teknologi:** Struktur Data & *Java Collections Framework* (JCF).
* **Paket Inti:** `java.util`.
* **Antarmuka Utama (*Interfaces*):** `List`, `Set`, `Map`, `Queue`, dan `Iterator`.
* **Implementasi Populer:** `ArrayList`, `LinkedList`, `HashSet`, `TreeSet`, `HashMap`, dan `TreeMap`.
* **Fitur Bahasa Pendukung:** *Generics* (diperkenalkan sejak Java 5) dan *Autoboxing/Unboxing* untuk konversi otomatis antara tipe primitif dan *Wrapper Class*.

## Compability

Tabel berikut merangkum perbandingan karakteristik dan kompatibilitas struktur data utama di Java:

| Struktur Data | Paket | Menyimpan Duplikat | Menjaga Urutan | Keterangan Penggunaan |
| :--- | :--- | :--- | :--- | :--- |
| **`ArrayList`** | `java.util` | Ya | Ya (berdasarkan indeks) | Ideal untuk daftar dinamis yang sering diakses berdasarkan posisi indeks. |
| **`LinkedList`** | `java.util` | Ya | Ya (berdasarkan urutan masuk) | Efisien untuk sering menambah atau menghapus elemen di awal maupun akhir daftar. |
| **`HashSet`** | `java.util` | Tidak | Tidak | Ideal untuk menyimpan kumpulan data unik dan pengecekan keberadaan data secara cepat. |
| **`HashMap`** | `java.util` | Kunci unik (nilai boleh sama) | Tidak | Ideal untuk memetakan pasangan kunci-nilai (*key-value*) dengan pencarian cepat. |
| **`Iterator`** | `java.util` | Mengikuti koleksi | Mengikuti koleksi | Digunakan untuk menelusuri dan menghapus elemen secara aman di berbagai koleksi. |

## Reference

- W3Schools. (2026). *Java Data Structures*. W3Schools Online Web Tutorials. https://www.w3schools.com/java/java_data_structures.asp
