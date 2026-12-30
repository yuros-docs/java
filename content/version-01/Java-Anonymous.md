---
date: 2026-12-24T09:00:00+07:00
title: "JAVA ANNONYMOUS"
group: JAVA
sorts: 42
terms: "programing"
owner: ALIFIA BUNGA HUMAIRA
description: "Class tanpa nama yang dibuat dan langsung dipakai"
---

## General
Java Anonymous aslah kelas tanpa nama, kelas ini dibuat dan digunakan secra bersamaan. Digunakan untuk menimpa metode dari kelas atau interface tanpa perlu menulis file kelas terpisah.

## Attribute
- `new`: membuat objek sekaligus isi class-nya
- Interface : tipe yang diimplementasikan
- Body `{}`: berisi field dan method
- `@Override`: menandai method yang ditimpa
- `;`: mengakhiri pernyataan pembuatan objek.
  
## Example

###  Extend Class
Method `suara()` ditimpa hanya untuk objek `sapi`
```
java
class Hewan {
    void suara() { System.out.println("...")
}

public class Main {
     public static void main(String[] args) {
        Hewan sapi = new Hewan() {
            @Override
            void suara() { System.out.println("Mooo");
        };
        sapi.suara();
    }
} 
```

###  Implements interface
Isi method `ucap()` ditulis langsunh saat objek dibuat.
```
java
interface Salam { void ucap(); }

public class Main {
   public static void main(String[] args) {
      Salam s = new Salam()
          public void ucap() { System.out.println("Halo"); }
      };
      s.ucap();
    }
}
```

###  Abstract class
Method abstract wajib diisi di anonymous class
```
java
abstract class Bentuk { abstract void gambar(); }

public class Main {
   public static void main(String[] args) {
       Bentuk b = new Bentuk() {
           void gambar() { System.out.println("Segitiga"); }
        }
        b.gambar();
    }
}
```

###   Memeiliki field
```
java
interface Hitung { void tambah(); }
public class Main {
   public static void main(String[] args) {
      Hitung h = new Hitung() {
        int angka = 0;
        public void tambah() { System.out.println(++angka); }
      };
      h.tambah(): // 1
      h.tambah(); // 2
  }
}
```

### Sebagai argumen method
objek dibuat langsungdi dalm pemanggilan method
```
java
interface Aksu { void jalan(); }

public class Main {
   static void mulai(Aksi a) { a.jalan(); }

   public static void main(String[] args) {
      mulai(new Aksi() {
          public void jalan() { System.out.println("Jalan"); }
      });
   }
}
```

## Security and Privacy
Serialisasi anonymous class tidak disarankan.

## Technical Summary
Class ini tidak bisa punya constructor karena tidak bernama.

## Spesifications

Diatur dalam Java Language Spesification SE 25, bagian 15.9.5.

## Compability

| Teknologi | Keterangan |
|-----------|------------|
| Class biasa | Bisa di-extends, kecuali class `final` |
| Interface | Satu interface per anonymous class |
| Lambda (Java 8+) | Bisa menggantikan jika interface hanya punya satu method abstrak |

## Reference

list of reference for documentation compilation, Use APA Style of citation
- ref 1: W3School. *Anonymous Class* (https://www.w3schools.com/java/java_anonymous.asp)
- ref 2: oracle. (n.d.-a). *Anonymous Class*. (https://docs.oracle.com/javase/tutorial/java/javaOO/anonymousclasses.html)
