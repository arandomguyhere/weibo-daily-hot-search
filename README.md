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

1. [美国对伊朗发动大规模空袭 (US launches massive air strikes on Iran)](https://s.weibo.com/weibo?q=%23%E7%BE%8E%E5%9B%BD%E5%AF%B9%E4%BC%8A%E6%9C%97%E5%8F%91%E5%8A%A8%E5%A4%A7%E8%A7%84%E6%A8%A1%E7%A9%BA%E8%A2%AD%23) `2.0M 🔥` `NEW`
1. [特朗普发表声明](https://s.weibo.com/weibo?q=%23%E7%89%B9%E6%9C%97%E6%99%AE%E5%8F%91%E8%A1%A8%E5%A3%B0%E6%98%8E%23) `317.2K 🔥` `NEW`
1. [美顺与长生被指丑化泰国人](https://s.weibo.com/weibo?q=%23%E7%BE%8E%E9%A1%BA%E4%B8%8E%E9%95%BF%E7%94%9F%E8%A2%AB%E6%8C%87%E4%B8%91%E5%8C%96%E6%B3%B0%E5%9B%BD%E4%BA%BA%23) `311.2K 🔥` `NEW`
1. [伊朗称已向敌方发射导弹](https://s.weibo.com/weibo?q=%23%E4%BC%8A%E6%9C%97%E7%A7%B0%E5%B7%B2%E5%90%91%E6%95%8C%E6%96%B9%E5%8F%91%E5%B0%84%E5%AF%BC%E5%BC%B9%23) `291.3K 🔥` `NEW`
1. [杨紫跨年夜台上变装原来是这样](https://s.weibo.com/weibo?q=%23%E6%9D%A8%E7%B4%AB%E8%B7%A8%E5%B9%B4%E5%A4%9C%E5%8F%B0%E4%B8%8A%E5%8F%98%E8%A3%85%E5%8E%9F%E6%9D%A5%E6%98%AF%E8%BF%99%E6%A0%B7%23) `284.2K 🔥` `NEW`
1. [浓眉新闻发布会](https://s.weibo.com/weibo?q=%23%E6%B5%93%E7%9C%89%E6%96%B0%E9%97%BB%E5%8F%91%E5%B8%83%E4%BC%9A%23) `175.8K 🔥` `NEW`
1. [爸爸去哪儿杨阳洋官宣恋情](https://s.weibo.com/weibo?q=%23%E7%88%B8%E7%88%B8%E5%8E%BB%E5%93%AA%E5%84%BF%E6%9D%A8%E9%98%B3%E6%B4%8B%E5%AE%98%E5%AE%A3%E6%81%8B%E6%83%85%23) `175.3K 🔥` `NEW`
1. [贾玲希望王一博岳云鹏人工呼吸是假的](https://s.weibo.com/weibo?q=%23%E8%B4%BE%E7%8E%B2%E5%B8%8C%E6%9C%9B%E7%8E%8B%E4%B8%80%E5%8D%9A%E5%B2%B3%E4%BA%91%E9%B9%8F%E4%BA%BA%E5%B7%A5%E5%91%BC%E5%90%B8%E6%98%AF%E5%81%87%E7%9A%84%23) `171.9K 🔥` `NEW`
1. [伊朗](https://s.weibo.com/weibo?q=%23%E4%BC%8A%E6%9C%97%23) `168.0K 🔥` `NEW`
1. [青稚主页竟然出现白小纯了](https://s.weibo.com/weibo?q=%23%E9%9D%92%E7%A8%9A%E4%B8%BB%E9%A1%B5%E7%AB%9F%E7%84%B6%E5%87%BA%E7%8E%B0%E7%99%BD%E5%B0%8F%E7%BA%AF%E4%BA%86%23) `166.1K 🔥` `NEW`
1. [苗苗把空地种成了可食花园 (Miaomiao planted an empty space into an edible garden)](https://s.weibo.com/weibo?q=%23%E8%8B%97%E8%8B%97%E6%8A%8A%E7%A9%BA%E5%9C%B0%E7%A7%8D%E6%88%90%E4%BA%86%E5%8F%AF%E9%A3%9F%E8%8A%B1%E5%9B%AD%23) `165.8K 🔥` `NEW`
1. [猴淳良](https://s.weibo.com/weibo?q=%23%E7%8C%B4%E6%B7%B3%E8%89%AF%23) `162.9K 🔥` `NEW`
1. [国际油价暴涨](https://s.weibo.com/weibo?q=%23%E5%9B%BD%E9%99%85%E6%B2%B9%E4%BB%B7%E6%9A%B4%E6%B6%A8%23) `162.0K 🔥` `NEW`
1. [一夜之间伊朗发生了什么](https://s.weibo.com/weibo?q=%23%E4%B8%80%E5%A4%9C%E4%B9%8B%E9%97%B4%E4%BC%8A%E6%9C%97%E5%8F%91%E7%94%9F%E4%BA%86%E4%BB%80%E4%B9%88%23) `158.6K 🔥` `NEW`
1. [跨年化妆几小时男友蹭车全泡汤](https://s.weibo.com/weibo?q=%23%E8%B7%A8%E5%B9%B4%E5%8C%96%E5%A6%86%E5%87%A0%E5%B0%8F%E6%97%B6%E7%94%B7%E5%8F%8B%E8%B9%AD%E8%BD%A6%E5%85%A8%E6%B3%A1%E6%B1%A4%23) `158.2K 🔥` `NEW`
1. [美军空袭伊朗前的一幕再现](https://s.weibo.com/weibo?q=%23%E7%BE%8E%E5%86%9B%E7%A9%BA%E8%A2%AD%E4%BC%8A%E6%9C%97%E5%89%8D%E7%9A%84%E4%B8%80%E5%B9%95%E5%86%8D%E7%8E%B0%23) `157.8K 🔥` `NEW`
1. [江苏卫视跨年夯爆了](https://s.weibo.com/weibo?q=%23%E6%B1%9F%E8%8B%8F%E5%8D%AB%E8%A7%86%E8%B7%A8%E5%B9%B4%E5%A4%AF%E7%88%86%E4%BA%86%23) `146.8K 🔥` `NEW`
1. [以色列称试图刺杀伊朗最高领袖](https://s.weibo.com/weibo?q=%23%E4%BB%A5%E8%89%B2%E5%88%97%E7%A7%B0%E8%AF%95%E5%9B%BE%E5%88%BA%E6%9D%80%E4%BC%8A%E6%9C%97%E6%9C%80%E9%AB%98%E9%A2%86%E8%A2%96%23) `143.5K 🔥` `NEW`
1. [王广的丑照像线面一样繁殖](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E5%B9%BF%E7%9A%84%E4%B8%91%E7%85%A7%E5%83%8F%E7%BA%BF%E9%9D%A2%E4%B8%80%E6%A0%B7%E7%B9%81%E6%AE%96%23) `143.4K 🔥` `NEW`
1. [导师称论文AI感太重取消预答辩](https://s.weibo.com/weibo?q=%23%E5%AF%BC%E5%B8%88%E7%A7%B0%E8%AE%BA%E6%96%87AI%E6%84%9F%E5%A4%AA%E9%87%8D%E5%8F%96%E6%B6%88%E9%A2%84%E7%AD%94%E8%BE%A9%23) `143.2K 🔥` `NEW`
1. [伊朗已导弹回击敌方目标 (Iran has fired missiles back at enemy targets)](https://s.weibo.com/weibo?q=%23%E4%BC%8A%E6%9C%97%E5%B7%B2%E5%AF%BC%E5%BC%B9%E5%9B%9E%E5%87%BB%E6%95%8C%E6%96%B9%E7%9B%AE%E6%A0%87%23) `140.3K 🔥` `NEW`
1. [春联纸卖爆了](https://s.weibo.com/weibo?q=%23%E6%98%A5%E8%81%94%E7%BA%B8%E5%8D%96%E7%88%86%E4%BA%86%23) `122.4K 🔥` `NEW`
1. [心疼陈都灵](https://s.weibo.com/weibo?q=%23%E5%BF%83%E7%96%BC%E9%99%88%E9%83%BD%E7%81%B5%23) `104.6K 🔥` `NEW`
1. [以色列试图刺杀伊朗最高领袖](https://s.weibo.com/weibo?q=%23%E4%BB%A5%E8%89%B2%E5%88%97%E8%AF%95%E5%9B%BE%E5%88%BA%E6%9D%80%E4%BC%8A%E6%9C%97%E6%9C%80%E9%AB%98%E9%A2%86%E8%A2%96%23) `104.0K 🔥` `NEW`
1. [孩子黑痣1天大3圈约好手术发现是画的](https://s.weibo.com/weibo?q=%23%E5%AD%A9%E5%AD%90%E9%BB%91%E7%97%A31%E5%A4%A9%E5%A4%A73%E5%9C%88%E7%BA%A6%E5%A5%BD%E6%89%8B%E6%9C%AF%E5%8F%91%E7%8E%B0%E6%98%AF%E7%94%BB%E7%9A%84%23) `79.2K 🔥` `NEW`
1. [研二女生困了就做俯卧撑瘦20斤](https://s.weibo.com/weibo?q=%23%E7%A0%94%E4%BA%8C%E5%A5%B3%E7%94%9F%E5%9B%B0%E4%BA%86%E5%B0%B1%E5%81%9A%E4%BF%AF%E5%8D%A7%E6%92%91%E7%98%A620%E6%96%A4%23) `75.1K 🔥` `NEW`
1. [国补没了油车还卖得动吗](https://s.weibo.com/weibo?q=%23%E5%9B%BD%E8%A1%A5%E6%B2%A1%E4%BA%86%E6%B2%B9%E8%BD%A6%E8%BF%98%E5%8D%96%E5%BE%97%E5%8A%A8%E5%90%97%23) `69.2K 🔥` `NEW`
1. [霍启山娜然吉隆坡逛商场](https://s.weibo.com/weibo?q=%23%E9%9C%8D%E5%90%AF%E5%B1%B1%E5%A8%9C%E7%84%B6%E5%90%89%E9%9A%86%E5%9D%A1%E9%80%9B%E5%95%86%E5%9C%BA%23) `69.0K 🔥` `NEW`
1. [第18届澳门国际电影节金莲花奖提名](https://s.weibo.com/weibo?q=%23%E7%AC%AC18%E5%B1%8A%E6%BE%B3%E9%97%A8%E5%9B%BD%E9%99%85%E7%94%B5%E5%BD%B1%E8%8A%82%E9%87%91%E8%8E%B2%E8%8A%B1%E5%A5%96%E6%8F%90%E5%90%8D%23) `65.5K 🔥` `NEW`
1. [欧盟今起全面禁止进口俄液化天然气](https://s.weibo.com/weibo?q=%23%E6%AC%A7%E7%9B%9F%E4%BB%8A%E8%B5%B7%E5%85%A8%E9%9D%A2%E7%A6%81%E6%AD%A2%E8%BF%9B%E5%8F%A3%E4%BF%84%E6%B6%B2%E5%8C%96%E5%A4%A9%E7%84%B6%E6%B0%94%23) `65.1K 🔥` `NEW`
1. [陈都灵曾在片场安抚发脾气的经纪人 (Chen Duling once comforted his angry agent on the set)](https://s.weibo.com/weibo?q=%23%E9%99%88%E9%83%BD%E7%81%B5%E6%9B%BE%E5%9C%A8%E7%89%87%E5%9C%BA%E5%AE%89%E6%8A%9A%E5%8F%91%E8%84%BE%E6%B0%94%E7%9A%84%E7%BB%8F%E7%BA%AA%E4%BA%BA%23) `65.1K 🔥` `NEW`
1. [沈腾cue王安宇范丞丞](https://s.weibo.com/weibo?q=%23%E6%B2%88%E8%85%BEcue%E7%8E%8B%E5%AE%89%E5%AE%87%E8%8C%83%E4%B8%9E%E4%B8%9E%23) `64.8K 🔥` `NEW`
1. [天神之眼城市领航终身免费](https://s.weibo.com/weibo?q=%23%E5%A4%A9%E7%A5%9E%E4%B9%8B%E7%9C%BC%E5%9F%8E%E5%B8%82%E9%A2%86%E8%88%AA%E7%BB%88%E8%BA%AB%E5%85%8D%E8%B4%B9%23) `64.7K 🔥` `NEW`
1. [女子怀孕36周做一大桌菜老公夸厉害](https://s.weibo.com/weibo?q=%23%E5%A5%B3%E5%AD%90%E6%80%80%E5%AD%9536%E5%91%A8%E5%81%9A%E4%B8%80%E5%A4%A7%E6%A1%8C%E8%8F%9C%E8%80%81%E5%85%AC%E5%A4%B8%E5%8E%89%E5%AE%B3%23) `989.5K 🔥` `+698%`
1. [足迹2026](https://s.weibo.com/weibo?q=%23%E8%B6%B3%E8%BF%B92026%23) `751.4K 🔥` `+274%`
1. [睡觉并非越早越好](https://s.weibo.com/weibo?q=%23%E7%9D%A1%E8%A7%89%E5%B9%B6%E9%9D%9E%E8%B6%8A%E6%97%A9%E8%B6%8A%E5%A5%BD%23) `325.8K 🔥` `+83%`
1. [皮卡晨50万年薪入职新景区](https://s.weibo.com/weibo?q=%23%E7%9A%AE%E5%8D%A1%E6%99%A850%E4%B8%87%E5%B9%B4%E8%96%AA%E5%85%A5%E8%81%8C%E6%96%B0%E6%99%AF%E5%8C%BA%23) `176.9K 🔥` `+147%`
1. [邓超昨天发疯今天拄拐](https://s.weibo.com/weibo?q=%23%E9%82%93%E8%B6%85%E6%98%A8%E5%A4%A9%E5%8F%91%E7%96%AF%E4%BB%8A%E5%A4%A9%E6%8B%84%E6%8B%90%23) `170.3K 🔥` `+203%`
1. [女子一眼通过模特图看出鞋子的问题](https://s.weibo.com/weibo?q=%23%E5%A5%B3%E5%AD%90%E4%B8%80%E7%9C%BC%E9%80%9A%E8%BF%87%E6%A8%A1%E7%89%B9%E5%9B%BE%E7%9C%8B%E5%87%BA%E9%9E%8B%E5%AD%90%E7%9A%84%E9%97%AE%E9%A2%98%23) `158.3K 🔥` `+145%`
1. [2027年是双平年](https://s.weibo.com/weibo?q=%232027%E5%B9%B4%E6%98%AF%E5%8F%8C%E5%B9%B3%E5%B9%B4%23) `158.1K 🔥` `+121%`
1. [宝马 奔驰](https://s.weibo.com/weibo?q=%23%E5%AE%9D%E9%A9%AC%20%E5%A5%94%E9%A9%B0%23) `141.0K 🔥` `+83%`
1. [车厘子变难吃背后真相曝光](https://s.weibo.com/weibo?q=%23%E8%BD%A6%E5%8E%98%E5%AD%90%E5%8F%98%E9%9A%BE%E5%90%83%E8%83%8C%E5%90%8E%E7%9C%9F%E7%9B%B8%E6%9B%9D%E5%85%89%23) `112.3K 🔥` `+57%`
1. [低精力朋友不是不想回应你](https://s.weibo.com/weibo?q=%23%E4%BD%8E%E7%B2%BE%E5%8A%9B%E6%9C%8B%E5%8F%8B%E4%B8%8D%E6%98%AF%E4%B8%8D%E6%83%B3%E5%9B%9E%E5%BA%94%E4%BD%A0%23) `111.3K 🔥` `+56%`
1. [尚界合作模式调整](https://s.weibo.com/weibo?q=%23%E5%B0%9A%E7%95%8C%E5%90%88%E4%BD%9C%E6%A8%A1%E5%BC%8F%E8%B0%83%E6%95%B4%23) `75.5K 🔥` `+53%`
1. [贾玲隔两三天才回刘德华微信](https://s.weibo.com/weibo?q=%23%E8%B4%BE%E7%8E%B2%E9%9A%94%E4%B8%A4%E4%B8%89%E5%A4%A9%E6%89%8D%E5%9B%9E%E5%88%98%E5%BE%B7%E5%8D%8E%E5%BE%AE%E4%BF%A1%23) `158.2K 🔥` `-21%`
1. [3.5亿台iPhone或面临威胁](https://s.weibo.com/weibo?q=%233.5%E4%BA%BF%E5%8F%B0iPhone%E6%88%96%E9%9D%A2%E4%B8%B4%E5%A8%81%E8%83%81%23) `140.3K 🔥` `-40%`
1. [周深演唱会获得吉尼斯世界纪录](https://s.weibo.com/weibo?q=%23%E5%91%A8%E6%B7%B1%E6%BC%94%E5%94%B1%E4%BC%9A%E8%8E%B7%E5%BE%97%E5%90%89%E5%B0%BC%E6%96%AF%E4%B8%96%E7%95%8C%E7%BA%AA%E5%BD%95%23) `139.4K 🔥` `-30%`
1. [曝张元英晒荞麦面照在金泰亨家里](https://s.weibo.com/weibo?q=%23%E6%9B%9D%E5%BC%A0%E5%85%83%E8%8B%B1%E6%99%92%E8%8D%9E%E9%BA%A6%E9%9D%A2%E7%85%A7%E5%9C%A8%E9%87%91%E6%B3%B0%E4%BA%A8%E5%AE%B6%E9%87%8C%23) `94.8K 🔥` `-52%`
1. [张一山方声明](https://s.weibo.com/weibo?q=%23%E5%BC%A0%E4%B8%80%E5%B1%B1%E6%96%B9%E5%A3%B0%E6%98%8E%23) `82.5K 🔥` `-54%`
1. [129万抗癌针纳入医保后患者自付10万](https://s.weibo.com/weibo?q=%23129%E4%B8%87%E6%8A%97%E7%99%8C%E9%92%88%E7%BA%B3%E5%85%A5%E5%8C%BB%E4%BF%9D%E5%90%8E%E6%82%A3%E8%80%85%E8%87%AA%E4%BB%9810%E4%B8%87%23) `66.5K 🔥` `-67%`

Updated at 2027-01-02 08:35:11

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
