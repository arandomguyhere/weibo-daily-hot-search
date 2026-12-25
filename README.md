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

1. [警方通报许某某高坠死亡](https://s.weibo.com/weibo?q=%23%E8%AD%A6%E6%96%B9%E9%80%9A%E6%8A%A5%E8%AE%B8%E6%9F%90%E6%9F%90%E9%AB%98%E5%9D%A0%E6%AD%BB%E4%BA%A1%23) `2.7M 🔥` `NEW`
1. [人民日报评上海打车新规](https://s.weibo.com/weibo?q=%23%E4%BA%BA%E6%B0%91%E6%97%A5%E6%8A%A5%E8%AF%84%E4%B8%8A%E6%B5%B7%E6%89%93%E8%BD%A6%E6%96%B0%E8%A7%84%23) `1.0M 🔥` `NEW`
1. [英国首相称希望学习中国](https://s.weibo.com/weibo?q=%23%E8%8B%B1%E5%9B%BD%E9%A6%96%E7%9B%B8%E7%A7%B0%E5%B8%8C%E6%9C%9B%E5%AD%A6%E4%B9%A0%E4%B8%AD%E5%9B%BD%23) `823.4K 🔥` `NEW`
1. [我家门前贾鲁河](https://s.weibo.com/weibo?q=%23%E6%88%91%E5%AE%B6%E9%97%A8%E5%89%8D%E8%B4%BE%E9%B2%81%E6%B2%B3%23) `621.8K 🔥` `NEW`
1. [金晨曾回应庆余年2叶灵儿换角事件](https://s.weibo.com/weibo?q=%23%E9%87%91%E6%99%A8%E6%9B%BE%E5%9B%9E%E5%BA%94%E5%BA%86%E4%BD%99%E5%B9%B42%E5%8F%B6%E7%81%B5%E5%84%BF%E6%8D%A2%E8%A7%92%E4%BA%8B%E4%BB%B6%23) `611.2K 🔥` `NEW`
1. [后会友期 芒果赚翻了](https://s.weibo.com/weibo?q=%23%E5%90%8E%E4%BC%9A%E5%8F%8B%E6%9C%9F%20%E8%8A%92%E6%9E%9C%E8%B5%9A%E7%BF%BB%E4%BA%86%23) `433.0K 🔥` `NEW`
1. [保洁大叔直播包饺子赞助超一年工资](https://s.weibo.com/weibo?q=%23%E4%BF%9D%E6%B4%81%E5%A4%A7%E5%8F%94%E7%9B%B4%E6%92%AD%E5%8C%85%E9%A5%BA%E5%AD%90%E8%B5%9E%E5%8A%A9%E8%B6%85%E4%B8%80%E5%B9%B4%E5%B7%A5%E8%B5%84%23) `432.8K 🔥` `NEW`
1. [王俊凯劲仔新年直播](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E4%BF%8A%E5%87%AF%E5%8A%B2%E4%BB%94%E6%96%B0%E5%B9%B4%E7%9B%B4%E6%92%AD%23) `432.2K 🔥` `NEW`
1. [第一批严重依赖AI者已经出现了](https://s.weibo.com/weibo?q=%23%E7%AC%AC%E4%B8%80%E6%89%B9%E4%B8%A5%E9%87%8D%E4%BE%9D%E8%B5%96AI%E8%80%85%E5%B7%B2%E7%BB%8F%E5%87%BA%E7%8E%B0%E4%BA%86%23) `431.5K 🔥` `NEW`
1. [韩国人为何爱生娃了](https://s.weibo.com/weibo?q=%23%E9%9F%A9%E5%9B%BD%E4%BA%BA%E4%B8%BA%E4%BD%95%E7%88%B1%E7%94%9F%E5%A8%83%E4%BA%86%23) `430.0K 🔥` `NEW`
1. [前大厂CEO谈员工用AI写年终总结](https://s.weibo.com/weibo?q=%23%E5%89%8D%E5%A4%A7%E5%8E%82CEO%E8%B0%88%E5%91%98%E5%B7%A5%E7%94%A8AI%E5%86%99%E5%B9%B4%E7%BB%88%E6%80%BB%E7%BB%93%23) `428.9K 🔥` `NEW`
1. [广东人在零下36度漠河扎帐篷露营](https://s.weibo.com/weibo?q=%23%E5%B9%BF%E4%B8%9C%E4%BA%BA%E5%9C%A8%E9%9B%B6%E4%B8%8B36%E5%BA%A6%E6%BC%A0%E6%B2%B3%E6%89%8E%E5%B8%90%E7%AF%B7%E9%9C%B2%E8%90%A5%23) `427.0K 🔥` `NEW`
1. [认不出张佳宁了](https://s.weibo.com/weibo?q=%23%E8%AE%A4%E4%B8%8D%E5%87%BA%E5%BC%A0%E4%BD%B3%E5%AE%81%E4%BA%86%23) `426.3K 🔥` `NEW`
1. [金晨 工作人员](https://s.weibo.com/weibo?q=%23%E9%87%91%E6%99%A8%20%E5%B7%A5%E4%BD%9C%E4%BA%BA%E5%91%98%23) `424.3K 🔥` `NEW`
1. [章子怡芭莎封面被吐槽像网红](https://s.weibo.com/weibo?q=%23%E7%AB%A0%E5%AD%90%E6%80%A1%E8%8A%AD%E8%8E%8E%E5%B0%81%E9%9D%A2%E8%A2%AB%E5%90%90%E6%A7%BD%E5%83%8F%E7%BD%91%E7%BA%A2%23) `424.1K 🔥` `NEW`
1. [月薪5000未来年收入100万](https://s.weibo.com/weibo?q=%23%E6%9C%88%E8%96%AA5000%E6%9C%AA%E6%9D%A5%E5%B9%B4%E6%94%B6%E5%85%A5100%E4%B8%87%23) `422.4K 🔥` `NEW`
1. [黄多多 小孩装大人](https://s.weibo.com/weibo?q=%23%E9%BB%84%E5%A4%9A%E5%A4%9A%20%E5%B0%8F%E5%AD%A9%E8%A3%85%E5%A4%A7%E4%BA%BA%23) `420.6K 🔥` `NEW`
1. [李雪琴跟刘浩存一样瘦](https://s.weibo.com/weibo?q=%23%E6%9D%8E%E9%9B%AA%E7%90%B4%E8%B7%9F%E5%88%98%E6%B5%A9%E5%AD%98%E4%B8%80%E6%A0%B7%E7%98%A6%23) `419.9K 🔥` `NEW`
1. [马天宇回应张萌喊话](https://s.weibo.com/weibo?q=%23%E9%A9%AC%E5%A4%A9%E5%AE%87%E5%9B%9E%E5%BA%94%E5%BC%A0%E8%90%8C%E5%96%8A%E8%AF%9D%23) `419.0K 🔥` `NEW`
1. [白小纯发文](https://s.weibo.com/weibo?q=%23%E7%99%BD%E5%B0%8F%E7%BA%AF%E5%8F%91%E6%96%87%23) `402.5K 🔥` `NEW`
1. [中通被行政约谈](https://s.weibo.com/weibo?q=%23%E4%B8%AD%E9%80%9A%E8%A2%AB%E8%A1%8C%E6%94%BF%E7%BA%A6%E8%B0%88%23) `385.3K 🔥` `NEW`
1. [剧版哈利波特 好看](https://s.weibo.com/weibo?q=%23%E5%89%A7%E7%89%88%E5%93%88%E5%88%A9%E6%B3%A2%E7%89%B9%20%E5%A5%BD%E7%9C%8B%23) `376.5K 🔥` `NEW`
1. [文吉儿到底咋了](https://s.weibo.com/weibo?q=%23%E6%96%87%E5%90%89%E5%84%BF%E5%88%B0%E5%BA%95%E5%92%8B%E4%BA%86%23) `359.5K 🔥` `NEW`
1. [上班后理解微信名用真名了](https://s.weibo.com/weibo?q=%23%E4%B8%8A%E7%8F%AD%E5%90%8E%E7%90%86%E8%A7%A3%E5%BE%AE%E4%BF%A1%E5%90%8D%E7%94%A8%E7%9C%9F%E5%90%8D%E4%BA%86%23) `358.2K 🔥` `NEW`
1. [马天宇六人合照谁被p没了](https://s.weibo.com/weibo?q=%23%E9%A9%AC%E5%A4%A9%E5%AE%87%E5%85%AD%E4%BA%BA%E5%90%88%E7%85%A7%E8%B0%81%E8%A2%ABp%E6%B2%A1%E4%BA%86%23) `312.4K 🔥` `NEW`
1. [王子璇自费三万参加后会友期旅行团](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E5%AD%90%E7%92%87%E8%87%AA%E8%B4%B9%E4%B8%89%E4%B8%87%E5%8F%82%E5%8A%A0%E5%90%8E%E4%BC%9A%E5%8F%8B%E6%9C%9F%E6%97%85%E8%A1%8C%E5%9B%A2%23) `302.5K 🔥` `NEW`
1. [45岁网约车司机被清退](https://s.weibo.com/weibo?q=%2345%E5%B2%81%E7%BD%91%E7%BA%A6%E8%BD%A6%E5%8F%B8%E6%9C%BA%E8%A2%AB%E6%B8%85%E9%80%80%23) `247.4K 🔥` `NEW`
1. [许飞 厉娜](https://s.weibo.com/weibo?q=%23%E8%AE%B8%E9%A3%9E%20%E5%8E%89%E5%A8%9C%23) `241.9K 🔥` `NEW`
1. [赵晓卉又辞职了](https://s.weibo.com/weibo?q=%23%E8%B5%B5%E6%99%93%E5%8D%89%E5%8F%88%E8%BE%9E%E8%81%8C%E4%BA%86%23) `235.5K 🔥` `NEW`
1. [北京移动将关闭境外来电短信](https://s.weibo.com/weibo?q=%23%E5%8C%97%E4%BA%AC%E7%A7%BB%E5%8A%A8%E5%B0%86%E5%85%B3%E9%97%AD%E5%A2%83%E5%A4%96%E6%9D%A5%E7%94%B5%E7%9F%AD%E4%BF%A1%23) `210.7K 🔥` `NEW`
1. [魏无羡买了四千块的白小纯杂志](https://s.weibo.com/weibo?q=%23%E9%AD%8F%E6%97%A0%E7%BE%A1%E4%B9%B0%E4%BA%86%E5%9B%9B%E5%8D%83%E5%9D%97%E7%9A%84%E7%99%BD%E5%B0%8F%E7%BA%AF%E6%9D%82%E5%BF%97%23) `200.4K 🔥` `NEW`
1. [央行就股市发声](https://s.weibo.com/weibo?q=%23%E5%A4%AE%E8%A1%8C%E5%B0%B1%E8%82%A1%E5%B8%82%E5%8F%91%E5%A3%B0%23) `197.9K 🔥` `NEW`
1. [保洁大叔劝年轻人别太浮躁](https://s.weibo.com/weibo?q=%23%E4%BF%9D%E6%B4%81%E5%A4%A7%E5%8F%94%E5%8A%9D%E5%B9%B4%E8%BD%BB%E4%BA%BA%E5%88%AB%E5%A4%AA%E6%B5%AE%E8%BA%81%23) `191.7K 🔥` `NEW`
1. [许飞给厉娜写信 赛级文青的文采](https://s.weibo.com/weibo?q=%23%E8%AE%B8%E9%A3%9E%E7%BB%99%E5%8E%89%E5%A8%9C%E5%86%99%E4%BF%A1%20%E8%B5%9B%E7%BA%A7%E6%96%87%E9%9D%92%E7%9A%84%E6%96%87%E9%87%87%23) `187.2K 🔥` `NEW`
1. [黄多多机场路透引穿搭争议](https://s.weibo.com/weibo?q=%23%E9%BB%84%E5%A4%9A%E5%A4%9A%E6%9C%BA%E5%9C%BA%E8%B7%AF%E9%80%8F%E5%BC%95%E7%A9%BF%E6%90%AD%E4%BA%89%E8%AE%AE%23) `181.2K 🔥` `NEW`
1. [陈可辛说酱园弄怪不了别人](https://s.weibo.com/weibo?q=%23%E9%99%88%E5%8F%AF%E8%BE%9B%E8%AF%B4%E9%85%B1%E5%9B%AD%E5%BC%84%E6%80%AA%E4%B8%8D%E4%BA%86%E5%88%AB%E4%BA%BA%23) `179.8K 🔥` `NEW`
1. [宗师不打职业了](https://s.weibo.com/weibo?q=%23%E5%AE%97%E5%B8%88%E4%B8%8D%E6%89%93%E8%81%8C%E4%B8%9A%E4%BA%86%23) `161.5K 🔥` `NEW`
1. [时代少年团为敖子逸送生日祝福](https://s.weibo.com/weibo?q=%23%E6%97%B6%E4%BB%A3%E5%B0%91%E5%B9%B4%E5%9B%A2%E4%B8%BA%E6%95%96%E5%AD%90%E9%80%B8%E9%80%81%E7%94%9F%E6%97%A5%E7%A5%9D%E7%A6%8F%23) `152.4K 🔥` `NEW`
1. [冯巩卸任民革中央副主席](https://s.weibo.com/weibo?q=%23%E5%86%AF%E5%B7%A9%E5%8D%B8%E4%BB%BB%E6%B0%91%E9%9D%A9%E4%B8%AD%E5%A4%AE%E5%89%AF%E4%B8%BB%E5%B8%AD%23) `134.3K 🔥` `NEW`
1. [哈利姨妈](https://s.weibo.com/weibo?q=%23%E5%93%88%E5%88%A9%E5%A7%A8%E5%A6%88%23) `132.9K 🔥` `NEW`
1. [明日乐园](https://s.weibo.com/weibo?q=%23%E6%98%8E%E6%97%A5%E4%B9%90%E5%9B%AD%23) `110.6K 🔥` `NEW`
1. [斯内普选角](https://s.weibo.com/weibo?q=%23%E6%96%AF%E5%86%85%E6%99%AE%E9%80%89%E8%A7%92%23) `110.5K 🔥` `NEW`
1. [医生一百多斤踩孩子做康复](https://s.weibo.com/weibo?q=%23%E5%8C%BB%E7%94%9F%E4%B8%80%E7%99%BE%E5%A4%9A%E6%96%A4%E8%B8%A9%E5%AD%A9%E5%AD%90%E5%81%9A%E5%BA%B7%E5%A4%8D%23) `109.7K 🔥` `NEW`
1. [律师建议做CT摔亡少年尽快尸检](https://s.weibo.com/weibo?q=%23%E5%BE%8B%E5%B8%88%E5%BB%BA%E8%AE%AE%E5%81%9ACT%E6%91%94%E4%BA%A1%E5%B0%91%E5%B9%B4%E5%B0%BD%E5%BF%AB%E5%B0%B8%E6%A3%80%23) `109.0K 🔥` `NEW`
1. [迪丽热巴白发](https://s.weibo.com/weibo?q=%23%E8%BF%AA%E4%B8%BD%E7%83%AD%E5%B7%B4%E7%99%BD%E5%8F%91%23) `108.8K 🔥` `NEW`
1. [iPhoneDuo2相机模组](https://s.weibo.com/weibo?q=%23iPhoneDuo2%E7%9B%B8%E6%9C%BA%E6%A8%A1%E7%BB%84%23) `105.1K 🔥` `NEW`
1. [郭士强在哈德森球衣退役仪式上致辞](https://s.weibo.com/weibo?q=%23%E9%83%AD%E5%A3%AB%E5%BC%BA%E5%9C%A8%E5%93%88%E5%BE%B7%E6%A3%AE%E7%90%83%E8%A1%A3%E9%80%80%E5%BD%B9%E4%BB%AA%E5%BC%8F%E4%B8%8A%E8%87%B4%E8%BE%9E%23) `105.1K 🔥` `NEW`
1. [汪苏泷演唱会在暗示什么](https://s.weibo.com/weibo?q=%23%E6%B1%AA%E8%8B%8F%E6%B3%B7%E6%BC%94%E5%94%B1%E4%BC%9A%E5%9C%A8%E6%9A%97%E7%A4%BA%E4%BB%80%E4%B9%88%23) `100.4K 🔥` `NEW`
1. [上海网约车租车费涨到7500](https://s.weibo.com/weibo?q=%23%E4%B8%8A%E6%B5%B7%E7%BD%91%E7%BA%A6%E8%BD%A6%E7%A7%9F%E8%BD%A6%E8%B4%B9%E6%B6%A8%E5%88%B07500%23) `92.1K 🔥` `NEW`
1. [杨超越董思成 这糖太甜了](https://s.weibo.com/weibo?q=%23%E6%9D%A8%E8%B6%85%E8%B6%8A%E8%91%A3%E6%80%9D%E6%88%90%20%E8%BF%99%E7%B3%96%E5%A4%AA%E7%94%9C%E4%BA%86%23) `92.1K 🔥` `NEW`
1. [一直以为自己165体检发现158](https://s.weibo.com/weibo?q=%23%E4%B8%80%E7%9B%B4%E4%BB%A5%E4%B8%BA%E8%87%AA%E5%B7%B1165%E4%BD%93%E6%A3%80%E5%8F%91%E7%8E%B0158%23) `86.1K 🔥` `NEW`
1. [多部门谋划出台更多增量政策](https://s.weibo.com/weibo?q=%23%E5%A4%9A%E9%83%A8%E9%97%A8%E8%B0%8B%E5%88%92%E5%87%BA%E5%8F%B0%E6%9B%B4%E5%A4%9A%E5%A2%9E%E9%87%8F%E6%94%BF%E7%AD%96%23) `85.8K 🔥` `NEW`

Updated at 2026-12-25 23:42:34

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
