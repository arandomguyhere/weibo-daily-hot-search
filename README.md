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

1. [DeepSeek将向普通用户收费](https://s.weibo.com/weibo?q=%23DeepSeek%E5%B0%86%E5%90%91%E6%99%AE%E9%80%9A%E7%94%A8%E6%88%B7%E6%94%B6%E8%B4%B9%23) `775.4K 🔥` `NEW`
1. [冬至](https://s.weibo.com/weibo?q=%23%E5%86%AC%E8%87%B3%23) `579.2K 🔥` `NEW`
1. [蛟龙号升级后完成7000米级海试](https://s.weibo.com/weibo?q=%23%E8%9B%9F%E9%BE%99%E5%8F%B7%E5%8D%87%E7%BA%A7%E5%90%8E%E5%AE%8C%E6%88%907000%E7%B1%B3%E7%BA%A7%E6%B5%B7%E8%AF%95%23) `429.2K 🔥` `NEW`
1. [董明珠空降可可托海收作业](https://s.weibo.com/weibo?q=%23%E8%91%A3%E6%98%8E%E7%8F%A0%E7%A9%BA%E9%99%8D%E5%8F%AF%E5%8F%AF%E6%89%98%E6%B5%B7%E6%94%B6%E4%BD%9C%E4%B8%9A%23) `250.4K 🔥` `NEW`
1. [青稚直播道歉](https://s.weibo.com/weibo?q=%23%E9%9D%92%E7%A8%9A%E7%9B%B4%E6%92%AD%E9%81%93%E6%AD%89%23) `129.1K 🔥` `NEW`
1. [周深海外口碑](https://s.weibo.com/weibo?q=%23%E5%91%A8%E6%B7%B1%E6%B5%B7%E5%A4%96%E5%8F%A3%E7%A2%91%23) `89.9K 🔥` `NEW`
1. [每天吃1个苹果带给身体的变化](https://s.weibo.com/weibo?q=%23%E6%AF%8F%E5%A4%A9%E5%90%831%E4%B8%AA%E8%8B%B9%E6%9E%9C%E5%B8%A6%E7%BB%99%E8%BA%AB%E4%BD%93%E7%9A%84%E5%8F%98%E5%8C%96%23) `82.8K 🔥` `NEW`
1. [多吃水果的好处被严重低估了](https://s.weibo.com/weibo?q=%23%E5%A4%9A%E5%90%83%E6%B0%B4%E6%9E%9C%E7%9A%84%E5%A5%BD%E5%A4%84%E8%A2%AB%E4%B8%A5%E9%87%8D%E4%BD%8E%E4%BC%B0%E4%BA%86%23) `78.8K 🔥` `NEW`
1. [这玩意儿老贵了500g一斤](https://s.weibo.com/weibo?q=%23%E8%BF%99%E7%8E%A9%E6%84%8F%E5%84%BF%E8%80%81%E8%B4%B5%E4%BA%86500g%E4%B8%80%E6%96%A4%23) `76.4K 🔥` `NEW`
1. [2084年三连春节可能看不到](https://s.weibo.com/weibo?q=%232084%E5%B9%B4%E4%B8%89%E8%BF%9E%E6%98%A5%E8%8A%82%E5%8F%AF%E8%83%BD%E7%9C%8B%E4%B8%8D%E5%88%B0%23) `71.0K 🔥` `NEW`
1. [冬至进补记住一句话](https://s.weibo.com/weibo?q=%23%E5%86%AC%E8%87%B3%E8%BF%9B%E8%A1%A5%E8%AE%B0%E4%BD%8F%E4%B8%80%E5%8F%A5%E8%AF%9D%23) `65.5K 🔥` `NEW`
1. [大胃王吃播网红集体塌房](https://s.weibo.com/weibo?q=%23%E5%A4%A7%E8%83%83%E7%8E%8B%E5%90%83%E6%92%AD%E7%BD%91%E7%BA%A2%E9%9B%86%E4%BD%93%E5%A1%8C%E6%88%BF%23) `64.2K 🔥` `NEW`
1. [青稚淘汰](https://s.weibo.com/weibo?q=%23%E9%9D%92%E7%A8%9A%E6%B7%98%E6%B1%B0%23) `63.8K 🔥` `NEW`
1. [全国老公的统一副业](https://s.weibo.com/weibo?q=%23%E5%85%A8%E5%9B%BD%E8%80%81%E5%85%AC%E7%9A%84%E7%BB%9F%E4%B8%80%E5%89%AF%E4%B8%9A%23) `60.6K 🔥` `NEW`
1. [甲亢哥Speed在日本直播时崩溃](https://s.weibo.com/weibo?q=%23%E7%94%B2%E4%BA%A2%E5%93%A5Speed%E5%9C%A8%E6%97%A5%E6%9C%AC%E7%9B%B4%E6%92%AD%E6%97%B6%E5%B4%A9%E6%BA%83%23) `59.7K 🔥` `NEW`
1. [日韩网友被中国火锅隔板整不会了](https://s.weibo.com/weibo?q=%23%E6%97%A5%E9%9F%A9%E7%BD%91%E5%8F%8B%E8%A2%AB%E4%B8%AD%E5%9B%BD%E7%81%AB%E9%94%85%E9%9A%94%E6%9D%BF%E6%95%B4%E4%B8%8D%E4%BC%9A%E4%BA%86%23) `58.6K 🔥` `NEW`
1. [周深新歌Enough在听人数](https://s.weibo.com/weibo?q=%23%E5%91%A8%E6%B7%B1%E6%96%B0%E6%AD%8CEnough%E5%9C%A8%E5%90%AC%E4%BA%BA%E6%95%B0%23) `56.5K 🔥` `NEW`
1. [销售回应宝马5系22.98万元](https://s.weibo.com/weibo?q=%23%E9%94%80%E5%94%AE%E5%9B%9E%E5%BA%94%E5%AE%9D%E9%A9%AC5%E7%B3%BB22.98%E4%B8%87%E5%85%83%23) `55.4K 🔥` `NEW`
1. [270斤男生减到150斤后颜值飙升](https://s.weibo.com/weibo?q=%23270%E6%96%A4%E7%94%B7%E7%94%9F%E5%87%8F%E5%88%B0150%E6%96%A4%E5%90%8E%E9%A2%9C%E5%80%BC%E9%A3%99%E5%8D%87%23) `54.6K 🔥` `NEW`
1. [AG领域被指捂嘴式道歉](https://s.weibo.com/weibo?q=%23AG%E9%A2%86%E5%9F%9F%E8%A2%AB%E6%8C%87%E6%8D%82%E5%98%B4%E5%BC%8F%E9%81%93%E6%AD%89%23) `54.6K 🔥` `NEW`
1. [青云稚上](https://s.weibo.com/weibo?q=%23%E9%9D%92%E4%BA%91%E7%A8%9A%E4%B8%8A%23) `53.3K 🔥` `NEW`
1. [张雪峰墓地纪念雕像](https://s.weibo.com/weibo?q=%23%E5%BC%A0%E9%9B%AA%E5%B3%B0%E5%A2%93%E5%9C%B0%E7%BA%AA%E5%BF%B5%E9%9B%95%E5%83%8F%23) `53.3K 🔥` `NEW`
1. [东京二手房降价创纪录](https://s.weibo.com/weibo?q=%23%E4%B8%9C%E4%BA%AC%E4%BA%8C%E6%89%8B%E6%88%BF%E9%99%8D%E4%BB%B7%E5%88%9B%E7%BA%AA%E5%BD%95%23) `53.3K 🔥` `NEW`
1. [敬一丹丈夫长文悼念敬一丹](https://s.weibo.com/weibo?q=%23%E6%95%AC%E4%B8%80%E4%B8%B9%E4%B8%88%E5%A4%AB%E9%95%BF%E6%96%87%E6%82%BC%E5%BF%B5%E6%95%AC%E4%B8%80%E4%B8%B9%23) `53.2K 🔥` `NEW`
1. [AG领域风波缺的不是罚单是尺子](https://s.weibo.com/weibo?q=%23AG%E9%A2%86%E5%9F%9F%E9%A3%8E%E6%B3%A2%E7%BC%BA%E7%9A%84%E4%B8%8D%E6%98%AF%E7%BD%9A%E5%8D%95%E6%98%AF%E5%B0%BA%E5%AD%90%23) `53.2K 🔥` `NEW`
1. [李维嘉第一次坐飞机花了27块5](https://s.weibo.com/weibo?q=%23%E6%9D%8E%E7%BB%B4%E5%98%89%E7%AC%AC%E4%B8%80%E6%AC%A1%E5%9D%90%E9%A3%9E%E6%9C%BA%E8%8A%B1%E4%BA%8627%E5%9D%975%23) `53.2K 🔥` `NEW`
1. [Anthropic营收份额近46%](https://s.weibo.com/weibo?q=%23Anthropic%E8%90%A5%E6%94%B6%E4%BB%BD%E9%A2%9D%E8%BF%9146%25%23) `53.2K 🔥` `NEW`
1. [女童误饮液体身亡父亲承认过错](https://s.weibo.com/weibo?q=%23%E5%A5%B3%E7%AB%A5%E8%AF%AF%E9%A5%AE%E6%B6%B2%E4%BD%93%E8%BA%AB%E4%BA%A1%E7%88%B6%E4%BA%B2%E6%89%BF%E8%AE%A4%E8%BF%87%E9%94%99%23) `259.8K 🔥` `+101%`
1. [上海网约车司机生存现状](https://s.weibo.com/weibo?q=%23%E4%B8%8A%E6%B5%B7%E7%BD%91%E7%BA%A6%E8%BD%A6%E5%8F%B8%E6%9C%BA%E7%94%9F%E5%AD%98%E7%8E%B0%E7%8A%B6%23) `199.3K 🔥` `+46%`
1. [信号2](https://s.weibo.com/weibo?q=%23%E4%BF%A1%E5%8F%B72%23) `165.2K 🔥` `+46%`
1. [贾玲回归录制王牌对王牌](https://s.weibo.com/weibo?q=%23%E8%B4%BE%E7%8E%B2%E5%9B%9E%E5%BD%92%E5%BD%95%E5%88%B6%E7%8E%8B%E7%89%8C%E5%AF%B9%E7%8E%8B%E7%89%8C%23) `347.3K 🔥`
1. [甲亢哥取消东京直播后发中国行内容](https://s.weibo.com/weibo?q=%23%E7%94%B2%E4%BA%A2%E5%93%A5%E5%8F%96%E6%B6%88%E4%B8%9C%E4%BA%AC%E7%9B%B4%E6%92%AD%E5%90%8E%E5%8F%91%E4%B8%AD%E5%9B%BD%E8%A1%8C%E5%86%85%E5%AE%B9%23) `254.7K 🔥`
1. [东京楼市崩了](https://s.weibo.com/weibo?q=%23%E4%B8%9C%E4%BA%AC%E6%A5%BC%E5%B8%82%E5%B4%A9%E4%BA%86%23) `238.5K 🔥`
1. [邓超女儿夺冠自己跳嗨了](https://s.weibo.com/weibo?q=%23%E9%82%93%E8%B6%85%E5%A5%B3%E5%84%BF%E5%A4%BA%E5%86%A0%E8%87%AA%E5%B7%B1%E8%B7%B3%E5%97%A8%E4%BA%86%23) `123.1K 🔥`
1. [胚胎案男方称妻子活不久要找接班人](https://s.weibo.com/weibo?q=%23%E8%83%9A%E8%83%8E%E6%A1%88%E7%94%B7%E6%96%B9%E7%A7%B0%E5%A6%BB%E5%AD%90%E6%B4%BB%E4%B8%8D%E4%B9%85%E8%A6%81%E6%89%BE%E6%8E%A5%E7%8F%AD%E4%BA%BA%23) `103.3K 🔥`
1. [方向盘加热只给2次试用](https://s.weibo.com/weibo?q=%23%E6%96%B9%E5%90%91%E7%9B%98%E5%8A%A0%E7%83%AD%E5%8F%AA%E7%BB%992%E6%AC%A1%E8%AF%95%E7%94%A8%23) `190.9K 🔥` `-35%`
1. [胡先煦下意识就护住了李宛妲的头](https://s.weibo.com/weibo?q=%23%E8%83%A1%E5%85%88%E7%85%A6%E4%B8%8B%E6%84%8F%E8%AF%86%E5%B0%B1%E6%8A%A4%E4%BD%8F%E4%BA%86%E6%9D%8E%E5%AE%9B%E5%A6%B2%E7%9A%84%E5%A4%B4%23) `158.8K 🔥` `-47%`
1. [虞书欣 抖音](https://s.weibo.com/weibo?q=%23%E8%99%9E%E4%B9%A6%E6%AC%A3%20%E6%8A%96%E9%9F%B3%23) `109.4K 🔥` `-62%`
1. [李宛妲就是那个秋千上的小女孩](https://s.weibo.com/weibo?q=%23%E6%9D%8E%E5%AE%9B%E5%A6%B2%E5%B0%B1%E6%98%AF%E9%82%A3%E4%B8%AA%E7%A7%8B%E5%8D%83%E4%B8%8A%E7%9A%84%E5%B0%8F%E5%A5%B3%E5%AD%A9%23) `100.4K 🔥` `-64%`
1. [上海打车4.76公里61.95元](https://s.weibo.com/weibo?q=%23%E4%B8%8A%E6%B5%B7%E6%89%93%E8%BD%A64.76%E5%85%AC%E9%87%8C61.95%E5%85%83%23) `90.3K 🔥` `-35%`
1. [宝马回应5系起售价不足23万](https://s.weibo.com/weibo?q=%23%E5%AE%9D%E9%A9%AC%E5%9B%9E%E5%BA%945%E7%B3%BB%E8%B5%B7%E5%94%AE%E4%BB%B7%E4%B8%8D%E8%B6%B323%E4%B8%87%23) `90.0K 🔥` `-70%`
1. [影院飘出脚臭全场暂停找源头](https://s.weibo.com/weibo?q=%23%E5%BD%B1%E9%99%A2%E9%A3%98%E5%87%BA%E8%84%9A%E8%87%AD%E5%85%A8%E5%9C%BA%E6%9A%82%E5%81%9C%E6%89%BE%E6%BA%90%E5%A4%B4%23) `87.7K 🔥` `-69%`
1. [袁冰妍被判赔超2500万](https://s.weibo.com/weibo?q=%23%E8%A2%81%E5%86%B0%E5%A6%8D%E8%A2%AB%E5%88%A4%E8%B5%94%E8%B6%852500%E4%B8%87%23) `73.7K 🔥` `-74%`
1. [宫百万事件 反转](https://s.weibo.com/weibo?q=%23%E5%AE%AB%E7%99%BE%E4%B8%87%E4%BA%8B%E4%BB%B6%20%E5%8F%8D%E8%BD%AC%23) `63.2K 🔥` `-82%`
1. [孙千田曦薇腿打直了踢出去](https://s.weibo.com/weibo?q=%23%E5%AD%99%E5%8D%83%E7%94%B0%E6%9B%A6%E8%96%87%E8%85%BF%E6%89%93%E7%9B%B4%E4%BA%86%E8%B8%A2%E5%87%BA%E5%8E%BB%23) `63.1K 🔥` `-73%`
1. [易炼红家风不正](https://s.weibo.com/weibo?q=%23%E6%98%93%E7%82%BC%E7%BA%A2%E5%AE%B6%E9%A3%8E%E4%B8%8D%E6%AD%A3%23) `55.9K 🔥` `-81%`
1. [研究生 本科生](https://s.weibo.com/weibo?q=%23%E7%A0%94%E7%A9%B6%E7%94%9F%20%E6%9C%AC%E7%A7%91%E7%94%9F%23) `53.3K 🔥` `-48%`
1. [奥运冠军陈玘入职南航](https://s.weibo.com/weibo?q=%23%E5%A5%A5%E8%BF%90%E5%86%A0%E5%86%9B%E9%99%88%E7%8E%98%E5%85%A5%E8%81%8C%E5%8D%97%E8%88%AA%23) `53.3K 🔥` `-58%`
1. [胡连馨慢慢的淡出镜头了](https://s.weibo.com/weibo?q=%23%E8%83%A1%E8%BF%9E%E9%A6%A8%E6%85%A2%E6%85%A2%E7%9A%84%E6%B7%A1%E5%87%BA%E9%95%9C%E5%A4%B4%E4%BA%86%23) `53.3K 🔥` `-62%`
1. [执金钗 田曦薇陈星旭](https://s.weibo.com/weibo?q=%23%E6%89%A7%E9%87%91%E9%92%97%20%E7%94%B0%E6%9B%A6%E8%96%87%E9%99%88%E6%98%9F%E6%97%AD%23) `53.2K 🔥` `-66%`
1. [贾玲瘦下来之后第一次录综艺](https://s.weibo.com/weibo?q=%23%E8%B4%BE%E7%8E%B2%E7%98%A6%E4%B8%8B%E6%9D%A5%E4%B9%8B%E5%90%8E%E7%AC%AC%E4%B8%80%E6%AC%A1%E5%BD%95%E7%BB%BC%E8%89%BA%23) `53.2K 🔥` `-74%`

Updated at 2026-12-22 07:17:39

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
