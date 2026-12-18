---
layout: default
title: 旗舰深度研究
permalink: /research.html
banner_pill: 旗舰研究
description: 完整的机构级投研框架 — 每一篇都可回溯验证。
---

<p style="max-width: 680px; margin-bottom: 2em;">
旗舰深度研究是 ZK-Labs Research 的核心产出：完整投研框架、五级证据标签、一手数据复算。
每一篇报告都通过 GitHub commit 发布，发布时间由 commit 时间戳锁定，不删不改。
</p>

<div class="zk-flag-grid">
{%- assign flagship_posts = site.posts | where: "flagship", true %}
{% for post in flagship_posts %}
<a class="zk-flag-card" href="{{ post.url | relative_url }}">
  <span class="zk-flag-date">{{ post.date | date: "%Y-%m-%d" }}</span>
  <h3>{{ post.title }}</h3>
  <p>{{ post.flagship_summary }}</p>
  <span class="zk-flag-go">阅读报告 →</span>
</a>
{% endfor %}
</div>

## 📜 经典文献

<div class="zk-flag-grid">
<a class="zk-flag-card" href="{{ '/bitcoin-whitepaper.html' | relative_url }}">
  <span class="zk-flag-date">2008-10-31</span>
  <h3>比特币白皮书 · 中英文对照</h3>
  <p>47 段逐段对照、7 幅原版插图、58 条术语表。底本为 bitcoin.org 原版 PDF，可在线阅读或下载。</p>
  <span class="zk-flag-go">在线阅读 →</span>
</a>
<a class="zk-flag-card" href="{{ '/whitepaper.html' | relative_url }}">
  <span class="zk-flag-date">2013-11-27 · 2014 修订</span>
  <h3>以太坊白皮书 · 中英文对照</h3>
  <p>178 段逐段对照、6 幅原版插图、125 条术语表。底本为 ethereum.org 现行正文，可在线阅读或下载。</p>
  <span class="zk-flag-go">在线阅读 →</span>
</a>
</div>

---

<p style="margin-top: 3em; padding-top: 1.5em; border-top: 1px solid rgba(255,255,255,.08); text-align: center; color: #94a3b8; font-size: 0.82em;">
  <a href="{{ '/' | relative_url }}" style="color: #38bdf8;">← 返回主页</a>
  &nbsp;·&nbsp;
  © {{ site.time | date: '%Y' }} ZK-Labs Research
</p>
