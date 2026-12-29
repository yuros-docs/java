---
tanggal: 26 Desember 2026
judul: JAVA Try-With-Resources
kelompok: ""
jenis: 3
ketentuan: pemograman
pemilik: Raisha Robiatus Sholihah
keterangan: Penjelasan JAVA Try-With-Resources beserta contoh kode
---

#### General ####
Try-with-resources adalah bentuk khusus pernyataan try di Java yang menutup resource secara otomatis setelah blok try selesai dijalankan, baik proses berhasil maupun terjadi kesalahan. Resource adalah objek yang dibuka oleh program dan perlu ditutup setelah digunakan seperti berkas (file), stream, reader/writer, scanner, atau koneksi—agar tidak membebani sistem atau mengunci berkas.

#### Attribute ####
* Subject: Try-With-Resources (try (...))
* Language & Platform: Java (diperkenalkan pada Java SE 7; dukungan variabel effectively final ditambahkan pada Java SE 9)
* Core Keywords & Syntax: try (...), catch, finally, AutoCloseable, Closeable
* Key Resource Classes: FileWriter, BufferedReader, FileReader, Scanner, PrintWriter
* Primary Use Cases: Membaca dan menulis berkas, membaca input dengan Scanner, serta menutup banyak resource secara otomatis dan aman

#### Example ####
##### code snipet 1 #####
Menulis teks ke berkas menggunakan FileWriter di dalam try-with-resources:
```
java
import java.io.FileWriter;
import java.io.IOException;

public class Contoh1 {
  public static void main(String[] args) {
    try (FileWriter penulis = new FileWriter("catatan.txt")) {
      penulis.write("Belajar Java");
      System.out.println("Berhasil menulis.");
    } catch (IOException e) {
      System.out.println("Gagal menulis.");
    }
  }
}
```

##### code snipet 2 #####
Membaca isi berkas menggunakan BufferedReader dan FileReader di dalam try-with-resources:
```
import java.io.BufferedReader;
import java.io.FileReader;
import java.io.IOException;

public class Contoh2 {
  public static void main(String[] args) {
    try (BufferedReader pembaca = new BufferedReader(new FileReader("catatan.txt"))) {
      System.out.println(pembaca.readLine());
    } catch (IOException e) {
      System.out.println("Gagal membaca.");
    }
  }
}
```

##### code snipet 3 #####
Membaca teks menggunakan Scanner dengan try-with-resources:
```
import java.util.Scanner;

public class Contoh3 {
  public static void main(String[] args) {
    try (Scanner pemindai = new Scanner("Halo Mahasiswa")) {
      System.out.println(pemindai.nextLine());
    }
  }
}
```

##### code snipet 4 #####
Mendeklarasikan dua resource sekaligus (FileWriter dan PrintWriter) yang dipisahkan tanda titik koma (;):
```
import java.io.FileWriter;
import java.io.IOException;
import java.io.PrintWriter;

public class Contoh4 {
  public static void main(String[] args) {
    try (FileWriter berkas = new FileWriter("nilai.txt");
         PrintWriter penulis = new PrintWriter(berkas)) {
      penulis.println("Nilai: 90");
      System.out.println("Data tersimpan.");
    } catch (IOException e) {
      System.out.println("Gagal menyimpan.");
    }
  }
}
```

##### code snipet 5 #####
Membuktikan bahwa resource tetap ditutup (close() terpanggil) meskipun terjadi exception di dalam blok try:
```
public class Contoh5 {
  static class Pintu implements AutoCloseable {
    @Override
    public void close() {
      System.out.println("Pintu ditutup.");
    }
  }

  public static void main(String[] args) {
    try (Pintu pintu = new Pintu()) {
      System.out.println(10 / 0);
    } catch (ArithmeticException e) {
      System.out.println("Terjadi kesalahan.");
    }
  }
}
```

#### Security and Privacy ####
* Cegah Kebocoran Resource & File Lock: Resource yang tidak ditutup dapat menghabiskan file descriptor atau mengunci berkas; penutupan otomatis mengurangi risiko resource exhaustion.
* Hindari Akses Berkas di Luar Jalur yang Diizinkan: Pastikan nama atau path berkas (seperti catatan.txt dan nilai.txt) sudah tervalidasi agar tidak memicu akses berkas yang tidak diinginkan.
* Pastikan Resource Ditutup Sebelum Penanganan Error: Resource ditutup otomatis saat keluar dari blok try sebelum blok catch atau finally berjalan.

#### Technical Summary ####
* Penutupan Otomatis: Java memanggil method close() secara otomatis pada setiap resource yang dideklarasikan di dalam tanda kurung try (...).
* Urutan Penutupan: Bila terdapat lebih dari satu resource (dipisahkan ;), resource ditutup dalam urutan terbalik dari deklarasinya sebelum blok catch atau finally dijalankan.
* Menghindari Boilerplate Manual: Tidak perlu lagi menulis pemanggilan close() secara manual maupun blok finally khusus hanya untuk menutup resource.

#### Spesifications ####
* Kontrak Antarmuka: Kelas resource harus mengimplementasikan java.lang.AutoCloseable (atau sub-antarmuka java.io.Closeable).
* Versi Java: Diperkenalkan pada Java SE 7; Java SE 9 mendukung penggunaan variabel effectively final di dalam blok try (...).
* Sintaks Multi-Resource: Beberapa resource dideklarasikan dalam try (...) dan dipisahkan dengan tanda titik koma (;).

#### Compability ####
|Technology / Feature|Compatibility Status|Notes|
|--------------------|--------------------|-----|
|Java SE 7 dan yang lebih baru|Supported|Mendukung deklarasi resource di try (...) dan antarmuka AutoCloseable.|
|Java SE 9 dan yang lebih baru|Supported|Mendukung variabel effectively final pada header try (...).|
|Java SE 6 dan sebelumnya|Not Supported|Memerlukan penutupan resource secara manual pada blok finally.|
|java.io, java.util.Scanner, JDBC|Supported|Banyak kelas I/O, Scanner, dan objek JDBC mengimplementasikan AutoCloseable / Closeable.|
|Kelas Kustom Non-AutoCloseable|Not Supported Directly|Harus mengimplementasikan AutoCloseable terlebih dahulu agar bisa digunakan di try (...).|

#### Reference ####
W3Schools. (t.t.). Java try-with-resources. Diakses 26 Desember 2026, dari https://www.w3schools.com/java/java_try_catch_resources.asp
