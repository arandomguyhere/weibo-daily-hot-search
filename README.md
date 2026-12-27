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

1. [白小纯 没空](https://s.weibo.com/weibo?q=%23%E7%99%BD%E5%B0%8F%E7%BA%AF%20%E6%B2%A1%E7%A9%BA%23) `1.2M 🔥` `NEW`
1. [买短途高铁蹭商务座饭将成历史](https://s.weibo.com/weibo?q=%23%E4%B9%B0%E7%9F%AD%E9%80%94%E9%AB%98%E9%93%81%E8%B9%AD%E5%95%86%E5%8A%A1%E5%BA%A7%E9%A5%AD%E5%B0%86%E6%88%90%E5%8E%86%E5%8F%B2%23) `854.3K 🔥` `NEW`
1. [以智能制造激活工业新动能](https://s.weibo.com/weibo?q=%23%E4%BB%A5%E6%99%BA%E8%83%BD%E5%88%B6%E9%80%A0%E6%BF%80%E6%B4%BB%E5%B7%A5%E4%B8%9A%E6%96%B0%E5%8A%A8%E8%83%BD%23) `676.1K 🔥` `NEW`
1. [马斯克预测2035工作成爱好](https://s.weibo.com/weibo?q=%23%E9%A9%AC%E6%96%AF%E5%85%8B%E9%A2%84%E6%B5%8B2035%E5%B7%A5%E4%BD%9C%E6%88%90%E7%88%B1%E5%A5%BD%23) `584.6K 🔥` `NEW`
1. [马斯克预判AI明年走向](https://s.weibo.com/weibo?q=%23%E9%A9%AC%E6%96%AF%E5%85%8B%E9%A2%84%E5%88%A4AI%E6%98%8E%E5%B9%B4%E8%B5%B0%E5%90%91%23) `423.4K 🔥` `NEW`
1. [打铁花演员全身着火跳入湖中](https://s.weibo.com/weibo?q=%23%E6%89%93%E9%93%81%E8%8A%B1%E6%BC%94%E5%91%98%E5%85%A8%E8%BA%AB%E7%9D%80%E7%81%AB%E8%B7%B3%E5%85%A5%E6%B9%96%E4%B8%AD%23) `376.2K 🔥` `NEW`
1. [TES宣布JackeyLove离队](https://s.weibo.com/weibo?q=%23TES%E5%AE%A3%E5%B8%83JackeyLove%E7%A6%BB%E9%98%9F%23) `331.7K 🔥` `NEW`
1. [国家队持仓家底披露](https://s.weibo.com/weibo?q=%23%E5%9B%BD%E5%AE%B6%E9%98%9F%E6%8C%81%E4%BB%93%E5%AE%B6%E5%BA%95%E6%8A%AB%E9%9C%B2%23) `305.5K 🔥` `NEW`
1. [韩雨彤说和曾辉首次约会零肢体接触](https://s.weibo.com/weibo?q=%23%E9%9F%A9%E9%9B%A8%E5%BD%A4%E8%AF%B4%E5%92%8C%E6%9B%BE%E8%BE%89%E9%A6%96%E6%AC%A1%E7%BA%A6%E4%BC%9A%E9%9B%B6%E8%82%A2%E4%BD%93%E6%8E%A5%E8%A7%A6%23) `227.1K 🔥` `NEW`
1. [向野的我们露营带走排泄物](https://s.weibo.com/weibo?q=%23%E5%90%91%E9%87%8E%E7%9A%84%E6%88%91%E4%BB%AC%E9%9C%B2%E8%90%A5%E5%B8%A6%E8%B5%B0%E6%8E%92%E6%B3%84%E7%89%A9%23) `227.0K 🔥` `NEW`
1. [曝孙怡吴宜泽恋情](https://s.weibo.com/weibo?q=%23%E6%9B%9D%E5%AD%99%E6%80%A1%E5%90%B4%E5%AE%9C%E6%B3%BD%E6%81%8B%E6%83%85%23) `226.9K 🔥` `NEW`
1. [女大学生感染尖锐湿疣不敢说](https://s.weibo.com/weibo?q=%23%E5%A5%B3%E5%A4%A7%E5%AD%A6%E7%94%9F%E6%84%9F%E6%9F%93%E5%B0%96%E9%94%90%E6%B9%BF%E7%96%A3%E4%B8%8D%E6%95%A2%E8%AF%B4%23) `226.7K 🔥` `NEW`
1. [郑渊洁自责让许飞蒙受不白之冤](https://s.weibo.com/weibo?q=%23%E9%83%91%E6%B8%8A%E6%B4%81%E8%87%AA%E8%B4%A3%E8%AE%A9%E8%AE%B8%E9%A3%9E%E8%92%99%E5%8F%97%E4%B8%8D%E7%99%BD%E4%B9%8B%E5%86%A4%23) `226.6K 🔥` `NEW`
1. [董子健 吴宜泽](https://s.weibo.com/weibo?q=%23%E8%91%A3%E5%AD%90%E5%81%A5%20%E5%90%B4%E5%AE%9C%E6%B3%BD%23) `226.4K 🔥` `NEW`
1. [36岁百万粉丝网红小李教练心梗去世](https://s.weibo.com/weibo?q=%2336%E5%B2%81%E7%99%BE%E4%B8%87%E7%B2%89%E4%B8%9D%E7%BD%91%E7%BA%A2%E5%B0%8F%E6%9D%8E%E6%95%99%E7%BB%83%E5%BF%83%E6%A2%97%E5%8E%BB%E4%B8%96%23) `226.3K 🔥` `NEW`
1. [麦当劳粉丝大会](https://s.weibo.com/weibo?q=%23%E9%BA%A6%E5%BD%93%E5%8A%B3%E7%B2%89%E4%B8%9D%E5%A4%A7%E4%BC%9A%23) `226.2K 🔥` `NEW`
1. [感觉孙怡马上又要发文让吴宜泽滚了](https://s.weibo.com/weibo?q=%23%E6%84%9F%E8%A7%89%E5%AD%99%E6%80%A1%E9%A9%AC%E4%B8%8A%E5%8F%88%E8%A6%81%E5%8F%91%E6%96%87%E8%AE%A9%E5%90%B4%E5%AE%9C%E6%B3%BD%E6%BB%9A%E4%BA%86%23) `226.0K 🔥` `NEW`
1. [百万主播被家暴第二天照样化妆开播](https://s.weibo.com/weibo?q=%23%E7%99%BE%E4%B8%87%E4%B8%BB%E6%92%AD%E8%A2%AB%E5%AE%B6%E6%9A%B4%E7%AC%AC%E4%BA%8C%E5%A4%A9%E7%85%A7%E6%A0%B7%E5%8C%96%E5%A6%86%E5%BC%80%E6%92%AD%23) `225.9K 🔥` `NEW`
1. [AI的工作效率被严重低估了](https://s.weibo.com/weibo?q=%23AI%E7%9A%84%E5%B7%A5%E4%BD%9C%E6%95%88%E7%8E%87%E8%A2%AB%E4%B8%A5%E9%87%8D%E4%BD%8E%E4%BC%B0%E4%BA%86%23) `221.4K 🔥` `NEW`
1. [厉娜是知道飞雪粉多才上的节目](https://s.weibo.com/weibo?q=%23%E5%8E%89%E5%A8%9C%E6%98%AF%E7%9F%A5%E9%81%93%E9%A3%9E%E9%9B%AA%E7%B2%89%E5%A4%9A%E6%89%8D%E4%B8%8A%E7%9A%84%E8%8A%82%E7%9B%AE%23) `209.7K 🔥` `NEW`
1. [郑合惠子任宥纶吵着吵着亲上了](https://s.weibo.com/weibo?q=%23%E9%83%91%E5%90%88%E6%83%A0%E5%AD%90%E4%BB%BB%E5%AE%A5%E7%BA%B6%E5%90%B5%E7%9D%80%E5%90%B5%E7%9D%80%E4%BA%B2%E4%B8%8A%E4%BA%86%23) `209.7K 🔥` `NEW`
1. [文吉儿嘴型被分析后涨粉4000](https://s.weibo.com/weibo?q=%23%E6%96%87%E5%90%89%E5%84%BF%E5%98%B4%E5%9E%8B%E8%A2%AB%E5%88%86%E6%9E%90%E5%90%8E%E6%B6%A8%E7%B2%894000%23) `207.3K 🔥` `NEW`
1. [王楚然 金晨](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E6%A5%9A%E7%84%B6%20%E9%87%91%E6%99%A8%23) `205.7K 🔥` `NEW`
1. [金价几乎拦腰一砍](https://s.weibo.com/weibo?q=%23%E9%87%91%E4%BB%B7%E5%87%A0%E4%B9%8E%E6%8B%A6%E8%85%B0%E4%B8%80%E7%A0%8D%23) `203.3K 🔥` `NEW`
1. [白小纯简介](https://s.weibo.com/weibo?q=%23%E7%99%BD%E5%B0%8F%E7%BA%AF%E7%AE%80%E4%BB%8B%23) `201.2K 🔥` `NEW`
1. [小米YU7GT二手价逼近新车](https://s.weibo.com/weibo?q=%23%E5%B0%8F%E7%B1%B3YU7GT%E4%BA%8C%E6%89%8B%E4%BB%B7%E9%80%BC%E8%BF%91%E6%96%B0%E8%BD%A6%23) `200.7K 🔥` `NEW`
1. [流感高发期玛巴洛沙韦怎么吃](https://s.weibo.com/weibo?q=%23%E6%B5%81%E6%84%9F%E9%AB%98%E5%8F%91%E6%9C%9F%E7%8E%9B%E5%B7%B4%E6%B4%9B%E6%B2%99%E9%9F%A6%E6%80%8E%E4%B9%88%E5%90%83%23) `195.6K 🔥` `NEW`
1. [郑合惠子任宥纶得知恋情曝光的反应](https://s.weibo.com/weibo?q=%23%E9%83%91%E5%90%88%E6%83%A0%E5%AD%90%E4%BB%BB%E5%AE%A5%E7%BA%B6%E5%BE%97%E7%9F%A5%E6%81%8B%E6%83%85%E6%9B%9D%E5%85%89%E7%9A%84%E5%8F%8D%E5%BA%94%23) `195.5K 🔥` `NEW`
1. [日本网友被中国人背诗震住了](https://s.weibo.com/weibo?q=%23%E6%97%A5%E6%9C%AC%E7%BD%91%E5%8F%8B%E8%A2%AB%E4%B8%AD%E5%9B%BD%E4%BA%BA%E8%83%8C%E8%AF%97%E9%9C%87%E4%BD%8F%E4%BA%86%23) `177.0K 🔥` `NEW`
1. [央视暗访企业时一人跑来通风报信](https://s.weibo.com/weibo?q=%23%E5%A4%AE%E8%A7%86%E6%9A%97%E8%AE%BF%E4%BC%81%E4%B8%9A%E6%97%B6%E4%B8%80%E4%BA%BA%E8%B7%91%E6%9D%A5%E9%80%9A%E9%A3%8E%E6%8A%A5%E4%BF%A1%23) `175.9K 🔥` `NEW`
1. [宠物常生病可能是粮没吃对](https://s.weibo.com/weibo?q=%23%E5%AE%A0%E7%89%A9%E5%B8%B8%E7%94%9F%E7%97%85%E5%8F%AF%E8%83%BD%E6%98%AF%E7%B2%AE%E6%B2%A1%E5%90%83%E5%AF%B9%23) `175.5K 🔥` `NEW`
1. [请原地结婚](https://s.weibo.com/weibo?q=%23%E8%AF%B7%E5%8E%9F%E5%9C%B0%E7%BB%93%E5%A9%9A%23) `173.6K 🔥` `NEW`
1. [曾辉曾因自卑主动和韩雨彤断联](https://s.weibo.com/weibo?q=%23%E6%9B%BE%E8%BE%89%E6%9B%BE%E5%9B%A0%E8%87%AA%E5%8D%91%E4%B8%BB%E5%8A%A8%E5%92%8C%E9%9F%A9%E9%9B%A8%E5%BD%A4%E6%96%AD%E8%81%94%23) `171.8K 🔥` `NEW`
1. [吴宜泽 手表落你房间了](https://s.weibo.com/weibo?q=%23%E5%90%B4%E5%AE%9C%E6%B3%BD%20%E6%89%8B%E8%A1%A8%E8%90%BD%E4%BD%A0%E6%88%BF%E9%97%B4%E4%BA%86%23) `170.9K 🔥` `NEW`
1. [倪妮我不穿衣服能播吗](https://s.weibo.com/weibo?q=%23%E5%80%AA%E5%A6%AE%E6%88%91%E4%B8%8D%E7%A9%BF%E8%A1%A3%E6%9C%8D%E8%83%BD%E6%92%AD%E5%90%97%23) `165.8K 🔥` `NEW`
1. [杨采钰晒雪地抱小孩照](https://s.weibo.com/weibo?q=%23%E6%9D%A8%E9%87%87%E9%92%B0%E6%99%92%E9%9B%AA%E5%9C%B0%E6%8A%B1%E5%B0%8F%E5%AD%A9%E7%85%A7%23) `160.3K 🔥` `NEW`
1. [导盲犬知道是因为自己才进不去](https://s.weibo.com/weibo?q=%23%E5%AF%BC%E7%9B%B2%E7%8A%AC%E7%9F%A5%E9%81%93%E6%98%AF%E5%9B%A0%E4%B8%BA%E8%87%AA%E5%B7%B1%E6%89%8D%E8%BF%9B%E4%B8%8D%E5%8E%BB%23) `134.3K 🔥` `NEW`
1. [老人被骗中奖9000万又被介绍去放羊](https://s.weibo.com/weibo?q=%23%E8%80%81%E4%BA%BA%E8%A2%AB%E9%AA%97%E4%B8%AD%E5%A5%969000%E4%B8%87%E5%8F%88%E8%A2%AB%E4%BB%8B%E7%BB%8D%E5%8E%BB%E6%94%BE%E7%BE%8A%23) `125.6K 🔥` `NEW`
1. [海外博主称刘玉玲非中国美女典范](https://s.weibo.com/weibo?q=%23%E6%B5%B7%E5%A4%96%E5%8D%9A%E4%B8%BB%E7%A7%B0%E5%88%98%E7%8E%89%E7%8E%B2%E9%9D%9E%E4%B8%AD%E5%9B%BD%E7%BE%8E%E5%A5%B3%E5%85%B8%E8%8C%83%23) `123.8K 🔥` `NEW`
1. [DeepSeek Harness](https://s.weibo.com/weibo?q=%23DeepSeek%20Harness%23) `123.7K 🔥` `NEW`
1. [古巴已进入备战状态](https://s.weibo.com/weibo?q=%23%E5%8F%A4%E5%B7%B4%E5%B7%B2%E8%BF%9B%E5%85%A5%E5%A4%87%E6%88%98%E7%8A%B6%E6%80%81%23) `110.8K 🔥` `NEW`
1. [DeepSeekHarness发布](https://s.weibo.com/weibo?q=%23DeepSeekHarness%E5%8F%91%E5%B8%83%23) `96.2K 🔥` `NEW`
1. [幽门螺杆菌可治愈更可预防](https://s.weibo.com/weibo?q=%23%E5%B9%BD%E9%97%A8%E8%9E%BA%E6%9D%86%E8%8F%8C%E5%8F%AF%E6%B2%BB%E6%84%88%E6%9B%B4%E5%8F%AF%E9%A2%84%E9%98%B2%23) `87.7K 🔥` `NEW`
1. [曝陈星旭团队看好执金钗男主人设](https://s.weibo.com/weibo?q=%23%E6%9B%9D%E9%99%88%E6%98%9F%E6%97%AD%E5%9B%A2%E9%98%9F%E7%9C%8B%E5%A5%BD%E6%89%A7%E9%87%91%E9%92%97%E7%94%B7%E4%B8%BB%E4%BA%BA%E8%AE%BE%23) `82.3K 🔥` `NEW`
1. [张绍刚邀请王鹤棣参加种地吧](https://s.weibo.com/weibo?q=%23%E5%BC%A0%E7%BB%8D%E5%88%9A%E9%82%80%E8%AF%B7%E7%8E%8B%E9%B9%A4%E6%A3%A3%E5%8F%82%E5%8A%A0%E7%A7%8D%E5%9C%B0%E5%90%A7%23) `78.8K 🔥` `NEW`
1. [京沪高铁一站不停4小时8分](https://s.weibo.com/weibo?q=%23%E4%BA%AC%E6%B2%AA%E9%AB%98%E9%93%81%E4%B8%80%E7%AB%99%E4%B8%8D%E5%81%9C4%E5%B0%8F%E6%97%B68%E5%88%86%23) `77.1K 🔥` `NEW`
1. [男子家暴妻子还用妻子钱开公司](https://s.weibo.com/weibo?q=%23%E7%94%B7%E5%AD%90%E5%AE%B6%E6%9A%B4%E5%A6%BB%E5%AD%90%E8%BF%98%E7%94%A8%E5%A6%BB%E5%AD%90%E9%92%B1%E5%BC%80%E5%85%AC%E5%8F%B8%23) `73.8K 🔥` `NEW`
1. [李宇春说饿15天一天都不行](https://s.weibo.com/weibo?q=%23%E6%9D%8E%E5%AE%87%E6%98%A5%E8%AF%B4%E9%A5%BF15%E5%A4%A9%E4%B8%80%E5%A4%A9%E9%83%BD%E4%B8%8D%E8%A1%8C%23) `73.7K 🔥` `NEW`
1. [年度报告](https://s.weibo.com/weibo?q=%23%E5%B9%B4%E5%BA%A6%E6%8A%A5%E5%91%8A%23) `172.6K 🔥` `+31%`
1. [现在就出发 资源位](https://s.weibo.com/weibo?q=%23%E7%8E%B0%E5%9C%A8%E5%B0%B1%E5%87%BA%E5%8F%91%20%E8%B5%84%E6%BA%90%E4%BD%8D%23) `132.0K 🔥` `-37%`

Updated at 2026-12-27 15:57:22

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
