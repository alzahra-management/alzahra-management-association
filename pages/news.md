---
title: اخبار و مقالات
permalink: /news/
---
<div class="news-list">
{% for post in site.posts %}
<article class="news-row"><div class="news-date">{{ post.date | date: "%d.%m.%Y" }}</div><div><span class="tag">{{ post.category | default: "خبر" }}</span><h3><a href="{{ post.url | relative_url }}">{{ post.title }}</a></h3></div><a class="arrow-link" href="{{ post.url | relative_url }}">←</a></article>
{% else %}<p class="empty-note">هنوز مطلبی منتشر نشده است.</p>{% endfor %}
</div>
