---
date: 2026-12-28 T09:00:00+07:00
title: "Java BufferedWriters"
group: "Java"
sorts: 64
terms: "programming"
owner: Mutiara Firsty Medinna
description: "Penjelasan dan contoh BufferedWriters pada Java"
---

## General

### BufferedWriter
- Untuk menulis teks dengan buffer. `newLine()` membuat baris baru, biasanya dipasangkan dengan `FileWriter`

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

### BufferedWriter
#### Code Snipet 1: Menulis teks
```
import java.io.*;

public class Main {
    public static void main(String[] args) throws IOException {
        try (BufferedWriter bw = new BufferedWriter(new FileWriter("bw.txt"))) {
            bw.write("Halo");
        }
    }
}
```
#### Code Snipet 2: Menulis beberapa baris dengan `newLine()`
```
import java.io.*;

public class Main {
    public static void main(String[] args) throws IOException {
        try (BufferedWriter bw = new BufferedWriter(new FileWriter("bw.txt"))) {
            bw.write("Baris satu");
            bw.newLine();
            bw.write("Baris dua");
        }
    }
}
```
#### Code Snipet 3: Menambahkan isi
```
import java.io.*;

public class Main {
    public static void main(String[] args) throws IOException {
        try (BufferedWriter bw = new BufferedWriter(new FileWriter("bw.txt", true))) {
            bw.newLine();
            bw.write("Baris tambahan");
        }
    }
}
```
#### Code Snipet 4: Menulis isi array
```
import java.io.*;

public class Main {
    public static void main(String[] args) throws IOException {
        String[] buah = {"Apel", "Mangga"};
        try (BufferedWriter bw = new BufferedWriter(new FileWriter("buah.txt"))) {
            for (String b : buah) {
                bw.write(b);
                bw.newLine();
            }
        }
    }
}
```
#### Code Snipet 5: Memakai flush() untuk mengosongkan buffer ke tujuan
```
import java.io.*;

public class Main {
    public static void main(String[] args) throws IOException {
        try (BufferedWriter bw = new BufferedWriter(new FileWriter("bw.txt"))) {
            bw.write("Disimpan sekarang");
            bw.flush(); // isi buffer langsung ditulis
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
- W3Schools. (n.d.). Java BufferedWriter methods. https://www.w3schools.com/java/java_ref_bufferedwriter.asp





