---
date: 2026-12-28 T09:00:00+07:00
title: "Java Buffered Writer"
group: "Java"
sorts: 65
terms: "programming"
owner: Mutiara Firsty Medinna
description: "Penjelasan dan contoh Buffered Writer pada Java"
---

## General

### BufferedWriter
- BufferedWriter dipakai untuk menulis teks ke file, satu baris atau satu string setiap kali. Biasanya digabung dengan FileWriter. Method write() menambahkan teks dan newLine() membuat baris baru.

## Attribute
- `write()`:	Menulis teks
- `newLine()`:	Membuat baris baru
- `flush()`:	Langsung menulis isi buffer ke file
- `close()`:	Menutup stream
  
## Example

### BufferedWriter
#### Code Snipet 1: Menulis 2 baris ke file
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
#### Code Snipet 2: Menambahkan teks tanpa menimpa isi lama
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
#### Code Snipet 3: Menulis 2 baris lalu membacanya kembali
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
#### Code Snipet 5: Memakai flush() untuk mengosongkan buffer ke tujuan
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


## Technical Summary
- `try-with-resources` yaitu untuk menutup stream secara otomatis.
- Buffer membuat baca dan tulis file lebih cepat.
## Spesifications
- Paket: `java.io`

## Compability
Teknologi | Keterangan | 
| --- | --- | 
| Windows, macOS, Linux | Didukung melalui JVM| 


## Reference
- W3Schools. (n.d.). Java BufferedWriter. https://www.w3schools.com/java/java_bufferedwriter.asp
- W3Schools. (n.d.). Java BufferedWriter newLine() method. https://www.w3schools.com/java/ref_bufferedwriter_newline.asp


