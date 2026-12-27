---
lang: id
ref: home
landing: true
permalink: /id/
title: "Ad Blocker iPhone: Blokir Iklan di Game dan Aplikasi"
description: "Ad blocker iPhone yang memblokir iklan dan pelacak di game, aplikasi, dan browser lewat DNS terenkripsi. Bukan VPN, tanpa akun, untuk iOS 26 ke atas."
---
{%- assign img = "/assets/img/en/" -%}
<section class="hero">
  <div>
    <h1>Ad blocker iPhone untuk game dan aplikasi, bukan cuma Safari</h1>
    <p class="lead">Pemblokir iklan Safari hanya bekerja di Safari. Aura bekerja di seluruh iPhone: di game, di aplikasi, dan di browser apa pun. Server iklan dan pelacak tidak pernah dihubungi, jadi tidak ada yang diunduh dari sana.</p>
    {% include cta.html %}
  </div>
  <img class="shot" src="{{ img }}01_protected.webp" alt="Aplikasi Aura (bahasa Inggris) menunjukkan perlindungan aktif" width="600" height="1304" fetchpriority="high">
</section>

<section class="points">
  <div class="card"><h3>Berlaku di semua aplikasi</h3><p>Jaringan iklan dan analitik diblokir di game, aplikasi berita, aplikasi belanja, Chrome, dan Safari, lewat Wi-Fi maupun data seluler.</p></div>
  <div class="card"><h3>Bukan VPN</h3><p>Aura hanya mengganti server DNS, semacam buku telepon yang dipakai aplikasi untuk mencari alamat server. Lalu lintas internet Anda tidak dialihkan, jadi kecepatan dan baterai tidak terpengaruh.</p></div>
  <div class="card"><h3>Tanpa akun</h3><p>Tidak perlu mendaftar, dan Aura tidak menyimpan riwayat penjelajahan. Pencarian alamat dikirim lewat DNS terenkripsi.</p></div>
</section>

<h2>Apa yang dilakukan Aura</h2>
<p>Aplikasi di iPhone terus mencari alamat seperti <code>googleads.g.doubleclick.net</code> atau <code>applovin.com</code>. Aura yang menjawab pencarian itu. Domain iklan, pelacak, serta phishing dan malware yang sudah dikenal tidak diberi alamat. Selebihnya dimuat seperti biasa, dan catatan aktivitas menunjukkan mana yang diblokir.</p>
<div class="gallery">
  <img src="{{ img }}02_no_vpn_games.webp" alt="Permintaan iklan Unity Ads dan AppLovin dari game diblokir" width="600" height="1304" loading="lazy">
  <img src="{{ img }}03_activity.webp" alt="Catatan aktivitas berisi permintaan DNS dari aplikasi" width="600" height="1304" loading="lazy">
  <img src="{{ img }}04_data_saver.webp" alt="Perkiraan data seluler yang dihemat" width="600" height="1304" loading="lazy">
  <img src="{{ img }}10_pause.webp" alt="Jeda perlindungan dengan satu ketukan" width="600" height="1304" loading="lazy">
</div>

<h2>Bandingkan dengan cara lain</h2>
<table class="compare">
  <thead><tr><th></th><th>Pemblokir konten Safari</th><th>Pemblokir berbasis VPN</th><th>Aura</th></tr></thead>
  <tbody>
    <tr><td>Bekerja di aplikasi dan game</td><td>Tidak</td><td>Ya</td><td>Ya</td></tr>
    <tr><td>Lalu lintas lewat terowongan</td><td>Tidak</td><td>Ya</td><td>Tidak</td></tr>
    <tr><td>Menyembunyikan kotak iklan kosong di web</td><td>Ya</td><td>Tergantung aplikasinya</td><td>Tidak</td></tr>
    <tr><td>Memblokir iklan YouTube dan Instagram di aplikasinya</td><td>Tidak</td><td>Tergantung aplikasinya, pemblokiran DNS tidak bisa</td><td>Tidak</td></tr>
  </tbody>
</table>

<h2>Batas yang perlu Anda tahu</h2>
<ul>
  <li>Iklan di <strong>YouTube, Instagram, Facebook, dan TikTok</strong> tidak bisa diblokir, karena berasal dari server yang sama dengan kontennya.</li>
  <li>Aura <strong>bukan VPN</strong>, tidak menyembunyikan alamat IP, dan tidak membuka situs yang diblokir.</li>
  <li>Di game, iklan berhadiah ikut gagal dimuat, sehingga hadiahnya tidak diberikan.</li>
  <li>VPN atau aplikasi DNS lain yang aktif bisa lebih diutamakan daripada Aura.</li>
</ul>

<h2>Cara memasang</h2>
<ol>
  <li>Pasang Aura, lalu ketuk tombol untuk menyiapkan perlindungan (<strong>Set Up Protection</strong> di versi bahasa Inggris). Profil DNS terenkripsi disimpan otomatis.</li>
  <li>Buka <strong>Pengaturan → Umum → Manajemen VPN &amp; Perangkat → DNS</strong>, lalu pilih <strong>Aura</strong>.</li>
  <li>Kembali ke Aura. Aplikasi memeriksa sendiri apakah perlindungan sudah aktif.</li>
</ol>
<p>Aura memerlukan iOS 26 atau lebih baru. Gratis diunduh, dengan uji coba gratis 3 hari, lalu berlangganan.</p>

<h2 id="guides">Panduan</h2>
<ul class="guides-list">
{%- assign gs = site.pages | where: "lang", "id" | where: "layout", "guide" | sort: "order" %}
{%- for g in gs %}
  <li><a href="{{ g.url }}">{{ g.title }}<span>{{ g.description }}</span></a></li>
{%- endfor %}
</ul>

<div class="get-app" style="margin-top:56px">
  <img src="/assets/img/icon-512.png" alt="" width="56" height="56">
  <p class="get-app-title">Coba Aura di iPhone Anda</p>
  {% include cta.html %}
</div>
