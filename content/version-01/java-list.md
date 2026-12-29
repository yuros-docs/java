---
date: 2026-12-29T20:30:00+07:00
title: "Java: List"
group: "Java"
sorts: 69
terms: "programming"
owner: "Shalwa Hilma"
description: "Penjelasan List dalam Java Collections Framework."
---

## General

`List` adalah interface dalam Java Collections Framework untuk menyimpan kumpulan data yang berurutan.

Ciri-ciri List:
- Elemen bisa diakses melalui indeks.
- Boleh terdapat data yang sama.
- Urutan data mengikuti urutan saat dimasukkan.

Karena berupa interface, List tidak bisa langsung dibuat menjadi objek. Class yang mengimplementasikannya antara lain:
- `ArrayList`: seperti array yang ukurannya bisa berubah dan cepat untuk mengakses elemen.
- `LinkedList`: seperti rangkaian gerbong kereta yang mudah disambungkan atau dilepas.

List cocok digunakan ketika urutan data penting, mungkin terdapat data yang sama, dan elemen ingin diakses melalui indeks.

## Attribute

Beberapa karakteristik List:
1. Elemen disimpan secara berurutan.
2. Elemen dapat diakses menggunakan indeks.
3. Memperbolehkan data yang sama.
4. Berupa interface sehingga membutuhkan class yang mengimplementasikannya.

### Method yang Sering Dipakai

| Method | Fungsi |
|---|---|
| `add()` | Menambah elemen di akhir List. |
| `get()` | Mengambil elemen pada posisi tertentu. |
| `set()` | Mengganti elemen pada posisi tertentu. |
| `remove()` | Menghapus elemen pada posisi tertentu. |
| `size()` | Menghitung jumlah elemen. |

### Perbedaan Array dan List

| Array | List |
|---|---|
| Ukuran tetap. | Ukuran bisa berubah. |
| Lebih cepat untuk data mentah. | Lebih fleksibel dan memiliki lebih banyak fitur. |
| Bukan bagian dari Collections Framework. | Bagian dari Collections Framework. |

## Example

### Code Snippet 1: Mendeklarasikan List

```java
import java.util.List;
import java.util.ArrayList;

public class Main {
    public static void main(String[] args) {
        List<String> buah = new ArrayList<>();
    }
}
```

Contoh tersebut menunjukkan bahwa List merupakan interface, sedangkan ArrayList adalah class yang digunakan untuk membuat objek.

### Code Snippet 2: Mengambil Elemen List

```java
import java.util.List;
import java.util.ArrayList;

public class Main {
    public static void main(String[] args) {
        List<String> buah = new ArrayList<>();

        buah.add("Apel");
        buah.add("Jeruk");
        buah.add("Mangga");

        System.out.println("Buah pertama: " + buah.get(0));
        System.out.println("Buah kedua: " + buah.get(1));
    }
}
```

**Output:**

```text
Buah pertama: Apel
Buah kedua: Jeruk
```

**Penjelasan:**

Method `get()` digunakan untuk mengambil elemen berdasarkan indeks. Indeks pertama dalam List dimulai dari 0.

### Code Snippet 3: Mengganti Elemen List

```java
import java.util.List;
import java.util.ArrayList;

public class Main {
    public static void main(String[] args) {
        List<String> buah = new ArrayList<>();

        buah.add("Apel");
        buah.add("Jeruk");
        buah.add("Mangga");

        buah.set(1, "Pisang");

        System.out.println(buah);
    }
}
```

**Output:**

```text
[Apel, Pisang, Mangga]
```

**Penjelasan:**

Method `set()` digunakan untuk mengganti elemen pada posisi tertentu. Pada contoh ini, elemen Jeruk diganti menjadi Pisang pada indeks 1.

### Code Snippet 4: Menghapus Elemen List

```java
import java.util.List;
import java.util.ArrayList;

public class Main {
    public static void main(String[] args) {
        List<String> buah = new ArrayList<>();

        buah.add("Apel");
        buah.add("Jeruk");
        buah.add("Mangga");

        buah.remove(1);

        System.out.println(buah);
    }
}
```

**Output:**

```text
[Apel, Mangga]
```

**Penjelasan:**

Method `remove()` digunakan untuk menghapus elemen berdasarkan indeks. Pada contoh ini, elemen Jeruk dihapus dari List.

### Code Snippet 5: Menghitung Jumlah Elemen List

```java
import java.util.List;
import java.util.ArrayList;

public class Main {
    public static void main(String[] args) {
        List<String> buah = new ArrayList<>();

        buah.add("Apel");
        buah.add("Jeruk");
        buah.add("Mangga");

        System.out.println("Jumlah elemen: " + buah.size());
    }
}
```

**Output:**

```text
Jumlah elemen: 3
```

**Penjelasan:**

Method `size()` digunakan untuk menghitung jumlah elemen yang tersimpan di dalam List. Pada contoh ini terdapat tiga elemen, yaitu Apel, Jeruk, dan Mangga.

## Security and Privacy

Beberapa hal yang perlu diperhatikan terkait keamanan dan privasi dalam penggunaan List di Java:

- **Validasi Data:** Pastikan data yang dimasukkan ke dalam List sesuai dengan kebutuhan program.
- **Perlindungan Data:** Hindari menyimpan informasi pribadi atau data sensitif tanpa perlindungan yang sesuai.
- **Kontrol Akses:** Batasi akses terhadap List apabila berisi data yang tidak boleh diubah oleh sembarang pengguna.
- **Pengelolaan Data:** Periksa data sebelum menghapus atau mengganti elemen agar tidak terjadi perubahan yang tidak diinginkan.

## Technical Summary

List merupakan interface dalam Java Collections Framework yang digunakan untuk menyimpan kumpulan data berurutan. List memungkinkan elemen diakses melalui indeks dan memperbolehkan data yang sama.

List memiliki beberapa method, seperti `add()`, `get()`, `set()`, `remove()`, dan `size()`.

## Spesifications

- Bahasa pemrograman: Java.
- Framework: Java Collections Framework.
- Jenis: Interface.
- Pengaksesan elemen: Menggunakan indeks.
- Urutan data: Sesuai urutan saat dimasukkan.
- Implementasi: ArrayList dan LinkedList.

## Compability

List dapat digunakan bersama class yang mengimplementasikannya.

| Class | Keterangan |
|---|---|
| ArrayList | Ukurannya dapat berubah dan cepat untuk mengakses elemen. |
| LinkedList | Memiliki struktur yang mudah disambungkan atau dilepas. |

## Reference

W3Schools. (n.d.). *Java List*. https://www.w3schools.com/java/java_list.asp
