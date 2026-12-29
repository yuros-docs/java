---
date: 2026-12-23T09:00:00+07:00
title: "Java Class Methods"
group: "Java"
sorts: 29
terms: "programing"
owner: Shanaya Maudy Ayunda
description: "Memahami method, parameter, return, dan cara memanggil method pada Java."
---

## General

Method pada Java adalah sekumpulan perintah yang ditulis di dalam class untuk menjalankan tugas tertentu. Method membantu program menjadi lebih teratur karena perintah dapat dikelompokkan dan dipanggil kembali ketika diperlukan.

Method dapat menerima data melalui parameter dan dapat mengembalikan hasil menggunakan `return`. Jika method tidak mengembalikan nilai, tipe kembalian ditulis `void`. Untuk menjalankan method non-static melalui object, gunakan nama object diikuti tanda titik (`.`) dan nama method. Method yang diberi `static` dapat dipanggil melalui class tanpa membuat object.

Nama method umumnya ditulis dengan huruf kecil pada awal kata, misalnya `tampilkanBuku()`. Saat memanggil method, tanda kurung tetap digunakan, meskipun method tidak memiliki parameter.

## Attribute

- `void`: method tidak mengembalikan nilai.
- `return`: mengirimkan hasil dari method.
- Parameter: variabel pada deklarasi method untuk menerima data.
- Argumen: nilai yang dikirim ketika method dipanggil.
- `static`: method menjadi milik class dan dapat dipanggil tanpa object.
- `public`: method dapat diakses dari luar class sesuai aturan akses.

## Example

### 1. Membuat dan Memanggil Method

Method sederhana digunakan untuk menampilkan informasi perpustakaan.

**Source Code**

```java
public class Main {
    static void informasiPerpustakaan() {
        System.out.println("Selamat Datang di Perpustakaan");
        System.out.println("Silakan mencari buku.");
    }

    public static void main(String[] args) {
        informasiPerpustakaan();
    }
}
```

**Output / Hasil:**

```text
Selamat Datang di Perpustakaan
Silakan mencari buku.
```

**Penjelasan:** `informasiPerpustakaan()` adalah method bertipe `void` karena hanya menjalankan perintah dan tidak mengembalikan nilai. Method dipanggil dari `main()`.
### 2. Method dengan Parameter

Parameter digunakan agar method dapat menerima informasi dari pemanggilnya.

**Source Code**

```java
public class Main {
    static void tampilkanBuku(String judul, int halaman) {
        System.out.println("Judul: " + judul);
        System.out.println("Halaman: " + halaman);
    }

    public static void main(String[] args) {
        tampilkanBuku("Bumi", 440);
    }
}
```

**Output / Hasil:**

```text
Judul: Bumi
Halaman: 440
```

**Penjelasan:** `judul` dan `halaman` adalah parameter. Nilai `"Bumi"` dan `440` merupakan argumen yang dikirim saat method dipanggil.
### 3. Method yang Mengembalikan Nilai

Method dapat mengolah data lalu mengembalikan hasil dengan `return`.

**Source Code**

```java
public class Main {
    static int hitungTotal(int harga, int jumlah) {
        return harga * jumlah;
    }

    public static void main(String[] args) {
        int total = hitungTotal(5000, 3);
        System.out.println(total);
    }
}
```

**Output / Hasil:**

```text
15000
```

**Penjelasan:** Method `hitungTotal()` bertipe `int`, sehingga harus mengembalikan nilai bilangan bulat. Hasil perkalian disimpan ke variabel `total`.
### 4. Memanggil Method melalui Object

Method non-static dipanggil menggunakan object dari class.

**Source Code**

```java
public class Main {
    void sapaAnggota() {
        System.out.println("Selamat datang, anggota!");
    }

    public static void main(String[] args) {
        Main aplikasi = new Main();
        aplikasi.sapaAnggota();
    }
}
```

**Output / Hasil:**

```text
Selamat datang, anggota!
```

**Penjelasan:** `sapaAnggota()` bukan method static. Karena itu, object `aplikasi` dibuat terlebih dahulu, lalu method dipanggil menggunakan `aplikasi.sapaAnggota()`.
### 5. Menggunakan Method Static

Method static dapat dipanggil langsung melalui nama class.

**Source Code**

```java
public class Main {
    static void tampilkanPesan() {
        System.out.println("Data berhasil ditampilkan");
    }

    public static void main(String[] args) {
        Main.tampilkanPesan();
    }
}
```

**Output / Hasil:**

```text
Data berhasil ditampilkan
```

**Penjelasan:** Method `tampilkanPesan()` diberi `static`, sehingga dapat dipanggil menggunakan nama class `Main` tanpa membuat object terlebih dahulu.

## Security and Privacy

Method dapat digunakan untuk mengatur bagaimana data dalam class dibaca atau diubah. Dengan menggunakan access modifier, method tertentu dapat dibatasi agar tidak bisa dipanggil secara langsung dari luar class. Hal ini berguna terutama jika method digunakan untuk mengelola data yang penting.

## Technical Summary

Method merupakan bagian dari class yang berisi perintah untuk menjalankan tugas tertentu. Method dapat menggunakan parameter untuk menerima data dan `return` untuk mengembalikan hasil. Method juga bisa dibuat dengan kata kunci `static`

## Spesifications

| Aspek | Keterangan |
| --- | --- |
| Teknologi | Java |
| Konsep | Method |
| Fungsi | Mengelompokkan perintah untuk menjalankan tugas tertentu. |
| Deklarasi method | Menggunakan nama method, tipe data, parameter, dan isi method. |
| Tipe method | Method dengan nilai kembalian dan method tanpa nilai kembalian (`void`). |
| Parameter | Digunakan untuk menerima data yang dikirim saat method dipanggil. |
| Return | Mengembalikan hasil dari method kepada pemanggil. |
| Static method | Method yang dapat dipanggil melalui nama class tanpa membuat object. |
| Non-static method | Method yang dipanggil melalui object dari class. |
| Access modifier | Mengatur tingkat akses method, seperti `public` dan `private`. |

## Compatibility

Method pada Java dapat digunakan bersama berbagai fitur dan konsep Java lainnya. Method juga dapat diterapkan dalam berbagai jenis aplikasi berbasis Java.

| Fitur Java | Hubungan dengan Method |
| --- | --- |
| Class | Method ditulis di dalam class sebagai bagian dari perilaku class. |
| Object | Object dapat digunakan untuk memanggil method non-static. |
| Parameter | Memungkinkan method menerima data dari pemanggil. |
| Return | Digunakan untuk mengembalikan hasil dari method. |
| Static | Memungkinkan method dipanggil melalui nama class tanpa membuat object. |
| Access Modifier | Mengatur hak akses terhadap method. |
| Main Method | Menjadi titik awal program Java dan dapat digunakan untuk memanggil method lain. |

## Reference

W3Schools Online Web Tutorials. (n.d.). W3Schools. Retrieved 27 December 2026, from https://www.w3schools.com/java/java_class_methods.asp


