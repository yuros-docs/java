---
date: 2026-12-28T09:00:00+07:00
title: "Java I/O Streams"
group: "Java"
sorts: 61
terms: "programming"
owner: Mutiara Firsty Medinna
description: "Penjelasan dan contoh I/O Streams pada Java"
---

## General
### I/O Streams
- I/O Streams (Input/Output) dipakai untuk membaca dan menulis data. Beda dengan file yang hanya mengurus informasi dari file, stream membaca dan menulis isinya. Ada 2 jenis stream: byte stream unutuk data biner dan character stream untuk teks.
  
### Syntax Java I/O Streams
```
```
## Attribute
Class | Jenis | Fungsi
| --- | --- | --- |
| FileInputStream	| Byte| Membaca byte
| FileOutputStream | Byte |	Menulis byte
| BufferedReader| Character| Membaca teks
| BufferedWriter| Character |	Menulis teks

## Example

### I/O Streams
#### Code Snipet 1: Menulis byte ke file
```
import java.io.FileOutputStream;
import java.io.IOException;

public class Main {
  public static void main(String[] args) {
    try (FileOutputStream output = new FileOutputStream("filename.txt")) {
      output.write("Halo Java".getBytes());
    } catch (IOException e) {
      System.out.println("Error writing file.");
    }
  }
}
```
#### Code Snipet 2: Membaca byte dari file
```
import java.io.FileInputStream;
import java.io.IOException;

public class Main {
  public static void main(String[] args) {
    try (FileInputStream input = new FileInputStream("filename.txt")) {
      int i;
      while ((i = input.read()) != -1) {
        System.out.print((char) i);
      }
    } catch (IOException e) {
      System.out.println("Error reading file.");
    }
  }
}
```
#### Code Snipet 3: Menulis teks dengan BufferedWriter
```
import java.io.BufferedWriter;
import java.io.FileWriter;
import java.io.IOException;

public class Main {
  public static void main(String[] args) {
    try (BufferedWriter writer = new BufferedWriter(new FileWriter("catatan.txt"))) {
      writer.write("Baris pertama");
      writer.newLine();
      writer.write("Baris kedua");
    } catch (IOException e) {
      System.out.println("Error writing file.");
    }
  }
}
```
#### Code Snipet 4: Membaca teks dengan BufferedReader
```
import java.io.BufferedReader;
import java.io.FileReader;
import java.io.IOException;

public class Main {
  public static void main(String[] args) {
    try (BufferedReader reader = new BufferedReader(new FileReader("catatan.txt"))) {
      String line;
      while ((line = reader.readLine()) != null) {
        System.out.println(line);
      }
    } catch (IOException e) {
      System.out.println("Error reading file.");
    }
  }
}
```
#### Code Snipet 5: Pembanding, class file hanya melihat informasi file
```
import java.io.File;

public class Main {
  public static void main(String[] args) {
    File file = new File("catatan.txt");
    System.out.println("Ada: " + file.exists());
    System.out.println("Nama: " + file.getName());
    System.out.println("Ukuran: " + file.length() + " byte");
  }
}
```

## Security and Privacy
- Jangan memakai nama file dari pengguna tanpa diperiksa terlebih dahulu.


## Technical Summary
- `try-with-resources` yaitu untuk menutup stream secara otomatis.


## Spesifications
- Paket: `java.io`

## Compability
Teknologi | Keterangan | 
| --- | --- | 
| Windows, macOS, Linux | Didukung melalui JVM| 


## Reference
- W3Schools. (n.d.). Java I/O streams. https://www.w3schools.com/java/java_io_streams.asp



