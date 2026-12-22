<div align="right">

[English](README.md) · **Bahasa Indonesia**

</div>

# Bioskopin: aplikasi pemesanan tiket bioskop

[![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)](#tech-stack)
[![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)](#tech-stack)

Bioskopin memungkinkan penonton melihat film yang sedang tayang, memilih tanggal dan jam, membayar, lalu melihat invoice. Tab memisahkan film yang sedang tayang dan yang akan datang.

**Bentuk produk:** aplikasi seluler Android dan iOS. Ini studi UI dengan film contoh, bukan layanan tiket.

## Daftar isi

- [Latar belakang](#latar-belakang)
- [Fitur](#fitur)
- [Arsitektur](#arsitektur)
- [Tech stack](#tech-stack)
- [Pengujian](#pengujian)
- [Status](#status)
- [Memulai](#memulai)
- [Penulis](#penulis)

## Latar belakang

Aplikasi bioskop punya alur pendek dan lurus dari poster ke tiket. Proyek ini melatih alur itu di Flutter, dengan potongan tiket bergaris titik dan bilah bawah untuk bioskop, makanan, dan profil.

## Fitur

**Film**
- Tab Sedang Tayang dan Segera Tayang.
- Halaman film dengan poster dan detail.

**Pemesanan**
- Pilihan tanggal dan jam tayang.
- Layar pembayaran.
- Invoice bergaya potongan tiket.

## Arsitektur

```mermaid
flowchart LR
    U["Pengguna"] --> S["Layar Flutter"]
    S --> W["Widget dan tema bersama"]
    S --> D["Data contoh di Dart<br/>tanpa back end"]
```

## Tech stack

| Lapisan | Teknologi |
| --- | --- |
| Bahasa dan framework | Flutter, Dart (SDK `>=3.0.2 <4.0.0`) |
| Antarmuka | Google Fonts |

## Pengujian

Belum ada tes proyek. Satu-satunya tes adalah tes counter bawaan `flutter create`, dan tidak sesuai dengan aplikasi ini.

## Status

Proyek slicing UI untuk latihan dan portofolio. Layar memakai data contoh statis: tidak ada back end, login sungguhan, atau pembayaran, dan kodenya belum siap produksi.

## Memulai

### Prasyarat

- Flutter 3.10 atau rilis 3.x yang lebih baru (Dart SDK `>=3.0.2 <4.0.0`)

### Menjalankan

```bash
git clone https://github.com/Rizky28eka/bioskopin.git
cd bioskopin
flutter pub get
flutter run
```

## Penulis

**Rizky Eka Haryadi**  
[GitHub](https://github.com/Rizky28eka) · [LinkedIn](https://www.linkedin.com/in/rizky28eka/) · [Portfolio](https://heyeka.io)
