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

1. [近十年真爆剧仅15部](https://s.weibo.com/weibo?q=%23%E8%BF%91%E5%8D%81%E5%B9%B4%E7%9C%9F%E7%88%86%E5%89%A7%E4%BB%8515%E9%83%A8%23) `1.2M 🔥` `NEW`
1. [孙颖莎回应把桥本帆乃香打哭](https://s.weibo.com/weibo?q=%23%E5%AD%99%E9%A2%96%E8%8E%8E%E5%9B%9E%E5%BA%94%E6%8A%8A%E6%A1%A5%E6%9C%AC%E5%B8%86%E4%B9%83%E9%A6%99%E6%89%93%E5%93%AD%23) `821.4K 🔥` `NEW`
1. [中国经济主动背后的三大趋势](https://s.weibo.com/weibo?q=%23%E4%B8%AD%E5%9B%BD%E7%BB%8F%E6%B5%8E%E4%B8%BB%E5%8A%A8%E8%83%8C%E5%90%8E%E7%9A%84%E4%B8%89%E5%A4%A7%E8%B6%8B%E5%8A%BF%23) `693.0K 🔥` `NEW`
1. [金价60多年来罕见大跌](https://s.weibo.com/weibo?q=%23%E9%87%91%E4%BB%B760%E5%A4%9A%E5%B9%B4%E6%9D%A5%E7%BD%95%E8%A7%81%E5%A4%A7%E8%B7%8C%23) `527.2K 🔥` `NEW`
1. [付费AI短剧](https://s.weibo.com/weibo?q=%23%E4%BB%98%E8%B4%B9AI%E7%9F%AD%E5%89%A7%23) `425.6K 🔥` `NEW`
1. [王楚钦vs邱党](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E6%A5%9A%E9%92%A6vs%E9%82%B1%E5%85%9A%23) `314.1K 🔥` `NEW`
1. [王楚然吓胡先煦受惊的是沈腾](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E6%A5%9A%E7%84%B6%E5%90%93%E8%83%A1%E5%85%88%E7%85%A6%E5%8F%97%E6%83%8A%E7%9A%84%E6%98%AF%E6%B2%88%E8%85%BE%23) `310.2K 🔥` `NEW`
1. [四级答案](https://s.weibo.com/weibo?q=%23%E5%9B%9B%E7%BA%A7%E7%AD%94%E6%A1%88%23) `284.1K 🔥` `NEW`
1. [GPT6.3 清明上河图](https://s.weibo.com/weibo?q=%23GPT6.3%20%E6%B8%85%E6%98%8E%E4%B8%8A%E6%B2%B3%E5%9B%BE%23) `282.6K 🔥` `NEW`
1. [四级翻译](https://s.weibo.com/weibo?q=%23%E5%9B%9B%E7%BA%A7%E7%BF%BB%E8%AF%91%23) `278.1K 🔥` `NEW`
1. [霍启山娜然婚礼酒会](https://s.weibo.com/weibo?q=%23%E9%9C%8D%E5%90%AF%E5%B1%B1%E5%A8%9C%E7%84%B6%E5%A9%9A%E7%A4%BC%E9%85%92%E4%BC%9A%23) `270.1K 🔥` `NEW`
1. [婚礼前两天霍启山继祖母去世](https://s.weibo.com/weibo?q=%23%E5%A9%9A%E7%A4%BC%E5%89%8D%E4%B8%A4%E5%A4%A9%E9%9C%8D%E5%90%AF%E5%B1%B1%E7%BB%A7%E7%A5%96%E6%AF%8D%E5%8E%BB%E4%B8%96%23) `267.6K 🔥` `NEW`
1. [李佳琦吐槽脆皮捏捏太贵](https://s.weibo.com/weibo?q=%23%E6%9D%8E%E4%BD%B3%E7%90%A6%E5%90%90%E6%A7%BD%E8%84%86%E7%9A%AE%E6%8D%8F%E6%8D%8F%E5%A4%AA%E8%B4%B5%23) `262.0K 🔥` `NEW`
1. [佛山音乐节](https://s.weibo.com/weibo?q=%23%E4%BD%9B%E5%B1%B1%E9%9F%B3%E4%B9%90%E8%8A%82%23) `255.8K 🔥` `NEW`
1. [梁杰财儿子赴美前仍不知父亲死讯](https://s.weibo.com/weibo?q=%23%E6%A2%81%E6%9D%B0%E8%B4%A2%E5%84%BF%E5%AD%90%E8%B5%B4%E7%BE%8E%E5%89%8D%E4%BB%8D%E4%B8%8D%E7%9F%A5%E7%88%B6%E4%BA%B2%E6%AD%BB%E8%AE%AF%23) `248.1K 🔥` `NEW`
1. [冯小刚 你也没面子我也没面子](https://s.weibo.com/weibo?q=%23%E5%86%AF%E5%B0%8F%E5%88%9A%20%E4%BD%A0%E4%B9%9F%E6%B2%A1%E9%9D%A2%E5%AD%90%E6%88%91%E4%B9%9F%E6%B2%A1%E9%9D%A2%E5%AD%90%23) `240.8K 🔥` `NEW`
1. [影视圈伪造公函乱象引行业反思](https://s.weibo.com/weibo?q=%23%E5%BD%B1%E8%A7%86%E5%9C%88%E4%BC%AA%E9%80%A0%E5%85%AC%E5%87%BD%E4%B9%B1%E8%B1%A1%E5%BC%95%E8%A1%8C%E4%B8%9A%E5%8F%8D%E6%80%9D%23) `240.2K 🔥` `NEW`
1. [黄景瑜听王楚然唱歌表情](https://s.weibo.com/weibo?q=%23%E9%BB%84%E6%99%AF%E7%91%9C%E5%90%AC%E7%8E%8B%E6%A5%9A%E7%84%B6%E5%94%B1%E6%AD%8C%E8%A1%A8%E6%83%85%23) `236.6K 🔥` `NEW`
1. [网传时代峰峻员工倒卖白金奖牌](https://s.weibo.com/weibo?q=%23%E7%BD%91%E4%BC%A0%E6%97%B6%E4%BB%A3%E5%B3%B0%E5%B3%BB%E5%91%98%E5%B7%A5%E5%80%92%E5%8D%96%E7%99%BD%E9%87%91%E5%A5%96%E7%89%8C%23) `223.1K 🔥` `NEW`
1. [狂徒末路](https://s.weibo.com/weibo?q=%23%E7%8B%82%E5%BE%92%E6%9C%AB%E8%B7%AF%23) `217.9K 🔥` `NEW`
1. [马嘉祺宋亚轩身高差](https://s.weibo.com/weibo?q=%23%E9%A9%AC%E5%98%89%E7%A5%BA%E5%AE%8B%E4%BA%9A%E8%BD%A9%E8%BA%AB%E9%AB%98%E5%B7%AE%23) `211.7K 🔥` `NEW`
1. [谷江山隐婚养女友粉遭反噬](https://s.weibo.com/weibo?q=%23%E8%B0%B7%E6%B1%9F%E5%B1%B1%E9%9A%90%E5%A9%9A%E5%85%BB%E5%A5%B3%E5%8F%8B%E7%B2%89%E9%81%AD%E5%8F%8D%E5%99%AC%23) `201.2K 🔥` `NEW`
1. [王橹杰 我的蛇根本不亲人](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E6%A9%B9%E6%9D%B0%20%E6%88%91%E7%9A%84%E8%9B%87%E6%A0%B9%E6%9C%AC%E4%B8%8D%E4%BA%B2%E4%BA%BA%23) `199.4K 🔥` `NEW`
1. [成为医生的意义在此刻具象化了](https://s.weibo.com/weibo?q=%23%E6%88%90%E4%B8%BA%E5%8C%BB%E7%94%9F%E7%9A%84%E6%84%8F%E4%B9%89%E5%9C%A8%E6%AD%A4%E5%88%BB%E5%85%B7%E8%B1%A1%E5%8C%96%E4%BA%86%23) `196.2K 🔥` `NEW`
1. [孟子义回应身体状况](https://s.weibo.com/weibo?q=%23%E5%AD%9F%E5%AD%90%E4%B9%89%E5%9B%9E%E5%BA%94%E8%BA%AB%E4%BD%93%E7%8A%B6%E5%86%B5%23) `178.8K 🔥` `NEW`
1. [马嘉祺严浩翔手型差](https://s.weibo.com/weibo?q=%23%E9%A9%AC%E5%98%89%E7%A5%BA%E4%B8%A5%E6%B5%A9%E7%BF%94%E6%89%8B%E5%9E%8B%E5%B7%AE%23) `178.6K 🔥` `NEW`
1. [孙颖莎说打完桥本有点累](https://s.weibo.com/weibo?q=%23%E5%AD%99%E9%A2%96%E8%8E%8E%E8%AF%B4%E6%89%93%E5%AE%8C%E6%A1%A5%E6%9C%AC%E6%9C%89%E7%82%B9%E7%B4%AF%23) `176.1K 🔥` `NEW`
1. [梁杰财儿子不会出席追思会](https://s.weibo.com/weibo?q=%23%E6%A2%81%E6%9D%B0%E8%B4%A2%E5%84%BF%E5%AD%90%E4%B8%8D%E4%BC%9A%E5%87%BA%E5%B8%AD%E8%BF%BD%E6%80%9D%E4%BC%9A%23) `170.3K 🔥` `NEW`
1. [孙颖莎桥本帆乃香打出爆分局](https://s.weibo.com/weibo?q=%23%E5%AD%99%E9%A2%96%E8%8E%8E%E6%A1%A5%E6%9C%AC%E5%B8%86%E4%B9%83%E9%A6%99%E6%89%93%E5%87%BA%E7%88%86%E5%88%86%E5%B1%80%23) `169.9K 🔥` `NEW`
1. [胡先煦质问网友](https://s.weibo.com/weibo?q=%23%E8%83%A1%E5%85%88%E7%85%A6%E8%B4%A8%E9%97%AE%E7%BD%91%E5%8F%8B%23) `159.3K 🔥` `NEW`
1. [白小纯期待一下金发限定的我](https://s.weibo.com/weibo?q=%23%E7%99%BD%E5%B0%8F%E7%BA%AF%E6%9C%9F%E5%BE%85%E4%B8%80%E4%B8%8B%E9%87%91%E5%8F%91%E9%99%90%E5%AE%9A%E7%9A%84%E6%88%91%23) `158.6K 🔥` `NEW`
1. [律师谈剧组伪造文件违规调用警力](https://s.weibo.com/weibo?q=%23%E5%BE%8B%E5%B8%88%E8%B0%88%E5%89%A7%E7%BB%84%E4%BC%AA%E9%80%A0%E6%96%87%E4%BB%B6%E8%BF%9D%E8%A7%84%E8%B0%83%E7%94%A8%E8%AD%A6%E5%8A%9B%23) `157.9K 🔥` `NEW`
1. [张婧仪在南法过无所事事的夏天](https://s.weibo.com/weibo?q=%23%E5%BC%A0%E5%A9%A7%E4%BB%AA%E5%9C%A8%E5%8D%97%E6%B3%95%E8%BF%87%E6%97%A0%E6%89%80%E4%BA%8B%E4%BA%8B%E7%9A%84%E5%A4%8F%E5%A4%A9%23) `156.7K 🔥` `NEW`
1. [许飞银河左岸音乐节取消](https://s.weibo.com/weibo?q=%23%E8%AE%B8%E9%A3%9E%E9%93%B6%E6%B2%B3%E5%B7%A6%E5%B2%B8%E9%9F%B3%E4%B9%90%E8%8A%82%E5%8F%96%E6%B6%88%23) `154.3K 🔥` `NEW`
1. [2027居民医保个人缴费标准400元](https://s.weibo.com/weibo?q=%232027%E5%B1%85%E6%B0%91%E5%8C%BB%E4%BF%9D%E4%B8%AA%E4%BA%BA%E7%BC%B4%E8%B4%B9%E6%A0%87%E5%87%86400%E5%85%83%23) `153.3K 🔥` `NEW`
1. [淡水鱼生 肝吸虫](https://s.weibo.com/weibo?q=%23%E6%B7%A1%E6%B0%B4%E9%B1%BC%E7%94%9F%20%E8%82%9D%E5%90%B8%E8%99%AB%23) `152.6K 🔥` `NEW`
1. [特朗普私人度假村何以成G20主会场](https://s.weibo.com/weibo?q=%23%E7%89%B9%E6%9C%97%E6%99%AE%E7%A7%81%E4%BA%BA%E5%BA%A6%E5%81%87%E6%9D%91%E4%BD%95%E4%BB%A5%E6%88%90G20%E4%B8%BB%E4%BC%9A%E5%9C%BA%23) `152.5K 🔥` `NEW`
1. [河南鹅毛大雪满天白](https://s.weibo.com/weibo?q=%23%E6%B2%B3%E5%8D%97%E9%B9%85%E6%AF%9B%E5%A4%A7%E9%9B%AA%E6%BB%A1%E5%A4%A9%E7%99%BD%23) `152.0K 🔥` `NEW`
1. [三名嫌犯残忍杀害梁杰财前在做什么](https://s.weibo.com/weibo?q=%23%E4%B8%89%E5%90%8D%E5%AB%8C%E7%8A%AF%E6%AE%8B%E5%BF%8D%E6%9D%80%E5%AE%B3%E6%A2%81%E6%9D%B0%E8%B4%A2%E5%89%8D%E5%9C%A8%E5%81%9A%E4%BB%80%E4%B9%88%23) `151.5K 🔥` `NEW`
1. [王俊凯看自己演唱会电影](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E4%BF%8A%E5%87%AF%E7%9C%8B%E8%87%AA%E5%B7%B1%E6%BC%94%E5%94%B1%E4%BC%9A%E7%94%B5%E5%BD%B1%23) `151.2K 🔥` `NEW`
1. [湖南卫视跨年晚会阵容](https://s.weibo.com/weibo?q=%23%E6%B9%96%E5%8D%97%E5%8D%AB%E8%A7%86%E8%B7%A8%E5%B9%B4%E6%99%9A%E4%BC%9A%E9%98%B5%E5%AE%B9%23) `150.8K 🔥` `NEW`
1. [金价仍有10%下降空间](https://s.weibo.com/weibo?q=%23%E9%87%91%E4%BB%B7%E4%BB%8D%E6%9C%8910%25%E4%B8%8B%E9%99%8D%E7%A9%BA%E9%97%B4%23) `150.2K 🔥` `NEW`
1. [时代峰峻回复王橹杰粉丝](https://s.weibo.com/weibo?q=%23%E6%97%B6%E4%BB%A3%E5%B3%B0%E5%B3%BB%E5%9B%9E%E5%A4%8D%E7%8E%8B%E6%A9%B9%E6%9D%B0%E7%B2%89%E4%B8%9D%23) `149.8K 🔥` `NEW`
1. [四六级](https://s.weibo.com/weibo?q=%23%E5%9B%9B%E5%85%AD%E7%BA%A7%23) `149.7K 🔥` `NEW`
1. [王楚钦回应胜邱党晋级](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E6%A5%9A%E9%92%A6%E5%9B%9E%E5%BA%94%E8%83%9C%E9%82%B1%E5%85%9A%E6%99%8B%E7%BA%A7%23) `148.9K 🔥` `NEW`
1. [河南迎暴雪大暴雪非必要别出门](https://s.weibo.com/weibo?q=%23%E6%B2%B3%E5%8D%97%E8%BF%8E%E6%9A%B4%E9%9B%AA%E5%A4%A7%E6%9A%B4%E9%9B%AA%E9%9D%9E%E5%BF%85%E8%A6%81%E5%88%AB%E5%87%BA%E9%97%A8%23) `148.6K 🔥` `NEW`
1. [章子怡于适拍的周冬雨](https://s.weibo.com/weibo?q=%23%E7%AB%A0%E5%AD%90%E6%80%A1%E4%BA%8E%E9%80%82%E6%8B%8D%E7%9A%84%E5%91%A8%E5%86%AC%E9%9B%A8%23) `148.3K 🔥` `NEW`
1. [孙颖莎4比1桥本帆乃香晋级四强](https://s.weibo.com/weibo?q=%23%E5%AD%99%E9%A2%96%E8%8E%8E4%E6%AF%941%E6%A1%A5%E6%9C%AC%E5%B8%86%E4%B9%83%E9%A6%99%E6%99%8B%E7%BA%A7%E5%9B%9B%E5%BC%BA%23) `147.7K 🔥` `NEW`
1. [第一个反对奶茶店苹果糖的人真好](https://s.weibo.com/weibo?q=%23%E7%AC%AC%E4%B8%80%E4%B8%AA%E5%8F%8D%E5%AF%B9%E5%A5%B6%E8%8C%B6%E5%BA%97%E8%8B%B9%E6%9E%9C%E7%B3%96%E7%9A%84%E4%BA%BA%E7%9C%9F%E5%A5%BD%23) `147.3K 🔥` `NEW`
1. [华为今年营收有望首次突破万亿元](https://s.weibo.com/weibo?q=%23%E5%8D%8E%E4%B8%BA%E4%BB%8A%E5%B9%B4%E8%90%A5%E6%94%B6%E6%9C%89%E6%9C%9B%E9%A6%96%E6%AC%A1%E7%AA%81%E7%A0%B4%E4%B8%87%E4%BA%BF%E5%85%83%23) `147.1K 🔥` `NEW`

Updated at 2026-12-12 16:42:14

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
