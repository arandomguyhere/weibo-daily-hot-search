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

1. [司马懿直播被封禁](https://s.weibo.com/weibo?q=%23%E5%8F%B8%E9%A9%AC%E6%87%BF%E7%9B%B4%E6%92%AD%E8%A2%AB%E5%B0%81%E7%A6%81%23) `483.4K 🔥` `NEW`
1. [中国半导体行业协会发表最新声明](https://s.weibo.com/weibo?q=%23%E4%B8%AD%E5%9B%BD%E5%8D%8A%E5%AF%BC%E4%BD%93%E8%A1%8C%E4%B8%9A%E5%8D%8F%E4%BC%9A%E5%8F%91%E8%A1%A8%E6%9C%80%E6%96%B0%E5%A3%B0%E6%98%8E%23) `266.2K 🔥` `NEW`
1. [多项交通重点项目取得进展](https://s.weibo.com/weibo?q=%23%E5%A4%9A%E9%A1%B9%E4%BA%A4%E9%80%9A%E9%87%8D%E7%82%B9%E9%A1%B9%E7%9B%AE%E5%8F%96%E5%BE%97%E8%BF%9B%E5%B1%95%23) `190.3K 🔥` `NEW`
1. [王楚然 出圈](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E6%A5%9A%E7%84%B6%20%E5%87%BA%E5%9C%88%23) `177.1K 🔥` `NEW`
1. [剧集大盘跌破一亿](https://s.weibo.com/weibo?q=%23%E5%89%A7%E9%9B%86%E5%A4%A7%E7%9B%98%E8%B7%8C%E7%A0%B4%E4%B8%80%E4%BA%BF%23) `133.9K 🔥` `NEW`
1. [苏梅岛](https://s.weibo.com/weibo?q=%23%E8%8B%8F%E6%A2%85%E5%B2%9B%23) `124.8K 🔥` `NEW`
1. [王鸥变样了](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E9%B8%A5%E5%8F%98%E6%A0%B7%E4%BA%86%23) `119.9K 🔥` `NEW`
1. [李乃文在暗示谁](https://s.weibo.com/weibo?q=%23%E6%9D%8E%E4%B9%83%E6%96%87%E5%9C%A8%E6%9A%97%E7%A4%BA%E8%B0%81%23) `118.4K 🔥` `NEW`
1. [字节23.32亿上海拿地](https://s.weibo.com/weibo?q=%23%E5%AD%97%E8%8A%8223.32%E4%BA%BF%E4%B8%8A%E6%B5%B7%E6%8B%BF%E5%9C%B0%23) `112.8K 🔥` `NEW`
1. [高中生确诊白血病后冻精家人发声](https://s.weibo.com/weibo?q=%23%E9%AB%98%E4%B8%AD%E7%94%9F%E7%A1%AE%E8%AF%8A%E7%99%BD%E8%A1%80%E7%97%85%E5%90%8E%E5%86%BB%E7%B2%BE%E5%AE%B6%E4%BA%BA%E5%8F%91%E5%A3%B0%23) `110.6K 🔥` `NEW`
1. [妇科检查的鸭嘴钳](https://s.weibo.com/weibo?q=%23%E5%A6%87%E7%A7%91%E6%A3%80%E6%9F%A5%E7%9A%84%E9%B8%AD%E5%98%B4%E9%92%B3%23) `110.5K 🔥` `NEW`
1. [卢昱晓说拍完轧戏不减肥就会没工作](https://s.weibo.com/weibo?q=%23%E5%8D%A2%E6%98%B1%E6%99%93%E8%AF%B4%E6%8B%8D%E5%AE%8C%E8%BD%A7%E6%88%8F%E4%B8%8D%E5%87%8F%E8%82%A5%E5%B0%B1%E4%BC%9A%E6%B2%A1%E5%B7%A5%E4%BD%9C%23) `110.2K 🔥` `NEW`
1. [多地医保缴费年限延至男30女25](https://s.weibo.com/weibo?q=%23%E5%A4%9A%E5%9C%B0%E5%8C%BB%E4%BF%9D%E7%BC%B4%E8%B4%B9%E5%B9%B4%E9%99%90%E5%BB%B6%E8%87%B3%E7%94%B730%E5%A5%B325%23) `109.7K 🔥` `NEW`
1. [张昊玥辟谣活杀鳄鱼](https://s.weibo.com/weibo?q=%23%E5%BC%A0%E6%98%8A%E7%8E%A5%E8%BE%9F%E8%B0%A3%E6%B4%BB%E6%9D%80%E9%B3%84%E9%B1%BC%23) `109.6K 🔥` `NEW`
1. [文王](https://s.weibo.com/weibo?q=%23%E6%96%87%E7%8E%8B%23) `109.4K 🔥` `NEW`
1. [麦当劳8年前卖大陆业务又买回](https://s.weibo.com/weibo?q=%23%E9%BA%A6%E5%BD%93%E5%8A%B38%E5%B9%B4%E5%89%8D%E5%8D%96%E5%A4%A7%E9%99%86%E4%B8%9A%E5%8A%A1%E5%8F%88%E4%B9%B0%E5%9B%9E%23) `109.1K 🔥` `NEW`
1. [星光大赏外网万转神图](https://s.weibo.com/weibo?q=%23%E6%98%9F%E5%85%89%E5%A4%A7%E8%B5%8F%E5%A4%96%E7%BD%91%E4%B8%87%E8%BD%AC%E7%A5%9E%E5%9B%BE%23) `102.3K 🔥` `NEW`
1. [冰岛警方射杀一大一小两头北极熊](https://s.weibo.com/weibo?q=%23%E5%86%B0%E5%B2%9B%E8%AD%A6%E6%96%B9%E5%B0%84%E6%9D%80%E4%B8%80%E5%A4%A7%E4%B8%80%E5%B0%8F%E4%B8%A4%E5%A4%B4%E5%8C%97%E6%9E%81%E7%86%8A%23) `97.9K 🔥` `NEW`
1. [张昊玥直播砍鳄鱼](https://s.weibo.com/weibo?q=%23%E5%BC%A0%E6%98%8A%E7%8E%A5%E7%9B%B4%E6%92%AD%E7%A0%8D%E9%B3%84%E9%B1%BC%23) `97.9K 🔥` `NEW`
1. [京东称追觅付出沉重代价](https://s.weibo.com/weibo?q=%23%E4%BA%AC%E4%B8%9C%E7%A7%B0%E8%BF%BD%E8%A7%85%E4%BB%98%E5%87%BA%E6%B2%89%E9%87%8D%E4%BB%A3%E4%BB%B7%23) `97.8K 🔥` `NEW`
1. [30岁独生女创业失败考编也没进](https://s.weibo.com/weibo?q=%2330%E5%B2%81%E7%8B%AC%E7%94%9F%E5%A5%B3%E5%88%9B%E4%B8%9A%E5%A4%B1%E8%B4%A5%E8%80%83%E7%BC%96%E4%B9%9F%E6%B2%A1%E8%BF%9B%23) `97.8K 🔥` `NEW`
1. [张凌赫外网断层](https://s.weibo.com/weibo?q=%23%E5%BC%A0%E5%87%8C%E8%B5%AB%E5%A4%96%E7%BD%91%E6%96%AD%E5%B1%82%23) `97.7K 🔥` `NEW`
1. [小公司老板能抠门到什么地步](https://s.weibo.com/weibo?q=%23%E5%B0%8F%E5%85%AC%E5%8F%B8%E8%80%81%E6%9D%BF%E8%83%BD%E6%8A%A0%E9%97%A8%E5%88%B0%E4%BB%80%E4%B9%88%E5%9C%B0%E6%AD%A5%23) `97.6K 🔥` `NEW`
1. [赵丽颖谭松韵同框](https://s.weibo.com/weibo?q=%23%E8%B5%B5%E4%B8%BD%E9%A2%96%E8%B0%AD%E6%9D%BE%E9%9F%B5%E5%90%8C%E6%A1%86%23) `97.6K 🔥` `NEW`
1. [文王 一周涨粉600万](https://s.weibo.com/weibo?q=%23%E6%96%87%E7%8E%8B%20%E4%B8%80%E5%91%A8%E6%B6%A8%E7%B2%89600%E4%B8%87%23) `95.5K 🔥` `NEW`
1. [ally自曝39岁恋综资料24岁](https://s.weibo.com/weibo?q=%23ally%E8%87%AA%E6%9B%9D39%E5%B2%81%E6%81%8B%E7%BB%BC%E8%B5%84%E6%96%9924%E5%B2%81%23) `81.1K 🔥` `NEW`
1. [妈妈翻看自闭症女儿小时候的视频](https://s.weibo.com/weibo?q=%23%E5%A6%88%E5%A6%88%E7%BF%BB%E7%9C%8B%E8%87%AA%E9%97%AD%E7%97%87%E5%A5%B3%E5%84%BF%E5%B0%8F%E6%97%B6%E5%80%99%E7%9A%84%E8%A7%86%E9%A2%91%23) `78.0K 🔥` `NEW`
1. [浏阳烟花厂爆炸73名公职人员被问责](https://s.weibo.com/weibo?q=%23%E6%B5%8F%E9%98%B3%E7%83%9F%E8%8A%B1%E5%8E%82%E7%88%86%E7%82%B873%E5%90%8D%E5%85%AC%E8%81%8C%E4%BA%BA%E5%91%98%E8%A2%AB%E9%97%AE%E8%B4%A3%23) `77.6K 🔥` `NEW`
1. [乒协因赛风赛纪处罚周雨张炜](https://s.weibo.com/weibo?q=%23%E4%B9%92%E5%8D%8F%E5%9B%A0%E8%B5%9B%E9%A3%8E%E8%B5%9B%E7%BA%AA%E5%A4%84%E7%BD%9A%E5%91%A8%E9%9B%A8%E5%BC%A0%E7%82%9C%23) `77.4K 🔥` `NEW`
1. [谢楠怎么了](https://s.weibo.com/weibo?q=%23%E8%B0%A2%E6%A5%A0%E6%80%8E%E4%B9%88%E4%BA%86%23) `76.6K 🔥` `NEW`
1. [拉宏戴假发模仿青稚](https://s.weibo.com/weibo?q=%23%E6%8B%89%E5%AE%8F%E6%88%B4%E5%81%87%E5%8F%91%E6%A8%A1%E4%BB%BF%E9%9D%92%E7%A8%9A%23) `75.8K 🔥` `NEW`
1. [电竞选手不该是流量变现的耗材](https://s.weibo.com/weibo?q=%23%E7%94%B5%E7%AB%9E%E9%80%89%E6%89%8B%E4%B8%8D%E8%AF%A5%E6%98%AF%E6%B5%81%E9%87%8F%E5%8F%98%E7%8E%B0%E7%9A%84%E8%80%97%E6%9D%90%23) `75.0K 🔥` `NEW`
1. [PEL选手不服处罚可内部申诉](https://s.weibo.com/weibo?q=%23PEL%E9%80%89%E6%89%8B%E4%B8%8D%E6%9C%8D%E5%A4%84%E7%BD%9A%E5%8F%AF%E5%86%85%E9%83%A8%E7%94%B3%E8%AF%89%23) `74.5K 🔥` `NEW`
1. [星光大赏 鼻子](https://s.weibo.com/weibo?q=%23%E6%98%9F%E5%85%89%E5%A4%A7%E8%B5%8F%20%E9%BC%BB%E5%AD%90%23) `73.7K 🔥` `NEW`
1. [京东旗下公司间接持股追觅](https://s.weibo.com/weibo?q=%23%E4%BA%AC%E4%B8%9C%E6%97%97%E4%B8%8B%E5%85%AC%E5%8F%B8%E9%97%B4%E6%8E%A5%E6%8C%81%E8%82%A1%E8%BF%BD%E8%A7%85%23) `71.7K 🔥` `NEW`
1. [张萌青稚王子璇初次见面合照](https://s.weibo.com/weibo?q=%23%E5%BC%A0%E8%90%8C%E9%9D%92%E7%A8%9A%E7%8E%8B%E5%AD%90%E7%92%87%E5%88%9D%E6%AC%A1%E8%A7%81%E9%9D%A2%E5%90%88%E7%85%A7%23) `71.3K 🔥` `NEW`
1. [厉娜18号删三百多条微博](https://s.weibo.com/weibo?q=%23%E5%8E%89%E5%A8%9C18%E5%8F%B7%E5%88%A0%E4%B8%89%E7%99%BE%E5%A4%9A%E6%9D%A1%E5%BE%AE%E5%8D%9A%23) `69.3K 🔥` `NEW`
1. [羊年纪念钞](https://s.weibo.com/weibo?q=%23%E7%BE%8A%E5%B9%B4%E7%BA%AA%E5%BF%B5%E9%92%9E%23) `69.2K 🔥` `NEW`
1. [李乃文成毅走戏两个人吵美了](https://s.weibo.com/weibo?q=%23%E6%9D%8E%E4%B9%83%E6%96%87%E6%88%90%E6%AF%85%E8%B5%B0%E6%88%8F%E4%B8%A4%E4%B8%AA%E4%BA%BA%E5%90%B5%E7%BE%8E%E4%BA%86%23) `69.0K 🔥` `NEW`
1. [沈阳保洁大叔母亲像极了伯爵夫人](https://s.weibo.com/weibo?q=%23%E6%B2%88%E9%98%B3%E4%BF%9D%E6%B4%81%E5%A4%A7%E5%8F%94%E6%AF%8D%E4%BA%B2%E5%83%8F%E6%9E%81%E4%BA%86%E4%BC%AF%E7%88%B5%E5%A4%AB%E4%BA%BA%23) `68.7K 🔥` `NEW`
1. [Angelababy问小海绵在家乖不乖](https://s.weibo.com/weibo?q=%23Angelababy%E9%97%AE%E5%B0%8F%E6%B5%B7%E7%BB%B5%E5%9C%A8%E5%AE%B6%E4%B9%96%E4%B8%8D%E4%B9%96%23) `68.5K 🔥` `NEW`
1. [许飞看厉娜的眼神都变了](https://s.weibo.com/weibo?q=%23%E8%AE%B8%E9%A3%9E%E7%9C%8B%E5%8E%89%E5%A8%9C%E7%9A%84%E7%9C%BC%E7%A5%9E%E9%83%BD%E5%8F%98%E4%BA%86%23) `68.5K 🔥` `NEW`
1. [BLG官宣多位选手加入](https://s.weibo.com/weibo?q=%23BLG%E5%AE%98%E5%AE%A3%E5%A4%9A%E4%BD%8D%E9%80%89%E6%89%8B%E5%8A%A0%E5%85%A5%23) `60.7K 🔥` `NEW`
1. [京东为什么救追觅](https://s.weibo.com/weibo?q=%23%E4%BA%AC%E4%B8%9C%E4%B8%BA%E4%BB%80%E4%B9%88%E6%95%91%E8%BF%BD%E8%A7%85%23) `60.6K 🔥` `NEW`
1. [终于知道为什么老师要有单独的食堂](https://s.weibo.com/weibo?q=%23%E7%BB%88%E4%BA%8E%E7%9F%A5%E9%81%93%E4%B8%BA%E4%BB%80%E4%B9%88%E8%80%81%E5%B8%88%E8%A6%81%E6%9C%89%E5%8D%95%E7%8B%AC%E7%9A%84%E9%A3%9F%E5%A0%82%23) `60.4K 🔥` `NEW`
1. [为什么很多女性抗拒妇科检查](https://s.weibo.com/weibo?q=%23%E4%B8%BA%E4%BB%80%E4%B9%88%E5%BE%88%E5%A4%9A%E5%A5%B3%E6%80%A7%E6%8A%97%E6%8B%92%E5%A6%87%E7%A7%91%E6%A3%80%E6%9F%A5%23) `55.7K 🔥` `NEW`
1. [内娱能不能像王晶那样直接点名](https://s.weibo.com/weibo?q=%23%E5%86%85%E5%A8%B1%E8%83%BD%E4%B8%8D%E8%83%BD%E5%83%8F%E7%8E%8B%E6%99%B6%E9%82%A3%E6%A0%B7%E7%9B%B4%E6%8E%A5%E7%82%B9%E5%90%8D%23) `55.0K 🔥` `NEW`
1. [女子存款少1700元点钞机后找回](https://s.weibo.com/weibo?q=%23%E5%A5%B3%E5%AD%90%E5%AD%98%E6%AC%BE%E5%B0%911700%E5%85%83%E7%82%B9%E9%92%9E%E6%9C%BA%E5%90%8E%E6%89%BE%E5%9B%9E%23) `54.8K 🔥` `NEW`

Updated at 2026-12-23 02:03:05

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
