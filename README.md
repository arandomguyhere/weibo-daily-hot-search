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

1. [跨年节目单](https://s.weibo.com/weibo?q=%23%E8%B7%A8%E5%B9%B4%E8%8A%82%E7%9B%AE%E5%8D%95%23) `1.2M 🔥` `NEW`
1. [41岁男子回应要当外公了](https://s.weibo.com/weibo?q=%2341%E5%B2%81%E7%94%B7%E5%AD%90%E5%9B%9E%E5%BA%94%E8%A6%81%E5%BD%93%E5%A4%96%E5%85%AC%E4%BA%86%23) `862.9K 🔥` `NEW`
1. [没什么能阻挡中国科技创新的脚步](https://s.weibo.com/weibo?q=%23%E6%B2%A1%E4%BB%80%E4%B9%88%E8%83%BD%E9%98%BB%E6%8C%A1%E4%B8%AD%E5%9B%BD%E7%A7%91%E6%8A%80%E5%88%9B%E6%96%B0%E7%9A%84%E8%84%9A%E6%AD%A5%23) `682.2K 🔥` `NEW`
1. [圣枪哥回归天霸](https://s.weibo.com/weibo?q=%23%E5%9C%A3%E6%9E%AA%E5%93%A5%E5%9B%9E%E5%BD%92%E5%A4%A9%E9%9C%B8%23) `492.3K 🔥` `NEW`
1. [前额叶很多人35岁开始衰退了](https://s.weibo.com/weibo?q=%23%E5%89%8D%E9%A2%9D%E5%8F%B6%E5%BE%88%E5%A4%9A%E4%BA%BA35%E5%B2%81%E5%BC%80%E5%A7%8B%E8%A1%B0%E9%80%80%E4%BA%86%23) `330.5K 🔥` `NEW`
1. [跨年吃12颗葡萄许愿](https://s.weibo.com/weibo?q=%23%E8%B7%A8%E5%B9%B4%E5%90%8312%E9%A2%97%E8%91%A1%E8%90%84%E8%AE%B8%E6%84%BF%23) `315.1K 🔥` `NEW`
1. [周黑鸭风味守护大使许飞](https://s.weibo.com/weibo?q=%23%E5%91%A8%E9%BB%91%E9%B8%AD%E9%A3%8E%E5%91%B3%E5%AE%88%E6%8A%A4%E5%A4%A7%E4%BD%BF%E8%AE%B8%E9%A3%9E%23) `315.1K 🔥` `NEW`
1. [财务付错款钱进对方账户被银行划走](https://s.weibo.com/weibo?q=%23%E8%B4%A2%E5%8A%A1%E4%BB%98%E9%94%99%E6%AC%BE%E9%92%B1%E8%BF%9B%E5%AF%B9%E6%96%B9%E8%B4%A6%E6%88%B7%E8%A2%AB%E9%93%B6%E8%A1%8C%E5%88%92%E8%B5%B0%23) `314.9K 🔥` `NEW`
1. [腾讯提出三大方向](https://s.weibo.com/weibo?q=%23%E8%85%BE%E8%AE%AF%E6%8F%90%E5%87%BA%E4%B8%89%E5%A4%A7%E6%96%B9%E5%90%91%23) `314.5K 🔥` `NEW`
1. [紫色大丽花大结局](https://s.weibo.com/weibo?q=%23%E7%B4%AB%E8%89%B2%E5%A4%A7%E4%B8%BD%E8%8A%B1%E5%A4%A7%E7%BB%93%E5%B1%80%23) `313.9K 🔥` `NEW`
1. [湖南卫视跨年节目单](https://s.weibo.com/weibo?q=%23%E6%B9%96%E5%8D%97%E5%8D%AB%E8%A7%86%E8%B7%A8%E5%B9%B4%E8%8A%82%E7%9B%AE%E5%8D%95%23) `313.5K 🔥` `NEW`
1. [醒醒 奥数](https://s.weibo.com/weibo?q=%23%E9%86%92%E9%86%92%20%E5%A5%A5%E6%95%B0%23) `313.0K 🔥` `NEW`
1. [特朗普禁止中国汽车进入美国市场](https://s.weibo.com/weibo?q=%23%E7%89%B9%E6%9C%97%E6%99%AE%E7%A6%81%E6%AD%A2%E4%B8%AD%E5%9B%BD%E6%B1%BD%E8%BD%A6%E8%BF%9B%E5%85%A5%E7%BE%8E%E5%9B%BD%E5%B8%82%E5%9C%BA%23) `313.0K 🔥` `NEW`
1. [赵丽颖浪琴九年合作到期](https://s.weibo.com/weibo?q=%23%E8%B5%B5%E4%B8%BD%E9%A2%96%E6%B5%AA%E7%90%B4%E4%B9%9D%E5%B9%B4%E5%90%88%E4%BD%9C%E5%88%B0%E6%9C%9F%23) `312.5K 🔥` `NEW`
1. [白小纯青稚陪看](https://s.weibo.com/weibo?q=%23%E7%99%BD%E5%B0%8F%E7%BA%AF%E9%9D%92%E7%A8%9A%E9%99%AA%E7%9C%8B%23) `311.8K 🔥` `NEW`
1. [吴宜泽目前世界排名第一](https://s.weibo.com/weibo?q=%23%E5%90%B4%E5%AE%9C%E6%B3%BD%E7%9B%AE%E5%89%8D%E4%B8%96%E7%95%8C%E6%8E%92%E5%90%8D%E7%AC%AC%E4%B8%80%23) `311.3K 🔥` `NEW`
1. [霍启山手提四个袋子也要和娜然牵手](https://s.weibo.com/weibo?q=%23%E9%9C%8D%E5%90%AF%E5%B1%B1%E6%89%8B%E6%8F%90%E5%9B%9B%E4%B8%AA%E8%A2%8B%E5%AD%90%E4%B9%9F%E8%A6%81%E5%92%8C%E5%A8%9C%E7%84%B6%E7%89%B5%E6%89%8B%23) `311.1K 🔥` `NEW`
1. [A股再现27亿天价离婚](https://s.weibo.com/weibo?q=%23A%E8%82%A1%E5%86%8D%E7%8E%B027%E4%BA%BF%E5%A4%A9%E4%BB%B7%E7%A6%BB%E5%A9%9A%23) `310.1K 🔥` `NEW`
1. [2027新年贺词](https://s.weibo.com/weibo?q=%232027%E6%96%B0%E5%B9%B4%E8%B4%BA%E8%AF%8D%23) `309.6K 🔥` `NEW`
1. [今年又又又又又是特仑苏陪我跨年了](https://s.weibo.com/weibo?q=%23%E4%BB%8A%E5%B9%B4%E5%8F%88%E5%8F%88%E5%8F%88%E5%8F%88%E5%8F%88%E6%98%AF%E7%89%B9%E4%BB%91%E8%8B%8F%E9%99%AA%E6%88%91%E8%B7%A8%E5%B9%B4%E4%BA%86%23) `309.2K 🔥` `NEW`
1. [父亲卖房带吴宜泽求学训练](https://s.weibo.com/weibo?q=%23%E7%88%B6%E4%BA%B2%E5%8D%96%E6%88%BF%E5%B8%A6%E5%90%B4%E5%AE%9C%E6%B3%BD%E6%B1%82%E5%AD%A6%E8%AE%AD%E7%BB%83%23) `309.0K 🔥` `NEW`
1. [赵丽颖 浪琴](https://s.weibo.com/weibo?q=%23%E8%B5%B5%E4%B8%BD%E9%A2%96%20%E6%B5%AA%E7%90%B4%23) `308.6K 🔥` `NEW`
1. [张萌老公觉得马天宇不下车是脚崴了](https://s.weibo.com/weibo?q=%23%E5%BC%A0%E8%90%8C%E8%80%81%E5%85%AC%E8%A7%89%E5%BE%97%E9%A9%AC%E5%A4%A9%E5%AE%87%E4%B8%8D%E4%B8%8B%E8%BD%A6%E6%98%AF%E8%84%9A%E5%B4%B4%E4%BA%86%23) `308.1K 🔥` `NEW`
1. [后会友期 线面繁殖](https://s.weibo.com/weibo?q=%23%E5%90%8E%E4%BC%9A%E5%8F%8B%E6%9C%9F%20%E7%BA%BF%E9%9D%A2%E7%B9%81%E6%AE%96%23) `272.9K 🔥` `NEW`
1. [如何看出一个孩子聪不聪明](https://s.weibo.com/weibo?q=%23%E5%A6%82%E4%BD%95%E7%9C%8B%E5%87%BA%E4%B8%80%E4%B8%AA%E5%AD%A9%E5%AD%90%E8%81%AA%E4%B8%8D%E8%81%AA%E6%98%8E%23) `240.5K 🔥` `NEW`
1. [41岁男子嫁女儿走红后要当外公了](https://s.weibo.com/weibo?q=%2341%E5%B2%81%E7%94%B7%E5%AD%90%E5%AB%81%E5%A5%B3%E5%84%BF%E8%B5%B0%E7%BA%A2%E5%90%8E%E8%A6%81%E5%BD%93%E5%A4%96%E5%85%AC%E4%BA%86%23) `189.7K 🔥` `NEW`
1. [白小纯17万投票逆风翻盘](https://s.weibo.com/weibo?q=%23%E7%99%BD%E5%B0%8F%E7%BA%AF17%E4%B8%87%E6%8A%95%E7%A5%A8%E9%80%86%E9%A3%8E%E7%BF%BB%E7%9B%98%23) `189.7K 🔥` `NEW`
1. [县委书记的爱好不能变成全县KPI](https://s.weibo.com/weibo?q=%23%E5%8E%BF%E5%A7%94%E4%B9%A6%E8%AE%B0%E7%9A%84%E7%88%B1%E5%A5%BD%E4%B8%8D%E8%83%BD%E5%8F%98%E6%88%90%E5%85%A8%E5%8E%BFKPI%23) `186.3K 🔥` `NEW`
1. [陈都灵红包](https://s.weibo.com/weibo?q=%23%E9%99%88%E9%83%BD%E7%81%B5%E7%BA%A2%E5%8C%85%23) `184.9K 🔥` `NEW`
1. [娜扎红包](https://s.weibo.com/weibo?q=%23%E5%A8%9C%E6%89%8E%E7%BA%A2%E5%8C%85%23) `183.6K 🔥` `NEW`
1. [厉娜什么都没说就看着许飞](https://s.weibo.com/weibo?q=%23%E5%8E%89%E5%A8%9C%E4%BB%80%E4%B9%88%E9%83%BD%E6%B2%A1%E8%AF%B4%E5%B0%B1%E7%9C%8B%E7%9D%80%E8%AE%B8%E9%A3%9E%23) `182.6K 🔥` `NEW`
1. [陈伟霆红包](https://s.weibo.com/weibo?q=%23%E9%99%88%E4%BC%9F%E9%9C%86%E7%BA%A2%E5%8C%85%23) `182.6K 🔥` `NEW`
1. [天霸](https://s.weibo.com/weibo?q=%23%E5%A4%A9%E9%9C%B8%23) `180.7K 🔥` `NEW`
1. [王楚然红包](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E6%A5%9A%E7%84%B6%E7%BA%A2%E5%8C%85%23) `180.2K 🔥` `NEW`
1. [关晓彤跨年妆造出图](https://s.weibo.com/weibo?q=%23%E5%85%B3%E6%99%93%E5%BD%A4%E8%B7%A8%E5%B9%B4%E5%A6%86%E9%80%A0%E5%87%BA%E5%9B%BE%23) `179.6K 🔥` `NEW`
1. [许飞工作室说后会无期](https://s.weibo.com/weibo?q=%23%E8%AE%B8%E9%A3%9E%E5%B7%A5%E4%BD%9C%E5%AE%A4%E8%AF%B4%E5%90%8E%E4%BC%9A%E6%97%A0%E6%9C%9F%23) `179.1K 🔥` `NEW`
1. [孟子义看闫妮也没绷住](https://s.weibo.com/weibo?q=%23%E5%AD%9F%E5%AD%90%E4%B9%89%E7%9C%8B%E9%97%AB%E5%A6%AE%E4%B9%9F%E6%B2%A1%E7%BB%B7%E4%BD%8F%23) `179.0K 🔥` `NEW`
1. [王楚钦赵心童再次梦幻联动](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E6%A5%9A%E9%92%A6%E8%B5%B5%E5%BF%83%E7%AB%A5%E5%86%8D%E6%AC%A1%E6%A2%A6%E5%B9%BB%E8%81%94%E5%8A%A8%23) `178.6K 🔥` `NEW`
1. [要不要带父母去打带状疱疹疫苗](https://s.weibo.com/weibo?q=%23%E8%A6%81%E4%B8%8D%E8%A6%81%E5%B8%A6%E7%88%B6%E6%AF%8D%E5%8E%BB%E6%89%93%E5%B8%A6%E7%8A%B6%E7%96%B1%E7%96%B9%E7%96%AB%E8%8B%97%23) `178.4K 🔥` `NEW`
1. [董子健带女儿逛卢浮宫](https://s.weibo.com/weibo?q=%23%E8%91%A3%E5%AD%90%E5%81%A5%E5%B8%A6%E5%A5%B3%E5%84%BF%E9%80%9B%E5%8D%A2%E6%B5%AE%E5%AE%AB%23) `178.1K 🔥` `NEW`
1. [檀健次红包](https://s.weibo.com/weibo?q=%23%E6%AA%80%E5%81%A5%E6%AC%A1%E7%BA%A2%E5%8C%85%23) `177.8K 🔥` `NEW`
1. [小米SU7虚假测评案二审维持原判](https://s.weibo.com/weibo?q=%23%E5%B0%8F%E7%B1%B3SU7%E8%99%9A%E5%81%87%E6%B5%8B%E8%AF%84%E6%A1%88%E4%BA%8C%E5%AE%A1%E7%BB%B4%E6%8C%81%E5%8E%9F%E5%88%A4%23) `177.6K 🔥` `NEW`
1. [刘宇宁第一序列2插曲](https://s.weibo.com/weibo?q=%23%E5%88%98%E5%AE%87%E5%AE%81%E7%AC%AC%E4%B8%80%E5%BA%8F%E5%88%972%E6%8F%92%E6%9B%B2%23) `177.3K 🔥` `NEW`
1. [T1夺冠25天就解散守望先锋](https://s.weibo.com/weibo?q=%23T1%E5%A4%BA%E5%86%A025%E5%A4%A9%E5%B0%B1%E8%A7%A3%E6%95%A3%E5%AE%88%E6%9C%9B%E5%85%88%E9%94%8B%23) `177.0K 🔥` `NEW`
1. [今年跨年必须要嚼嚼嚼了](https://s.weibo.com/weibo?q=%23%E4%BB%8A%E5%B9%B4%E8%B7%A8%E5%B9%B4%E5%BF%85%E9%A1%BB%E8%A6%81%E5%9A%BC%E5%9A%BC%E5%9A%BC%E4%BA%86%23) `176.8K 🔥` `NEW`
1. [男孩为全班没作业憋笑差点憋出内伤](https://s.weibo.com/weibo?q=%23%E7%94%B7%E5%AD%A9%E4%B8%BA%E5%85%A8%E7%8F%AD%E6%B2%A1%E4%BD%9C%E4%B8%9A%E6%86%8B%E7%AC%91%E5%B7%AE%E7%82%B9%E6%86%8B%E5%87%BA%E5%86%85%E4%BC%A4%23) `176.6K 🔥` `NEW`
1. [中方回应特朗普签署中国汽车禁令](https://s.weibo.com/weibo?q=%23%E4%B8%AD%E6%96%B9%E5%9B%9E%E5%BA%94%E7%89%B9%E6%9C%97%E6%99%AE%E7%AD%BE%E7%BD%B2%E4%B8%AD%E5%9B%BD%E6%B1%BD%E8%BD%A6%E7%A6%81%E4%BB%A4%23) `176.2K 🔥` `NEW`
1. [腾讯全员信要求打破组织壁垒](https://s.weibo.com/weibo?q=%23%E8%85%BE%E8%AE%AF%E5%85%A8%E5%91%98%E4%BF%A1%E8%A6%81%E6%B1%82%E6%89%93%E7%A0%B4%E7%BB%84%E7%BB%87%E5%A3%81%E5%9E%92%23) `175.9K 🔥` `NEW`
1. [跨年红包](https://s.weibo.com/weibo?q=%23%E8%B7%A8%E5%B9%B4%E7%BA%A2%E5%8C%85%23) `310.6K 🔥` `-50%`

Updated at 2026-12-31 17:43:02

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
