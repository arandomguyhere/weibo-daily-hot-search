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

1. [孙颖莎总结2026年](https://s.weibo.com/weibo?q=%23%E5%AD%99%E9%A2%96%E8%8E%8E%E6%80%BB%E7%BB%932026%E5%B9%B4%23) `1.1M 🔥` `NEW`
1. [长城汽车获41亿补贴引爆股价](https://s.weibo.com/weibo?q=%23%E9%95%BF%E5%9F%8E%E6%B1%BD%E8%BD%A6%E8%8E%B741%E4%BA%BF%E8%A1%A5%E8%B4%B4%E5%BC%95%E7%88%86%E8%82%A1%E4%BB%B7%23) `812.1K 🔥` `NEW`
1. [多方救援力量集结赶往震区](https://s.weibo.com/weibo?q=%23%E5%A4%9A%E6%96%B9%E6%95%91%E6%8F%B4%E5%8A%9B%E9%87%8F%E9%9B%86%E7%BB%93%E8%B5%B6%E5%BE%80%E9%9C%87%E5%8C%BA%23) `648.0K 🔥` `NEW`
1. [文班亚马绝杀超时](https://s.weibo.com/weibo?q=%23%E6%96%87%E7%8F%AD%E4%BA%9A%E9%A9%AC%E7%BB%9D%E6%9D%80%E8%B6%85%E6%97%B6%23) `391.5K 🔥` `NEW`
1. [PEL刺激杯单挑王名单](https://s.weibo.com/weibo?q=%23PEL%E5%88%BA%E6%BF%80%E6%9D%AF%E5%8D%95%E6%8C%91%E7%8E%8B%E5%90%8D%E5%8D%95%23) `346.9K 🔥` `NEW`
1. [甘肃会宁地震已致39人遇难](https://s.weibo.com/weibo?q=%23%E7%94%98%E8%82%83%E4%BC%9A%E5%AE%81%E5%9C%B0%E9%9C%87%E5%B7%B2%E8%87%B439%E4%BA%BA%E9%81%87%E9%9A%BE%23) `346.4K 🔥` `NEW`
1. [领克900L标配900V及后轮转向](https://s.weibo.com/weibo?q=%23%E9%A2%86%E5%85%8B900L%E6%A0%87%E9%85%8D900V%E5%8F%8A%E5%90%8E%E8%BD%AE%E8%BD%AC%E5%90%91%23) `345.9K 🔥` `NEW`
1. [家长群里一句精神疾病致孩子被迫休学](https://s.weibo.com/weibo?q=%23%E5%AE%B6%E9%95%BF%E7%BE%A4%E9%87%8C%E4%B8%80%E5%8F%A5%E7%B2%BE%E7%A5%9E%E7%96%BE%E7%97%85%E8%87%B4%E5%AD%A9%E5%AD%90%E8%A2%AB%E8%BF%AB%E4%BC%91%E5%AD%A6%23) `344.6K 🔥` `NEW`
1. [甘肃省委书记省长赶赴震区](https://s.weibo.com/weibo?q=%23%E7%94%98%E8%82%83%E7%9C%81%E5%A7%94%E4%B9%A6%E8%AE%B0%E7%9C%81%E9%95%BF%E8%B5%B6%E8%B5%B4%E9%9C%87%E5%8C%BA%23) `343.7K 🔥` `NEW`
1. [浙江跨年首波阵容官宣](https://s.weibo.com/weibo?q=%23%E6%B5%99%E6%B1%9F%E8%B7%A8%E5%B9%B4%E9%A6%96%E6%B3%A2%E9%98%B5%E5%AE%B9%E5%AE%98%E5%AE%A3%23) `342.4K 🔥` `NEW`
1. [云初令](https://s.weibo.com/weibo?q=%23%E4%BA%91%E5%88%9D%E4%BB%A4%23) `341.1K 🔥` `NEW`
1. [曝霍启山娜然伴手礼75块](https://s.weibo.com/weibo?q=%23%E6%9B%9D%E9%9C%8D%E5%90%AF%E5%B1%B1%E5%A8%9C%E7%84%B6%E4%BC%B4%E6%89%8B%E7%A4%BC75%E5%9D%97%23) `340.3K 🔥` `NEW`
1. [班级群接龙驱逐9岁学生](https://s.weibo.com/weibo?q=%23%E7%8F%AD%E7%BA%A7%E7%BE%A4%E6%8E%A5%E9%BE%99%E9%A9%B1%E9%80%909%E5%B2%81%E5%AD%A6%E7%94%9F%23) `338.7K 🔥` `NEW`
1. [现发5王楚然常驻金晨不在常驻名单](https://s.weibo.com/weibo?q=%23%E7%8E%B0%E5%8F%915%E7%8E%8B%E6%A5%9A%E7%84%B6%E5%B8%B8%E9%A9%BB%E9%87%91%E6%99%A8%E4%B8%8D%E5%9C%A8%E5%B8%B8%E9%A9%BB%E5%90%8D%E5%8D%95%23) `337.8K 🔥` `NEW`
1. [特斯拉FSD遭俄罗斯车主破解](https://s.weibo.com/weibo?q=%23%E7%89%B9%E6%96%AF%E6%8B%89FSD%E9%81%AD%E4%BF%84%E7%BD%97%E6%96%AF%E8%BD%A6%E4%B8%BB%E7%A0%B4%E8%A7%A3%23) `337.1K 🔥` `NEW`
1. [高市早苗访美无红毯无高官接机](https://s.weibo.com/weibo?q=%23%E9%AB%98%E5%B8%82%E6%97%A9%E8%8B%97%E8%AE%BF%E7%BE%8E%E6%97%A0%E7%BA%A2%E6%AF%AF%E6%97%A0%E9%AB%98%E5%AE%98%E6%8E%A5%E6%9C%BA%23) `335.4K 🔥` `NEW`
1. [霍启山娜然小岛求婚照](https://s.weibo.com/weibo?q=%23%E9%9C%8D%E5%90%AF%E5%B1%B1%E5%A8%9C%E7%84%B6%E5%B0%8F%E5%B2%9B%E6%B1%82%E5%A9%9A%E7%85%A7%23) `333.7K 🔥` `NEW`
1. [白银之城开服](https://s.weibo.com/weibo?q=%23%E7%99%BD%E9%93%B6%E4%B9%8B%E5%9F%8E%E5%BC%80%E6%9C%8D%23) `333.3K 🔥` `NEW`
1. [茶百道的苹果糖为何惹众怒](https://s.weibo.com/weibo?q=%23%E8%8C%B6%E7%99%BE%E9%81%93%E7%9A%84%E8%8B%B9%E6%9E%9C%E7%B3%96%E4%B8%BA%E4%BD%95%E6%83%B9%E4%BC%97%E6%80%92%23) `331.3K 🔥` `NEW`
1. [会宁5.8级地震居民光脚往外跑](https://s.weibo.com/weibo?q=%23%E4%BC%9A%E5%AE%815.8%E7%BA%A7%E5%9C%B0%E9%9C%87%E5%B1%85%E6%B0%91%E5%85%89%E8%84%9A%E5%BE%80%E5%A4%96%E8%B7%91%23) `329.9K 🔥` `NEW`
1. [为什么叫G20却有21个成员](https://s.weibo.com/weibo?q=%23%E4%B8%BA%E4%BB%80%E4%B9%88%E5%8F%ABG20%E5%8D%B4%E6%9C%8921%E4%B8%AA%E6%88%90%E5%91%98%23) `328.7K 🔥` `NEW`
1. [王嘉尔发长文道歉](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E5%98%89%E5%B0%94%E5%8F%91%E9%95%BF%E6%96%87%E9%81%93%E6%AD%89%23) `327.9K 🔥` `NEW`
1. [甘肃地震亲历者说吓得心脏快跳出来](https://s.weibo.com/weibo?q=%23%E7%94%98%E8%82%83%E5%9C%B0%E9%9C%87%E4%BA%B2%E5%8E%86%E8%80%85%E8%AF%B4%E5%90%93%E5%BE%97%E5%BF%83%E8%84%8F%E5%BF%AB%E8%B7%B3%E5%87%BA%E6%9D%A5%23) `326.2K 🔥` `NEW`
1. [原来王嘉尔11号晚上状态已经不对了](https://s.weibo.com/weibo?q=%23%E5%8E%9F%E6%9D%A5%E7%8E%8B%E5%98%89%E5%B0%9411%E5%8F%B7%E6%99%9A%E4%B8%8A%E7%8A%B6%E6%80%81%E5%B7%B2%E7%BB%8F%E4%B8%8D%E5%AF%B9%E4%BA%86%23) `325.7K 🔥` `NEW`
1. [曝郭宇欣顶替周洁琼出演野兔嘶叫](https://s.weibo.com/weibo?q=%23%E6%9B%9D%E9%83%AD%E5%AE%87%E6%AC%A3%E9%A1%B6%E6%9B%BF%E5%91%A8%E6%B4%81%E7%90%BC%E5%87%BA%E6%BC%94%E9%87%8E%E5%85%94%E5%98%B6%E5%8F%AB%23) `324.7K 🔥` `NEW`
1. [金晨 资源](https://s.weibo.com/weibo?q=%23%E9%87%91%E6%99%A8%20%E8%B5%84%E6%BA%90%23) `323.1K 🔥` `NEW`
1. [9点睡5小时还是12点睡8小时](https://s.weibo.com/weibo?q=%239%E7%82%B9%E7%9D%A15%E5%B0%8F%E6%97%B6%E8%BF%98%E6%98%AF12%E7%82%B9%E7%9D%A18%E5%B0%8F%E6%97%B6%23) `322.5K 🔥` `NEW`
1. [90后创始人凌晨潜逃机场被抓](https://s.weibo.com/weibo?q=%2390%E5%90%8E%E5%88%9B%E5%A7%8B%E4%BA%BA%E5%87%8C%E6%99%A8%E6%BD%9C%E9%80%83%E6%9C%BA%E5%9C%BA%E8%A2%AB%E6%8A%93%23) `320.8K 🔥` `NEW`
1. [胡先煦被王楚然拎着衣领拽走](https://s.weibo.com/weibo?q=%23%E8%83%A1%E5%85%88%E7%85%A6%E8%A2%AB%E7%8E%8B%E6%A5%9A%E7%84%B6%E6%8B%8E%E7%9D%80%E8%A1%A3%E9%A2%86%E6%8B%BD%E8%B5%B0%23) `320.1K 🔥` `NEW`
1. [香港女首富甘比是真的喜欢钩织](https://s.weibo.com/weibo?q=%23%E9%A6%99%E6%B8%AF%E5%A5%B3%E9%A6%96%E5%AF%8C%E7%94%98%E6%AF%94%E6%98%AF%E7%9C%9F%E7%9A%84%E5%96%9C%E6%AC%A2%E9%92%A9%E7%BB%87%23) `316.0K 🔥` `NEW`
1. [郭晶晶披肩配四十万首饰](https://s.weibo.com/weibo?q=%23%E9%83%AD%E6%99%B6%E6%99%B6%E6%8A%AB%E8%82%A9%E9%85%8D%E5%9B%9B%E5%8D%81%E4%B8%87%E9%A6%96%E9%A5%B0%23) `312.7K 🔥` `NEW`
1. [家长回应9岁学生遭班级群接龙驱逐](https://s.weibo.com/weibo?q=%23%E5%AE%B6%E9%95%BF%E5%9B%9E%E5%BA%949%E5%B2%81%E5%AD%A6%E7%94%9F%E9%81%AD%E7%8F%AD%E7%BA%A7%E7%BE%A4%E6%8E%A5%E9%BE%99%E9%A9%B1%E9%80%90%23) `311.2K 🔥` `NEW`
1. [减掉内脏脂肪才是减肥的关键](https://s.weibo.com/weibo?q=%23%E5%87%8F%E6%8E%89%E5%86%85%E8%84%8F%E8%84%82%E8%82%AA%E6%89%8D%E6%98%AF%E5%87%8F%E8%82%A5%E7%9A%84%E5%85%B3%E9%94%AE%23) `299.4K 🔥` `NEW`
1. [甘肃会宁地震致甘肃6380间房屋倒损](https://s.weibo.com/weibo?q=%23%E7%94%98%E8%82%83%E4%BC%9A%E5%AE%81%E5%9C%B0%E9%9C%87%E8%87%B4%E7%94%98%E8%82%836380%E9%97%B4%E6%88%BF%E5%B1%8B%E5%80%92%E6%8D%9F%23) `292.3K 🔥` `NEW`
1. [特朗普启程前往迈阿密](https://s.weibo.com/weibo?q=%23%E7%89%B9%E6%9C%97%E6%99%AE%E5%90%AF%E7%A8%8B%E5%89%8D%E5%BE%80%E8%BF%88%E9%98%BF%E5%AF%86%23) `278.3K 🔥` `NEW`
1. [复旦研究生新生1.3万是本科三倍](https://s.weibo.com/weibo?q=%23%E5%A4%8D%E6%97%A6%E7%A0%94%E7%A9%B6%E7%94%9F%E6%96%B0%E7%94%9F1.3%E4%B8%87%E6%98%AF%E6%9C%AC%E7%A7%91%E4%B8%89%E5%80%8D%23) `276.7K 🔥` `NEW`
1. [PEL单挑王](https://s.weibo.com/weibo?q=%23PEL%E5%8D%95%E6%8C%91%E7%8E%8B%23) `263.7K 🔥` `NEW`
1. [瑞幸联名原神](https://s.weibo.com/weibo?q=%23%E7%91%9E%E5%B9%B8%E8%81%94%E5%90%8D%E5%8E%9F%E7%A5%9E%23) `242.8K 🔥` `NEW`
1. [第一个反对苹果糖的是天使吧](https://s.weibo.com/weibo?q=%23%E7%AC%AC%E4%B8%80%E4%B8%AA%E5%8F%8D%E5%AF%B9%E8%8B%B9%E6%9E%9C%E7%B3%96%E7%9A%84%E6%98%AF%E5%A4%A9%E4%BD%BF%E5%90%A7%23) `238.3K 🔥` `NEW`
1. [吴宣仪家在澳门定档](https://s.weibo.com/weibo?q=%23%E5%90%B4%E5%AE%A3%E4%BB%AA%E5%AE%B6%E5%9C%A8%E6%BE%B3%E9%97%A8%E5%AE%9A%E6%A1%A3%23) `232.5K 🔥` `NEW`
1. [特朗普发文欢迎后补充专机抵达画面](https://s.weibo.com/weibo?q=%23%E7%89%B9%E6%9C%97%E6%99%AE%E5%8F%91%E6%96%87%E6%AC%A2%E8%BF%8E%E5%90%8E%E8%A1%A5%E5%85%85%E4%B8%93%E6%9C%BA%E6%8A%B5%E8%BE%BE%E7%94%BB%E9%9D%A2%23) `223.5K 🔥` `NEW`
1. [怪不得珍妮机的出现会引起工人不满](https://s.weibo.com/weibo?q=%23%E6%80%AA%E4%B8%8D%E5%BE%97%E7%8F%8D%E5%A6%AE%E6%9C%BA%E7%9A%84%E5%87%BA%E7%8E%B0%E4%BC%9A%E5%BC%95%E8%B5%B7%E5%B7%A5%E4%BA%BA%E4%B8%8D%E6%BB%A1%23) `223.0K 🔥` `NEW`
1. [云初令吻戏好癫](https://s.weibo.com/weibo?q=%23%E4%BA%91%E5%88%9D%E4%BB%A4%E5%90%BB%E6%88%8F%E5%A5%BD%E7%99%AB%23) `216.6K 🔥` `NEW`
1. [GPT6.3复原圆明园](https://s.weibo.com/weibo?q=%23GPT6.3%E5%A4%8D%E5%8E%9F%E5%9C%86%E6%98%8E%E5%9B%AD%23) `206.0K 🔥` `NEW`
1. [青稚Wonderland](https://s.weibo.com/weibo?q=%23%E9%9D%92%E7%A8%9AWonderland%23) `205.1K 🔥` `NEW`
1. [贾跃亭身负巨额债务](https://s.weibo.com/weibo?q=%23%E8%B4%BE%E8%B7%83%E4%BA%AD%E8%BA%AB%E8%B4%9F%E5%B7%A8%E9%A2%9D%E5%80%BA%E5%8A%A1%23) `203.4K 🔥` `NEW`
1. [朱玲玲才是豪门理想中的婆婆](https://s.weibo.com/weibo?q=%23%E6%9C%B1%E7%8E%B2%E7%8E%B2%E6%89%8D%E6%98%AF%E8%B1%AA%E9%97%A8%E7%90%86%E6%83%B3%E4%B8%AD%E7%9A%84%E5%A9%86%E5%A9%86%23) `198.7K 🔥` `NEW`
1. [Jennie和Lisa大粉发文](https://s.weibo.com/weibo?q=%23Jennie%E5%92%8CLisa%E5%A4%A7%E7%B2%89%E5%8F%91%E6%96%87%23) `179.7K 🔥` `NEW`
1. [奥迪A6L降16万仍卖不动](https://s.weibo.com/weibo?q=%23%E5%A5%A5%E8%BF%AAA6L%E9%99%8D16%E4%B8%87%E4%BB%8D%E5%8D%96%E4%B8%8D%E5%8A%A8%23) `173.4K 🔥` `NEW`
1. [王楚钦成国乒男单唯一世界前十](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E6%A5%9A%E9%92%A6%E6%88%90%E5%9B%BD%E4%B9%92%E7%94%B7%E5%8D%95%E5%94%AF%E4%B8%80%E4%B8%96%E7%95%8C%E5%89%8D%E5%8D%81%23) `162.6K 🔥` `NEW`
1. [许飞好友发文](https://s.weibo.com/weibo?q=%23%E8%AE%B8%E9%A3%9E%E5%A5%BD%E5%8F%8B%E5%8F%91%E6%96%87%23) `153.6K 🔥` `NEW`

Updated at 2026-12-14 12:41:53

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
