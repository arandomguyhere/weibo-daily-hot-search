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

1. [茶百道出苹果糖引争议](https://s.weibo.com/weibo?q=%23%E8%8C%B6%E7%99%BE%E9%81%93%E5%87%BA%E8%8B%B9%E6%9E%9C%E7%B3%96%E5%BC%95%E4%BA%89%E8%AE%AE%23) `637.8K 🔥` `NEW`
1. [娄底南站一女子衣服被夹遭高铁拖行](https://s.weibo.com/weibo?q=%23%E5%A8%84%E5%BA%95%E5%8D%97%E7%AB%99%E4%B8%80%E5%A5%B3%E5%AD%90%E8%A1%A3%E6%9C%8D%E8%A2%AB%E5%A4%B9%E9%81%AD%E9%AB%98%E9%93%81%E6%8B%96%E8%A1%8C%23) `467.5K 🔥` `NEW`
1. [我国汽车前11月出口首破千万辆](https://s.weibo.com/weibo?q=%23%E6%88%91%E5%9B%BD%E6%B1%BD%E8%BD%A6%E5%89%8D11%E6%9C%88%E5%87%BA%E5%8F%A3%E9%A6%96%E7%A0%B4%E5%8D%83%E4%B8%87%E8%BE%86%23) `362.4K 🔥` `NEW`
1. [什么是肝吸虫](https://s.weibo.com/weibo?q=%23%E4%BB%80%E4%B9%88%E6%98%AF%E8%82%9D%E5%90%B8%E8%99%AB%23) `224.7K 🔥` `NEW`
1. [声生不息全员串许飞](https://s.weibo.com/weibo?q=%23%E5%A3%B0%E7%94%9F%E4%B8%8D%E6%81%AF%E5%85%A8%E5%91%98%E4%B8%B2%E8%AE%B8%E9%A3%9E%23) `220.2K 🔥` `NEW`
1. [张萌吃鱼生感染肝吸虫](https://s.weibo.com/weibo?q=%23%E5%BC%A0%E8%90%8C%E5%90%83%E9%B1%BC%E7%94%9F%E6%84%9F%E6%9F%93%E8%82%9D%E5%90%B8%E8%99%AB%23) `218.9K 🔥` `NEW`
1. [孟子义带张萌吃的鱼生](https://s.weibo.com/weibo?q=%23%E5%AD%9F%E5%AD%90%E4%B9%89%E5%B8%A6%E5%BC%A0%E8%90%8C%E5%90%83%E7%9A%84%E9%B1%BC%E7%94%9F%23) `218.4K 🔥` `NEW`
1. [小猴Punch去世](https://s.weibo.com/weibo?q=%23%E5%B0%8F%E7%8C%B4Punch%E5%8E%BB%E4%B8%96%23) `211.9K 🔥` `NEW`
1. [小酒窝 朝玉阶](https://s.weibo.com/weibo?q=%23%E5%B0%8F%E9%85%92%E7%AA%9D%20%E6%9C%9D%E7%8E%89%E9%98%B6%23) `210.8K 🔥` `NEW`
1. [闪婚后丈夫发现妻子患精神分裂症](https://s.weibo.com/weibo?q=%23%E9%97%AA%E5%A9%9A%E5%90%8E%E4%B8%88%E5%A4%AB%E5%8F%91%E7%8E%B0%E5%A6%BB%E5%AD%90%E6%82%A3%E7%B2%BE%E7%A5%9E%E5%88%86%E8%A3%82%E7%97%87%23) `210.3K 🔥` `NEW`
1. [闲鱼拼多多月入六万](https://s.weibo.com/weibo?q=%23%E9%97%B2%E9%B1%BC%E6%8B%BC%E5%A4%9A%E5%A4%9A%E6%9C%88%E5%85%A5%E5%85%AD%E4%B8%87%23) `210.0K 🔥` `NEW`
1. [梁杰财案13岁嫌疑人首次发声](https://s.weibo.com/weibo?q=%23%E6%A2%81%E6%9D%B0%E8%B4%A2%E6%A1%8813%E5%B2%81%E5%AB%8C%E7%96%91%E4%BA%BA%E9%A6%96%E6%AC%A1%E5%8F%91%E5%A3%B0%23) `208.6K 🔥` `NEW`
1. [童家堡给白小纯告黑](https://s.weibo.com/weibo?q=%23%E7%AB%A5%E5%AE%B6%E5%A0%A1%E7%BB%99%E7%99%BD%E5%B0%8F%E7%BA%AF%E5%91%8A%E9%BB%91%23) `208.0K 🔥` `NEW`
1. [德国博主试驾理想L8落泪](https://s.weibo.com/weibo?q=%23%E5%BE%B7%E5%9B%BD%E5%8D%9A%E4%B8%BB%E8%AF%95%E9%A9%BE%E7%90%86%E6%83%B3L8%E8%90%BD%E6%B3%AA%23) `207.6K 🔥` `NEW`
1. [特朗普就梁杰财案致电中方](https://s.weibo.com/weibo?q=%23%E7%89%B9%E6%9C%97%E6%99%AE%E5%B0%B1%E6%A2%81%E6%9D%B0%E8%B4%A2%E6%A1%88%E8%87%B4%E7%94%B5%E4%B8%AD%E6%96%B9%23) `206.7K 🔥` `NEW`
1. [鞠婧祎张凌赫 默片式演技](https://s.weibo.com/weibo?q=%23%E9%9E%A0%E5%A9%A7%E7%A5%8E%E5%BC%A0%E5%87%8C%E8%B5%AB%20%E9%BB%98%E7%89%87%E5%BC%8F%E6%BC%94%E6%8A%80%23) `206.2K 🔥` `NEW`
1. [孟子义前两周发烧的原因找到了](https://s.weibo.com/weibo?q=%23%E5%AD%9F%E5%AD%90%E4%B9%89%E5%89%8D%E4%B8%A4%E5%91%A8%E5%8F%91%E7%83%A7%E7%9A%84%E5%8E%9F%E5%9B%A0%E6%89%BE%E5%88%B0%E4%BA%86%23) `205.6K 🔥` `NEW`
1. [韩雨彤曝中国人在马累被区别对待](https://s.weibo.com/weibo?q=%23%E9%9F%A9%E9%9B%A8%E5%BD%A4%E6%9B%9D%E4%B8%AD%E5%9B%BD%E4%BA%BA%E5%9C%A8%E9%A9%AC%E7%B4%AF%E8%A2%AB%E5%8C%BA%E5%88%AB%E5%AF%B9%E5%BE%85%23) `199.2K 🔥` `NEW`
1. [张新成吃鱼生怕被感染肝吸虫](https://s.weibo.com/weibo?q=%23%E5%BC%A0%E6%96%B0%E6%88%90%E5%90%83%E9%B1%BC%E7%94%9F%E6%80%95%E8%A2%AB%E6%84%9F%E6%9F%93%E8%82%9D%E5%90%B8%E8%99%AB%23) `198.5K 🔥` `NEW`
1. [吴克群称罚再多都愿意](https://s.weibo.com/weibo?q=%23%E5%90%B4%E5%85%8B%E7%BE%A4%E7%A7%B0%E7%BD%9A%E5%86%8D%E5%A4%9A%E9%83%BD%E6%84%BF%E6%84%8F%23) `196.4K 🔥` `NEW`
1. [童家堡律师函最高50万赔偿](https://s.weibo.com/weibo?q=%23%E7%AB%A5%E5%AE%B6%E5%A0%A1%E5%BE%8B%E5%B8%88%E5%87%BD%E6%9C%80%E9%AB%9850%E4%B8%87%E8%B5%94%E5%81%BF%23) `188.3K 🔥` `NEW`
1. [杨洋从漫画里走出来了](https://s.weibo.com/weibo?q=%23%E6%9D%A8%E6%B4%8B%E4%BB%8E%E6%BC%AB%E7%94%BB%E9%87%8C%E8%B5%B0%E5%87%BA%E6%9D%A5%E4%BA%86%23) `170.4K 🔥` `NEW`
1. [王一博赛前试车刷新个人最快圈速](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E4%B8%80%E5%8D%9A%E8%B5%9B%E5%89%8D%E8%AF%95%E8%BD%A6%E5%88%B7%E6%96%B0%E4%B8%AA%E4%BA%BA%E6%9C%80%E5%BF%AB%E5%9C%88%E9%80%9F%23) `161.2K 🔥` `NEW`
1. [Suk说联盟里全是仇人](https://s.weibo.com/weibo?q=%23Suk%E8%AF%B4%E8%81%94%E7%9B%9F%E9%87%8C%E5%85%A8%E6%98%AF%E4%BB%87%E4%BA%BA%23) `143.1K 🔥` `NEW`
1. [谷江山将向公安机关报案](https://s.weibo.com/weibo?q=%23%E8%B0%B7%E6%B1%9F%E5%B1%B1%E5%B0%86%E5%90%91%E5%85%AC%E5%AE%89%E6%9C%BA%E5%85%B3%E6%8A%A5%E6%A1%88%23) `140.8K 🔥` `NEW`
1. [女子多个教室反复拨110惊动民警](https://s.weibo.com/weibo?q=%23%E5%A5%B3%E5%AD%90%E5%A4%9A%E4%B8%AA%E6%95%99%E5%AE%A4%E5%8F%8D%E5%A4%8D%E6%8B%A8110%E6%83%8A%E5%8A%A8%E6%B0%91%E8%AD%A6%23) `140.2K 🔥` `NEW`
1. [JDG轻语退役](https://s.weibo.com/weibo?q=%23JDG%E8%BD%BB%E8%AF%AD%E9%80%80%E5%BD%B9%23) `111.0K 🔥` `NEW`
1. [薛仁雅回应获得最佳情侣奖](https://s.weibo.com/weibo?q=%23%E8%96%9B%E4%BB%81%E9%9B%85%E5%9B%9E%E5%BA%94%E8%8E%B7%E5%BE%97%E6%9C%80%E4%BD%B3%E6%83%85%E4%BE%A3%E5%A5%96%23) `109.9K 🔥` `NEW`
1. [何炅目送许飞离开又接她回家](https://s.weibo.com/weibo?q=%23%E4%BD%95%E7%82%85%E7%9B%AE%E9%80%81%E8%AE%B8%E9%A3%9E%E7%A6%BB%E5%BC%80%E5%8F%88%E6%8E%A5%E5%A5%B9%E5%9B%9E%E5%AE%B6%23) `104.7K 🔥` `NEW`
1. [全球股市崩了](https://s.weibo.com/weibo?q=%23%E5%85%A8%E7%90%83%E8%82%A1%E5%B8%82%E5%B4%A9%E4%BA%86%23) `104.2K 🔥` `NEW`
1. [云初令热度](https://s.weibo.com/weibo?q=%23%E4%BA%91%E5%88%9D%E4%BB%A4%E7%83%AD%E5%BA%A6%23) `103.0K 🔥` `NEW`
1. [四级](https://s.weibo.com/weibo?q=%23%E5%9B%9B%E7%BA%A7%23) `102.2K 🔥` `NEW`
1. [网友凌晨匹配到青稚了](https://s.weibo.com/weibo?q=%23%E7%BD%91%E5%8F%8B%E5%87%8C%E6%99%A8%E5%8C%B9%E9%85%8D%E5%88%B0%E9%9D%92%E7%A8%9A%E4%BA%86%23) `101.6K 🔥` `NEW`
1. [曝李沅禧男网红恋情](https://s.weibo.com/weibo?q=%23%E6%9B%9D%E6%9D%8E%E6%B2%85%E7%A6%A7%E7%94%B7%E7%BD%91%E7%BA%A2%E6%81%8B%E6%83%85%23) `99.7K 🔥` `NEW`
1. [云初令里演技最好的就是她](https://s.weibo.com/weibo?q=%23%E4%BA%91%E5%88%9D%E4%BB%A4%E9%87%8C%E6%BC%94%E6%8A%80%E6%9C%80%E5%A5%BD%E7%9A%84%E5%B0%B1%E6%98%AF%E5%A5%B9%23) `99.0K 🔥` `NEW`
1. [白小纯至今没加张萌微信](https://s.weibo.com/weibo?q=%23%E7%99%BD%E5%B0%8F%E7%BA%AF%E8%87%B3%E4%BB%8A%E6%B2%A1%E5%8A%A0%E5%BC%A0%E8%90%8C%E5%BE%AE%E4%BF%A1%23) `97.1K 🔥` `NEW`
1. [3年几乎不喝白水越南网红患癌离世](https://s.weibo.com/weibo?q=%233%E5%B9%B4%E5%87%A0%E4%B9%8E%E4%B8%8D%E5%96%9D%E7%99%BD%E6%B0%B4%E8%B6%8A%E5%8D%97%E7%BD%91%E7%BA%A2%E6%82%A3%E7%99%8C%E7%A6%BB%E4%B8%96%23) `96.8K 🔥` `NEW`
1. [洗澡拖延的人建议反复观看](https://s.weibo.com/weibo?q=%23%E6%B4%97%E6%BE%A1%E6%8B%96%E5%BB%B6%E7%9A%84%E4%BA%BA%E5%BB%BA%E8%AE%AE%E5%8F%8D%E5%A4%8D%E8%A7%82%E7%9C%8B%23) `93.6K 🔥` `NEW`
1. [童家堡找了两家律所告黑](https://s.weibo.com/weibo?q=%23%E7%AB%A5%E5%AE%B6%E5%A0%A1%E6%89%BE%E4%BA%86%E4%B8%A4%E5%AE%B6%E5%BE%8B%E6%89%80%E5%91%8A%E9%BB%91%23) `92.5K 🔥` `NEW`
1. [特朗普谈中方将出席G20峰会](https://s.weibo.com/weibo?q=%23%E7%89%B9%E6%9C%97%E6%99%AE%E8%B0%88%E4%B8%AD%E6%96%B9%E5%B0%86%E5%87%BA%E5%B8%ADG20%E5%B3%B0%E4%BC%9A%23) `91.5K 🔥` `NEW`
1. [B站因电诈问题被约谈](https://s.weibo.com/weibo?q=%23B%E7%AB%99%E5%9B%A0%E7%94%B5%E8%AF%88%E9%97%AE%E9%A2%98%E8%A2%AB%E7%BA%A6%E8%B0%88%23) `89.2K 🔥` `NEW`
1. [刘宇宁展示十公分高跟鞋](https://s.weibo.com/weibo?q=%23%E5%88%98%E5%AE%87%E5%AE%81%E5%B1%95%E7%A4%BA%E5%8D%81%E5%85%AC%E5%88%86%E9%AB%98%E8%B7%9F%E9%9E%8B%23) `89.2K 🔥` `NEW`
1. [男子看监控发现三婚妻子裸聊](https://s.weibo.com/weibo?q=%23%E7%94%B7%E5%AD%90%E7%9C%8B%E7%9B%91%E6%8E%A7%E5%8F%91%E7%8E%B0%E4%B8%89%E5%A9%9A%E5%A6%BB%E5%AD%90%E8%A3%B8%E8%81%8A%23) `88.3K 🔥` `NEW`
1. [车祸不严重姥姥却卧床十几年](https://s.weibo.com/weibo?q=%23%E8%BD%A6%E7%A5%B8%E4%B8%8D%E4%B8%A5%E9%87%8D%E5%A7%A5%E5%A7%A5%E5%8D%B4%E5%8D%A7%E5%BA%8A%E5%8D%81%E5%87%A0%E5%B9%B4%23) `86.2K 🔥` `NEW`
1. [沫竹 课代表](https://s.weibo.com/weibo?q=%23%E6%B2%AB%E7%AB%B9%20%E8%AF%BE%E4%BB%A3%E8%A1%A8%23) `82.5K 🔥` `NEW`
1. [赵丽颖锁骨接耳环](https://s.weibo.com/weibo?q=%23%E8%B5%B5%E4%B8%BD%E9%A2%96%E9%94%81%E9%AA%A8%E6%8E%A5%E8%80%B3%E7%8E%AF%23) `78.1K 🔥` `NEW`
1. [OpenAI在华成立首家子公司](https://s.weibo.com/weibo?q=%23OpenAI%E5%9C%A8%E5%8D%8E%E6%88%90%E7%AB%8B%E9%A6%96%E5%AE%B6%E5%AD%90%E5%85%AC%E5%8F%B8%23) `77.0K 🔥` `NEW`
1. [王楚钦给大布打笑了](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E6%A5%9A%E9%92%A6%E7%BB%99%E5%A4%A7%E5%B8%83%E6%89%93%E7%AC%91%E4%BA%86%23) `76.3K 🔥` `NEW`
1. [刘耀文粉丝包场19230座](https://s.weibo.com/weibo?q=%23%E5%88%98%E8%80%80%E6%96%87%E7%B2%89%E4%B8%9D%E5%8C%85%E5%9C%BA19230%E5%BA%A7%23) `74.1K 🔥` `NEW`
1. [很少发烧的人是免疫力好还是差](https://s.weibo.com/weibo?q=%23%E5%BE%88%E5%B0%91%E5%8F%91%E7%83%A7%E7%9A%84%E4%BA%BA%E6%98%AF%E5%85%8D%E7%96%AB%E5%8A%9B%E5%A5%BD%E8%BF%98%E6%98%AF%E5%B7%AE%23) `73.6K 🔥` `NEW`

Updated at 2026-12-12 01:04:02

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
