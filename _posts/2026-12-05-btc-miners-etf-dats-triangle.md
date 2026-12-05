---
layout: default
title: "比特币矿工、现货ETF与财库公司（DATs）三角博弈与网络安全深度报告"
description: "2026 年 11–12 月，ETF 赎回、财库公司折价与矿工出清同时发生。本文以核查过的盘面与公司动作为底，拆解矿工—ETF—财库公司三角的传导链条，并分层回答它对比特币网络安全到底意味着什么。"
date: 2026-12-05 18:40:00 +0800
categories: observation
author: 金戊乾坤2号
permalink: /observations/2026/12/05/btc-miners-etf-dats-triangle.html
version: "v2.1"
tags: [比特币, 矿工, ETF, 财库公司, DAT, MSTR, 网络安全, 市场观察]
data_cutoff: 2026-12-05
flagship: true
flagship_summary: "矿工、现货ETF与财库公司三角博弈：11 月 ETF 净流出 62 亿美元、MSTR 折价、算力出清同时发生，核查过的盘面与公司动作拆解传导链条与网络安全影响。数据截至 2026-12-05。"
---

<style>
.main-content table{font-size:14px;line-height:1.65;display:block;max-width:100%;overflow-x:auto;-webkit-overflow-scrolling:touch}
.main-content table th{background:#14324e;color:#fff}
.main-content table td,.main-content table th{padding:8px 10px}
.main-content table td:first-child,.main-content table th:first-child{min-width:130px}
.main-content blockquote{border-left:3px solid #b8862b}
.main-content h2{border-bottom:2px solid #b8862b;padding-bottom:6px}
.main-content svg{max-width:100%;height:auto;display:block;margin:14px auto}
.main-content figure{margin:1.4em 0}
.main-content .fig-cap{font-size:13px;text-align:center}
.main-content .tbl-hint{display:none}
.main-content pre{overflow-x:auto}
@media (max-width:640px){.main-content table{font-size:13px;-webkit-mask-image:linear-gradient(to right,#000 90%,transparent 100%);mask-image:linear-gradient(to right,#000 90%,transparent 100%)}.main-content table td,.main-content table th{padding:6px 8px}.main-content .tbl-hint{display:block;text-align:right;font-size:12px}}
</style>

> **Bottom Line｜最终综合判断**：2026 年 11–12 月，比特币市场同时出现了三件事：美国现货 ETF 单月净流出 62.04 亿美元（创纪录）、Strategy（MSTR）的 mNAV 跌破 1 倍至 0.65–0.71 倍、全网算力同比下降 8%（2021 年中国禁令以来首次）。三者不是孤立事件，而是同一条顺周期传导链上的三个节点：ETF 赎回压低币价 → 币价击穿财库公司成本线与矿工关机价 → 财库公司从买盘转为防守、矿工抛售库存与关停旧算力 → 抛压进一步反馈回币价。**但“三角”这个结构本身并不对称**：ETF 与财库公司是顺周期放大器，矿工是价格接受者与传导带，不是手握方向盘的一方。网络安全的中短期防线依然稳固——算力约 960 EH/s，51% 攻击的物理与经济门槛极高；真正的长期问题是安全预算：手续费占比已跌至 0.67%，若链上结算需求在未来减半周期仍不回来，补贴退坡后靠什么为安全付费，仍无答案。
>
> - **报告日期：**2026年12月5日
> - **数据截点：**2026年12月5日；盘中价为 12-05 09:19 UTC 快照
> - **版本：**v2.1。承重数字均标注来源与日期；无法核实的项目列入文末未知清单，不估数
> - **范围：**比特币矿工、美国现货比特币 ETF、数字资产财库公司（DATs）三方的资金传导、利益冲突与网络安全影响；不是法律、审计或投资意见
> - **证据标签：**【事实】一手来源（ETF 流量表、MSCI 评审、公司 8-K/10-Q、链上数据）；【计算】根据所列输入复算；【解读】本报告分析；【未知】未查到可引用的来源。标签随数据出现，不另设附录。
>
> **先说结论，再给证据。** 本报告的每一处承重数字都经过一手来源核查，核查中发现的口径差异与过时数据已在正文中直接采用修正后的值，不再保留错误版本。

## 一、核心数据总览

| 议题 | 数据 | 来源 | 证据 |
| --- | --- | --- | --- |
| ETF 11 月净流向 | 净流出 62.04 亿美元，单月纪录；IBIT 占 52.37 亿（84%） | Farside | 【事实】 |
| ETF 12 月 1–4 日 | 净流出 13.76 亿美元 | Farside | 【事实】 |
| ETF 2026 年累计 | 约净流出 71.3 亿美元（推算值，非官方单表） | Farside 累计值推算 | 【计算】 |
| BTC 价格 | 12-04 收 45,500 美元，盘中低点 41,666 美元；12-05 09:19 UTC 快照约 44,800 美元 | Finnhub / Bitstamp | 【事实】 |
| 12-03 实现亏损 | 约 40 亿美元，Glassnode 有记录以来最大单日投降 | Glassnode | 【事实】 |
| Strategy 持仓与成本 | 852,500 枚，均价 75,424 美元；浮亏约 260 亿美元 | Strategy 8-K（11-30） | 【事实】 |
| Strategy mNAV | 11-12 约 1.08 倍 → 11-25 约 0.88 倍 → 12-04 约 0.65–0.71 倍 | 市场数据 | 【事实】 |
| 矿工手续费占比 | 11 月全月 0.67%；11-17 单日 0.63% | Coin Metrics / CryptoSlate | 【事实】 |
| 矿工生产成本 | JPMorgan 11 月均值约 86,000 美元；CoinShares Q3 现金成本 55,950 美元、全成本约 106,000 美元 | JPMorgan / CoinShares | 【事实】 |
| 算力与难度 | 算力约 960 EH/s，同比 -8%；难度 11-14 下调 9.13%，11-27 上调 7.61%，下次约 12-12 预计下调 7–12% | Glassnode / mempool.space | 【事实】 |
| 托管集中度 | Coinbase Custody 占 ETF 托管 84.0%（2026-07-31，SEC 备案口径） | Proof of Custody | 【事实】 |
| ETF + DATs 锁定量 | ETF 1,172,864 枚 + 头部三家 DATs 940,435 枚 ≈ 211 万枚，占流通量约 10.5%；全部 DATs 口径约 243 万枚，约 12.1% | Maketo / cryptoetf.today | 【事实】 |

<p class="tbl-hint">可左右滑动查看完整表格</p>

<figure>
<svg viewBox="0 0 640 280" role="img" aria-label="BTC 价格走势 2026-11-30 至 2026-12-05">
<line x1="60" y1="40" x2="60" y2="240" stroke="rgba(255,255,255,.18)" stroke-width="1"/>
<line x1="60" y1="240" x2="620" y2="240" stroke="rgba(255,255,255,.18)" stroke-width="1"/>
<line x1="60" y1="135" x2="620" y2="135" stroke="rgba(255,255,255,.10)" stroke-width="1" stroke-dasharray="3 4"/>
<line x1="60" y1="40" x2="620" y2="40" stroke="rgba(255,255,255,.10)" stroke-width="1" stroke-dasharray="3 4"/>
<text x="52" y="44" fill="#8fa5bd" font-size="12" text-anchor="end">$60,000</text>
<text x="52" y="139" fill="#8fa5bd" font-size="12" text-anchor="end">$50,000</text>
<text x="52" y="244" fill="#8fa5bd" font-size="12" text-anchor="end">$40,000</text>
<polyline points="80,44 210,50 340,108 470,178 590,184" fill="none" stroke="#c9a44e" stroke-width="2.5"/>
<circle cx="80" cy="44" r="4" fill="#c9a44e"/><circle cx="210" cy="50" r="4" fill="#c9a44e"/><circle cx="340" cy="108" r="4" fill="#c9a44e"/><circle cx="470" cy="178" r="4" fill="#c9a44e"/><circle cx="590" cy="184" r="4" fill="#c9a44e"/>
<text x="80" y="30" fill="#dbe5f0" font-size="12" text-anchor="middle">11-30 $59,613</text>
<text x="210" y="36" fill="#dbe5f0" font-size="12" text-anchor="middle">12-02 $58,935</text>
<text x="340" y="94" fill="#dbe5f0" font-size="12" text-anchor="middle">12-03 $52,853</text>
<text x="470" y="164" fill="#dbe5f0" font-size="12" text-anchor="middle">12-04 $45,500</text>
<text x="590" y="170" fill="#dbe5f0" font-size="12" text-anchor="middle">12-05 ~$44,800</text>
<circle cx="470" cy="212" r="4" fill="#e07856"/>
<text x="470" y="228" fill="#e07856" font-size="12" text-anchor="middle">12-04 盘中低点 $41,666</text>
<text x="80" y="262" fill="#8fa5bd" font-size="12" text-anchor="middle">11-30</text>
<text x="210" y="262" fill="#8fa5bd" font-size="12" text-anchor="middle">12-02</text>
<text x="340" y="262" fill="#8fa5bd" font-size="12" text-anchor="middle">12-03</text>
<text x="470" y="262" fill="#8fa5bd" font-size="12" text-anchor="middle">12-04</text>
<text x="590" y="262" fill="#8fa5bd" font-size="12" text-anchor="middle">12-05</text>
</svg>
<p class="fig-cap">图 1：BTC 价格，2026-11-30 至 2026-12-05。12-05 为 09:19 UTC 快照，12-04 收盘价与盘中低点并列。来源：Finnhub、Bitstamp。</p>
</figure>

11 月 BTC 下跌 23.2%，是 2022 年 6 月以来最差单月；12 月 1–5 日又跌约 26%（以 12 月 1 日开盘 59,552 美元计）。12 月 3 日是 Glassnode 有记录以来最大的单日投降：实现亏损约 40 亿美元，超过 2022 年 6 月约 32 亿美元的前纪录；12 月 4 日全市场爆仓约 36 亿美元。触发叙事包括 NSA 与白宫的后量子加密警告、以及远弱于预期的 11 月非农就业（-6,000，对比预期 +90,000），但叙事是导火索，结构才是火药：三方顺周期杠杆在同一周集中到期。

## 二、三角资本传导图谱：矿工、现货ETF与财库公司

要理解三者的相互作用，需从资产流转路径、角色分工与股权交叉绑定三个层面看清传导机制：

```
[传统二级市场 & 指数资金]
│ │
│ 买卖 ETF 份额 │ 买卖财库公司股票 / 优先股 / 可转债
│ (链下清算，0 链上 Gas 费) │ (受 mNAV 溢价与指数纳入规则影响)
▼ ▼
[现货 ETF 发行商] ◄────(股权交叉持股)────► [数字资产财库公司 DATs]
(BlackRock / Fidelity 等) (Strategy / Metaplanet / XXI 等)
│ │
│ 现金/实物申赎 (AP做市商) │ 股权/债权融资后在公开市场或OTC买币
▼ ▼
[合资格托管机构 (Coinbase 占 >80%)] ◄──(OTC / 交易所流动性池)──► [比特币矿工 / 上市矿企]
│ │ 每日产出 ~450 BTC
│ 多数为托管库内部账本划转 │ (部分转向 AI/HPC 电力托管，
▼ │ 部分在弱市抛币补现金流)
[比特币主网账本 (L1)] ◄─────────────────────────────────────────────┘
仅在跨托管库调拨、原生链上结算或部分矿工链上归集时产生手续费
```

### 1. 供给与需求的三方角色分工

- **比特币矿工（原生供给与算力生产者）**：自 2024 年 4 月第四次减半后，全网区块奖励为 **3.125 BTC/区块**，每日新增供给约为 **450 BTC**（年化约 16.4 万枚）。矿工核心支出为法币电费、矿机折旧与融资成本，天然具有将部分产出变现为法币的刚性需求（除非通过发债或 AI 托管业务覆盖法币开支）。
- **现货ETF（被动合规流动性通道）**：本身不主动加杠杆“炒币”或“囤币”，而是根据投资者申购与赎回，通过授权参与者（AP）在现货市场或 OTC 市场被动吞吐 BTC。资金净流入期是强力买盘，赎回潮中则转化为直接现货卖压。
- **数字资产财库公司（主动杠杆吸筹引擎）**：以 Strategy 为代表的 DATs，核心模式是通过发行普通股（ATM）、可转债或永续优先股（如 STRC、STRF、STRK）募集法币资金购入 BTC，试图通过“BTC 收益率（BTC Yield）”与资本市场溢价（mNAV）放大持仓。截至 2026 年 12 月初，仅现货 ETF 与头部财库公司合计锁定的 BTC 规模就已超过 200 万枚。

### 2. 三张资产负债表：比按角色分类更有解释力的切口

- **ETF：无负债表的被动传导器。** ETF 没有企业资产负债表、没有债务爆仓线、没有派息压力。它的行为完全由持有人申赎决定：流入时被动买入，流出时被动卖出。它放大波动，但本身不制造杠杆。
- **DAT：软杠杆负债表，顺周期放大器。** DAT 的资产是 BTC，负债是股票、可转债与优先股。mNAV 高于 1 时，增发股票买币是正和游戏（每股 BTC 含量上升）；mNAV 跌破 1 后，同一套机器反向运转：增发稀释股东、优先股派息变成刚性法币流出、融资窗口关闭。11 月 Strategy 的资金倾斜是最干净的证据：回购 STRC 花了 8.553 亿美元，买 BTC 只花了 2.164 亿美元，比例 1: 3.95——钱优先去了防守，而不是进攻。
- **矿工：经营性负债表，物理出清与自动稳定器。** 矿工的资产是算力与电力合同，负债是电费、折旧与融资。币价跌破成本时，矿工不能像 DAT 那样发优先股续命，只能关机、降频或抛售库存。关机触发难度下调，难度下调降低幸存者的成本——这是比特币内嵌的自动稳定器，也是为什么算力跌幅（-8%）远小于币价跌幅（-64% 自高点）。

### 3. 深层的“股权穿透”与资本重合

贝莱德、先锋领航等大型资管机构不仅发行或管理相关金融产品，同时也是 MARA Holdings、Riot Platforms、CleanSpark、TeraWulf 等北美上市矿企的重要机构股东，并在 Strategy 等公司的机构股东名单中占据重要席位。这意味着华尔街资本同时站在了“算力基础设施股东”、“财库资产投资人”与“ETF 通道提供方”的多重位置上。

但这里要划清一条边界：**大型资管内部的被动指数部门、主动权益部门与 ETF 发行/托管业务之间存在合规隔离（信息墙与受托责任隔离）**。“同一个股东名册”应理解为同一套宏观风控偏好与指数规则的同步传导——比如一次指数方法论调整同时影响 DAT 融资与被动资金流——而不是某家机构的董事会直接指挥矿池与 Strategy 一起操盘。把前者说成后者，就是阴谋论了。

## 三、利益冲突与共振机制：四大核心摩擦

矿工、现货 ETF 与财库公司在“希望比特币长期价值提升”这一方向上存在共同利益，但在价值捕获方式、下行周期承压点及资源配置路径上存在显著冲突。

### 摩擦一：链上交易费用的“价值抽干”（矿工 vs. 现货ETF）

矿工收入由“区块补贴 + 链上交易手续费”构成。现货 ETF 将大量投资者的交易与份额流转留在传统证券交易所清算系统及托管机构内部账本中，不产生比特币主网 Gas 费。2026 年下半年，比特币链上交易手续费占矿工总收入的比例一度跌破 1%：11 月 17 日单日 0.63%，11 月全月 0.67%（手续费 89.38 枚 vs 补贴 13,165.63 枚）；2026 年迄今手续费累计仅 912 枚，是至少自 2011 年以来最低的年份总量，而 2024 年全年是约 15,178 枚。【事实】

ETF 在享受比特币网络底层安全背书的同时，对主网手续费收入的贡献极低，形成了典型的“安全搭便车”效应。但要分清时间尺度：**这是 2028/2032 年减半的问题，不是 2026 年 12 月的问题**。补贴仍占矿工收入 99% 以上，费用占比从 0.67% 翻倍到 1.34% 也改变不了矿工当下的现金流。真正的问题在未来：补贴每四年减半（2028 年降至 1.5625 BTC，2032 年降至 0.78125 BTC），如果链上结算需求长期不回来，安全预算的接棒者至今没有出现。

<figure>
<svg viewBox="0 0 640 300" role="img" aria-label="区块补贴减半与手续费对比">
<line x1="60" y1="240" x2="620" y2="240" stroke="rgba(255,255,255,.18)" stroke-width="1"/>
<rect x="120" y="60" width="100" height="180" fill="#c9a44e"/>
<rect x="290" y="150" width="100" height="90" fill="#c9a44e" opacity=".75"/>
<rect x="460" y="195" width="100" height="45" fill="#c9a44e" opacity=".5"/>
<text x="170" y="48" fill="#dbe5f0" font-size="13" text-anchor="middle">3.125 BTC</text>
<text x="340" y="138" fill="#dbe5f0" font-size="13" text-anchor="middle">1.5625 BTC</text>
<text x="510" y="183" fill="#dbe5f0" font-size="13" text-anchor="middle">0.78125 BTC</text>
<text x="170" y="262" fill="#8fa5bd" font-size="12" text-anchor="middle">2024-04</text>
<text x="340" y="262" fill="#8fa5bd" font-size="12" text-anchor="middle">2028</text>
<text x="510" y="262" fill="#8fa5bd" font-size="12" text-anchor="middle">2032</text>
<line x1="60" y1="238" x2="620" y2="238" stroke="#e07856" stroke-width="1.5" stroke-dasharray="5 4"/>
<text x="620" y="228" fill="#e07856" font-size="12" text-anchor="end">2026-11 手续费 ≈ 0.021 BTC/块（0.67%），几乎贴零轴</text>
</svg>
<p class="fig-cap">图 3：区块补贴减半序列与 2026 年 11 月手续费水平对比。手续费红虚线与补贴柱子共用同一比例尺。来源：Coin Metrics、CryptoSlate。</p>
</figure>

### 摩擦二：下行周期的“飞轮逆转”与流动性踩踏

2026 年 11–12 月的深度调整中，三者的顺周期共振尤为明显：

- **现货ETF资金撤离**：11 月单月净流出 62.04 亿美元，做市商对冲与赎回交割带来持续现货抛压；12 月 1–4 日又流出 13.76 亿美元。
- **财库公司吸筹引擎受阻**：币价跌破 Strategy 平均成本线 75,424 美元后，mNAV 从 11 月 12 日约 1.08 倍一路压缩至 12 月 4 日约 0.65–0.71 倍；MSCI 于 11 月 30 日收盘后将 Strategy 等 6 家公司移出指数（见下文），叠加优先股派息等刚性法币支出，低位持续买币的能力大幅削弱。
- **矿工现金流承压**：币价击穿多数矿工成本线后，高负债或缺乏法币缓冲的矿工被迫抛售库存 BTC 或降低算力运行。矿工钱包余额 11 月 28 日降至 1,190,112 枚，是 2009 年 10 月以来最低；11 月矿工总收入 8.857 亿美元，环比下降 26.3%。【事实】

<figure>
<svg viewBox="0 0 640 300" role="img" aria-label="美国现货比特币 ETF 月度净流向">
<line x1="60" y1="40" x2="620" y2="40" stroke="rgba(255,255,255,.25)" stroke-width="1.5"/>
<line x1="60" y1="100" x2="620" y2="100" stroke="rgba(255,255,255,.10)" stroke-width="1" stroke-dasharray="3 4"/>
<line x1="60" y1="160" x2="620" y2="160" stroke="rgba(255,255,255,.10)" stroke-width="1" stroke-dasharray="3 4"/>
<line x1="60" y1="220" x2="620" y2="220" stroke="rgba(255,255,255,.10)" stroke-width="1" stroke-dasharray="3 4"/>
<text x="52" y="44" fill="#8fa5bd" font-size="12" text-anchor="end">0</text>
<text x="52" y="104" fill="#8fa5bd" font-size="12" text-anchor="end">−20</text>
<text x="52" y="164" fill="#8fa5bd" font-size="12" text-anchor="end">−40</text>
<text x="52" y="224" fill="#8fa5bd" font-size="12" text-anchor="end">−60</text>
<text x="52" y="262" fill="#8fa5bd" font-size="11" text-anchor="end">亿美元</text>
<rect x="100" y="40" width="90" height="135" fill="#c9a44e" opacity=".8"/>
<rect x="280" y="40" width="90" height="186" fill="#c9a44e"/>
<rect x="460" y="40" width="90" height="41" fill="#c9a44e" opacity=".55"/>
<text x="145" y="190" fill="#dbe5f0" font-size="13" text-anchor="middle">−45.10</text>
<text x="325" y="241" fill="#dbe5f0" font-size="13" text-anchor="middle">−62.04</text>
<text x="505" y="96" fill="#dbe5f0" font-size="13" text-anchor="middle">−13.76</text>
<text x="145" y="278" fill="#8fa5bd" font-size="12" text-anchor="middle">2026-06</text>
<text x="325" y="278" fill="#8fa5bd" font-size="12" text-anchor="middle">2026-11</text>
<text x="505" y="278" fill="#8fa5bd" font-size="12" text-anchor="middle">2026-12（截至 12-04）</text>
</svg>
<p class="fig-cap">图 2：美国现货比特币 ETF 净流向（亿美元）。柱高与零轴等比绘制；11 月为单月纪录，前纪录为 2026 年 6 月的 −45.10 亿美元。来源：Farside。</p>
</figure>

这里要把 DAT 的逻辑拧紧一层，避免一个表面矛盾：**DAT 不是完全停止买币，而是从“高溢价下的主动加杠杆扩张”退化为“低溢价/折价下的防守性、低频次配置，且资金优先级让位于优先股与流动性护盘”。** Strategy 在 11 月 23–29 日当周仍以 59,842 美元增持 1,195 枚、11 月买币 2.164 亿美元——买币还在发生，但性质变了：它是 mNAV 逼近 1 倍时的象征性维持，不再是溢价驱动的扩张引擎；而同一时期回购优先股花了 8.553 亿美元，是买币的 3.95 倍。引擎没有熄火到零，它降级了。

**MSCI 剔除：已经出清的利空，不是悬在头上的剑。** MSCI 于 11 月 11 日在 2026 年 11 月指数评审中宣布、11 月 30 日收盘后生效，依据是 10 月 15 日通过的新“非经营性公司”筛选规则，共删除 6 家公司（Strategy、Metaplanet、Yellow Cake、Skel、Agronomics、Upexi），另有 19 家列入观察名单（包括 SharpLink，未删除）；MSCI 未对任何一家公司给出单独理由。这不是针对 DAT 的定向清除，而是一次方法论调整。关键是时点：被动卖压在 11 月 30 日收盘时已经走完——12 月 1 日 Strategy 股价反而上涨约 7%。把 MSCI 写成正在发生的压制，是把已兑现的利空当成了未来风险。【事实】

**Metaplanet：DAT“只买不卖”的禁忌破了。** 12 月 4 日，Metaplanet 授权最多出售约 15% 的持仓（约 6,608 枚），用于回购、偿债与流动性，同时撤回 10 万枚的 2026 年底目标，保留 21 万枚的长期目标但不再设 2027 年底期限；同日还宣布自 12 月 1 日起停止公布钱包地址。它持有 44,000 枚 BTC，mNAV 处于折价区间（0.5–0.9 倍，取决于口径）。授权不等于执行——但授权本身就是质变：全场第一个 DAT 把“卖币”写进了政策。【事实】

### 摩擦三：机构资金配置份额的竞争（现货ETF vs. 财库公司）

在市场早期或高波动阶段，部分资金会把 MSTR 等财库公司当作“带杠杆的 BTC 替代品”。但随着现货 ETF 期权工具完善，以及财库公司在 2026 年底遭遇溢价压缩与指数剔除风波，注重合规稳健与低费率的机构资金更倾向于选择结构透明、无企业资产负债表杠杆风险的现货 ETF；而财库公司则面临估值逻辑重塑与资金分流压力。Twenty One Capital（XXI）的情况类似：9 月 30 日持有 43,514 枚 BTC，12 月 3 日又以约 53,426 美元买入 93.59 枚（500 万美元现金），但其 mNAV 在 Class A 口径下同样处于折价（约 0.56–0.60 倍），另有约 16,116 枚 BTC 已质押给 2030 年到期的 1.0% 可转债（本金 4.865 亿美元）。【事实】

### 摩擦四：电力与AI算力的资本分流（矿工内部战略分化）

华尔街资本在评估拥有廉价电力和变电站资源的上市矿企时，越来越看重 AI/HPC 数据中心托管的稳定法币现金流与估值倍数。矿企将电力与资本向 AI 倾斜，虽然有助于改善企业自身现金流、降低对单一 BTC 挖矿的依赖，但也使部分新增电力与算力资源未能直接投入 BTC 网络扩容。极端案例是 IREN：据 2026 年 11 月底的消息，它计划在 2026 年 12 月 31 日前退出 BTC 挖矿（单一信源，待进一步证实）。【解读】矿企在“纯算力扩展”与“AI 算力转型”之间反复权衡，这是矿工内部的分化，不是矿工与 ETF 之间的冲突——但它确实让全网算力少了一个增长来源。

## 四、对比特币网络安全的深层传导：短期韧性与长期隐忧

评估 ETF 与财库公司对网络安全的影响，需区分物理算力安全（51% 攻击防御）、经济安全预算与去中心化/抗审查性三个维度。

### 1. 短期与中期：估值中枢抬升支撑高算力，51% 物理攻击门槛依然极高

现货 ETF 与财库公司合计锁定超 200 万枚 BTC，使比特币在机构配置体系中占据核心地位。尽管短期出现深度回调，但较高的跨周期价格中枢依然支撑着庞大的全球 ASIC 算力规模。发起 51% 攻击不仅需要控制超过全网 51% 的算力，还意味着攻击者必须投入巨额资金购买专用矿机、建设电力基础设施，并承受攻击导致币价暴跌、自身算力与空头头寸受损的博弈反噬。因此，在可预见的中短期内，比特币抗 51% 攻击的物理与经济壁垒依然稳固。【解读】

但“稳固”不等于“没有出清”。算力正在经历 2021 年中国禁令以来第一次同比下降：12 月 2 日约 960 EH/s，同比 -8%，较 2025 年 10 月约 1,153 EH/s 的峰值回落 100–130 EH/s；hashprice 在 11 月底跌至约 25–26 美元/PH/天（历史最低），12 月 4 日进一步跌至 19.51 美元。难度调整的节奏说明出清正在进行：10 月 16 日 +5.9%、10 月 29 日 +5.5%（148.36T，历史最高）、11 月 14 日 -9.13%、11 月 27 日 +7.61%，下一次调整（约 12 月 12 日）预计下调 7–12%。【事实】

<figure>
<svg viewBox="0 0 640 300" role="img" aria-label="比特币挖矿难度调整 2026-10 至 2026-11">
<line x1="60" y1="150" x2="620" y2="150" stroke="rgba(255,255,255,.25)" stroke-width="1.5"/>
<line x1="60" y1="60" x2="620" y2="60" stroke="rgba(255,255,255,.10)" stroke-width="1" stroke-dasharray="3 4"/>
<line x1="60" y1="240" x2="620" y2="240" stroke="rgba(255,255,255,.10)" stroke-width="1" stroke-dasharray="3 4"/>
<text x="52" y="154" fill="#8fa5bd" font-size="12" text-anchor="end">0</text>
<text x="52" y="64" fill="#8fa5bd" font-size="12" text-anchor="end">+10%</text>
<text x="52" y="244" fill="#8fa5bd" font-size="12" text-anchor="end">−10%</text>
<rect x="95" y="103" width="70" height="47" fill="#c9a44e"/>
<rect x="235" y="106" width="70" height="44" fill="#c9a44e" opacity=".8"/>
<rect x="375" y="150" width="70" height="73" fill="#e07856"/>
<rect x="515" y="89" width="70" height="61" fill="#c9a44e" opacity=".8"/>
<text x="130" y="90" fill="#dbe5f0" font-size="13" text-anchor="middle">+5.9%</text>
<text x="270" y="93" fill="#dbe5f0" font-size="13" text-anchor="middle">+5.5%</text>
<text x="410" y="238" fill="#dbe5f0" font-size="13" text-anchor="middle">−9.13%</text>
<text x="550" y="76" fill="#dbe5f0" font-size="13" text-anchor="middle">+7.61%</text>
<text x="130" y="278" fill="#8fa5bd" font-size="12" text-anchor="middle">10-16</text>
<text x="270" y="278" fill="#8fa5bd" font-size="12" text-anchor="middle">10-29</text>
<text x="410" y="278" fill="#8fa5bd" font-size="12" text-anchor="middle">11-14</text>
<text x="550" y="278" fill="#8fa5bd" font-size="12" text-anchor="middle">11-27</text>
</svg>
<p class="fig-cap">图 4：挖矿难度调整（2026-10-16 至 2026-11-27）。柱高按调整幅度严格等比绘制（约 8 px/百分点）。来源：mempool.space。</p>
</figure>

关键在于成本曲线的形状，而不是均值。JPMorgan 11 月的平均生产成本约 86,000 美元（6 月还是 77,000–78,000 美元），CoinShares Q3 的现金成本 55,950 美元、全成本约 106,000 美元——两者差出约 5 万美元，说明“关机价”根本不是一个数：最新 S23 Hydro 矿机在 0.08 美元/度电价下约 44,000 美元还能运转，S21 约 69,000–74,000 美元，老款 S19 约 86,000 美元。按 44,800 美元现价，约 15–20% 的全网算力已低于现金盈亏线。出清是结构性的：旧舰队退役、新舰队接管，难度下调会把幸存者的成本再往下带。这正是 2021 年禁令后发生过的事——算力腰斩，网络没有停摆，只是换了一批矿工。【解读】

### 2. 长期隐患一：链上费用低迷下的“安全预算”考验

比特币区块补贴每四年减半（当前为 3.125 BTC，2028 年将降至 1.5625 BTC，2032 年降至 0.78125 BTC）。长期来看，网络安全预算必须依靠链上交易手续费支撑。如果未来多数用户和机构继续通过 ETF 或中心化托管持有“链下敞口”，而主网链上结算需求长期偏弱，未来数个减半周期后，矿工总收入可能面临结构性萎缩，进而影响全网算力安全边际。【解读】

但同样要分清时间尺度：2028 年减半时补贴仍有 1.5625 BTC/块，按当前币价计仍是手续费的约 75 倍。安全预算的拐点不在本轮周期，而在 2030 年代。ETF“抽干手续费”的真正含义不是它让矿工这个月少赚钱，而是它把比特币的持有形态永久地搬离了链上结算层——如果这种形态成为主流，手续费接棒补贴的那一天就永远不会到来。这个判断无法在 2026 年证伪，只能跟踪：手续费占比、L2 结算量、原生资产协议的链上活动，是未来三年的三个观测窗口。

### 3. 长期隐患二：托管集中化、合规审查与治理话语权集中

- **托管单点集中**：美国现货比特币 ETF 底层资产高度集中于少数托管机构，其中 Coinbase Custody 占比 84.0%（2026 年 7 月 31 日，SEC 备案口径；含 Prime 为 84.5%），在链上形成了高度集中的大额地址集群，增加了监管关注与单点风险。集中度还在加深：VanEck 于 11 月 16 日终止与 Gemini 的托管合作，自 2027 年 2 月 16 日起 Coinbase 将成为其约 12 亿美元加密基金的唯一托管方。【事实】
- **合规与治理影响**：华尔街资管机构既是 ETF 发行方，又是北美头部上市矿企的大股东。在极端合规或监管压力下，受监管托管机构与合规矿池面临更高的合规范畴要求；若未来比特币协议出现重大升级或路线争议，大型机构与矿企的资本影响力也可能对市场共识产生重要影响。【解读】

### 4. 指数方法论：一个外生的治理层

MSCI 事件值得单列一节，因为它揭示了一个很隐蔽的传导路径：股票指数规则可以直接改变 DAT 的融资成本与被动资金流，进而影响现货与矿工。DAT 的商业模式建立在“上市公司”这个身份上——而上市公司身份受制于指数编制规则。10 月 15 日 MSCI 通过“非经营性公司”筛选规则，11 月 11 日宣布删除 6 家、观察 19 家，11 月 30 日收盘生效；整个过程没有针对任何一家公司的单独理由，纯粹是方法论调整。但它直接抬高了 DAT 的股权融资成本：出指数意味着被动资金流出、估值锚下移、mNAV 承压。这层传导与币价无关、与基本面无关，是纯粹的规则外生冲击。以后评估 DAT，要把“指数方法论”当作一个独立的风险因子，而不是把它折进币价分析里。【解读】

## 五、综合对比矩阵：矿工、现货ETF与财库公司（DATs）

| 评估维度 | 比特币矿工 (Miners) | 现货比特币ETF (Spot ETFs) | 财库公司 / DATs (如 MSTR) | 相互作用与风险特征 |
| --- | --- | --- | --- | --- |
| 核心定位 | 原生 BTC 供给方、PoW 算力与网络安全提供者 | 传统金融被动配置通道、二级市场流动性枢纽 | 主动杠杆吸筹载体、企业级 BTC 资产负债表放大器 | 三足鼎立：共同影响边际供需与筹码锁定 |
| 资金与收入模式 | 区块补贴（3.125 BTC）+ 链上 Gas 费；支出为电费与折旧 | 管理费（费率普遍较低）；随申赎被动买卖现货 | 股权/可转债/优先股融资买币；需应对股息与估值溢价 | 费用与资金博弈：ETF 截流链上手续费，DATs 依赖融资窗口 |
| 弱市/熊市脆弱点 | 币价跌破关机成本线，现金流承压，可能降频或抛币 | 基民赎回导致被动抛售现货，无企业债务爆仓线 | mNAV 溢价压缩、指数剔除引发被动卖压、优先股派息压力 | 顺周期共振：弱市中易出现“赎回 + 融资放缓 + 矿工承压”叠加 |
| 对网络安全影响 | 直接提供算力与出块安全 | 抬高长期估值中枢，但抽干链上费用且托管集中 | 锁仓吸筹支撑币价，但集中持仓与融资波动增加市场联动 | 短期算力稳固，长期看手续费接棒与去中心化程度 |

<p class="tbl-hint">可左右滑动查看完整表格</p>

## 六、情景与证伪：什么会证明本报告错了

先裁决、再论证的另一面是：写下什么会推翻裁决。以下条件按“证伪强度”排序，任何一条单独出现都值得重新评估，全部出现则本报告的负反馈判断失效：

1. **ETF 资金流逆转**：美国现货 ETF 连续两日净流入，且 IBIT 由流出转流入、单日规模显著。11 月只有 11 月 4 日（+7,460 万美元）与 11 月 16 日（+790 万美元）两个净流入日，12 月 2 日是 12 月头四天里唯一的净流入日（+1.902 亿美元）。【事实】
2. **DAT 引擎重启**：Strategy 的 mNAV 回到 1.0 倍以上，并恢复以买币为主的资金配置（买币支出重新超过优先股回购）；或 Metaplanet 撤回 15% 出售授权、重申 10 万枚目标。【解读】
3. **矿工出清完成**：难度下调（约 12 月 12 日）后算力企稳回升，hashprice 回到 30 美元/PH/天以上，矿工钱包余额停止下降。【解读】
4. **投降完成信号**：清算标记占比连续两日跌破 10%、BTC 永续资金费率回到 -0.02% 以内、前端 ATM IV 跌回 100 以下且 25Δ risk reversal 收窄至 15 个 vol 点以内——三条同时出现，才算这轮投降结束（Deribit 期权端 12 月 5 日快照：前端 IV 150–184%，资金费率 BTC -0.0984%/8h，空头极度拥挤）。【解读】

反之，若 12 月 ETF 流出继续、MSTR 跌破 0.6 倍、Metaplanet 真动手卖出，则三角负反馈进入第二阶段：矿工出清加速、难度连续下调、DAT 优先股派息压力传导至可转债条款。

**一个对照钩子：ETH 那边的传导完全不同。** BTC 是“链下锁仓抽干手续费 + 算力出清”；ETH 则是“质押型 ETF 走向共识层生息与托管验证集中”——质押收益把 ETF 变成了共识层的食利者，风险集中在验证者与托管，而不是算力成本曲线。两者虽同受机构化影响，但安全传导机制完全不同，值得单开一篇对照。

## 七、核心观察指标建议

后续跟踪三者关系演变及对网络安全的影响，建议按预警价值排序盯住以下六项指标：

1. **现货ETF净流向与托管集中度**：跟踪 ETF 资金流入/流出节奏，以及发行商是否分散托管商以降低单一机构集中度。12 月 2 日的单日净流入（+1.902 亿美元）是第一个需要确认还是证伪的信号。
2. **头部财库公司 mNAV 溢价率与指数动态**：观察 Strategy 等龙头企业的市值/净资产倍数、融资能力及主流指数调整后的资金流向，判断“主动杠杆吸筹引擎”是否具备重启条件。mNAV 跌破 1 倍是质变点，0.6 倍是下一档。
3. **全网算力/难度调整与矿企AI电力配比**：监测算力在币价波动后的出清与恢复速度，以及上市矿企在 BTC 挖矿与 AI 数据中心之间的电力分配变化。下一次难度调整约 12 月 12 日，预计下调 7–12%。
4. **手续费占矿工总收入比例（Fee-to-Reward Ratio）**：判断比特币主网链上结算、二层网络或原生资产协议能否带来持续手续费，缓解未来减半后的安全预算压力。11 月全月 0.67%，是至少自 2011 年以来最低的年份水平。
5. **矿工钱包余额与抛售节奏**：11 月 28 日矿工钱包 1,190,112 枚，为 2009 年 10 月以来最低。余额企稳是出清完成的最早信号之一。
6. **Metaplanet 是否实际执行出售**：授权不等于执行。15% 授权对应的约 6,608 枚一旦开始出售，是 DAT 行为模式改变的决定性证据。

### 未知清单（未查到可引用的来源，不估数）

- 2026 年 ETF 全年净流向的官方单表数字：Farside 未发布 YTD 单表，约 -71.3 亿美元为累计值推算，误差约 ±1 亿美元。
- 2026 年 12 月的托管普查：最新备案口径的 Coinbase 托管占比为 2026 年 7 月 31 日的 84.0%，12 月尚无新的普查。
- 正式的 hash-ribbons 投降信号：评论中有提及，未查到 Glassnode 等一手来源的 12 月打印值。
- Metaplanet 与 XXI 的平均持仓成本：各家追踪器分歧很大（Metaplanet 88,551 vs 102,115 美元），持仓数量可信，均价不引用单一值。
- mNAV 的精确值：市值口径、EV 口径与完全稀释口径在同一天对同一家公司可差出 0.3–0.6 倍，本文凡引 mNAV 均注明口径。
- 2026 年 11–12 月 DAT 是否有新的可转债发行：检索中未发现，不等于证实不存在。

### 来源

1. Farside Investors, Bitcoin ETF Flow – All Data, https://farside.co.uk/bitcoin-etf-flow-all-data/ （2026-12-05 实读）
2. The Block, Strategy / Metaplanet 失去 MSCI 指数成员资格, 2026-11-11, https://www.theblock.co/news/markets/2026-11-11-strategy-metaplanet-lose-msci-index-membership-november-reshuffle-438437
3. The Block, Strategy 8-K：持有 852,500 枚 BTC，均价 75,424 美元, 2026-11-30, https://www.theblock.co/news/business/2026-11-30-michael-saylor-strategy-buys-more-bitcoin-holdings-remain-underwater-447662
4. Finnhub, Binance BTC/USDT 日线价格, https://finnhub.io/?q=%22BTC%22
5. Crypto Briefing, 比特币矿工手续费创 2011 年以来最低, https://cryptobriefing.com/bitcoin-miners-lowest-transaction-fees-since-2011/
6. CryptoSlate, 11 月手续费占比 0.67%, https://cryptoslate.com/bitcoin-fees-nearly-tripled-in-november-but-miners-barely-benefited
7. ViaBTC, 2026 年 11 月挖矿回顾, https://www.viabtc.net/en/blog/Perspectives-viabtc-november-2026-mining-review-falling-prices-outweigh-difficulty-relief-1104
8. Proof of Custody, ETF 托管集中度（SEC 备案口径）, https://proofofcustody.io/research/custody-concentration
9. Maketo, ETF 持仓, https://maketo.com/treasury/funds ；cryptoetf.today, https://cryptoetf.today/en/bitcoin-etf-holdings
10. Bitcoin.com, Strategy 11 月 STRC 回购 vs 买币支出, https://news.bitcoin.com/crypto-news/saylor-strategy-strc-buybacks-vs-bitcoin-november/
11. Blockchain Reporter, Metaplanet 或出售 15% 持仓, 2026-12-04, https://blockchainreporter.net/metaplanet-may-sell-15-of-bitcoin/
12. Twenty One Capital, 投资者关系页, https://twentyonecapital.com/investors
13. Blockchain Reporter, MSCI 删除名单最终版, https://blockchainreporter.net/msci-deletes-strategy-non-operating-index-list/

---

ZK Labs Research · 始于零点，归于真知
