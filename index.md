---
layout: default
title: ZK-Labs Research
---

<section class="zk-stats" aria-label="站点数据">
  <div class="zk-stat"><span class="zk-stat-n" data-n="{{ site.posts | size }}">0</span><span class="zk-stat-l">深度报告</span></div>
  <div class="zk-stat"><span class="zk-stat-n" data-n="{{ site.posts | where: 'flagship', true | size }}">0</span><span class="zk-stat-l">旗舰研究</span></div>
  <div class="zk-stat"><span class="zk-stat-n" data-n="{{ site.categories.observation | size }}">0</span><span class="zk-stat-l">市场观察</span></div>
  <div class="zk-stat"><span class="zk-stat-n" data-n="2">0</span><span class="zk-stat-l">经典文献</span></div>
  <div class="zk-stat"><span class="zk-stat-n" data-n="5" data-suffix="级">0</span><span class="zk-stat-l">证据标签体系</span></div>
  <div class="zk-stat"><span class="zk-stat-t">持续更新</span></div>
</section>

## 🏴‍☠️ 旗舰深度研究
{: #flagship }

<div class="zk-flag-grid">
{%- assign flagship_posts = site.posts | where: "flagship", true %}
{% for post in flagship_posts limit:6 %}
<a class="zk-flag-card" href="{{ post.url | relative_url }}">
  <span class="zk-flag-date">{{ post.date | date: "%Y-%m-%d" }}</span>
  <h3>{{ post.title }}</h3>
  <p>{{ post.flagship_summary }}</p>
  <span class="zk-flag-go">阅读报告 →</span>
</a>
{% endfor %}
</div>
<div style="text-align: center; margin-top: 1.6rem;">
  <a class="zk-more-btn" href="{{ '/research.html' | relative_url }}">查看全部旗舰研究 →</a>
</div>
---

## 📡 市场观察

<p style="color: #606060; max-width: 640px;">
实时追踪机构资金流向、ETF 流量分化及大类资产配置信号。与深度研究不同，本专栏聚焦<b>短期可验证的信号</b>。
</p>

{% if site.categories.observation %}
{% for post in site.categories.observation limit:3 %}
- **{{ post.date | date: "%Y-%m-%d" }}** — [{{ post.title }}]({{ post.url | relative_url }})
  {% if post.description %}*{{ post.description }}*{% endif %}
{% endfor %}
{% endif %}

<div style="text-align: center; margin-top: 1.6rem;">
  <a class="zk-more-btn" href="{{ '/observations.html' | relative_url }}">查看全部市场观察 →</a>
</div>

---

## 🌀 凸性观察

<p style="color: #606060; max-width: 640px;">
波动率与尾部专栏：期权、凸性与极端行情下的生存纪律。标的给期望，策略决定你能不能活到兑现那天——这里只谈后半句。
</p>

{% if site.categories.convexity %}
{% for post in site.categories.convexity limit:3 %}
- **{{ post.date | date: "%Y-%m-%d" }}** — [{{ post.title }}]({{ post.url | relative_url }})
  {% if post.description %}*{{ post.description }}*{% endif %}
{% endfor %}
{% endif %}

<div style="text-align: center; margin-top: 1.6rem;">
  <a class="zk-more-btn" href="{{ '/convexity.html' | relative_url }}">查看全部凸性观察 →</a>
</div>

---

## 💬 杂谈

<p style="color: #606060; max-width: 640px;">
不拘形式的随笔：研究之外的思考、行业见闻与方法札记。不追求完整投研框架，也不追短期信号。
</p>

{% if site.categories.musings %}
{% for post in site.categories.musings limit:3 %}
- **{{ post.date | date: "%Y-%m-%d" }}** — [{{ post.title }}]({{ post.url | relative_url }})
  {% if post.description %}*{{ post.description }}*{% endif %}
{% endfor %}
{% endif %}

<div style="text-align: center; margin-top: 1.6rem;">
  <a class="zk-more-btn" href="{{ '/musings.html' | relative_url }}">查看全部杂谈 →</a>
</div>

---


## 📜 经典文献

<p style="color: #606060; max-width: 640px;">
改变行业的原始文献，中英文逐段对照：不做解读，只给原典。
</p>

<div class="zk-flag-grid">
<a class="zk-flag-card" href="{{ '/bitcoin-whitepaper.html' | relative_url }}">
  <span class="zk-flag-date">2008-10-31</span>
  <h3>比特币白皮书 · 中英文对照</h3>
  <p>47 段逐段对照、7 幅原版插图、58 条术语表。</p>
  <span class="zk-flag-go">在线阅读 →</span>
</a>
<a class="zk-flag-card" href="{{ '/whitepaper.html' | relative_url }}">
  <span class="zk-flag-date">2013-11-27 · 2014 修订</span>
  <h3>以太坊白皮书 · 中英文对照</h3>
  <p>178 段逐段对照、6 幅原版插图、125 条术语表。</p>
  <span class="zk-flag-go">在线阅读 →</span>
</a>
</div>
<div style="text-align: center; margin-top: 1.6rem;">
  <a class="zk-more-btn" href="{{ '/classics.html' | relative_url }}">查看全部经典文献 →</a>
</div>

---

## 全部报告

{% for post in site.posts %}
{% unless post.categories contains 'observation' or post.categories contains 'musings' or post.categories contains 'convexity' %}
- **{{ post.date | date: "%Y-%m-%d" }}** — [{{ post.title }}]({{ post.url | relative_url }})
{% endunless %}
{% endfor %}

<div class="zk-page-nav">
  <a href="{{ '/observations.html' | relative_url }}">市场观察</a>
  <span class="zk-nav-sep">·</span>
  <a href="{{ '/convexity.html' | relative_url }}">凸性观察</a>
  <span class="zk-nav-sep">·</span>
  <a href="{{ '/musings.html' | relative_url }}">杂谈</a>
  <span class="zk-nav-sep">·</span>
  <a href="{{ '/classics.html' | relative_url }}">经典文献</a>
  <span class="zk-nav-sep">·</span>
  <a href="{{ '/about.html' | relative_url }}">关于我们</a>
  <span class="zk-nav-sep">·</span>
  <a class="zk-nav-ext" href="https://vix.zklabsresearch.com" target="_blank" rel="noopener">VIX 量化交易训练站 ↗</a>
</div>