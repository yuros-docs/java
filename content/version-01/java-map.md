---
date: 2026-12-28T10:13:00+07:00
title: "Java Map (HashMap, TreeMap, LinkedHashMap)"
group: "Java Collections"
sorts: 56
terms: "programing"
owner: Muhamad Rayhan Athallah
description: "Dokumentasi lengkap mengenai antarmuka Map di Java beserta implementasi utamanya yaitu HashMap, TreeMap, dan LinkedHashMap berdasarkan referensi W3Schools."
---

## General
Dalam Java Collections Framework, antarmuka `Map` digunakan untuk menyimpan data dalam pasangan **key/value** (kunci/nilai). Setiap *key* bersifat unik dan digunakan untuk mengakses *value* yang terkait dengannya. Berbeda dengan `List` atau `Set` yang mewarisi antarmuka `Collection`, `Map` adalah antarmuka terpisah yang tetap menjadi bagian dari paket `java.util`.

Tiga kelas implementasi utama dari `Map` yang paling umum digunakan di Java adalah:
1. **HashMap**: Menyimpan item dalam pasangan key/value tanpa jaminan urutan tertentu. Ini adalah implementasi yang paling cepat dan paling sering digunakan.
2. **TreeMap**: Menyimpan pasangan key/value dalam urutan yang terurut (*sorted*) berdasarkan urutan alami dari *key* (misalnya alfabetis atau numerik) atau menggunakan `Comparator` khusus.
3. **LinkedHashMap**: Menyimpan pasangan key/value sambil mempertahankan urutan penyisipan (*insertion order*).

## Attribute
Berikut adalah metode (*method*) dan karakteristik utama yang dimiliki oleh `HashMap`, `TreeMap`, dan `LinkedHashMap`:

- **`put(key, value)`**: Menambahkan pasangan key/value ke dalam map. Jika *key* sudah ada, nilai lama akan ditimpa dengan nilai yang baru.
- **`get(key)`**: Mengembalikan nilai (*value*) yang terkait dengan *key* tertentu, atau `null` jika *key* tidak ditemukan.
- **`remove(key)`**: Menghapus pasangan key/value berdasarkan *key* yang ditentukan.
- **`clear()`**: Menghapus semua item dari dalam map.
- **`size()`**: Mengembalikan jumlah pasangan key/value yang ada di dalam map.
- **`keySet()`**: Mengembalikan kumpulan (`Set`) dari seluruh *key* yang ada di dalam map.
- **`values()`**: Mengembalikan kumpulan (`Collection`) dari seluruh *value* yang ada di dalam map.
- **`containsKey(key)`**: Mengembalikan nilai boolean (`true`/`false`) untuk memeriksa apakah *key* tertentu ada di dalam map.
- **`containsValue(value)`**: Mengembalikan nilai boolean (`true`/`false`) untuk memeriksa apakah *value* tertentu ada di dalam map.

## Example

Berikut adalah contoh implementasi kode untuk `HashMap`, `TreeMap`, dan `LinkedHashMap` dalam bahasa Java:

### code snipet 1: Membuat dan Menambahkan Item pada HashMap
```java
import java.util.HashMap;

public class Main {
  public static void main(String[] args) {
    // Membuat objek HashMap bernama capitalCities
    HashMap<String, String> capitalCities = new HashMap<String, String>();

    // Menambahkan key dan value (Negara, Ibu Kota)
    capitalCities.put("England", "London");
    capitalCities.put("India", "New Delhi");
    capitalCities.put("Austria", "Wien");
    capitalCities.put("Norway", "Oslo");
    capitalCities.put("USA", "Washington DC");

    System.out.println(capitalCities);
  }
}
```

### code snipet 2: Mengakses dan Menghapus Item pada HashMap
```java
import java.util.HashMap;

public class Main {
  public static void main(String[] args) {
    HashMap<String, String> capitalCities = new HashMap<String, String>();
    capitalCities.put("England", "London");
    capitalCities.put("Germany", "Berlin");
    capitalCities.put("Norway", "Oslo");

    // Mengakses item berdasarkan key
    System.out.println(capitalCities.get("England")); // Output: London

    // Menghapus item berdasarkan key
    capitalCities.remove("Germany");

    // Menampilkan ukuran HashMap
    System.out.println(capitalCities.size()); // Output: 2
  }
}
```

