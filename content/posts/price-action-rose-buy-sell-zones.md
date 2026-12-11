---
title: "价格行为学 - Rose 的 Buy Zone 与 Sell Zone：精确画法与实盘交易规则"
date: 2026-12-11T18:15:00+08:00
lastmod: 2026-12-11T18:38:00+08:00
tags: ["价格行为学", "交易策略", "PriceActionRose", "Buy Zone", "Sell Zone"]
draft: false
toc: true
---

## 引言

在听 Rose 的盘后复盘（例如 [2026-12-08 标普 500 复盘视频](https://www.youtube.com/watch?v=c1wMjbFIPGw)），或者看她在 Discord 里的实盘标注时，**Buy Zone（买区 / Demand Zone）** 和 **Sell Zone（卖区 / Supply Zone）** 是出现频率最高的两个词。

它们不是靠感觉随便画的支撑阻力框，而是一套**非常机械、没有例外的 K 线画法**。这篇文章结合 Rose 在 YouTube 视频与 Discord 里的原话及原图，把 **怎么画、为什么有效、怎么进出场、何时失效反转** 四件事一次讲透。

<!--more-->

---

## 一、精确画法：≥3 根连续同色 K 线前的最后一根反向 K 线

Rose 在 Discord 里写过一段最标准的定义，群里很多人直接把这句话置顶当桌面备忘：

> *"SUPPLY ZONE: must have minimum three consecutive bear bars. the last bull bar before the three consecutive bear bar sell off is the supply zone range."*
> *"DEMAND ZONE: must have minimum three consecutive bull bars. the last bear bar before the three consecutive bull bar buying is the demand zone range."*

翻译成两条可以照抄的机械规则：

- **Buy Zone（买区 / Demand Zone）**：先找到**至少连续 3 根阳线**的上涨爆发，把上涨前**最后一根阴线**的高低点范围框出来，就是 Buy Zone。
- **Sell Zone（卖区 / Supply Zone）**：先找到**至少连续 3 根阴线**的下跌爆发，把下跌前**最后一根阳线**的高低点范围框出来，就是 Sell Zone。

### 1. 怎么判断区域强弱？

并不是所有 3 连阳/3 连阴画出来的区域质量都一样。下面这张是 Discord 群友整理并经 Rose 亲自审核认可的 **供需强度分级图**：

![Rose 审核认可的供需区强度分级：Strongest=2（强实体跳空无重叠）、Strong=1（连续同色微重叠）、Weak=0（夹杂反向K线）](https://imgant.forecho.com/2026/12/11/103704.097-d2738206-b8d43a84.png)

- **最强（Strongest = 2）**：3 根连续大实体同色 K 线，**几乎无重叠且存在实体跳空（Gap）**——画出来的 Buy/Sell Zone 质量最高。
- **较强（Strong = 1）**：连续同色推进，方向一致、略有重叠。
- **弱（Weak = 0）**：中间夹杂反向 K 线、重叠严重，**不算有效强供需区**。

### 2. 铁律无例外：不足 3 根绝不算数

在 2026-12-08 视频 03:25–04:12 中，Rose 反复强调了一句话：**"Rules are rules, everybody. There's no exception."（规则就是规则，没有例外。）**

下面这张视频截图就是她专门举的**反面教材**：虽然 **Bar 14–15** 向下跳空砸盘力度很大，但紧接着 Bar 16 就收出阳线，数下来只有 **2 根连续阴线**（不足 3 根），因此前面那根小阳十字星 **Bar 13** 框出来的红色带**不能算有效 Sell Zone**。结果后面多头反弹到 Bar 31 根本没遇到像样的卖压，直接往上突破。

![Rose 2026-12-08 视频反例：Bar 13（小阳十字星）后只有 Bar 14、15 两根阴线（不足 3 根），不能算有效 Sell Zone](https://imgant.forecho.com/2026/12/11/103721.345-66436886-bc97d98e.png)

---

## 二、底层逻辑：为什么框的是「最后一根反向 K 线」？

很多人第一次听会疑惑：既然是 3 连阳启动的买盘，为什么不框第一根大阳线，偏要框前面的**最后一根阴线**？

Rose 在 Discord 里用「案发现场（Crime Scene）」把背后的订单流心理讲得非常透彻：

> *"Right before buying begins to show selling ended and market has changed sentiment, there was still selling. So that last bear bar before demand manifested in the market traders were still shorting. SUDDENLY those sellers got stuck and couldn't exit. Next time when market returns to crime scene, they want to breakeven where they got stuck, not where buying was happening."*
> *"Last bear bar where bears got trapped is where your demand zone is. You need a tight area to put your sad little orders to get in. You don't have 500k to scatter around like a bank does."*

核心原因就两点：

1. **被套盘的保本点就在这里**：就在 3 连阳拉起前的那一刻，空头还在那根阴线上继续追空，随后瞬间被套、来不及止损。等价格下次跌回这个“案发现场”，他们最急着平仓保本的位置正是**自己被套的那根阴线**（空头平仓＝买入），叠加新多头顺势接货，形成强支撑。
2. **给散户一个紧凑的入场带**：散户没有大机构动辄几十万美金到处撒网分批建仓的本钱，框出这一根关键反向 K 线，能把进场区和止损距离压得足够紧。

---

## 三、实盘怎么交易？四步标准流程

把画好的 Buy/Sell Zone 落地到实盘，Rose 在 2026-12-08 视频里演示了一套非常清晰的四步节奏：

### 第 1 步：盘前提前画好（Mark Before Open）

Rose 特别强调，**必须在开盘前就把关键的 Buy/Sell Zone 标出来**，不要等盘中价格剧烈波动了才手忙脚乱去找。大周期（如 1 小时图）上标好的区域，连 **News Bar 和 FOMC 重磅消息 K 线** 往往都会精准尊重。

![Rose 盘前 1 小时 ES 图：提前标出下方两个蓝色 Buy Zone](https://imgant.forecho.com/2026/12/11/102513.979-9e9a9450-1343c3eb.png)

### 第 2 步：等 3 段回调 + 二次入场（Second Entry）

价格第一次跌进 Buy Zone，**不要闭着眼直接抄底**。来看 2026-12-08 视频 01:50–03:01 的标准案例：

![Rose 2026-12-08 5 分钟图：前一日 Bar 66 形成绿色 Buy Zone，次日 3 段下跌回踩后在 Bar 26 出现二次入场买点，止损放绿区下方](https://imgant.forecho.com/2026/12/11/103713.311-4e81b207-ba9d3077.png)

1. **画区**：前一日 **Bar 67–69** 走出连续 3 根阳线，它们前面最后一根阴线 **Bar 66** 就是图中的**绿色 Buy Zone**。
2. **数回调**：次日空头走完 **3 段下跌（3 legs down）** 精准落入绿色 Buy Zone。
3. **等二次入场**：Bar 20 给出第一个强阳信号（首次入场），但 Rose 提醒这类信号后通常 **5–8 根 K 线内还会再回踩一次**；随后价格二次测试绿色区域，打出阳包阴 **Bar 26（Second Entry Long）**——没进场的在 26 进场，20 进场的可以在 26 加仓。

### 第 3 步：止损放在区域外侧几个点

如图中蓝色光标所示，止损直接放在绿色 Buy Zone **下方几个点**（*"Couple of points underneath this green zone"*）。结构清晰、风险边界明确。

### 第 4 步：止盈目标看均线与下一个反向区

在 Buy Zone 进场做多后，分批止盈目标依次看：
- **第一目标**：**20 EMA**（均线回归）；
- **第二目标**：上方下一个有效的 **Sell Zone**，或者前期下跌的 **跳空缺口中点（Gap Midpoint）**。

---

## 四、失效、角色互换与 Context 红线

### 1. Fresh Zone → Broken Zone → 角色互换

Rose 在 Discord（2026-07-03）发过一张堪称教科书的实盘图，把一个区域的完整生命周期画得明明白白：

![Rose Discord 实盘图：上方 Fresh Supply Zone 未测试，下方 Bar 39 构成的 Supply Zone 先在 Bar 62-65 压制有效，被 Bar 77 突破后转化为 Fresh Support](https://imgant.forecho.com/2026/12/11/103700.038-22004847-b7b46521.png)

- **Fresh Supply Zone（未测试新区）**：上方 Bar 27–29 三连阴前的阳线 Bar 26 形成红色卖区，尚未被价格回测，首次触达时卖压最强。
- **首次有效防守**：下方 Bar 40–43 四连阴前的阳线 Bar 39 同样构成红色卖区，价格反弹到 Bar 62–65 时被精准压回 Bar 67。
- **突破失效与角色互换（Broken → Support）**：当 **Bar 77** 用饱满大阳线实体向上击穿该区域后，旧卖区正式变为 `BROKEN SUPPLY ZONE`，并立刻反手转化为蓝色的 `FRESH SUPPORT`（新支撑买区）。
- **跌破即看下一区**：同理，如果 Buy Zone 被**阴线实体有效跌破**，就放弃做多，顺势做空看向**下一个更低的 Buy Zone**（*"Only if the zone is broken with bear bars, then we could sell into the next zone"*）。

### 2. 最后一条红线：大背景（Context）永远高于静态区域

哪怕你画出了一个完全符合“3 连阴前最后一根阳线”的 Sell Zone，如果价格冲进来时动能极强，也**绝不逆势挂限价单挡车**。

看下面这张 Rose 在 2026-11-09 盘中发出的警示图：开盘 B1–B3 连续三根强阳线直接冲进 `7500–7510.25` 的 Sell Zone，Rose 直接在群里写下：**"I have no limit sell orders inside the sell zone."（我在卖区里没有挂任何限价空单）**——等市场先给出停顿或空头信号 K 线，证明卖压真的来了再动手。

![Rose 2026-11-09 实盘图：B1-B3 连续强阳冲进 Sell Zone，大背景偏多时不盲挂限价空单](https://imgant.forecho.com/2026/12/11/102622.708-c2aaed83-235249df.png)

---

## 五、容易混淆的 3 个概念速查

如果你也在看这个系列的其他文章，下面一张表能帮你把 Rose 体系里几个听起来很像的“区域”彻底分开，避免实战串台：

| 概念 | 怎么画 / 怎么定 | 核心交易场景 | 延伸阅读 |
| :--- | :--- | :--- | :--- |
| **Buy / Sell Zone（本文）** | ≥3 根连续同色 K 线前的**最后一根反向 K 线** | 盘前标出大位置，等回踩走完 3 段回调后做 **Second Entry** | 本文 |
| **供给需求腿（Supply/Demand Legs）** | ≥3 根无重叠、带实体跳空的强单边突破**波段本身** | 顺着刚走出的第 1 段强腿，立刻抓它的浅回调延续（Leg 2） | [供给需求腿交易策略]({{< relref "price-action-rose-supply-demand-legs.md" >}}) |
| **震荡区间 / Mother Bar 三等分（1/3 Levels）** | 把区间或孕线高低点标为 `0 ~ 1`，下 `0.33` 买、上 `0.66` 卖 | 震荡日限价单高抛低吸（Rose 口语偶尔也称 `LMT buy/sell zone` 或 `upper 3rd`） | [Mother Bar 完整执行框架]({{< relref "mb-setup-scalping.md" >}}) |
