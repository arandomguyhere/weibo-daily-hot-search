# Weibo Signal Tracker

Narrative signal monitoring system that tracks Weibo trending search data with velocity analysis and lifecycle detection.

## Live Demo

**[https://arandomguyhere.github.io/weibo-daily-hot-search](https://arandomguyhere.github.io/weibo-daily-hot-search)**

Browse historical trending data with status badges, velocity indicators, and category filters.

## Features

- **Signal tracking**: Scrapes Weibo trending every 5 minutes, tracks up to 100 topics per day
- **Lifecycle detection**: Each topic tagged as `NEW`, `RISING`, `HOT`, `FALLING`, or `GONE`
- **Velocity analysis**: Percentage change between scrapes shows acceleration/deceleration
- **Suppression detection**: Topics that disappear from the feed are marked as `GONE`
- **English translations**: Auto-translated via Google Translate for non-Chinese readers
- **Dark mode + filters**: Filter by status category, search by Chinese or English text
- **Engagement metrics**: Top topics enriched with likes, comments, and reposts from related posts

## Today's Hot Searches

<!-- BEGIN -->

1. [鲜牛肉43元一斤卤好只卖39块9](https://s.weibo.com/weibo?q=%23%E9%B2%9C%E7%89%9B%E8%82%8943%E5%85%83%E4%B8%80%E6%96%A4%E5%8D%A4%E5%A5%BD%E5%8F%AA%E5%8D%9639%E5%9D%979%23) `822.8K 🔥` `NEW`
1. [孙凡清时隔两年复出哭戏的表现力](https://s.weibo.com/weibo?q=%23%E5%AD%99%E5%87%A1%E6%B8%85%E6%97%B6%E9%9A%94%E4%B8%A4%E5%B9%B4%E5%A4%8D%E5%87%BA%E5%93%AD%E6%88%8F%E7%9A%84%E8%A1%A8%E7%8E%B0%E5%8A%9B%23) `257.3K 🔥` `NEW`
1. [凯锐思全球品牌代言人华晨宇](https://s.weibo.com/weibo?q=%23%E5%87%AF%E9%94%90%E6%80%9D%E5%85%A8%E7%90%83%E5%93%81%E7%89%8C%E4%BB%A3%E8%A8%80%E4%BA%BA%E5%8D%8E%E6%99%A8%E5%AE%87%23) `256.2K 🔥` `NEW`
1. [杨瀚森助攻莫兰特](https://s.weibo.com/weibo?q=%23%E6%9D%A8%E7%80%9A%E6%A3%AE%E5%8A%A9%E6%94%BB%E8%8E%AB%E5%85%B0%E7%89%B9%23) `214.4K 🔥` `NEW`
1. [乌克兰征兵中心现多名白发新兵](https://s.weibo.com/weibo?q=%23%E4%B9%8C%E5%85%8B%E5%85%B0%E5%BE%81%E5%85%B5%E4%B8%AD%E5%BF%83%E7%8E%B0%E5%A4%9A%E5%90%8D%E7%99%BD%E5%8F%91%E6%96%B0%E5%85%B5%23) `214.0K 🔥` `NEW`
1. [多纳鲁马连场超巨失误](https://s.weibo.com/weibo?q=%23%E5%A4%9A%E7%BA%B3%E9%B2%81%E9%A9%AC%E8%BF%9E%E5%9C%BA%E8%B6%85%E5%B7%A8%E5%A4%B1%E8%AF%AF%23) `211.9K 🔥` `NEW`
1. [紫色大丽花辛丽花怀孕](https://s.weibo.com/weibo?q=%23%E7%B4%AB%E8%89%B2%E5%A4%A7%E4%B8%BD%E8%8A%B1%E8%BE%9B%E4%B8%BD%E8%8A%B1%E6%80%80%E5%AD%95%23) `210.9K 🔥` `NEW`
1. [现在就出发 资源位](https://s.weibo.com/weibo?q=%23%E7%8E%B0%E5%9C%A8%E5%B0%B1%E5%87%BA%E5%8F%91%20%E8%B5%84%E6%BA%90%E4%BD%8D%23) `208.8K 🔥` `NEW`
1. [徐艺洋剪完头发直接变黄子韬了](https://s.weibo.com/weibo?q=%23%E5%BE%90%E8%89%BA%E6%B4%8B%E5%89%AA%E5%AE%8C%E5%A4%B4%E5%8F%91%E7%9B%B4%E6%8E%A5%E5%8F%98%E9%BB%84%E5%AD%90%E9%9F%AC%E4%BA%86%23) `207.3K 🔥` `NEW`
1. [曝厉娜抽烟](https://s.weibo.com/weibo?q=%23%E6%9B%9D%E5%8E%89%E5%A8%9C%E6%8A%BD%E7%83%9F%23) `206.7K 🔥` `NEW`
1. [女子称被上海出租车司机辱骂抢手机](https://s.weibo.com/weibo?q=%23%E5%A5%B3%E5%AD%90%E7%A7%B0%E8%A2%AB%E4%B8%8A%E6%B5%B7%E5%87%BA%E7%A7%9F%E8%BD%A6%E5%8F%B8%E6%9C%BA%E8%BE%B1%E9%AA%82%E6%8A%A2%E6%89%8B%E6%9C%BA%23) `204.6K 🔥` `NEW`
1. [许飞深情人设争议](https://s.weibo.com/weibo?q=%23%E8%AE%B8%E9%A3%9E%E6%B7%B1%E6%83%85%E4%BA%BA%E8%AE%BE%E4%BA%89%E8%AE%AE%23) `203.5K 🔥` `NEW`
1. [博主质疑林更新虞书欣澄清时机](https://s.weibo.com/weibo?q=%23%E5%8D%9A%E4%B8%BB%E8%B4%A8%E7%96%91%E6%9E%97%E6%9B%B4%E6%96%B0%E8%99%9E%E4%B9%A6%E6%AC%A3%E6%BE%84%E6%B8%85%E6%97%B6%E6%9C%BA%23) `202.1K 🔥` `NEW`
1. [李雪琴为减肥曾每天只吃一餐](https://s.weibo.com/weibo?q=%23%E6%9D%8E%E9%9B%AA%E7%90%B4%E4%B8%BA%E5%87%8F%E8%82%A5%E6%9B%BE%E6%AF%8F%E5%A4%A9%E5%8F%AA%E5%90%83%E4%B8%80%E9%A4%90%23) `196.0K 🔥` `NEW`
1. [月薪5000一年存4万生活变廉价](https://s.weibo.com/weibo?q=%23%E6%9C%88%E8%96%AA5000%E4%B8%80%E5%B9%B4%E5%AD%984%E4%B8%87%E7%94%9F%E6%B4%BB%E5%8F%98%E5%BB%89%E4%BB%B7%23) `195.7K 🔥` `NEW`
1. [原来我一直在无效送礼](https://s.weibo.com/weibo?q=%23%E5%8E%9F%E6%9D%A5%E6%88%91%E4%B8%80%E7%9B%B4%E5%9C%A8%E6%97%A0%E6%95%88%E9%80%81%E7%A4%BC%23) `195.4K 🔥` `NEW`
1. [美国文化衰败速度太快](https://s.weibo.com/weibo?q=%23%E7%BE%8E%E5%9B%BD%E6%96%87%E5%8C%96%E8%A1%B0%E8%B4%A5%E9%80%9F%E5%BA%A6%E5%A4%AA%E5%BF%AB%23) `194.1K 🔥` `NEW`
1. [NBA回应杨瀚森出战3分20秒贡献1助攻](https://s.weibo.com/weibo?q=%23NBA%E5%9B%9E%E5%BA%94%E6%9D%A8%E7%80%9A%E6%A3%AE%E5%87%BA%E6%88%983%E5%88%8620%E7%A7%92%E8%B4%A1%E7%8C%AE1%E5%8A%A9%E6%94%BB%23) `152.0K 🔥` `NEW`
1. [平价羽绒服火爆一天能卖出超30万](https://s.weibo.com/weibo?q=%23%E5%B9%B3%E4%BB%B7%E7%BE%BD%E7%BB%92%E6%9C%8D%E7%81%AB%E7%88%86%E4%B8%80%E5%A4%A9%E8%83%BD%E5%8D%96%E5%87%BA%E8%B6%8530%E4%B8%87%23) `145.6K 🔥` `NEW`
1. [伊朗被炸孩子只剩2块10厘米碎片](https://s.weibo.com/weibo?q=%23%E4%BC%8A%E6%9C%97%E8%A2%AB%E7%82%B8%E5%AD%A9%E5%AD%90%E5%8F%AA%E5%89%A92%E5%9D%9710%E5%8E%98%E7%B1%B3%E7%A2%8E%E7%89%87%23) `143.2K 🔥` `NEW`
1. [瑞幸香港门店设计被嘲不懂本地文化](https://s.weibo.com/weibo?q=%23%E7%91%9E%E5%B9%B8%E9%A6%99%E6%B8%AF%E9%97%A8%E5%BA%97%E8%AE%BE%E8%AE%A1%E8%A2%AB%E5%98%B2%E4%B8%8D%E6%87%82%E6%9C%AC%E5%9C%B0%E6%96%87%E5%8C%96%23) `142.2K 🔥` `NEW`
1. [凌晨到男友门外语音被拒听到女生笑](https://s.weibo.com/weibo?q=%23%E5%87%8C%E6%99%A8%E5%88%B0%E7%94%B7%E5%8F%8B%E9%97%A8%E5%A4%96%E8%AF%AD%E9%9F%B3%E8%A2%AB%E6%8B%92%E5%90%AC%E5%88%B0%E5%A5%B3%E7%94%9F%E7%AC%91%23) `137.3K 🔥` `NEW`
1. [金正恩看女儿金主爱滑雪笑容满面](https://s.weibo.com/weibo?q=%23%E9%87%91%E6%AD%A3%E6%81%A9%E7%9C%8B%E5%A5%B3%E5%84%BF%E9%87%91%E4%B8%BB%E7%88%B1%E6%BB%91%E9%9B%AA%E7%AC%91%E5%AE%B9%E6%BB%A1%E9%9D%A2%23) `136.2K 🔥` `NEW`
1. [年度报告](https://s.weibo.com/weibo?q=%23%E5%B9%B4%E5%BA%A6%E6%8A%A5%E5%91%8A%23) `131.7K 🔥` `NEW`
1. [许飞真的没有骗马天宇](https://s.weibo.com/weibo?q=%23%E8%AE%B8%E9%A3%9E%E7%9C%9F%E7%9A%84%E6%B2%A1%E6%9C%89%E9%AA%97%E9%A9%AC%E5%A4%A9%E5%AE%87%23) `124.9K 🔥` `NEW`
1. [大陆交换生称台湾邮局员工翻白眼](https://s.weibo.com/weibo?q=%23%E5%A4%A7%E9%99%86%E4%BA%A4%E6%8D%A2%E7%94%9F%E7%A7%B0%E5%8F%B0%E6%B9%BE%E9%82%AE%E5%B1%80%E5%91%98%E5%B7%A5%E7%BF%BB%E7%99%BD%E7%9C%BC%23) `122.4K 🔥` `NEW`
1. [飞雪](https://s.weibo.com/weibo?q=%23%E9%A3%9E%E9%9B%AA%23) `121.2K 🔥` `NEW`
1. [无痕ob纯稚](https://s.weibo.com/weibo?q=%23%E6%97%A0%E7%97%95ob%E7%BA%AF%E7%A8%9A%23) `109.5K 🔥` `NEW`
1. [欧美人不穿秋裤因为吃肉多吗](https://s.weibo.com/weibo?q=%23%E6%AC%A7%E7%BE%8E%E4%BA%BA%E4%B8%8D%E7%A9%BF%E7%A7%8B%E8%A3%A4%E5%9B%A0%E4%B8%BA%E5%90%83%E8%82%89%E5%A4%9A%E5%90%97%23) `107.6K 🔥` `NEW`
1. [感染幽门螺杆菌后患胃癌比例约1%](https://s.weibo.com/weibo?q=%23%E6%84%9F%E6%9F%93%E5%B9%BD%E9%97%A8%E8%9E%BA%E6%9D%86%E8%8F%8C%E5%90%8E%E6%82%A3%E8%83%83%E7%99%8C%E6%AF%94%E4%BE%8B%E7%BA%A61%25%23) `98.3K 🔥` `NEW`
1. [曼城主帅回应多纳鲁马连场超巨失误](https://s.weibo.com/weibo?q=%23%E6%9B%BC%E5%9F%8E%E4%B8%BB%E5%B8%85%E5%9B%9E%E5%BA%94%E5%A4%9A%E7%BA%B3%E9%B2%81%E9%A9%AC%E8%BF%9E%E5%9C%BA%E8%B6%85%E5%B7%A8%E5%A4%B1%E8%AF%AF%23) `92.2K 🔥` `NEW`
1. [龚俊经纪人曾包场虞书欣云初令](https://s.weibo.com/weibo?q=%23%E9%BE%9A%E4%BF%8A%E7%BB%8F%E7%BA%AA%E4%BA%BA%E6%9B%BE%E5%8C%85%E5%9C%BA%E8%99%9E%E4%B9%A6%E6%AC%A3%E4%BA%91%E5%88%9D%E4%BB%A4%23) `91.5K 🔥` `NEW`
1. [华晨宇1岁至36岁荧幕变化](https://s.weibo.com/weibo?q=%23%E5%8D%8E%E6%99%A8%E5%AE%871%E5%B2%81%E8%87%B336%E5%B2%81%E8%8D%A7%E5%B9%95%E5%8F%98%E5%8C%96%23) `90.1K 🔥` `NEW`
1. [魏哲鸣大女主戏被称男主引粉丝不满](https://s.weibo.com/weibo?q=%23%E9%AD%8F%E5%93%B2%E9%B8%A3%E5%A4%A7%E5%A5%B3%E4%B8%BB%E6%88%8F%E8%A2%AB%E7%A7%B0%E7%94%B7%E4%B8%BB%E5%BC%95%E7%B2%89%E4%B8%9D%E4%B8%8D%E6%BB%A1%23) `88.4K 🔥` `NEW`
1. [850吨书切脊扫描后销毁](https://s.weibo.com/weibo?q=%23850%E5%90%A8%E4%B9%A6%E5%88%87%E8%84%8A%E6%89%AB%E6%8F%8F%E5%90%8E%E9%94%80%E6%AF%81%23) `87.0K 🔥` `NEW`
1. [幽门螺杆菌致癌量排名第一](https://s.weibo.com/weibo?q=%23%E5%B9%BD%E9%97%A8%E8%9E%BA%E6%9D%86%E8%8F%8C%E8%87%B4%E7%99%8C%E9%87%8F%E6%8E%92%E5%90%8D%E7%AC%AC%E4%B8%80%23) `1.1M 🔥` `+170%`
1. [多项硬核举措托稳经济](https://s.weibo.com/weibo?q=%23%E5%A4%9A%E9%A1%B9%E7%A1%AC%E6%A0%B8%E4%B8%BE%E6%8E%AA%E6%89%98%E7%A8%B3%E7%BB%8F%E6%B5%8E%23) `634.9K 🔥` `+167%`
1. [多家银企直联账户遭AI攻击](https://s.weibo.com/weibo?q=%23%E5%A4%9A%E5%AE%B6%E9%93%B6%E4%BC%81%E7%9B%B4%E8%81%94%E8%B4%A6%E6%88%B7%E9%81%ADAI%E6%94%BB%E5%87%BB%23) `256.6K 🔥` `+505%`
1. [一个综艺咋闹成这样了](https://s.weibo.com/weibo?q=%23%E4%B8%80%E4%B8%AA%E7%BB%BC%E8%89%BA%E5%92%8B%E9%97%B9%E6%88%90%E8%BF%99%E6%A0%B7%E4%BA%86%23) `199.5K 🔥` `+362%`
1. [青稚调侃以后不缺果盘吃了](https://s.weibo.com/weibo?q=%23%E9%9D%92%E7%A8%9A%E8%B0%83%E4%BE%83%E4%BB%A5%E5%90%8E%E4%B8%8D%E7%BC%BA%E6%9E%9C%E7%9B%98%E5%90%83%E4%BA%86%23) `197.9K 🔥` `+370%`
1. [迈腾雅阁凯美瑞跌破13万](https://s.weibo.com/weibo?q=%23%E8%BF%88%E8%85%BE%E9%9B%85%E9%98%81%E5%87%AF%E7%BE%8E%E7%91%9E%E8%B7%8C%E7%A0%B413%E4%B8%87%23) `196.9K 🔥` `+520%`
1. [华晨宇肋骨摔断了](https://s.weibo.com/weibo?q=%23%E5%8D%8E%E6%99%A8%E5%AE%87%E8%82%8B%E9%AA%A8%E6%91%94%E6%96%AD%E4%BA%86%23) `191.3K 🔥` `+48%`
1. [曝iPhone20Pro四曲面屏](https://s.weibo.com/weibo?q=%23%E6%9B%9DiPhone20Pro%E5%9B%9B%E6%9B%B2%E9%9D%A2%E5%B1%8F%23) `188.2K 🔥` `+335%`
1. [王楚然热巴后第二个综艺大爆流量花](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E6%A5%9A%E7%84%B6%E7%83%AD%E5%B7%B4%E5%90%8E%E7%AC%AC%E4%BA%8C%E4%B8%AA%E7%BB%BC%E8%89%BA%E5%A4%A7%E7%88%86%E6%B5%81%E9%87%8F%E8%8A%B1%23) `181.7K 🔥` `+383%`
1. [迪士尼在逃公主道歉](https://s.weibo.com/weibo?q=%23%E8%BF%AA%E5%A3%AB%E5%B0%BC%E5%9C%A8%E9%80%83%E5%85%AC%E4%B8%BB%E9%81%93%E6%AD%89%23) `156.9K 🔥` `+176%`
1. [虹桥机场千余叫车仅35名司机](https://s.weibo.com/weibo?q=%23%E8%99%B9%E6%A1%A5%E6%9C%BA%E5%9C%BA%E5%8D%83%E4%BD%99%E5%8F%AB%E8%BD%A6%E4%BB%8535%E5%90%8D%E5%8F%B8%E6%9C%BA%23) `129.1K 🔥` `+202%`
1. [央视曝光网红零食配料表造假](https://s.weibo.com/weibo?q=%23%E5%A4%AE%E8%A7%86%E6%9B%9D%E5%85%89%E7%BD%91%E7%BA%A2%E9%9B%B6%E9%A3%9F%E9%85%8D%E6%96%99%E8%A1%A8%E9%80%A0%E5%81%87%23) `125.8K 🔥` `+218%`
1. [总在凌晨2到4点醒可能是身体在求救](https://s.weibo.com/weibo?q=%23%E6%80%BB%E5%9C%A8%E5%87%8C%E6%99%A82%E5%88%B04%E7%82%B9%E9%86%92%E5%8F%AF%E8%83%BD%E6%98%AF%E8%BA%AB%E4%BD%93%E5%9C%A8%E6%B1%82%E6%95%91%23) `110.3K 🔥` `+193%`
1. [厉娜 唱功](https://s.weibo.com/weibo?q=%23%E5%8E%89%E5%A8%9C%20%E5%94%B1%E5%8A%9F%23) `101.6K 🔥` `+98%`
1. [喝下一瓶可乐身体会发生什么变化](https://s.weibo.com/weibo?q=%23%E5%96%9D%E4%B8%8B%E4%B8%80%E7%93%B6%E5%8F%AF%E4%B9%90%E8%BA%AB%E4%BD%93%E4%BC%9A%E5%8F%91%E7%94%9F%E4%BB%80%E4%B9%88%E5%8F%98%E5%8C%96%23) `91.4K 🔥` `+188%`
1. [我国近一半人感染幽门螺杆菌](https://s.weibo.com/weibo?q=%23%E6%88%91%E5%9B%BD%E8%BF%91%E4%B8%80%E5%8D%8A%E4%BA%BA%E6%84%9F%E6%9F%93%E5%B9%BD%E9%97%A8%E8%9E%BA%E6%9D%86%E8%8F%8C%23) `283.6K 🔥`

Updated at 2026-12-27 09:51:08

<!-- END -->

## Data Reference

### Directory Structure

```
├── raw/                    # Raw JSON data
│   └── YYYY-MM-DD.json     # Daily hot search data
├── index.html              # GitHub Pages frontend
├── mod.ts                  # Scraping script (Deno)
├── bridge.py               # Data bridge to WeiboInsight/MongoDB
└── WeiboInsight/           # Submodule: Playwright-based deep analysis
```

### Data Format

Daily JSON format (`raw/YYYY-MM-DD.json`):

```json
[
  {
    "url": "/weibo?q=%23Topic%23",
    "text": "Topic",
    "textEn": "Topic in English",
    "count": 1234567,
    "firstSeen": "2026-02-07T08:15:00.000Z",
    "peakCount": 1500000,
    "prevCount": 900000,
    "status": "rising",
    "velocity": 37,
    "engagement": { "posts": 15, "likes": 45200, "comments": 3100, "reposts": 8900 }
  }
]
```

| Field | Description |
|-------|-------------|
| `url` | Weibo search link path |
| `text` | Trending topic text (Chinese) |
| `textEn` | English translation (optional) |
| `count` | Heat value from Weibo API |
| `firstSeen` | ISO timestamp when topic first appeared today |
| `peakCount` | Highest count recorded for this topic today |
| `prevCount` | Count from previous scrape cycle |
| `status` | Lifecycle stage: `new`, `rising`, `hot`, `falling`, `gone` |
| `velocity` | Percentage change from previous scrape |
| `engagement` | Post engagement metrics (top 10 topics): posts, likes, comments, reposts |

## Tech Stack

- **Runtime**: [Deno](https://deno.land/)
- **Automation**: GitHub Actions (cron)
- **Frontend**: Vanilla HTML/CSS/JavaScript
- **Hosting**: GitHub Pages

## Local Development

```bash
# Install Deno
curl -fsSL https://deno.land/install.sh | sh

# Run the scraper
deno run --allow-net --allow-read --allow-write --import-map=import_map.json mod.ts
```

## WeiboInsight Integration

This project includes [WeiboInsight](https://github.com/arandomguyhere/WeiboInsight) as a submodule for deep NLP analysis of trending topics.

**What each project does:**
- **weibo-daily-hot-search** — Lightweight Deno scraper that tracks trending topics every 5 min via JSON APIs, with lifecycle/velocity analysis
- **WeiboInsight** — Python/Playwright-based scraper with Scrapy pipelines, MongoDB storage, Jieba segmentation, LDA topic modeling, and K-Means clustering

**How they connect:**
1. This scraper collects trending topics + engagement data every 5 minutes
2. `bridge.py` imports the JSON data into MongoDB with text segmentation
3. WeiboInsight's `analyze_weibo_data.py` runs NLP analysis on the imported data

```bash
# Setup
git submodule update --init
cd WeiboInsight && pip install -r requirements.txt && cd ..
pip install pymongo jieba

# Import data into MongoDB
python bridge.py --all

# Run NLP analysis
cd WeiboInsight/scrapy_project
python analyze_weibo_data.py
```

## Related Projects

- [WeiboInsight](https://github.com/arandomguyhere/WeiboInsight) — Playwright-based Weibo CTI analysis
- [V2EX Daily Hot Topics](https://github.com/boojack/v2ex-daily-hot-topic)
- [jackylee1/weibo-daily-hot-search](https://github.com/jackylee1/weibo-daily-hot-search) — Original project

## License

MIT
