---
date: 2026-12-24T09:00:00+07:00
title: Java Annotations
group: JAVA
sorts: 84
terms: "programing"
owner: Fakhrul Rozi Armadani
description: Rangkuman lengkap Java Annotations dalam bahasa Indonesia berdasarkan referensi W3Schools, mencakup pengertian, dan 5 contoh kodenya
---

## General
- Java Annotations adalah metadata tambahan yang dapat disisipkan ke dalam kode sumber Java menggunakan simbol @ (contoh: @Override, @Deprecated, @SuppressWarnings). Anotasi tidak mengubah jalannya logika program secara langsung, tetapi memberikan informasi kepada kompilator (compiler), alat bantu pengembangan (tools), atau framework saat kompilasi maupun runtime. Pada bahasa Java, anotasi umumnya digunakan untuk:
1. Memberikan peringatan atau pemeriksaan kesalahan saat kompilasi (misalnya memastikan penulisan override metode benar).
2. Menandai metode atau kelas yang sudah usang (deprecated) agar tidak lagi digunakan.
3. Menginstruksikan kompilator agar mengabaikan peringatan tertentu.
4. Menyediakan metadata untuk framework modern seperti Spring, Jakarta EE, dan JUnit.
  
## Attribute
- Java Annotations
--- 
| Annotation | Description |
| --- | --- | 
| `@Override` | Menandai bahwa sebuah metode di *subclass* menimpa (*override*) metode dari *superclass*. Kompilator akan menampilkan *error* jika tanda tangan metode tidak cocok. |
| `@Deprecated` | Menandai bahwa metode, kelas, atau konstruktor sudah usang dan sebaiknya tidak digunakan lagi. Kompilator akan memberi peringatan saat elemen tersebut dipanggil. | 
| `@SuppressWarnings` | Meminta kompilator untuk menyembunyikan/mengabaikan peringatan (*warning*) tertentu pada kelas atau metode. |
| `@FunctionalInterface` | Menandai sebuah *interface* sebagai *functional interface* (hanya boleh memiliki tepat satu metode abstrak) agar cocok untuk ekspresi *lambda*. |
| `@SafeVarargs` | Menekan peringatan *unchecked* pada metode atau konstruktor yang menggunakan parameter *varargs* bertipe *generic*. |
| `@interface` | Kata kunci untuk mendefinisikan *custom annotation* (anotasi buatan sendiri) di dalam Java. |
| `@Retention` | *Meta-annotation* yang menentukan seberapa lama sebuah anotasi dipertahankan (`SOURCE`, `CLASS`, atau `RUNTIME`). |
| `@Target` | *Meta-annotation* yang membatasi di elemen kode mana sebuah anotasi boleh diterapkan (misalnya `TYPE`, `METHOD`, `FIELD`). |
---

## Example

Berikut ini adalah beberapa penerapan contoh code dari Java Annotations

###  code snipet 1 
Menggunakan `@Deprecated` untuk menandai metode lama yang sebaiknya tidak digunakan lagi:

```
public class Main {
  @Deprecated
  static void oldMethod() {
    System.out.println("This method is deprecated.");
  }

  public static void main(String[] args) {
    oldMethod();
  }
}
```

###  code snipet 2 
Menggunakan `@SuppressWarnings` untuk menyembunyikan peringatan kompilator saat menggunakan koleksi tanpa tipe *generic* (*raw type*):

```
import java.util.ArrayList;

public class Main {
  @SuppressWarnings("unchecked")
  public static void main(String[] args) {
    ArrayList cars = new ArrayList();
    cars.add("Volvo");
    System.out.println(cars);
  }
}
```
###  code snipet 3 
Menggunakan `@FunctionalInterface` agar *interface* dijamin hanya memiliki satu metode abstrak dan dapat dipakai dengan ekspresi *lambda*:

```
@FunctionalInterface
interface Greeting {
  void sayHello(String name);
}

public class Main {
  public static void main(String[] args) {
    Greeting greet = (name) -> System.out.println("Hello, " + name);
    greet.sayHello("Ani");
  }
}
```

