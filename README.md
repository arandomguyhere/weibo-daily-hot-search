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

1. [新能源汽车](https://s.weibo.com/weibo?q=%23%E6%96%B0%E8%83%BD%E6%BA%90%E6%B1%BD%E8%BD%A6%23) `1.2M 🔥` `NEW`
1. [京东声明注资追觅](https://s.weibo.com/weibo?q=%23%E4%BA%AC%E4%B8%9C%E5%A3%B0%E6%98%8E%E6%B3%A8%E8%B5%84%E8%BF%BD%E8%A7%85%23) `968.6K 🔥` `NEW`
1. [我国快递年业务量首超2000亿件](https://s.weibo.com/weibo?q=%23%E6%88%91%E5%9B%BD%E5%BF%AB%E9%80%92%E5%B9%B4%E4%B8%9A%E5%8A%A1%E9%87%8F%E9%A6%96%E8%B6%852000%E4%BA%BF%E4%BB%B6%23) `928.1K 🔥` `NEW`
1. [我的年度美味清单](https://s.weibo.com/weibo?q=%23%E6%88%91%E7%9A%84%E5%B9%B4%E5%BA%A6%E7%BE%8E%E5%91%B3%E6%B8%85%E5%8D%95%23) `925.1K 🔥` `NEW`
1. [浏阳烟花厂爆炸事故调查报告公布](https://s.weibo.com/weibo?q=%23%E6%B5%8F%E9%98%B3%E7%83%9F%E8%8A%B1%E5%8E%82%E7%88%86%E7%82%B8%E4%BA%8B%E6%95%85%E8%B0%83%E6%9F%A5%E6%8A%A5%E5%91%8A%E5%85%AC%E5%B8%83%23) `919.7K 🔥` `NEW`
1. [高中生确诊白血病后冻精家人发声](https://s.weibo.com/weibo?q=%23%E9%AB%98%E4%B8%AD%E7%94%9F%E7%A1%AE%E8%AF%8A%E7%99%BD%E8%A1%80%E7%97%85%E5%90%8E%E5%86%BB%E7%B2%BE%E5%AE%B6%E4%BA%BA%E5%8F%91%E5%A3%B0%23) `740.1K 🔥` `NEW`
1. [星光大赏 鼻子](https://s.weibo.com/weibo?q=%23%E6%98%9F%E5%85%89%E5%A4%A7%E8%B5%8F%20%E9%BC%BB%E5%AD%90%23) `709.5K 🔥` `NEW`
1. [周雨被禁赛一年](https://s.weibo.com/weibo?q=%23%E5%91%A8%E9%9B%A8%E8%A2%AB%E7%A6%81%E8%B5%9B%E4%B8%80%E5%B9%B4%23) `580.2K 🔥` `NEW`
1. [白小纯旅行第15天对青稚的态度](https://s.weibo.com/weibo?q=%23%E7%99%BD%E5%B0%8F%E7%BA%AF%E6%97%85%E8%A1%8C%E7%AC%AC15%E5%A4%A9%E5%AF%B9%E9%9D%92%E7%A8%9A%E7%9A%84%E6%80%81%E5%BA%A6%23) `560.7K 🔥` `NEW`
1. [金谷园 排队2万桌](https://s.weibo.com/weibo?q=%23%E9%87%91%E8%B0%B7%E5%9B%AD%20%E6%8E%92%E9%98%9F2%E4%B8%87%E6%A1%8C%23) `485.4K 🔥` `NEW`
1. [苏梅岛](https://s.weibo.com/weibo?q=%23%E8%8B%8F%E6%A2%85%E5%B2%9B%23) `483.7K 🔥` `NEW`
1. [李乃文在暗示谁](https://s.weibo.com/weibo?q=%23%E6%9D%8E%E4%B9%83%E6%96%87%E5%9C%A8%E6%9A%97%E7%A4%BA%E8%B0%81%23) `482.3K 🔥` `NEW`
1. [王鸥变样了](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E9%B8%A5%E5%8F%98%E6%A0%B7%E4%BA%86%23) `477.4K 🔥` `NEW`
1. [乒协处罚公告](https://s.weibo.com/weibo?q=%23%E4%B9%92%E5%8D%8F%E5%A4%84%E7%BD%9A%E5%85%AC%E5%91%8A%23) `475.5K 🔥` `NEW`
1. [TF家族真四代同堂了](https://s.weibo.com/weibo?q=%23TF%E5%AE%B6%E6%97%8F%E7%9C%9F%E5%9B%9B%E4%BB%A3%E5%90%8C%E5%A0%82%E4%BA%86%23) `385.1K 🔥` `NEW`
1. [车银优疑似被封杀了](https://s.weibo.com/weibo?q=%23%E8%BD%A6%E9%93%B6%E4%BC%98%E7%96%91%E4%BC%BC%E8%A2%AB%E5%B0%81%E6%9D%80%E4%BA%86%23) `381.2K 🔥` `NEW`
1. [梁咏琪拒绝刘德华拥抱](https://s.weibo.com/weibo?q=%23%E6%A2%81%E5%92%8F%E7%90%AA%E6%8B%92%E7%BB%9D%E5%88%98%E5%BE%B7%E5%8D%8E%E6%8B%A5%E6%8A%B1%23) `272.2K 🔥` `NEW`
1. [日本年会上女性集体跪拜引争议](https://s.weibo.com/weibo?q=%23%E6%97%A5%E6%9C%AC%E5%B9%B4%E4%BC%9A%E4%B8%8A%E5%A5%B3%E6%80%A7%E9%9B%86%E4%BD%93%E8%B7%AA%E6%8B%9C%E5%BC%95%E4%BA%89%E8%AE%AE%23) `271.6K 🔥` `NEW`
1. [机器人干家务突然失控狂踹家具](https://s.weibo.com/weibo?q=%23%E6%9C%BA%E5%99%A8%E4%BA%BA%E5%B9%B2%E5%AE%B6%E5%8A%A1%E7%AA%81%E7%84%B6%E5%A4%B1%E6%8E%A7%E7%8B%82%E8%B8%B9%E5%AE%B6%E5%85%B7%23) `270.8K 🔥` `NEW`
1. [俄方称已邀请泽连斯基赴莫斯科](https://s.weibo.com/weibo?q=%23%E4%BF%84%E6%96%B9%E7%A7%B0%E5%B7%B2%E9%82%80%E8%AF%B7%E6%B3%BD%E8%BF%9E%E6%96%AF%E5%9F%BA%E8%B5%B4%E8%8E%AB%E6%96%AF%E7%A7%91%23) `270.2K 🔥` `NEW`
1. [赵丽颖一直在闷声干大事](https://s.weibo.com/weibo?q=%23%E8%B5%B5%E4%B8%BD%E9%A2%96%E4%B8%80%E7%9B%B4%E5%9C%A8%E9%97%B7%E5%A3%B0%E5%B9%B2%E5%A4%A7%E4%BA%8B%23) `269.2K 🔥` `NEW`
1. [厉娜 许飞](https://s.weibo.com/weibo?q=%23%E5%8E%89%E5%A8%9C%20%E8%AE%B8%E9%A3%9E%23) `268.5K 🔥` `NEW`
1. [文王 一周涨粉600万](https://s.weibo.com/weibo?q=%23%E6%96%87%E7%8E%8B%20%E4%B8%80%E5%91%A8%E6%B6%A8%E7%B2%89600%E4%B8%87%23) `268.4K 🔥` `NEW`
1. [京东称追觅确有失误](https://s.weibo.com/weibo?q=%23%E4%BA%AC%E4%B8%9C%E7%A7%B0%E8%BF%BD%E8%A7%85%E7%A1%AE%E6%9C%89%E5%A4%B1%E8%AF%AF%23) `266.9K 🔥` `NEW`
1. [刘亦菲 咸雪](https://s.weibo.com/weibo?q=%23%E5%88%98%E4%BA%A6%E8%8F%B2%20%E5%92%B8%E9%9B%AA%23) `266.2K 🔥` `NEW`
1. [薛记炒货店员称不知道红薯条咋火的](https://s.weibo.com/weibo?q=%23%E8%96%9B%E8%AE%B0%E7%82%92%E8%B4%A7%E5%BA%97%E5%91%98%E7%A7%B0%E4%B8%8D%E7%9F%A5%E9%81%93%E7%BA%A2%E8%96%AF%E6%9D%A1%E5%92%8B%E7%81%AB%E7%9A%84%23) `265.6K 🔥` `NEW`
1. [黄磊二女儿比多多还高了](https://s.weibo.com/weibo?q=%23%E9%BB%84%E7%A3%8A%E4%BA%8C%E5%A5%B3%E5%84%BF%E6%AF%94%E5%A4%9A%E5%A4%9A%E8%BF%98%E9%AB%98%E4%BA%86%23) `265.3K 🔥` `NEW`
1. [厉娜方已报案](https://s.weibo.com/weibo?q=%23%E5%8E%89%E5%A8%9C%E6%96%B9%E5%B7%B2%E6%8A%A5%E6%A1%88%23) `264.6K 🔥` `NEW`
1. [沈腾抱了贾玲一下](https://s.weibo.com/weibo?q=%23%E6%B2%88%E8%85%BE%E6%8A%B1%E4%BA%86%E8%B4%BE%E7%8E%B2%E4%B8%80%E4%B8%8B%23) `263.8K 🔥` `NEW`
1. [文王](https://s.weibo.com/weibo?q=%23%E6%96%87%E7%8E%8B%23) `262.8K 🔥` `NEW`
1. [领域回复](https://s.weibo.com/weibo?q=%23%E9%A2%86%E5%9F%9F%E5%9B%9E%E5%A4%8D%23) `261.7K 🔥` `NEW`
1. [pel和平精英职业联赛](https://s.weibo.com/weibo?q=%23pel%E5%92%8C%E5%B9%B3%E7%B2%BE%E8%8B%B1%E8%81%8C%E4%B8%9A%E8%81%94%E8%B5%9B%23) `261.3K 🔥` `NEW`
1. [宫百万主人否认弃虎逃回国](https://s.weibo.com/weibo?q=%23%E5%AE%AB%E7%99%BE%E4%B8%87%E4%B8%BB%E4%BA%BA%E5%90%A6%E8%AE%A4%E5%BC%83%E8%99%8E%E9%80%83%E5%9B%9E%E5%9B%BD%23) `260.6K 🔥` `NEW`
1. [DK欠薪惊动韩国政府国会](https://s.weibo.com/weibo?q=%23DK%E6%AC%A0%E8%96%AA%E6%83%8A%E5%8A%A8%E9%9F%A9%E5%9B%BD%E6%94%BF%E5%BA%9C%E5%9B%BD%E4%BC%9A%23) `260.1K 🔥` `NEW`
1. [银行回应存12万点钞机震落1700元](https://s.weibo.com/weibo?q=%23%E9%93%B6%E8%A1%8C%E5%9B%9E%E5%BA%94%E5%AD%9812%E4%B8%87%E7%82%B9%E9%92%9E%E6%9C%BA%E9%9C%87%E8%90%BD1700%E5%85%83%23) `251.1K 🔥` `NEW`
1. [王嘉尔说休息的多了](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E5%98%89%E5%B0%94%E8%AF%B4%E4%BC%91%E6%81%AF%E7%9A%84%E5%A4%9A%E4%BA%86%23) `251.1K 🔥` `NEW`
1. [沈腾贾玲同框 今夕是何年](https://s.weibo.com/weibo?q=%23%E6%B2%88%E8%85%BE%E8%B4%BE%E7%8E%B2%E5%90%8C%E6%A1%86%20%E4%BB%8A%E5%A4%95%E6%98%AF%E4%BD%95%E5%B9%B4%23) `251.0K 🔥` `NEW`
1. [周深踩完谭松韵飘带踩孟子义裙摆](https://s.weibo.com/weibo?q=%23%E5%91%A8%E6%B7%B1%E8%B8%A9%E5%AE%8C%E8%B0%AD%E6%9D%BE%E9%9F%B5%E9%A3%98%E5%B8%A6%E8%B8%A9%E5%AD%9F%E5%AD%90%E4%B9%89%E8%A3%99%E6%91%86%23) `250.7K 🔥` `NEW`
1. [复联5删减内容](https://s.weibo.com/weibo?q=%23%E5%A4%8D%E8%81%945%E5%88%A0%E5%87%8F%E5%86%85%E5%AE%B9%23) `250.6K 🔥` `NEW`
1. [任时完 高跟鞋驾驶证](https://s.weibo.com/weibo?q=%23%E4%BB%BB%E6%97%B6%E5%AE%8C%20%E9%AB%98%E8%B7%9F%E9%9E%8B%E9%A9%BE%E9%A9%B6%E8%AF%81%23) `250.4K 🔥` `NEW`
1. [社会化程度高才听得懂的潜台词](https://s.weibo.com/weibo?q=%23%E7%A4%BE%E4%BC%9A%E5%8C%96%E7%A8%8B%E5%BA%A6%E9%AB%98%E6%89%8D%E5%90%AC%E5%BE%97%E6%87%82%E7%9A%84%E6%BD%9C%E5%8F%B0%E8%AF%8D%23) `250.4K 🔥` `NEW`
1. [徐州一订婚宴被民警当场叫停](https://s.weibo.com/weibo?q=%23%E5%BE%90%E5%B7%9E%E4%B8%80%E8%AE%A2%E5%A9%9A%E5%AE%B4%E8%A2%AB%E6%B0%91%E8%AD%A6%E5%BD%93%E5%9C%BA%E5%8F%AB%E5%81%9C%23) `248.6K 🔥` `NEW`
1. [男生确诊白血病父母紧急冻精](https://s.weibo.com/weibo?q=%23%E7%94%B7%E7%94%9F%E7%A1%AE%E8%AF%8A%E7%99%BD%E8%A1%80%E7%97%85%E7%88%B6%E6%AF%8D%E7%B4%A7%E6%80%A5%E5%86%BB%E7%B2%BE%23) `236.6K 🔥` `NEW`
1. [榜一大哥骗走主播100多万元](https://s.weibo.com/weibo?q=%23%E6%A6%9C%E4%B8%80%E5%A4%A7%E5%93%A5%E9%AA%97%E8%B5%B0%E4%B8%BB%E6%92%AD100%E5%A4%9A%E4%B8%87%E5%85%83%23) `230.5K 🔥` `NEW`
1. [羊年央视春晚彩排](https://s.weibo.com/weibo?q=%23%E7%BE%8A%E5%B9%B4%E5%A4%AE%E8%A7%86%E6%98%A5%E6%99%9A%E5%BD%A9%E6%8E%92%23) `229.0K 🔥` `NEW`
1. [你的工作被AI烤到几分熟了](https://s.weibo.com/weibo?q=%23%E4%BD%A0%E7%9A%84%E5%B7%A5%E4%BD%9C%E8%A2%ABAI%E7%83%A4%E5%88%B0%E5%87%A0%E5%88%86%E7%86%9F%E4%BA%86%23) `227.8K 🔥` `NEW`
1. [乌克兰动保回应宫百万状态](https://s.weibo.com/weibo?q=%23%E4%B9%8C%E5%85%8B%E5%85%B0%E5%8A%A8%E4%BF%9D%E5%9B%9E%E5%BA%94%E5%AE%AB%E7%99%BE%E4%B8%87%E7%8A%B6%E6%80%81%23) `223.6K 🔥` `NEW`
1. [家里老人有心血管病的要当心流感](https://s.weibo.com/weibo?q=%23%E5%AE%B6%E9%87%8C%E8%80%81%E4%BA%BA%E6%9C%89%E5%BF%83%E8%A1%80%E7%AE%A1%E7%97%85%E7%9A%84%E8%A6%81%E5%BD%93%E5%BF%83%E6%B5%81%E6%84%9F%23) `221.3K 🔥` `NEW`
1. [暖手暖心康师傅](https://s.weibo.com/weibo?q=%23%E6%9A%96%E6%89%8B%E6%9A%96%E5%BF%83%E5%BA%B7%E5%B8%88%E5%82%85%23) `651.0K 🔥` `+51%`
1. [冬至](https://s.weibo.com/weibo?q=%23%E5%86%AC%E8%87%B3%23) `608.7K 🔥` `+51%`

Updated at 2026-12-22 19:19:52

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
