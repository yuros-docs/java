---
date: 2026-12-24T09:00:00+07:00
title: Java Regular Expressions
group: JAVA
sorts: 85
terms: "programing"
owner: Fakhrul Rozi Armadani
description: Rangkuman lengkap Java Regular Expressions dalam bahasa Indonesia berdasarkan referensi W3Schools, mencakup pengertian, dan 5 contoh kodenya
---

## General
Java Regular Expression (RegEx) adalah urutan karakter yang membentuk sebuah pola pencarian (search pattern). Pola ini digunakan untuk mencari, mencocokkan, memvalidasi, atau mengganti teks di dalam sebuah string. Pada bahasa Java, dukungan RegEx disediakan secara bawaan melalui paket java.util.regex yang berisi tiga kelas utama:
1. Pattern: mendefinisikan pola pencarian yang sudah dikompilasi (compiled pattern).
2. Matcher: digunakan untuk mencari dan mencocokkan pola terhadap string masukan.
3. PatternSyntaxException: menandakan adanya kesalahan sintaks pada pola ekspresi reguler.
  
## Attribute
Regular Expression (RegEx)
---
1. Flags
Parameter (flag) dalam compile()metode tersebut mengubah cara pencarian dilakukan. Berikut beberapa di antaranya:
- Pattern.CASE_INSENSITIVE- Huruf besar dan kecil akan diabaikan saat melakukan pencarian.
- Pattern.LITERAL- Karakter khusus dalam pola tidak akan memiliki arti khusus dan akan diperlakukan sebagai karakter biasa saat melakukan pencarian.
- Pattern.UNICODE_CASE- Gunakan ini bersamaan dengan CASE_INSENSITIVEbendera untuk mengabaikan perbedaan huruf besar dan kecil di luar alfabet Inggris.
2. Regular Expression Patterns
Parameter pertama dari Pattern.compile()metode ini adalah pola. Ini menjelaskan apa yang sedang dicari. Tanda kurung digunakan untuk menemukan rentang karakter:
---
|Expression|Description|
|---|---|
|[abc]|Temukan satu karakter dari pilihan di dalam kurung|
|[^abc]|Temukan satu karakter yang TIDAK berada di antara tanda kurung|
|[0-9]|Temukan satu karakter dari rentang 0 hingga 9|
---
3. Metacharacters
Metakarakter adalah karakter yang memiliki makna khusus:
---
|Metacharacter|Description|
|---|---|
|||Temukan kecocokan untuk salah satu pola yang dipisahkan oleh |, seperti: cat|dog|fish|
|.|Temukan satu saja kemunculan karakter apa pun|
|^|Menemukan kecocokan di awal string, contohnya: ^Hello|
|$|Menemukan kecocokan di akhir string, contohnya: World$|
|\d|Temukan satu digit|
|\s|Temukan karakter spasi|
|\b|Find a match at the beginning of a word like this: \bWORD, or at the end of a word like this: WORD\b|
|\uxxxx|Temukan karakter Unicode yang ditentukan oleh angka heksadesimal xxxx|
---
4. Quantifiers
Kuantifikator menentukan kuantitas:
---
|Quantifier|Description|
|---|---|
|n+|Mencocokkan string apa pun yang mengandung setidaknya satu huruf n.|
|n*|Mencocokkan string apa pun yang berisi nol atau lebih kemunculan huruf n.|
|n?|Mencocokkan string apa pun yang berisi nol atau satu kemunculan n.|
|n{x}|Mencocokkan string apa pun yang memuat urutan sebanyak n karakter 'X'|
|n{x,y}|Mencocokkan string apa pun yang mengandung urutan n sebanyak X hingga Y kali|
|n{x,}|Mencocokkan string apa pun yang memuat urutan yang terdiri dari setidaknya X karakter 'n'|
---

## Example

Berikut ini adalah beberapa penerapan contoh code Regular Expressions

###  code snipet 1 
Mencari kata "w3schools" di dalam kalimat tanpa membedakan huruf besar dan kecil menggunakan Pattern.CASE_INSENSITIVE dan matcher.find():
```
import java.util.regex.Matcher;
import java.util.regex.Pattern;

public class Main {
  public static void main(String[] args) {
    Pattern pattern = Pattern.compile("w3schools", Pattern.CASE_INSENSITIVE);
    Matcher matcher = pattern.matcher("Visit W3Schools!");
    boolean matchFound = matcher.find();

    if (matchFound) {
      System.out.println("Match found");
    } else {
      System.out.println("Match not found");
    }
  }
}
```

