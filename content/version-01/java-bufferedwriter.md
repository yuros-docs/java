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
#### Code Snipet 1: Menulis dua baris ke file
```
import java.io.BufferedWriter;
import java.io.FileWriter;
import java.io.IOException;

public class Main {
  public static void main(String[] args) {
    try (BufferedWriter bw = new BufferedWriter(new FileWriter("filename.txt"))) {
      bw.write("First line");
      bw.newLine();  // add line break
      bw.write("Second line");
      System.out.println("Successfully wrote to the file.");
    } catch (IOException e) {
      System.out.println("Error writing file.");
    }
  }
}
```
#### Code Snipet 2: Menambahkan teks tanpa menimpa yg lama
```
import java.io.BufferedWriter;
import java.io.FileWriter;
import java.io.IOException;

public class Main {
  public static void main(String[] args) {
    try (BufferedWriter bw = new BufferedWriter(new FileWriter("filename.txt", true))) {
      bw.newLine();
      bw.write("Appended line");
      System.out.println("Successfully appended to the file.");
    } catch (IOException e) {
      System.out.println("Error writing file.");
    }
  }
}
```
#### Code Snipet 3: Menulis dua baris lalu membacanya kembali
```
import java.io.BufferedReader;
import java.io.BufferedWriter;
import java.io.FileReader;
import java.io.FileWriter;
import java.io.IOException;

public class Main {
  public static void main(String[] args) throws IOException {
    BufferedWriter bw = new BufferedWriter(new FileWriter("filename.txt"));
    bw.write("First line");
    bw.newLine();
    bw.write("Second line");
    bw.close();
    BufferedReader br = new BufferedReader(new FileReader("filename.txt"));
    System.out.println(br.readLine());
    System.out.println(br.readLine());
    br.close();
  }
}
```
#### Code Snipet 4: Menulis isi array
```
import java.io.BufferedWriter;
import java.io.FileWriter;
import java.io.IOException;

public class Main {
  public static void main(String[] args) {
    try (BufferedWriter bw = new BufferedWriter(new FileWriter("filename.txt"))) {
      String[] buah = {"Apel", "Mangga", "Jeruk"};
      for (String b : buah) {
        bw.write(b);
        bw.newLine();
      }
    } catch (IOException e) {
      System.out.println("Error writing file.");
    }
  }
}
```
#### Code Snipet 5: Memakai flush()
```
import java.io.BufferedWriter;
import java.io.FileWriter;
import java.io.IOException;

public class Main {
  public static void main(String[] args) {
    try (BufferedWriter bw = new BufferedWriter(new FileWriter("filename.txt"))) {
      bw.write("Disimpan sekarang");
      bw.flush();
    } catch (IOException e) {
      System.out.println("Error writing file.");
    }
  }
}
```

## Security and Privacy
- Jangan memakai nama file dari pengguna tanpa diperiksa terlebih dahulu.
- Jangan menyimpan kata sandi di file teks biasa.

## Technical Summary
- `try-with-resources` yaitu untuk menutup stream secara otomatis.
- Buffer membuat baca dan tulis file lebih cepat.
- 
## Spesifications
- Bahasa: Java 

## Compability
Teknologi | Keterangan | 
| --- | --- | 
| Windows, macOS, Linux | Didukung melalui JVM| 
| Compiler online | Akses file bisa dibatasi | 


## Reference
- W3Schools. (n.d.). Java BufferedWriter methods. https://www.w3schools.com/java/java_ref_bufferedwriter.asp





