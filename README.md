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

1. [向服务员泼咖啡女生起初只愿赔钱](https://s.weibo.com/weibo?q=%23%E5%90%91%E6%9C%8D%E5%8A%A1%E5%91%98%E6%B3%BC%E5%92%96%E5%95%A1%E5%A5%B3%E7%94%9F%E8%B5%B7%E5%88%9D%E5%8F%AA%E6%84%BF%E8%B5%94%E9%92%B1%23) `1.2M 🔥` `NEW`
1. [曝后会友期团综](https://s.weibo.com/weibo?q=%23%E6%9B%9D%E5%90%8E%E4%BC%9A%E5%8F%8B%E6%9C%9F%E5%9B%A2%E7%BB%BC%23) `897.7K 🔥` `NEW`
1. [中国三农成绩单来了](https://s.weibo.com/weibo?q=%23%E4%B8%AD%E5%9B%BD%E4%B8%89%E5%86%9C%E6%88%90%E7%BB%A9%E5%8D%95%E6%9D%A5%E4%BA%86%23) `877.5K 🔥` `NEW`
1. [我的2026博物馆之旅](https://s.weibo.com/weibo?q=%23%E6%88%91%E7%9A%842026%E5%8D%9A%E7%89%A9%E9%A6%86%E4%B9%8B%E6%97%85%23) `873.7K 🔥` `NEW`
1. [央企高管泄密准女婿双双获刑](https://s.weibo.com/weibo?q=%23%E5%A4%AE%E4%BC%81%E9%AB%98%E7%AE%A1%E6%B3%84%E5%AF%86%E5%87%86%E5%A5%B3%E5%A9%BF%E5%8F%8C%E5%8F%8C%E8%8E%B7%E5%88%91%23) `864.9K 🔥` `NEW`
1. [西南交大呼吁保护涉事人员隐私](https://s.weibo.com/weibo?q=%23%E8%A5%BF%E5%8D%97%E4%BA%A4%E5%A4%A7%E5%91%BC%E5%90%81%E4%BF%9D%E6%8A%A4%E6%B6%89%E4%BA%8B%E4%BA%BA%E5%91%98%E9%9A%90%E7%A7%81%23) `837.0K 🔥` `NEW`
1. [南京地铁](https://s.weibo.com/weibo?q=%23%E5%8D%97%E4%BA%AC%E5%9C%B0%E9%93%81%23) `760.7K 🔥` `NEW`
1. [徐艺洋把刘耀文气歪嘴笑了](https://s.weibo.com/weibo?q=%23%E5%BE%90%E8%89%BA%E6%B4%8B%E6%8A%8A%E5%88%98%E8%80%80%E6%96%87%E6%B0%94%E6%AD%AA%E5%98%B4%E7%AC%91%E4%BA%86%23) `462.4K 🔥` `NEW`
1. [虞书欣心迹演唱会伴手礼](https://s.weibo.com/weibo?q=%23%E8%99%9E%E4%B9%A6%E6%AC%A3%E5%BF%83%E8%BF%B9%E6%BC%94%E5%94%B1%E4%BC%9A%E4%BC%B4%E6%89%8B%E7%A4%BC%23) `453.8K 🔥` `NEW`
1. [西南交大回应女生向服务员泼咖啡](https://s.weibo.com/weibo?q=%23%E8%A5%BF%E5%8D%97%E4%BA%A4%E5%A4%A7%E5%9B%9E%E5%BA%94%E5%A5%B3%E7%94%9F%E5%90%91%E6%9C%8D%E5%8A%A1%E5%91%98%E6%B3%BC%E5%92%96%E5%95%A1%23) `382.3K 🔥` `NEW`
1. [网传湖南跨年cp合作舞台](https://s.weibo.com/weibo?q=%23%E7%BD%91%E4%BC%A0%E6%B9%96%E5%8D%97%E8%B7%A8%E5%B9%B4cp%E5%90%88%E4%BD%9C%E8%88%9E%E5%8F%B0%23) `382.2K 🔥` `NEW`
1. [许飞翻红后原价出席节目总决赛](https://s.weibo.com/weibo?q=%23%E8%AE%B8%E9%A3%9E%E7%BF%BB%E7%BA%A2%E5%90%8E%E5%8E%9F%E4%BB%B7%E5%87%BA%E5%B8%AD%E8%8A%82%E7%9B%AE%E6%80%BB%E5%86%B3%E8%B5%9B%23) `379.3K 🔥` `NEW`
1. [白小纯凌杀争议赛事方有责澄清释明](https://s.weibo.com/weibo?q=%23%E7%99%BD%E5%B0%8F%E7%BA%AF%E5%87%8C%E6%9D%80%E4%BA%89%E8%AE%AE%E8%B5%9B%E4%BA%8B%E6%96%B9%E6%9C%89%E8%B4%A3%E6%BE%84%E6%B8%85%E9%87%8A%E6%98%8E%23) `376.8K 🔥` `NEW`
1. [我国三农发展成果亮眼](https://s.weibo.com/weibo?q=%23%E6%88%91%E5%9B%BD%E4%B8%89%E5%86%9C%E5%8F%91%E5%B1%95%E6%88%90%E6%9E%9C%E4%BA%AE%E7%9C%BC%23) `374.4K 🔥` `NEW`
1. [女子4次怀孕4次胎停竟因染发烫发](https://s.weibo.com/weibo?q=%23%E5%A5%B3%E5%AD%904%E6%AC%A1%E6%80%80%E5%AD%954%E6%AC%A1%E8%83%8E%E5%81%9C%E7%AB%9F%E5%9B%A0%E6%9F%93%E5%8F%91%E7%83%AB%E5%8F%91%23) `371.9K 🔥` `NEW`
1. [青稚杂志成绩](https://s.weibo.com/weibo?q=%23%E9%9D%92%E7%A8%9A%E6%9D%82%E5%BF%97%E6%88%90%E7%BB%A9%23) `367.5K 🔥` `NEW`
1. [王菲快告诉我这不是梦](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E8%8F%B2%E5%BF%AB%E5%91%8A%E8%AF%89%E6%88%91%E8%BF%99%E4%B8%8D%E6%98%AF%E6%A2%A6%23) `364.8K 🔥` `NEW`
1. [男子踹死出轨妻子法院认定妻子有过错](https://s.weibo.com/weibo?q=%23%E7%94%B7%E5%AD%90%E8%B8%B9%E6%AD%BB%E5%87%BA%E8%BD%A8%E5%A6%BB%E5%AD%90%E6%B3%95%E9%99%A2%E8%AE%A4%E5%AE%9A%E5%A6%BB%E5%AD%90%E6%9C%89%E8%BF%87%E9%94%99%23) `363.7K 🔥` `NEW`
1. [失业保险金不是只能领取24个月](https://s.weibo.com/weibo?q=%23%E5%A4%B1%E4%B8%9A%E4%BF%9D%E9%99%A9%E9%87%91%E4%B8%8D%E6%98%AF%E5%8F%AA%E8%83%BD%E9%A2%86%E5%8F%9624%E4%B8%AA%E6%9C%88%23) `360.9K 🔥` `NEW`
1. [Anthropic公布AI生物学猜想](https://s.weibo.com/weibo?q=%23Anthropic%E5%85%AC%E5%B8%83AI%E7%94%9F%E7%89%A9%E5%AD%A6%E7%8C%9C%E6%83%B3%23) `359.4K 🔥` `NEW`
1. [央企高管和准女婿内幕交易赚10万获刑](https://s.weibo.com/weibo?q=%23%E5%A4%AE%E4%BC%81%E9%AB%98%E7%AE%A1%E5%92%8C%E5%87%86%E5%A5%B3%E5%A9%BF%E5%86%85%E5%B9%95%E4%BA%A4%E6%98%93%E8%B5%9A10%E4%B8%87%E8%8E%B7%E5%88%91%23) `357.3K 🔥` `NEW`
1. [90后独生子如何面对父母同时患癌](https://s.weibo.com/weibo?q=%2390%E5%90%8E%E7%8B%AC%E7%94%9F%E5%AD%90%E5%A6%82%E4%BD%95%E9%9D%A2%E5%AF%B9%E7%88%B6%E6%AF%8D%E5%90%8C%E6%97%B6%E6%82%A3%E7%99%8C%23) `354.1K 🔥` `NEW`
1. [哈尔滨病猪宰销风波已波及多产业](https://s.weibo.com/weibo?q=%23%E5%93%88%E5%B0%94%E6%BB%A8%E7%97%85%E7%8C%AA%E5%AE%B0%E9%94%80%E9%A3%8E%E6%B3%A2%E5%B7%B2%E6%B3%A2%E5%8F%8A%E5%A4%9A%E4%BA%A7%E4%B8%9A%23) `349.3K 🔥` `NEW`
1. [LGD 团结](https://s.weibo.com/weibo?q=%23LGD%20%E5%9B%A2%E7%BB%93%23) `349.1K 🔥` `NEW`
1. [男子发现妻子流血不施救任其死亡](https://s.weibo.com/weibo?q=%23%E7%94%B7%E5%AD%90%E5%8F%91%E7%8E%B0%E5%A6%BB%E5%AD%90%E6%B5%81%E8%A1%80%E4%B8%8D%E6%96%BD%E6%95%91%E4%BB%BB%E5%85%B6%E6%AD%BB%E4%BA%A1%23) `292.7K 🔥` `NEW`
1. [王一博12月第三个顶级代言](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E4%B8%80%E5%8D%9A12%E6%9C%88%E7%AC%AC%E4%B8%89%E4%B8%AA%E9%A1%B6%E7%BA%A7%E4%BB%A3%E8%A8%80%23) `290.6K 🔥` `NEW`
1. [人民日报谈百万捐款实为1毛](https://s.weibo.com/weibo?q=%23%E4%BA%BA%E6%B0%91%E6%97%A5%E6%8A%A5%E8%B0%88%E7%99%BE%E4%B8%87%E6%8D%90%E6%AC%BE%E5%AE%9E%E4%B8%BA1%E6%AF%9B%23) `276.6K 🔥` `NEW`
1. [许飞费加罗男士高定封面](https://s.weibo.com/weibo?q=%23%E8%AE%B8%E9%A3%9E%E8%B4%B9%E5%8A%A0%E7%BD%97%E7%94%B7%E5%A3%AB%E9%AB%98%E5%AE%9A%E5%B0%81%E9%9D%A2%23) `246.7K 🔥` `NEW`
1. [A股](https://s.weibo.com/weibo?q=%23A%E8%82%A1%23) `245.6K 🔥` `NEW`
1. [年轻人开始流行恰到好处的周五](https://s.weibo.com/weibo?q=%23%E5%B9%B4%E8%BD%BB%E4%BA%BA%E5%BC%80%E5%A7%8B%E6%B5%81%E8%A1%8C%E6%81%B0%E5%88%B0%E5%A5%BD%E5%A4%84%E7%9A%84%E5%91%A8%E4%BA%94%23) `241.6K 🔥` `NEW`
1. [完全没看到左边是毛林林](https://s.weibo.com/weibo?q=%23%E5%AE%8C%E5%85%A8%E6%B2%A1%E7%9C%8B%E5%88%B0%E5%B7%A6%E8%BE%B9%E6%98%AF%E6%AF%9B%E6%9E%97%E6%9E%97%23) `237.4K 🔥` `NEW`
1. [大学生举报暗黑外卖吃后上吐下泻](https://s.weibo.com/weibo?q=%23%E5%A4%A7%E5%AD%A6%E7%94%9F%E4%B8%BE%E6%8A%A5%E6%9A%97%E9%BB%91%E5%A4%96%E5%8D%96%E5%90%83%E5%90%8E%E4%B8%8A%E5%90%90%E4%B8%8B%E6%B3%BB%23) `232.3K 🔥` `NEW`
1. [张靓颖唐恬双王联动](https://s.weibo.com/weibo?q=%23%E5%BC%A0%E9%9D%93%E9%A2%96%E5%94%90%E6%81%AC%E5%8F%8C%E7%8E%8B%E8%81%94%E5%8A%A8%23) `230.1K 🔥` `NEW`
1. [iG官宣TheShy续约](https://s.weibo.com/weibo?q=%23iG%E5%AE%98%E5%AE%A3TheShy%E7%BB%AD%E7%BA%A6%23) `225.9K 🔥` `NEW`
1. [纯稚](https://s.weibo.com/weibo?q=%23%E7%BA%AF%E7%A8%9A%23) `224.1K 🔥` `NEW`
1. [童家堡老王报案](https://s.weibo.com/weibo?q=%23%E7%AB%A5%E5%AE%B6%E5%A0%A1%E8%80%81%E7%8E%8B%E6%8A%A5%E6%A1%88%23) `221.4K 🔥` `NEW`
1. [青稚专门搜什么是大男子主义](https://s.weibo.com/weibo?q=%23%E9%9D%92%E7%A8%9A%E4%B8%93%E9%97%A8%E6%90%9C%E4%BB%80%E4%B9%88%E6%98%AF%E5%A4%A7%E7%94%B7%E5%AD%90%E4%B8%BB%E4%B9%89%23) `217.9K 🔥` `NEW`
1. [2026车里的第三排使用率高吗](https://s.weibo.com/weibo?q=%232026%E8%BD%A6%E9%87%8C%E7%9A%84%E7%AC%AC%E4%B8%89%E6%8E%92%E4%BD%BF%E7%94%A8%E7%8E%87%E9%AB%98%E5%90%97%23) `207.5K 🔥` `NEW`
1. [神图单发我先来交一张](https://s.weibo.com/weibo?q=%23%E7%A5%9E%E5%9B%BE%E5%8D%95%E5%8F%91%E6%88%91%E5%85%88%E6%9D%A5%E4%BA%A4%E4%B8%80%E5%BC%A0%23) `206.3K 🔥` `NEW`
1. [诛仙](https://s.weibo.com/weibo?q=%23%E8%AF%9B%E4%BB%99%23) `205.7K 🔥` `NEW`
1. [许飞费加罗销量](https://s.weibo.com/weibo?q=%23%E8%AE%B8%E9%A3%9E%E8%B4%B9%E5%8A%A0%E7%BD%97%E9%94%80%E9%87%8F%23) `204.0K 🔥` `NEW`
1. [剖腹产签字时在同意书上多写一句](https://s.weibo.com/weibo?q=%23%E5%89%96%E8%85%B9%E4%BA%A7%E7%AD%BE%E5%AD%97%E6%97%B6%E5%9C%A8%E5%90%8C%E6%84%8F%E4%B9%A6%E4%B8%8A%E5%A4%9A%E5%86%99%E4%B8%80%E5%8F%A5%23) `178.9K 🔥` `NEW`
1. [沈月后会友期路透](https://s.weibo.com/weibo?q=%23%E6%B2%88%E6%9C%88%E5%90%8E%E4%BC%9A%E5%8F%8B%E6%9C%9F%E8%B7%AF%E9%80%8F%23) `178.5K 🔥` `NEW`
1. [江苏暴雪升级成大暴雪](https://s.weibo.com/weibo?q=%23%E6%B1%9F%E8%8B%8F%E6%9A%B4%E9%9B%AA%E5%8D%87%E7%BA%A7%E6%88%90%E5%A4%A7%E6%9A%B4%E9%9B%AA%23) `178.1K 🔥` `NEW`
1. [向太说香港老钱的守财之道就是信托](https://s.weibo.com/weibo?q=%23%E5%90%91%E5%A4%AA%E8%AF%B4%E9%A6%99%E6%B8%AF%E8%80%81%E9%92%B1%E7%9A%84%E5%AE%88%E8%B4%A2%E4%B9%8B%E9%81%93%E5%B0%B1%E6%98%AF%E4%BF%A1%E6%89%98%23) `168.0K 🔥` `NEW`
1. [白小纯的朋友只是玩伴](https://s.weibo.com/weibo?q=%23%E7%99%BD%E5%B0%8F%E7%BA%AF%E7%9A%84%E6%9C%8B%E5%8F%8B%E5%8F%AA%E6%98%AF%E7%8E%A9%E4%BC%B4%23) `157.8K 🔥` `NEW`
1. [暮光之城全系列定档](https://s.weibo.com/weibo?q=%23%E6%9A%AE%E5%85%89%E4%B9%8B%E5%9F%8E%E5%85%A8%E7%B3%BB%E5%88%97%E5%AE%9A%E6%A1%A3%23) `153.9K 🔥` `NEW`
1. [深圳海边泥巴可能上生物教科书](https://s.weibo.com/weibo?q=%23%E6%B7%B1%E5%9C%B3%E6%B5%B7%E8%BE%B9%E6%B3%A5%E5%B7%B4%E5%8F%AF%E8%83%BD%E4%B8%8A%E7%94%9F%E7%89%A9%E6%95%99%E7%A7%91%E4%B9%A6%23) `153.5K 🔥` `NEW`
1. [字节TikTok被欧盟罚137亿](https://s.weibo.com/weibo?q=%23%E5%AD%97%E8%8A%82TikTok%E8%A2%AB%E6%AC%A7%E7%9B%9F%E7%BD%9A137%E4%BA%BF%23) `369.4K 🔥`
1. [王大陆说我在北京挺好的](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E5%A4%A7%E9%99%86%E8%AF%B4%E6%88%91%E5%9C%A8%E5%8C%97%E4%BA%AC%E6%8C%BA%E5%A5%BD%E7%9A%84%23) `172.8K 🔥` `-60%`

Updated at 2026-12-18 15:15:00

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
