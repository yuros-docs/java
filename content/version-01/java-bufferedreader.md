---
date: 2026-12-28 T09:00:00+07:00
title: "Java BufferedReader"
group: "Java"
sorts: 63
terms: "programming"
owner: Mutiara Firsty Medinna
description: "Penjelasan dan contoh BufferedReader pada Java"
---

## General
### BufferedReader
- Yaitu untuk membaca teks dengan buffer secara lebih cepat, dan bisa membaca perbaris dengan `readLine(), biasanya dipasangkan dengan `FileReader`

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

### BufferedReader
#### Code Snipet 1: Membaca 1 baris
```
import java.io.*;

public class Main {
    public static void main(String[] args) throws IOException {
        try (FileWriter w = new FileWriter("br.txt")) {
            w.write("Baris satu");
        }
        try (BufferedReader br = new BufferedReader(new FileReader("br.txt"))) {
            System.out.println(br.readLine());
        }
    }
}
```
#### Code Snipet 2: Membaca semua baris
```
import java.io.*;

public class Main {
    public static void main(String[] args) throws IOException {
        try (FileWriter w = new FileWriter("br.txt")) {
            w.write("A\nB\nC");
        }
        try (BufferedReader br = new BufferedReader(new FileReader("br.txt"))) {
            String line;
            while ((line = br.readLine()) != null) System.out.println(line);
        }
    }
}
```
#### Code Snipet 3: Menghitung jumlah baris
```
import java.io.*;

public class Main {
    public static void main(String[] args) throws IOException {
        try (FileWriter w = new FileWriter("br.txt")) {
            w.write("A\nB\nC");
        }
        try (BufferedReader br = new BufferedReader(new FileReader("br.txt"))) {
            System.out.println(br.lines().count()); // 3
        }
    }
}
```
#### Code Snipet 4: Membaca satu karakter
```
import java.io.*;

public class Main {
    public static void main(String[] args) throws IOException {
        try (FileWriter w = new FileWriter("br.txt")) {
            w.write("Java");
        }
        try (BufferedReader br = new BufferedReader(new FileReader("br.txt"))) {
            System.out.println((char) br.read()); // J
        }
    }
}
```
#### Code Snipet 5: Membaca input keyboard
```
import java.io.*;

public class Main {
    public static void main(String[] args) throws IOException {
        BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
        System.out.print("Nama: ");
        System.out.println("Halo " + br.readLine());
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
- W3Schools. (n.d.). Java BufferedReader. https://www.w3schools.com/java/java_bufferedreader.asp






