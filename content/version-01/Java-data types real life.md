---
date: 2026-12-29T09:00:00+07:00
title: Java data types reallife
group: Java
sorts: 7
terms: proggramming
owner: Fiona Ardelia Syafa
description: Penjelasan mengenai penerapan berbagai tipe data java dalam kehidupan sehari-hari
---

## General

Dalam kehidupan sehari-hari, penggunaan tipe data disesuaikan dengan informasi.

**Contoh kode:**

```java
public class DataOrang {
    public static void main(String[] args) {
        String nama = "Andi";
        int umur = 20;
        double tinggi = 170.5;
        char nilai = 'A';
        boolean aktif = true;
        System.out.println("Nama: " + nama);
        System.out.println("Umur: " + umur);
        System.out.println("Tinggi: " + tinggi);
        System.out.println("Nilai: " + nilai);
        System.out.println("Status Aktif: " + aktif);
    }
}
```

**Hasil output:**

```text
Nama: Andi
Umur: 20
Tinggi: 170.5
Nilai: A
Status Aktif: true
```

Dari contoh tersebut, satu program dapat menggunakan beberapa tipe data sekaligus sesuai kebutuhan informasi yang disimpan.

## Attribute

- **int:** nyimpen jumlah barang.
- **float:** nyimpen harga dan total biaya.
- **char:** nyimpen simbol mata uang.
- **variable:** tempat buat nyimpen nilai.
- **calculation:** proses perhitungan menggunakan nilai variabel.

## Example

### Code Snipet 1

**Menghitung total biaya**

```java
public class Main {
    public static void main(String[] args) {
        int items = 50;
        float costPerItem = 9.99f;
        float totalCost = items * costPerItem;
        char currency = '$';
        System.out.println("Number of items: " + items);
        System.out.println("Cost per item: " + costPerItem + currency);
        System.out.println("Total cost = " + totalCost + currency);
    }
}
```

### Code Snipet 2

**Menghitung total buku**

```java
public class Main {
    public static void main(String[] args) {
        int jumlahBuku = 5;
        double hargaBuku = 25000;
        double total = jumlahBuku * hargaBuku;
        System.out.println("Jumlah buku: " + jumlahBuku);
        System.out.println("Harga buku: " + hargaBuku);
        System.out.println("Total: " + total);
    }
}
```

### Code Snipet 3

**Data mahasiswa**

```java
public class Main {
    public static void main(String[] args) {
        String nama = "Andi";
        int umur = 20;
        char kelas = 'A';
        System.out.println("Nama: " + nama);
        System.out.println("Umur: " + umur);
        System.out.println("Kelas: " + kelas);
    }
}
```

### Code Snipet 4

**Menghitung luas persegi panjang**

```java
public class Main {
    public static void main(String[] args) {
        double panjang = 10.5;
        double lebar = 5.0;
        double luas = panjang * lebar;
        System.out.println("Panjang: " + panjang);
        System.out.println("Lebar: " + lebar);
        System.out.println("Luas: " + luas);
    }
}
```

### Code Snipet 5

**Status pembayaran**

```java
public class Main {
    public static void main(String[] args) {
        String nama = "Rina";
        double tagihan = 150000;
        boolean sudahBayar = true;
        System.out.println("Nama: " + nama);
        System.out.println("Tagihan: " + tagihan);
        System.out.println("Sudah bayar: " + sudahBayar);
    }
}
```

## Security and Privacy

Ada beberapa hal penerapan tipe data dalam kehidupan nyata yang perlu diperhatikan keamanan informasinya:

1. data pribadi kaya nama dan informasi pengguna ga boleh ditampilkan sembarangan.
2. informasi pembayaran harus dikelola dengan aman.
3. niali yang dimasukin pengguna harus diperiksa sebelum ngelakuin perhitungan.

## Technical Summary

tipe data java bisa digunakan secara bersaman buat nyelesaiin permasalahan sederhana dalam kehidupan sehari-hari.

## Spesifications
tidak ditemukan

## Compatibility
| No. | Penerapan tipe data Java dalam kehidupan sehari-hari bisa dikembangkan bareng |
|---|---|
| 1. | Java Operators |
| 2. | Java Conditions |
| 3. | Java Scanner |
| 4. | Java Arrays |
| 5. | Java Classes |

## Reference

W3Schools. (n.d.). *Java Data Types Real-Life Example*. Retrieved December 27, 2026, from https://www.w3schools.com/java/java_data_types_reallife.asp
