---
lang: ar
ref: home
landing: true
permalink: /ar/
title: "مانع إعلانات للآيفون يعمل في التطبيقات والألعاب"
description: "يحجب Aura الإعلانات وأدوات التتبع في تطبيقات الآيفون وألعابه، لا في Safari فقط. DNS مشفّر بلا نفق VPN وبلا حساب. يتطلب iOS 26 أو أحدث، مع تجربة مجانية 3 أيام."
---
<style>html{direction:rtl}html .langs[open]{right:auto;left:16px}html .compare th,html .compare td{text-align:right}html h1,html h2,html h3{letter-spacing:0}</style>

<section class="hero" dir="rtl">
<div>
<h1>مانع إعلانات للآيفون يعمل في التطبيقات والألعاب</h1>
<p class="lead">مانعات الإعلانات الخاصة بمتصفح Safari لا تعمل خارجه. أما Aura فيعمل على مستوى الآيفون كله: في التطبيقات والألعاب والمتصفحات. لا يحصل الهاتف على عناوين خوادم الإعلانات والتتبع، فلا يُحمَّل منها شيء.</p>
{% include cta.html %}
</div>
<img class="shot" src="/assets/img/en/01_protected.webp" alt="شاشة Aura والحماية مفعّلة، الواجهة بالإنجليزية" width="600" height="1304" fetchpriority="high">
</section>

<section class="points">
<div class="card"><h3>ليس في Safari فقط</h3><p>تُحجب شبكات الإعلانات وخدمات التحليل في الهاتف كله: في الألعاب وتطبيقات الأخبار والتسوق، وفي Chrome وSafari.</p></div>
<div class="card"><h3>بلا نفق VPN</h3><p>يغيّر Aura خادم DNS الذي يسأله الآيفون، ولا شيء غير ذلك. لا يُعاد توجيه بياناتك، فلا يبطئ الإنترنت ولا يستنزف البطارية.</p></div>
<div class="card"><h3>بلا حساب</h3><p>لا حاجة إلى التسجيل، ولا يحتفظ Aura بسجل تصفحك. طلبات DNS مشفّرة، فلا يستطيع صاحب شبكة Wi‑Fi العامة قراءتها.</p></div>
</section>

<h2>كيف يعمل</h2>
<p>نظام DNS يشبه دليل الهاتف: تستخدمه التطبيقات لتعرف عنوان الخادم الذي تريد الاتصال به. وهي تسأل باستمرار عن عناوين مثل <code>googleads.g.doubleclick.net</code> و<code>applovin.com</code>. حين يكون السؤال عن شبكة إعلانات أو أداة تتبع أو موقع معروف بالتصيّد أو البرامج الضارة، لا يعطي Aura العنوان. وكل ما عدا ذلك يعمل كالمعتاد.</p>
<p>في التطبيق سجل مباشر يعرض العناوين التي طلبها هاتفك وما حُجب منها. وإذا تصرّف أحد التطبيقات على نحو غريب، يمكنك إيقاف الحماية مؤقتًا بلمسة واحدة.</p>

<h2>مقارنة</h2>
<table class="compare">
<thead><tr><th></th><th>مانع إعلانات Safari</th><th>مانع إعلانات عبر VPN</th><th>Aura</th></tr></thead>
<tbody>
<tr><td>يعمل في التطبيقات والألعاب</td><td>لا</td><td>نعم</td><td>نعم</td></tr>
<tr><td>يمرّر البيانات عبر نفق</td><td>لا</td><td>نعم</td><td>لا</td></tr>
<tr><td>يشغل مكان VPN على الهاتف</td><td>لا</td><td>نعم</td><td>لا</td></tr>
<tr><td>يخفي مربعات الإعلانات الفارغة في المواقع</td><td>نعم</td><td>بحسب التطبيق</td><td>لا</td></tr>
</tbody>
</table>

<h2>ما لا يفعله Aura</h2>
<p>ليس Aura تطبيق VPN، ولا يخفي عنوان IP الخاص بك. ولا يحجب إعلانات YouTube وInstagram وFacebook وTikTok، لأنها تأتي من الخوادم نفسها التي تأتي منها المقاطع والمنشورات. كما لا يمكنه إزالة إعلان يعرضه تطبيق من خوادمه الخاصة.</p>

<h2>طريقة الإعداد</h2>
<ol>
<li>ثبّت Aura واضغط «إعداد الحماية». يحفظ التطبيق ملف DNS مشفّرًا على الآيفون.</li>
<li>افتح <strong>الإعدادات ← عام ← VPN وإدارة الأجهزة ← DNS</strong> واختر <strong>Aura</strong>.</li>
<li>ارجع إلى Aura، وسيتحقق التطبيق بنفسه من أن الحماية تعمل.</li>
</ol>
<p>يتطلب Aura نظام iOS 26 أو أحدث. التنزيل مجاني، والفترة التجريبية المجانية 3 أيام، وبعدها يلزم اشتراك أسبوعي أو سنوي. يظهر السعر بعملة بلدك في App Store.</p>

<h2 id="guides">أدلة الاستخدام</h2>
<ul class="guides-list">
{%- assign gs = site.pages | where: "lang", "ar" | where: "layout", "guide" | sort: "order" %}
{%- for g in gs %}
<li><a href="{{ g.url }}">{{ g.title }}<span>{{ g.description }}</span></a></li>
{%- endfor %}
</ul>

<div class="get-app" style="margin-top:56px">
<img src="/assets/img/icon-512.png" alt="" width="56" height="56">
<p class="get-app-title">جرّب Aura على الآيفون</p>
{% include cta.html %}
</div>
