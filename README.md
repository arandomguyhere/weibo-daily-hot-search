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

1. [多项硬核举措托稳经济](https://s.weibo.com/weibo?q=%23%E5%A4%9A%E9%A1%B9%E7%A1%AC%E6%A0%B8%E4%B8%BE%E6%8E%AA%E6%89%98%E7%A8%B3%E7%BB%8F%E6%B5%8E%23) `238.1K 🔥` `NEW`
1. [九号组了场AG狼队电竞王者局](https://s.weibo.com/weibo?q=%23%E4%B9%9D%E5%8F%B7%E7%BB%84%E4%BA%86%E5%9C%BAAG%E7%8B%BC%E9%98%9F%E7%94%B5%E7%AB%9E%E7%8E%8B%E8%80%85%E5%B1%80%23) `53.5K 🔥` `NEW`
1. [王楚然被cue午餐肉小姐](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E6%A5%9A%E7%84%B6%E8%A2%ABcue%E5%8D%88%E9%A4%90%E8%82%89%E5%B0%8F%E5%A7%90%23) `41.8K 🔥` `NEW`
1. [三甲医生回应百斤成人踩孩子做康复](https://s.weibo.com/weibo?q=%23%E4%B8%89%E7%94%B2%E5%8C%BB%E7%94%9F%E5%9B%9E%E5%BA%94%E7%99%BE%E6%96%A4%E6%88%90%E4%BA%BA%E8%B8%A9%E5%AD%A9%E5%AD%90%E5%81%9A%E5%BA%B7%E5%A4%8D%23) `38.0K 🔥` `NEW`
1. [新聊斋](https://s.weibo.com/weibo?q=%23%E6%96%B0%E8%81%8A%E6%96%8B%23) `32.7K 🔥` `NEW`
1. [同曦代理主帅回怼王仕鹏](https://s.weibo.com/weibo?q=%23%E5%90%8C%E6%9B%A6%E4%BB%A3%E7%90%86%E4%B8%BB%E5%B8%85%E5%9B%9E%E6%80%BC%E7%8E%8B%E4%BB%95%E9%B9%8F%23) `31.8K 🔥` `NEW`
1. [幽门螺杆菌为啥会导致胃癌](https://s.weibo.com/weibo?q=%23%E5%B9%BD%E9%97%A8%E8%9E%BA%E6%9D%86%E8%8F%8C%E4%B8%BA%E5%95%A5%E4%BC%9A%E5%AF%BC%E8%87%B4%E8%83%83%E7%99%8C%23) `31.8K 🔥` `NEW`
1. [喝下一瓶可乐身体会发生什么变化](https://s.weibo.com/weibo?q=%23%E5%96%9D%E4%B8%8B%E4%B8%80%E7%93%B6%E5%8F%AF%E4%B9%90%E8%BA%AB%E4%BD%93%E4%BC%9A%E5%8F%91%E7%94%9F%E4%BB%80%E4%B9%88%E5%8F%98%E5%8C%96%23) `31.8K 🔥` `NEW`
1. [迈腾雅阁凯美瑞跌破13万](https://s.weibo.com/weibo?q=%23%E8%BF%88%E8%85%BE%E9%9B%85%E9%98%81%E5%87%AF%E7%BE%8E%E7%91%9E%E8%B7%8C%E7%A0%B413%E4%B8%87%23) `31.8K 🔥` `NEW`
1. [2026和平精英刺激杯](https://s.weibo.com/weibo?q=%232026%E5%92%8C%E5%B9%B3%E7%B2%BE%E8%8B%B1%E5%88%BA%E6%BF%80%E6%9D%AF%23) `31.8K 🔥` `NEW`
1. [青稚休息室吃西瓜](https://s.weibo.com/weibo?q=%23%E9%9D%92%E7%A8%9A%E4%BC%91%E6%81%AF%E5%AE%A4%E5%90%83%E8%A5%BF%E7%93%9C%23) `31.7K 🔥` `NEW`
1. [我们生活在南京](https://s.weibo.com/weibo?q=%23%E6%88%91%E4%BB%AC%E7%94%9F%E6%B4%BB%E5%9C%A8%E5%8D%97%E4%BA%AC%23) `31.7K 🔥` `NEW`
1. [乒超男团决赛王楚钦领衔争冠](https://s.weibo.com/weibo?q=%23%E4%B9%92%E8%B6%85%E7%94%B7%E5%9B%A2%E5%86%B3%E8%B5%9B%E7%8E%8B%E6%A5%9A%E9%92%A6%E9%A2%86%E8%A1%94%E4%BA%89%E5%86%A0%23) `31.7K 🔥` `NEW`
1. [华晨宇带伤上台](https://s.weibo.com/weibo?q=%23%E5%8D%8E%E6%99%A8%E5%AE%87%E5%B8%A6%E4%BC%A4%E4%B8%8A%E5%8F%B0%23) `31.7K 🔥` `NEW`
1. [幽门螺杆菌致癌量排名第一](https://s.weibo.com/weibo?q=%23%E5%B9%BD%E9%97%A8%E8%9E%BA%E6%9D%86%E8%8F%8C%E8%87%B4%E7%99%8C%E9%87%8F%E6%8E%92%E5%90%8D%E7%AC%AC%E4%B8%80%23) `412.3K 🔥` `+117%`
1. [我国近一半人感染幽门螺杆菌](https://s.weibo.com/weibo?q=%23%E6%88%91%E5%9B%BD%E8%BF%91%E4%B8%80%E5%8D%8A%E4%BA%BA%E6%84%9F%E6%9F%93%E5%B9%BD%E9%97%A8%E8%9E%BA%E6%9D%86%E8%8F%8C%23) `302.8K 🔥` `+154%`
1. [华晨宇肋骨摔断了](https://s.weibo.com/weibo?q=%23%E5%8D%8E%E6%99%A8%E5%AE%87%E8%82%8B%E9%AA%A8%E6%91%94%E6%96%AD%E4%BA%86%23) `129.5K 🔥` `-36%`
1. [黄晓明 闹太套去你的](https://s.weibo.com/weibo?q=%23%E9%BB%84%E6%99%93%E6%98%8E%20%E9%97%B9%E5%A4%AA%E5%A5%97%E5%8E%BB%E4%BD%A0%E7%9A%84%23) `59.1K 🔥` `-34%`
1. [迪士尼在逃公主道歉](https://s.weibo.com/weibo?q=%23%E8%BF%AA%E5%A3%AB%E5%B0%BC%E5%9C%A8%E9%80%83%E5%85%AC%E4%B8%BB%E9%81%93%E6%AD%89%23) `56.8K 🔥` `-72%`
1. [厉娜 唱功](https://s.weibo.com/weibo?q=%23%E5%8E%89%E5%A8%9C%20%E5%94%B1%E5%8A%9F%23) `51.4K 🔥` `-75%`
1. [39.9元一斤卤牛肉竟是纯猪肉](https://s.weibo.com/weibo?q=%2339.9%E5%85%83%E4%B8%80%E6%96%A4%E5%8D%A4%E7%89%9B%E8%82%89%E7%AB%9F%E6%98%AF%E7%BA%AF%E7%8C%AA%E8%82%89%23) `50.3K 🔥` `-40%`
1. [科学家发现幽门螺杆菌天然抗体](https://s.weibo.com/weibo?q=%23%E7%A7%91%E5%AD%A6%E5%AE%B6%E5%8F%91%E7%8E%B0%E5%B9%BD%E9%97%A8%E8%9E%BA%E6%9D%86%E8%8F%8C%E5%A4%A9%E7%84%B6%E6%8A%97%E4%BD%93%23) `50.2K 🔥` `-42%`
1. [曝iPhone20Pro四曲面屏](https://s.weibo.com/weibo?q=%23%E6%9B%9DiPhone20Pro%E5%9B%9B%E6%9B%B2%E9%9D%A2%E5%B1%8F%23) `43.2K 🔥` `-35%`
1. [一个综艺咋闹成这样了](https://s.weibo.com/weibo?q=%23%E4%B8%80%E4%B8%AA%E7%BB%BC%E8%89%BA%E5%92%8B%E9%97%B9%E6%88%90%E8%BF%99%E6%A0%B7%E4%BA%86%23) `43.2K 🔥` `-53%`
1. [虹桥机场千余叫车仅35名司机](https://s.weibo.com/weibo?q=%23%E8%99%B9%E6%A1%A5%E6%9C%BA%E5%9C%BA%E5%8D%83%E4%BD%99%E5%8F%AB%E8%BD%A6%E4%BB%8535%E5%90%8D%E5%8F%B8%E6%9C%BA%23) `42.8K 🔥` `-53%`
1. [多家银企直联账户遭AI攻击](https://s.weibo.com/weibo?q=%23%E5%A4%9A%E5%AE%B6%E9%93%B6%E4%BC%81%E7%9B%B4%E8%81%94%E8%B4%A6%E6%88%B7%E9%81%ADAI%E6%94%BB%E5%87%BB%23) `42.4K 🔥` `-83%`
1. [青稚调侃以后不缺果盘吃了](https://s.weibo.com/weibo?q=%23%E9%9D%92%E7%A8%9A%E8%B0%83%E4%BE%83%E4%BB%A5%E5%90%8E%E4%B8%8D%E7%BC%BA%E6%9E%9C%E7%9B%98%E5%90%83%E4%BA%86%23) `42.1K 🔥` `-91%`
1. [古巴](https://s.weibo.com/weibo?q=%23%E5%8F%A4%E5%B7%B4%23) `41.7K 🔥` `-50%`
1. [山姆取暖神器在合肥卖爆了](https://s.weibo.com/weibo?q=%23%E5%B1%B1%E5%A7%86%E5%8F%96%E6%9A%96%E7%A5%9E%E5%99%A8%E5%9C%A8%E5%90%88%E8%82%A5%E5%8D%96%E7%88%86%E4%BA%86%23) `41.4K 🔥` `-51%`
1. [央视曝光网红零食配料表造假](https://s.weibo.com/weibo?q=%23%E5%A4%AE%E8%A7%86%E6%9B%9D%E5%85%89%E7%BD%91%E7%BA%A2%E9%9B%B6%E9%A3%9F%E9%85%8D%E6%96%99%E8%A1%A8%E9%80%A0%E5%81%87%23) `39.6K 🔥` `-41%`
1. [王楚钦vs向鹏](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E6%A5%9A%E9%92%A6vs%E5%90%91%E9%B9%8F%23) `37.7K 🔥` `-55%`
1. [总在凌晨2到4点醒可能是身体在求救](https://s.weibo.com/weibo?q=%23%E6%80%BB%E5%9C%A8%E5%87%8C%E6%99%A82%E5%88%B04%E7%82%B9%E9%86%92%E5%8F%AF%E8%83%BD%E6%98%AF%E8%BA%AB%E4%BD%93%E5%9C%A8%E6%B1%82%E6%95%91%23) `37.7K 🔥` `-55%`
1. [王楚然热巴后第二个综艺大爆流量花](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E6%A5%9A%E7%84%B6%E7%83%AD%E5%B7%B4%E5%90%8E%E7%AC%AC%E4%BA%8C%E4%B8%AA%E7%BB%BC%E8%89%BA%E5%A4%A7%E7%88%86%E6%B5%81%E9%87%8F%E8%8A%B1%23) `37.7K 🔥` `-55%`
1. [白小纯转会挂牌](https://s.weibo.com/weibo?q=%23%E7%99%BD%E5%B0%8F%E7%BA%AF%E8%BD%AC%E4%BC%9A%E6%8C%82%E7%89%8C%23) `37.5K 🔥` `-58%`
1. [曾辉韩雨彤恋综恋爱3年](https://s.weibo.com/weibo?q=%23%E6%9B%BE%E8%BE%89%E9%9F%A9%E9%9B%A8%E5%BD%A4%E6%81%8B%E7%BB%BC%E6%81%8B%E7%88%B13%E5%B9%B4%23) `36.3K 🔥` `-46%`
1. [刘德华演唱会嘉宾林俊杰](https://s.weibo.com/weibo?q=%23%E5%88%98%E5%BE%B7%E5%8D%8E%E6%BC%94%E5%94%B1%E4%BC%9A%E5%98%89%E5%AE%BE%E6%9E%97%E4%BF%8A%E6%9D%B0%23) `33.4K 🔥` `-58%`
1. [那英唱了王菲的主角](https://s.weibo.com/weibo?q=%23%E9%82%A3%E8%8B%B1%E5%94%B1%E4%BA%86%E7%8E%8B%E8%8F%B2%E7%9A%84%E4%B8%BB%E8%A7%92%23) `31.8K 🔥` `-54%`
1. [韩国前总统千金离婚分走47亿](https://s.weibo.com/weibo?q=%23%E9%9F%A9%E5%9B%BD%E5%89%8D%E6%80%BB%E7%BB%9F%E5%8D%83%E9%87%91%E7%A6%BB%E5%A9%9A%E5%88%86%E8%B5%B047%E4%BA%BF%23) `31.8K 🔥` `-52%`
1. [李雪琴给王一通写的序](https://s.weibo.com/weibo?q=%23%E6%9D%8E%E9%9B%AA%E7%90%B4%E7%BB%99%E7%8E%8B%E4%B8%80%E9%80%9A%E5%86%99%E7%9A%84%E5%BA%8F%23) `31.8K 🔥` `-52%`
1. [龚俊虞书欣 秉灯游](https://s.weibo.com/weibo?q=%23%E9%BE%9A%E4%BF%8A%E8%99%9E%E4%B9%A6%E6%AC%A3%20%E7%A7%89%E7%81%AF%E6%B8%B8%23) `31.8K 🔥` `-52%`
1. [偷偷称体重瘦了六斤半](https://s.weibo.com/weibo?q=%23%E5%81%B7%E5%81%B7%E7%A7%B0%E4%BD%93%E9%87%8D%E7%98%A6%E4%BA%86%E5%85%AD%E6%96%A4%E5%8D%8A%23) `31.8K 🔥` `-52%`
1. [孙凡清演技](https://s.weibo.com/weibo?q=%23%E5%AD%99%E5%87%A1%E6%B8%85%E6%BC%94%E6%8A%80%23) `31.8K 🔥` `-63%`
1. [suk绷不住了](https://s.weibo.com/weibo?q=%23suk%E7%BB%B7%E4%B8%8D%E4%BD%8F%E4%BA%86%23) `31.8K 🔥` `-66%`
1. [王楚钦说行了行了成座谈了](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E6%A5%9A%E9%92%A6%E8%AF%B4%E8%A1%8C%E4%BA%86%E8%A1%8C%E4%BA%86%E6%88%90%E5%BA%A7%E8%B0%88%E4%BA%86%23) `31.7K 🔥` `-52%`
1. [张萌真把马天宇的话放心上了](https://s.weibo.com/weibo?q=%23%E5%BC%A0%E8%90%8C%E7%9C%9F%E6%8A%8A%E9%A9%AC%E5%A4%A9%E5%AE%87%E7%9A%84%E8%AF%9D%E6%94%BE%E5%BF%83%E4%B8%8A%E4%BA%86%23) `31.7K 🔥` `-52%`
1. [元旦临近各地消费市场暖意浓](https://s.weibo.com/weibo?q=%23%E5%85%83%E6%97%A6%E4%B8%B4%E8%BF%91%E5%90%84%E5%9C%B0%E6%B6%88%E8%B4%B9%E5%B8%82%E5%9C%BA%E6%9A%96%E6%84%8F%E6%B5%93%23) `31.7K 🔥` `-85%`
1. [感觉林一快被冻哭了](https://s.weibo.com/weibo?q=%23%E6%84%9F%E8%A7%89%E6%9E%97%E4%B8%80%E5%BF%AB%E8%A2%AB%E5%86%BB%E5%93%AD%E4%BA%86%23) `31.7K 🔥` `-64%`
1. [甲亢哥惊讶Minnie六岁学中文](https://s.weibo.com/weibo?q=%23%E7%94%B2%E4%BA%A2%E5%93%A5%E6%83%8A%E8%AE%B6Minnie%E5%85%AD%E5%B2%81%E5%AD%A6%E4%B8%AD%E6%96%87%23) `31.7K 🔥` `-52%`
1. [一年一度笑声大会选手发文质疑节目组](https://s.weibo.com/weibo?q=%23%E4%B8%80%E5%B9%B4%E4%B8%80%E5%BA%A6%E7%AC%91%E5%A3%B0%E5%A4%A7%E4%BC%9A%E9%80%89%E6%89%8B%E5%8F%91%E6%96%87%E8%B4%A8%E7%96%91%E8%8A%82%E7%9B%AE%E7%BB%84%23) `31.7K 🔥` `-66%`
1. [顾居居用春之天霸礼仪感谢粉丝](https://s.weibo.com/weibo?q=%23%E9%A1%BE%E5%B1%85%E5%B1%85%E7%94%A8%E6%98%A5%E4%B9%8B%E5%A4%A9%E9%9C%B8%E7%A4%BC%E4%BB%AA%E6%84%9F%E8%B0%A2%E7%B2%89%E4%B8%9D%23) `31.7K 🔥` `-53%`
1. [伞稚了我庆功宴了](https://s.weibo.com/weibo?q=%23%E4%BC%9E%E7%A8%9A%E4%BA%86%E6%88%91%E5%BA%86%E5%8A%9F%E5%AE%B4%E4%BA%86%23) `31.7K 🔥` `-59%`

Updated at 2026-12-27 06:29:49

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
