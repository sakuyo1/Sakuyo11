<div align="center">

# 📈 A-Share Pulse

**把 GitHub 提交图变成 A 股市场心电图。**

每天五次联动全球收盘、A 股盘中与新闻风险；零依赖、可审计、可直接 Fork。

<a href="https://github.com/ychenfen/a-share-daily/actions/workflows/daily.yml"><img alt="A-share market pulse" src="https://github.com/ychenfen/a-share-daily/actions/workflows/daily.yml/badge.svg"></a>
<a href="https://ychenfen.github.io/a-share-daily/"><img alt="Live dashboard" src="https://img.shields.io/badge/live-dashboard-ff5148"></a>
<img alt="Python 3.11+" src="https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white">
<img alt="Zero dependencies" src="https://img.shields.io/badge/dependencies-zero-2ea44f">
<a href="LICENSE"><img alt="MIT License" src="https://img.shields.io/badge/license-MIT-blue.svg"></a>

[English](README.en.md) · 简体中文

</div>

<a href="https://ychenfen.github.io/a-share-daily/"><img alt="A-Share Pulse 市场天气台" src="assets/social-preview.png"></a>

> [!NOTE]
> **⚪ 休市 / 未开盘** · 目标日未开市或尚未产生行情，最近交易日 2026-12-31 · 最后检查 `2027-01-01 10:44`（北京时间）