###  code snipet 2 
Mencari dan menampilkan seluruh angka di dalam string menggunakan metakarakter \\d+ dan matcher.group():
```
import java.util.regex.Matcher;
import java.util.regex.Pattern;

public class Main {
  public static void main(String[] args) {
    Pattern pattern = Pattern.compile("\\d+");
    Matcher matcher = pattern.matcher("Order 123, Total 4500");

    while (matcher.find()) {
      System.out.println("Found number: " + matcher.group());
    }
  }
  ```
  
###  code snipet 3 
Memvalidasi format alamat email sederhana menggunakan matcher.matches():
```
import java.util.regex.Matcher;
import java.util.regex.Pattern;

public class Main {
  public static void main(String[] args) {
    Pattern pattern = Pattern.compile("^[\\w.-]+@[\\w.-]+\\.[a-zA-Z]{2,}$");
    Matcher matcher = pattern.matcher("user@example.com");

    System.out.println("Valid email: " + matcher.matches());
  }
}
```

###  code snipet 4 
Mengganti semua spasi berlebih menjadi satu spasi menggunakan metode bawaan String.replaceAll() yang menerima pola RegEx:
```
public class Main {
  public static void main(String[] args) {
    String text = "Belajar   Java    RegEx";
    String result = text.replaceAll("\\s+", " ");
    System.out.println(result);
  }
}
```

###  code snipet 5 
Menangani pola RegEx yang tidak valid (tanda kurung tidak ditutup) menggunakan try-catch dengan PatternSyntaxException:
```
import java.util.regex.Pattern;
import java.util.regex.PatternSyntaxException;

public class Main {
  public static void main(String[] args) {
    try {
      Pattern.compile("[abc");
    } catch (PatternSyntaxException e) {
      System.out.println("Invalid RegEx: " + e.getDescription());
    }
  }
}
```

## Security and Privacy
- Risiko ReDoS (Regular Expression Denial of Service): Pola RegEx yang memiliki pengulangan bersarang (catastrophic backtracking, misalnya (a+)+$) dapat membuat CPU bekerja sangat lama saat menerima input tertentu. Hindari pola yang terlalu kompleks pada input publik.
- Validasi Input dari Pengguna: Jika pola RegEx berasal dari luar aplikasi, tangani potensi PatternSyntaxException dan batasi panjang string masukan agar tidak membebani memori.
- Bukan Pengganti Sanitization Menyeluruh: Validasi RegEx membantu menyaring format (seperti email atau nomor telepon), tetapi untuk keamanan basis data dan HTML tetap gunakan prepared statements atau pustaka escaping resmi.

## Technical Summary
- Escaping Ganda di Java: Karena \ juga merupakan karakter escape pada literal string Java, setiap backslash RegEx harus ditulis dua kali (\\d, \\s, \\w, \\.).
- Perbedaan find() dan matches(): find() mengembalikan true jika pola muncul sebagai bagian dari teks, sedangkan matches() hanya mengembalikan true jika seluruh teks sesuai pola.
- Kompilasi Ulang: Jika pola yang sama dipakai di dalam perulangan besar, kompilasi satu kali dengan Pattern.compile() di luar perulangan agar performa lebih cepat dibanding memanggil String.matches() berulang kali.

## Spesifications
- Paket Inti: java.util.regex (tersedia sejak Java 1.4).
- Kelas Utama: Pattern, Matcher, dan PatternSyntaxException.
- Jenis Engine: NFA (Non-deterministic Finite Automaton) dengan dukungan backtracking, quantifier (greedy, reluctant, possessive), serta pengelompokan (capturing/non-capturing groups).

## Compability
Tabel perbandingan padanan dukungan Regular Expression pada berbagai bahasa pemrograman:

| Bahasa | Pustaka / Modul | Kompilasi Pola | Cek Kecocokan | Ganti Teks (RegEx) |
| --- | --- | --- | --- | --- |
| **Java** | `java.util.regex` | `Pattern.compile()` | `matcher.find()` / `matches()` | `replaceAll()` |
| **JavaScript** | Bawaan (`RegExp`) | `new RegExp()` / `/pola/` | `regex.test()` | `str.replace()` |
| **Python** | `re` | `re.compile()` | `re.search()` / `re.match()` | `re.sub()` |
| **PHP** | Bawaan (PCRE) | String pola `/pola/` | `preg_match()` | `preg_replace()` |
| **Dart** | Bawaan (`RegExp`) | `RegExp(r'pola')` | `hasMatch()` | `replaceAll()` |

## Reference
- Oracle. (n.d.). Pattern (Java SE API Documentation). https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/regex/Pattern.html
- W3Schools. (n.d.). Java regular expressions. https://www.w3schools.com/java/java_regex.asp
