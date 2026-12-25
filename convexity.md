---
layout: default
title: 凸性观察
permalink: /convexity.html
---

<p style="max-width: 640px; margin-bottom: 2em;">
波动率与尾部专栏：期权、凸性与极端行情下的生存纪律。标的给期望，策略决定你能不能活到兑现那天——这里只谈后半句。
</p>

---

{% if site.categories.convexity %}
{% for post in site.categories.convexity %}
- **{{ post.date | date: "%Y-%m-%d" }}** — [{{ post.title }}]({{ post.url | relative_url }})
  {% if post.description %}*{{ post.description }}*{% endif %}
{% endfor %}
{% else %}
*尚未发布凸性观察。*
{% endif %}

---

<p style="margin-top: 3em; padding-top: 1.5em; border-top: 1px solid rgba(255,255,255,.08); text-align: center; color: #94a3b8; font-size: 0.82em;">
  <a href="{{ '/' | relative_url }}" style="color: #38bdf8;">← 返回主页</a>
  &nbsp;·&nbsp;
  © {{ site.time | date: '%Y' }} ZK-Labs Research
</p>
