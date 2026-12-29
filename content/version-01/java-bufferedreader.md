---
date: 2026-12-28 T09:00:00+07:00
title: "Java Buffered Reader"
group: "Java"
sorts: 64
terms: "programming"
owner: Mutiara Firsty Medinna
description: "Penjelasan dan contoh Buffered Reader"
---

## General

### BufferedReader
- Yaitu BufferedReader membuat pembacaan file teks lebih cepat dengan memakai buffer di memori, dan bisa membaca per baris dengan readLine(). Biasanya digabung dengan FileReader yang bertugas membuka file.

## Attribute
- `readLine()`:	Membaca satu baris, hasilnya null jika habis
- `read()`:	Membaca satu karakter, hasilnya -1 jika habis
- `lines()`:	Mengambil semua baris sebagai stream
- `close()`:	Menutup stream

## Example

### BufferedReader
#### Code Snipet 1: Membaca teks baris perbaris
```
import java.io.BufferedReader;
import java.io.FileReader;
import java.io.IOException;

public class Main {
  public static void main(String[] args) {
    try (BufferedReader br = new BufferedReader(new FileReader("filename.txt"))) {
      String line;
      while ((line = br.readLine()) != null) {
        System.out.println(line);
      }
    } catch (IOException e) {
      System.out.println("Error reading file.");
    }
  }
}
```
#### Code Snipet 2: Membaca baris pertama saja
```
iimport java.io.BufferedReader;
import java.io.FileReader;
import java.io.IOException;

public class Main {
  public static void main(String[] args) {
    try (BufferedReader br = new BufferedReader(new FileReader("filename.txt"))) {
      System.out.println(br.readLine());
    } catch (IOException e) {
      System.out.println("Error reading file.");
    }
  }
}
```
#### Code Snipet 3: Menghitung jumlah baris
```
import java.io.BufferedReader;
import java.io.FileReader;
import java.io.IOException;

public class Main {
  public static void main(String[] args) {
    try (BufferedReader br = new BufferedReader(new FileReader("filename.txt"))) {
      int jumlah = 0;
      while (br.readLine() != null) {
        jumlah++;
      }
      System.out.println("Jumlah baris: " + jumlah);
    } catch (IOException e) {
      System.out.println("Error reading file.");
    }
  }
}
```
#### Code Snipet 4: Membaca satu karakter
```
import java.io.BufferedReader;
import java.io.FileReader;
import java.io.IOException;

public class Main {
  public static void main(String[] args) {
    try (BufferedReader br = new BufferedReader(new FileReader("filename.txt"))) {
      System.out.println((char) br.read());
    } catch (IOException e) {
      System.out.println("Error reading file.");
    }
  }
}
```
#### Code Snipet 5: Membaca semua baris
```
import java.io.BufferedReader;
import java.io.FileReader;
import java.io.IOException;

public class Main {
  public static void main(String[] args) {
    try (BufferedReader br = new BufferedReader(new FileReader("filename.txt"))) {
      br.lines().forEach(System.out::println);
    } catch (IOException e) {
      System.out.println("Error reading file.");
    }
  }
}
```

## Security and Privacy
- Jangan memakai nama file dari pengguna tanpa diperiksa terlebih dahulu.

## Technical Summary
- `try-with-resources` yaitu untuk menutup stream secara otomatis.
- Buffer membuat baca dan tulis file lebih cepat.
- 
## Spesifications
- Paket: `java.io`

## Compability
Teknologi | Keterangan | 
| --- | --- | 
| Windows, macOS, Linux | Didukung melalui JVM| 



## Reference
- W3Schools. (n.d.). Java BufferedReader. https://www.w3schools.com/java/java_bufferedreader.asp






