---
date: 2026-12-24T09:00:00+07:00
title: "title"
group: ""
sorts: 1
terms: "programing"
owner: your name
description: "content description"
---
----

## General
Variabel di Java berfungsi sebagai tempat menyimpan nilai data di memori. Setiap kali membuat variabel di Java, kita harus menuliskan tipe datanya dulu, Variabel juga bisa dibuat dulu tanpa langsung diisi, lalu diisi atau ditimpa nilainya di baris berikutnya 
sedangkan Print Variabel hanya Untuk mencetak isi variabel ke konsol, Java memakai `System.out.println()`. Operator `+` punya dua peran berbeda sesuai tipe datanya serta jika teks dan penjumlahan angka dicampur di satu `println`, bungkus penjumlahannya dengan tanda kurung `(...)` supaya dihitung dulu sebelum digabung dengan teks.
dan multiple variable ialah gabungan beberapa variabel dengan tipe data yang sama, kita bisa menuliskannya dalam satu baris dipisahkan koma.

## Attribute
1. String: digunakan untuk Menyimpan teks, ditambahkan dengan tanda petik ganda (`"..."`) 
2. int: digunakan Menyimpan suatu bilangan bulat tanpa adanya tambahan tanda koma
3. float: digunakan Menyimpan bilangan desimal dengan diakhiri huruf 'f'
4. char: Berfungsi Menyimpan satu karakter tunggal, dibungkus petik tunggal (`'...'`)
5. boolean: berfungsi Menyimpan nilai logika dalam menentukan unsur `true` atau `false` 

## Example

###  code snipet 1

### Code snippet 1: Deklarasi Variabel

</>Java
public class Contoh02_PrintDanGabung {
    public static void main(String[] args) {
        String namaDepan = "Anifa ";
        String namaBelakang = "Kelas 3C";
        String namaLengkap = namaDepan + namaBelakang;
        System.out.println("Halo, " + namaLengkap);

        int nilaiTugas = 85;
        int nilaiUjian = 90;

        // Penjumlahan angka
        System.out.println(nilaiTugas + nilaiUjian);

        // Pakai kurung agar dihitung dulu sebelum digabung teks
        System.out.println("Total Nilai (pakai kurung): " + (nilaiTugas + nilaiUjian));
        System.out.println("Tanpa kurung (jadi teks)  : " + nilaiTugas + nilaiUjian);
    }
}


### code snipet 2

</> Java
public class Contoh03_MultipleVariables {
    public static void main(String[] args) {
        int nilaiSql = 88, nilaiJava = 90, nilaiDart = 86;
        System.out.println("Jumlah 3 nilai: " + (nilaiSql + nilaiJava + nilaiDart));

        int tugas1, tugas2, tugas3;
        tugas1 = tugas2 = tugas3 = 100;
        System.out.println("Total tugas: " + (tugas1 + tugas2 + tugas3));
    }
}


###  code snipet 3

public class Contoh04_IdentifiersDanFinal {
    public static void main(String[] args) {
        final int MENIT_PER_JAM = 60;
        final int NILAI_KKM = 75;

        int durasiBelajarJam = 2;
        int totalMenit = durasiBelajarJam * MENIT_PER_JAM;

        System.out.println("Durasi belajar : " + totalMenit + " menit");
        System.out.println("Batas KKM      : " + NILAI_KKM);

        // Baris di bawah akan error kalau diaktifkan:
        // NILAI_KKM = 80;
    }
}


###  code snipet 4

```java
public class Contoh05_RealLifeMahasiswa {
    public static void main(String[] args) {
        // Data Mahasiswa
        String namaMahasiswa = "Anifa";
        int nim = 2303003;
        int umur = 20;
        float biayaUkt = 3500000.0f;
        char gradeAlgoritma = 'A';

        System.out.println("=== Data Mahasiswa ===");
        System.out.println("Nama  : " + namaMahasiswa);
        System.out.println("NIM   : " + nim);
        System.out.println("Umur  : " + umur + " tahun");
        System.out.println("UKT   : Rp" + biayaUkt);
        System.out.println("Grade : " + gradeAlgoritma);

        // Luas Ruang Kelas
        int panjang = 10;
        int lebar = 8;
        int luas = panjang * lebar;

        System.out.println("\n=== Luas Ruang Kelas ===");
        System.out.println("Panjang : " + panjang + " m");
        System.out.println("Lebar   : " + lebar + " m");
        System.out.println("Luas    : " + luas + " m2");
    }
}

###  code snipet  5
```java
public class Contoh01_VariabelDasar {
    public static void main(String[] args) {
        String nama = "Anifa";
        int nomorAbsen = 3;
        float ipk = 3.85f;
        char predikat = 'A';
        boolean aktif = true;

        System.out.println("Nama       : " + nama);
        System.out.println("Absen      : " + nomorAbsen);
        System.out.println("IPK        : " + ipk);
        System.out.println("Predikat   : " + predikat);
        System.out.println("Aktif      : " + aktif);

        // Mengubah nilai variabel
        ipk = 3.92f;
        System.out.println("IPK baru   : " + ipk);
    }
}



## Security and privacy

1. Lindungi data sensitif. Jangan tulis kata sandi atau data pribadi langsung di kode, dan simpan di variabel hanya selama program memerlukannya.
2. Pilih tipe yang sesuai. Misalnya, pakai int untuk bilangan bulat dan BigDecimal untuk uang.
3. Validasi input. Periksa data dari pengguna sebelum program Anda memprosesnya.
4. Cegah pengisian ulang. Pakai final untuk variabel yang nilainya tidak akan Anda ganti, dan ingat bahwa isi objek mutable masih bisa berubah.
5. Batasi akses. Atur field dengan private, protected, atau public. Modifier ini tidak berlaku untuk variabel lokal dan tidak mengenkripsi data.
6. Cegah kebocoran. Jangan tampilkan informasi sensitif lewat System.out.println(), log, atau pesan error.

## Technical Summary

1. String: simpan teks dalam petik ganda ("...").
2. int: simpan bilangan bulat.
3. float: simpan bilangan desimal dan akhiri nilainya dengan f, misalnya 3.5f.
4. char: simpan satu karakter dalam petik tunggal ('A').
5. boolean: simpan true atau false.

## Spesifications

tidak memiliki spesifikasi khusus

## Compability

Java mendukung int, float, char, boolean, dan String sejak versi 1.0, jadi Anda bisa memakainya di JDK untuk Windows, macOS, dan Linux. Untuk var pada variabel lokal, pakai Java 10 atau yang lebih baru.

## Reference

list of reference for documentation compilation, Use APA Style of citation
- [Java Variables (W3Schools)](https://www.w3schools.com/java/java_variables.asp)
- [Java Print Variables (W3Schools)](https://www.w3schools.com/java/java_variables_print.asp)
- [Java Multiple Variables (W3Schools)](https://www.w3schools.com/java/java_variables_multiple.asp)
- [Java Identifiers (W3Schools)](https://www.w3schools.com/java/java_variables_identifiers.asp)
- [Java Constants / Final (W3Schools)](https://www.w3schools.com/java/java_variables_final.asp)
- [Java Variables Real-Life Examples (W3Schools)](https://www.w3schools.com/java/java_variables_reallife.asp)