###  code snipet 4 
Menggunakan @Override untuk memastikan metode di subclass benar-benar menimpa metode dari superclass:
```
class Animal {
  public void makeSound() {
    System.out.println("Animal sound");
  }
}

class Dog extends Animal {
  @Override
  public void makeSound() {
    System.out.println("Woof woof");
  }
}

public class Main {
  public static void main(String[] args) {
    Dog myDog = new Dog();
    myDog.makeSound();
  }
}
```

###  code snipet 5 
Membuat custom annotation menggunakan @interface dan menerapkannya pada sebuah metode:
```
import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;

@Retention(RetentionPolicy.RUNTIME)
@interface Info {
  String author();
  int version() default 1;
}

public class Main {
  @Info(author = "Fakhrul", version = 2)
  public static void showInfo() {
    System.out.println("Method with custom annotation");
  }

  public static void main(String[] args) {
    showInfo();
  }
}
```

## Security and Privacy
- Penggunaan @SuppressWarnings Berlebihan: Menyembunyikan peringatan unchecked atau deprecation secara sembarangan dapat menutupi potensi celah keamanan (bug tipe data atau API usang yang tidak lagi aman). Gunakan hanya pada baris atau metode yang benar-benar sudah diverifikasi.
- Paparan Metadata pada Runtime: Anotasi dengan RetentionPolicy.RUNTIME disimpan di dalam bytecode dan dapat dibaca melalui Java Reflection. Hindari menyimpan informasi sensitif (seperti kunci API, kredensial, atau data pribadi) di dalam nilai atribut anotasi.
- Penyalahgunaan Reflection: Jika framework membaca anotasi custom secara dinamis tanpa validasi, input yang tidak terkendali dapat memicu perilaku tak terduga. Batasi ruang lingkup pemakaian anotasi dengan @Target.

## Technical Summary
1. Tidak Mengubah Alur Eksekusi Langsung: Anotasi bekerja sebagai metadata; tanpa compiler check, annotation processor, atau kode reflection, anotasi tidak mengeksekusi logika apa pun. Tiga Kebijakan Retensi:
- RetentionPolicy.SOURCE: dibuang saat kompilasi (contoh: @Override, @SuppressWarnings).
- RetentionPolicy.CLASS: disimpan di file .class, tetapi tidak dimuat saat runtime (nilai bawaan).
- RetentionPolicy.RUNTIME: tetap tersedia saat runtime dan dapat dibaca lewat Reflection.
2. Kompilasi Lebih Aman: @Override mencegah kesalahan ketik (typo) nama metode atau perbedaan parameter yang sering menyebabkan metode baru tercipta alih-alih menimpa metode induk.
  
## Spesifications
- Versi Java: Diperkenalkan sejak Java 5 (J2SE 5.0); atribut since dan forRemoval pada @Deprecated ditambahkan pada Java 9.
- Paket Inti: java.lang (anotasi bawaan) dan java.lang.annotation (meta-annotation seperti @Retention, @Target, RetentionPolicy, ElementType).
- Sintaks: Diawali simbol @ diikuti nama anotasi, dengan atau tanpa pasangan key = value di dalam tanda kurung.
  
## Compability
Tabel perbandingan padanan fitur metadata/anotasi pada berbagai bahasa pemrograman:

| Bahasa / Platform | Istilah Fitur | Contoh Sintaks | Kegunaan Utama |
| --- | --- | --- | --- |
| **Java** | Annotations | `@Override`, `@Deprecated` | Metadata untuk kompilator, *tools*, dan *runtime* |
| **C# / .NET** | Attributes | `[Obsolete]`, `[HttpGet]` | Metadata untuk kompilator dan *reflection* |
| **Python** | Decorators | `@staticmethod`, `@property` | Membungkus/memodifikasi perilaku fungsi atau kelas |
| **TypeScript / JavaScript** | Decorators | `@Component`, `@Injectable` | Metadata dan konfigurasi kelas/metode |
| **Kotlin** | Annotations | `@Deprecated`, `@JvmStatic` | Metadata yang kompatibel penuh dengan Java |

## Reference
- Oracle. (n.d.). Annotations (The Java Tutorials). https://docs.oracle.com/javase/tutorial/java/annotations/
- W3Schools. (n.d.). Java annotations. https://www.w3schools.com/java/java_annotations.asp
