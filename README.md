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

1. [下载京东JoyAI APP送你去跨晚第一排](https://s.weibo.com/weibo?q=%23%E4%B8%8B%E8%BD%BD%E4%BA%AC%E4%B8%9CJoyAI%20APP%E9%80%81%E4%BD%A0%E5%8E%BB%E8%B7%A8%E6%99%9A%E7%AC%AC%E4%B8%80%E6%8E%92%23) `137.4K 🔥` `NEW`
1. [阿森纳3比2曼联](https://s.weibo.com/weibo?q=%23%E9%98%BF%E6%A3%AE%E7%BA%B33%E6%AF%942%E6%9B%BC%E8%81%94%23) `44.0K 🔥` `NEW`
1. [邻居开地暖我家跟着暖](https://s.weibo.com/weibo?q=%23%E9%82%BB%E5%B1%85%E5%BC%80%E5%9C%B0%E6%9A%96%E6%88%91%E5%AE%B6%E8%B7%9F%E7%9D%80%E6%9A%96%23) `41.2K 🔥` `NEW`
1. [荣誉都是选手自己打出来的](https://s.weibo.com/weibo?q=%23%E8%8D%A3%E8%AA%89%E9%83%BD%E6%98%AF%E9%80%89%E6%89%8B%E8%87%AA%E5%B7%B1%E6%89%93%E5%87%BA%E6%9D%A5%E7%9A%84%23) `39.1K 🔥` `NEW`
1. [领域三冠王](https://s.weibo.com/weibo?q=%23%E9%A2%86%E5%9F%9F%E4%B8%89%E5%86%A0%E7%8E%8B%23) `32.4K 🔥` `NEW`
1. [黑龙江省纪委监委已对5人采取留置措施](https://s.weibo.com/weibo?q=%23%E9%BB%91%E9%BE%99%E6%B1%9F%E7%9C%81%E7%BA%AA%E5%A7%94%E7%9B%91%E5%A7%94%E5%B7%B2%E5%AF%B95%E4%BA%BA%E9%87%87%E5%8F%96%E7%95%99%E7%BD%AE%E6%8E%AA%E6%96%BD%23) `32.1K 🔥` `NEW`
1. [阿森纳球迷担心曼联触底反弹](https://s.weibo.com/weibo?q=%23%E9%98%BF%E6%A3%AE%E7%BA%B3%E7%90%83%E8%BF%B7%E6%8B%85%E5%BF%83%E6%9B%BC%E8%81%94%E8%A7%A6%E5%BA%95%E5%8F%8D%E5%BC%B9%23) `32.0K 🔥` `NEW`
1. [Doran和Kanavi经纪公司发声](https://s.weibo.com/weibo?q=%23Doran%E5%92%8CKanavi%E7%BB%8F%E7%BA%AA%E5%85%AC%E5%8F%B8%E5%8F%91%E5%A3%B0%23) `32.0K 🔥` `NEW`
1. [PEL回应领域事件](https://s.weibo.com/weibo?q=%23PEL%E5%9B%9E%E5%BA%94%E9%A2%86%E5%9F%9F%E4%BA%8B%E4%BB%B6%23) `31.8K 🔥` `NEW`
1. [AG领域直播念不雅ID板子该打向谁](https://s.weibo.com/weibo?q=%23AG%E9%A2%86%E5%9F%9F%E7%9B%B4%E6%92%AD%E5%BF%B5%E4%B8%8D%E9%9B%85ID%E6%9D%BF%E5%AD%90%E8%AF%A5%E6%89%93%E5%90%91%E8%B0%81%23) `31.6K 🔥` `NEW`
1. [佘诗曼母亲去世](https://s.weibo.com/weibo?q=%23%E4%BD%98%E8%AF%97%E6%9B%BC%E6%AF%8D%E4%BA%B2%E5%8E%BB%E4%B8%96%23) `255.5K 🔥`
1. [PEL 领域](https://s.weibo.com/weibo?q=%23PEL%20%E9%A2%86%E5%9F%9F%23) `180.6K 🔥` `-78%`
1. [持续筑牢农业农村发展基础](https://s.weibo.com/weibo?q=%23%E6%8C%81%E7%BB%AD%E7%AD%91%E7%89%A2%E5%86%9C%E4%B8%9A%E5%86%9C%E6%9D%91%E5%8F%91%E5%B1%95%E5%9F%BA%E7%A1%80%23) `145.5K 🔥` `-40%`
1. [沈腾黄景瑜知道自己闯祸了吗](https://s.weibo.com/weibo?q=%23%E6%B2%88%E8%85%BE%E9%BB%84%E6%99%AF%E7%91%9C%E7%9F%A5%E9%81%93%E8%87%AA%E5%B7%B1%E9%97%AF%E7%A5%B8%E4%BA%86%E5%90%97%23) `122.5K 🔥` `-49%`
1. [PEL按闹分配处罚太傲慢](https://s.weibo.com/weibo?q=%23PEL%E6%8C%89%E9%97%B9%E5%88%86%E9%85%8D%E5%A4%84%E7%BD%9A%E5%A4%AA%E5%82%B2%E6%85%A2%23) `94.8K 🔥` `-30%`
1. [林允摔倒台下艺人的反应](https://s.weibo.com/weibo?q=%23%E6%9E%97%E5%85%81%E6%91%94%E5%80%92%E5%8F%B0%E4%B8%8B%E8%89%BA%E4%BA%BA%E7%9A%84%E5%8F%8D%E5%BA%94%23) `93.3K 🔥` `-57%`
1. [87版红楼梦晴雯扮演者去世](https://s.weibo.com/weibo?q=%2387%E7%89%88%E7%BA%A2%E6%A5%BC%E6%A2%A6%E6%99%B4%E9%9B%AF%E6%89%AE%E6%BC%94%E8%80%85%E5%8E%BB%E4%B8%96%23) `93.3K 🔥` `-49%`
1. [花3万多装的楼梯像满地掉头发](https://s.weibo.com/weibo?q=%23%E8%8A%B13%E4%B8%87%E5%A4%9A%E8%A3%85%E7%9A%84%E6%A5%BC%E6%A2%AF%E5%83%8F%E6%BB%A1%E5%9C%B0%E6%8E%89%E5%A4%B4%E5%8F%91%23) `89.7K 🔥` `-33%`
1. [2026星光大赏VIP之星](https://s.weibo.com/weibo?q=%232026%E6%98%9F%E5%85%89%E5%A4%A7%E8%B5%8FVIP%E4%B9%8B%E6%98%9F%23) `67.5K 🔥` `-48%`
1. [过得好本身就得罪人](https://s.weibo.com/weibo?q=%23%E8%BF%87%E5%BE%97%E5%A5%BD%E6%9C%AC%E8%BA%AB%E5%B0%B1%E5%BE%97%E7%BD%AA%E4%BA%BA%23) `63.5K 🔥` `-54%`
1. [孙千走得太好看了](https://s.weibo.com/weibo?q=%23%E5%AD%99%E5%8D%83%E8%B5%B0%E5%BE%97%E5%A4%AA%E5%A5%BD%E7%9C%8B%E4%BA%86%23) `62.1K 🔥` `-53%`
1. [AG领域强硬回应念ID](https://s.weibo.com/weibo?q=%23AG%E9%A2%86%E5%9F%9F%E5%BC%BA%E7%A1%AC%E5%9B%9E%E5%BA%94%E5%BF%B5ID%23) `53.3K 🔥` `-48%`
1. [胡先煦截爆星光小赏](https://s.weibo.com/weibo?q=%23%E8%83%A1%E5%85%88%E7%85%A6%E6%88%AA%E7%88%86%E6%98%9F%E5%85%89%E5%B0%8F%E8%B5%8F%23) `53.3K 🔥` `-61%`
1. [婴儿心脏手术被做肺组织剥离后病逝](https://s.weibo.com/weibo?q=%23%E5%A9%B4%E5%84%BF%E5%BF%83%E8%84%8F%E6%89%8B%E6%9C%AF%E8%A2%AB%E5%81%9A%E8%82%BA%E7%BB%84%E7%BB%87%E5%89%A5%E7%A6%BB%E5%90%8E%E7%97%85%E9%80%9D%23) `53.2K 🔥` `-33%`
1. [十日终焉](https://s.weibo.com/weibo?q=%23%E5%8D%81%E6%97%A5%E7%BB%88%E7%84%89%23) `53.2K 🔥` `-62%`
1. [曼联](https://s.weibo.com/weibo?q=%23%E6%9B%BC%E8%81%94%23) `51.2K 🔥` `-78%`
1. [明星们看王楚然黄景瑜的表情](https://s.weibo.com/weibo?q=%23%E6%98%8E%E6%98%9F%E4%BB%AC%E7%9C%8B%E7%8E%8B%E6%A5%9A%E7%84%B6%E9%BB%84%E6%99%AF%E7%91%9C%E7%9A%84%E8%A1%A8%E6%83%85%23) `47.9K 🔥` `-63%`
1. [自闭症儿子偷玩手机看做饭修驴蹄](https://s.weibo.com/weibo?q=%23%E8%87%AA%E9%97%AD%E7%97%87%E5%84%BF%E5%AD%90%E5%81%B7%E7%8E%A9%E6%89%8B%E6%9C%BA%E7%9C%8B%E5%81%9A%E9%A5%AD%E4%BF%AE%E9%A9%B4%E8%B9%84%23) `42.9K 🔥` `-67%`
1. [许飞不是第一次因为不结尾款被告](https://s.weibo.com/weibo?q=%23%E8%AE%B8%E9%A3%9E%E4%B8%8D%E6%98%AF%E7%AC%AC%E4%B8%80%E6%AC%A1%E5%9B%A0%E4%B8%BA%E4%B8%8D%E7%BB%93%E5%B0%BE%E6%AC%BE%E8%A2%AB%E5%91%8A%23) `41.5K 🔥` `-40%`
1. [知识到不了的地方病毒也到不了](https://s.weibo.com/weibo?q=%23%E7%9F%A5%E8%AF%86%E5%88%B0%E4%B8%8D%E4%BA%86%E7%9A%84%E5%9C%B0%E6%96%B9%E7%97%85%E6%AF%92%E4%B9%9F%E5%88%B0%E4%B8%8D%E4%BA%86%23) `40.6K 🔥` `-62%`
1. [穿袜子和不穿袜子哪种睡觉更香](https://s.weibo.com/weibo?q=%23%E7%A9%BF%E8%A2%9C%E5%AD%90%E5%92%8C%E4%B8%8D%E7%A9%BF%E8%A2%9C%E5%AD%90%E5%93%AA%E7%A7%8D%E7%9D%A1%E8%A7%89%E6%9B%B4%E9%A6%99%23) `40.2K 🔥` `-61%`
1. [张凌赫绷不住了](https://s.weibo.com/weibo?q=%23%E5%BC%A0%E5%87%8C%E8%B5%AB%E7%BB%B7%E4%B8%8D%E4%BD%8F%E4%BA%86%23) `39.9K 🔥` `-69%`
1. [AG领域道歉](https://s.weibo.com/weibo?q=%23AG%E9%A2%86%E5%9F%9F%E9%81%93%E6%AD%89%23) `39.5K 🔥` `-70%`
1. [宫百万](https://s.weibo.com/weibo?q=%23%E5%AE%AB%E7%99%BE%E4%B8%87%23) `37.2K 🔥` `-66%`
1. [考研](https://s.weibo.com/weibo?q=%23%E8%80%83%E7%A0%94%23) `36.2K 🔥` `-72%`
1. [秦牛正威回应冠夫姓](https://s.weibo.com/weibo?q=%23%E7%A7%A6%E7%89%9B%E6%AD%A3%E5%A8%81%E5%9B%9E%E5%BA%94%E5%86%A0%E5%A4%AB%E5%A7%93%23) `34.1K 🔥` `-51%`
1. [阿森纳vs曼联](https://s.weibo.com/weibo?q=%23%E9%98%BF%E6%A3%AE%E7%BA%B3vs%E6%9B%BC%E8%81%94%23) `34.1K 🔥` `-51%`
1. [现在KTV已经不满足于给你放MV了](https://s.weibo.com/weibo?q=%23%E7%8E%B0%E5%9C%A8KTV%E5%B7%B2%E7%BB%8F%E4%B8%8D%E6%BB%A1%E8%B6%B3%E4%BA%8E%E7%BB%99%E4%BD%A0%E6%94%BEMV%E4%BA%86%23) `34.0K 🔥` `-67%`
1. [领域28岁了还能有多少年职业生涯](https://s.weibo.com/weibo?q=%23%E9%A2%86%E5%9F%9F28%E5%B2%81%E4%BA%86%E8%BF%98%E8%83%BD%E6%9C%89%E5%A4%9A%E5%B0%91%E5%B9%B4%E8%81%8C%E4%B8%9A%E7%94%9F%E6%B6%AF%23) `33.9K 🔥` `-65%`
1. [花稚](https://s.weibo.com/weibo?q=%23%E8%8A%B1%E7%A8%9A%23) `32.4K 🔥` `-71%`
1. [樊振东率队德甲11连胜](https://s.weibo.com/weibo?q=%23%E6%A8%8A%E6%8C%AF%E4%B8%9C%E7%8E%87%E9%98%9F%E5%BE%B7%E7%94%B211%E8%BF%9E%E8%83%9C%23) `32.4K 🔥` `-68%`
1. [伞兵说青稚要毁了我啊](https://s.weibo.com/weibo?q=%23%E4%BC%9E%E5%85%B5%E8%AF%B4%E9%9D%92%E7%A8%9A%E8%A6%81%E6%AF%81%E4%BA%86%E6%88%91%E5%95%8A%23) `32.3K 🔥` `-58%`
1. [律师谈AG领域被禁赛](https://s.weibo.com/weibo?q=%23%E5%BE%8B%E5%B8%88%E8%B0%88AG%E9%A2%86%E5%9F%9F%E8%A2%AB%E7%A6%81%E8%B5%9B%23) `32.2K 🔥` `-54%`
1. [白小纯进组了](https://s.weibo.com/weibo?q=%23%E7%99%BD%E5%B0%8F%E7%BA%AF%E8%BF%9B%E7%BB%84%E4%BA%86%23) `32.1K 🔥` `-57%`
1. [关晓彤星光大赏坐第二排](https://s.weibo.com/weibo?q=%23%E5%85%B3%E6%99%93%E5%BD%A4%E6%98%9F%E5%85%89%E5%A4%A7%E8%B5%8F%E5%9D%90%E7%AC%AC%E4%BA%8C%E6%8E%92%23) `31.9K 🔥` `-62%`
1. [把试管婴儿当缺陷非蠢即坏](https://s.weibo.com/weibo?q=%23%E6%8A%8A%E8%AF%95%E7%AE%A1%E5%A9%B4%E5%84%BF%E5%BD%93%E7%BC%BA%E9%99%B7%E9%9D%9E%E8%A0%A2%E5%8D%B3%E5%9D%8F%23) `31.8K 🔥` `-75%`
1. [田曦薇 星光演员](https://s.weibo.com/weibo?q=%23%E7%94%B0%E6%9B%A6%E8%96%87%20%E6%98%9F%E5%85%89%E6%BC%94%E5%91%98%23) `31.7K 🔥` `-73%`
1. [张萌看了白小纯客串告别信](https://s.weibo.com/weibo?q=%23%E5%BC%A0%E8%90%8C%E7%9C%8B%E4%BA%86%E7%99%BD%E5%B0%8F%E7%BA%AF%E5%AE%A2%E4%B8%B2%E5%91%8A%E5%88%AB%E4%BF%A1%23) `31.5K 🔥` `-65%`
1. [伞稚](https://s.weibo.com/weibo?q=%23%E4%BC%9E%E7%A8%9A%23) `31.5K 🔥` `-55%`
1. [年轻人发朋友圈幸福者退让](https://s.weibo.com/weibo?q=%23%E5%B9%B4%E8%BD%BB%E4%BA%BA%E5%8F%91%E6%9C%8B%E5%8F%8B%E5%9C%88%E5%B9%B8%E7%A6%8F%E8%80%85%E9%80%80%E8%AE%A9%23) `31.4K 🔥` `-55%`
1. [特朗普夫人发G20合影高市只露头发](https://s.weibo.com/weibo?q=%23%E7%89%B9%E6%9C%97%E6%99%AE%E5%A4%AB%E4%BA%BA%E5%8F%91G20%E5%90%88%E5%BD%B1%E9%AB%98%E5%B8%82%E5%8F%AA%E9%9C%B2%E5%A4%B4%E5%8F%91%23) `31.3K 🔥` `-77%`

Updated at 2026-12-21 05:56:20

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
