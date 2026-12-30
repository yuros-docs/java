---
date: 2026-12-24T09:00:00+07:00
title: Java Inheritance
group: Java
sorts: 36
terms: programing
owner: Muhamad Zulfi Alfa Rhizzi
description: Penjelasan umum, contoh penerapan, keamanan, dan kompatibilitas Java Inheritance
---

## General
Pewarisan (inheritance) di Java itu cara ngambil atribut dan method dari class induk (superclass/parent) ke class turunan (subclass/child) pakai kata kunci extends. Tujuannya biar kita tidak perlu nulis ulang kode yang sama, cukup nambahin fitur baru di class turunannya. Kalau mau ngunci class biar tidak bisa diwarisin lagi, pakai final.

## Attribute
| Komponen | Jenis | Peran dalam dokumentasi | Keterangan |
|---|----|-----|------|
| `extends` | class Anak extends Induk | Nurunin isi class induk ke class anak | Java cuma dukung pewarisan tunggal antar class |
| `protected` | protected String merek | Membuka akses ke turunan dan satu package | Lebih longgar dari private buat kasus pewarisan |
| `private` | private String email | Mengunci data di dalam class sendiri | Dibaca dari luar lewat method seperti getEmail() |
| `final` | final class KonfigurasiTetap | Menghentikan pewarisan class | Mencoba extends akan bikin gagal compile |

## Example
### Code snippet 1
```
class Kendaraan {
  protected String merek = "Honda";

  public void bunyi() {
    System.out.println("Nyalakan mesin");
  }
}

public class Main extends Kendaraan {
  private String tipe = "Vario";

  public static void main(String[] args) {
    Main motor = new Main();
    motor.bunyi();
    System.out.println(motor.merek + " " + motor.tipe);
  }
}
```
Di contoh 1 ini Main mengambil warisan merek dan bunyi() dari Kendaraan, terus nambahin atribut tipe miliknya sendiri.
### Code snippet 2
```
class Perangkat {
  public void daya() {
    System.out.println("Terhubung ke listrik");
  }
}

class Laptop extends Perangkat {
  public void bukaEditor() {
    System.out.println("Membuka VS Code");
  }
}

public class Main {
  public static void main(String[] args) {
    Laptop l = new Laptop();
    l.daya();
    l.bukaEditor();
  }
}
```
Di contoh 2 ini objek Laptop bisa manggil daya() yang diwarisin dari Perangkat sekaligus bukaEditor() yang hanya ada di Laptop.
### Code snippet 3
```
class Makhluk {
  public void bernapas() {
    System.out.println("Bernapas");
  }
}

class Mamalia extends Makhluk {
  public void menyusui() {
    System.out.println("Mamalia");
  }
}

class Kucing extends Mamalia {
  public void mengeong() {
    System.out.println("Meong");
  }
}

public class Main {
  public static void main(String[] args) {
    Kucing k = new Kucing();
    k.bernapas();
    k.menyusui();
    k.mengeong();
  }
}
```
Di contoh 3 ini warisannya turun berantai dari Makhluk ke Mamalia lalu ke Kucing, sehingga objek Kucing punya akses ke seluruh method di rantai tersebut.
### Code snippet 4
```
class Akun {
  private String email = "user@mail.com";

  public String getEmail() {
    return email;
  }
}

class Mahasiswa extends Akun {
  public void tampilkan() {
    System.out.println("Email: " + getEmail());
  }
}

public class Main {
  public static void main(String[] args) {
    Mahasiswa m = new Mahasiswa();
    m.tampilkan();
  }
}
```
Di contoh 4 ini karena email dikunci dengan private, subclass tidak bisa menyentuhnya langsung, jadi nilainya dibaca lewat method public bernama getEmail().
### Code snippet 5
```
final class KonfigurasiTetap {
  public String versi = "1.0";
}

// Hapus komentar di bawah ini untuk melihat error kompilasi:
// class Turunan extends KonfigurasiTetap {}

public class Main {
  public static void main(String[] args) {
    KonfigurasiTetap cfg = new KonfigurasiTetap();
    System.out.println("Versi: " + cfg.versi);
  }
}
```
Di contoh 5 ini kita mau ngejaga file tetap bisa dirunning untuk latihan, sementara baris komentarnya nunjukkin gimana final mencegah class lain melakukan extends. Jadi, maksudnya kalau baris class Turunan extends KonfigurasiTetap {} dibiarin aktif, program bakal langsung gagal dicompile (error) karena class final tidak boleh diwarisi. Makanya baris itu sengaja dikasih // biar kodenya tetap bisa kita runningin buat latihan, dan kalau kita mau ngebuktiin error-nya, tinggal hapus tanda // ininya aja.

## Security and Privacy
- Jangan asal bikin atribut jadi public atau protected kalau belum perlu, jadi pakai private dan sediain getter yang terkontrol.
- Pakai final di class konfigurasi atau aturan inti kalau tidak mau ada turunan yang ngubah kodenya.
- Jangan asal nulis ulang method bawaan class induk sampai aturan pengecekannya malah kehapus atau kelewat.

## Technical Summary
Di Java, inheritance bekerja lewat single class inheritance dengan extends, sementara aturan akses kayak private, default, protected, public nentuin bagian mana aja yang terlihat oleh subclass. Penanda final di level class juga berhentiin rantai pewarisan sejak tahap kompilasi.

## Spesifications
- Kata kunci: extends itu untuk mewarisi class, kalau super untuk mengakses anggota class induk.
- Satu class cuma bisa extends satu class aja, tapi bisa implements banyak interface.
- Semua class di Java secara otomatis turunan dari class Object.
- Constructor tidak ikut diwariskan, tapi constructor induk tetap dipanggil lewat super().
- Method final tidak bisa di-override, dan class final tidak bisa diwarisi.

## Compability
| Sistem/Database | Status | Catatan singkat |
|--- |--- |--- |
| JDK (CLI/PowerShell) | Tersedia | Mendukung penuh extends, protected, dan final |
| IDE (VS Code/IntelliJ/Eclipse) | Tersedia | Mendukung autocomplete warisan dan peringatan compile |
| JShell | Terbatas | Cocok buat uji singkat, kurang pas buat struktur multi-file |

## Reference
- ref 1: W3Schools. (n.d.). Java inheritance. W3Schools Online Web Tutorials. https://www.w3schools.com/java/java_inheritance.asp
