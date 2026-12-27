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

1. [诚C发文](https://s.weibo.com/weibo?q=%23%E8%AF%9AC%E5%8F%91%E6%96%87%23) `2.7M 🔥` `NEW`
1. [天霸刺激杯夺冠](https://s.weibo.com/weibo?q=%23%E5%A4%A9%E9%9C%B8%E5%88%BA%E6%BF%80%E6%9D%AF%E5%A4%BA%E5%86%A0%23) `1.2M 🔥` `NEW`
1. [中国空间站有位在轨两年的老员工](https://s.weibo.com/weibo?q=%23%E4%B8%AD%E5%9B%BD%E7%A9%BA%E9%97%B4%E7%AB%99%E6%9C%89%E4%BD%8D%E5%9C%A8%E8%BD%A8%E4%B8%A4%E5%B9%B4%E7%9A%84%E8%80%81%E5%91%98%E5%B7%A5%23) `1.2M 🔥` `NEW`
1. [微博星竞巅峰之夜浙江站](https://s.weibo.com/weibo?q=%23%E5%BE%AE%E5%8D%9A%E6%98%9F%E7%AB%9E%E5%B7%85%E5%B3%B0%E4%B9%8B%E5%A4%9C%E6%B5%99%E6%B1%9F%E7%AB%99%23) `1.2M 🔥` `NEW`
1. [16岁女生持刀伤人被抓](https://s.weibo.com/weibo?q=%2316%E5%B2%81%E5%A5%B3%E7%94%9F%E6%8C%81%E5%88%80%E4%BC%A4%E4%BA%BA%E8%A2%AB%E6%8A%93%23) `1.2M 🔥` `NEW`
1. [青稚冠军发言](https://s.weibo.com/weibo?q=%23%E9%9D%92%E7%A8%9A%E5%86%A0%E5%86%9B%E5%8F%91%E8%A8%80%23) `1.0M 🔥` `NEW`
1. [格子发文](https://s.weibo.com/weibo?q=%23%E6%A0%BC%E5%AD%90%E5%8F%91%E6%96%87%23) `781.4K 🔥` `NEW`
1. [九号组了场AG狼队电竞王者局](https://s.weibo.com/weibo?q=%23%E4%B9%9D%E5%8F%B7%E7%BB%84%E4%BA%86%E5%9C%BAAG%E7%8B%BC%E9%98%9F%E7%94%B5%E7%AB%9E%E7%8E%8B%E8%80%85%E5%B1%80%23) `612.2K 🔥` `NEW`
1. [胖东来小羊吊坠每人限购1件](https://s.weibo.com/weibo?q=%23%E8%83%96%E4%B8%9C%E6%9D%A5%E5%B0%8F%E7%BE%8A%E5%90%8A%E5%9D%A0%E6%AF%8F%E4%BA%BA%E9%99%90%E8%B4%AD1%E4%BB%B6%23) `508.5K 🔥` `NEW`
1. [2岁妹妹被7岁姐姐无故推倒缝4针](https://s.weibo.com/weibo?q=%232%E5%B2%81%E5%A6%B9%E5%A6%B9%E8%A2%AB7%E5%B2%81%E5%A7%90%E5%A7%90%E6%97%A0%E6%95%85%E6%8E%A8%E5%80%92%E7%BC%9D4%E9%92%88%23) `505.9K 🔥` `NEW`
1. [Tim称影视飓风几乎没人用手剪片](https://s.weibo.com/weibo?q=%23Tim%E7%A7%B0%E5%BD%B1%E8%A7%86%E9%A3%93%E9%A3%8E%E5%87%A0%E4%B9%8E%E6%B2%A1%E4%BA%BA%E7%94%A8%E6%89%8B%E5%89%AA%E7%89%87%23) `503.1K 🔥` `NEW`
1. [杨超越春晚 小品](https://s.weibo.com/weibo?q=%23%E6%9D%A8%E8%B6%85%E8%B6%8A%E6%98%A5%E6%99%9A%20%E5%B0%8F%E5%93%81%23) `500.1K 🔥` `NEW`
1. [纯稚 发卖](https://s.weibo.com/weibo?q=%23%E7%BA%AF%E7%A8%9A%20%E5%8F%91%E5%8D%96%23) `499.5K 🔥` `NEW`
1. [导演晒金晨王楚然团队朋友圈截图](https://s.weibo.com/weibo?q=%23%E5%AF%BC%E6%BC%94%E6%99%92%E9%87%91%E6%99%A8%E7%8E%8B%E6%A5%9A%E7%84%B6%E5%9B%A2%E9%98%9F%E6%9C%8B%E5%8F%8B%E5%9C%88%E6%88%AA%E5%9B%BE%23) `495.2K 🔥` `NEW`
1. [去过澳门的人嘴是真严啊](https://s.weibo.com/weibo?q=%23%E5%8E%BB%E8%BF%87%E6%BE%B3%E9%97%A8%E7%9A%84%E4%BA%BA%E5%98%B4%E6%98%AF%E7%9C%9F%E4%B8%A5%E5%95%8A%23) `493.5K 🔥` `NEW`
1. [Alan TC以后不会输了](https://s.weibo.com/weibo?q=%23Alan%20TC%E4%BB%A5%E5%90%8E%E4%B8%8D%E4%BC%9A%E8%BE%93%E4%BA%86%23) `490.2K 🔥` `NEW`
1. [黄多多晒弟弟妹妹合照](https://s.weibo.com/weibo?q=%23%E9%BB%84%E5%A4%9A%E5%A4%9A%E6%99%92%E5%BC%9F%E5%BC%9F%E5%A6%B9%E5%A6%B9%E5%90%88%E7%85%A7%23) `485.9K 🔥` `NEW`
1. [有了AI后最大的受益人出现了](https://s.weibo.com/weibo?q=%23%E6%9C%89%E4%BA%86AI%E5%90%8E%E6%9C%80%E5%A4%A7%E7%9A%84%E5%8F%97%E7%9B%8A%E4%BA%BA%E5%87%BA%E7%8E%B0%E4%BA%86%23) `483.6K 🔥` `NEW`
1. [多地官宣不办跨年](https://s.weibo.com/weibo?q=%23%E5%A4%9A%E5%9C%B0%E5%AE%98%E5%AE%A3%E4%B8%8D%E5%8A%9E%E8%B7%A8%E5%B9%B4%23) `479.8K 🔥` `NEW`
1. [青稚大心脏](https://s.weibo.com/weibo?q=%23%E9%9D%92%E7%A8%9A%E5%A4%A7%E5%BF%83%E8%84%8F%23) `478.1K 🔥` `NEW`
1. [后会友期 母带](https://s.weibo.com/weibo?q=%23%E5%90%8E%E4%BC%9A%E5%8F%8B%E6%9C%9F%20%E6%AF%8D%E5%B8%A6%23) `476.2K 🔥` `NEW`
1. [金手镯价格一掉就是一万多](https://s.weibo.com/weibo?q=%23%E9%87%91%E6%89%8B%E9%95%AF%E4%BB%B7%E6%A0%BC%E4%B8%80%E6%8E%89%E5%B0%B1%E6%98%AF%E4%B8%80%E4%B8%87%E5%A4%9A%23) `472.0K 🔥` `NEW`
1. [HHG都在哭](https://s.weibo.com/weibo?q=%23HHG%E9%83%BD%E5%9C%A8%E5%93%AD%23) `468.9K 🔥` `NEW`
1. [教授建议下调房贷利率](https://s.weibo.com/weibo?q=%23%E6%95%99%E6%8E%88%E5%BB%BA%E8%AE%AE%E4%B8%8B%E8%B0%83%E6%88%BF%E8%B4%B7%E5%88%A9%E7%8E%87%23) `467.1K 🔥` `NEW`
1. [告别信 网红](https://s.weibo.com/weibo?q=%23%E5%91%8A%E5%88%AB%E4%BF%A1%20%E7%BD%91%E7%BA%A2%23) `464.4K 🔥` `NEW`
1. [花稚](https://s.weibo.com/weibo?q=%23%E8%8A%B1%E7%A8%9A%23) `460.4K 🔥` `NEW`
1. [童家堡告别白小纯](https://s.weibo.com/weibo?q=%23%E7%AB%A5%E5%AE%B6%E5%A0%A1%E5%91%8A%E5%88%AB%E7%99%BD%E5%B0%8F%E7%BA%AF%23) `458.7K 🔥` `NEW`
1. [中方表态美计划古巴周围军事演习](https://s.weibo.com/weibo?q=%23%E4%B8%AD%E6%96%B9%E8%A1%A8%E6%80%81%E7%BE%8E%E8%AE%A1%E5%88%92%E5%8F%A4%E5%B7%B4%E5%91%A8%E5%9B%B4%E5%86%9B%E4%BA%8B%E6%BC%94%E4%B9%A0%23) `450.4K 🔥` `NEW`
1. [刺激杯奖金](https://s.weibo.com/weibo?q=%23%E5%88%BA%E6%BF%80%E6%9D%AF%E5%A5%96%E9%87%91%23) `445.9K 🔥` `NEW`
1. [王楚钦颁奖典礼抱梁靖崑儿子合影](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E6%A5%9A%E9%92%A6%E9%A2%81%E5%A5%96%E5%85%B8%E7%A4%BC%E6%8A%B1%E6%A2%81%E9%9D%96%E5%B4%91%E5%84%BF%E5%AD%90%E5%90%88%E5%BD%B1%23) `444.9K 🔥` `NEW`
1. [任珠峰被查](https://s.weibo.com/weibo?q=%23%E4%BB%BB%E7%8F%A0%E5%B3%B0%E8%A2%AB%E6%9F%A5%23) `444.5K 🔥` `NEW`
1. [马天宇 狠心](https://s.weibo.com/weibo?q=%23%E9%A9%AC%E5%A4%A9%E5%AE%87%20%E7%8B%A0%E5%BF%83%23) `443.5K 🔥` `NEW`
1. [花花回应](https://s.weibo.com/weibo?q=%23%E8%8A%B1%E8%8A%B1%E5%9B%9E%E5%BA%94%23) `441.8K 🔥` `NEW`
1. [天霸庆功宴](https://s.weibo.com/weibo?q=%23%E5%A4%A9%E9%9C%B8%E5%BA%86%E5%8A%9F%E5%AE%B4%23) `440.6K 🔥` `NEW`
1. [月亮](https://s.weibo.com/weibo?q=%23%E6%9C%88%E4%BA%AE%23) `439.7K 🔥` `NEW`
1. [比亚迪智能化发布会](https://s.weibo.com/weibo?q=%23%E6%AF%94%E4%BA%9A%E8%BF%AA%E6%99%BA%E8%83%BD%E5%8C%96%E5%8F%91%E5%B8%83%E4%BC%9A%23) `438.5K 🔥` `NEW`
1. [纯稚](https://s.weibo.com/weibo?q=%23%E7%BA%AF%E7%A8%9A%23) `438.5K 🔥` `NEW`
1. [伞稚](https://s.weibo.com/weibo?q=%23%E4%BC%9E%E7%A8%9A%23) `426.2K 🔥` `NEW`
1. [舅妈问要不要买衣服我客气说不要](https://s.weibo.com/weibo?q=%23%E8%88%85%E5%A6%88%E9%97%AE%E8%A6%81%E4%B8%8D%E8%A6%81%E4%B9%B0%E8%A1%A3%E6%9C%8D%E6%88%91%E5%AE%A2%E6%B0%94%E8%AF%B4%E4%B8%8D%E8%A6%81%23) `401.2K 🔥` `NEW`
1. [浙江诸暨见证电竞巅峰之夜](https://s.weibo.com/weibo?q=%23%E6%B5%99%E6%B1%9F%E8%AF%B8%E6%9A%A8%E8%A7%81%E8%AF%81%E7%94%B5%E7%AB%9E%E5%B7%85%E5%B3%B0%E4%B9%8B%E5%A4%9C%23) `346.3K 🔥` `NEW`
1. [梁靖崑趴下给王楚钦让位](https://s.weibo.com/weibo?q=%23%E6%A2%81%E9%9D%96%E5%B4%91%E8%B6%B4%E4%B8%8B%E7%BB%99%E7%8E%8B%E6%A5%9A%E9%92%A6%E8%AE%A9%E4%BD%8D%23) `339.1K 🔥` `NEW`
1. [古巴局势或出现四种走向](https://s.weibo.com/weibo?q=%23%E5%8F%A4%E5%B7%B4%E5%B1%80%E5%8A%BF%E6%88%96%E5%87%BA%E7%8E%B0%E5%9B%9B%E7%A7%8D%E8%B5%B0%E5%90%91%23) `337.3K 🔥` `NEW`
1. [长生 王昭君](https://s.weibo.com/weibo?q=%23%E9%95%BF%E7%94%9F%20%E7%8E%8B%E6%98%AD%E5%90%9B%23) `336.0K 🔥` `NEW`
1. [299元下单网约护士拎购物袋上门](https://s.weibo.com/weibo?q=%23299%E5%85%83%E4%B8%8B%E5%8D%95%E7%BD%91%E7%BA%A6%E6%8A%A4%E5%A3%AB%E6%8B%8E%E8%B4%AD%E7%89%A9%E8%A2%8B%E4%B8%8A%E9%97%A8%23) `291.0K 🔥` `NEW`
1. [孙怡喜欢的都长一个样子](https://s.weibo.com/weibo?q=%23%E5%AD%99%E6%80%A1%E5%96%9C%E6%AC%A2%E7%9A%84%E9%83%BD%E9%95%BF%E4%B8%80%E4%B8%AA%E6%A0%B7%E5%AD%90%23) `289.0K 🔥` `NEW`
1. [谭松韵说自己体重达到新低](https://s.weibo.com/weibo?q=%23%E8%B0%AD%E6%9D%BE%E9%9F%B5%E8%AF%B4%E8%87%AA%E5%B7%B1%E4%BD%93%E9%87%8D%E8%BE%BE%E5%88%B0%E6%96%B0%E4%BD%8E%23) `241.7K 🔥` `NEW`
1. [文吉儿 许飞](https://s.weibo.com/weibo?q=%23%E6%96%87%E5%90%89%E5%84%BF%20%E8%AE%B8%E9%A3%9E%23) `229.9K 🔥` `NEW`
1. [张磊上海买6个苹果2178元](https://s.weibo.com/weibo?q=%23%E5%BC%A0%E7%A3%8A%E4%B8%8A%E6%B5%B7%E4%B9%B06%E4%B8%AA%E8%8B%B9%E6%9E%9C2178%E5%85%83%23) `229.5K 🔥` `NEW`
1. [王楚钦梁靖崑周启豪男团夺冠](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E6%A5%9A%E9%92%A6%E6%A2%81%E9%9D%96%E5%B4%91%E5%91%A8%E5%90%AF%E8%B1%AA%E7%94%B7%E5%9B%A2%E5%A4%BA%E5%86%A0%23) `229.4K 🔥` `NEW`
1. [郑合惠子恐婚任宥纶想领证](https://s.weibo.com/weibo?q=%23%E9%83%91%E5%90%88%E6%83%A0%E5%AD%90%E6%81%90%E5%A9%9A%E4%BB%BB%E5%AE%A5%E7%BA%B6%E6%83%B3%E9%A2%86%E8%AF%81%23) `228.7K 🔥` `NEW`
1. [蒙古国白灾黄羊跳围栏涌入内蒙](https://s.weibo.com/weibo?q=%23%E8%92%99%E5%8F%A4%E5%9B%BD%E7%99%BD%E7%81%BE%E9%BB%84%E7%BE%8A%E8%B7%B3%E5%9B%B4%E6%A0%8F%E6%B6%8C%E5%85%A5%E5%86%85%E8%92%99%23) `228.5K 🔥` `NEW`
1. [胡歌唐嫣转发繁花官博](https://s.weibo.com/weibo?q=%23%E8%83%A1%E6%AD%8C%E5%94%90%E5%AB%A3%E8%BD%AC%E5%8F%91%E7%B9%81%E8%8A%B1%E5%AE%98%E5%8D%9A%23) `227.9K 🔥` `NEW`

Updated at 2026-12-27 23:14:08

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
