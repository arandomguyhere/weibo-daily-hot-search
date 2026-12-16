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

1. [外卖员回应雪天别点外卖](https://s.weibo.com/weibo?q=%23%E5%A4%96%E5%8D%96%E5%91%98%E5%9B%9E%E5%BA%94%E9%9B%AA%E5%A4%A9%E5%88%AB%E7%82%B9%E5%A4%96%E5%8D%96%23) `228.7K 🔥` `NEW`
1. [Suk回应TEC无缘刺激杯决赛](https://s.weibo.com/weibo?q=%23Suk%E5%9B%9E%E5%BA%94TEC%E6%97%A0%E7%BC%98%E5%88%BA%E6%BF%80%E6%9D%AF%E5%86%B3%E8%B5%9B%23) `159.5K 🔥` `NEW`
1. [两场峰会中国主张如一](https://s.weibo.com/weibo?q=%23%E4%B8%A4%E5%9C%BA%E5%B3%B0%E4%BC%9A%E4%B8%AD%E5%9B%BD%E4%B8%BB%E5%BC%A0%E5%A6%82%E4%B8%80%23) `154.8K 🔥` `NEW`
1. [复联5 滥用死亡](https://s.weibo.com/weibo?q=%23%E5%A4%8D%E8%81%945%20%E6%BB%A5%E7%94%A8%E6%AD%BB%E4%BA%A1%23) `150.4K 🔥` `NEW`
1. [体坛超话](https://s.weibo.com/weibo?q=%23%E4%BD%93%E5%9D%9B%E8%B6%85%E8%AF%9D%23) `138.4K 🔥` `NEW`
1. [关晓彤被李佳琦的狗震惊了](https://s.weibo.com/weibo?q=%23%E5%85%B3%E6%99%93%E5%BD%A4%E8%A2%AB%E6%9D%8E%E4%BD%B3%E7%90%A6%E7%9A%84%E7%8B%97%E9%9C%87%E6%83%8A%E4%BA%86%23) `135.7K 🔥` `NEW`
1. [李雪琴脸没什么变化只有身体瘦了](https://s.weibo.com/weibo?q=%23%E6%9D%8E%E9%9B%AA%E7%90%B4%E8%84%B8%E6%B2%A1%E4%BB%80%E4%B9%88%E5%8F%98%E5%8C%96%E5%8F%AA%E6%9C%89%E8%BA%AB%E4%BD%93%E7%98%A6%E4%BA%86%23) `128.8K 🔥` `NEW`
1. [复仇者联盟5真是塑料感满满](https://s.weibo.com/weibo?q=%23%E5%A4%8D%E4%BB%87%E8%80%85%E8%81%94%E7%9B%9F5%E7%9C%9F%E6%98%AF%E5%A1%91%E6%96%99%E6%84%9F%E6%BB%A1%E6%BB%A1%23) `128.8K 🔥` `NEW`
1. [TEC无缘刺激杯决赛](https://s.weibo.com/weibo?q=%23TEC%E6%97%A0%E7%BC%98%E5%88%BA%E6%BF%80%E6%9D%AF%E5%86%B3%E8%B5%9B%23) `128.5K 🔥` `NEW`
1. [民航局回应充电宝新规](https://s.weibo.com/weibo?q=%23%E6%B0%91%E8%88%AA%E5%B1%80%E5%9B%9E%E5%BA%94%E5%85%85%E7%94%B5%E5%AE%9D%E6%96%B0%E8%A7%84%23) `128.1K 🔥` `NEW`
1. [33svan回应](https://s.weibo.com/weibo?q=%2333svan%E5%9B%9E%E5%BA%94%23) `128.1K 🔥` `NEW`
1. [女子带狗吃自助火锅门店永久关停](https://s.weibo.com/weibo?q=%23%E5%A5%B3%E5%AD%90%E5%B8%A6%E7%8B%97%E5%90%83%E8%87%AA%E5%8A%A9%E7%81%AB%E9%94%85%E9%97%A8%E5%BA%97%E6%B0%B8%E4%B9%85%E5%85%B3%E5%81%9C%23) `127.8K 🔥` `NEW`
1. [博主晒百万捐款截图实际捐一毛](https://s.weibo.com/weibo?q=%23%E5%8D%9A%E4%B8%BB%E6%99%92%E7%99%BE%E4%B8%87%E6%8D%90%E6%AC%BE%E6%88%AA%E5%9B%BE%E5%AE%9E%E9%99%85%E6%8D%90%E4%B8%80%E6%AF%9B%23) `127.6K 🔥` `NEW`
1. [白小纯咚咚最后一把连追14分](https://s.weibo.com/weibo?q=%23%E7%99%BD%E5%B0%8F%E7%BA%AF%E5%92%9A%E5%92%9A%E6%9C%80%E5%90%8E%E4%B8%80%E6%8A%8A%E8%BF%9E%E8%BF%BD14%E5%88%86%23) `127.5K 🔥` `NEW`
1. [妻子出轨被捉奸第三者携子上门寻衅](https://s.weibo.com/weibo?q=%23%E5%A6%BB%E5%AD%90%E5%87%BA%E8%BD%A8%E8%A2%AB%E6%8D%89%E5%A5%B8%E7%AC%AC%E4%B8%89%E8%80%85%E6%90%BA%E5%AD%90%E4%B8%8A%E9%97%A8%E5%AF%BB%E8%A1%85%23) `125.7K 🔥` `NEW`
1. [3纯](https://s.weibo.com/weibo?q=%233%E7%BA%AF%23) `123.9K 🔥` `NEW`
1. [1米63女子花39万断骨增高后坐轮椅](https://s.weibo.com/weibo?q=%231%E7%B1%B363%E5%A5%B3%E5%AD%90%E8%8A%B139%E4%B8%87%E6%96%AD%E9%AA%A8%E5%A2%9E%E9%AB%98%E5%90%8E%E5%9D%90%E8%BD%AE%E6%A4%85%23) `115.6K 🔥` `NEW`
1. [咚咚状态](https://s.weibo.com/weibo?q=%23%E5%92%9A%E5%92%9A%E7%8A%B6%E6%80%81%23) `110.2K 🔥` `NEW`
1. [甲亢哥弟弟沉迷中式零食吃不停](https://s.weibo.com/weibo?q=%23%E7%94%B2%E4%BA%A2%E5%93%A5%E5%BC%9F%E5%BC%9F%E6%B2%89%E8%BF%B7%E4%B8%AD%E5%BC%8F%E9%9B%B6%E9%A3%9F%E5%90%83%E4%B8%8D%E5%81%9C%23) `101.2K 🔥` `NEW`
1. [台独遭当头暴击](https://s.weibo.com/weibo?q=%23%E5%8F%B0%E7%8B%AC%E9%81%AD%E5%BD%93%E5%A4%B4%E6%9A%B4%E5%87%BB%23) `98.3K 🔥` `NEW`
1. [刺激杯青稚看白小纯](https://s.weibo.com/weibo?q=%23%E5%88%BA%E6%BF%80%E6%9D%AF%E9%9D%92%E7%A8%9A%E7%9C%8B%E7%99%BD%E5%B0%8F%E7%BA%AF%23) `96.5K 🔥` `NEW`
1. [手握5部以上爆剧的演员](https://s.weibo.com/weibo?q=%23%E6%89%8B%E6%8F%A15%E9%83%A8%E4%BB%A5%E4%B8%8A%E7%88%86%E5%89%A7%E7%9A%84%E6%BC%94%E5%91%98%23) `95.0K 🔥` `NEW`
1. [章莹颖父母仍在小红书直播带货](https://s.weibo.com/weibo?q=%23%E7%AB%A0%E8%8E%B9%E9%A2%96%E7%88%B6%E6%AF%8D%E4%BB%8D%E5%9C%A8%E5%B0%8F%E7%BA%A2%E4%B9%A6%E7%9B%B4%E6%92%AD%E5%B8%A6%E8%B4%A7%23) `94.4K 🔥` `NEW`
1. [看似在控糖实则巨升糖的食物](https://s.weibo.com/weibo?q=%23%E7%9C%8B%E4%BC%BC%E5%9C%A8%E6%8E%A7%E7%B3%96%E5%AE%9E%E5%88%99%E5%B7%A8%E5%8D%87%E7%B3%96%E7%9A%84%E9%A3%9F%E7%89%A9%23) `94.3K 🔥` `NEW`
1. [男子捉奸连捅情夫12刀获刑14年](https://s.weibo.com/weibo?q=%23%E7%94%B7%E5%AD%90%E6%8D%89%E5%A5%B8%E8%BF%9E%E6%8D%85%E6%83%85%E5%A4%AB12%E5%88%80%E8%8E%B7%E5%88%9114%E5%B9%B4%23) `92.4K 🔥` `NEW`
1. [青稚被夺取淘汰次数最多](https://s.weibo.com/weibo?q=%23%E9%9D%92%E7%A8%9A%E8%A2%AB%E5%A4%BA%E5%8F%96%E6%B7%98%E6%B1%B0%E6%AC%A1%E6%95%B0%E6%9C%80%E5%A4%9A%23) `90.6K 🔥` `NEW`
1. [向太回应没去霍启山娜然婚礼酒会](https://s.weibo.com/weibo?q=%23%E5%90%91%E5%A4%AA%E5%9B%9E%E5%BA%94%E6%B2%A1%E5%8E%BB%E9%9C%8D%E5%90%AF%E5%B1%B1%E5%A8%9C%E7%84%B6%E5%A9%9A%E7%A4%BC%E9%85%92%E4%BC%9A%23) `87.2K 🔥` `NEW`
1. [父母用孩子身份证买一等座自己坐](https://s.weibo.com/weibo?q=%23%E7%88%B6%E6%AF%8D%E7%94%A8%E5%AD%A9%E5%AD%90%E8%BA%AB%E4%BB%BD%E8%AF%81%E4%B9%B0%E4%B8%80%E7%AD%89%E5%BA%A7%E8%87%AA%E5%B7%B1%E5%9D%90%23) `84.3K 🔥` `NEW`
1. [广东加入全国下雪群聊](https://s.weibo.com/weibo?q=%23%E5%B9%BF%E4%B8%9C%E5%8A%A0%E5%85%A5%E5%85%A8%E5%9B%BD%E4%B8%8B%E9%9B%AA%E7%BE%A4%E8%81%8A%23) `79.2K 🔥` `NEW`
1. [男子钓3斤半大黄鱼卖3000被抢着买](https://s.weibo.com/weibo?q=%23%E7%94%B7%E5%AD%90%E9%92%933%E6%96%A4%E5%8D%8A%E5%A4%A7%E9%BB%84%E9%B1%BC%E5%8D%963000%E8%A2%AB%E6%8A%A2%E7%9D%80%E4%B9%B0%23) `78.6K 🔥` `NEW`
1. [曝我家那小子合租季嘉宾](https://s.weibo.com/weibo?q=%23%E6%9B%9D%E6%88%91%E5%AE%B6%E9%82%A3%E5%B0%8F%E5%AD%90%E5%90%88%E7%A7%9F%E5%AD%A3%E5%98%89%E5%AE%BE%23) `78.2K 🔥` `NEW`
1. [向太透露霍启山娜然婚礼有几千人去](https://s.weibo.com/weibo?q=%23%E5%90%91%E5%A4%AA%E9%80%8F%E9%9C%B2%E9%9C%8D%E5%90%AF%E5%B1%B1%E5%A8%9C%E7%84%B6%E5%A9%9A%E7%A4%BC%E6%9C%89%E5%87%A0%E5%8D%83%E4%BA%BA%E5%8E%BB%23) `78.1K 🔥` `NEW`
1. [瑞幸](https://s.weibo.com/weibo?q=%23%E7%91%9E%E5%B9%B8%23) `75.5K 🔥` `NEW`
1. [镜头转到董洁的时候](https://s.weibo.com/weibo?q=%23%E9%95%9C%E5%A4%B4%E8%BD%AC%E5%88%B0%E8%91%A3%E6%B4%81%E7%9A%84%E6%97%B6%E5%80%99%23) `72.4K 🔥` `NEW`
1. [花花直播](https://s.weibo.com/weibo?q=%23%E8%8A%B1%E8%8A%B1%E7%9B%B4%E6%92%AD%23) `70.1K 🔥` `NEW`
1. [脂肪肝发展到肝癌只有4步](https://s.weibo.com/weibo?q=%23%E8%84%82%E8%82%AA%E8%82%9D%E5%8F%91%E5%B1%95%E5%88%B0%E8%82%9D%E7%99%8C%E5%8F%AA%E6%9C%894%E6%AD%A5%23) `68.7K 🔥` `NEW`
1. [纯稚](https://s.weibo.com/weibo?q=%23%E7%BA%AF%E7%A8%9A%23) `68.1K 🔥` `NEW`
1. [TEC粉丝要求33下首发](https://s.weibo.com/weibo?q=%23TEC%E7%B2%89%E4%B8%9D%E8%A6%81%E6%B1%8233%E4%B8%8B%E9%A6%96%E5%8F%91%23) `67.9K 🔥` `NEW`
1. [华春莹再度出任外交部新闻发言人](https://s.weibo.com/weibo?q=%23%E5%8D%8E%E6%98%A5%E8%8E%B9%E5%86%8D%E5%BA%A6%E5%87%BA%E4%BB%BB%E5%A4%96%E4%BA%A4%E9%83%A8%E6%96%B0%E9%97%BB%E5%8F%91%E8%A8%80%E4%BA%BA%23) `65.2K 🔥` `NEW`
1. [体坛](https://s.weibo.com/weibo?q=%23%E4%BD%93%E5%9D%9B%23) `65.2K 🔥` `NEW`
1. [王一博已续签乐华独家经纪合约](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E4%B8%80%E5%8D%9A%E5%B7%B2%E7%BB%AD%E7%AD%BE%E4%B9%90%E5%8D%8E%E7%8B%AC%E5%AE%B6%E7%BB%8F%E7%BA%AA%E5%90%88%E7%BA%A6%23) `65.2K 🔥` `NEW`
1. [高市早苗被35分钟日美会谈泼冷水](https://s.weibo.com/weibo?q=%23%E9%AB%98%E5%B8%82%E6%97%A9%E8%8B%97%E8%A2%AB35%E5%88%86%E9%92%9F%E6%97%A5%E7%BE%8E%E4%BC%9A%E8%B0%88%E6%B3%BC%E5%86%B7%E6%B0%B4%23) `65.1K 🔥` `NEW`
1. [45岁前患脂肪肝的人多年后患癌风险更高](https://s.weibo.com/weibo?q=%2345%E5%B2%81%E5%89%8D%E6%82%A3%E8%84%82%E8%82%AA%E8%82%9D%E7%9A%84%E4%BA%BA%E5%A4%9A%E5%B9%B4%E5%90%8E%E6%82%A3%E7%99%8C%E9%A3%8E%E9%99%A9%E6%9B%B4%E9%AB%98%23) `65.1K 🔥` `NEW`
1. [DeepSeek心理医生让我崩溃](https://s.weibo.com/weibo?q=%23DeepSeek%E5%BF%83%E7%90%86%E5%8C%BB%E7%94%9F%E8%AE%A9%E6%88%91%E5%B4%A9%E6%BA%83%23) `65.0K 🔥` `NEW`
1. [丁程鑫疑似安慰粉丝](https://s.weibo.com/weibo?q=%23%E4%B8%81%E7%A8%8B%E9%91%AB%E7%96%91%E4%BC%BC%E5%AE%89%E6%85%B0%E7%B2%89%E4%B8%9D%23) `65.0K 🔥` `NEW`
1. [郭宇欣获奖时哭了](https://s.weibo.com/weibo?q=%23%E9%83%AD%E5%AE%87%E6%AC%A3%E8%8E%B7%E5%A5%96%E6%97%B6%E5%93%AD%E4%BA%86%23) `65.0K 🔥` `NEW`
1. [RSG积分](https://s.weibo.com/weibo?q=%23RSG%E7%A7%AF%E5%88%86%23) `64.9K 🔥` `NEW`
1. [曝赵丽颖时尚芭莎开年刊](https://s.weibo.com/weibo?q=%23%E6%9B%9D%E8%B5%B5%E4%B8%BD%E9%A2%96%E6%97%B6%E5%B0%9A%E8%8A%AD%E8%8E%8E%E5%BC%80%E5%B9%B4%E5%88%8A%23) `64.9K 🔥` `NEW`
1. [巴基斯坦拥有歼35意味着什么](https://s.weibo.com/weibo?q=%23%E5%B7%B4%E5%9F%BA%E6%96%AF%E5%9D%A6%E6%8B%A5%E6%9C%89%E6%AD%BC35%E6%84%8F%E5%91%B3%E7%9D%80%E4%BB%80%E4%B9%88%23) `64.9K 🔥` `NEW`
1. [张淼怡新聊斋演技下沉口碑](https://s.weibo.com/weibo?q=%23%E5%BC%A0%E6%B7%BC%E6%80%A1%E6%96%B0%E8%81%8A%E6%96%8B%E6%BC%94%E6%8A%80%E4%B8%8B%E6%B2%89%E5%8F%A3%E7%A2%91%23) `64.8K 🔥` `NEW`

Updated at 2026-12-17 02:18:16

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
