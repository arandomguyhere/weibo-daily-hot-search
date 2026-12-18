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

1. [华境S五座上市标配华为乾崑技术](https://s.weibo.com/weibo?q=%23%E5%8D%8E%E5%A2%83S%E4%BA%94%E5%BA%A7%E4%B8%8A%E5%B8%82%E6%A0%87%E9%85%8D%E5%8D%8E%E4%B8%BA%E4%B9%BE%E5%B4%91%E6%8A%80%E6%9C%AF%23) `108.4K 🔥` `NEW`
1. [日本北海道7.2级地震现场画面](https://s.weibo.com/weibo?q=%23%E6%97%A5%E6%9C%AC%E5%8C%97%E6%B5%B7%E9%81%937.2%E7%BA%A7%E5%9C%B0%E9%9C%87%E7%8E%B0%E5%9C%BA%E7%94%BB%E9%9D%A2%23) `60.6K 🔥` `NEW`
1. [考研时间](https://s.weibo.com/weibo?q=%23%E8%80%83%E7%A0%94%E6%97%B6%E9%97%B4%23) `52.6K 🔥` `NEW`
1. [刘宇宁回丹东哭了](https://s.weibo.com/weibo?q=%23%E5%88%98%E5%AE%87%E5%AE%81%E5%9B%9E%E4%B8%B9%E4%B8%9C%E5%93%AD%E4%BA%86%23) `47.1K 🔥` `NEW`
1. [白小纯不会跟朋友说自己的痛苦](https://s.weibo.com/weibo?q=%23%E7%99%BD%E5%B0%8F%E7%BA%AF%E4%B8%8D%E4%BC%9A%E8%B7%9F%E6%9C%8B%E5%8F%8B%E8%AF%B4%E8%87%AA%E5%B7%B1%E7%9A%84%E7%97%9B%E8%8B%A6%23) `37.7K 🔥` `NEW`
1. [薛记炒货红薯条韩国走红](https://s.weibo.com/weibo?q=%23%E8%96%9B%E8%AE%B0%E7%82%92%E8%B4%A7%E7%BA%A2%E8%96%AF%E6%9D%A1%E9%9F%A9%E5%9B%BD%E8%B5%B0%E7%BA%A2%23) `31.4K 🔥` `NEW`
1. [王一博和美之夜送祝福](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E4%B8%80%E5%8D%9A%E5%92%8C%E7%BE%8E%E4%B9%8B%E5%A4%9C%E9%80%81%E7%A5%9D%E7%A6%8F%23) `31.1K 🔥` `NEW`
1. [查颈椎被医生建议顺便查脑子](https://s.weibo.com/weibo?q=%23%E6%9F%A5%E9%A2%88%E6%A4%8E%E8%A2%AB%E5%8C%BB%E7%94%9F%E5%BB%BA%E8%AE%AE%E9%A1%BA%E4%BE%BF%E6%9F%A5%E8%84%91%E5%AD%90%23) `31.1K 🔥` `NEW`
1. [海外博主纷纷点赞中国汽车](https://s.weibo.com/weibo?q=%23%E6%B5%B7%E5%A4%96%E5%8D%9A%E4%B8%BB%E7%BA%B7%E7%BA%B7%E7%82%B9%E8%B5%9E%E4%B8%AD%E5%9B%BD%E6%B1%BD%E8%BD%A6%23) `31.1K 🔥` `NEW`
1. [野桃发文道歉](https://s.weibo.com/weibo?q=%23%E9%87%8E%E6%A1%83%E5%8F%91%E6%96%87%E9%81%93%E6%AD%89%23) `31.1K 🔥` `NEW`
1. [花少北复播 网友玩小花妹妹梗](https://s.weibo.com/weibo?q=%23%E8%8A%B1%E5%B0%91%E5%8C%97%E5%A4%8D%E6%92%AD%20%E7%BD%91%E5%8F%8B%E7%8E%A9%E5%B0%8F%E8%8A%B1%E5%A6%B9%E5%A6%B9%E6%A2%97%23) `31.1K 🔥` `NEW`
1. [在外裤里穿宽松的裤子才会暖和](https://s.weibo.com/weibo?q=%23%E5%9C%A8%E5%A4%96%E8%A3%A4%E9%87%8C%E7%A9%BF%E5%AE%BD%E6%9D%BE%E7%9A%84%E8%A3%A4%E5%AD%90%E6%89%8D%E4%BC%9A%E6%9A%96%E5%92%8C%23) `292.9K 🔥` `+141%`
1. [2027年三农工作怎么干](https://s.weibo.com/weibo?q=%232027%E5%B9%B4%E4%B8%89%E5%86%9C%E5%B7%A5%E4%BD%9C%E6%80%8E%E4%B9%88%E5%B9%B2%23) `244.0K 🔥` `+26%`
1. [QQ音乐2026年度单曲播放量TOP50](https://s.weibo.com/weibo?q=%23QQ%E9%9F%B3%E4%B9%902026%E5%B9%B4%E5%BA%A6%E5%8D%95%E6%9B%B2%E6%92%AD%E6%94%BE%E9%87%8FTOP50%23) `409.4K 🔥`
1. [章莹颖遇害近10年连头发都找不到](https://s.weibo.com/weibo?q=%23%E7%AB%A0%E8%8E%B9%E9%A2%96%E9%81%87%E5%AE%B3%E8%BF%9110%E5%B9%B4%E8%BF%9E%E5%A4%B4%E5%8F%91%E9%83%BD%E6%89%BE%E4%B8%8D%E5%88%B0%23) `86.4K 🔥` `-28%`
1. [日本北海道7.2级地震](https://s.weibo.com/weibo?q=%23%E6%97%A5%E6%9C%AC%E5%8C%97%E6%B5%B7%E9%81%937.2%E7%BA%A7%E5%9C%B0%E9%9C%87%23) `69.2K 🔥` `-42%`
1. [曝短剧演员赵早儿死因](https://s.weibo.com/weibo?q=%23%E6%9B%9D%E7%9F%AD%E5%89%A7%E6%BC%94%E5%91%98%E8%B5%B5%E6%97%A9%E5%84%BF%E6%AD%BB%E5%9B%A0%23) `68.8K 🔥` `-51%`
1. [大多数985高校已本研倒挂](https://s.weibo.com/weibo?q=%23%E5%A4%A7%E5%A4%9A%E6%95%B0985%E9%AB%98%E6%A0%A1%E5%B7%B2%E6%9C%AC%E7%A0%94%E5%80%92%E6%8C%82%23) `68.3K 🔥` `-44%`
1. [男子订婚后因是试管婴儿被退婚](https://s.weibo.com/weibo?q=%23%E7%94%B7%E5%AD%90%E8%AE%A2%E5%A9%9A%E5%90%8E%E5%9B%A0%E6%98%AF%E8%AF%95%E7%AE%A1%E5%A9%B4%E5%84%BF%E8%A2%AB%E9%80%80%E5%A9%9A%23) `47.1K 🔥` `-82%`
1. [外交部连发4个严重](https://s.weibo.com/weibo?q=%23%E5%A4%96%E4%BA%A4%E9%83%A8%E8%BF%9E%E5%8F%914%E4%B8%AA%E4%B8%A5%E9%87%8D%23) `46.9K 🔥` `-35%`
1. [孔刘宋慧乔新剧半裸镜头](https://s.weibo.com/weibo?q=%23%E5%AD%94%E5%88%98%E5%AE%8B%E6%85%A7%E4%B9%94%E6%96%B0%E5%89%A7%E5%8D%8A%E8%A3%B8%E9%95%9C%E5%A4%B4%23) `46.7K 🔥` `-58%`
1. [917吨猪肉跨三省无人拦](https://s.weibo.com/weibo?q=%23917%E5%90%A8%E7%8C%AA%E8%82%89%E8%B7%A8%E4%B8%89%E7%9C%81%E6%97%A0%E4%BA%BA%E6%8B%A6%23) `46.5K 🔥` `-35%`
1. [梁杰财葬礼](https://s.weibo.com/weibo?q=%23%E6%A2%81%E6%9D%B0%E8%B4%A2%E8%91%AC%E7%A4%BC%23) `46.3K 🔥` `-55%`
1. [5年初恋死在30分钟视频里](https://s.weibo.com/weibo?q=%235%E5%B9%B4%E5%88%9D%E6%81%8B%E6%AD%BB%E5%9C%A830%E5%88%86%E9%92%9F%E8%A7%86%E9%A2%91%E9%87%8C%23) `46.2K 🔥` `-44%`
1. [虞书欣神之十秒](https://s.weibo.com/weibo?q=%23%E8%99%9E%E4%B9%A6%E6%AC%A3%E7%A5%9E%E4%B9%8B%E5%8D%81%E7%A7%92%23) `46.0K 🔥` `-69%`
1. [suk 青稚白小纯](https://s.weibo.com/weibo?q=%23suk%20%E9%9D%92%E7%A8%9A%E7%99%BD%E5%B0%8F%E7%BA%AF%23) `44.9K 🔥` `-70%`
1. [高迪公关晒与大美聊天记录](https://s.weibo.com/weibo?q=%23%E9%AB%98%E8%BF%AA%E5%85%AC%E5%85%B3%E6%99%92%E4%B8%8E%E5%A4%A7%E7%BE%8E%E8%81%8A%E5%A4%A9%E8%AE%B0%E5%BD%95%23) `42.6K 🔥` `-60%`
1. [章莹颖父亲想到女儿还在垃圾场就愧疚](https://s.weibo.com/weibo?q=%23%E7%AB%A0%E8%8E%B9%E9%A2%96%E7%88%B6%E4%BA%B2%E6%83%B3%E5%88%B0%E5%A5%B3%E5%84%BF%E8%BF%98%E5%9C%A8%E5%9E%83%E5%9C%BE%E5%9C%BA%E5%B0%B1%E6%84%A7%E7%96%9A%23) `42.3K 🔥` `-38%`
1. [网贷坦白金额只有实际十分之一](https://s.weibo.com/weibo?q=%23%E7%BD%91%E8%B4%B7%E5%9D%A6%E7%99%BD%E9%87%91%E9%A2%9D%E5%8F%AA%E6%9C%89%E5%AE%9E%E9%99%85%E5%8D%81%E5%88%86%E4%B9%8B%E4%B8%80%23) `41.5K 🔥` `-44%`
1. [贷款70万买迈巴赫跑网约车](https://s.weibo.com/weibo?q=%23%E8%B4%B7%E6%AC%BE70%E4%B8%87%E4%B9%B0%E8%BF%88%E5%B7%B4%E8%B5%AB%E8%B7%91%E7%BD%91%E7%BA%A6%E8%BD%A6%23) `41.4K 🔥` `-45%`
1. [孔刘宋慧乔床戏](https://s.weibo.com/weibo?q=%23%E5%AD%94%E5%88%98%E5%AE%8B%E6%85%A7%E4%B9%94%E5%BA%8A%E6%88%8F%23) `41.2K 🔥` `-46%`
1. [张天阳晒虞书欣演唱会plog](https://s.weibo.com/weibo?q=%23%E5%BC%A0%E5%A4%A9%E9%98%B3%E6%99%92%E8%99%9E%E4%B9%A6%E6%AC%A3%E6%BC%94%E5%94%B1%E4%BC%9Aplog%23) `40.6K 🔥` `-40%`
1. [何猷君甲亢哥因C罗相互攀比](https://s.weibo.com/weibo?q=%23%E4%BD%95%E7%8C%B7%E5%90%9B%E7%94%B2%E4%BA%A2%E5%93%A5%E5%9B%A0C%E7%BD%97%E7%9B%B8%E4%BA%92%E6%94%80%E6%AF%94%23) `39.9K 🔥` `-66%`
1. [俄士兵临终说我爱你妻子吼怎么拿钱](https://s.weibo.com/weibo?q=%23%E4%BF%84%E5%A3%AB%E5%85%B5%E4%B8%B4%E7%BB%88%E8%AF%B4%E6%88%91%E7%88%B1%E4%BD%A0%E5%A6%BB%E5%AD%90%E5%90%BC%E6%80%8E%E4%B9%88%E6%8B%BF%E9%92%B1%23) `39.6K 🔥` `-44%`
1. [朱志鑫是有多贵](https://s.weibo.com/weibo?q=%23%E6%9C%B1%E5%BF%97%E9%91%AB%E6%98%AF%E6%9C%89%E5%A4%9A%E8%B4%B5%23) `39.3K 🔥` `-45%`
1. [日军挖走南京大屠杀泥土建造观音](https://s.weibo.com/weibo?q=%23%E6%97%A5%E5%86%9B%E6%8C%96%E8%B5%B0%E5%8D%97%E4%BA%AC%E5%A4%A7%E5%B1%A0%E6%9D%80%E6%B3%A5%E5%9C%9F%E5%BB%BA%E9%80%A0%E8%A7%82%E9%9F%B3%23) `38.2K 🔥` `-44%`
1. [黄子韬徐艺洋儿子长这么高了](https://s.weibo.com/weibo?q=%23%E9%BB%84%E5%AD%90%E9%9F%AC%E5%BE%90%E8%89%BA%E6%B4%8B%E5%84%BF%E5%AD%90%E9%95%BF%E8%BF%99%E4%B9%88%E9%AB%98%E4%BA%86%23) `36.4K 🔥` `-69%`
1. [牙线估计没有几个人能用对](https://s.weibo.com/weibo?q=%23%E7%89%99%E7%BA%BF%E4%BC%B0%E8%AE%A1%E6%B2%A1%E6%9C%89%E5%87%A0%E4%B8%AA%E4%BA%BA%E8%83%BD%E7%94%A8%E5%AF%B9%23) `36.4K 🔥` `-34%`
1. [10亿实业利润仅5000万](https://s.weibo.com/weibo?q=%2310%E4%BA%BF%E5%AE%9E%E4%B8%9A%E5%88%A9%E6%B6%A6%E4%BB%855000%E4%B8%87%23) `36.3K 🔥` `-27%`
1. [看易立竞采访电竞小子那段了吗](https://s.weibo.com/weibo?q=%23%E7%9C%8B%E6%98%93%E7%AB%8B%E7%AB%9E%E9%87%87%E8%AE%BF%E7%94%B5%E7%AB%9E%E5%B0%8F%E5%AD%90%E9%82%A3%E6%AE%B5%E4%BA%86%E5%90%97%23) `36.3K 🔥` `-46%`
1. [大美怒斥高迪骂她妈](https://s.weibo.com/weibo?q=%23%E5%A4%A7%E7%BE%8E%E6%80%92%E6%96%A5%E9%AB%98%E8%BF%AA%E9%AA%82%E5%A5%B9%E5%A6%88%23) `36.2K 🔥` `-53%`
1. [TFBOYS 私下聚会](https://s.weibo.com/weibo?q=%23TFBOYS%20%E7%A7%81%E4%B8%8B%E8%81%9A%E4%BC%9A%23) `34.5K 🔥` `-71%`
1. [suk说训练像坐牢](https://s.weibo.com/weibo?q=%23suk%E8%AF%B4%E8%AE%AD%E7%BB%83%E5%83%8F%E5%9D%90%E7%89%A2%23) `33.3K 🔥` `-68%`
1. [日本地震](https://s.weibo.com/weibo?q=%23%E6%97%A5%E6%9C%AC%E5%9C%B0%E9%9C%87%23) `32.7K 🔥` `-29%`
1. [花少北回应被指回来圈钱](https://s.weibo.com/weibo?q=%23%E8%8A%B1%E5%B0%91%E5%8C%97%E5%9B%9E%E5%BA%94%E8%A2%AB%E6%8C%87%E5%9B%9E%E6%9D%A5%E5%9C%88%E9%92%B1%23) `32.6K 🔥` `-51%`
1. [买车的底层逻辑不一样了](https://s.weibo.com/weibo?q=%23%E4%B9%B0%E8%BD%A6%E7%9A%84%E5%BA%95%E5%B1%82%E9%80%BB%E8%BE%91%E4%B8%8D%E4%B8%80%E6%A0%B7%E4%BA%86%23) `31.8K 🔥` `-48%`
1. [时代峰峻工作人员关直播速度](https://s.weibo.com/weibo?q=%23%E6%97%B6%E4%BB%A3%E5%B3%B0%E5%B3%BB%E5%B7%A5%E4%BD%9C%E4%BA%BA%E5%91%98%E5%85%B3%E7%9B%B4%E6%92%AD%E9%80%9F%E5%BA%A6%23) `31.7K 🔥` `-52%`
1. [井柏然背后拥抱迟蓬引争议](https://s.weibo.com/weibo?q=%23%E4%BA%95%E6%9F%8F%E7%84%B6%E8%83%8C%E5%90%8E%E6%8B%A5%E6%8A%B1%E8%BF%9F%E8%93%AC%E5%BC%95%E4%BA%89%E8%AE%AE%23) `31.1K 🔥` `-40%`
1. [周震南真男人](https://s.weibo.com/weibo?q=%23%E5%91%A8%E9%9C%87%E5%8D%97%E7%9C%9F%E7%94%B7%E4%BA%BA%23) `31.1K 🔥` `-58%`
1. [无痕状态](https://s.weibo.com/weibo?q=%23%E6%97%A0%E7%97%95%E7%8A%B6%E6%80%81%23) `31.1K 🔥` `-40%`
1. [2027年KPL春季赛](https://s.weibo.com/weibo?q=%232027%E5%B9%B4KPL%E6%98%A5%E5%AD%A3%E8%B5%9B%23) `31.1K 🔥` `-26%`

Updated at 2026-12-19 06:29:13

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