### code snipet 3: Melakukan Iterasi (Loop) pada Map
```java
import java.util.HashMap;

public class Main {
  public static void main(String[] args) {
    HashMap<String, String> capitalCities = new HashMap<String, String>();
    capitalCities.put("England", "London");
    capitalCities.put("Indonesia", "Jakarta");
    capitalCities.put("Japan", "Tokyo");

    // Loop menggunakan keySet() untuk mencetak key dan value
    for (String i : capitalCities.keySet()) {
      System.out.println("key: " + i + " value: " + capitalCities.get(i));
    }
  }
}
```

### code snipet 4: Menyimpan Data Secara Terurut dengan TreeMap
```java
import java.util.TreeMap;

public class Main {
  public static void main(String[] args) {
    TreeMap<String, String> capitalCities = new TreeMap<>();
    capitalCities.put("England", "London");
    capitalCities.put("India", "New Delhi");
    capitalCities.put("Austria", "Wien");
    capitalCities.put("Norway", "Oslo");
    capitalCities.put("USA", "Washington DC");

    // Output akan terurut secara alfabetis berdasarkan key
    System.out.println(capitalCities);
  }
}
```

### code snipet 5: Mempertahankan Urutan Input dengan LinkedHashMap
```java
import java.util.LinkedHashMap;

public class Main {
  public static void main(String[] args) {
    LinkedHashMap<String, String> capitalCities = new LinkedHashMap<>();
    capitalCities.put("England", "London");
    capitalCities.put("India", "New Delhi");
    capitalCities.put("Austria", "Wien");
    capitalCities.put("Norway", "Oslo");
    capitalCities.put("USA", "Washington DC");

    // Output akan sesuai dengan urutan saat data dimasukkan
    System.out.println(capitalCities);
  }
}
```

## Security and Privacy

Penggunaan `HashMap`, `TreeMap`, dan `LinkedHashMap` melibatkan beberapa aspek keamanan dan privasi data yang perlu diperhatikan saat mengembangkan aplikasi:

- **Keamanan Thread (*Thread-Safety*) & Kondisi Balapan (*Race Condition*)**: Ketiga implementasi ini **tidak disinkronkan (*non-synchronized*)**. Jika diakses dan dimodifikasi secara bersamaan oleh banyak *thread* tanpa sinkronisasi eksternal (seperti `Collections.synchronizedMap()`), dapat terjadi kerusakan data, *infinite loop* (pada versi Java lama), atau `ConcurrentModificationException`. Untuk lingkungan *multi-threading*, gunakan `ConcurrentHashMap`.
- **Serangan Hash Collision (HashDoS)**: Pada `HashMap` dan `LinkedHashMap`, penyerang dapat mengirimkan banyak *key* yang sengaja dirancang menghasilkan nilai `hashCode()` yang sama untuk menurunkan performa aplikasi. Sejak Java 8, JVM memitigasi risiko ini dengan mengubah struktur *bucket* dari *linked list* menjadi *Red-Black Tree* jika jumlah tabrakan melebihi ambang batas (*treeify threshold* = 8).
- **Perlindungan Data Sensitif dalam Memori**: Hindari menyimpan informasi sensitif (seperti kata sandi dalam bentuk *plain text*, token autentikasi, atau PII) secara langsung sebagai *key* atau *value* yang bertahan lama di memori tanpa enkripsi. Selain itu, hindari mencetak seluruh isi objek `Map` langsung ke *log* aplikasi karena berisiko membocorkan data rahasia.
- **Risiko `NullPointerException`**: Menyisipkan *key* bernilai `null` ke dalam `TreeMap` akan memicu `NullPointerException` saat proses pengurutan. Pastikan validasi input dilakukan sebelum data masuk ke dalam struktur `Map`.

## Technical Summary

Secara arsitektural, ketiga kelas ini memiliki mekanisme internal yang berbeda untuk mengelola memori dan pencarian data:

- **HashMap**: Menggunakan struktur data **Hash Table** (array dari *bucket*). Posisi penyimpanan ditentukan berdasarkan hasil `hashCode()` dari *key*. Sejak Java 8, jika terjadi tabrakan *hash* yang tinggi dalam satu *bucket*, struktur akan bertransisi otomatis dari *linked list* ke *balanced binary tree* untuk menjaga kompleksitas waktu terburuk di $O(\log n)$.
- **LinkedHashMap**: Merupakan subkelas dari `HashMap` yang menambahkan **doubly-linked list** untuk menghubungkan semua entri. Hal ini memungkinkan iterasi mengikuti urutan penyisipan (*insertion order*) atau urutan akses (*access order* jika diaktifkan, berguna untuk membangun *LRU Cache*).
- **TreeMap**: Mengimplementasikan antarmuka `NavigableMap` dan `SortedMap` menggunakan struktur data **Red-Black Tree** (*self-balancing binary search tree*). Hal ini menjamin operasi dasar (`get`, `put`, `remove`, `containsKey`) selalu berjalan dalam waktu logaritmik $O(\log n)$.
- **Mekanisme Iterator**: Seluruh iterator yang dihasilkan oleh `keySet()`, `values()`, dan `entrySet()` bersifat **fail-fast**, artinya akan langsung melempar `ConcurrentModificationException` jika struktur *map* dimodifikasi secara langsung saat iterasi sedang berlangsung (selain melalui metode `remove()` milik iterator itu sendiri).

## Spesifications

Berikut adalah spesifikasi teknis standar dari ketiga implementasi `Map` dalam Java Collections Framework:

- **Paket (*Package*)**: `java.util`
- **Antarmuka Utama (*Superinterfaces*)**: `Map<K,V>` (untuk ketiganya); `SortedMap<K,V>` dan `NavigableMap<K,V>` (khusus `TreeMap`)
- **Dukungan Generics**: Ya, menggunakan parameter tipe `<K, V>` (*Key*, *Value*) yang wajib berupa *reference type* (bukan tipe data primitif seperti `int`, melainkan `Integer`)
- **Kapasitas Awal & Load Factor Default**:
  - `HashMap` & `LinkedHashMap`: Kapasitas awal default `16`, *load factor* default `0.75` (kapasitas akan digandakan saat ukuran melebihi 75% dari kapasitas saat ini)
  - `TreeMap`: Tidak menggunakan kapasitas awal tetap maupun *load factor* karena ukuran pohon bertambah secara dinamis sesuai jumlah node
- **Serialisasi**: Ketiga kelas mengimplementasikan antarmuka `Serializable` dan `Cloneable`
- **Sinkronisasi**: Tidak disinkronkan (*Not Thread-Safe*)

## Compability

Tabel berikut menjelaskan perbandingan karakteristik dan kompatibilitas dari ketiga implementasi `Map` di Java:

| Implementasi | Urutan Elemen | Dukungan `null` Key | Dukungan `null` Value | Kompleksitas Waktu (Get/Put) | Ketersediaan Versi Java |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **HashMap** | Tidak berurutan (*Unordered*) | Ya (Maks. 1 `null` key) | Ya (Banyak `null` value) | $O(1)$ rata-rata | Java 1.2+ |
| **TreeMap** | Terurut berdasarkan *key* (*Sorted*) | Tidak (Melempar `NullPointerException`) | Ya (Banyak `null` value) | $O(\log n)$ | Java 1.2+ |
| **LinkedHashMap** | Sesuai urutan penyisipan (*Insertion order*) | Ya (Maks. 1 `null` key) | Ya (Banyak `null` value) | $O(1)$ rata-rata | Java 1.4+ |

## Reference

- Oracle. (n.d.). *Class HashMap<K,V>*. Java Platform SE Documentation. Retrieved December 30, 2026, from https://docs.oracle.com/javase/8/docs/api/java/util/HashMap.html
- W3Schools. (n.d.). *Java HashMap, TreeMap, and LinkedHashMap*. Retrieved December 28, 2026, from https://www.w3schools.com/java/java_map.asp
-
