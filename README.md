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

1. [3元的差评拖垮60万的小店](https://s.weibo.com/weibo?q=%233%E5%85%83%E7%9A%84%E5%B7%AE%E8%AF%84%E6%8B%96%E5%9E%AE60%E4%B8%87%E7%9A%84%E5%B0%8F%E5%BA%97%23) `1.1M 🔥` `NEW`
1. [考研政治徐涛发文](https://s.weibo.com/weibo?q=%23%E8%80%83%E7%A0%94%E6%94%BF%E6%B2%BB%E5%BE%90%E6%B6%9B%E5%8F%91%E6%96%87%23) `965.5K 🔥` `NEW`
1. [农业强链激发乡村新活力](https://s.weibo.com/weibo?q=%23%E5%86%9C%E4%B8%9A%E5%BC%BA%E9%93%BE%E6%BF%80%E5%8F%91%E4%B9%A1%E6%9D%91%E6%96%B0%E6%B4%BB%E5%8A%9B%23) `902.8K 🔥` `NEW`
1. [刘德华公开结婚日期](https://s.weibo.com/weibo?q=%23%E5%88%98%E5%BE%B7%E5%8D%8E%E5%85%AC%E5%BC%80%E7%BB%93%E5%A9%9A%E6%97%A5%E6%9C%9F%23) `901.0K 🔥` `NEW`
1. [36岁文科状元被妈妈催婚](https://s.weibo.com/weibo?q=%2336%E5%B2%81%E6%96%87%E7%A7%91%E7%8A%B6%E5%85%83%E8%A2%AB%E5%A6%88%E5%A6%88%E5%82%AC%E5%A9%9A%23) `887.6K 🔥` `NEW`
1. [王鹤棣亲自打假做手术](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E9%B9%A4%E6%A3%A3%E4%BA%B2%E8%87%AA%E6%89%93%E5%81%87%E5%81%9A%E6%89%8B%E6%9C%AF%23) `809.7K 🔥` `NEW`
1. [湖南卫视跨年第二波阵容](https://s.weibo.com/weibo?q=%23%E6%B9%96%E5%8D%97%E5%8D%AB%E8%A7%86%E8%B7%A8%E5%B9%B4%E7%AC%AC%E4%BA%8C%E6%B3%A2%E9%98%B5%E5%AE%B9%23) `670.2K 🔥` `NEW`
1. [特朗普说芯片产自中国台湾](https://s.weibo.com/weibo?q=%23%E7%89%B9%E6%9C%97%E6%99%AE%E8%AF%B4%E8%8A%AF%E7%89%87%E4%BA%A7%E8%87%AA%E4%B8%AD%E5%9B%BD%E5%8F%B0%E6%B9%BE%23) `574.5K 🔥` `NEW`
1. [杭州下雪](https://s.weibo.com/weibo?q=%23%E6%9D%AD%E5%B7%9E%E4%B8%8B%E9%9B%AA%23) `522.6K 🔥` `NEW`
1. [沙丘3宣布中国首映礼取消](https://s.weibo.com/weibo?q=%23%E6%B2%99%E4%B8%983%E5%AE%A3%E5%B8%83%E4%B8%AD%E5%9B%BD%E9%A6%96%E6%98%A0%E7%A4%BC%E5%8F%96%E6%B6%88%23) `518.6K 🔥` `NEW`
1. [PEL禁青稚个人直播引质疑](https://s.weibo.com/weibo?q=%23PEL%E7%A6%81%E9%9D%92%E7%A8%9A%E4%B8%AA%E4%BA%BA%E7%9B%B4%E6%92%AD%E5%BC%95%E8%B4%A8%E7%96%91%23) `515.7K 🔥` `NEW`
1. [张萌说白小纯是第一个响应出去玩的](https://s.weibo.com/weibo?q=%23%E5%BC%A0%E8%90%8C%E8%AF%B4%E7%99%BD%E5%B0%8F%E7%BA%AF%E6%98%AF%E7%AC%AC%E4%B8%80%E4%B8%AA%E5%93%8D%E5%BA%94%E5%87%BA%E5%8E%BB%E7%8E%A9%E7%9A%84%23) `512.4K 🔥` `NEW`
1. [刘耀文听黄子韬提儿子的表情](https://s.weibo.com/weibo?q=%23%E5%88%98%E8%80%80%E6%96%87%E5%90%AC%E9%BB%84%E5%AD%90%E9%9F%AC%E6%8F%90%E5%84%BF%E5%AD%90%E7%9A%84%E8%A1%A8%E6%83%85%23) `511.4K 🔥` `NEW`
1. [买房前没人告诉我的避坑清单](https://s.weibo.com/weibo?q=%23%E4%B9%B0%E6%88%BF%E5%89%8D%E6%B2%A1%E4%BA%BA%E5%91%8A%E8%AF%89%E6%88%91%E7%9A%84%E9%81%BF%E5%9D%91%E6%B8%85%E5%8D%95%23) `508.7K 🔥` `NEW`
1. [霍震霆霍震寰霍启文现身广州南沙](https://s.weibo.com/weibo?q=%23%E9%9C%8D%E9%9C%87%E9%9C%86%E9%9C%8D%E9%9C%87%E5%AF%B0%E9%9C%8D%E5%90%AF%E6%96%87%E7%8E%B0%E8%BA%AB%E5%B9%BF%E5%B7%9E%E5%8D%97%E6%B2%99%23) `506.6K 🔥` `NEW`
1. [考研政治](https://s.weibo.com/weibo?q=%23%E8%80%83%E7%A0%94%E6%94%BF%E6%B2%BB%23) `493.2K 🔥` `NEW`
1. [男孩店内烧坏iPhoneDuo后逃跑](https://s.weibo.com/weibo?q=%23%E7%94%B7%E5%AD%A9%E5%BA%97%E5%86%85%E7%83%A7%E5%9D%8FiPhoneDuo%E5%90%8E%E9%80%83%E8%B7%91%23) `424.8K 🔥` `NEW`
1. [向太说朱丽蒨从19岁开始喜欢刘德华](https://s.weibo.com/weibo?q=%23%E5%90%91%E5%A4%AA%E8%AF%B4%E6%9C%B1%E4%B8%BD%E8%92%A8%E4%BB%8E19%E5%B2%81%E5%BC%80%E5%A7%8B%E5%96%9C%E6%AC%A2%E5%88%98%E5%BE%B7%E5%8D%8E%23) `412.3K 🔥` `NEW`
1. [大睡理论](https://s.weibo.com/weibo?q=%23%E5%A4%A7%E7%9D%A1%E7%90%86%E8%AE%BA%23) `307.6K 🔥` `NEW`
1. [江淮汽车道歉](https://s.weibo.com/weibo?q=%23%E6%B1%9F%E6%B7%AE%E6%B1%BD%E8%BD%A6%E9%81%93%E6%AD%89%23) `307.0K 🔥` `NEW`
1. [四部门约谈哈尔滨政府主要负责人](https://s.weibo.com/weibo?q=%23%E5%9B%9B%E9%83%A8%E9%97%A8%E7%BA%A6%E8%B0%88%E5%93%88%E5%B0%94%E6%BB%A8%E6%94%BF%E5%BA%9C%E4%B8%BB%E8%A6%81%E8%B4%9F%E8%B4%A3%E4%BA%BA%23) `306.2K 🔥` `NEW`
1. [肖秀荣](https://s.weibo.com/weibo?q=%23%E8%82%96%E7%A7%80%E8%8D%A3%23) `304.3K 🔥` `NEW`
1. [世界首例试管婴儿自然生两子](https://s.weibo.com/weibo?q=%23%E4%B8%96%E7%95%8C%E9%A6%96%E4%BE%8B%E8%AF%95%E7%AE%A1%E5%A9%B4%E5%84%BF%E8%87%AA%E7%84%B6%E7%94%9F%E4%B8%A4%E5%AD%90%23) `304.3K 🔥` `NEW`
1. [顺丰回应王自如丢件](https://s.weibo.com/weibo?q=%23%E9%A1%BA%E4%B8%B0%E5%9B%9E%E5%BA%94%E7%8E%8B%E8%87%AA%E5%A6%82%E4%B8%A2%E4%BB%B6%23) `304.0K 🔥` `NEW`
1. [王天辰戏外给郭晓婷暖手](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E5%A4%A9%E8%BE%B0%E6%88%8F%E5%A4%96%E7%BB%99%E9%83%AD%E6%99%93%E5%A9%B7%E6%9A%96%E6%89%8B%23) `303.8K 🔥` `NEW`
1. [黑龙江要求最严厉处罚食品安全违法](https://s.weibo.com/weibo?q=%23%E9%BB%91%E9%BE%99%E6%B1%9F%E8%A6%81%E6%B1%82%E6%9C%80%E4%B8%A5%E5%8E%89%E5%A4%84%E7%BD%9A%E9%A3%9F%E5%93%81%E5%AE%89%E5%85%A8%E8%BF%9D%E6%B3%95%23) `303.7K 🔥` `NEW`
1. [TFBOYS还有一个约](https://s.weibo.com/weibo?q=%23TFBOYS%E8%BF%98%E6%9C%89%E4%B8%80%E4%B8%AA%E7%BA%A6%23) `303.5K 🔥` `NEW`
1. [肖秀荣回应考研政治题](https://s.weibo.com/weibo?q=%23%E8%82%96%E7%A7%80%E8%8D%A3%E5%9B%9E%E5%BA%94%E8%80%83%E7%A0%94%E6%94%BF%E6%B2%BB%E9%A2%98%23) `303.3K 🔥` `NEW`
1. [张萌说许飞终于又被大家看到了](https://s.weibo.com/weibo?q=%23%E5%BC%A0%E8%90%8C%E8%AF%B4%E8%AE%B8%E9%A3%9E%E7%BB%88%E4%BA%8E%E5%8F%88%E8%A2%AB%E5%A4%A7%E5%AE%B6%E7%9C%8B%E5%88%B0%E4%BA%86%23) `303.2K 🔥` `NEW`
1. [青稚伞兵官宣湖南跨年](https://s.weibo.com/weibo?q=%23%E9%9D%92%E7%A8%9A%E4%BC%9E%E5%85%B5%E5%AE%98%E5%AE%A3%E6%B9%96%E5%8D%97%E8%B7%A8%E5%B9%B4%23) `302.9K 🔥` `NEW`
1. [男友把ally名字纹在腹肌上](https://s.weibo.com/weibo?q=%23%E7%94%B7%E5%8F%8B%E6%8A%8Aally%E5%90%8D%E5%AD%97%E7%BA%B9%E5%9C%A8%E8%85%B9%E8%82%8C%E4%B8%8A%23) `302.6K 🔥` `NEW`
1. [王俊凯这么多年你根本没有改](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E4%BF%8A%E5%87%AF%E8%BF%99%E4%B9%88%E5%A4%9A%E5%B9%B4%E4%BD%A0%E6%A0%B9%E6%9C%AC%E6%B2%A1%E6%9C%89%E6%94%B9%23) `302.1K 🔥` `NEW`
1. [尚雯婕厉娜湖南卫视跨年](https://s.weibo.com/weibo?q=%23%E5%B0%9A%E9%9B%AF%E5%A9%95%E5%8E%89%E5%A8%9C%E6%B9%96%E5%8D%97%E5%8D%AB%E8%A7%86%E8%B7%A8%E5%B9%B4%23) `301.9K 🔥` `NEW`
1. [李昀锐被窝直出顺毛上班](https://s.weibo.com/weibo?q=%23%E6%9D%8E%E6%98%80%E9%94%90%E8%A2%AB%E7%AA%9D%E7%9B%B4%E5%87%BA%E9%A1%BA%E6%AF%9B%E4%B8%8A%E7%8F%AD%23) `301.6K 🔥` `NEW`
1. [刘耀文又叫嫂子又叫姐](https://s.weibo.com/weibo?q=%23%E5%88%98%E8%80%80%E6%96%87%E5%8F%88%E5%8F%AB%E5%AB%82%E5%AD%90%E5%8F%88%E5%8F%AB%E5%A7%90%23) `301.3K 🔥` `NEW`
1. [虞书欣演唱会居然穿的是平底鞋](https://s.weibo.com/weibo?q=%23%E8%99%9E%E4%B9%A6%E6%AC%A3%E6%BC%94%E5%94%B1%E4%BC%9A%E5%B1%85%E7%84%B6%E7%A9%BF%E7%9A%84%E6%98%AF%E5%B9%B3%E5%BA%95%E9%9E%8B%23) `301.1K 🔥` `NEW`
1. [合肥偶遇王嘉尔](https://s.weibo.com/weibo?q=%23%E5%90%88%E8%82%A5%E5%81%B6%E9%81%87%E7%8E%8B%E5%98%89%E5%B0%94%23) `300.9K 🔥` `NEW`
1. [花少北 无敌猪](https://s.weibo.com/weibo?q=%23%E8%8A%B1%E5%B0%91%E5%8C%97%20%E6%97%A0%E6%95%8C%E7%8C%AA%23) `300.8K 🔥` `NEW`
1. [田曦薇杂志](https://s.weibo.com/weibo?q=%23%E7%94%B0%E6%9B%A6%E8%96%87%E6%9D%82%E5%BF%97%23) `300.3K 🔥` `NEW`
1. [日本发生8级或以上大地震概率提高](https://s.weibo.com/weibo?q=%23%E6%97%A5%E6%9C%AC%E5%8F%91%E7%94%9F8%E7%BA%A7%E6%88%96%E4%BB%A5%E4%B8%8A%E5%A4%A7%E5%9C%B0%E9%9C%87%E6%A6%82%E7%8E%87%E6%8F%90%E9%AB%98%23) `300.2K 🔥` `NEW`
1. [王俊凯区别对待李娜许昕](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E4%BF%8A%E5%87%AF%E5%8C%BA%E5%88%AB%E5%AF%B9%E5%BE%85%E6%9D%8E%E5%A8%9C%E8%AE%B8%E6%98%95%23) `300.0K 🔥` `NEW`
1. [iG官宣Zika加入](https://s.weibo.com/weibo?q=%23iG%E5%AE%98%E5%AE%A3Zika%E5%8A%A0%E5%85%A5%23) `299.8K 🔥` `NEW`
1. [库里 勇士](https://s.weibo.com/weibo?q=%23%E5%BA%93%E9%87%8C%20%E5%8B%87%E5%A3%AB%23) `299.6K 🔥` `NEW`
1. [端侧AI才是属于每个人的AI](https://s.weibo.com/weibo?q=%23%E7%AB%AF%E4%BE%A7AI%E6%89%8D%E6%98%AF%E5%B1%9E%E4%BA%8E%E6%AF%8F%E4%B8%AA%E4%BA%BA%E7%9A%84AI%23) `299.5K 🔥` `NEW`
1. [格力100小时极寒挑战](https://s.weibo.com/weibo?q=%23%E6%A0%BC%E5%8A%9B100%E5%B0%8F%E6%97%B6%E6%9E%81%E5%AF%92%E6%8C%91%E6%88%98%23) `730.2K 🔥` `+459%`
1. [第五人格](https://s.weibo.com/weibo?q=%23%E7%AC%AC%E4%BA%94%E4%BA%BA%E6%A0%BC%23) `302.7K 🔥` `+28%`
1. [因男方是试管婴儿退婚合理吗](https://s.weibo.com/weibo?q=%23%E5%9B%A0%E7%94%B7%E6%96%B9%E6%98%AF%E8%AF%95%E7%AE%A1%E5%A9%B4%E5%84%BF%E9%80%80%E5%A9%9A%E5%90%88%E7%90%86%E5%90%97%23) `301.7K 🔥` `+27%`
1. [同事误发消息全群秒跟解围](https://s.weibo.com/weibo?q=%23%E5%90%8C%E4%BA%8B%E8%AF%AF%E5%8F%91%E6%B6%88%E6%81%AF%E5%85%A8%E7%BE%A4%E7%A7%92%E8%B7%9F%E8%A7%A3%E5%9B%B4%23) `300.5K 🔥`
1. [尊界V800调查结果公布](https://s.weibo.com/weibo?q=%23%E5%B0%8A%E7%95%8CV800%E8%B0%83%E6%9F%A5%E7%BB%93%E6%9E%9C%E5%85%AC%E5%B8%83%23) `311.8K 🔥` `-96%`
1. [世界第一例试管婴儿怎么样了](https://s.weibo.com/weibo?q=%23%E4%B8%96%E7%95%8C%E7%AC%AC%E4%B8%80%E4%BE%8B%E8%AF%95%E7%AE%A1%E5%A9%B4%E5%84%BF%E6%80%8E%E4%B9%88%E6%A0%B7%E4%BA%86%23) `302.3K 🔥` `-81%`
1. [考研](https://s.weibo.com/weibo?q=%23%E8%80%83%E7%A0%94%23) `301.2K 🔥` `-63%`

Updated at 2026-12-19 14:56:55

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
