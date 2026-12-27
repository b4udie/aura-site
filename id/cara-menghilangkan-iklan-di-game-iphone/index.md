---
layout: guide
lang: id
ref: games
order: 1
permalink: /id/cara-menghilangkan-iklan-di-game-iphone/
title: "Cara Menghilangkan Iklan di Game iPhone"
description: "Cara menghilangkan iklan di game iPhone dengan blokir DNS: langkah demi langkah, iklan yang tetap muncul, dan pilihan gratis tanpa aplikasi tambahan."
date: 2026-12-27
faq:
  - q: "Apakah iklan di game iPhone bisa dihilangkan?"
    a: "Sebagian besar bisa. Pemblokir berbasis DNS membuat iPhone tidak bisa menemukan server jaringan iklan, sehingga banner dan iklan layar penuh biasanya gagal dimuat. Iklan yang dikirim dari server milik game itu sendiri tidak bisa diblokir dengan cara ini."
  - q: "Kenapa saya tidak dapat hadiah setelah iklan diblokir?"
    a: "Iklan berhadiah, yang memberi koin atau nyawa setelah Anda menonton video, berasal dari jaringan iklan yang sama. Kalau videonya tidak bisa dimuat, game tidak memberikan hadiah. Jika Anda memang ingin hadiahnya, jeda dulu pemblokirnya, tonton videonya, lalu aktifkan lagi."
  - q: "Apakah ad blocker Safari bisa menghilangkan iklan di game?"
    a: "Tidak. Pemblokir konten Safari hanya bekerja di dalam Safari. Game tidak melewati Safari, jadi pemblokir semacam itu tidak bisa melihat atau menghentikan iklan di dalamnya. Untuk game, pemblokiran harus berlaku di seluruh iPhone, misalnya lewat DNS."
  - q: "Apakah Aura bisa membuka situs yang diblokir?"
    a: "Tidak. Aura bukan VPN dan tidak menyembunyikan alamat IP Anda. Fungsinya memblokir domain iklan, pelacak, dan situs berbahaya yang sudah dikenal. Aura tidak dibuat untuk membuka akses ke situs yang diblokir."
  - q: "Apakah ada cara gratis untuk menghilangkan iklan di game?"
    a: "Ada. Untuk game offline, aktifkan Mode Pesawat. Anda juga bisa memasang profil DNS publik secara manual, misalnya dari AdGuard DNS. Pemasangannya lebih banyak langkah, tetapi tidak perlu berlangganan aplikasi."
---
<div class="answer" markdown="1">
**Jawaban singkat:** sebagian besar iklan di game iPhone bisa dihilangkan dengan memblokir jaringan iklan lewat DNS. Ad blocker Safari tidak bekerja di dalam game, tetapi pemblokir DNS bekerja: iPhone tidak bisa menemukan server iklan, jadi banner dan video sering gagal dimuat. Iklan berhadiah juga ikut berhenti.
</div>

## Kenapa game gratis penuh iklan

Banyak game gratis mendapat uang dari iklan. Pembuat game memasukkan potongan kode milik jaringan iklan ke dalam gamenya. Setiap ada jeda, misalnya setelah satu level selesai, kode itu meminta iklan ke server jaringan tersebut.

Sebelum meminta, iPhone harus tahu dulu di mana server itu berada. Di sinilah **DNS** bekerja. DNS itu seperti buku telepon yang dipakai aplikasi untuk mencari alamat server: game bertanya "di mana `unityads.unity3d.com`?", lalu mendapat alamat untuk dihubungi. Kalau pertanyaan itu tidak dijawab, iklan tidak pernah diunduh.

Contoh alamat jaringan iklan yang sering dipanggil game:

- **Google AdMob**: `googleads.g.doubleclick.net`
- **Unity Ads**: `unityads.unity3d.com`
- **AppLovin**: `applovin.com` dan subdomainnya

Iklan yang diblokir tidak diunduh, jadi kuota data Anda juga tidak terpakai untuk iklan itu.

## Cara menghilangkan iklan di game iPhone dengan Aura

