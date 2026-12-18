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

1. [QQ音乐2026年度单曲播放量TOP50](https://s.weibo.com/weibo?q=%23QQ%E9%9F%B3%E4%B9%902026%E5%B9%B4%E5%BA%A6%E5%8D%95%E6%9B%B2%E6%92%AD%E6%94%BE%E9%87%8FTOP50%23) `448.8K 🔥` `NEW`
1. [男子订婚后因是试管婴儿被退婚](https://s.weibo.com/weibo?q=%23%E7%94%B7%E5%AD%90%E8%AE%A2%E5%A9%9A%E5%90%8E%E5%9B%A0%E6%98%AF%E8%AF%95%E7%AE%A1%E5%A9%B4%E5%84%BF%E8%A2%AB%E9%80%80%E5%A9%9A%23) `267.7K 🔥` `NEW`
1. [2027年三农工作怎么干](https://s.weibo.com/weibo?q=%232027%E5%B9%B4%E4%B8%89%E5%86%9C%E5%B7%A5%E4%BD%9C%E6%80%8E%E4%B9%88%E5%B9%B2%23) `194.0K 🔥` `NEW`
1. [suk 青稚白小纯](https://s.weibo.com/weibo?q=%23suk%20%E9%9D%92%E7%A8%9A%E7%99%BD%E5%B0%8F%E7%BA%AF%23) `149.8K 🔥` `NEW`
1. [虞书欣神之十秒](https://s.weibo.com/weibo?q=%23%E8%99%9E%E4%B9%A6%E6%AC%A3%E7%A5%9E%E4%B9%8B%E5%8D%81%E7%A7%92%23) `147.2K 🔥` `NEW`
1. [曝短剧演员赵早儿死因](https://s.weibo.com/weibo?q=%23%E6%9B%9D%E7%9F%AD%E5%89%A7%E6%BC%94%E5%91%98%E8%B5%B5%E6%97%A9%E5%84%BF%E6%AD%BB%E5%9B%A0%23) `141.5K 🔥` `NEW`
1. [格力100小时极寒挑战](https://s.weibo.com/weibo?q=%23%E6%A0%BC%E5%8A%9B100%E5%B0%8F%E6%97%B6%E6%9E%81%E5%AF%92%E6%8C%91%E6%88%98%23) `130.7K 🔥` `NEW`
1. [大多数985高校已本研倒挂](https://s.weibo.com/weibo?q=%23%E5%A4%A7%E5%A4%9A%E6%95%B0985%E9%AB%98%E6%A0%A1%E5%B7%B2%E6%9C%AC%E7%A0%94%E5%80%92%E6%8C%82%23) `122.6K 🔥` `NEW`
1. [在外裤里穿宽松的裤子才会暖和](https://s.weibo.com/weibo?q=%23%E5%9C%A8%E5%A4%96%E8%A3%A4%E9%87%8C%E7%A9%BF%E5%AE%BD%E6%9D%BE%E7%9A%84%E8%A3%A4%E5%AD%90%E6%89%8D%E4%BC%9A%E6%9A%96%E5%92%8C%23) `121.8K 🔥` `NEW`
1. [章莹颖遇害近10年连头发都找不到](https://s.weibo.com/weibo?q=%23%E7%AB%A0%E8%8E%B9%E9%A2%96%E9%81%87%E5%AE%B3%E8%BF%9110%E5%B9%B4%E8%BF%9E%E5%A4%B4%E5%8F%91%E9%83%BD%E6%89%BE%E4%B8%8D%E5%88%B0%23) `120.2K 🔥` `NEW`
1. [日本北海道7.2级地震](https://s.weibo.com/weibo?q=%23%E6%97%A5%E6%9C%AC%E5%8C%97%E6%B5%B7%E9%81%937.2%E7%BA%A7%E5%9C%B0%E9%9C%87%23) `119.0K 🔥` `NEW`
1. [TFBOYS 私下聚会](https://s.weibo.com/weibo?q=%23TFBOYS%20%E7%A7%81%E4%B8%8B%E8%81%9A%E4%BC%9A%23) `118.4K 🔥` `NEW`
1. [黄子韬徐艺洋儿子长这么高了](https://s.weibo.com/weibo?q=%23%E9%BB%84%E5%AD%90%E9%9F%AC%E5%BE%90%E8%89%BA%E6%B4%8B%E5%84%BF%E5%AD%90%E9%95%BF%E8%BF%99%E4%B9%88%E9%AB%98%E4%BA%86%23) `117.0K 🔥` `NEW`
1. [何猷君甲亢哥因C罗相互攀比](https://s.weibo.com/weibo?q=%23%E4%BD%95%E7%8C%B7%E5%90%9B%E7%94%B2%E4%BA%A2%E5%93%A5%E5%9B%A0C%E7%BD%97%E7%9B%B8%E4%BA%92%E6%94%80%E6%AF%94%23) `116.3K 🔥` `NEW`
1. [孔刘宋慧乔新剧半裸镜头](https://s.weibo.com/weibo?q=%23%E5%AD%94%E5%88%98%E5%AE%8B%E6%85%A7%E4%B9%94%E6%96%B0%E5%89%A7%E5%8D%8A%E8%A3%B8%E9%95%9C%E5%A4%B4%23) `111.3K 🔥` `NEW`
1. [高迪公关晒与大美聊天记录](https://s.weibo.com/weibo?q=%23%E9%AB%98%E8%BF%AA%E5%85%AC%E5%85%B3%E6%99%92%E4%B8%8E%E5%A4%A7%E7%BE%8E%E8%81%8A%E5%A4%A9%E8%AE%B0%E5%BD%95%23) `106.3K 🔥` `NEW`
1. [suk说训练像坐牢](https://s.weibo.com/weibo?q=%23suk%E8%AF%B4%E8%AE%AD%E7%BB%83%E5%83%8F%E5%9D%90%E7%89%A2%23) `103.2K 🔥` `NEW`
1. [梁杰财葬礼](https://s.weibo.com/weibo?q=%23%E6%A2%81%E6%9D%B0%E8%B4%A2%E8%91%AC%E7%A4%BC%23) `101.8K 🔥` `NEW`
1. [5年初恋死在30分钟视频里](https://s.weibo.com/weibo?q=%235%E5%B9%B4%E5%88%9D%E6%81%8B%E6%AD%BB%E5%9C%A830%E5%88%86%E9%92%9F%E8%A7%86%E9%A2%91%E9%87%8C%23) `82.3K 🔥` `NEW`
1. [青稚听到白小纯留给青稚的反应](https://s.weibo.com/weibo?q=%23%E9%9D%92%E7%A8%9A%E5%90%AC%E5%88%B0%E7%99%BD%E5%B0%8F%E7%BA%AF%E7%95%99%E7%BB%99%E9%9D%92%E7%A8%9A%E7%9A%84%E5%8F%8D%E5%BA%94%23) `78.7K 🔥` `NEW`
1. [大美怒斥高迪骂她妈](https://s.weibo.com/weibo?q=%23%E5%A4%A7%E7%BE%8E%E6%80%92%E6%96%A5%E9%AB%98%E8%BF%AA%E9%AA%82%E5%A5%B9%E5%A6%88%23) `76.6K 🔥` `NEW`
1. [孔刘宋慧乔床戏](https://s.weibo.com/weibo?q=%23%E5%AD%94%E5%88%98%E5%AE%8B%E6%85%A7%E4%B9%94%E5%BA%8A%E6%88%8F%23) `76.3K 🔥` `NEW`
1. [贷款70万买迈巴赫跑网约车](https://s.weibo.com/weibo?q=%23%E8%B4%B7%E6%AC%BE70%E4%B8%87%E4%B9%B0%E8%BF%88%E5%B7%B4%E8%B5%AB%E8%B7%91%E7%BD%91%E7%BA%A6%E8%BD%A6%23) `75.2K 🔥` `NEW`
1. [周震南真男人](https://s.weibo.com/weibo?q=%23%E5%91%A8%E9%9C%87%E5%8D%97%E7%9C%9F%E7%94%B7%E4%BA%BA%23) `74.1K 🔥` `NEW`
1. [网贷坦白金额只有实际十分之一](https://s.weibo.com/weibo?q=%23%E7%BD%91%E8%B4%B7%E5%9D%A6%E7%99%BD%E9%87%91%E9%A2%9D%E5%8F%AA%E6%9C%89%E5%AE%9E%E9%99%85%E5%8D%81%E5%88%86%E4%B9%8B%E4%B8%80%23) `73.6K 🔥` `NEW`
1. [外交部连发4个严重](https://s.weibo.com/weibo?q=%23%E5%A4%96%E4%BA%A4%E9%83%A8%E8%BF%9E%E5%8F%914%E4%B8%AA%E4%B8%A5%E9%87%8D%23) `72.5K 🔥` `NEW`
1. [朱志鑫是有多贵](https://s.weibo.com/weibo?q=%23%E6%9C%B1%E5%BF%97%E9%91%AB%E6%98%AF%E6%9C%89%E5%A4%9A%E8%B4%B5%23) `71.6K 🔥` `NEW`
1. [917吨猪肉跨三省无人拦](https://s.weibo.com/weibo?q=%23917%E5%90%A8%E7%8C%AA%E8%82%89%E8%B7%A8%E4%B8%89%E7%9C%81%E6%97%A0%E4%BA%BA%E6%8B%A6%23) `71.6K 🔥` `NEW`
1. [俄士兵临终说我爱你妻子吼怎么拿钱](https://s.weibo.com/weibo?q=%23%E4%BF%84%E5%A3%AB%E5%85%B5%E4%B8%B4%E7%BB%88%E8%AF%B4%E6%88%91%E7%88%B1%E4%BD%A0%E5%A6%BB%E5%AD%90%E5%90%BC%E6%80%8E%E4%B9%88%E6%8B%BF%E9%92%B1%23) `71.3K 🔥` `NEW`
1. [章莹颖父亲想到女儿还在垃圾场就愧疚](https://s.weibo.com/weibo?q=%23%E7%AB%A0%E8%8E%B9%E9%A2%96%E7%88%B6%E4%BA%B2%E6%83%B3%E5%88%B0%E5%A5%B3%E5%84%BF%E8%BF%98%E5%9C%A8%E5%9E%83%E5%9C%BE%E5%9C%BA%E5%B0%B1%E6%84%A7%E7%96%9A%23) `68.2K 🔥` `NEW`
1. [日军挖走南京大屠杀泥土建造观音](https://s.weibo.com/weibo?q=%23%E6%97%A5%E5%86%9B%E6%8C%96%E8%B5%B0%E5%8D%97%E4%BA%AC%E5%A4%A7%E5%B1%A0%E6%9D%80%E6%B3%A5%E5%9C%9F%E5%BB%BA%E9%80%A0%E8%A7%82%E9%9F%B3%23) `68.0K 🔥` `NEW`
1. [看易立竞采访电竞小子那段了吗](https://s.weibo.com/weibo?q=%23%E7%9C%8B%E6%98%93%E7%AB%8B%E7%AB%9E%E9%87%87%E8%AE%BF%E7%94%B5%E7%AB%9E%E5%B0%8F%E5%AD%90%E9%82%A3%E6%AE%B5%E4%BA%86%E5%90%97%23) `67.5K 🔥` `NEW`
1. [张天阳晒虞书欣演唱会plog](https://s.weibo.com/weibo?q=%23%E5%BC%A0%E5%A4%A9%E9%98%B3%E6%99%92%E8%99%9E%E4%B9%A6%E6%AC%A3%E6%BC%94%E5%94%B1%E4%BC%9Aplog%23) `67.4K 🔥` `NEW`
1. [花少北回应被指回来圈钱](https://s.weibo.com/weibo?q=%23%E8%8A%B1%E5%B0%91%E5%8C%97%E5%9B%9E%E5%BA%94%E8%A2%AB%E6%8C%87%E5%9B%9E%E6%9D%A5%E5%9C%88%E9%92%B1%23) `66.9K 🔥` `NEW`
1. [时代峰峻工作人员关直播速度](https://s.weibo.com/weibo?q=%23%E6%97%B6%E4%BB%A3%E5%B3%B0%E5%B3%BB%E5%B7%A5%E4%BD%9C%E4%BA%BA%E5%91%98%E5%85%B3%E7%9B%B4%E6%92%AD%E9%80%9F%E5%BA%A6%23) `66.6K 🔥` `NEW`
1. [甲亢哥问何猷君是不是亿万富翁](https://s.weibo.com/weibo?q=%23%E7%94%B2%E4%BA%A2%E5%93%A5%E9%97%AE%E4%BD%95%E7%8C%B7%E5%90%9B%E6%98%AF%E4%B8%8D%E6%98%AF%E4%BA%BF%E4%B8%87%E5%AF%8C%E7%BF%81%23) `65.8K 🔥` `NEW`
1. [神森森 4AM](https://s.weibo.com/weibo?q=%23%E7%A5%9E%E6%A3%AE%E6%A3%AE%204AM%23) `63.9K 🔥` `NEW`
1. [高迪公关骂大美](https://s.weibo.com/weibo?q=%23%E9%AB%98%E8%BF%AA%E5%85%AC%E5%85%B3%E9%AA%82%E5%A4%A7%E7%BE%8E%23) `63.3K 🔥` `NEW`
1. [侯明昊花少6正常人](https://s.weibo.com/weibo?q=%23%E4%BE%AF%E6%98%8E%E6%98%8A%E8%8A%B1%E5%B0%916%E6%AD%A3%E5%B8%B8%E4%BA%BA%23) `62.6K 🔥` `NEW`
1. [买车的底层逻辑不一样了](https://s.weibo.com/weibo?q=%23%E4%B9%B0%E8%BD%A6%E7%9A%84%E5%BA%95%E5%B1%82%E9%80%BB%E8%BE%91%E4%B8%8D%E4%B8%80%E6%A0%B7%E4%BA%86%23) `61.1K 🔥` `NEW`
1. [朱铭骏家属发布讣告](https://s.weibo.com/weibo?q=%23%E6%9C%B1%E9%93%AD%E9%AA%8F%E5%AE%B6%E5%B1%9E%E5%8F%91%E5%B8%83%E8%AE%A3%E5%91%8A%23) `60.3K 🔥` `NEW`
1. [牙线估计没有几个人能用对](https://s.weibo.com/weibo?q=%23%E7%89%99%E7%BA%BF%E4%BC%B0%E8%AE%A1%E6%B2%A1%E6%9C%89%E5%87%A0%E4%B8%AA%E4%BA%BA%E8%83%BD%E7%94%A8%E5%AF%B9%23) `54.8K 🔥` `NEW`
1. [无痕状态](https://s.weibo.com/weibo?q=%23%E6%97%A0%E7%97%95%E7%8A%B6%E6%80%81%23) `51.9K 🔥` `NEW`
1. [井柏然背后拥抱迟蓬引争议](https://s.weibo.com/weibo?q=%23%E4%BA%95%E6%9F%8F%E7%84%B6%E8%83%8C%E5%90%8E%E6%8B%A5%E6%8A%B1%E8%BF%9F%E8%93%AC%E5%BC%95%E4%BA%89%E8%AE%AE%23) `51.9K 🔥` `NEW`
1. [10亿实业利润仅5000万](https://s.weibo.com/weibo?q=%2310%E4%BA%BF%E5%AE%9E%E4%B8%9A%E5%88%A9%E6%B6%A6%E4%BB%855000%E4%B8%87%23) `49.4K 🔥` `NEW`
1. [白鹿不去星光大赏的原因](https://s.weibo.com/weibo?q=%23%E7%99%BD%E9%B9%BF%E4%B8%8D%E5%8E%BB%E6%98%9F%E5%85%89%E5%A4%A7%E8%B5%8F%E7%9A%84%E5%8E%9F%E5%9B%A0%23) `48.2K 🔥` `NEW`
1. [李川 白云苍](https://s.weibo.com/weibo?q=%23%E6%9D%8E%E5%B7%9D%20%E7%99%BD%E4%BA%91%E8%8B%8D%23) `46.9K 🔥` `NEW`
1. [日本地震](https://s.weibo.com/weibo?q=%23%E6%97%A5%E6%9C%AC%E5%9C%B0%E9%9C%87%23) `46.0K 🔥` `NEW`
1. [野桃道歉](https://s.weibo.com/weibo?q=%23%E9%87%8E%E6%A1%83%E9%81%93%E6%AD%89%23) `44.8K 🔥` `NEW`
1. [杨洋羊年春晚](https://s.weibo.com/weibo?q=%23%E6%9D%A8%E6%B4%8B%E7%BE%8A%E5%B9%B4%E6%98%A5%E6%99%9A%23) `41.9K 🔥` `NEW`
1. [2027年KPL春季赛](https://s.weibo.com/weibo?q=%232027%E5%B9%B4KPL%E6%98%A5%E5%AD%A3%E8%B5%9B%23) `41.8K 🔥` `NEW`

Updated at 2026-12-19 02:45:54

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
