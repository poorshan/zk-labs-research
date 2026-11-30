---
layout: default
title: "港元与新元稳定币：监管落地、真实采用与市场前景比较"
description: "香港的专门稳定币法制已经生效，新加坡的专门框架还在立法路上；但两地的公开证据都还不足以证明本币稳定币已形成可量化、可重复、可盈利的终端支付业务。"
date: 2026-11-30 13:00:00 +0800
categories: observation
author: 南野东亦
permalink: /observations/2026/11/30/hk-sgd-stablecoins-comparison.html
version: "v4.0"
tags: [稳定币, 香港, 新加坡, HKMA, MAS, 市场观察]
data_cutoff: 2026-11-30
---

<style>
.main-content article table{font-size:14px;line-height:1.65;display:block;max-width:1100px;overflow-x:auto;-webkit-overflow-scrolling:touch}
.main-content article th{background:#14324e;color:#fff}
.main-content article td,.main-content article th{padding:8px 10px}
.main-content article td:first-child,.main-content article th:first-child{min-width:130px}
.main-content article blockquote{color:#46505e;border-left:3px solid #b8862b}
.main-content article h1,.main-content article h2,.main-content article h3{color:#14324e}
.main-content article h2{border-bottom:2px solid #b8862b;padding-bottom:6px}
@media (max-width:640px){.main-content article table{font-size:13px}.main-content article td,.main-content article th{padding:6px 8px}}
</style>


> **Bottom Line｜最终综合判断**：香港在专门稳定币发行制度的法定落地、持牌发行人零售产品和银行内财富产品接入方面领先；新加坡的XSGD则拥有较长发行历史、跨链发行及一份可直接核验的独立储备鉴证，但StraitsX披露的“对未来框架实质合规认可”不等于新法下正式SCS许可。两地现有公开证据均不足以证明本币稳定币已形成可量化、可重复、可盈利的终端支付业务。较可信的近期价值假说是本币资产交割、企业收付款和跨境/代币化资产工作流；能否胜过现有支付轨道、美元稳定币、代币化银行存款或央行结算资产，仍待真实流水和全成本数据验证。**余额、用户数、商户覆盖、链上GTV、MOU和试点均不作为支付采用或收入的替代指标。**
>
> - **报告日期：**2026年11月30日
> - **数据截止日：**2026年11月30日；动态网页另记录其页面自身最新数据日期
> - **版本：**v4.0。承接 80 个来源单元审计；88 个历史端点均保留，本版索引另含 5 个新增来源端点与 2 项明确标注的衍生／重复归档材料。
> - **范围：**香港港元参考稳定币及新加坡元锚定稳定币的监管、供给披露、支付/应用证据、货币机制、市场前景、商业模式与风险；不是法律、审计或投资意见
> - **证据标签：**【官方事实】监管机构/法律/官方支付统计；【发行人披露】发行人页面或周报；【企业自述】企业公告或产品方主张；【媒体转述】媒体报道；【独立鉴证】会计师对特定报告信息出具的鉴证意见；【计算】根据所列输入复算；【研判】本报告分析。发行人披露并不自动等于独立验证。

>
> **来源审计：**80 个来源单元逐项评级（37 项通过、42 项部分通过、1 项未通过、0 项未核实、0 项已取代）。本轮仅对一项来源作定点补证，其余 79 项沿用已完成的审计结果。

## 一、先看对比结论

| 维度 | 香港：HKD稳定币 | 新加坡：SGD稳定币 | 解读与限制 |
|---|---|---|---|
| 专门监管 | 【官方事实】香港《稳定币条例》2025-08-01生效；HKMA于2026-04-10公告向Anchorpoint与HSBC发牌。[19] | 【官方事实/状态观察】MAS于2023年最终确定政策框架；2026年9月就PSA实施修法征询意见。按本次查阅的MAS、AGC公开记录，截至11-30未查到最终实施法或新框架SCS许可/标签公告；MAS咨询页的“Open”标签与已过截止日期并存，不能据此声称官方已关闭咨询或正式否定任何申请。[3][4][5] | 香港的专门法制已生效；新加坡框架政策已明确但专门法制尚未在所查现行法中落实。公开检索结果不等于监管机关正式宣告无人获批。 |
| 最新供给证据 | 【发行人静态周报，2026-11-25 23:59 HKT】RedCoin流通HK$592.80m（原值HK$592,798,061.37），储备HK$593.80m（原值HK$593,798,061.37，全部为港元现金）；HKDAP流通HK$103.10m、储备HK$104.22m（含发行人出资HK$1.12m超额抵押，金额为周报圆整值）。 | 【独立合理保证范围内信息，2026-09-30 23:59 SGT】XSGD流通S$21.92m（原值S$21,918,839），储备S$21.93m（原值S$21,931,865），报告列11条发行链；保证范围限于Reserve Account Information。 | 日期不同的静态余额；RedCoin/HKDAP均为发行人周报，未见独立鉴证。不可作为支付额或同日总量。RedCoin 11-28动态页面值仅留作前版不可复现观察，不作摘要主数据。[6][7][9][11]
| 储备保证 | HSBC透明度页将周度报告标为“未经审计”；11-25 PDF为发行人披露且未附独立鉴证意见。页面称首份独立外部储备鉴证预计在2026年第四季度结束后发布，截至本报告截点未见该鉴证。[6][9] | KK Yap & Associates对特定Reserve Account Information按SSAE 3000 (Revised)提供合理保证；不涵盖支付活动、内部控制有效性、法律可执行性或MAS新SCS许可。[7] | HKDAP 11-25周报同为发行人披露，非独立鉴证，Full Launch后独立鉴证待发布。[10][11][55] |
| 产品/支付应用 | RedCoin 10-23在PayMe推出，11-19已可用于符合资格客户在HSBC HK App认购代币化港元基金Class SD，最低HK$100；认购时RCHKD由汇丰兑换成等值港元。实际认购、支付流水及结算效率未披露。[12][13] | Reuters报道该路径经XSGD转换、商户收到SGD；企业产品说明支持USDC/USDT付款与SGD收款，但不独立确认中间转换或银行账户入账；不是消费者直接持XSGD付款的规模证据。[14][15] StraitsX–OCBC B2B跨境试点有媒体转述一笔日本来款同日入账，但币种、金额及付款主体未披露。[16][17] | 产品上线、受理网络和试点证明能力/接入，不等于实际本币稳定币支付规模。 |
| 主要瓶颈 | RedCoin钱包在PayMe与HSBC App间不能互转，且运行于汇丰自有DLT；HKDAP仍处Beta，公开支付单笔证据不足以确认商业外部交易。[6] | XSGD本币流动性、赎回与跨境出金、美元币网络效应；专门SCS法制待落实。 | 两地均缺少按币种拆分、去重、可验证的外部支付笔数/金额、复购率、净收入和完整成本。 |

**口径提醒：**首章仅用可复核的静态报告日余额作为供给摘要：RedCoin与HKDAP为2026-11-25，XSGD为2026-09-30。不同日期、币种与鉴证属性不得合并成同日市场规模，也不是支付额或交易量。RedCoin 11-28动态页面数字只在后文作为前版历史观察披露。

本报告按五个递进问题组织：能否合法发行、为什么有人需要持有、为什么选择使用、是否已有真实外部交易，以及发行与结算服务能否持续创造价值。每一层都使用其对应证据，不以供给余额、可触达网络、试点或链上总量代替支付采用或利润。

## 二、监管制度与落地阶段

### 2.1 香港：发行制度已生效，牌照、发行和采用须分开看

【官方事实｜法例范围】香港《稳定币条例》（Cap. 656）于2025-08-01生效。第5条界定受规管稳定币活动，包括在香港经营发行指定稳定币，以及在香港以外发行但全部或部分以港元为价值参考的指定稳定币等情形。第8(1)条禁止经营受规管稳定币活动或表示正在经营；第8(2)条的例外限于就相关活动获发牌的人，或依第13(1)(a)获豁免的人。第9条另规管指定稳定币要约，列有许可、指定要约对象及法定豁免等例外；要约安排本身不等于发行授权。第13条可通过宪报通知豁免第8(1)，并在适当时豁免相关广告条文；也可分别按其法定条件豁免第9(1)及相关广告条文。豁免有法定风险测试、通知条件及撤销/变更机制，不是一般性许可；本文不作个案法律意见。[1]

【官方现行版本链】立法会官方《Stablecoins Ordinance — No. 17 of 2025》PDF为有效法例原件；电子法例Cap.656现行文本页面标示最后更新日为2026-09-10。E.R.2 of 2026记录编辑修订依据《法例发布条例》（Cap.614）第12、15条，并说明编辑修订不得改变条例法律效力；截至2026-11-30已生效的相关编辑修订未改变第8或第13条。E.R.2 Part 4于2026-12-10才生效，晚于本报告数据截止日。电子法例整章PDF直链返回7,562字节客户端配置HTML；归档中将该响应如实标成HTML，现行法文本另以官方网页提取Markdown快照留存，绝不把它称为PDF原件。[1]

【HKMA过渡安排】HKMA说明仅适用于在2025-08-01前已在香港开展受规管稳定币活动的既有发行人；单纯设立公司或壳运营不够。相关实体须于2025-10-31前提交牌照申请、书面声明及承诺；只有获HKMA确认收件者可继续相关活动至2026-01-31，除非更早进入结束期。未按期完成者自2025-11-01进入结束期；申请被拒、撤回等情形则自相关事件日起进入。结束期通常为一个月，可在到期前书面申请延长；期间只能为结束相关业务而开展受规管活动，不能视作一般延续营业。HKMA可要求有序赎回、停止新增发行、储备资产至少覆盖未偿面值并维持关闭成本所需流动净资产。本文不据此推断任何具名发行人的过渡资格或合规状态。[2]

【官方事实】持牌发行人须按币种维持独立储备池，储备至少覆盖流通面值，满足质量、流动性、隔离、托管和风险管理要求；持有人享有按面值赎回权。有效赎回申请原则上应尽速处理，通常在收到申请日之后1个营业日内处理（除非HKMA另行批准）。这不是链上转账即时换成银行存款的承诺，也不是对二级市场价格的保证。[2]

【官方事实｜最低财务资源】非认可机构申请人/持牌发行人的最低实缴股本为HK$25,000,000，或经金融管理专员批准、金额等值或更高的其他财务资源；实缴股本可用港元或可自由兑换为港元的其他货币计值。此标准适用于发行人的法律主体，不按币种或链分别计算。发行人本身属于《银行业条例》下认可机构（AI）时，非AI的这项最低实缴股本/替代资源要求不适用；这项例外不扩展至同一集团内其他公司或分销银行。HKMA仍可按个案要求更高股本或额外财务资源；非AI另受股权资金支持的流动净资产要求约束；AI不适用监管指引5.2.1的该项要求，须遵循《银行业条例》及相关指引。HK$25m不是储备金，也不代表全部资本或流动性要求。[2]

【官方事实】HKMA于2026-04-10公告向Anchorpoint Financial Limited（FRS01）及HSBC（FRS02）发出稳定币发行人牌照，牌照当日生效；所查官方登记册最后修订日为2026-04-23并列出两家持牌人。该登记册是页面修订日所示的官方记录，不足以证明之后绝无新增牌照。[19]

### 2.2 新加坡：2023政策已定，专门SCS法律实施尚待核验

【官方事实】MAS于2023-08-15最终确定单一货币稳定币（SCS）政策框架，适用对象包括在新加坡发行且锚定新元或G10货币的稳定币。合规发行人方可申请“MAS-regulated stablecoin”标签；政策框架的公布本身不等于SCS专门牌照制度已在当日进入现行成文法。[3]

【官方政策要求】必须把资本和流动资产两个门槛分开：

- **基础资本：**S$1,000,000与年度运营开支50%两者取较高值。
- **流动资产：**年度运营开支50%与发行人评估的实现恢复或有序退出所需金额两者取较高值；恢复或有序退出所需金额须经独立核实。
- **储备：**任何时候至少覆盖流通面值100%，并满足框架的储备构成、估值、隔离及托管要求；2023最终回应附件A第19页明确每日按市价计量。
- **鉴证与赎回：**政策框架规定每月独立鉴证、年度审计，收到赎回请求后最长五个工作日按面值赎回。

以上是MAS 2023最终政策框架，不应写成截至2026-11-30已由SCS专门法全部生效的法定义务；资本/流动资产也不是储备覆盖的替代物。[3]

【官方事实/状态观察】MAS于2026-09-01启动PSA修法咨询P015-2026，页面列明意见截止2026-10-16 23:59。附件C明确为草案并注明可能修改、待AGC审阅。按本次查阅的MAS及AGC公开记录，截至11-30未查到后续正式实施法、新配套规则或新框架SCS许可/标签公告。MAS咨询页仍显示“Open”，但该字段与已过的页面截止时间不一致；不得将“未查到”写成MAS正式否定、无人获批或没有未公开审查。[4][5]

【官方事实/发行人披露】MAS金融机构目录将STRAITSX SGD ISSUANCE PTE. LTD.列为Major Payment Institution（MPI），服务类别含Digital Payment Token Service；这属于现行支付服务监管，不等于SCS发行许可或新框架监管标签。[21]

【发行人披露】StraitsX法律披露注明2026-07-18生效，称XSGD/XUSD获MAS对“即将实施框架”的“实质合规认可”，并将其所指范围解释为至少100%储备覆盖及为持有人利益隔离持有的储备账户/信托安排。这是发行人对认可含义的公开陈述，不是逐项检查报告，也不能外推为已满足最终框架全部资本、流动资产、赎回和鉴证要求。[22]

【官方事实】MAS 2023-11-16演讲说明当时的过渡期做法：立法修正生效前，MAS依据PSA对三家实体作出发行“实质符合即将实施框架”稳定币的原则性批准，并点名StraitsX SGD Issuance（XSGD）及StraitsX USD Issuance；MAS同时说明，待立法修正生效后，这些稳定币才会被视为“MAS-regulated stablecoins”。因此，过渡认可、MPI/DPT资格和未来正式SCS标签是不同监管层次。[23]

### 2.3 港新监管横向比较：法定规则与政策框架分开

| 监管项目 | 香港 | 新加坡 |
|---|---|---|
| 专门制度状态 | 《稳定币条例》自2025-08-01生效；发行人牌照制度已实施。 | MAS于2023年最终确定SCS政策框架；截至2026-11-30本次所查公开官方记录未发现2026年拟议修法已颁布生效或新SCS牌照/标签公告。此为公开资料检索观察，不代表监管机关确认“无人获批”。 |
| 最低资本/财务资源 | 非AI发行主体：实缴股本至少HK$25m，或经金管局批准的等值/更高其他财务资源；AI发行人不适用该项非AI最低门槛。金管局可加高要求；流动净资产及履约资源义务另计。 | 2023政策框架：基础资本为S$1m与年度运营开支50%两者取较高值。该项是框架政策要求，不应表述为截至本报告日已在专项SCS成文法中生效。 |
| 流动性要求 | 非AI须具足够财务资源及股权资金支持的流动净资产；AI按《银行业条例》及相关指引执行（监管指引5.2.2）。 | 流动资产为年度运营开支50%与发行人评估的恢复/有序退出所需金额两者取较高值；与基础资本及储备分列。 |
| 储备覆盖 | 每种稳定币独立储备池，至少100%覆盖流通面值；须符合资产质量、隔离、托管及风险管理规则。 | 政策框架要求任何时候至少100%覆盖流通面值，另有储备构成、隔离及托管要求。每日按市价计量（附件A第19页）。 |
| 按面值赎回期限 | 有效申请原则上尽速处理，通常在收到申请日之后1个营业日内处理，除非金管局另行批准。 | 政策框架规定收到赎回请求后最迟5个工作日按面值赎回；不是现行专项法下已实施期限。 |
| 独立鉴证/审计 | 按香港现行条例及HKMA监管指引执行；具体频率和范围应依据适用条文、指引及牌照条件，不机械照搬新加坡框架频率。 | 政策框架要求每月独立鉴证、年度审计；实施细节仍受未来立法/规则影响。 |
| 持有人权利 | 现行法例规定按面值赎回权及相关储备处置权利；有效申请、AML和其他法定条件仍适用。 | 2023政策框架拟要求持有人有对发行人的直接按面值赎回请求权；专项立法实施状态见上行。 |

**证据状态说明：**香港Cap.656法例链现由LegCo原始PDF、官方现行文本网页提取和E.R.2编辑修订记录共同支持；原始PDF与提取快照的SHA-256列入新增归档索引。现行合并版PDF二进制直链仍不可用，但响应已保留为HTML并作明确标注，故不影响第8、13条的可追溯核验。HKMA许可说明与过渡安排PDF分别支持一般制度要求及既有发行人的限定过渡时间线。新加坡政策参数已在官方MAS最终回应PDF原件（20页）附件A第19页复核；该文件通过 PDF 签名及结构校验并已归档。政策性质不变，不代表专项法律已生效。[1][2][3][5][59]

## 三、供给、储备披露与证据边界

### 3.1 HSBC RedCoin（RCHKD）

【发行人页面历史观察｜前版登记值】前版记录HSBC透明度页在2026-11-30访问时标注的最新数据日为**2026-11-28**，并记录流通面值HK$592,211,431.36、储备市值HK$593,211,431.36（页面列为现金）及7日变化-HK$553,927.45。本轮归档的原始 HTML 未包含这些渲染值，无法从本地响应复现；因此这里只保留为前版记录的发行人页面观察，不称为本轮重新核实或可验证的历史快照。按该登记值计算，储备较流通多HK$1,000,000，覆盖率约**100.1689%**（约100.17%）；这是基于前版登记值的算术复算，不是独立鉴证结论。[6]

【核验修正】原底稿所写“截至11-29流通HK$592,347,059.76、储备HK$593,347,059.76、7日变化-HK$554,151.36”，本次未能在所查HSBC透明度页或已发布周报中复现，且没有取得11-29官方页面存档/原始快照。因此**不作为已核实数据**；不得把它继续写成11-29官方已验证值。[6][9]

【发行人披露】HSBC 2026-11-25周报（报告编制日11-27）列流通HK$592,798,061.37、储备HK$593,798,061.37，储备全部为港元现金；PDF原列覆盖率为100%（整数显示），并注明周三23:59 HKT为数据截止、每周五发布。HSBC透明度页将周度报告标为“未经审计”[6]；该PDF本身未明确写出此词，也未附独立鉴证意见。金额相差HK$1m；“100%”是周报的整百分比呈现，不能当作精确比率。[9]

【发行人披露】HSBC透明度/FAQ页称，首份由独立外部审计师编制的储备鉴证预计于2026年第四季度结束后发布。截至本报告截点，本次未见该鉴证文件。故“全部现金”是HSBC的储备组成自述，不得表述为审计师已确认足额。[6]

### 3.2 Anchorpoint HKDAP

【发行人披露】Anchorpoint透明度页在本次2026-11-30访问时显示最新数据自身日期为**2026-11-18**。页面原始字段为：Circulation 103,404,235；Reserves 104,520,931；近30日ISSUED 97,299,339、REDEEMED 2,025、Change in circulation +97,297,314；累计字段“Transaction vol.” 260,116,217。该动态页面没有为这些原值明确标注单位；“Last 30 days”没有给出窗口起止日；“Transaction vol.”没有定义单位、计算和过滤规则。本文只原样记录页面字段，不将它们解释为HKD支付额、笔数、收入或真实经济交易量。[10]

【核验修正】此前记录的 11-25 透明度页数值（Circulation 103,103,944、Reserves 104,221,265 及 Transaction vol. 261,366,964 等）前轮未能从动态页历史存档复现，也没有历史页面快照。因此不再把它们称为已核实的 11-25 官方数据；前轮动态页观察为 11-18；本轮已重新打开 11-25 静态周报，见下段。[10]

【发行人披露｜本轮复核】Anchorpoint 2026-11-25静态周报第1页图表及注2列流通HK$103.10m、储备HK$104.22m，其中HK$1.12m为发行人出资超额抵押；截点为当日23:59 HKT。按圆整金额计算覆盖率约101.09%。图例列银行存款和可交易债务证券，未列精确分项金额。该PDF是发行人披露，非独立鉴证；不支持动态网页的精确原值或交易字段。[11]

【发行人披露｜历史对照】Anchorpoint 2026-11-18周报以HKD million圆整呈现流通HK$103.40m、总储备HK$104.52m，其中HK$1.12m为Anchorpoint出资的超额抵押；数据截点为11-18 23:59 HKT。Anchorpoint透明度页将周报标为“未经审计”[10]；该PDF本身未明确写出此词，也未附独立鉴证意见。[55]

【发行人披露】Anchorpoint透明度页称项目处于Beta Access，限定为选定获准分销商及机构/企业用户接入；页面将周报标为“未经审计”，并称Full Launch后的定期独立储备鉴证尚待公告。产品状态和发行人余额披露不等于独立储备保证，也不证明支付采用。[10][11][24]

### 3.3 XSGD：报告日供给与鉴证范围

【独立鉴证】StraitsX SGD Issuance Pte. Ltd.的XSGD Reserve Account Report报告时点为2026-09-30 23:59新加坡时间：流通21,918,839枚，面值S$21,918,839；隔离信托账户储备资产市值S$21,931,865，由现金S$11,238,024及符合报告标准的MAS SGD债券/票据或相关隔夜逆回购资产S$10,693,841组成。报告列11条已批准发行链：Ethereum、Zilliqa、Polygon、Hedera、Avalanche、Arbitrum、XRP Ledger、PlatON、Base、Solana、XLayer。[7]

【计算】储备比流通面值多S$13,026，覆盖约100.0594%。这仅是9-30时点报告数据，不是11月底实时余额或支付量，也不是持续实时覆盖的证明。[7]

【独立鉴证范围】KK YAP & ASSOCIATES依据SSAE 3000 (Revised)对报告定义的Reserve Account Information提供合理保证意见，认为其按报告标准在所有重大方面公允陈述。该意见不涵盖内部控制有效性、每笔XSGD的即时赎回、实际支付活动、普遍持有人权利的法律可执行性、整体财务报表或MAS新SCS法定标签。[7]

【截至日观察】StraitsX XSGD产品页为动态页面，访问时部分统计字段显示“000”，其当前链清单与9-30鉴证报告列示的11链不完全一致；不将动态页零值回填到9-30报告日，也不据此认定鉴证报告错误或某链已停止发行。按本次访问的发行人XSGD页面/公开报告入口及10-31报告公告，本次检索未找到晚于9-30的发行人月度储备报告；这是“在所查公开入口未找到”的范围限定，不证明不存在未公开报告或其他发行活动。[8][25]

> **不同日余额不可相加为市场规模。** 前版登记的RCHKD 11-28页面观察值、HKDAP 11-25周报、XSGD 9-30为不同日期、不同币种、不同披露/鉴证口径的存量。即使将港元币余额做算术相加，也只会得到异日快照的混合数，不能称同日香港市场总量、支付规模或份额。

## 四、应用与支付：产品可用性不等于真实本币支付采用

### 4.1 香港：RedCoin零售入口与代币化基金

【企业自述】HSBC于2026-10-23宣布RedCoin在PayMe推出，可用于其应用内P2P转账及商户付款；HSBC提及PayMe既有用户与商户网络。2026-11-26 HSBC又称RedCoin上线约一个月用户超过100,000，但公告未定义用户是否为持币者、钱包激活者或活跃付款人，也未披露活跃商户、交易笔数/金额、复购和收入。平台用户与商户触达不能记为RedCoin采用量。[12][26]

【企业自述】HSBC 2026-11-19公告称，符合资格客户可通过HSBC HK App以最低HK$100（RCHKD100）认购HSBC Global Money Funds – Hong Kong Dollar代币化Class SD份额；注释称认购时RedCoin先兑换成等值港元，实际结算取决于下单时间和基金安排。该产品已上线，不代表基金直接以RedCoin作为底层结算货币，也没有量化已实现的结算速度优势。[13] HSBC的一般性代币化基金指南另述数字流程的产品机制/潜在便利，但不是该具体产品实际结算表现的证据。[27]

【资格边界】HSBC FAQ列明HSBC HK App内钱包激活条件，包括年满18岁、单名综合账户、汇丰记录中有效香港身份证及住宅地址、有效手机和电邮，以及激活时人在香港。此为App钱包激活条件，不应等同全部基金投资资格。基金完整资格、风险等级/适合性、额度及其他限制仍须以基金发行文件和交易界面为准；指定11-19公告没有逐项列明。[6][13]

【发行人披露】PayMe与HSBC HK App中的RedCoin钱包彼此独立，不能互转；RCHKD通过智能合约在汇丰自有DLT网络创建和转移。RedCoin本身不付息，不是银行/综合账户存款，也不受香港存款保障计划保障。基金份额分派若有，不等于RedCoin付息。[6][13]

【企业自述】HSBC所称超过10万用户、PayMe覆盖用户与商户网络是用户触达/可用性信号，不是实际付款数据。基金认购金额、RedCoin支付/赎回流水、交易笔数、实际结算时间分布及收入截至截点未披露。[6][13]

### 4.2 香港：HKDAP Beta、单笔用例与自托管验证

【企业自述】Finloop、QFPay HK与Anchorpoint于2026-10-16的联合稿称已完成一笔HKDAP本地支付用例，描述商户接受HKDAP并沿用港元结算流程。但公告未披露金额、付款人/商户身份角色、支付凭证或链上交易ID，也未独立确认其是否真实外部消费者/商户商业付款，而非演示、测试或合作方内部流程。因此只能称“合作方自述一笔支付用例”，不能推论持续支付采用。[28]

【企业自述】Anchorpoint 2026-11-03发布的Open Wallet Verification Framework材料是自托管钱包身份/凭证验证和HKDAP转移的技术试点演示。未见可复现交易记录、公开测试报告或独立评估；不证明全开放钱包接入、零售产品上线或支付规模。[29]

【企业自述】白皮书、已公布的分销商安排和Beta公告支持发行人公布的分销渠道与限定接入条件；但不证明活跃客户、真实外部付款、复购、商户覆盖或商业规模。Anchorpoint FAQ称完整分销商名单待Full Launch，故现有材料不视为完整名册。[24][30]

### 4.3 新加坡：OKX Pay路径与商户覆盖

【媒体转述/企业产品说明】OKX Pay消费者在OKX SG以USDC或USDT余额扫码付款。Reuters报道资金经转换为XSGD后商户收到SGD；StraitsX/OKX产品说明支持USDC/USDT付款与SGD收款，但未独立确认XSGD中间转换，也未说明商户款项是否入银行账户。故按媒体报道，XSGD是本币转换/结算桥梁，而非用户实际支付币或商户最终持有的稳定币。[14][15]

【企业自述】OKX/StraitsX称该服务可在数千家参与GrabPay商户地点使用。这是可接入或受理网络范围，不等于相同数量商户实际收到稳定币相关付款；公开资料未给出XSGD终端支付笔数、金额、活跃付款人、活跃收款商户或收入。[14][15]

### 4.4 OCBC跨境企业收款试点

【企业自述】StraitsX于2026-11-23宣布与OCBC开展跨境稳定币收款试点，首位客户为NTT DOCOMO ASIA；方案将专属钱包地址、来款识别、合规及对账连接OCBC企业账户与法币出金。[16]

【媒体转述】Tech in Asia报道一笔从日本发出的试点付款在日元截点后同日记入OCBC账户。The Industry Spread的归档响应同时含报道文本与“Page not found”回退标记，自动内容校验未通过；本报告不把它作为独立佐证。StraitsX公告未列币种、金额、交易ID，也未说明该笔是否由NTT DOCOMO ASIA发起；故不能称为XSGD付款或将单笔试点推广为已规模化日本—新加坡商业走廊。[17]

### 4.5 支付证据分层表

| 观察指标 | 能说明什么 | 不能说明什么 |
|---|---|---|
| RedCoin首月用户逾10万 | 【企业自述】上线初期用户触达信号 | 活跃付款人、支付额、复购、商户实际收款或收入。[26] |
| 前版登记的RedCoin 11-28余额/储备 | 【发行人页面历史观察，本轮未复现】前版登记的供给与储备自述 | 当前页面状态、可验证历史值、支付额、独立鉴证或交易采用。[6] |
| HKDAP页面11-18流通及“Transaction vol.” | 【发行人披露】动态页当前显示的Beta供给与字段 | 单位、口径不明；此前留存的 11-25 数值本次未复现；不能解释为支付金额、笔数、商户流水或收入。[10][55] |
| HKDAP合作方称一笔支付 | 企业披露存在单笔用例 | 外部商业性质、金额、可重复使用、独立验证。[28] |
| OKX/GrabPay数千参与商户 | 产品潜在受理网络 | 实际使用该稳定币结算的商户数或支付笔数。[14][15] |
| Alipay+—GrabPay交易增长 | 支付整合产品活动变化 | 逐笔以XSGD结算、XSGD金额或XSGD收入；StraitsX与基础设施合作方的页面是同一案例材料，不构成独立交易验证。[32][60] |
| OCBC跨境pilot | 有试点设计及媒体转述的单笔到账 | XSGD币种、付款主体、成本/规模、重复商业采用。[16][17] |
| XSGD链上供给、DEX/借贷指标 | 链上供给及部分DeFi流动性【第三方动态数据】 | 终端消费、跨境付款、发行人收入或全网完整供给。[33] |
| 东南亚非美元稳定币聚合指标 | 2025Q2第三方报告所述区域性链上/DEX统计 | XSGD专属GTV、商户支付或结算币种拆分。[34] |
| Ensemble、BLOOM、Guardian、批发CBDC | 代币化资产/结算制度与试点进展 | 私人HKD/SGD稳定币采用、支付量或持币人数。[35][36][37][38] |

## 五、货币经济学、支付轨道与市场前景

### 5.1 港元与新元不是同一汇率制度

【官方事实】香港联系汇率制度自1983年实施，港元在HK$7.75—7.85兑US$1兑换区间内运作：7.75强方HKMA按银行要求卖出港元、收取美元；7.85弱方HKMA按银行要求买入港元、支付美元。美元资产支持货币基础，触发兑换保证后总余额和利率自动调整。该兑换承诺是HKMA与银行间安排，不是港元稳定币持有者可直接向HKMA按7.75/7.85赎回的保证。[39][40]

【官方事实】MAS以贸易加权新元名义有效汇率S$NEER为中间目标，管理其在政策区间内沿设定路径运行，可调斜率、中点和宽度；新加坡不对SGD/USD设固定双边汇率。[41]

【研判】HKD稳定币的差异化更可能来自港元本地账簿、香港金融资产与银行分销，而非相对美元的名义汇率优势。SGD稳定币可为新元计价资产/账款提供本币数字结算，但货币政策独立性不自动产生国际持有需求。两者都可能作为美元稳定币网络中的本币结算工具，而不必成为独立全球储备货币。

### 5.2 为什么经济主体会持有本币稳定币？四类需求与余额关系

【研判｜待检验需求分类】港元或新元稳定币的锚定币种本身，不足以证明本地持有需求。需分别检验四种动机：

| 需求类型 | 港元稳定币可能对应的余额 | 新元稳定币可能对应的余额 | 需要看到的验证证据 |
|---|---|---|---|
| 交易性 | 港元商品服务付款、工资或本地收款前后的短时余额 | 新元计价商品服务、费用、收款或供应商付款余额 | 按币种披露的外部付款、收款及重复使用；不能用钱包或商户覆盖替代 |
| 资产结算 | 与港元基金、债券、证券或抵押品交割配对的现金腿 | 与新元金融资产或新加坡企业账款配对的现金腿 | 实际交割资产、现金腿币种、结算终局与交易凭证；代币化资产试点不自动证明使用私人稳定币 |
| 预防性 | 为非营业时间、赎回延迟、跨境付款或资金错配准备的企业备用余额 | 为跨境营运、时区错配及新元账款准备的流动性缓冲 | 账户/钱包平均余额、峰值需求、持有时间、预筹资及压力期赎回表现 |
| 储值 | 在待支付义务以外继续持有港元敞口或链上流动性的余额 | 在待支付义务以外持有新元敞口或链上可用余额 | 持有人用途、余额分布、持有期限及相对银行存款/美元币的机会成本；仅有发行量不够 |

上述是分析假说，不是已测得的港元或新元稳定币需求结构。港元联系汇率制度或新加坡的S$NEER框架，都不会自动创造稳定币持有人或保证储值需求；仍需有本币现金流、可接受的付款对象、可信赎回及相对于既有轨道的净收益。[39] [41] [47]

【方法口径｜结算流量不等于所需余额】若F是同一期间去重、真实外部且定义明确的结算流量，B̄是为该用途持有的期间平均余额，则可定义周转速度V=F/B̄，因而B̄=F/V。稳态下，平均在途余额也可近似为单位时间结算流量乘平均持有时间。举例仅作纯假设：年度结算流量为HK$100bn或S$100bn，若每年周转4次，所需平均余额约25bn；若周转20次，则约5bn。流量相同但资金停留时间或周转速度不同，所需平均余额可以显著不同。峰值预筹资、季节性和备用余额另受日内流量、出入金延迟、资金池能否共享和净额结算影响；若这些余额已纳入B̄，不应重复加总。[51]

该关系是定义与机制框架，不是本地稳定币测算。当前未取得可复现的HKD/XSGD外部结算流量、期间平均余额、持币时间、稳定币专属周转速度或预筹资库存数据。发行量、储备额、链上毛转账、自转、铸造/赎回和跨链重复，均不能直接代入F或B̄。CPMI对总额结算、预筹资及日内流动性的讨论支持上述机制解释，但不提供港新稳定币需求估计。[51]

### 5.3 既有支付轨道：比较端到端，而非只比链上速度

【官方事实】香港FPS连接银行与储值支付工具运营商，支持港元/人民币、24/7近实时支付、电子钱包充值及线上支付；具体到账时间仍依服务机构。[42] Payment Connect则连接香港FPS与内地IBPS，是受方向、机构覆盖、服务时间、开户资格和限额约束的跨境服务，不可把FPS所有交易说成跨境；HKMA页面的机构清单为2026-09-02快照、页面修订日为2026-09-08。[43]

【官方事实】新加坡PayNow通过FAST处理参加机构间的新元即时转账。手机号、NRIC/FIN、个人VPA及企业UEN是代理标识；QR/SGQR是扫码付款渠道，不是与代理标识同类的寻址代理。PayNow参与机构、特定跨境连接的覆盖范围与限制各不相同。[44][45] MAS/ABS 2026-11-18发布PayNow Gen2路线图，多项能力将在2027—2028分阶段实施：SGQR+互通、电商深链接公共标准/设施、政府付款提升、P2M争议与退款规则、结构化数据等，不得写成已全面部署。[46]

【研判】稳定币的比较终点应是收款人能实际支配目标法币或资产，不是区块链确认时间。应在相同走廊、金额、币种、客户类型、服务时间及付款目的下，与银行转账、FPS/PayNow、钱包或汇款方案比较总成本、到账分布、失败率和法律最终性。

### 5.4 代币化结算：不同负债不能混为稳定币

【官方事实】HKMA 2026-11-02称Project Ensemble TX试点参与增至12家银行和20家行业先行者，新增在代币化央行货币（tokenised CeBM）下24/7银行间结算代币化存款交易的能力。参与者数量代表试点网络参与，不是稳定币发行量或消费者采用。[35]

【官方事实】MAS BLOOM探索代币化银行负债与符合监管预期的稳定币等批发结算资产；Project Guardian开展多资产类别代币化试验；MAS 2026-11-19披露新元测试网络发行S$100m代币化MAS票据并以批发CBDC结算，属于机构试验而非公众零售CBDC或私人稳定币支付。[36][37][38]

**边界：**代币化银行存款是商业银行负债的数字表示；批发CBDC是央行负债/机构结算资产；私人稳定币是私人发行人的代币化负债或付款承诺。法律主体、持有人权利、储备和应用阶段各异，统计不得互换。

### 5.5 市场背景不能直接变成TAM

【官方事实】BIS《2026年度经济报告》截至发布时称，按市值计99.4%的法币支持稳定币锚定美元；分母是法币支持稳定币存量结构，不是交易量或所有稳定币。BIS估计2025年稳定币年度交易量约US$28tn，并指出同一实际持有人控制钱包间交易调整后远低于毛值；同章另引Visa的调整后年度交易价值约US$390bn。两项并非已证实同数据集、同筛选规则的毛/净序列，不能据此计算支付市场占比或真实商户付款额。[47]

【官方统计】HKMA 2025年第四季度SVF统计：期末在用账户86,401,000（约8,640.1万）、季度交易约22.801亿笔、总交易金额HK$272.404bn；消费支付HK$81.854bn，其中POS HK$47.526bn、线上HK$34.328bn；P2P HK$16.501bn、提款HK$60.568bn、增值HK$113.481bn。消费支付约占总金额30.0%，增值与提款约占63.9%（本报告计算）。[48][49]

【官方统计口径限制】“在用账户”是期末可使用账户总数，不是去重自然人或活跃用户。提款包含转账、ATM现金及对外汇款等；增值/提款是资金进出，不是消费。2025统计分类有调整，跨期对比须遵照附件注释。[49] 因此SVF证明香港存在成熟的储值支付基础设施和竞争基准，不是稳定币用户数、可替代支付额或TAM；HK$272.404bn总额及HK$81.854bn消费额均不得直接当作稳定币可捕获市场。

【研究背景】HKMA RM02/2026研究样本为USDT对12种新兴市场货币的交易所报告法币交易量，讨论汇率波动关联/传导；其“约99%”美元稳定币背景数据与BIS 99.4%在日期、分母、定义上各自独立，不能拼成统一序列，也不能外推为港新本币稳定币支付采用率。[50] 另有2025Q2东南亚非美元稳定币行业分析报告区域聚合链上与DEX指标，但没有XSGD专属、按付款币种拆分的商户支付数据，仅作宽泛背景而非采用证据。[34]

## 六、核心商业模式框架：三种发行路径，各自需要证明什么

以下按三条发行路径分述。它归纳公开产品结构，不是监管机构划分，也不是已验证的收入模型；其中价值假说均为可证伪的商业假说。

#### 银行生态型：RedCoin

**核心资源与当前产品路径：**HSBC银行客户、PayMe及HSBC HK App入口、银行账户和自有DLT；已宣布PayMe付款并上线代币化港元基金认购入口。

**价值假说（未验证）：**银行客户关系、支付入口与财富产品之间可能形成协同，降低分发摩擦或支持资金管理。

**现有证据边界：**PayMe与HSBC App钱包彼此独立、不能互转；基金认购时RCHKD先兑换为港元。超过10万用户是HSBC披露但未定义的用户数，不是付款人数；未披露支付额、复购和收入。[6] [13] [26]

**成立所需的后续证据：**按活跃付款人和商户披露支付笔数/金额、基金认购/赎回、兑换与结算时间、留存；并单列发行实体储备收益、分成、成本及集团协同归因。

#### 持牌分销网络型：HKDAP

**核心资源与当前产品路径：**Anchorpoint持FRS01[19]；Beta阶段以授权分销商接入企业、机构及专业投资者，并探索外部钱包和商户流程。

**价值假说（未验证）：**发行许可、机构分销和外部应用接入可能支撑机构结算网络。

**现有证据边界：**Beta与分销名单证明可接入安排，不等于客户活跃或网络效应；合作方公布的单笔用例没有金额和独立凭证；页面“Transaction vol.”未定义。11-25底稿动态值本次未复现。[10] [24] [28] [55]

**成立所需的后续证据：**独立客户/交易对手、连续重复结算、金额与币种、实际分销商活跃度、赎回质量及可归属净服务/发行收入。

#### 支付基础设施型：XSGD

**核心资源与当前产品路径：**多链发行、SGD出入金、兑换、QR/平台和企业收款连接；2026-09-30报告覆盖11条发行链。

**价值假说（未验证）：**支付/FX/API及跨境连接服务可能比单纯发行余额更能捕获价值。

**现有证据边界：**OKX Pay公告称消费者用USDC/USDT、商户收SGD；XSGD作为中间转换桥主要来自媒体报道，不是逐笔独立验证。多链供应、覆盖商户和链上GTV都不是XSGD终端支付或收入。[7] [14] [15] [33]

**成立所需的后续证据：**按结算币种披露重复付款、商户收款与XSGD实际周转；公开兑换价差/手续费分成、赎回成本、API收入及多主体成本。

三种模式未来可以有不同成功标准：RedCoin未必需要成为公链主流资产才有银行生态价值；HKDAP需要证明分销网络产生重复的独立机构需求；XSGD需要证明基础设施接入转化为真实本币结算需求和可归属服务收入。以上都是研判，不是发行人已披露的真实收入结构。

## 七、市场前景与结构性判断

### 7.1 可能有增量的场景

【研判】较有逻辑的机会不是笼统“本地转账更快”，而是：

1. **本币资产交割：**在同一账本上交割港元/新元现金腿与代币化基金、债券或抵押品；关键验证是实际交易、赎回与法律终局。
2. **企业跨境收付款：**在多时区、非营业时间的账款工作流中缩短端到端收款时间，前提是两端出入金、合规、汇兑和对账均可用且总成本更低。
3. **银行内/平台内财富与资金管理：**RedCoin基金认购已上线，可观察的下一步应是公开的实际认购/赎回量、使用频率、结算时长分布及适合性边界，而不是将产品公告等同交易规模。
4. **链上本币流动性：**借贷、DEX或抵押用途可构成本币金融活动，但与商户支付分开统计，并应披露外部经济活动和去重口径。

### 7.2 结构性制约

【研判】

- **替代性强：**香港FPS/SVF、内地互联支付、新加坡FAST/PayNow已提供强大的法币入口、代理寻址和退款/商户体系。
- **美元网络效应：**美元稳定币交易对、抵押品与钱包流动性更深；本币币常是“最后一段本币结算”，未必是全程中介资产。
- **储备收益不等于发行利润：**现金储备可能低收益，储备收益还涉及分销分成、银行/托管成本及资本占用；无息代币也不自动使收益归发行人所有。
- **银行负债与央行结算的竞争：**代币化存款或代币化央行货币可能提供机构原子交割和24/7结算，压缩私人稳定币独特性；也可能成为互操作的结算腿。
- **法币出入金/跨境边界：**链上可转移不等于可按面值即时兑现，制裁、AML、客户资格、流动性和当地支付法规仍约束实用性。

## 八、风险、反方与可证伪条件

| 当前论点 | 可能反方/风险 | 什么证据会推翻或强化判断 |
|---|---|---|
| 牌照/制度改善信任 | 合规不自动创造交易需求；固定成本可能压过收入 | 同期独立发行/赎回和付费客户数据，或长期有余额但无外部流水 |
| 稳定币可能改善跨境交割 | 入金、换汇、出金、链费、合规和流动性可能抵消链上速度 | 同走廊、同金额的P50/P95到账时间、失败率、法币可用时间和全成本对照 |
| 企业及代币化资产结算较有增量 | 代币化存款、央行货币或传统RTGS可能已满足机构需求 | 多个无关联客户的重复结算、明确结算资产币种、真实交易ID及成本收益数据 |
| 港新本币稳定币可补充美元币 | 美元网络效应强，本币出入金成本及市场深度有限 | 有机本币持有需求、可观测交易对深度、复用/赎回、跨平台资金留存数据 |
| RedCoin基金产品可形成闭环 | 资格、兑换和基金安排可能使路径不比既有认购快；资金未必重复使用 | 认购/赎回额、客户数、转化率、结算时长、费用和复购披露 |

**本报告判断的可证伪条件：**若连续至少两个季度出现由独立审计/第三方可验证的外部终端支付流水，清晰区分币种、客户、商户、铸造/赎回、自转和跨链重复，并显示实际复用及多个走廊的全包成本优势，则可独立上调采用轴判断；发行人披露扣除补贴、储备分成和资本成本后的持续正贡献，才可上调商业可持续性轴，不要求两轴同步。反之，若余额增加而支付数据仍缺失，不能据此提高采用评级。

## 九、量化证据与仍缺数据

| 数据点 | 日期/来源属性 | 可支持结论 | 关键缺口 |
|---|---|---|---|
| 前版登记的RCHKD 11-28流通HK$592,211,431.36、储备HK$593,211,431.36、7日变化-HK$553,927.45 | 11-28；HSBC动态页历史观察【本轮未复现】 | 前版登记的发行人页面观察；按该记录值计算覆盖约100.17% | 归档的原始 HTML 不含渲染值，不能视为本轮核验或可验证历史快照；11-29 底稿值亦未复现；独立储备鉴证尚未发布；无支付流水。[6][9] |
| HSBC 11-25周报流通HK$592,798,061.37、储备HK$593,798,061.37 | 周三截点；发行人透明度页将周度报告标为未经审计 | 可追溯日期存量；PDF列100%为整百分比 | PDF本身未附独立鉴证意见；不等同动态页或独立审计；口径不能混为同日。[6][9] |
| HKDAP页面值103,404,235/104,520,931 | 页面显示数据日期11-18；原值单位未注明【发行人披露】 | 记录11-18页面字段 | 11-25动态精确值未复现；周报圆整值另列。[10][55] |
| HKDAP流通HK$103.10m、储备HK$104.22m | 11-25静态周报【发行人披露】 | 圆整余额及约101.09%覆盖率 | 不支持动态精确值、支付额或独立鉴证。[11] |
| HKDAP页面近30日变化+97,297,314、累计“Transaction vol.” 260,116,217 | 当前动态页显示11-18 | 仅是未标单位的发行人页面字段 | 窗口边界、定义和过滤未知。[10] |
| RedCoin用户超过100,000 | 11-26；HSBC企业自述 | 用户触达信号 | 活跃定义、付款人数/金额、复购、商户和收入缺。[26] |
| XSGD流通21,918,839、储备市价S$21,931,865 | 9-30；发行人报告及独立合理保证 | 单日11链供给与储备信息 | 不是11月底余额/支付量；鉴证不是整家公司或新法牌照审查。[7] |
| HKDAP一笔支付用例 | 10-16；合作方自述 | 有一项公开支付用例说法 | 外部商业性质、金额、链上凭证及独立验证缺。[28] |
| OKX Pay商户网络及Alipay+增长 | 企业产品/案例披露 | 接入网络、产品活动信号 | XSGD实际商户数、笔数、金额与收入未拆分。[14][15][32] |
| OCBC跨境pilot单笔到账 | 11-23；企业公告+媒体转述 | 试点方案及一笔被报道的付款 | 币种、金额、付款主体、重复率、成本缺。[16][17] |
| 香港SVF 2025Q4 HK$272.404bn总额、HK$81.854bn消费 | HKMA官方统计 | 成熟支付生态与替代基准 | 非稳定币份额；账户非去重用户，总额含资金增值/提款。[48][49] |
| BIS 2025约US$28tn稳定币交易估算 | 2026年报告 | 全球链上活动背景 | 不是终端支付金额；不同调整估算不能拼成单一净/毛序列。[47] |

**共同关键缺数：**两地均未披露可比的外部稳定币终端支付笔数与金额、去重活跃付款人、实际收款商户、复购率、跨境走廊拆分、退款失败率、手续费收入、补贴、发行人完整损益、储备分成和资本占用。HKDAP累计“Transaction vol.”不可解释；RCHKD用户数和余额不能补充支付量；XSGD鉴证供给和链上GTV不能替代支付证据。市场规模点估计在这些数据未公开时不报告。

## 十、端到端成本与单位经济性框架

### 10.1 成本比较口径

比较同一走廊、币种、金额、客户类型、付款目的、服务时段和成功标准；起点为付款人发出指令，终点为收款人可支配目标法币或资产。成本至少包括：入金、钱包/托管、链费、兑换价差、出金/赎回、KYC/AML与制裁筛查、对账、失败/退款/争议、欺诈损失、流动性与预融资占款机会成本、合规资本及客服。分别报告：

1. **客户显性费用**；
2. **各参与者真实资源成本**（发行人、分销钱包、支付/FX、银行、托管与账本分别列）；
3. **补贴后的全成本及补贴前成本**，避免参与者间重复计费。

同步报告P50/P95端到端到账时间、失败率、退款率、法定结算/可撤销状态、压力时赎回可得性。链上确认时间不能替代法币到账或法律最终性。

### 10.2 发行人期间净贡献与盈亏平衡

为避免储备收益分成与交易变动成本重复扣除，统一使用同一期间、同一币种的贡献式：

> **Π = B(y − d − c) + Vf + R − F − K**

其中，Π为该期间发行实体净贡献；B为期间平均、实际可生息的储备余额，不是期末流通量；y为储备资产实际毛收益率；d为分销/合作方储备收益分成折算到B上的期间成本率；c为与储备规模相关的变动运营成本率；V为真实、对外且符合收费条件的结算金额，排除自转、铸造赎回、测试及跨链重复；f为扣除交易层变动成本后的净费率；R为其他业务在扣除直接归属变动成本后的净贡献；F为期间固定合规、技术、托管、审计、客服等成本；K为资本及流动性机会成本。y、d、c、f须按同一期间口径，B与V使用同一计价货币。若储备分成按收益百分比约定，应先折算为以B为基数的d，避免再将其重复扣除。集团客户留存、基金销售或其他协同仅在属于发行法律实体、合法可归属且未重复计算时计入R；集团层协同另列。MAS 2023最终框架附件A限制SCS发行实体从事非发行相关服务及持有其他实体权益，因此不得默认集团支付、FX或API收入归属于发行实体。[3] 本式为税前经济贡献，不等同会计净利润。

若净储备贡献率y−d−c为正，且其他变量固定，盈亏平衡平均生息储备为：

> **B* = (F + K − Vf − R) / (y − d − c)**

若净储备贡献率为正，最低所需余额为max(0,B*)；若为零，盈亏只由非储备净贡献决定；若为负，扩大储备会降低净贡献，即使其他收入已覆盖固定成本，也可能因规模扩张而转亏。此为其他变量固定的局部敏感性，不是动态盈利预测。

【纯假设敏感性，不是发行人预测】假设期间平均生息储备B为S$500m或HK$500m，扣除分成与储备变动成本后的净储备贡献率(y−d−c)为2%，储备净贡献即10m；若Vf+R=0、F+K=10m，则Π=0。这里的“2%”已是扣除明确列示的储备分成及储备变动成本后的净贡献率，不再二次扣除。发行人真实收益率、可生息余额、分成、收入、成本及资本占用均未公开，以上不代表任何发行人的实际利润或预测。

## 十一、市场规模估算与避免重复计数

【方法框架，不是TAM点预测】对具体走廊和付款工作流自下而上估算：

- **可服务年度交易流量** = 符合条件客户数 × 年均可替代付款笔数 × 平均金额 × 稳定币实际可用比例；
- “符合条件/可用”须同时满足法律许可、付款人及受益人接受、币种匹配、出入金与赎回可得、目的地网络覆盖、合规和合同要求；客户流量基数须用可观察现金流验证；
- **可捕获流量** = 可服务流量 × 有证据的实际渗透率；二者不得混称TAM；
- **收入机会**还须乘可收费比例与净费率，并扣除获客、分销、流动性、合规及运营成本。

应剔除自转、交易所内部搬移、铸造/赎回、同一商业付款的多跳及跨链重复计数，区分总额结算、净额结算、名义贸易额和真正可替代的付款义务。支付用途平均余额可用年度净结算流量/周转速度作稳态近似，但需另估季节性、备用余额、储值和做市库存。贸易总额、SVF总额、全球链上GTV和代币市值均不能直接代入。

## 十二、采用规模与商业可持续性双轴框架

### 12.1 两条独立评价轴：采用规模与商业可持续性

本框架按**发行人 × 具体产品 × 具体用途**分别观察。横轴评估可观察采用阶段（证据质量是评级置信度，而非经济规模本身）；纵轴评估商业可持续性。两者可以并行变化，不是一条从试点到利润的线性成熟阶梯；无足够数据时不把任何发行人放进象限。

| 评价轴 | 分层观察 | 必要证据与解释 |
|---|---|---|
| **采用规模／证据强度（A轴）** | A0公告；A1技术验证；A2产品可用；A3可复核的外部交易；A4持续、重复商业使用 | A0–A2分别代表计划、测试或可用性，不等于交易。A3须辨明非关联外部付款人与收款人、交易性质、币种/结算资产、金额/笔数，并排除发行赎回、自转、测试与跨链重复。A4除A3外还需跨期、复购和多主体证据。 |
| **商业可持续性（S轴）** | S0收入/成本不可见；S1收入与直接成本可分列；S2净单位贡献可复算；S3扣除全部成本后持续正贡献 | S1只表明有可核验收入和成本数据；S2须扣除储备收益分成、支付变动成本、补贴及可归因风险损失；S3还须扣除固定成本和资本/流动性机会成本，并连续至少四个季度为正。 |

**研究观察门槛 v0.1（不是行业标准）：**若保留A4量化门槛，本报告暂用连续至少两个季度；至少10个互不关联付款实体及10个互不关联收款实体/商户；披露重复付款率（观察参考值≥30%）；每季度至少1,000笔外部支付，且笔数、金额和币种可复核。低频B2B用途可替代为至少10个独立付款企业与10个独立收款企业，连续两季，并每季至少25笔重复结算义务且披露金额。此为研究筛选门槛v0.1，缺乏足够行业经验数据，未来应按用途及新数据校准；未达门槛不等于没有业务。S3的四季度规则同样是本报告观察定义，不是普遍行业标准。

**截至截点的双轴判断：**RedCoin和XSGD有产品路径可用信号，HKDAP处于受限Beta；但三者均缺足够的公开、可复核外部支付数据以定位采用规模，也未披露可归属的完整收入与成本，故不作规模—盈利象限定位。就已披露产品阶段而言，RedCoin PayMe及基金入口、OKX Pay路径和HKDAP受限Beta可分别暂记A2（范围按具体产品限定），HKDAP单笔案例仅为A3待核验信号；经济轴暂记S0（信息缺失而非亏损）。这表示证据不足，不代表真实活动为零。

### 12.2 未来12—36个月条件情景（非概率预测）

| 情景 | 触发条件 | 可能结果 |
|---|---|---|
| 受限 | 余额集中但重复使用低；本币出入金成本高；传统支付更便宜；钱包/机构互通有限 | 产品继续存在，采用停留在小众或封闭生态 |
| 基准 | 少数企业/资产交割走廊重复商业运行；机构披露可核验流水但规模有限 | 受监管本币结算利基增长，与美元稳定币、存款代币并存 |
| 扩张 | 多银行/多钱包互通；两个以上季度外部流水可审计；端到端成本优势持续，赎回压力下可靠 | 本币结算网络扩展，并出现可持续的发行人/服务商经济性 |

### 12.3 监测门

| 监测门 | 需要的证据 | 截至截点判断 |
|---|---|---|
| G1 法律与赎回 | 有效牌照、持有人权利、赎回申请至到账的实测 | 香港专门制度已生效；新加坡专门立法/正式标签本次未查到 |
| G2 储备与流动性 | 同日流通/储备、资产拆分、独立鉴证、压力赎回与价差 | XSGD有9-30独立报告；两港元币所述鉴证未见；Anchorpoint透明度页称周报未经审计，静态周报未附独立鉴证意见 |
| G3 真实使用 | 去重外部支付、币种、金额、活跃付款人/收款人、重复率 | 证据不足，产品/单笔案例不构成规模 |
| G4 成本与经济性 | 同走廊对照、净收入、补贴后贡献、资本成本 | 未知；发行人损益及端到端成本缺失 |
| G5 开放与互通 | 跨钱包/银行/链真实资产交割、失败率和法律终局 | 产品与试点存在；规模化互通尚未证实 |

建议按月记录带访问时间和页面自身“As of”日期的余额/储备，按季度记录可核验外部支付与成本；各发行人分别评估，不以地区汇总掩盖差异。

## 十三、最终综合判断

**香港的可验证优势是制度和银行分销产品推进较快。**《稳定币条例》已生效，持牌发行人已有产品；RedCoin进入PayMe及代币化基金认购场景，HKDAP有机构Beta和支付用例披露。与此同时，前版登记的RCHKD 11-28透明度页余额及现金储备是发行人历史观察，本轮归档未保存其渲染数值；首份独立鉴证尚未见。Anchorpoint透明度页称其周报未经审计，静态周报未附独立鉴证意见，页面交易量字段定义不明。RedCoin用户数不是支付量，基金上线也尚无认购金额和实际结算表现。

**新加坡的可验证优势是XSGD供给披露历史和特定报告日独立储备鉴证。**该鉴证覆盖有限的储备账户信息，不证明实际支付或正式SCS标签。StraitsX对未来框架的实质合规认可，应与MPI/DPT许可、2023过渡期原则性批准和未来法定“MAS-regulated stablecoin”身份分开陈述。OKX Pay以美元币付款、XSGD转换、商户收SGD；OCBC试点币种未披露，因此不能将其计作XSGD支付量。

**综合研判：**两地当前都更接近受监管/受机构约束的早期应用，而非已规模化的本币零售支付网络。香港监管法制领先，新加坡并非“没有监管关系”，而是SCS专门框架法定化/标签仍待公开核实；XSGD拥有更具体的独立储备报告，但这不构成采用领先的证明。未来竞争可能表现为美元稳定币承担跨境流动性与交换，本币稳定币承担本地计价和资产交割，代币化银行存款与央行货币承担部分机构结算。真正的成功标准不是发行量、钱包触达或链上总量，而是有多少独立经济主体重复使用、收款人是否可支配目标资产、全包成本是否优于替代方案，以及扣除全部成本后是否持续创造净价值。

## 附录A：历史与市场背景量化数据

附录只列本轮能定位来源与口径的数据点。动态页面的访问时间与页面自身数据日分列；未形成完整序列的，不用插值补齐。以下传统支付规模只是竞争环境基准，不是稳定币可服务市场。

### A.1 XSGD供给、链上流动性与支付产品增长

| 指标 | 日期/原值 | 证据类型与口径 | 可支持结论及限制 |
|---|---|---|---|
| XSGD流通供应 | 2024-05-31：36,620,108；2024-06-30：41,770,109；2024-07-31：37,270,114枚 | StraitsX发行人档案页面列示的离散月末数据点；个别历史PDF本轮未逐份审计或保存。[25] | 展示供给余额在不同报告日的变化；不是期间发行/赎回总额或支付量。不可将未单独复核的档案链接视为逐份独立核验。 |
| XSGD流通供应 | 2025-12-31：21,471,018枚；2026-09-30：21,918,839枚 | 发行人储备报告档案；2026-09报告为11链总量并有独立合理保证。[7] [56] | 两个异日存量点相差447,821枚，计算约+2.09%；不能据两个端点推断连续月度趋势、交易或支付量。 |
| XSGD多链报告口径 | 2026-09-30流通21,918,839枚，报告列11条发行链；储备市值S$21,931,865 | 独立合理保证限于报告定义的Reserve Account Information；储备较面值多S$13,026，计算覆盖约100.0594%。[7] | 储备保证不覆盖支付活动、全公司财报、MAS新SCS标签或11月底实时余额。 |
| XSGD第三方追踪供应 | DIA页面标注2026-11-29约19.2m XSGD，覆盖8链；DeFiLlama页面标注11-26约16.51m、7链 | 第三方动态合约追踪/面板，不同链覆盖与模型。[33] [58] | 不同覆盖链、读取时间与算法不一，不能用来否定或替换11链鉴证报告；不是支付量。 |
| XSGD DEX与借贷 | DIA截至2026-11-29列8个DEX池/3个DEX，XSGD侧约US$751.7k；Base上5个Morpho市场毛存款约US$461.7k，约为DIA所追踪供应3.1%，约90%已借出 | 第三方动态快照；借贷为毛存款且可能重复存贷，DEX池总深度与XSGD单边余额不同。[33] | 只说明一日的部分链上流动性，不是支付额、净可用资金或历史趋势。DIA明确覆盖有限且部分日序列缺失。 |
| Alipay+—GrabPay整合 | StraitsX报告跨境交易笔数同比+174%，在GrabPay商户交易的Alipay+独立用户同比2.5倍；页面列22个支付应用、14个国家 | StraitsX披露；AvaCloud为同一合作案例的基础设施合作方呈现，并非独立交易验证。[32][60] | 指标属于支付产品总体活动变化，没有按结算资产拆分。不能称XSGD交易增长、交易金额或收入；商户/应用覆盖不等于活跃交易方。 |

历史供应点只用于呈现公开资料中可重建的片段；发行人页面虽列有月末/半月末报告档案，本轮未形成经逐份验证的完整月度CSV。正式复现时应从该档案逐个保存报告PDF、原值、页码及哈希。

### A.2 港元、新元与美元稳定币存量背景

| 资产/指标 | 数据时点 | 数值 | 证据类型 | 口径限制 |
|---|---|---|---|---|
| 前版登记的RedCoin流通面值 | 2026-11-28 | HK$592,211,431.36 | HSBC 动态页历史观察，本轮未复现 | 原始HTML不含该渲染值；不是独立鉴证或支付额；无可验证历史快照。[6] |
| HKDAP流通 | 2026-11-18 | 周报圆整HK$103.40m；动态页原始Circulation字段103,404,235 | Anchorpoint发行人周报/动态页 | 动态页单位未标注，周报 HKD million 圆整；此前记录的 11-25 数据未能复现。[10][11][55] |
| HKDAP流通/储备 | 2026-11-25 | HK$103.10m / HK$104.22m | 发行人静态周报，周报圆整值；其中HK$1.12m为发行人出资超额抵押 | 不是动态页精确原值，未见独立鉴证或支付采用。[11] |
| XSGD流通/储备 | 2026-09-30 | S$21.92m / S$21.93m（精确原值：21,918,839 / 21,931,865） | 11链储备报告日独立合理保证信息；报告日23:59 SGT | 保证仅限 Reserve Account Information；当前原件为 2026-09-30 报告，另一份仅为 2025-12-31 历史报告；不是 11 月底余额或支付量。[7] |
| 全球稳定币存量与美元锚定占比 | 2026-05-29/5月底 | 全球市值约US$320bn；按市值计，法币支持稳定币99.4%锚定美元 | BIS官方年度报告 | 99.4%分母限于法币支持稳定币存量，不是交易量/支付量。[47] |
| 全球稳定币市值面板 | DefiLlama页面截至2026-11-24 | US$281.081bn | 第三方动态市值面板 | 与BIS日期、覆盖及数据方法不同；不拼成时间序列，也不视为美元锚定币总额。[57] |

以上本地币种余额与全球美元稳定币背景不是同日同口径，不能合并成市场份额或同日供给总量。美元锚定币的全球主导份额是背景，不证明港新用户实际使用美元币或本币币。

### A.3 香港与新加坡传统支付体系规模

| 系统/统计 | 期间与原始值 | 本报告计算 | 口径及限制 |
|---|---|---|---|
| 香港SVF | 2025Q4期末在用账户86.401m；当季2,280.110m笔、HK$272.404bn；消费HK$81.854bn（POS 47.526bn、线上34.328bn）；P2P HK$16.501bn；提款HK$60.568bn；增值HK$113.481bn；期末float/deposit HK$21.563bn | 消费占总额约30.05%；增值与提款合计约63.89% | 官方季度统计；在用账户不是去重自然人；提款与增值不是消费。2025起分类有调整，跨期要按附注。[48] [49] |
| 香港FPS实时贷记转账rtctp | 2024年337,970,921笔，HK$4.170tn；2025年394,714,203笔，HK$5.332tn | 2025同比笔数约+16.79%、金额约+27.86% | 按HKMA月度官方API字段rtctp逐月相加的计算，不是将含其他交易类别的total字段称为纯实时贷记；动态历史接口可修订。[54] |
| 香港FPS最新月度观察 | 2026-10：38,191,951笔、HK$525.545bn；2025-10：34,898,781笔、HK$462.521bn | 2026-10同比笔数约+9.44%、金额约+13.63% | 单月官方序列，不等于全年增长。金额原字段单位为HK$ thousand。[54] |
| 新加坡FAST | 2024全年500m笔、S$661.748bn；2025全年642m笔、S$797.746bn | 2025同比笔数约+28.40%、金额约+20.55% | MAS半年度统计PDF所列系统年度值；不是PayNow单独值。[52] |
| 新加坡PayNow消费者类别 | 2024 S$132bn；2025 S$154bn | 同比约+16.67% | MAS/ABS Gen2 Phase 1报告；年度价值跨FAST、IBG和参与机构内部转账，按收款端分类，包含消费者X2C；与FAST统计重叠。[53] |
| 新加坡PayNow企业/商户类别 | 2024 S$109bn；2025 S$147bn | 同比约+34.86% | 同上，按收款端分类为企业X2B；不是独立于FAST的总额。[53] |
| 新加坡PayNow关联跨境付款价值 | 2024 S$286m；2025 S$371m | 同比约+29.72% | 报告所列PayNow关联跨境P2P流入/流出值；不能称商户跨境收款。[53] |
| 新加坡PayNow登记指标 | 截至2025-12约11m代理登记、约350,000家已登记企业实体 | 不作自然人/活跃用户推算 | 登记数不等于去重活跃付款人或活跃商户。[53] |

本轮未保留香港FPS 2026-10总登记数：已审计的[54]来源组合支持rtctp交易笔数/金额及字段定义，但未包含该登记数的原始数据端点。

这些传统支付数据用于说明竞争轨道已具备一定规模，以及稳定币比较应放在具体走廊和流程中。它们不等于可被稳定币替代的份额，也不能直接作稳定币TAM。香港SVF、FPS与新加坡FAST、PayNow的统计对象有交叉或分类差异，严禁把表中交易额相加。

## 参考资料

原有60组编号保留便于追踪，含重复来源与组合引用，不代表60份独立证据。

[1] 香港特别行政区政府，《Stablecoins Ordinance to commence operation on August 1, 2025》，2025-06-06；香港立法会《Stablecoins Ordinance — No. 17 of 2025》官方PDF原件；香港电子法例Cap.656现行文本页面（Last updated 10.9.2026）及E.R. 2 of 2026官方编辑修订记录。E.R.2依据Cap.614第12、15条；截至2026-11-30已生效编辑修订未改变第8或第13条，Part 4于2026-12-10才生效。整章PDF直链返回客户端配置HTML，不是PDF；官方现行文本以网页提取Markdown快照归档。[1] https://www.info.gov.hk/gia/general/202506/06/P2025060600275.htm ；https://www.legco.gov.hk/yr2025/english/ord/2025ord017-e.pdf ；https://www.elegislation.gov.hk/hk/cap656!en.pdf ；https://www.elegislation.gov.hk/hk/2026/er2 ；https://www.elegislation.gov.hk/hk/cap656!en/s5?xpid=ID_1438402731869_002&_lang=en ；https://www.elegislation.gov.hk/hk/cap656!en/s8?xpid=ID_1438402731869_002&_lang=en ；https://www.elegislation.gov.hk/hk/cap656!en/s9?xpid=ID_1438402731869_002&_lang=en ；https://www.elegislation.gov.hk/hk/cap656!en/s13?xpid=ID_1438402731869_002&_lang=en

[2] HKMA，《Regulatory Regime for Stablecoin Issuers》；《Explanatory Note on Licensing of Stablecoin Issuers》；《Guideline on Supervision of Licensed Stablecoin Issuers》；《Guideline on AML/CFT for Licensed Stablecoin Issuers》；《Explanatory Note on Transitional Provisions for Pre-existing Stablecoin Issuers》官方PDF。过渡说明适用于2025-08-01前已在香港开展受规管活动的既有发行人，并列明申请时限及结束安排。https://www.hkma.gov.hk/eng/key-functions/international-financial-centre/stablecoin-issuers/ ；https://www.hkma.gov.hk/media/eng/doc/key-functions/ifc/stablecoin-issuers/Explanatory_Notes_on_Licensing_of_Stablecoin_Issuers_eng.pdf ；https://www.hkma.gov.hk/media/eng/doc/key-functions/ifc/stablecoin-issuers/Guideline_on_supervision_of_licensed_stablecoin_issuers_eng.pdf ；https://www.hkma.gov.hk/eng/key-functions/banking/anti-money-laundering-and-counter-financing-of-terrorism/aml-cft-related-information-for-licensed-stablecoin-issuers/ ；https://www.hkma.gov.hk/media/eng/doc/key-functions/banking-stability/aml-cft/Guideline_on_Anti-Money_Laundering_and_Counter-Financing_of_Terrorism_For_Licensed_Stablecoin_Issuers_eng.pdf ；https://www.hkma.gov.hk/media/eng/doc/key-functions/ifc/stablecoin-issuers/Explanatory_Notes_on_Transitional_Provisions_for_Pre-existing_Stablecoin_Issuers_eng.pdf

[3] MAS, “MAS Finalises Stablecoin Regulatory Framework”, 2023-08-15；“Response to Feedback Received on Proposed Regulatory Approach for Stablecoin-related Activities”, Annex A。https://www.mas.gov.sg/news/media-releases/2023/mas-finalises-stablecoin-regulatory-framework ；https://www.mas.gov.sg/-/media/mas-media-library/publications/consultations/pd/2023/response-to-consultation-on-stablecoins-regulation_15aug2023.pdf

[4] MAS, “MAS Consults on Legislative Amendments to Implement Stablecoin Regulatory Framework”, 2026-09-01。https://www.mas.gov.sg/news/media-releases/2026/mas-consults-on-legislative-amendments-to-implement-stablecoin-regulatory-framework

[5] MAS, P015-2026 consultation page and Annex C draft amendments; Attorney-General’s Chambers, Singapore Statutes Online, Payment Services Act 2019 (version in force from 2025-03-09)。https://www.mas.gov.sg/publications/consultations/2026/consultation-on-proposed-amendments-to-the-payment-services-act-for-stablecoin-regulation ；https://www.mas.gov.sg/-/media/mas-media-library/publications/consultations/pd/2026/sept-2026_consultation-paper-on-proposed-amendments-to-ps-act-for-stablecoins-regulation/annex-c_consolidated-ps-act-amendment_vfinal.pdf ；https://sso.agc.gov.sg/Act/PSA2019

[6] HSBC Hong Kong, “HSBC RedCoin transparency and FAQs”, 页面动态披露，本次访问2026-11-30，页面自身最新数据日期记录为2026-11-28，并称周度报告为unaudited；归档的原始 HTML 未包含 11-28 渲染数值。https://www.hsbc.com.hk/stablecoins/

[7] StraitsX SGD Issuance Pte. Ltd./KK YAP & ASSOCIATES, “XSGD SCS Reserve Account Report (30 September 2026)”, 报告日2026-09-30、鉴证签署日2026-10-21。https://cdn.prod.website-files.com/6119d1f2b05f8e65b1739721/6ad973a1e88fb48cf516f04d_XSGD%20SCS%20Reserve%20Account%20Report%20(30%20September%202026).pdf

[8] StraitsX, “XSGD September 2026 Attestation Reports Now Available”, 2026-10-31。https://www.straitsx.com/blog-post/xsgd-september-2026-attestation-reports-now-available

[9] HSBC Hong Kong, “HSBC RedCoin in circulation and reserves composition”, 2026-11-25周报PDF，报告编制日2026-11-27。该PDF自身未明确写出“未经审计”，也未附独立鉴证意见；HSBC透明度页的审计状态标签另引[6]。https://www.hsbc.com.hk/content/dam/hsbc/hk/docs/mobile/stablecoin/weekly-statement-20261125.pdf

[10] Anchorpoint, “Transparency”, 动态页，2026-11-30无缓存检查，本轮观察页面数据日期 2026-11-18；此前记录的 11-25 动态精确值未复现。https://anchorpoint.hk/transparency/

[11] Anchorpoint, “Weekly statement – Reserve assets breakdown”, 截至2026-11-25，发行人静态周报；本轮复核第 1 页图表及注 2，非独立鉴证。https://anchorpoint.hk/uploads/2026/11/Weekly-statement-Reserve-assets-breakdown_v1_20261125.pdf

[12] HSBC, “HSBC RedCoin launches today”, 2026-10-23。https://www.about.hsbc.com.hk/news-and-media/hsbc-redcoin-launches-today

[13] HSBC Hong Kong, “HSBC RedCoin expands into wealth with tokenised fund access”, 2026-11-19。https://www.about.hsbc.com.hk/news-and-media/hsbc-redcoin-expands-into-wealth-with-tokenised-fund-access

[14] Reuters, “OKX Singapore launches stablecoin payments at local GrabPay merchants”, 2025-09-30；Reuters原站本次归档返回401，可读的Yahoo Tech页面署名Reuters并再发布同一通讯稿，属同稿呈现而非独立佐证。https://www.reuters.com/sustainability/boards-policy-regulation/okx-singapore-launches-stablecoin-payments-local-grabpay-merchants-2025-09-30/ ；https://tech.yahoo.com/business/articles/okx-singapore-launches-stablecoin-payments-040146824.html

[15] StraitsX, “StraitsX powers OKX Pay launch with Grab”; OKX, “OKX Pay Now Live in Singapore: Scan to Pay with Stablecoins at GrabPay Merchants-Partners”, 2025-09-30。https://www.straitsx.com/blog-post/straitsx-okx-pay-launch-to-deliver-singapores-first-stablecoin-scan-to-pay-service ；https://www.okx.com/en-us/learn/okx-pay-singapore

[16] StraitsX, “StraitsX and OCBC Pilot Cross-Border Stablecoin Payments into Business Bank Accounts”, 2026-11-23。https://www.straitsx.com/blog-post/straitsx-and-ocbc-pilot-cross-border-stablecoin-payments-into-business-bank-accounts

[17] Tech in Asia, “OCBC, stablecoin firm StraitsX pilot cross-border payments”, 2026-11-23；The Industry Spread, “StraitsX and OCBC pilot stablecoin credits into bank accounts”, 2026-11-24。后者本轮归档响应含报道文本及“Page not found”回退标记，自动内容校验未通过；正文的有限媒体转述主要依赖Tech in Asia。https://www.techinasia.com/news/ocbc-stablecoin-firm-straitsx-pilot-crossborder-payments ；https://theindustryspread.com/straitsx-ocbc-pilot-stablecoin-credits-bank-accounts/

[18] HSBC, RedCoin透明度/FAQ页；同[6]。保留旧编号以便追踪，不作为第二份独立来源。

[19] HKMA, “Granting of stablecoin issuer licences”, 2026-04-10；“Register of Licensees under the Stablecoins Ordinance”。https://www.hkma.gov.hk/eng/news-and-media/press-releases/2026/04/20260410-4/ ；https://www.hkma.gov.hk/eng/regulatory-resources/registers/register-of-licensed-stablecoin-issuers/

[20] MAS, “MAS Finalises Stablecoin Regulatory Framework”, 2023-08-15；最终咨询回应PDF，同[3]。这是回指，不增加一项独立证据。

[21] MAS Financial Institutions Directory, STRAITSX SGD ISSUANCE PTE. LTD.；MAS, “Types of Payment Services”。https://eservices.mas.gov.sg/fid/institution/detail/420461-STRAITSX-SGD-ISSUANCE-PTE-LTD ；https://www.mas.gov.sg/regulation/payments/licensing-for-payment-service-providers/types-of-payment-services

[22] StraitsX, “Risk Warnings, Notices & Disclosures”, 页面注明2026-07-18生效；“Tokens”法律条款。https://www.straitsx.com/legal/risk-warnings-regulatory-notices-disclosures ；https://www.straitsx.com/legal/token

[23] MAS, “Shaping the Financial Ecosystem of the Future”, 演讲，2023-11-16。https://www.mas.gov.sg/news/speeches/2023/shaping-the-financial-ecosystem-of-the-future

[24] Anchorpoint, “FAQs”；“HKDAP Whitepaper”（页面标注最后修改2026-10-21）；“Media and Press”。https://anchorpoint.hk/faqs/ ；https://anchorpoint.hk/hkdap-whitepaper/ ；https://anchorpoint.hk/media-press/

[25] StraitsX, XSGD动态产品页，访问快照2026-11-30。https://www.straitsx.com/xsgd

[26] HSBC, “HSBC RedCoin surpasses 100,000 users”, 2026-11-26。https://www.about.hsbc.com.hk/news-and-media/hsbc-redcoin-surpasses-100-000-users

[27] HSBC, “Guide to tokenised funds”；PayMe by HSBC帮助/FAQ入口（此入口只显示目录，未取得具体回答，不用于支持基金认购细节）。https://www.hsbc.com.hk/investments/products/mutual-funds/guide-to-tokenised-funds/ ；https://payme.hsbc.com.hk/en/help

[28] Finloop、QFPay HK、Anchorpoint, “First Hong Kong Payment Use Case for HKDAP”, 2026-10-16。https://anchorpoint.hk/uploads/2026/10/Finloop-Collaborates-with-Anchorpoint-and-QFPay-to-Conduct-the-First-Hong-Kong-Payment-Use-Case-for-HKDAP.pdf

[29] Anchorpoint, “Completes Demonstration of its Open Wallet Verification Framework for HKDAP Wallets”, 2026-11-03。https://anchorpoint.hk/uploads/2026/11/Anchorpoint-Completes-Demonstration-of-its-Open-Wallet-Verification-Framework-for-HKDAP-Wallets.pdf

[30] Anchorpoint, “Commences Institutional Rollout of HKDAP via Beta Access”, 2026-08-12；Standard Chartered, HKDAP获准分销商公告，2026-08-24。https://anchorpoint.hk/uploads/2026/08/Anchorpoint-commences-institutional-rollout-of-HKDAP-via-Beta-Access-1.pdf ；https://www.sc.com/en/press-release/standard-chartered-becomes-first-bank-distributor-of-hkdap-to-unlock-real-economy-benefits-of-hkd-stablecoins/

[31] The Industry Spread, “StraitsX and OCBC pilot stablecoin credits into bank accounts”, 2026-11-24；同[17]。保留旧编号以便追踪，不作为独立新增来源。

[32] StraitsX, “How StraitsX powers instant payments between Alipay+ and GrabPay merchants”, 案例页，访问2026-11-30。https://www.straitsx.com/case-study/alipay-grab

[33] DIA Data, “StraitsX Singapore Dollar (XSGD)”, 动态链上数据页，访问2026-11-30。https://www.diadata.org/map/global-stablecoins/stablecoin/xsgd/

[34] BlockBeats via Moomoo, “Data Insight: 2025 Q2 Southeast Asia Local Stablecoin Landscape”, 2025-09-16。https://www.moomoo.com/news/post/58567383/data-insight-2025-q2-southeast-asia-local-stablecoin-landscape

[35] HKMA, “HKMA advances Project Ensemble pilot phase to 24/7 settlement in tokenised Central Bank Money”, 2026-11-02；参与者名单附件。https://www.hkma.gov.hk/eng/news-and-media/press-releases/2026/11/20261102-5/ ；https://www.hkma.gov.hk/media/eng/doc/key-information/press-release/2026/20261102e5a1.pdf

[36] MAS, “MAS Launches BLOOM Initiative to Extend Settlement Capabilities”, 2025-10-16；BLOOM项目页。https://www.mas.gov.sg/news/media-releases/2025/mas-launches-bloom-initiative-to-extend-settlement-capabilities ；https://www.mas.gov.sg/schemes-and-initiatives/BLOOM

[37] MAS, “Project Guardian”, 项目页，页面标注2026-11-19。https://www.mas.gov.sg/schemes-and-initiatives/project-guardian

[38] MAS, “MAS Announces Successful Issuance of Tokenised MAS Bills on the Singapore Dollar Test Network Using Wholesale CBDC”, 2026-11-19（发行日2026-11-06）。https://www.mas.gov.sg/news/media-releases/2026/mas-announces-successful-issuance-of-tokenised-mas-bills-on-the-singapore-dollar-test-network

[39] HKMA, “Linked Exchange Rate System”。https://www.hkma.gov.hk/eng/key-functions/money/linked-exchange-rate-system/

[40] HKMA, “How Does the LERS Work?”, 页面修订2025-10-22。https://www.hkma.gov.hk/eng/key-functions/money/linked-exchange-rate-system/how-does-the-lers-work/

[41] MAS, “Singapore’s Monetary Policy Framework FAQ, Section 2”, 页面修订2024-04-25。https://www.mas.gov.sg/monetary-policy/Singapores-Monetary-Policy-Framework/faqs/section-2

[42] HKMA, “Faster Payment System”, 页面修订2025-08-06。https://www.hkma.gov.hk/eng/smart-consumers/faster-payment-system/

[43] HKMA, “Payment Connect”, 页面修订2026-09-08、机构表截至2026-09-02。https://www.hkma.gov.hk/eng/smart-consumers/payment-connect/

[44] MAS, “PayNow”；ABS, “PayNow”。https://www.mas.gov.sg/development/e-payments/paynow ；https://www.abs.org.sg/consumer-banking/pay-now

[45] ABS, “FAST”。https://www.abs.org.sg/e-payments/fast

[46] MAS与ABS, “PayNow Generation 2 Implementation Roadmap”, 2026-11-18。https://www.mas.gov.sg/news/media-releases/2026/mas-and-abs-set-out-paynow-generation-2-implementation-roadmap

[47] BIS, Annual Economic Report 2026, Chapter III, “Anchoring trust in money: innovation beyond stablecoins”, 2026-06-23。https://www.bis.org/publications/aer-2026/anchoring-trust-money （PDF：https://www.bis.org/publications/anchoring-trust-money.pdf）

[48] HKMA, “Statistics of Stored Value Facilities (SVF) Schemes Issued by SVF Licensees”, 2026-03-20，报告期2025Q4。https://www.hkma.gov.hk/eng/news-and-media/press-releases/2026/03/20260320-3/

[49] HKMA, “Annex: Statistics of SVF Schemes Issued by SVF Licensees for Fourth Quarter 2025”。https://www.hkma.gov.hk/media/eng/doc/key-information/press-release/2026/20260320e3a1.pdf

[50] HKMA Research Memorandum 02/2026, “Assessing the Impact of Stablecoins on Exchange Rate Volatility: Evidence from Emerging Market Economies”, 2026-02-24。https://www.hkma.gov.hk/media/eng/publication-and-research/research/research-memorandums/2026/RM02.pdf

[51] CPMI/BIS, “The roles of central banks and central bank money in the evolving payment system”, 2026-10；支付系统流动性、预筹资与日内流动性机制。https://www.bis.org/publications/roles-central-banks-and-central-bank-money-evolving-payment-system.pdf

[52] MAS, “H2 2025 Retail Payment Statistics for Selected Payment Systems and Industries in Singapore”, H2 2025，含2024–2025 FAST年度值。https://www.mas.gov.sg/-/media/mas-media-library/statistics/payment-statistics/semi-annual-retail-payment-statistics/retail-payment-statistics-h2-2025.pdf

[53] MAS/ABS, “PayNow Generation 2: Defining the Next Wave of Innovation for Singapore’s Instant Payments System, Phase 1 Report”, 2026-06。https://www.mas.gov.sg/-/media/PNG2-Phase-1-Collaterals_PDDC/PayNow-Gen2-Phase-1-Report_25-June-2026.pdf

[54] HKMA, Monthly Statistical Bulletin, Tables T031202–T031204及公开API字段说明/数据接口；目录最近更新2026-11-04，数据序列动态更新，本文最新月为2026-10。https://www.hkma.gov.hk/eng/data-publications-and-research/data-and-statistics/monthly-statistical-bulletin/table/ ；https://apidocs.hkma.gov.hk/documentation/market-data-and-statistics/monthly-statistical-bulletin/banking/ch-statistics-turnover-fps-hkd-payment-vol ；https://apidocs.hkma.gov.hk/documentation/market-data-and-statistics/monthly-statistical-bulletin/banking/ch-statistics-turnover-fps-hkd-payment-val ；https://api.hkma.gov.hk/public/market-data-and-statistics/monthly-statistical-bulletin/banking/ch-statistics-turnover-fps-hkd-payment-vol?offset=0&pagesize=1000 ；https://api.hkma.gov.hk/public/market-data-and-statistics/monthly-statistical-bulletin/banking/ch-statistics-turnover-fps-hkd-payment-val?offset=0&pagesize=1000

[55] Anchorpoint, “HKDAP in circulation and reserves composition — Weekly statement”, data as of 2026-11-18，发行人周报。https://anchorpoint.hk/uploads/2026/11/Weekly-statement-Reserve-assets-breakdown_v1_20261118.pdf

[56] StraitsX SGD Issuance Pte. Ltd./KK YAP & ASSOCIATES, “XSGD SCS Reserve Account Report (31 Dec 2025)”, report date 2025-12-31；发行人归档中的报告。https://cdn.prod.website-files.com/6119d1f2b05f8e65b1739721/697c70d9b518a76f62a15101_XSGD%20SCS%20Reserve%20Account%20Report%20(31%20Dec%202025).pdf

[57] DefiLlama, “Stablecoins by Market Cap”, dynamic dashboard, snapshot used here 2026-11-24. https://defillama.com/stablecoins

[58] DefiLlama, XSGD historical chart API (stablecoin ID 289), dynamic daily series; retrieved 2026-11-30. https://stablecoins.llama.fi/stablecoincharts/all?stablecoin=289

[59] Morgan Lewis, “Monetary Authority of Singapore Finalises Stablecoin Regulatory Framework”, 2023-08-22；用于交叉核对政策参数，不替代MAS原文。https://www.morganlewis.com/pubs/2023/08/monetary-authority-of-singapore-finalises-stablecoin-regulatory-framework

[60] AvaCloud, “How StraitsX made cross-border digital wallet payments feel as seamless as local ones”, StraitsX infrastructure case study；合作方/供应商自述，未独立核验。https://www.avacloud.io/en/case-studies/straitsx
