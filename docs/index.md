---
layout: default
title: 归档首页
---

{% assign posts = site.posts | sort: "date" | reverse %}
{% if posts.size > 0 %}
## 📅 每日速递（最新：{{ posts.first.date | date: "%Y-%m-%d" }}）

- 🔗 [最新一期直达 →]({{ posts.first.url | relative_url }})
- 📡 [RSS 订阅]({{ '/feed.xml' | relative_url }})

<ul class="archive-list">
{% for post in posts %}
  <li>
    <a href="{{ post.url | relative_url }}">{{ post.date | date: "%Y年%m月%d日" }} · Horizon 每日速递</a>
    <span class="badge">{{ post.lang | upcase }}</span>
  </li>
{% endfor %}
</ul>
{% else %}
暂无日报，敬请期待。
{% endif %}
