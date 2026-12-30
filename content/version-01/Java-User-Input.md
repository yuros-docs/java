---
date: 2026-12-24T09:00:00+07:00
title: "Java User Input"
group: "Java"
sorts: 1
terms: "programming-language"
owner: Salsabila Lutfiyah Azizah (1251170094-3C)
description: "Transliterasi dan 5 contoh penggunaan kelas Scanner untuk input pengguna di Java"
---

## General
Kelas Scanner dari paket java.util digunakan untuk mendapatkan input dari pengguna melalui keyboard. Method umum di antaranya: Nextlnt() (bilangan bulat), nextDouble() (desimal), nextBoolean(). Input yang tidak sesuai tipe memunculkan InputMismatchException.

## Attribute
- `java.util.Scanner`
- `nextLine()`
- `nextInt()`
- `nextDouble()`
- `nextBoolean()`
- `hasNextInt()`

## Example
Berikut 5 contoh penggunaan Java User Input.
###  code snipet 1
Membaca input teks (String) dengan nextLine()
```
import java.util.Scanner;
Scanner sc = new Scanner(System.in);
String nama = sc.nextLine();
System.out.println("Halo " + nama);
```
###  code snipet 2
Membaca input bilangan bulat (int) dengan nextInt()
```
Scanner sc = new Scanner(System.in);
int umur = sc.nextInt();
System.out.println("Umur: " + umur);
```
###  code snipet 3
Membaca input bilangan desimal (double) dengan nextDouble() 
```
Scanner sc = new Scanner(System.in);
double gaji = sc.nextDouble();
System.out.println("Gaji: " + gaji);
```
###  code snipet 4
Membaca input boolean dengan nextBoolean()
```
Scanner sc = new Scanner(System.in);
boolean aktif = sc.nextBoolean();
System.out.println("Status aktif: " + aktif);
```
###  code snipet 5
Validasi apakah input berupa angka dengan hasNextInt()
```
Scanner sc = new Scanner(System.in);
if (sc.hasNextInt()) {
  System.out.println("Angka valid: " + sc.nextInt());
} else {
  System.out.println("Input bukan angka!");
}
```
## Security and Privacy
Validasi tipe dan batasi panjang input dari `System.in` sebelum diproses ke logika bisnis, query, atau penyimpanan agar terhindar dari *parsing error*, *integer overflow*, maupun *injection*. Tutup `Scanner` dengan bijak saat tidak lagi diperlukan.

## Technical Summary
`Scanner` membungkus aliran input seperti `System.in` dan melakukan tokenisasi berbasis *delimiter* (default spasi/baris baru), sehingga pengecekan seperti `hasNextInt()` atau penanganan `InputMismatchException` membantu menjaga stabilitas program CLI.

## Spesifications
- Bahasa: Java
- Paket: `java.util.Scanner`
- Sumber Input: Standard Input (`System.in`)

## Compability
| Fitur / Kelas | JDK 8+ | Android | Catatan |
| :--- | :--- | :--- | :--- |
| `java.util.Scanner` | Didukung | Didukung | Umum untuk CLI / latihan |
| `nextInt()` / `nextDouble()` | Didukung | Didukung | Melempar `InputMismatchException` jika tidak cocok |
| `hasNextInt()` | Didukung | Didukung | Berguna untuk validasi sebelum baca |

## Reference
Java User Input (Scanner class). (t.t.). W3Schools. Diambil 26 Desember 2026, dari https://www.w3schools.com/java/java_user_input.asp