[🌐 在线大屏](https://ychenfen.github.io/a-share-daily/) · [一键生成自己的版本](https://github.com/ychenfen/a-share-daily/generate) · [最新 JSON](data/latest.json) · [运行状态](data/status.json) · [完整历史](data/) · [数据字典](docs/DATA_SCHEMA.md) · [自动任务](https://github.com/ychenfen/a-share-daily/actions) · [讨论区](https://github.com/ychenfen/a-share-daily/discussions) · [路线图](ROADMAP.md) · [参与贡献](CONTRIBUTING.md)

## 为什么值得收藏

| 能力 | 你得到什么 |
| --- | --- |
| 🫀 五段市场脉搏 | 外围收盘 + A 股开盘、午间、收盘、夜间校验，不只是日终一个点 |
| 🧠 情绪温度计 | 涨跌家数、涨停/跌停、炸板率、最高连板和行业强弱 |
| 🟩 GitHub 风格日历 | 用红绿贡献格复刻近一年市场节奏，适合截图分享 |
| 🖥️ 在线研究大屏 | GitHub Pages 自动部署，手机和桌面都能直接查看 |
| 🌍 跨资产先行带 | A50、离岸人民币与美元指数低权重计分，黄金和原油保留为背景 |
| 🧭 事件传导链 | 新闻先去重分类，再映射宏观变量、A 股风格和可证伪条件 |
| 🗞️ 每日传播卡片 | 自动生成 1200×630 矢量简报，可下载、引用和转发 |
| 🧾 Git 原生数据湖 | 每次变化都有 diff，可追溯、可回滚，CSV/JSON 直接用于研究 |
| 🪶 零第三方依赖 | 只用 Python 标准库和 GitHub Actions，Fork 后无需服务器 |
| 🛡️ 质量门禁 | 每次推送前跑回归测试、schema 和重复日期检查 |

## 今日市场简报

<a href="https://ychenfen.github.io/a-share-daily/#share"><img alt="A-Share Pulse 每日市场简报" src="charts/daily_brief.svg"></a>

[打开可交互大屏](https://ychenfen.github.io/a-share-daily/) · [下载 SVG](charts/daily_brief.svg)

## 全球市场与策略雷达

![全球市场与跨市场风险温度](charts/global_dashboard.svg)

> **风险温度 +16 · 谨慎偏多**（置信度：中）
> 风险偏好略占优，但信号并未形成全面共振。

| 市场 | 地区 | 收盘 | 涨跌幅 |
| --- | --- | ---: | ---: |
| 标普 500 | 美国 | 7265.61 | -0.90% |
| 纳斯达克 | 美国 | 24493.17 | -0.96% |
| 道琼斯 | 美国 | 49520.78 | -0.88% |
| 恒生指数 | 中国香港 | 22773.48 | +0.22% |
| 欧洲股票 ETF | 欧洲（美股代理） | 83.82 | -0.52% |
| 日经 225 | 日本 | 65018.95 | +1.38% |

### 跨资产先行带

> A50 与美元/人民币组合仅作低权重评分；黄金和原油只提供风险背景，不直接加减分。

| 资产 | 角色 | 最新值 | 涨跌幅 | 状态 |
| --- | --- | ---: | ---: | --- |
| 富时中国 A50 期货 | 低权重计分 | 12,824.20 | -0.39% | 最新 |
| 美元兑离岸人民币 | 低权重计分 | 6.6683 | -0.01% | 最新 |
| 美元指数 | 低权重计分 | 107.45 | -0.02% | 最新 |
| COMEX 黄金 | 背景观察 | 3,590.27 | +1.60% | 最新 |
| WTI 原油 | 背景观察 | 80.74 | +5.74% | 最新 |

> ⚠️ 数据降级：全球指数、VIX、美债10Y、新闻本轮未完全刷新，已尽量保留最近有效值。

### 风险温度拆解

| 信号 | 当前值 | 分数贡献 | 解释 |
| --- | --- | ---: | --- |
| A股动量 | 上证 +0.76% | +6.1 | 反映本地市场价格强弱 |
| 市场宽度 | 涨 4810 / 跌 725 | +14.8 | 上涨家数占优时提高风险偏好 |
| 短线情绪 | 涨停 77 / 跌停 16 / 炸板率 18.9% | +7.8 | 涨停扩散加分，炸板率过高扣分 |
| 外围股市 | 6 个市场均值 -0.28% | -1.9 | 衡量隔夜风险偏好共振 |
| A50 先行 | 富时 A50 -0.39% | -2.4 | 离岸期货只作低权重先行确认，避免重复计算 A 股现货动量 |
| 美元与人民币 | USD/CNH 6.6683 (-0.01%) / DXY 107.45 (-0.02%) | +0.2 | 美元走弱与人民币走强通常缓解外部流动性压力 |
| 波动压力 | VIX 15.44 | +0.0 | VIX 越高，全球避险需求通常越强 |
| 利率压力 | 美债 10Y 4.94% | -5.0 | 长端利率偏高时压制高估值资产 |
| 新闻语气 | 正向词 1 / 风险词 3 | -4.0 | 标题关键词只做低权重提示，不代替事实核验 |

### 事件传导链

> 去重标题只作为待验证线索；分类数量不是已确认事件，传导链也不直接参与评分。

| 事件线索 | 宏观传导 | A 股映射 | 观察指标 | 失效条件 |
| --- | --- | --- | --- | --- |
| 央行与利率（4 条） | 政策利率预期 → 美债收益率与美元 → 全球流动性 | 高估值成长、券商、地产与人民币敏感资产 | 美债10Y 4.94%（最近有效值） / 美元指数 107.45 / -0.02%（最新） / USD/CNH 6.6683 / -0.01%（最新） | 失效条件：若美债利率、美元与人民币没有同向确认，标题冲击可能只是短期噪音。 |
| 美元与人民币（3 条） | 美元与人民币 → 跨境流动性及进口成本 → 外资风险偏好 | 外资敏感权重、航空造纸、出口链与离岸中国资产 | 美元指数 107.45 / -0.02%（最新） / USD/CNH 6.6683 / -0.01%（最新） / 富时A50 12,824.20 / -0.39%（最新） | 失效条件：若 DXY 与 USD/CNH 背离，不能把单一汇率波动解释成统一资金方向。 |
| 科技与产业（2 条） | 科技盈利与估值 → 全球成长风格 → 风险偏好扩散 | 半导体、算力、通信与其他高估值成长方向 | 纳斯达克 24,493.17 / -0.96%（最新） / 富时A50 12,824.20 / -0.39%（最新） / 美债10Y 4.94%（最近有效值） | 失效条件：若纳指走弱、A50 不确认或长端利率继续上行，主题热度不等于趋势。 |
| 商品与成本（2 条） | 商品价格 → 输入成本与通胀预期 → 企业利润分配 | 能源、化工、有色、航空运输与中下游成本敏感行业 | 原油 80.74 / +5.74%（最新） / 黄金 3,590.27 / +1.60%（最新） / 美债10Y 4.94%（最近有效值） | 失效条件：若现货代理价格未确认标题方向，暂不推断产业链利润迁移。 |
| 地缘与贸易（1 条） | 地缘风险 → 油金与波动率 → 通胀预期和风险偏好 | 黄金、能源、军工、航运与出口链风险敞口 | VIX 15.44（最近有效值） / 黄金 3,590.27 / +1.60%（最新） / 原油 80.74 / +5.74%（最新） | 失效条件：若 VIX、黄金和原油没有共振，事件尚未形成可交易的跨资产冲击。 |

### 研究观察

- 保留进攻观察清单，同时以市场宽度和外围指数是否续强作为确认条件。

### 新闻雷达

- [黄金回升至3560美元附近，美联储纪要偏鹰与年末流动性切换角力](https://news.google.com/rss/articles/CBMiXEFVX3lxTE0xelMxSHVOSk1wa3Zac1M3UkRhdXp4eWRRTVJhYktEZnRWUVEyUVNHVzV1QUhZdHltX3Z2cmFmcXBCb09MaTdPWHBZc3FfOWwwNUgzcmhuX19MVVIt?oc=5) · Moomoo
- [从5600美元到3500美元 黄金的2026换了“剧本”](https://news.google.com/rss/articles/CBMiakFVX3lxTFBRQlNtWDctWmJyVlN1SzJkMFBfeU9FMXFScXJWQjczLXZZNnlTaEphQ3JINGpsZmFNYVJ4YTVpc2NkT1c5TjFxTWdCQm9CVG91NmZwby1KYkhKbnloSVM2SmowazN0ZkdJcHc?oc=5) · 温州新闻网
- [2026美股风云：利率、AI与传奇谢幕](https://news.google.com/rss/articles/CBMia0FVX3lxTFB5cHhLRHFTSFhHdXRRY0tNUVVrX0wtUnpKVzVNbEhVX2VlZlVwMHhQZkQtSHVHbjVZLUNKM2xiSDR3SFNXZ2M1emtHV0tVcnN6YlZmTG1pYTBicEd4UXM3RDF3Nk5VaTd6Vl9j?oc=5) · TradingView
- [2027年市场展望：国会换届、地缘风险与全球资产定价的关键变量](https://news.google.com/rss/articles/CBMiuwFBVV95cUxPOWVHd1NpYVN6VDZsMUJvSi10UmRxb0VHQmFBSllqRUFXcVdlM1BNOWxxR3d6b3F5aUJJWWF3WENEaV80N2RnNnBIUHhRNTR5bHFmemVnUGNmTEE5QU11N2FiR3RfeF9EcWJOVjRVU0l6MFQ1QmY2QkMyVTNaUG1GRHFTZDQ2dlBmYVF3OElkUjBHRGx2NmNpSkxzTDVoMXQyWnZ1Sk1yNFRyTmZ6RW9IOXBSdS04UlhZR3lZ?oc=5) · 富途牛牛
- [波场TRON行业周报：圣诞行情暂缓市场跌势，量子威胁下降BTC冲击5万美元大关](https://news.google.com/rss/articles/CBMif0FVX3lxTE9zSWtmY2VrS2ZzSGdpa25xWnQtNUE3WjVBQm1Bd3RPMmNlenZDdXZ2WWZ0UTFvQjdveDFqb3RXeXRSQW1fYl82c2FlLUYxQkx5RXpHejNlcTJha2NGaTBXQlprMVJJY0EtUmpValFlb2t4QWNMOXNjQ1h4THRiRmc?oc=5) · PANews
- [美联储会议纪要确认2027年加息路径，美股连续第三天下跌](https://news.google.com/rss/articles/CBMipwFBVV95cUxPQ1ZpM2RlUGJoczZ6ZlFQZ2w0X2lEak1Pc3hNeU81WFh4WndhUnhJb1J4UDQzMUlRekFEU0xNNFNPY09CNTNnWU55VHVsWl9yRElSa193dkxMc0FDblBLaDdBdmxJTndURkVNSGF0YmhSRnE3TjdLM2w2VFhQZWlub0dXRVhLenJaZTlIdXFmQnB0MjJzdTBjMC1IUFlWWjZMV09MdUF2RQ?oc=5) · CEO Economy

方法：透明规则评分：A股动量、市场宽度、短线情绪、外围股市、A50先行、美元与人民币、VIX、美债10Y和新闻标题低权重语气；黄金与原油只作背景，事件传导链不直接计分。

> 这是可审计的通用市场研究提示，不是个性化仓位或买卖建议。

## 信号成绩单

![风险信号前向验证](charts/signal_scorecard.svg)

> 1 日方向命中率 **57.7%**，当前有效样本 **440** 条。

方法：开盘/午间信号验证当日收盘，收盘/夜间信号验证下一交易日；同时持续结算 3 日和 5 日复合收益。

> 样本不足时不输出稳定性结论，历史表现也不代表未来收益。

## 走势

![近一年 A 股涨跌日历](charts/market_calendar.svg)

![上证指数](charts/sh000001.svg)

![创业板指](charts/sz399006.svg)

## 最近 10 个交易日

| 日期 | 上证 | 深成 | 创业板 | 沪深300 | 科创50 | 成交额(亿) | 涨/跌/平 | 涨停 | 跌停 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2026-12-31 | 3610.97<br>+0.76% | 10497.77<br>+1.68% | 2227.20<br>+1.45% | 3985.80<br>+0.89% | 1238.45<br>+1.69% | 13094 | 4810/725/122 | 77 | 16 |
| 2026-12-30 | 3583.57<br>+0.59% | 10324.18<br>+0.06% | 2195.34<br>-0.19% | 3950.52<br>+0.98% | 1217.91<br>+0.11% | 12502 | 1395/4169/90 | 41 | 47 |
| 2026-12-29 | 3562.50<br>+0.25% | 10317.81<br>+0.42% | 2199.48<br>+0.23% | 3912.01<br>+0.31% | 1216.62<br>+0.38% | 11646 | 3505/1985/163 | 60 | 15 |
| 2026-12-25 | 3557.74<br>-0.72% | 10310.05<br>-1.60% | 2189.33<br>-2.18% | 3902.84<br>-0.68% | 1234.62<br>-2.25% | 12265 | 747/4846/61 | 24 | 66 |
| 2026-12-24 | 3583.72<br>+0.14% | 10478.06<br>+0.39% | 2238.04<br>+0.48% | 3929.50<br>+0.00% | 1263.06<br>+1.35% | 11983 | 2972/2416/262 | 62 | 14 |
| 2026-12-23 | 3578.63<br>-0.68% | 10437.29<br>-1.73% | 2227.33<br>-2.52% | 3929.45<br>-0.68% | 1246.21<br>-2.67% | 13110 | 735/4859/58 | 32 | 24 |
| 2026-12-22 | 3603.06<br>-0.58% | 10621.37<br>-1.95% | 2284.84<br>-3.40% | 3956.55<br>-0.78% | 1280.35<br>-3.73% | 14340 | 1093/4458/101 | 32 | 22 |
| 2026-12-18 | 3619.74<br>+0.10% | 10722.55<br>-0.84% | 2338.39<br>-1.19% | 3990.70<br>-0.05% | 1343.90<br>+0.28% | 13466 | -/-/- | - | 12 |
| 2026-12-17 | 3616.04<br>-0.17% | 10813.23<br>+0.07% | 2366.47<br>+0.31% | 3992.54<br>-0.07% | 1340.12<br>-0.27% | 13514 | 2760/2643/251 | 48 | 8 |
| 2026-12-16 | 3627.38<br>-0.00% | 10820.58<br>+0.45% | 2359.77<br>+1.31% | 4000.31<br>+0.22% | 1343.25<br>-0.04% | 11551 | 1612/3865/176 | 27 | 19 |

完整历史在 [data/](data/) 目录，共 709 个交易日。

## 市场情绪

最新交易日 2026-12-31：

- 涨停 **77** 家，跌停 **16** 家
- 炸板 18 家，炸板率 **18.9%**（越高说明封板越不牢）
- 最高 **12** 连板，2 板及以上共 20 家

| 日期 | 涨停 | 跌停 | 炸板 | 炸板率 | 最高连板 | 连板家数 |
| --- | --- | --- | --- | --- | --- | --- |
| 2026-12-31 | 77 | 16 | 18 | 18.9% | 12 | 20 |
| 2026-12-30 | 41 | 47 | 18 | 30.5% | 8 | 13 |
| 2026-12-29 | 60 | 15 | 15 | 20.0% | 10 | 14 |
| 2026-12-25 | 24 | 66 | 15 | 38.5% | 8 | 8 |
| 2026-12-24 | 62 | 14 | 23 | 27.1% | 12 | 18 |
| 2026-12-23 | 32 | 24 | 18 | 36.0% | 12 | 13 |
| 2026-12-22 | 32 | 22 | 28 | 46.7% | 10 | 14 |
| 2026-12-17 | 48 | 8 | 27 | 36.0% | 14 | 11 |
| 2026-12-16 | 27 | 19 | 23 | 46.0% | 6 | 8 |

## 行业板块

2026-12-31 领涨与领跌各五个：

| | 行业 | 涨跌幅 | 主力净流入(亿) | 领涨股 |
| --- | --- | --- | --- | --- |
| 领涨 | 横向通用软件 | +11.54% | 39.08 | 海量数据 |
|  | 软件开发 | +7.67% | 57.45 | 京北方 |
|  | 铜 | +6.82% | 32.40 | 金诚信 |
|  | 视频媒体 | +6.17% | 2.00 | 芒果超媒 |
|  | 计算机 | +6.10% | 134.84 | 中新赛克 |
| 领跌 | 火电设备 | -2.33% | 0.10 | 西子洁能 |
|  | 长材 | -2.28% | -0.32 | 三钢闽光 |
|  | 国有大型银行Ⅲ | -1.81% | -8.88 | 邮储银行 |
|  | 教育运营及其他 | -1.75% | -0.07 | ST豆神 |
|  | 水产饲料 | -1.49% | -0.15 | 天马科技 |

## 自动更新节奏

| 北京时间 | 记录内容 | 正式日线 |
| --- | --- | --- |
| 06:15 | 外围收盘：美股、日股、港股、VIX、美债与新闻 | 否 |
| 10:05 | 开盘脉搏：指数、成交额、涨跌家数 | 否 |
| 11:35 | 午间脉搏：上午收束状态 | 否 |
| 15:10 | 收盘快照：完整行情、情绪和行业排行 | 是 |
| 20:20 | 夜间校验：复核收盘数据与数据源健康 | 是 |

GitHub Actions 可能有数分钟调度延迟。休市日不会伪造行情，只刷新状态和审计日志。

## 数据与复用

```text
data/YYYY.csv          # 日线与收盘情绪，适合回测
data/pulses/YYYY-MM.csv # 日内四段观察，适合研究盘中演化
data/sectors.csv        # 行业领涨/领跌 Top 5
data/global.json         # 全球指数、A50、汇率、美元、黄金、原油、VIX 与美债
data/analysis.json       # 可解释风险温度、新闻与研究观察
data/scorecard.json      # 真实运行信号的前向验证成绩单
data/signals/YYYY.csv    # 每次风险信号的可审计原始记录
data/latest.json        # 程序最方便消费的聚合入口
data/status.json        # 最近任务与数据源健康状态
```

本地运行不需要安装依赖：

```bash
python3 scripts/snapshot.py
python3 scripts/global_context.py
python3 scripts/scorecard.py
python3 scripts/share_card.py
python3 scripts/chart.py
python3 -m unittest discover -s tests -v
python3 scripts/validate.py
```

想拥有自己的市场心电图，直接用模板生成仓库并开启 Actions 即可。更多字段说明见 [数据字典](docs/DATA_SCHEMA.md)。

## 数据来源与边界

指数行情来自腾讯行情公开接口；市场宽度、涨跌停池和行业排行来自东方财富公开接口。接口异常时保留上一份有效数据，并在 `status.json` 明确标记，不把空响应冒充成功。

全球指数来自腾讯公开行情，A50、离岸人民币、美元指数、黄金与原油来自新浪财经公开行情，宏观压力来自 FRED；新闻区只保留Google News RSS 的标题、来源和链接，不抓取或改写正文。

指数历史由 [scripts/backfill.py](scripts/backfill.py) 一次性回填。涨跌家数、涨停跌停、连板梯队这些是盘后快照，没有历史接口可回填，只能逐日累积，所以回填日期的这几列是空的。

> 本项目仅用于数据记录与技术研究，不构成投资建议。公开接口可能调整，请以交易所和数据服务商正式口径为准。

---

如果它帮你省下了整理行情的时间，欢迎点一个 ⭐。想一起完善信号、数据源或可视化，可以先到 [讨论区](https://github.com/ychenfen/a-share-daily/discussions) 交流，或从 [贡献指南](CONTRIBUTING.md) 开始。
