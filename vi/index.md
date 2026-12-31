---
lang: vi
ref: home
landing: true
permalink: /vi/
title: "Chặn quảng cáo iPhone trong game và ứng dụng"
description: "Chặn quảng cáo và trình theo dõi trên iPhone trong game, ứng dụng và trình duyệt bằng DNS mã hóa. Không phải VPN, không cần tài khoản, cho iOS 26 trở lên."
---
{%- assign img = "/assets/img/en/" -%}
<section class="hero">
  <div>
    <h1>Chặn quảng cáo trên iPhone, cả trong game và ứng dụng</h1>
    <p class="lead">Trình chặn quảng cáo cho Safari chỉ có tác dụng trong Safari. Aura hoạt động trên toàn bộ iPhone: trong game, ứng dụng và mọi trình duyệt. Máy không kết nối tới các máy chủ quảng cáo và theo dõi bị chặn, nên không có gì được tải về từ đó.</p>
    {% include cta.html %}
  </div>
  <img class="shot" src="{{ img }}01_protected.webp" alt="Màn hình Aura (giao diện tiếng Anh) cho thấy tính năng bảo vệ đang bật" width="600" height="1304" fetchpriority="high">
</section>

<section class="points">
  <div class="card"><h3>Không chỉ Safari</h3><p>Các mạng quảng cáo và dịch vụ phân tích bị chặn trong game, ứng dụng đọc báo, ứng dụng mua sắm, Chrome và Safari, dù bạn dùng Wi-Fi hay dữ liệu di động.</p></div>
  <div class="card"><h3>Không phải VPN</h3><p>Aura chỉ thay máy chủ DNS, tức là cuốn danh bạ mà ứng dụng dùng để tìm địa chỉ máy chủ. Lưu lượng mạng không đi qua đường hầm nào, nên máy không chậm đi và không tốn thêm pin.</p></div>
  <div class="card"><h3>Không cần tài khoản</h3><p>Bạn không phải đăng ký, và Aura không lưu lịch sử duyệt web. Các lượt tra cứu địa chỉ được gửi qua DNS mã hóa.</p></div>
</section>

<h2>Aura làm gì</h2>
<p>Ứng dụng trên iPhone liên tục hỏi những địa chỉ như <code>googleads.g.doubleclick.net</code> hay <code>applovin.com</code>. Aura không trả địa chỉ cho các tên miền quảng cáo, theo dõi, lừa đảo và mã độc đã biết. Phần còn lại vẫn tải bình thường. Trong nhật ký hoạt động, bạn xem được tên miền nào đã bị chặn và tên miền nào được cho qua.</p>
<div class="gallery">
  <img src="{{ img }}02_no_vpn_games.webp" alt="Yêu cầu quảng cáo của Unity Ads và AppLovin từ game bị chặn" width="600" height="1304" loading="lazy">
  <img src="{{ img }}03_activity.webp" alt="Nhật ký hoạt động với các yêu cầu DNS từ ứng dụng" width="600" height="1304" loading="lazy">
  <img src="{{ img }}04_data_saver.webp" alt="Ước tính dung lượng dữ liệu di động tiết kiệm được" width="600" height="1304" loading="lazy">
  <img src="{{ img }}10_pause.webp" alt="Tạm dừng bảo vệ bằng một chạm" width="600" height="1304" loading="lazy">
</div>

<h2>So với các cách khác</h2>
<table class="compare">
  <thead><tr><th></th><th>Trình chặn cho Safari</th><th>Trình chặn dùng VPN</th><th>Aura</th></tr></thead>
  <tbody>
    <tr><td>Có tác dụng trong ứng dụng và game</td><td>Không</td><td>Có</td><td>Có</td></tr>
    <tr><td>Đưa lưu lượng qua đường hầm</td><td>Không</td><td>Có</td><td>Không</td></tr>
    <tr><td>Ẩn khung quảng cáo trống trên trang web</td><td>Có</td><td>Tùy ứng dụng</td><td>Không</td></tr>
    <tr><td>Chặn quảng cáo trong ứng dụng YouTube và Facebook</td><td>Không</td><td>Tùy ứng dụng, chặn bằng DNS thì không được</td><td>Không</td></tr>
  </tbody>
</table>

<h2>Những điều Aura không làm được</h2>
<ul>
  <li>Quảng cáo trên <strong>YouTube, Facebook, Instagram và TikTok</strong> không chặn được, vì chúng đến từ cùng máy chủ với nội dung.</li>
  <li>Aura <strong>không phải VPN</strong>, không ẩn địa chỉ IP và không dùng để vào trang web bị chặn.</li>
  <li>Trong game, video xem để nhận thưởng cũng không tải được, nên bạn sẽ không nhận được phần thưởng đó.</li>
  <li>Nếu bạn đang bật VPN hoặc ứng dụng DNS khác, cài đặt DNS của ứng dụng đó có thể được ưu tiên hơn Aura.</li>
</ul>

<h2>Cách cài đặt</h2>
<ol>
  <li>Cài Aura rồi chạm vào <strong>Thiết lập bảo vệ</strong>. Hồ sơ DNS mã hóa được lưu tự động.</li>
  <li>Mở <strong>Cài đặt → Cài đặt chung → Quản lý VPN &amp; thiết bị → DNS</strong>, rồi chọn <strong>Aura</strong>.</li>
  <li>Quay lại Aura. Ứng dụng tự kiểm tra xem tính năng bảo vệ đã bật chưa.</li>
</ol>
<p>Aura cần iOS 26 trở lên. Ứng dụng tải về miễn phí, có 3 ngày dùng thử miễn phí, sau đó cần đăng ký trả phí.</p>
<p>Bạn chủ yếu muốn bớt quảng cáo khi chơi game? Hãy đọc <a href="/vi/cach-chan-quang-cao-trong-game-iphone/">cách chặn quảng cáo trong game trên iPhone</a>, có cả những cách miễn phí không cần Aura.</p>

<h2 id="guides">Hướng dẫn</h2>
<ul class="guides-list">
{%- assign gs = site.pages | where: "lang", "vi" | where: "layout", "guide" | sort: "order" %}
{%- for g in gs %}
  <li><a href="{{ g.url }}">{{ g.title }}<span>{{ g.description }}</span></a></li>
{%- endfor %}
</ul>

<div class="get-app" style="margin-top:56px">
  <img src="/assets/img/icon-512.png" alt="" width="56" height="56">
  <p class="get-app-title">Dùng thử Aura trên iPhone của bạn</p>
  {% include cta.html %}
</div>
