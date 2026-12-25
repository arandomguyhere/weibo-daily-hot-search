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

1. [后会友期下期才是真结局](https://s.weibo.com/weibo?q=%23%E5%90%8E%E4%BC%9A%E5%8F%8B%E6%9C%9F%E4%B8%8B%E6%9C%9F%E6%89%8D%E6%98%AF%E7%9C%9F%E7%BB%93%E5%B1%80%23) `1.5M 🔥` `NEW`
1. [雷军点错了直播间](https://s.weibo.com/weibo?q=%23%E9%9B%B7%E5%86%9B%E7%82%B9%E9%94%99%E4%BA%86%E7%9B%B4%E6%92%AD%E9%97%B4%23) `1.3M 🔥` `NEW`
1. [三十项举措护航民营经济高质量发展](https://s.weibo.com/weibo?q=%23%E4%B8%89%E5%8D%81%E9%A1%B9%E4%B8%BE%E6%8E%AA%E6%8A%A4%E8%88%AA%E6%B0%91%E8%90%A5%E7%BB%8F%E6%B5%8E%E9%AB%98%E8%B4%A8%E9%87%8F%E5%8F%91%E5%B1%95%23) `1.0M 🔥` `NEW`
1. [2026百大品牌创新CASE100](https://s.weibo.com/weibo?q=%232026%E7%99%BE%E5%A4%A7%E5%93%81%E7%89%8C%E5%88%9B%E6%96%B0CASE100%23) `1.0M 🔥` `NEW`
1. [马天宇张萌居然没和好](https://s.weibo.com/weibo?q=%23%E9%A9%AC%E5%A4%A9%E5%AE%87%E5%BC%A0%E8%90%8C%E5%B1%85%E7%84%B6%E6%B2%A1%E5%92%8C%E5%A5%BD%23) `1.0M 🔥` `NEW`
1. [哈利波特](https://s.weibo.com/weibo?q=%23%E5%93%88%E5%88%A9%E6%B3%A2%E7%89%B9%23) `1.0M 🔥` `NEW`
1. [上海司机一天跑3600像回十年前](https://s.weibo.com/weibo?q=%23%E4%B8%8A%E6%B5%B7%E5%8F%B8%E6%9C%BA%E4%B8%80%E5%A4%A9%E8%B7%913600%E5%83%8F%E5%9B%9E%E5%8D%81%E5%B9%B4%E5%89%8D%23) `938.6K 🔥` `NEW`
1. [2026年度数码答案](https://s.weibo.com/weibo?q=%232026%E5%B9%B4%E5%BA%A6%E6%95%B0%E7%A0%81%E7%AD%94%E6%A1%88%23) `829.2K 🔥` `NEW`
1. [许飞厉娜没和好](https://s.weibo.com/weibo?q=%23%E8%AE%B8%E9%A3%9E%E5%8E%89%E5%A8%9C%E6%B2%A1%E5%92%8C%E5%A5%BD%23) `671.8K 🔥` `NEW`
1. [县城体制内女性为什么难找对象](https://s.weibo.com/weibo?q=%23%E5%8E%BF%E5%9F%8E%E4%BD%93%E5%88%B6%E5%86%85%E5%A5%B3%E6%80%A7%E4%B8%BA%E4%BB%80%E4%B9%88%E9%9A%BE%E6%89%BE%E5%AF%B9%E8%B1%A1%23) `661.2K 🔥` `NEW`
1. [微博年度报告](https://s.weibo.com/weibo?q=%23%E5%BE%AE%E5%8D%9A%E5%B9%B4%E5%BA%A6%E6%8A%A5%E5%91%8A%23) `426.0K 🔥` `NEW`
1. [做CT摔落身亡15岁少年患恶性淋巴瘤](https://s.weibo.com/weibo?q=%23%E5%81%9ACT%E6%91%94%E8%90%BD%E8%BA%AB%E4%BA%A115%E5%B2%81%E5%B0%91%E5%B9%B4%E6%82%A3%E6%81%B6%E6%80%A7%E6%B7%8B%E5%B7%B4%E7%98%A4%23) `425.1K 🔥` `NEW`
1. [马天宇回应不和好](https://s.weibo.com/weibo?q=%23%E9%A9%AC%E5%A4%A9%E5%AE%87%E5%9B%9E%E5%BA%94%E4%B8%8D%E5%92%8C%E5%A5%BD%23) `422.5K 🔥` `NEW`
1. [张萌最后一天也是破罐破摔了](https://s.weibo.com/weibo?q=%23%E5%BC%A0%E8%90%8C%E6%9C%80%E5%90%8E%E4%B8%80%E5%A4%A9%E4%B9%9F%E6%98%AF%E7%A0%B4%E7%BD%90%E7%A0%B4%E6%91%94%E4%BA%86%23) `421.5K 🔥` `NEW`
1. [时代峰峻严峻至此了吗](https://s.weibo.com/weibo?q=%23%E6%97%B6%E4%BB%A3%E5%B3%B0%E5%B3%BB%E4%B8%A5%E5%B3%BB%E8%87%B3%E6%AD%A4%E4%BA%86%E5%90%97%23) `420.2K 🔥` `NEW`
1. [新娘姓主父全国仅3000人](https://s.weibo.com/weibo?q=%23%E6%96%B0%E5%A8%98%E5%A7%93%E4%B8%BB%E7%88%B6%E5%85%A8%E5%9B%BD%E4%BB%853000%E4%BA%BA%23) `416.1K 🔥` `NEW`
1. [王一楠婆婆竟是上戏老师](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E4%B8%80%E6%A5%A0%E5%A9%86%E5%A9%86%E7%AB%9F%E6%98%AF%E4%B8%8A%E6%88%8F%E8%80%81%E5%B8%88%23) `414.2K 🔥` `NEW`
1. [马斯克称日本正走向消亡](https://s.weibo.com/weibo?q=%23%E9%A9%AC%E6%96%AF%E5%85%8B%E7%A7%B0%E6%97%A5%E6%9C%AC%E6%AD%A3%E8%B5%B0%E5%90%91%E6%B6%88%E4%BA%A1%23) `411.7K 🔥` `NEW`
1. [哈利波特 腾讯不同步](https://s.weibo.com/weibo?q=%23%E5%93%88%E5%88%A9%E6%B3%A2%E7%89%B9%20%E8%85%BE%E8%AE%AF%E4%B8%8D%E5%90%8C%E6%AD%A5%23) `410.8K 🔥` `NEW`
1. [AI的发展速度被严重低估了](https://s.weibo.com/weibo?q=%23AI%E7%9A%84%E5%8F%91%E5%B1%95%E9%80%9F%E5%BA%A6%E8%A2%AB%E4%B8%A5%E9%87%8D%E4%BD%8E%E4%BC%B0%E4%BA%86%23) `408.8K 🔥` `NEW`
1. [沈阳保洁大叔被上海冷到了](https://s.weibo.com/weibo?q=%23%E6%B2%88%E9%98%B3%E4%BF%9D%E6%B4%81%E5%A4%A7%E5%8F%94%E8%A2%AB%E4%B8%8A%E6%B5%B7%E5%86%B7%E5%88%B0%E4%BA%86%23) `406.3K 🔥` `NEW`
1. [金晨被曝耍大牌](https://s.weibo.com/weibo?q=%23%E9%87%91%E6%99%A8%E8%A2%AB%E6%9B%9D%E8%80%8D%E5%A4%A7%E7%89%8C%23) `403.4K 🔥` `NEW`
1. [1.5cm肺结节2年后确诊肺癌](https://s.weibo.com/weibo?q=%231.5cm%E8%82%BA%E7%BB%93%E8%8A%822%E5%B9%B4%E5%90%8E%E7%A1%AE%E8%AF%8A%E8%82%BA%E7%99%8C%23) `402.9K 🔥` `NEW`
1. [青稚两个小时太久了](https://s.weibo.com/weibo?q=%23%E9%9D%92%E7%A8%9A%E4%B8%A4%E4%B8%AA%E5%B0%8F%E6%97%B6%E5%A4%AA%E4%B9%85%E4%BA%86%23) `401.3K 🔥` `NEW`
1. [许飞说现在不想和过去的厉娜做朋友](https://s.weibo.com/weibo?q=%23%E8%AE%B8%E9%A3%9E%E8%AF%B4%E7%8E%B0%E5%9C%A8%E4%B8%8D%E6%83%B3%E5%92%8C%E8%BF%87%E5%8E%BB%E7%9A%84%E5%8E%89%E5%A8%9C%E5%81%9A%E6%9C%8B%E5%8F%8B%23) `399.5K 🔥` `NEW`
1. [白小纯说以朋友角度不是恋人角度](https://s.weibo.com/weibo?q=%23%E7%99%BD%E5%B0%8F%E7%BA%AF%E8%AF%B4%E4%BB%A5%E6%9C%8B%E5%8F%8B%E8%A7%92%E5%BA%A6%E4%B8%8D%E6%98%AF%E6%81%8B%E4%BA%BA%E8%A7%92%E5%BA%A6%23) `278.3K 🔥` `NEW`
1. [有了电动车之后才知道的事](https://s.weibo.com/weibo?q=%23%E6%9C%89%E4%BA%86%E7%94%B5%E5%8A%A8%E8%BD%A6%E4%B9%8B%E5%90%8E%E6%89%8D%E7%9F%A5%E9%81%93%E7%9A%84%E4%BA%8B%23) `243.6K 🔥` `NEW`
1. [胡先煦出道以来最大尺度戏](https://s.weibo.com/weibo?q=%23%E8%83%A1%E5%85%88%E7%85%A6%E5%87%BA%E9%81%93%E4%BB%A5%E6%9D%A5%E6%9C%80%E5%A4%A7%E5%B0%BA%E5%BA%A6%E6%88%8F%23) `230.6K 🔥` `NEW`
1. [给我cp接一个喵娲娲](https://s.weibo.com/weibo?q=%23%E7%BB%99%E6%88%91cp%E6%8E%A5%E4%B8%80%E4%B8%AA%E5%96%B5%E5%A8%B2%E5%A8%B2%23) `230.6K 🔥` `NEW`
1. [A股](https://s.weibo.com/weibo?q=%23A%E8%82%A1%23) `230.6K 🔥` `NEW`
1. [母亲冒用22岁女儿身份出境证件被收缴](https://s.weibo.com/weibo?q=%23%E6%AF%8D%E4%BA%B2%E5%86%92%E7%94%A822%E5%B2%81%E5%A5%B3%E5%84%BF%E8%BA%AB%E4%BB%BD%E5%87%BA%E5%A2%83%E8%AF%81%E4%BB%B6%E8%A2%AB%E6%94%B6%E7%BC%B4%23) `225.9K 🔥` `NEW`
1. [青稚白小纯十指相扣](https://s.weibo.com/weibo?q=%23%E9%9D%92%E7%A8%9A%E7%99%BD%E5%B0%8F%E7%BA%AF%E5%8D%81%E6%8C%87%E7%9B%B8%E6%89%A3%23) `225.0K 🔥` `NEW`
1. [王子璇文吉儿没结局](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E5%AD%90%E7%92%87%E6%96%87%E5%90%89%E5%84%BF%E6%B2%A1%E7%BB%93%E5%B1%80%23) `224.6K 🔥` `NEW`
1. [宝宝名字像新开楼盘](https://s.weibo.com/weibo?q=%23%E5%AE%9D%E5%AE%9D%E5%90%8D%E5%AD%97%E5%83%8F%E6%96%B0%E5%BC%80%E6%A5%BC%E7%9B%98%23) `223.8K 🔥` `NEW`
1. [26岁规培女医生海边失联7天](https://s.weibo.com/weibo?q=%2326%E5%B2%81%E8%A7%84%E5%9F%B9%E5%A5%B3%E5%8C%BB%E7%94%9F%E6%B5%B7%E8%BE%B9%E5%A4%B1%E8%81%947%E5%A4%A9%23) `211.4K 🔥` `NEW`
1. [iPhone20Pro盖板曝光](https://s.weibo.com/weibo?q=%23iPhone20Pro%E7%9B%96%E6%9D%BF%E6%9B%9D%E5%85%89%23) `209.5K 🔥` `NEW`
1. [年度报告](https://s.weibo.com/weibo?q=%23%E5%B9%B4%E5%BA%A6%E6%8A%A5%E5%91%8A%23) `206.9K 🔥` `NEW`
1. [金智秀歌谣大战红毯](https://s.weibo.com/weibo?q=%23%E9%87%91%E6%99%BA%E7%A7%80%E6%AD%8C%E8%B0%A3%E5%A4%A7%E6%88%98%E7%BA%A2%E6%AF%AF%23) `206.6K 🔥` `NEW`
1. [雷军直播车内车外温差超50度](https://s.weibo.com/weibo?q=%23%E9%9B%B7%E5%86%9B%E7%9B%B4%E6%92%AD%E8%BD%A6%E5%86%85%E8%BD%A6%E5%A4%96%E6%B8%A9%E5%B7%AE%E8%B6%8550%E5%BA%A6%23) `205.4K 🔥` `NEW`
1. [刘雨辰黄雅琼北京vlog](https://s.weibo.com/weibo?q=%23%E5%88%98%E9%9B%A8%E8%BE%B0%E9%BB%84%E9%9B%85%E7%90%BC%E5%8C%97%E4%BA%ACvlog%23) `204.3K 🔥` `NEW`
1. [一家四口减肥半年掉了159斤](https://s.weibo.com/weibo?q=%23%E4%B8%80%E5%AE%B6%E5%9B%9B%E5%8F%A3%E5%87%8F%E8%82%A5%E5%8D%8A%E5%B9%B4%E6%8E%89%E4%BA%86159%E6%96%A4%23) `204.1K 🔥` `NEW`
1. [曝时代峰峻艺人不参加跨年](https://s.weibo.com/weibo?q=%23%E6%9B%9D%E6%97%B6%E4%BB%A3%E5%B3%B0%E5%B3%BB%E8%89%BA%E4%BA%BA%E4%B8%8D%E5%8F%82%E5%8A%A0%E8%B7%A8%E5%B9%B4%23) `203.3K 🔥` `NEW`
1. [王安宇看孔令美不觉得像白敬亭吗](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E5%AE%89%E5%AE%87%E7%9C%8B%E5%AD%94%E4%BB%A4%E7%BE%8E%E4%B8%8D%E8%A7%89%E5%BE%97%E5%83%8F%E7%99%BD%E6%95%AC%E4%BA%AD%E5%90%97%23) `202.4K 🔥` `NEW`
1. [女子花3万相亲被介绍负债4000万男子](https://s.weibo.com/weibo?q=%23%E5%A5%B3%E5%AD%90%E8%8A%B13%E4%B8%87%E7%9B%B8%E4%BA%B2%E8%A2%AB%E4%BB%8B%E7%BB%8D%E8%B4%9F%E5%80%BA4000%E4%B8%87%E7%94%B7%E5%AD%90%23) `201.2K 🔥` `NEW`
1. [杨超越 红了真好](https://s.weibo.com/weibo?q=%23%E6%9D%A8%E8%B6%85%E8%B6%8A%20%E7%BA%A2%E4%BA%86%E7%9C%9F%E5%A5%BD%23) `200.0K 🔥` `NEW`
1. [AI结婚](https://s.weibo.com/weibo?q=%23AI%E7%BB%93%E5%A9%9A%23) `199.2K 🔥` `NEW`
1. [小胖 大家多来鞭策我就好了](https://s.weibo.com/weibo?q=%23%E5%B0%8F%E8%83%96%20%E5%A4%A7%E5%AE%B6%E5%A4%9A%E6%9D%A5%E9%9E%AD%E7%AD%96%E6%88%91%E5%B0%B1%E5%A5%BD%E4%BA%86%23) `198.3K 🔥` `NEW`
1. [62岁阿姨每年换城市住3个月](https://s.weibo.com/weibo?q=%2362%E5%B2%81%E9%98%BF%E5%A7%A8%E6%AF%8F%E5%B9%B4%E6%8D%A2%E5%9F%8E%E5%B8%82%E4%BD%8F3%E4%B8%AA%E6%9C%88%23) `198.0K 🔥` `NEW`
1. [告别冬日米其林造型](https://s.weibo.com/weibo?q=%23%E5%91%8A%E5%88%AB%E5%86%AC%E6%97%A5%E7%B1%B3%E5%85%B6%E6%9E%97%E9%80%A0%E5%9E%8B%23) `197.3K 🔥` `NEW`
1. [蒙古遭遇白灾](https://s.weibo.com/weibo?q=%23%E8%92%99%E5%8F%A4%E9%81%AD%E9%81%87%E7%99%BD%E7%81%BE%23) `196.3K 🔥` `NEW`
1. [天冷脸蛋也要在线营业](https://s.weibo.com/weibo?q=%23%E5%A4%A9%E5%86%B7%E8%84%B8%E8%9B%8B%E4%B9%9F%E8%A6%81%E5%9C%A8%E7%BA%BF%E8%90%A5%E4%B8%9A%23) `194.9K 🔥` `NEW`
1. [金晨团队让她不要再提节目了](https://s.weibo.com/weibo?q=%23%E9%87%91%E6%99%A8%E5%9B%A2%E9%98%9F%E8%AE%A9%E5%A5%B9%E4%B8%8D%E8%A6%81%E5%86%8D%E6%8F%90%E8%8A%82%E7%9B%AE%E4%BA%86%23) `417.7K 🔥` `+38%`

Updated at 2026-12-25 16:08:51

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
