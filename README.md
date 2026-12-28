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

1. [山姆499元羊毛大衣被抢断货](https://s.weibo.com/weibo?q=%23%E5%B1%B1%E5%A7%86499%E5%85%83%E7%BE%8A%E6%AF%9B%E5%A4%A7%E8%A1%A3%E8%A2%AB%E6%8A%A2%E6%96%AD%E8%B4%A7%23) `159.8K 🔥` `NEW`
1. [美国打击古巴](https://s.weibo.com/weibo?q=%23%E7%BE%8E%E5%9B%BD%E6%89%93%E5%87%BB%E5%8F%A4%E5%B7%B4%23) `116.3K 🔥` `NEW`
1. [我国黑土地体检指标不断转优](https://s.weibo.com/weibo?q=%23%E6%88%91%E5%9B%BD%E9%BB%91%E5%9C%9F%E5%9C%B0%E4%BD%93%E6%A3%80%E6%8C%87%E6%A0%87%E4%B8%8D%E6%96%AD%E8%BD%AC%E4%BC%98%23) `94.3K 🔥` `NEW`
1. [高燃智界RX冰雪漂移大片](https://s.weibo.com/weibo?q=%23%E9%AB%98%E7%87%83%E6%99%BA%E7%95%8CRX%E5%86%B0%E9%9B%AA%E6%BC%82%E7%A7%BB%E5%A4%A7%E7%89%87%23) `91.4K 🔥` `NEW`
1. [美国对古巴敌对政策根源](https://s.weibo.com/weibo?q=%23%E7%BE%8E%E5%9B%BD%E5%AF%B9%E5%8F%A4%E5%B7%B4%E6%95%8C%E5%AF%B9%E6%94%BF%E7%AD%96%E6%A0%B9%E6%BA%90%23) `90.9K 🔥` `NEW`
1. [白小纯彩排慢下来等青稚](https://s.weibo.com/weibo?q=%23%E7%99%BD%E5%B0%8F%E7%BA%AF%E5%BD%A9%E6%8E%92%E6%85%A2%E4%B8%8B%E6%9D%A5%E7%AD%89%E9%9D%92%E7%A8%9A%23) `56.3K 🔥` `NEW`
1. [李飞 马东](https://s.weibo.com/weibo?q=%23%E6%9D%8E%E9%A3%9E%20%E9%A9%AC%E4%B8%9C%23) `54.4K 🔥` `NEW`
1. [黄轩新剧相亲对象是张雪迎](https://s.weibo.com/weibo?q=%23%E9%BB%84%E8%BD%A9%E6%96%B0%E5%89%A7%E7%9B%B8%E4%BA%B2%E5%AF%B9%E8%B1%A1%E6%98%AF%E5%BC%A0%E9%9B%AA%E8%BF%8E%23) `51.9K 🔥` `NEW`
1. [古巴与美国断交](https://s.weibo.com/weibo?q=%23%E5%8F%A4%E5%B7%B4%E4%B8%8E%E7%BE%8E%E5%9B%BD%E6%96%AD%E4%BA%A4%23) `46.4K 🔥` `NEW`
1. [文王美颜掉了](https://s.weibo.com/weibo?q=%23%E6%96%87%E7%8E%8B%E7%BE%8E%E9%A2%9C%E6%8E%89%E4%BA%86%23) `46.1K 🔥` `NEW`
1. [美外交人员必须立即撤离古巴](https://s.weibo.com/weibo?q=%23%E7%BE%8E%E5%A4%96%E4%BA%A4%E4%BA%BA%E5%91%98%E5%BF%85%E9%A1%BB%E7%AB%8B%E5%8D%B3%E6%92%A4%E7%A6%BB%E5%8F%A4%E5%B7%B4%23) `44.8K 🔥` `NEW`
1. [日本一女议员穿内衣拍照引争议](https://s.weibo.com/weibo?q=%23%E6%97%A5%E6%9C%AC%E4%B8%80%E5%A5%B3%E8%AE%AE%E5%91%98%E7%A9%BF%E5%86%85%E8%A1%A3%E6%8B%8D%E7%85%A7%E5%BC%95%E4%BA%89%E8%AE%AE%23) `44.5K 🔥` `NEW`
1. [围堵女教师涉事学生停课家长道歉](https://s.weibo.com/weibo?q=%23%E5%9B%B4%E5%A0%B5%E5%A5%B3%E6%95%99%E5%B8%88%E6%B6%89%E4%BA%8B%E5%AD%A6%E7%94%9F%E5%81%9C%E8%AF%BE%E5%AE%B6%E9%95%BF%E9%81%93%E6%AD%89%23) `43.4K 🔥` `NEW`
1. [杨采钰难怪生产之后就立刻复出了](https://s.weibo.com/weibo?q=%23%E6%9D%A8%E9%87%87%E9%92%B0%E9%9A%BE%E6%80%AA%E7%94%9F%E4%BA%A7%E4%B9%8B%E5%90%8E%E5%B0%B1%E7%AB%8B%E5%88%BB%E5%A4%8D%E5%87%BA%E4%BA%86%23) `43.2K 🔥` `NEW`
1. [白小纯青稚跨年彩排0互动](https://s.weibo.com/weibo?q=%23%E7%99%BD%E5%B0%8F%E7%BA%AF%E9%9D%92%E7%A8%9A%E8%B7%A8%E5%B9%B4%E5%BD%A9%E6%8E%920%E4%BA%92%E5%8A%A8%23) `40.2K 🔥` `NEW`
1. [马东 李飞你完了](https://s.weibo.com/weibo?q=%23%E9%A9%AC%E4%B8%9C%20%E6%9D%8E%E9%A3%9E%E4%BD%A0%E5%AE%8C%E4%BA%86%23) `38.8K 🔥` `NEW`
1. [古巴否认与美国进行任何谈判](https://s.weibo.com/weibo?q=%23%E5%8F%A4%E5%B7%B4%E5%90%A6%E8%AE%A4%E4%B8%8E%E7%BE%8E%E5%9B%BD%E8%BF%9B%E8%A1%8C%E4%BB%BB%E4%BD%95%E8%B0%88%E5%88%A4%23) `38.2K 🔥` `NEW`
1. [炎亚纶纠正吴尊错字](https://s.weibo.com/weibo?q=%23%E7%82%8E%E4%BA%9A%E7%BA%B6%E7%BA%A0%E6%AD%A3%E5%90%B4%E5%B0%8A%E9%94%99%E5%AD%97%23) `35.0K 🔥` `NEW`
1. [特朗普把台湾放进括号里](https://s.weibo.com/weibo?q=%23%E7%89%B9%E6%9C%97%E6%99%AE%E6%8A%8A%E5%8F%B0%E6%B9%BE%E6%94%BE%E8%BF%9B%E6%8B%AC%E5%8F%B7%E9%87%8C%23) `35.0K 🔥` `NEW`
1. [傅园慧衣柜里全是同款衣服](https://s.weibo.com/weibo?q=%23%E5%82%85%E5%9B%AD%E6%85%A7%E8%A1%A3%E6%9F%9C%E9%87%8C%E5%85%A8%E6%98%AF%E5%90%8C%E6%AC%BE%E8%A1%A3%E6%9C%8D%23) `34.8K 🔥` `NEW`
1. [足协公布U16国足新一期集训名单](https://s.weibo.com/weibo?q=%23%E8%B6%B3%E5%8D%8F%E5%85%AC%E5%B8%83U16%E5%9B%BD%E8%B6%B3%E6%96%B0%E4%B8%80%E6%9C%9F%E9%9B%86%E8%AE%AD%E5%90%8D%E5%8D%95%23) `34.7K 🔥` `NEW`
1. [韩国女子遭男友长期虐待后服药身亡](https://s.weibo.com/weibo?q=%23%E9%9F%A9%E5%9B%BD%E5%A5%B3%E5%AD%90%E9%81%AD%E7%94%B7%E5%8F%8B%E9%95%BF%E6%9C%9F%E8%99%90%E5%BE%85%E5%90%8E%E6%9C%8D%E8%8D%AF%E8%BA%AB%E4%BA%A1%23) `34.5K 🔥` `NEW`
1. [美顺与长生](https://s.weibo.com/weibo?q=%23%E7%BE%8E%E9%A1%BA%E4%B8%8E%E9%95%BF%E7%94%9F%23) `34.4K 🔥` `NEW`
1. [多地宣布结婚发钱了](https://s.weibo.com/weibo?q=%23%E5%A4%9A%E5%9C%B0%E5%AE%A3%E5%B8%83%E7%BB%93%E5%A9%9A%E5%8F%91%E9%92%B1%E4%BA%86%23) `34.2K 🔥` `NEW`
1. [古巴政府警告美国人民](https://s.weibo.com/weibo?q=%23%E5%8F%A4%E5%B7%B4%E6%94%BF%E5%BA%9C%E8%AD%A6%E5%91%8A%E7%BE%8E%E5%9B%BD%E4%BA%BA%E6%B0%91%23) `34.1K 🔥` `NEW`
1. [这个位置你都多余请大师](https://s.weibo.com/weibo?q=%23%E8%BF%99%E4%B8%AA%E4%BD%8D%E7%BD%AE%E4%BD%A0%E9%83%BD%E5%A4%9A%E4%BD%99%E8%AF%B7%E5%A4%A7%E5%B8%88%23) `33.9K 🔥` `NEW`
1. [正确睡眠姿势最关键的一点](https://s.weibo.com/weibo?q=%23%E6%AD%A3%E7%A1%AE%E7%9D%A1%E7%9C%A0%E5%A7%BF%E5%8A%BF%E6%9C%80%E5%85%B3%E9%94%AE%E7%9A%84%E4%B8%80%E7%82%B9%23) `33.8K 🔥` `NEW`
1. [迈阿密古巴裔凌晨为轰炸欢呼](https://s.weibo.com/weibo?q=%23%E8%BF%88%E9%98%BF%E5%AF%86%E5%8F%A4%E5%B7%B4%E8%A3%94%E5%87%8C%E6%99%A8%E4%B8%BA%E8%BD%B0%E7%82%B8%E6%AC%A2%E5%91%BC%23) `32.0K 🔥` `NEW`
1. [原来我一直在无效保暖](https://s.weibo.com/weibo?q=%23%E5%8E%9F%E6%9D%A5%E6%88%91%E4%B8%80%E7%9B%B4%E5%9C%A8%E6%97%A0%E6%95%88%E4%BF%9D%E6%9A%96%23) `30.3K 🔥` `NEW`
1. [复仇者联盟5](https://s.weibo.com/weibo?q=%23%E5%A4%8D%E4%BB%87%E8%80%85%E8%81%94%E7%9B%9F5%23) `29.7K 🔥` `NEW`
1. [粥饼伦自曝流量退潮后生意平淡](https://s.weibo.com/weibo?q=%23%E7%B2%A5%E9%A5%BC%E4%BC%A6%E8%87%AA%E6%9B%9D%E6%B5%81%E9%87%8F%E9%80%80%E6%BD%AE%E5%90%8E%E7%94%9F%E6%84%8F%E5%B9%B3%E6%B7%A1%23) `29.6K 🔥` `NEW`
1. [大象被电后转头把朋友往围栏推](https://s.weibo.com/weibo?q=%23%E5%A4%A7%E8%B1%A1%E8%A2%AB%E7%94%B5%E5%90%8E%E8%BD%AC%E5%A4%B4%E6%8A%8A%E6%9C%8B%E5%8F%8B%E5%BE%80%E5%9B%B4%E6%A0%8F%E6%8E%A8%23) `29.6K 🔥` `NEW`
1. [古巴领导人目前都在古巴](https://s.weibo.com/weibo?q=%23%E5%8F%A4%E5%B7%B4%E9%A2%86%E5%AF%BC%E4%BA%BA%E7%9B%AE%E5%89%8D%E9%83%BD%E5%9C%A8%E5%8F%A4%E5%B7%B4%23) `29.3K 🔥` `NEW`
1. [美国逼迫古巴作出实质性妥协](https://s.weibo.com/weibo?q=%23%E7%BE%8E%E5%9B%BD%E9%80%BC%E8%BF%AB%E5%8F%A4%E5%B7%B4%E4%BD%9C%E5%87%BA%E5%AE%9E%E8%B4%A8%E6%80%A7%E5%A6%A5%E5%8D%8F%23) `29.2K 🔥` `NEW`
1. [梅德韦杰夫就美国打击古巴发声](https://s.weibo.com/weibo?q=%23%E6%A2%85%E5%BE%B7%E9%9F%A6%E6%9D%B0%E5%A4%AB%E5%B0%B1%E7%BE%8E%E5%9B%BD%E6%89%93%E5%87%BB%E5%8F%A4%E5%B7%B4%E5%8F%91%E5%A3%B0%23) `29.0K 🔥` `NEW`
1. [赔偿20%正好够超时一小时](https://s.weibo.com/weibo?q=%23%E8%B5%94%E5%81%BF20%25%E6%AD%A3%E5%A5%BD%E5%A4%9F%E8%B6%85%E6%97%B6%E4%B8%80%E5%B0%8F%E6%97%B6%23) `28.9K 🔥` `NEW`
1. [年度报告](https://s.weibo.com/weibo?q=%23%E5%B9%B4%E5%BA%A6%E6%8A%A5%E5%91%8A%23) `28.9K 🔥` `NEW`
1. [曝后会友期2原班人马](https://s.weibo.com/weibo?q=%23%E6%9B%9D%E5%90%8E%E4%BC%9A%E5%8F%8B%E6%9C%9F2%E5%8E%9F%E7%8F%AD%E4%BA%BA%E9%A9%AC%23) `28.9K 🔥` `NEW`
1. [宋雨琦竟然和关晓彤看起来差不多高](https://s.weibo.com/weibo?q=%23%E5%AE%8B%E9%9B%A8%E7%90%A6%E7%AB%9F%E7%84%B6%E5%92%8C%E5%85%B3%E6%99%93%E5%BD%A4%E7%9C%8B%E8%B5%B7%E6%9D%A5%E5%B7%AE%E4%B8%8D%E5%A4%9A%E9%AB%98%23) `28.9K 🔥` `NEW`
1. [王一博新春系列大片](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E4%B8%80%E5%8D%9A%E6%96%B0%E6%98%A5%E7%B3%BB%E5%88%97%E5%A4%A7%E7%89%87%23) `28.9K 🔥` `NEW`
1. [打假网红铁头以曝黑料威胁索要黄金](https://s.weibo.com/weibo?q=%23%E6%89%93%E5%81%87%E7%BD%91%E7%BA%A2%E9%93%81%E5%A4%B4%E4%BB%A5%E6%9B%9D%E9%BB%91%E6%96%99%E5%A8%81%E8%83%81%E7%B4%A2%E8%A6%81%E9%BB%84%E9%87%91%23) `28.9K 🔥` `NEW`
1. [哈利波特](https://s.weibo.com/weibo?q=%23%E5%93%88%E5%88%A9%E6%B3%A2%E7%89%B9%23) `28.9K 🔥` `NEW`
1. [美顺儿子北京户口上不了](https://s.weibo.com/weibo?q=%23%E7%BE%8E%E9%A1%BA%E5%84%BF%E5%AD%90%E5%8C%97%E4%BA%AC%E6%88%B7%E5%8F%A3%E4%B8%8A%E4%B8%8D%E4%BA%86%23) `28.9K 🔥` `NEW`
1. [贾静雯妈妈曾陪她赴美寻女一年](https://s.weibo.com/weibo?q=%23%E8%B4%BE%E9%9D%99%E9%9B%AF%E5%A6%88%E5%A6%88%E6%9B%BE%E9%99%AA%E5%A5%B9%E8%B5%B4%E7%BE%8E%E5%AF%BB%E5%A5%B3%E4%B8%80%E5%B9%B4%23) `28.9K 🔥` `NEW`
1. [杜江问陈立农张艺凡是不是谈了](https://s.weibo.com/weibo?q=%23%E6%9D%9C%E6%B1%9F%E9%97%AE%E9%99%88%E7%AB%8B%E5%86%9C%E5%BC%A0%E8%89%BA%E5%87%A1%E6%98%AF%E4%B8%8D%E6%98%AF%E8%B0%88%E4%BA%86%23) `28.9K 🔥` `NEW`
1. [许飞厉娜跨年同台不合唱](https://s.weibo.com/weibo?q=%23%E8%AE%B8%E9%A3%9E%E5%8E%89%E5%A8%9C%E8%B7%A8%E5%B9%B4%E5%90%8C%E5%8F%B0%E4%B8%8D%E5%90%88%E5%94%B1%23) `28.9K 🔥` `NEW`
1. [郑钦文在澳大利亚邂逅考拉](https://s.weibo.com/weibo?q=%23%E9%83%91%E9%92%A6%E6%96%87%E5%9C%A8%E6%BE%B3%E5%A4%A7%E5%88%A9%E4%BA%9A%E9%82%82%E9%80%85%E8%80%83%E6%8B%89%23) `28.9K 🔥` `NEW`
1. [张靓颖回复刘亦菲](https://s.weibo.com/weibo?q=%23%E5%BC%A0%E9%9D%93%E9%A2%96%E5%9B%9E%E5%A4%8D%E5%88%98%E4%BA%A6%E8%8F%B2%23) `28.9K 🔥` `NEW`
1. [乒超总决赛上座率](https://s.weibo.com/weibo?q=%23%E4%B9%92%E8%B6%85%E6%80%BB%E5%86%B3%E8%B5%9B%E4%B8%8A%E5%BA%A7%E7%8E%87%23) `28.9K 🔥` `NEW`
1. [蒋敦豪 珍视大家对我们的爱](https://s.weibo.com/weibo?q=%23%E8%92%8B%E6%95%A6%E8%B1%AA%20%E7%8F%8D%E8%A7%86%E5%A4%A7%E5%AE%B6%E5%AF%B9%E6%88%91%E4%BB%AC%E7%9A%84%E7%88%B1%23) `28.9K 🔥` `NEW`
1. [孙怡带女儿回娘家奔驰大G停门口](https://s.weibo.com/weibo?q=%23%E5%AD%99%E6%80%A1%E5%B8%A6%E5%A5%B3%E5%84%BF%E5%9B%9E%E5%A8%98%E5%AE%B6%E5%A5%94%E9%A9%B0%E5%A4%A7G%E5%81%9C%E9%97%A8%E5%8F%A3%23) `28.9K 🔥` `NEW`

Updated at 2026-12-29 05:32:13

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
