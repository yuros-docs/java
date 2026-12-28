---
date: 2026-12-24T09:00:00+07:00
title: "JAVA INNER CLASS”
group: 3C
sorts: 1
terms: "programing"
owner: ALIFIA BUNGA HUMAIRA
description: "content description"
---

## General
Java Inner Class adalah proses mengelompokkan class yang saling berkaitan, sehingga kode lebih mudah dibaca dan dirawat.

## Attribute
- `class`: dipakai untuk membuat outer dan inner class
- Outer class: class luar yang membungkus
- Member inner class: perlu objek outer untuk dibuat, outer.new Inner()
- Static nested class: memakai static, tidak perlu objek outer (secara istilah resmi bukan "inner class")
- Local class: dideklarasikan di dalam method atau blok
- Access modifier: member class boleh `private`, protected, public, atau default
- `Outer.this`: merujuk ke objek outer
- Akses data: member inner class bisa mengakses anggota outer, termasuk yang `private`

## Example

###  Member inner class
Dibuat melalui objke outer
```
class Fakultas {
    class Prodi {
        void info() { System.out.println("Prodi Sastra Belanda"); }
    }
}

// di dalam main
Fakultas.Prodi p = new Fakultas().new Prodi();
p.info();
```

###  Mengakses data private outer
```
class Mahasiswa {
    private String nama = "Budi";

    class Kartu {
        void cetak() { System.out.println("KTM: " + nama); }
    }
}

// di dalam main
new Mahasiswa().new Kartu().cetak();
```

###  Static nested class
Tidak memerlukan objek outer
```
class Perpustakaan {
    static class Buku {
        void info() { System.out.println("Buku Basis Data"); }
    }
}

// di dalam main
new Perpustakaan.Buku().info();
```

### Local class
Hanya berlaku di dalam method
```
class Penilaian {
  void cek(int nilai) {
      class Hasil {
           String status() { return nilai >= 60 ? "Lulus" : "Mengulang"; }
      }
      System.out.println(new Hasil().status())
   }
}

// di dalam main
new Penilaian().cek(75);
```

### `Outer.this`: membedakan nama yang sama
```
class Dosen {
    String nama = "Pak Nick";

    class Asisten {
        String nama = "Tiana";
        void tampil() {
            System.out.println(nama + " membantu " + Dosen.this.nama);
        }
     }
}

// di dalam main
new Dosen().new Asisten().tampil;
```

## Security and Privacy

Inner class bisa mengakses anggota class luarnya, termasuk yang `private`. Perhatikan data sensitif apa yang dibuka lewat method nya

## Technical Summary
Inner class adalah nested class yang tidak `static`. Objeknya terikat pada objek class luar, kecuali jika dideklarasikan dalam konteks `static`.

## Spesifications
*Java Language Spesification* bagian 8.1.3

## Compability

- Tersedia sejak JKD 1.1
- Anggota `statis` bebas di Java 16+
- Tidak bisa diganti Java 8+

## Reference

list of reference for documentation compilation, Use APA Style of citation
- ref 1: W3School. *Java Inner Classes* (https://www.w3schools.com/java/java_inner_classes.asp)
- ref 2: Gosling, J., Joy, B., Steele, G., Bracha, G., Buckley, A., Smith, D., & Bierman, G. (2025). The Java language specification: Java SE 25 edition. Oracle. https://docs.oracle.com/javase/specs/jls/se25/html/
- 