Aura adalah aplikasi yang menyiapkan blokir DNS ini untuk Anda. Aura menyimpan profil DNS terenkripsi memakai pengaturan DNS bawaan Apple. Ini **bukan VPN**: tidak ada terowongan dan lalu lintas internet Anda tidak dialihkan, hanya server DNS yang berganti. Kecepatan dan baterai tidak terpengaruh, dan slot VPN tetap bisa dipakai.

1. Pasang Aura (perlu iOS 26 atau lebih baru), lalu ketuk tombol untuk menyiapkan perlindungan (**Set Up Protection** di versi bahasa Inggris). Profil DNS disimpan otomatis di iPhone.
2. Buka **Pengaturan**, lalu ketuk **Umum**.
3. Gulir ke baris paling bawah, **Manajemen VPN & Perangkat**.
4. Ketuk **DNS**. Saat ini pilihannya masih otomatis.
5. Pilih **Aura**.
6. Kembali ke Aura. Aplikasi akan memeriksa sendiri apakah perlindungan sudah aktif.
7. Mainkan game sebentar, lalu buka catatan aktivitas (**Activity**) di Aura. Anda akan melihat alamat apa saja yang dicari iPhone, mana yang diblokir dan mana yang diizinkan.

<img class="step" src="/assets/img/en/02_no_vpn_games.webp" alt="Layar Aura (bahasa Inggris) menampilkan permintaan Unity Ads dan AppLovin dari game yang diblokir" width="600" height="1304" loading="lazy">

Filter iklan dan pelacak (**Ads & Trackers**) punya dua tingkat, Standard dan Strict. Kalau iklan masih muncul, coba **Strict**. Daftar blokirnya berasal dari daftar komunitas publik seperti AdGuard DNS filter, OISD, dan AdAway.

Aura gratis diunduh, ada uji coba gratis 3 hari, setelah itu berlangganan mingguan atau tahunan. Harganya tertera di App Store.

## Yang tidak bisa diblokir

Sebelum memasang pemblokir apa pun, sebaiknya Anda tahu batasnya:

- **Iklan berhadiah ikut gagal.** Tawaran "tonton video untuk dapat koin" memakai jaringan iklan yang sama. Tanpa video, hadiahnya tidak diberikan.
- **Kadang muncul kotak kosong** atau pesan bahwa iklan tidak tersedia. Itu reaksi game karena jaringan iklannya diblokir.
- **Iklan dari server game sendiri tetap muncul,** misalnya promosi toko di dalam game.
- **Game bisa berperilaku aneh.** Kalau game menunggu iklan sebelum melanjutkan, jeda Aura sebentar dengan satu ketukan, lalu aktifkan lagi.
- **Iklan di YouTube, Instagram, Facebook, dan TikTok tidak bisa diblokir** oleh pemblokir DNS mana pun, karena dikirim dari server yang sama dengan kontennya.
- **VPN atau aplikasi DNS lain bisa mengambil alih.** Pengaturan DNS miliknya dapat lebih diutamakan daripada Aura.
- **Bukan alat anti blokir.** Aura tidak membuka situs yang diblokir dan tidak menyembunyikan alamat IP.

## Cara lain menghilangkan iklan di game

- **Beli opsi "hapus iklan"** di dalam game, kalau tersedia. Untuk game yang Anda mainkan setiap hari, ini sering paling rapi, dan uangnya sampai ke pembuat game.
- **Mode Pesawat.** Gratis dan cukup ampuh untuk game offline. Kekurangannya, fitur online seperti multiplayer, papan peringkat, dan penyimpanan cloud ikut mati. Pastikan Wi-Fi juga mati.
- **Pasang profil DNS publik sendiri,** misalnya AdGuard DNS atau NextDNS. Cara kerjanya sama-sama di tingkat DNS. Pemasangannya lebih panjang, dan profil gratis AdGuard DNS tidak menampilkan catatan per aplikasi.
- **Pemblokir konten Safari** (1Blocker, AdGuard for Safari) bagus untuk menjelajah web di Safari, tetapi tidak bekerja di dalam game.

**Durasi Layar** tidak termasuk pilihan: fitur itu tidak memblokir iklan.

Ingin memblokir iklan dan pelacak di aplikasi lain juga? Lihat [ad blocker iPhone untuk game dan aplikasi](/id/).
