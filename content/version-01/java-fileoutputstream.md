---
date: 2026-12-28T09:00:00+07:00
title: "Java File Output Stream "
group: "Java"
sorts: 61
terms: "programming"
owner: Mutiara Firsty Medinna
description: "Penjelasan dan contoh Java File Output Stream pada Java"
---

## General
### FileInputStream
- Untuk membaca data file sebagai byte. `read()` yaitu untuk mengembalikan -1 jika data sudah habis

## Attribute
- `read()`:	Membaca satu byte atau karakter
- `write()`: Menulis data
- `readLine()`:	Membaca satu baris
- `newLine()`: Membuat baris baru
- `flush()`: Mengosongkan buffer ke tujuan
- `try`: Mencoba untuk menjalankan kode
- `catch: Membenarkan yang error
- `close()`: Menutup stream


## Example
### FileInputStream
#### Code Snipet 1: Membaca satu byte
```
import java.io.*;

public class Main {
    public static void main(String[] args) throws IOException {
        try (FileWriter w = new FileWriter("in.txt")) {
            w.write("Java");
        }
        try (FileInputStream in = new FileInputStream("in.txt")) {
            System.out.println((char) in.read()); // J
        }
    }
}
```
#### Code Snipet 2: Membaca sampai file akhir
```
import java.io.*;

public class Main {
    public static void main(String[] args) throws IOException {
        try (FileWriter w = new FileWriter("in.txt")) {
            w.write("Halo dunia");
        }
        try (FileInputStream in = new FileInputStream("in.txt")) {
            int i;
            while ((i = in.read()) != -1) System.out.print((char) i);
        }
    }
}
```
#### Code Snipet 3: Membaca ke dalam array
```
import java.io.*;

public class Main {
    public static void main(String[] args) throws IOException {
        try (FileWriter w = new FileWriter("in.txt")) {
            w.write("Halo");
        }
        try (FileInputStream in = new FileInputStream("in.txt")) {
            byte[] data = new byte[100];
            int n = in.read(data);
            System.out.println(new String(data, 0, n));
        }
    }
}
```
#### Code Snipet 4: Menghitung jumlah byte
```
import java.io.*;

public class Main {
    public static void main(String[] args) throws IOException {
        try (FileWriter w = new FileWriter("in.txt")) {
            w.write("12345");
        }
        try (FileInputStream in = new FileInputStream("in.txt")) {
            System.out.println(in.readAllBytes().length); // 5
        }
    }
}
```
#### Code Snipet 5: Melewati beberapa byte
```
import java.io.*;

public class Main {
    public static void main(String[] args) throws IOException {
        try (FileWriter w = new FileWriter("in.txt")) {
            w.write("12345");
        }
        try (FileInputStream in = new FileInputStream("in.txt")) {
            System.out.println(in.readAllBytes().length); // 5
        }
    }
}
```
## Security and Privacy
- Jangan memakai nama file dari pengguna tanpa diperiksa terlebih dahulu.
- Jangan menyimpan kata sandi di file teks biasa.

## Technical Summary
- `try-with-resources` yaitu untuk menutup stream secara otomatis.
- Gunakan byte stream untuk data biner dan character stream untuk teks.

## Spesifications
- Bahasa: Java 9 atau lebih baru
- Paket: `java.io`

## Compability
Teknologi | Keterangan | 
| --- | --- | 
| Windows, macOS, Linux | Didukung melalui JVM| 
| Compiler online | Akses file bisa dibatasi | 


## Reference
- W3Schools. (n.d.). Java FileInputStream. https://www.w3schools.com/java/java_fileinputstream.asp




