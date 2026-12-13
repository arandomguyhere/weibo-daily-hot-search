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

1. [孙颖莎夺冠](https://s.weibo.com/weibo?q=%23%E5%AD%99%E9%A2%96%E8%8E%8E%E5%A4%BA%E5%86%A0%23) `2.1M 🔥` `NEW`
1. [孙颖莎vs王艺迪决赛](https://s.weibo.com/weibo?q=%23%E5%AD%99%E9%A2%96%E8%8E%8Evs%E7%8E%8B%E8%89%BA%E8%BF%AA%E5%86%B3%E8%B5%9B%23) `1.1M 🔥` `NEW`
1. [中央经济工作会议五个深意](https://s.weibo.com/weibo?q=%23%E4%B8%AD%E5%A4%AE%E7%BB%8F%E6%B5%8E%E5%B7%A5%E4%BD%9C%E4%BC%9A%E8%AE%AE%E4%BA%94%E4%B8%AA%E6%B7%B1%E6%84%8F%23) `788.4K 🔥` `NEW`
1. [英国首相囤大量水和狗粮备战风险](https://s.weibo.com/weibo?q=%23%E8%8B%B1%E5%9B%BD%E9%A6%96%E7%9B%B8%E5%9B%A4%E5%A4%A7%E9%87%8F%E6%B0%B4%E5%92%8C%E7%8B%97%E7%B2%AE%E5%A4%87%E6%88%98%E9%A3%8E%E9%99%A9%23) `584.7K 🔥` `NEW`
1. [医保不再为价高药多付费](https://s.weibo.com/weibo?q=%23%E5%8C%BB%E4%BF%9D%E4%B8%8D%E5%86%8D%E4%B8%BA%E4%BB%B7%E9%AB%98%E8%8D%AF%E5%A4%9A%E4%BB%98%E8%B4%B9%23) `379.5K 🔥` `NEW`
1. [仅3C认证的充电宝或不能登机](https://s.weibo.com/weibo?q=%23%E4%BB%853C%E8%AE%A4%E8%AF%81%E7%9A%84%E5%85%85%E7%94%B5%E5%AE%9D%E6%88%96%E4%B8%8D%E8%83%BD%E7%99%BB%E6%9C%BA%23) `344.3K 🔥` `NEW`
1. [奥迪A4L跌到19.5万](https://s.weibo.com/weibo?q=%23%E5%A5%A5%E8%BF%AAA4L%E8%B7%8C%E5%88%B019.5%E4%B8%87%23) `321.5K 🔥` `NEW`
1. [云初令删掉了施暴镜头](https://s.weibo.com/weibo?q=%23%E4%BA%91%E5%88%9D%E4%BB%A4%E5%88%A0%E6%8E%89%E4%BA%86%E6%96%BD%E6%9A%B4%E9%95%9C%E5%A4%B4%23) `312.7K 🔥` `NEW`
1. [中国航空航天持续突破](https://s.weibo.com/weibo?q=%23%E4%B8%AD%E5%9B%BD%E8%88%AA%E7%A9%BA%E8%88%AA%E5%A4%A9%E6%8C%81%E7%BB%AD%E7%AA%81%E7%A0%B4%23) `312.7K 🔥` `NEW`
1. [网传乘风2027确认嘉宾](https://s.weibo.com/weibo?q=%23%E7%BD%91%E4%BC%A0%E4%B9%98%E9%A3%8E2027%E7%A1%AE%E8%AE%A4%E5%98%89%E5%AE%BE%23) `312.6K 🔥` `NEW`
1. [曝娜然婚纱价格一万多](https://s.weibo.com/weibo?q=%23%E6%9B%9D%E5%A8%9C%E7%84%B6%E5%A9%9A%E7%BA%B1%E4%BB%B7%E6%A0%BC%E4%B8%80%E4%B8%87%E5%A4%9A%23) `312.6K 🔥` `NEW`
1. [金晨综艺效果口碑](https://s.weibo.com/weibo?q=%23%E9%87%91%E6%99%A8%E7%BB%BC%E8%89%BA%E6%95%88%E6%9E%9C%E5%8F%A3%E7%A2%91%23) `312.4K 🔥` `NEW`
1. [曝友且仅友拟邀阵容](https://s.weibo.com/weibo?q=%23%E6%9B%9D%E5%8F%8B%E4%B8%94%E4%BB%85%E5%8F%8B%E6%8B%9F%E9%82%80%E9%98%B5%E5%AE%B9%23) `312.4K 🔥` `NEW`
1. [观众喊孙颖莎王艺迪都加油](https://s.weibo.com/weibo?q=%23%E8%A7%82%E4%BC%97%E5%96%8A%E5%AD%99%E9%A2%96%E8%8E%8E%E7%8E%8B%E8%89%BA%E8%BF%AA%E9%83%BD%E5%8A%A0%E6%B2%B9%23) `312.3K 🔥` `NEW`
1. [现在就出发5原班人马2027回归](https://s.weibo.com/weibo?q=%23%E7%8E%B0%E5%9C%A8%E5%B0%B1%E5%87%BA%E5%8F%915%E5%8E%9F%E7%8F%AD%E4%BA%BA%E9%A9%AC2027%E5%9B%9E%E5%BD%92%23) `312.2K 🔥` `NEW`
1. [后会友期](https://s.weibo.com/weibo?q=%23%E5%90%8E%E4%BC%9A%E5%8F%8B%E6%9C%9F%23) `312.2K 🔥` `NEW`
1. [刘诗雯为孙颖莎王艺迪决赛挑边](https://s.weibo.com/weibo?q=%23%E5%88%98%E8%AF%97%E9%9B%AF%E4%B8%BA%E5%AD%99%E9%A2%96%E8%8E%8E%E7%8E%8B%E8%89%BA%E8%BF%AA%E5%86%B3%E8%B5%9B%E6%8C%91%E8%BE%B9%23) `312.1K 🔥` `NEW`
1. [冯骥评GPT6.3 5分钟搓王者](https://s.weibo.com/weibo?q=%23%E5%86%AF%E9%AA%A5%E8%AF%84GPT6.3%205%E5%88%86%E9%92%9F%E6%90%93%E7%8E%8B%E8%80%85%23) `312.0K 🔥` `NEW`
1. [张元英冒雨主持](https://s.weibo.com/weibo?q=%23%E5%BC%A0%E5%85%83%E8%8B%B1%E5%86%92%E9%9B%A8%E4%B8%BB%E6%8C%81%23) `311.9K 🔥` `NEW`
1. [霸座女子所谓养128人是信口雌黄](https://s.weibo.com/weibo?q=%23%E9%9C%B8%E5%BA%A7%E5%A5%B3%E5%AD%90%E6%89%80%E8%B0%93%E5%85%BB128%E4%BA%BA%E6%98%AF%E4%BF%A1%E5%8F%A3%E9%9B%8C%E9%BB%84%23) `311.9K 🔥` `NEW`
1. [现在就出发5](https://s.weibo.com/weibo?q=%23%E7%8E%B0%E5%9C%A8%E5%B0%B1%E5%87%BA%E5%8F%915%23) `311.8K 🔥` `NEW`
1. [张伦硕说王嘉尔病得比较严重](https://s.weibo.com/weibo?q=%23%E5%BC%A0%E4%BC%A6%E7%A1%95%E8%AF%B4%E7%8E%8B%E5%98%89%E5%B0%94%E7%97%85%E5%BE%97%E6%AF%94%E8%BE%83%E4%B8%A5%E9%87%8D%23) `311.7K 🔥` `NEW`
1. [为什么婚后经济会更紧张](https://s.weibo.com/weibo?q=%23%E4%B8%BA%E4%BB%80%E4%B9%88%E5%A9%9A%E5%90%8E%E7%BB%8F%E6%B5%8E%E4%BC%9A%E6%9B%B4%E7%B4%A7%E5%BC%A0%23) `311.6K 🔥` `NEW`
1. [煮荷包蛋千万不要水开直接放锅里](https://s.weibo.com/weibo?q=%23%E7%85%AE%E8%8D%B7%E5%8C%85%E8%9B%8B%E5%8D%83%E4%B8%87%E4%B8%8D%E8%A6%81%E6%B0%B4%E5%BC%80%E7%9B%B4%E6%8E%A5%E6%94%BE%E9%94%85%E9%87%8C%23) `311.5K 🔥` `NEW`
1. [肠癌来临时上厕所会有4个异常](https://s.weibo.com/weibo?q=%23%E8%82%A0%E7%99%8C%E6%9D%A5%E4%B8%B4%E6%97%B6%E4%B8%8A%E5%8E%95%E6%89%80%E4%BC%9A%E6%9C%894%E4%B8%AA%E5%BC%82%E5%B8%B8%23) `311.5K 🔥` `NEW`
1. [医保局通报集采药支付新规](https://s.weibo.com/weibo?q=%23%E5%8C%BB%E4%BF%9D%E5%B1%80%E9%80%9A%E6%8A%A5%E9%9B%86%E9%87%87%E8%8D%AF%E6%94%AF%E4%BB%98%E6%96%B0%E8%A7%84%23) `311.4K 🔥` `NEW`
1. [买黄金是有风险的](https://s.weibo.com/weibo?q=%23%E4%B9%B0%E9%BB%84%E9%87%91%E6%98%AF%E6%9C%89%E9%A3%8E%E9%99%A9%E7%9A%84%23) `291.3K 🔥` `NEW`
1. [内娱流量是不是老龄化了](https://s.weibo.com/weibo?q=%23%E5%86%85%E5%A8%B1%E6%B5%81%E9%87%8F%E6%98%AF%E4%B8%8D%E6%98%AF%E8%80%81%E9%BE%84%E5%8C%96%E4%BA%86%23) `281.3K 🔥` `NEW`
1. [任达华观战孙颖莎王艺迪决赛](https://s.weibo.com/weibo?q=%23%E4%BB%BB%E8%BE%BE%E5%8D%8E%E8%A7%82%E6%88%98%E5%AD%99%E9%A2%96%E8%8E%8E%E7%8E%8B%E8%89%BA%E8%BF%AA%E5%86%B3%E8%B5%9B%23) `266.6K 🔥` `NEW`
1. [王一博素颜穿人字拖](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E4%B8%80%E5%8D%9A%E7%B4%A0%E9%A2%9C%E7%A9%BF%E4%BA%BA%E5%AD%97%E6%8B%96%23) `261.5K 🔥` `NEW`
1. [蔡徐坤病了](https://s.weibo.com/weibo?q=%23%E8%94%A1%E5%BE%90%E5%9D%A4%E7%97%85%E4%BA%86%23) `252.8K 🔥` `NEW`
1. [没想到郭晶晶家的厨房也这么小](https://s.weibo.com/weibo?q=%23%E6%B2%A1%E6%83%B3%E5%88%B0%E9%83%AD%E6%99%B6%E6%99%B6%E5%AE%B6%E7%9A%84%E5%8E%A8%E6%88%BF%E4%B9%9F%E8%BF%99%E4%B9%88%E5%B0%8F%23) `233.3K 🔥` `NEW`
1. [星光大赏各剧组出席演员](https://s.weibo.com/weibo?q=%23%E6%98%9F%E5%85%89%E5%A4%A7%E8%B5%8F%E5%90%84%E5%89%A7%E7%BB%84%E5%87%BA%E5%B8%AD%E6%BC%94%E5%91%98%23) `219.0K 🔥` `NEW`
1. [劳力士绿金迪从120万跌到41万](https://s.weibo.com/weibo?q=%23%E5%8A%B3%E5%8A%9B%E5%A3%AB%E7%BB%BF%E9%87%91%E8%BF%AA%E4%BB%8E120%E4%B8%87%E8%B7%8C%E5%88%B041%E4%B8%87%23) `208.3K 🔥` `NEW`
1. [女子回国发现鞋底藏寄居蟹上报海关](https://s.weibo.com/weibo?q=%23%E5%A5%B3%E5%AD%90%E5%9B%9E%E5%9B%BD%E5%8F%91%E7%8E%B0%E9%9E%8B%E5%BA%95%E8%97%8F%E5%AF%84%E5%B1%85%E8%9F%B9%E4%B8%8A%E6%8A%A5%E6%B5%B7%E5%85%B3%23) `207.7K 🔥` `NEW`
1. [孟子义 我不吃生的东西了](https://s.weibo.com/weibo?q=%23%E5%AD%9F%E5%AD%90%E4%B9%89%20%E6%88%91%E4%B8%8D%E5%90%83%E7%94%9F%E7%9A%84%E4%B8%9C%E8%A5%BF%E4%BA%86%23) `203.0K 🔥` `NEW`
1. [发明这个烤肉吃法的人是天才](https://s.weibo.com/weibo?q=%23%E5%8F%91%E6%98%8E%E8%BF%99%E4%B8%AA%E7%83%A4%E8%82%89%E5%90%83%E6%B3%95%E7%9A%84%E4%BA%BA%E6%98%AF%E5%A4%A9%E6%89%8D%23) `193.5K 🔥` `NEW`
1. [网友港迪偶遇娜然妈妈和妹妹](https://s.weibo.com/weibo?q=%23%E7%BD%91%E5%8F%8B%E6%B8%AF%E8%BF%AA%E5%81%B6%E9%81%87%E5%A8%9C%E7%84%B6%E5%A6%88%E5%A6%88%E5%92%8C%E5%A6%B9%E5%A6%B9%23) `188.4K 🔥` `NEW`
1. [郭晶晶和霍启刚几乎不吵架](https://s.weibo.com/weibo?q=%23%E9%83%AD%E6%99%B6%E6%99%B6%E5%92%8C%E9%9C%8D%E5%90%AF%E5%88%9A%E5%87%A0%E4%B9%8E%E4%B8%8D%E5%90%B5%E6%9E%B6%23) `185.7K 🔥` `NEW`
1. [老观众心里金晨就是初代班底](https://s.weibo.com/weibo?q=%23%E8%80%81%E8%A7%82%E4%BC%97%E5%BF%83%E9%87%8C%E9%87%91%E6%99%A8%E5%B0%B1%E6%98%AF%E5%88%9D%E4%BB%A3%E7%8F%AD%E5%BA%95%23) `183.7K 🔥` `NEW`
1. [感觉田曦薇王安宇可以参加友且仅友](https://s.weibo.com/weibo?q=%23%E6%84%9F%E8%A7%89%E7%94%B0%E6%9B%A6%E8%96%87%E7%8E%8B%E5%AE%89%E5%AE%87%E5%8F%AF%E4%BB%A5%E5%8F%82%E5%8A%A0%E5%8F%8B%E4%B8%94%E4%BB%85%E5%8F%8B%23) `183.4K 🔥` `NEW`
1. [王楚钦说雨果赢球实至名归](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E6%A5%9A%E9%92%A6%E8%AF%B4%E9%9B%A8%E6%9E%9C%E8%B5%A2%E7%90%83%E5%AE%9E%E8%87%B3%E5%90%8D%E5%BD%92%23) `180.0K 🔥` `NEW`
1. [国家提级管控的普瑞巴林竟随意兜售](https://s.weibo.com/weibo?q=%23%E5%9B%BD%E5%AE%B6%E6%8F%90%E7%BA%A7%E7%AE%A1%E6%8E%A7%E7%9A%84%E6%99%AE%E7%91%9E%E5%B7%B4%E6%9E%97%E7%AB%9F%E9%9A%8F%E6%84%8F%E5%85%9C%E5%94%AE%23) `170.7K 🔥` `NEW`
1. [高市早苗说不是亲历者就不用反省](https://s.weibo.com/weibo?q=%23%E9%AB%98%E5%B8%82%E6%97%A9%E8%8B%97%E8%AF%B4%E4%B8%8D%E6%98%AF%E4%BA%B2%E5%8E%86%E8%80%85%E5%B0%B1%E4%B8%8D%E7%94%A8%E5%8F%8D%E7%9C%81%23) `170.3K 🔥` `NEW`
1. [友且仅友 凤凰传奇](https://s.weibo.com/weibo?q=%23%E5%8F%8B%E4%B8%94%E4%BB%85%E5%8F%8B%20%E5%87%A4%E5%87%B0%E4%BC%A0%E5%A5%87%23) `146.6K 🔥` `NEW`
1. [ShowMaker最后一舞](https://s.weibo.com/weibo?q=%23ShowMaker%E6%9C%80%E5%90%8E%E4%B8%80%E8%88%9E%23) `145.2K 🔥` `NEW`
1. [钟丽缇张伦硕谈王嘉尔生病情况](https://s.weibo.com/weibo?q=%23%E9%92%9F%E4%B8%BD%E7%BC%87%E5%BC%A0%E4%BC%A6%E7%A1%95%E8%B0%88%E7%8E%8B%E5%98%89%E5%B0%94%E7%94%9F%E7%97%85%E6%83%85%E5%86%B5%23) `141.2K 🔥` `NEW`
1. [友且仅友](https://s.weibo.com/weibo?q=%23%E5%8F%8B%E4%B8%94%E4%BB%85%E5%8F%8B%23) `141.0K 🔥` `NEW`
1. [甘比闺蜜回应被拦下给李嘉欣让路](https://s.weibo.com/weibo?q=%23%E7%94%98%E6%AF%94%E9%97%BA%E8%9C%9C%E5%9B%9E%E5%BA%94%E8%A2%AB%E6%8B%A6%E4%B8%8B%E7%BB%99%E6%9D%8E%E5%98%89%E6%AC%A3%E8%AE%A9%E8%B7%AF%23) `139.2K 🔥` `NEW`
1. [AI预测2027LCK冠军](https://s.weibo.com/weibo?q=%23AI%E9%A2%84%E6%B5%8B2027LCK%E5%86%A0%E5%86%9B%23) `138.5K 🔥` `NEW`

Updated at 2026-12-13 21:50:54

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
