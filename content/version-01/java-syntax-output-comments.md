---
Date: 2026-12-26T21:00:00+0700 
Title: "Java Syntax, Output, dan Comments." 
Group: "Java" 
Sorts: 4
Terms: "Programming"
Owner: Aulia Hersyafira Harahap
Description: "Penjelasan singkat mengenai Java Syntax (Syntax, Statements), Java Output (Print Text, Print Numbers), Java Comments"
---

## General
Java adalah bahasa pemrograman berorientasi objek yang populer dan banyak digunakan untuk membangun berbagai aplikasi. Syntax adalah aturan penulisan kode di Java. Setiap program Java berada di dalam blok class dan dimulai dari metode main(), lalu kode di dalam kurung kurawal {} dijalankan secara berurutan dari atas ke bawah. Statements adalah perintah atau instruksi yang dieksekusi oleh program dan biasanya diakhiri dengan tanda titik koma (;). Output adalah hasil yang ditampilkan program ke konsol, biasanya menggunakan System.out.println() untuk mencetak teks beserta baris baru, atau System.out.print() tanpa baris baru, serta bisa dipakai untuk mencetak angka maupun hasil perhitungan matematika. Comments adalah teks di dalam kode yang diabaikan oleh Java, berguna untuk menjelaskan kode agar lebih mudah dibaca.

## Attribute
Cakupan materi pada pemrograman Java ini meliputi Syntax, Statements, Output Text, Output Numbers, dan Comments. Format keluaran standar ditampilkan melalui konsol menggunakan `System.out`. Pada penulisan kode, Java menerapkan aturan *case-sensitive* yang membedakan huruf besar dan kecil, serta mewajibkan nama file `.java` sama persis dengan nama `public class` (contohnya `Main.java`).

## Example:

1. Contoh Struktur dasar program
```
public class Main {
  public static void main(String[] args) {
      System.out.println("Hello World");
   }
}
```
2. Contoh beberapa statement
```
public class Main {
    public static void main(String[] args) {
        System.out.println("Hello World!");
        System.out.println("Learning Java is fun!");
    }
}
```
3. Contoh Print text dengan print()
```
public class Main {
    public static void main(String[] args) {
      System.out.print("Hello ");
      System.out.print("World!");
    }
  }
```  
4. Contoh Print numbers
```
public class Main {
    public static void main(String[] args) {
        System.out.println(3);
        System.out.println(358);
        System.out.println(50000);
        System.out.println(3 + 3);
        System.out.println(2 * 5);
    }
}
```
5. Contoh Comments
```
public class Main {
    public static void main(String[] args) {
        // This is a single-line comment
        System.out.println("Hello World");
        
        /* The code below will print the words Hello World
            to the screen, and it is amazing */
        // System.out.println("Baris ini dinonaktifkan");
    }
}
```

## Security and Privacy
Topik dasar ini tidak memproses data pribadi, kata sandi, atau koneksi jaringan secara langsung. Meski begitu, jangan menulis informasi rahasia seperti API key atau token di dalam komentar kode maupun System.out, karena komentar tetap tersimpan di dalam file kode sumber dan hasil output konsol bisa terekam di log.

## Technical Summary
Secara teknis, program Java memiliki titik masuk di public static void main(String[] args) dan menjalankan setiap statement secara berurutan di dalam blok {} dengan tanda titik koma (;) sebagai pemisah instruksi. Kode sumber akan dikompilasi menjadi bytecode sebelum dijalankan oleh JVM, sedangkan seluruh komentar diabaikan oleh compiler.

## Specifications
Dokumentasi ini mengacu pada platform Java SE (Standard Edition) dengan keluaran konsol menggunakan java.lang.System.out (PrintStream). Nilai yang dicetak dapat berupa teks (string literal dalam tanda kutip "...") maupun angka dan operasi aritmetika seperti penjumlahan (+) dan perkalian (*).

## Compability
| Teknologi / Komponen | TIngkat kompatibilitas | Keterangan |
| --- | --- | --- |
| JDK / JVM (Java 8 - versi LTS terbaru) | tinggi | struktur class, main, System.out, dan komentar tetap berlaku |
| berlakuIDE / Editor (IntelliJ IDEA, VS Code, Eclipse) | tinggi | mendukung penuh kompilasi dan penyorotan sintaks dasar |
| JShell/REPL | sedang | mendukung eksekusi statement dan ekspresi cepat, meski penulisan class penuh lebih umum di file .java |
| Build Tool (Maven / Gradle) | tinggi | mengkompilasi file .java standar tanpa konfigurasi khusus |

## Reference

[W3Schools. (n.d.). *Java Syntax.*](https://www.w3schools.com/java/java_syntax.asp)

[W3Schools. (n.d.). *Java Statements.*](https://www.w3schools.com/java/java_statements.asp)

[W3Schools. (n.d.). *Java Output.*](https://www.w3schools.com/java/java_output.asp)

[W3Schools. (n.d.). *Java Print Numbers.*](https://www.w3schools.com/java/java_output_numbers.asp)

[W3Schools. (n.d.). *Java Comments.*](https://www.w3schools.com/java/java_comments.asp)
