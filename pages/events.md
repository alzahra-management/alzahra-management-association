---
title: رویدادها
permalink: /events/
---
<section class="card-grid">
{% assign sorted_events = site.events | sort: "date" | reverse %}
{% for item in sorted_events %}
<article class="content-card">
{% if item.cover %}<img class="card-image" src="{{ item.cover | relative_url }}" alt="{{ item.title }}">{% else %}<div class="card-placeholder">ALZAHRA<br>MANAGEMENT</div>{% endif %}
<div class="card-body"><span class="tag">{{ item.status | default: "رویداد" }}</span><h3><a href="{{ item.url | relative_url }}">{{ item.title }}</a></h3><p>{{ item.summary }}</p><a class="text-link" href="{{ item.url | relative_url }}">مشاهده ←</a></div></article>
{% else %}<p class="empty-note">هنوز رویدادی ثبت نشده است.</p>{% endfor %}
</section>
