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

1. [我国多领域突破纪录](https://s.weibo.com/weibo?q=%23%E6%88%91%E5%9B%BD%E5%A4%9A%E9%A2%86%E5%9F%9F%E7%AA%81%E7%A0%B4%E7%BA%AA%E5%BD%95%23) `475.5K 🔥` `NEW`
1. [新年许愿灵光AI真接啊](https://s.weibo.com/weibo?q=%23%E6%96%B0%E5%B9%B4%E8%AE%B8%E6%84%BF%E7%81%B5%E5%85%89AI%E7%9C%9F%E6%8E%A5%E5%95%8A%23) `376.6K 🔥` `NEW`
1. [我一会会会会会计的小李](https://s.weibo.com/weibo?q=%23%E6%88%91%E4%B8%80%E4%BC%9A%E4%BC%9A%E4%BC%9A%E4%BC%9A%E4%BC%9A%E8%AE%A1%E7%9A%84%E5%B0%8F%E6%9D%8E%23) `175.8K 🔥` `NEW`
1. [长大后才懂老师看我们的眼神](https://s.weibo.com/weibo?q=%23%E9%95%BF%E5%A4%A7%E5%90%8E%E6%89%8D%E6%87%82%E8%80%81%E5%B8%88%E7%9C%8B%E6%88%91%E4%BB%AC%E7%9A%84%E7%9C%BC%E7%A5%9E%23) `175.5K 🔥` `NEW`
1. [微博年度汽车大选](https://s.weibo.com/weibo?q=%23%E5%BE%AE%E5%8D%9A%E5%B9%B4%E5%BA%A6%E6%B1%BD%E8%BD%A6%E5%A4%A7%E9%80%89%23) `135.0K 🔥` `NEW`
1. [詹俊谈曼联2比0诺丁汉森林](https://s.weibo.com/weibo?q=%23%E8%A9%B9%E4%BF%8A%E8%B0%88%E6%9B%BC%E8%81%942%E6%AF%940%E8%AF%BA%E4%B8%81%E6%B1%89%E6%A3%AE%E6%9E%97%23) `120.1K 🔥` `NEW`
1. [紫色大丽花辛丽花被骗后搞事业](https://s.weibo.com/weibo?q=%23%E7%B4%AB%E8%89%B2%E5%A4%A7%E4%B8%BD%E8%8A%B1%E8%BE%9B%E4%B8%BD%E8%8A%B1%E8%A2%AB%E9%AA%97%E5%90%8E%E6%90%9E%E4%BA%8B%E4%B8%9A%23) `112.3K 🔥` `NEW`
1. [明星代言时间最长的品牌](https://s.weibo.com/weibo?q=%23%E6%98%8E%E6%98%9F%E4%BB%A3%E8%A8%80%E6%97%B6%E9%97%B4%E6%9C%80%E9%95%BF%E7%9A%84%E5%93%81%E7%89%8C%23) `110.7K 🔥` `NEW`
1. [青稚说你们这个通天路我没走](https://s.weibo.com/weibo?q=%23%E9%9D%92%E7%A8%9A%E8%AF%B4%E4%BD%A0%E4%BB%AC%E8%BF%99%E4%B8%AA%E9%80%9A%E5%A4%A9%E8%B7%AF%E6%88%91%E6%B2%A1%E8%B5%B0%23) `110.0K 🔥` `NEW`
1. [王楚钦抱梁靖崑家二儿子](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E6%A5%9A%E9%92%A6%E6%8A%B1%E6%A2%81%E9%9D%96%E5%B4%91%E5%AE%B6%E4%BA%8C%E5%84%BF%E5%AD%90%23) `110.0K 🔥` `NEW`
1. [发明商务台球的真是人才](https://s.weibo.com/weibo?q=%23%E5%8F%91%E6%98%8E%E5%95%86%E5%8A%A1%E5%8F%B0%E7%90%83%E7%9A%84%E7%9C%9F%E6%98%AF%E4%BA%BA%E6%89%8D%23) `108.4K 🔥` `NEW`
1. [梁靖崑让王楚钦一下抱俩](https://s.weibo.com/weibo?q=%23%E6%A2%81%E9%9D%96%E5%B4%91%E8%AE%A9%E7%8E%8B%E6%A5%9A%E9%92%A6%E4%B8%80%E4%B8%8B%E6%8A%B1%E4%BF%A9%23) `88.9K 🔥` `NEW`
1. [华山负债80亿门票钱不归自己](https://s.weibo.com/weibo?q=%23%E5%8D%8E%E5%B1%B1%E8%B4%9F%E5%80%BA80%E4%BA%BF%E9%97%A8%E7%A5%A8%E9%92%B1%E4%B8%8D%E5%BD%92%E8%87%AA%E5%B7%B1%23) `88.9K 🔥` `NEW`
1. [青稚报备](https://s.weibo.com/weibo?q=%23%E9%9D%92%E7%A8%9A%E6%8A%A5%E5%A4%87%23) `88.9K 🔥` `NEW`
1. [曼联2比0诺丁汉森林](https://s.weibo.com/weibo?q=%23%E6%9B%BC%E8%81%942%E6%AF%940%E8%AF%BA%E4%B8%81%E6%B1%89%E6%A3%AE%E6%9E%97%23) `88.9K 🔥` `NEW`
1. [文王](https://s.weibo.com/weibo?q=%23%E6%96%87%E7%8E%8B%23) `74.1K 🔥` `NEW`
1. [第一次对皇儿是位父亲有了实感](https://s.weibo.com/weibo?q=%23%E7%AC%AC%E4%B8%80%E6%AC%A1%E5%AF%B9%E7%9A%87%E5%84%BF%E6%98%AF%E4%BD%8D%E7%88%B6%E4%BA%B2%E6%9C%89%E4%BA%86%E5%AE%9E%E6%84%9F%23) `65.9K 🔥` `NEW`
1. [宋亚轩元旦要播三个综艺](https://s.weibo.com/weibo?q=%23%E5%AE%8B%E4%BA%9A%E8%BD%A9%E5%85%83%E6%97%A6%E8%A6%81%E6%92%AD%E4%B8%89%E4%B8%AA%E7%BB%BC%E8%89%BA%23) `61.9K 🔥` `NEW`
1. [怪不得杨超越要上春晚了](https://s.weibo.com/weibo?q=%23%E6%80%AA%E4%B8%8D%E5%BE%97%E6%9D%A8%E8%B6%85%E8%B6%8A%E8%A6%81%E4%B8%8A%E6%98%A5%E6%99%9A%E4%BA%86%23) `57.5K 🔥` `NEW`
1. [蒋梦婕自曝25岁解约掏光家底](https://s.weibo.com/weibo?q=%23%E8%92%8B%E6%A2%A6%E5%A9%95%E8%87%AA%E6%9B%9D25%E5%B2%81%E8%A7%A3%E7%BA%A6%E6%8E%8F%E5%85%89%E5%AE%B6%E5%BA%95%23) `56.5K 🔥` `NEW`
1. [羽生结弦悼念塔拉索娃](https://s.weibo.com/weibo?q=%23%E7%BE%BD%E7%94%9F%E7%BB%93%E5%BC%A6%E6%82%BC%E5%BF%B5%E5%A1%94%E6%8B%89%E7%B4%A2%E5%A8%83%23) `53.9K 🔥` `NEW`
1. [谭松韵说自己体重达到新低](https://s.weibo.com/weibo?q=%23%E8%B0%AD%E6%9D%BE%E9%9F%B5%E8%AF%B4%E8%87%AA%E5%B7%B1%E4%BD%93%E9%87%8D%E8%BE%BE%E5%88%B0%E6%96%B0%E4%BD%8E%23) `51.9K 🔥` `NEW`
1. [古巴不具备体系化反打击能力](https://s.weibo.com/weibo?q=%23%E5%8F%A4%E5%B7%B4%E4%B8%8D%E5%85%B7%E5%A4%87%E4%BD%93%E7%B3%BB%E5%8C%96%E5%8F%8D%E6%89%93%E5%87%BB%E8%83%BD%E5%8A%9B%23) `51.6K 🔥` `NEW`
1. [酸甜回响好久不见](https://s.weibo.com/weibo?q=%23%E9%85%B8%E7%94%9C%E5%9B%9E%E5%93%8D%E5%A5%BD%E4%B9%85%E4%B8%8D%E8%A7%81%23) `50.8K 🔥` `NEW`
1. [孟子义李昀锐宣传请原地结婚](https://s.weibo.com/weibo?q=%23%E5%AD%9F%E5%AD%90%E4%B9%89%E6%9D%8E%E6%98%80%E9%94%90%E5%AE%A3%E4%BC%A0%E8%AF%B7%E5%8E%9F%E5%9C%B0%E7%BB%93%E5%A9%9A%23) `49.5K 🔥` `NEW`
1. [16岁女生持刀伤人被抓](https://s.weibo.com/weibo?q=%2316%E5%B2%81%E5%A5%B3%E7%94%9F%E6%8C%81%E5%88%80%E4%BC%A4%E4%BA%BA%E8%A2%AB%E6%8A%93%23) `794.9K 🔥` `+517%`
1. [梁靖崑趴下给王楚钦让位](https://s.weibo.com/weibo?q=%23%E6%A2%81%E9%9D%96%E5%B4%91%E8%B6%B4%E4%B8%8B%E7%BB%99%E7%8E%8B%E6%A5%9A%E9%92%A6%E8%AE%A9%E4%BD%8D%23) `585.2K 🔥` `+997%`
1. [美国或对古巴进行特种突袭](https://s.weibo.com/weibo?q=%23%E7%BE%8E%E5%9B%BD%E6%88%96%E5%AF%B9%E5%8F%A4%E5%B7%B4%E8%BF%9B%E8%A1%8C%E7%89%B9%E7%A7%8D%E7%AA%81%E8%A2%AD%23) `135.1K 🔥` `+299%`
1. [现售L3架构车无法OTA升级至L3](https://s.weibo.com/weibo?q=%23%E7%8E%B0%E5%94%AEL3%E6%9E%B6%E6%9E%84%E8%BD%A6%E6%97%A0%E6%B3%95OTA%E5%8D%87%E7%BA%A7%E8%87%B3L3%23) `135.0K 🔥` `+299%`
1. [杨超越春晚 小品](https://s.weibo.com/weibo?q=%23%E6%9D%A8%E8%B6%85%E8%B6%8A%E6%98%A5%E6%99%9A%20%E5%B0%8F%E5%93%81%23) `112.2K 🔥` `+167%`
1. [蒙古国白灾黄羊跳围栏涌入内蒙](https://s.weibo.com/weibo?q=%23%E8%92%99%E5%8F%A4%E5%9B%BD%E7%99%BD%E7%81%BE%E9%BB%84%E7%BE%8A%E8%B7%B3%E5%9B%B4%E6%A0%8F%E6%B6%8C%E5%85%A5%E5%86%85%E8%92%99%23) `111.6K 🔥` `+123%`
1. [曝内娱大部分明星都接不到剧本](https://s.weibo.com/weibo?q=%23%E6%9B%9D%E5%86%85%E5%A8%B1%E5%A4%A7%E9%83%A8%E5%88%86%E6%98%8E%E6%98%9F%E9%83%BD%E6%8E%A5%E4%B8%8D%E5%88%B0%E5%89%A7%E6%9C%AC%23) `111.4K 🔥` `+115%`
1. [李宇春也是苹果充电线受害者](https://s.weibo.com/weibo?q=%23%E6%9D%8E%E5%AE%87%E6%98%A5%E4%B9%9F%E6%98%AF%E8%8B%B9%E6%9E%9C%E5%85%85%E7%94%B5%E7%BA%BF%E5%8F%97%E5%AE%B3%E8%80%85%23) `111.1K 🔥` `+110%`
1. [投降式睡觉的改善方式](https://s.weibo.com/weibo?q=%23%E6%8A%95%E9%99%8D%E5%BC%8F%E7%9D%A1%E8%A7%89%E7%9A%84%E6%94%B9%E5%96%84%E6%96%B9%E5%BC%8F%23) `110.6K 🔥` `+123%`
1. [纯稚 发卖](https://s.weibo.com/weibo?q=%23%E7%BA%AF%E7%A8%9A%20%E5%8F%91%E5%8D%96%23) `109.7K 🔥` `+116%`
1. [有了AI后最大的受益人出现了](https://s.weibo.com/weibo?q=%23%E6%9C%89%E4%BA%86AI%E5%90%8E%E6%9C%80%E5%A4%A7%E7%9A%84%E5%8F%97%E7%9B%8A%E4%BA%BA%E5%87%BA%E7%8E%B0%E4%BA%86%23) `109.2K 🔥` `+223%`
1. [马天宇 狠心](https://s.weibo.com/weibo?q=%23%E9%A9%AC%E5%A4%A9%E5%AE%87%20%E7%8B%A0%E5%BF%83%23) `108.8K 🔥` `+221%`
1. [如果一个妈妈小时候得到的爱很少](https://s.weibo.com/weibo?q=%23%E5%A6%82%E6%9E%9C%E4%B8%80%E4%B8%AA%E5%A6%88%E5%A6%88%E5%B0%8F%E6%97%B6%E5%80%99%E5%BE%97%E5%88%B0%E7%9A%84%E7%88%B1%E5%BE%88%E5%B0%91%23) `108.7K 🔥` `+138%`
1. [诚C发文](https://s.weibo.com/weibo?q=%23%E8%AF%9AC%E5%8F%91%E6%96%87%23) `108.1K 🔥` `+94%`
1. [黄多多晒弟弟妹妹合照](https://s.weibo.com/weibo?q=%23%E9%BB%84%E5%A4%9A%E5%A4%9A%E6%99%92%E5%BC%9F%E5%BC%9F%E5%A6%B9%E5%A6%B9%E5%90%88%E7%85%A7%23) `102.2K 🔥` `+112%`
1. [导演晒金晨王楚然团队朋友圈截图](https://s.weibo.com/weibo?q=%23%E5%AF%BC%E6%BC%94%E6%99%92%E9%87%91%E6%99%A8%E7%8E%8B%E6%A5%9A%E7%84%B6%E5%9B%A2%E9%98%9F%E6%9C%8B%E5%8F%8B%E5%9C%88%E6%88%AA%E5%9B%BE%23) `97.0K 🔥` `+83%`
1. [告别信 网红](https://s.weibo.com/weibo?q=%23%E5%91%8A%E5%88%AB%E4%BF%A1%20%E7%BD%91%E7%BA%A2%23) `88.9K 🔥` `+96%`
1. [任珠峰被查](https://s.weibo.com/weibo?q=%23%E4%BB%BB%E7%8F%A0%E5%B3%B0%E8%A2%AB%E6%9F%A5%23) `88.9K 🔥` `+103%`
1. [天霸刺激杯夺冠](https://s.weibo.com/weibo?q=%23%E5%A4%A9%E9%9C%B8%E5%88%BA%E6%BF%80%E6%9D%AF%E5%A4%BA%E5%86%A0%23) `82.6K 🔥` `+144%`
1. [纯稚没有被发卖](https://s.weibo.com/weibo?q=%23%E7%BA%AF%E7%A8%9A%E6%B2%A1%E6%9C%89%E8%A2%AB%E5%8F%91%E5%8D%96%23) `71.7K 🔥` `+55%`
1. [多地官宣不办跨年](https://s.weibo.com/weibo?q=%23%E5%A4%9A%E5%9C%B0%E5%AE%98%E5%AE%A3%E4%B8%8D%E5%8A%9E%E8%B7%A8%E5%B9%B4%23) `66.7K 🔥` `+97%`
1. [去过澳门的人嘴是真严啊](https://s.weibo.com/weibo?q=%23%E5%8E%BB%E8%BF%87%E6%BE%B3%E9%97%A8%E7%9A%84%E4%BA%BA%E5%98%B4%E6%98%AF%E7%9C%9F%E4%B8%A5%E5%95%8A%23) `62.9K 🔥` `+28%`
1. [比亚迪智能化发布会](https://s.weibo.com/weibo?q=%23%E6%AF%94%E4%BA%9A%E8%BF%AA%E6%99%BA%E8%83%BD%E5%8C%96%E5%8F%91%E5%B8%83%E4%BC%9A%23) `53.6K 🔥` `+59%`
1. [舅妈问要不要买衣服我客气说不要](https://s.weibo.com/weibo?q=%23%E8%88%85%E5%A6%88%E9%97%AE%E8%A6%81%E4%B8%8D%E8%A6%81%E4%B9%B0%E8%A1%A3%E6%9C%8D%E6%88%91%E5%AE%A2%E6%B0%94%E8%AF%B4%E4%B8%8D%E8%A6%81%23) `52.9K 🔥` `+25%`
1. [后会友期 母带](https://s.weibo.com/weibo?q=%23%E5%90%8E%E4%BC%9A%E5%8F%8B%E6%9C%9F%20%E6%AF%8D%E5%B8%A6%23) `49.7K 🔥` `+47%`
1. [孙怡喜欢的都长一个样子](https://s.weibo.com/weibo?q=%23%E5%AD%99%E6%80%A1%E5%96%9C%E6%AC%A2%E7%9A%84%E9%83%BD%E9%95%BF%E4%B8%80%E4%B8%AA%E6%A0%B7%E5%AD%90%23) `57.7K 🔥`
1. [税务总局回应个税APP更名](https://s.weibo.com/weibo?q=%23%E7%A8%8E%E5%8A%A1%E6%80%BB%E5%B1%80%E5%9B%9E%E5%BA%94%E4%B8%AA%E7%A8%8EAPP%E6%9B%B4%E5%90%8D%23) `52.9K 🔥`

Updated at 2026-12-28 07:23:39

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
