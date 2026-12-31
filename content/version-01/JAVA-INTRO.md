---
date: 2026-12-24T09:00:00+07:00
title: "Java INTRO"
group: "Java Programming"
sorts: 2
terms: "programming"
owner: Ideta Aicida Nurhaliza
description: "Dokumentasi mengenai sejarah singkat, kegunaan utama, alasan memilih Java, serta contoh penggunaan tipe data dasar."
---

## General
Java adalah bahasa pemrograman yang populer dan kuat, dibuat pada tahun 1995. Bahasa dan platform ini dikelola oleh Oracle, dan lebih dari 3 miliar perangkat di seluruh dunia menjalankan Java.

Java digunakan untuk berbagai kebutuhan, di antaranya:
- Aplikasi mobile (terutama aplikasi Android)
- Aplikasi desktop
- Aplikasi web
- Server web dan server aplikasi
- Permainan (*games*)
- Koneksi basis data (*database*)

Alasan utama menggunakan Java meliputi:
- Dapat dijalankan di berbagai platform (Windows, Mac, Linux, Raspberry Pi, dll.).
- Salah satu bahasa pemrograman paling populer dengan permintaan pasar kerja tinggi.
- Mudah dipelajari dan digunakan.
- Tersedia versi *open-source* dan gratis (seperti OpenJDK).
- Aman, cepat, dan andal.
- Memiliki komunitas pengembang yang sangat besar.
- Bersifat berorientasi objek sehingga struktur program jelas dan kode dapat digunakan ulang (*reusable*).
- Sintaks mirip dengan C++ dan C#, memudahkan perpindahan antarbahasa.

## Attribute
- **Tahun Rilis:** 1995
- **Pengelola:** Oracle Corporation
- **Lisensi:** Open-source (OpenJDK) dan komersial (Oracle JDK sesuai ketentuan lisensi)
- **Kemiripan Sintaks:** Keluarga bahasa C (C++ dan C#)
- **Tipe Data Dasar yang Dicontohkan:** `String`, `int`, dan `boolean`

## Example

### code snippet 1
Menyimpan dan menampilkan nama menggunakan `String`.
```
public class Main {
  public static void main(String[] args) {
    String nama = "Aicida";
    System.out.println(nama);
  }
}
```

### code snippet 2
Menyimpan dan menampilkan bilangan bulat.
```
public class Main {
  public static void main(String[] args) {
    int umur = 20;
    System.out.println(umur);
  }
}
```

### code snippet 3
Menghitung perkalian dua bilangan.
```
public class Main {
  public static void main(String[] args) {
    int hasil = 5 * 4;
    System.out.println(hasil);
  }
}
```

### code snippet 4
Menggabungkan teks dengan isi variabel.
```
public class Main {
  public static void main(String[] args) {
    String nama = "Aicida";
    System.out.println("Halo, " + nama);
  }
}
```

### code snippet 5
Menyimpan nilai benar atau salah menggunakan boolean.
```
public class Main {
  public static void main(String[] args) {
    boolean mahasiswaAktif = true;
    System.out.println(mahasiswaAktif);
  }
}
```

## Security and Privacy
- Java menyediakan Security Manager, manajemen akses berbasis izin, serta pustaka kriptografi bawaan untuk mendukung pengembangan aplikasi yang aman.
- Penggunaan tipe data yang ketat (strongly typed) membantu mencegah kesalahan logika dan kebocoran data pada tingkat tipe variabel saat kompilasi.

## Technical Summary
Java menggunakan sistem tipe data statis (statically typed), artinya setiap variabel harus dideklarasikan tipe datanya ```(seperti String, int, atau boolean)``` sebelum digunakan. Manajemen memori ditangani secara otomatis oleh Garbage Collector, sehingga pengembang tidak perlu membebaskan memori secara manual

## Spesifications
- Tipe Variabel String: Menyimpan rangkaian karakter teks (diapit tanda kutip ganda``` ""```).
- Tipe Variabel int: Menyimpan bilangan bulat tanpa desimal.
- Tipe Variabel boolean: Menyimpan nilai logika``` true atau false.```
- Operator Aritmatika: ```+ ``` (penjumlahan/penggabungan teks), * (perkalian).
- Keterjangkauan: Lebih dari 3 miliar perangkat aktif.

## Compability
|Teknologi / Perangkat|Status Kompatibilitas|Keterangan|
|---------|--------|--------|
|Android	|Didukung	|Digunakan secara luas untuk pengembangan aplikasi mobile|
|Windows / macOS / Linux|	Didukung	|Aplikasi desktop dan server web|
|Raspberry Pi	|Didukung	|Mendukung proyek perangkat tertanam (embedded)|
|Basis Data (SQL/NoSQL)|	Didukung	|Melalui konektor seperti JDBC|
|Bahasa C++ / C#|	Kompatibel secara konseptual	|Kemiripan sintaks memudahkan migrasi pengembang|

## Reference
- W3Schools. (2024). Java Introduction. Refsnes Data. https://www.w3schools.com/java/java_intro.asp
