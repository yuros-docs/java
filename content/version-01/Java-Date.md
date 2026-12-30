---
date: 2026-12-24T09:00:00+07:00
title: "Java Date"
group: "Java"
sorts: 2
terms: "programming-language"
owner: Salsabila Lutfiyah Azizah (1251170094-3C)
description: "ransliterasi dan 5 contoh penggunaan paket java.time untuk tanggal dan waktu di Java"
---

## General
Java modern menggunakan paket java.time (LocalDate, LocalTime, LocalDateTime, DateTimeFormatter).

## Attribute
- `java.time.LocalDate`
- `java.time.LocalTime`
- `java.time.LocalDateTime`
- `java.time.format.DateTimeFormatter`
- `plusDays()` / `format()`

## Example
Berikut 5 contoh penggunaan Java Date.
###  code snipet 1
Menampilkan tanggal hari ini
```
import java.time.LocalDate;
LocalDate hariIni = LocalDate.now();
System.out.println(hariIni);
```
###  code snipet 2
Menampilkan waktu saat ini
```
import java.time.LocalTime;
LocalTime sekarang = LocalTime.now();
System.out.println(sekarang);
```
###  code snipet 3
Menampilkan tanggal dan waktu sekaligus
```
import java.time.LocalDateTime;
LocalDateTime lengkap = LocalDateTime.now();
System.out.println(lengkap);
```
###  code snipet 4
Memformat tanggal dengan DateTimeFormatter
```
import java.time.LocalDateTime;
import java.time.format.DateTimeFormatter;
LocalDateTime now = LocalDateTime.now();
DateTimeFormatter fmt = DateTimeFormatter.ofPattern("dd-MM-yyyy HH:mm:ss");
System.out.println(now.format(fmt));
```
###  code snipet 5
Menambah hari pada tanggal saat ini
```
import java.time.LocalDate;
LocalDate mingguDepan = LocalDate.now().plusDays(7);
System.out.println("7 hari lagi: " + mingguDepan);
```
## Security and Privacy
Gunakan zona waktu (`ZoneId` / `ZonedDateTime`) yang eksplisit saat mencatat log atau timestamp audit lintas server agar urutan peristiwa tidak bias dan tidak membocorkan informasi lingkungan yang tidak perlu.

## Technical Summary
Tipe pada `java.time` bersifat immutable dan thread-safe, sehingga operasi aritmetika seperti `plusDays()` mengembalikan instans baru tanpa memodifikasi nilai aslinya.

## Spesifications
- Bahasa: Java (JDK 8+)
- Paket: java.time, java.time.format

## Compability
| Fitur / Kelas | JDK 8+ | Android | Catatan |
| :--- | :--- | :--- | :--- |
| `LocalDate` & `LocalTime` | Didukung | API 26+ / Desugaring | Lebih aman dari `java.util.Date` |
| `LocalDateTime` | Didukung | API 26+ / Desugaring | Tanpa informasi zona waktu |
| `DateTimeFormatter` | Didukung | API 26+ / Desugaring | *Thread-safe* |

## Reference
Java Date and Time. (t.t.). W3Schools. Diambil 26 Desember 2026, dari https://www.w3schools.com/java/java_date.asp
