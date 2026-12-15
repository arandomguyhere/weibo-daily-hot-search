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

1. [穿羽绒服两层比穿多层更暖](https://s.weibo.com/weibo?q=%23%E7%A9%BF%E7%BE%BD%E7%BB%92%E6%9C%8D%E4%B8%A4%E5%B1%82%E6%AF%94%E7%A9%BF%E5%A4%9A%E5%B1%82%E6%9B%B4%E6%9A%96%23) `1.0M 🔥` `NEW`
1. [中美领导人在G20晚宴上交谈](https://s.weibo.com/weibo?q=%23%E4%B8%AD%E7%BE%8E%E9%A2%86%E5%AF%BC%E4%BA%BA%E5%9C%A8G20%E6%99%9A%E5%AE%B4%E4%B8%8A%E4%BA%A4%E8%B0%88%23) `1.0M 🔥` `NEW`
1. [开局之年民生举措落地见效](https://s.weibo.com/weibo?q=%23%E5%BC%80%E5%B1%80%E4%B9%8B%E5%B9%B4%E6%B0%91%E7%94%9F%E4%B8%BE%E6%8E%AA%E8%90%BD%E5%9C%B0%E8%A7%81%E6%95%88%23) `1.0M 🔥` `NEW`
1. [AI或让癌症3年内迎来突破](https://s.weibo.com/weibo?q=%23AI%E6%88%96%E8%AE%A9%E7%99%8C%E7%97%873%E5%B9%B4%E5%86%85%E8%BF%8E%E6%9D%A5%E7%AA%81%E7%A0%B4%23) `1.0M 🔥` `NEW`
1. [高市早苗G20尴尬之行](https://s.weibo.com/weibo?q=%23%E9%AB%98%E5%B8%82%E6%97%A9%E8%8B%97G20%E5%B0%B4%E5%B0%AC%E4%B9%8B%E8%A1%8C%23) `997.6K 🔥` `NEW`
1. [suk直播ob白小纯抽靶](https://s.weibo.com/weibo?q=%23suk%E7%9B%B4%E6%92%ADob%E7%99%BD%E5%B0%8F%E7%BA%AF%E6%8A%BD%E9%9D%B6%23) `984.8K 🔥` `NEW`
1. [此刻的生活进入过日子时代](https://s.weibo.com/weibo?q=%23%E6%AD%A4%E5%88%BB%E7%9A%84%E7%94%9F%E6%B4%BB%E8%BF%9B%E5%85%A5%E8%BF%87%E6%97%A5%E5%AD%90%E6%97%B6%E4%BB%A3%23) `974.7K 🔥` `NEW`
1. [复联5口碑堪比黑暗骑士](https://s.weibo.com/weibo?q=%23%E5%A4%8D%E8%81%945%E5%8F%A3%E7%A2%91%E5%A0%AA%E6%AF%94%E9%BB%91%E6%9A%97%E9%AA%91%E5%A3%AB%23) `972.2K 🔥` `NEW`
1. [马斯克纠正对中国一错误认知](https://s.weibo.com/weibo?q=%23%E9%A9%AC%E6%96%AF%E5%85%8B%E7%BA%A0%E6%AD%A3%E5%AF%B9%E4%B8%AD%E5%9B%BD%E4%B8%80%E9%94%99%E8%AF%AF%E8%AE%A4%E7%9F%A5%23) `955.1K 🔥` `NEW`
1. [震情为令雪夜破冰](https://s.weibo.com/weibo?q=%23%E9%9C%87%E6%83%85%E4%B8%BA%E4%BB%A4%E9%9B%AA%E5%A4%9C%E7%A0%B4%E5%86%B0%23) `945.9K 🔥` `NEW`
1. [红果付费免广告](https://s.weibo.com/weibo?q=%23%E7%BA%A2%E6%9E%9C%E4%BB%98%E8%B4%B9%E5%85%8D%E5%B9%BF%E5%91%8A%23) `933.8K 🔥` `NEW`
1. [娜然不和宾客握手霍启山头都大了](https://s.weibo.com/weibo?q=%23%E5%A8%9C%E7%84%B6%E4%B8%8D%E5%92%8C%E5%AE%BE%E5%AE%A2%E6%8F%A1%E6%89%8B%E9%9C%8D%E5%90%AF%E5%B1%B1%E5%A4%B4%E9%83%BD%E5%A4%A7%E4%BA%86%23) `915.9K 🔥` `NEW`
1. [新国标充电宝卖到400元](https://s.weibo.com/weibo?q=%23%E6%96%B0%E5%9B%BD%E6%A0%87%E5%85%85%E7%94%B5%E5%AE%9D%E5%8D%96%E5%88%B0400%E5%85%83%23) `910.9K 🔥` `NEW`
1. [井柏然没有否认有老婆](https://s.weibo.com/weibo?q=%23%E4%BA%95%E6%9F%8F%E7%84%B6%E6%B2%A1%E6%9C%89%E5%90%A6%E8%AE%A4%E6%9C%89%E8%80%81%E5%A9%86%23) `900.6K 🔥` `NEW`
1. [贾冰对金晨的称呼](https://s.weibo.com/weibo?q=%23%E8%B4%BE%E5%86%B0%E5%AF%B9%E9%87%91%E6%99%A8%E7%9A%84%E7%A7%B0%E5%91%BC%23) `838.4K 🔥` `NEW`
1. [景甜真是跟谁同框都不输](https://s.weibo.com/weibo?q=%23%E6%99%AF%E7%94%9C%E7%9C%9F%E6%98%AF%E8%B7%9F%E8%B0%81%E5%90%8C%E6%A1%86%E9%83%BD%E4%B8%8D%E8%BE%93%23) `597.7K 🔥` `NEW`
1. [为什么精子能在女性体内活那么久](https://s.weibo.com/weibo?q=%23%E4%B8%BA%E4%BB%80%E4%B9%88%E7%B2%BE%E5%AD%90%E8%83%BD%E5%9C%A8%E5%A5%B3%E6%80%A7%E4%BD%93%E5%86%85%E6%B4%BB%E9%82%A3%E4%B9%88%E4%B9%85%23) `435.5K 🔥` `NEW`
1. [大帅 狂魔哥旗下主播](https://s.weibo.com/weibo?q=%23%E5%A4%A7%E5%B8%85%20%E7%8B%82%E9%AD%94%E5%93%A5%E6%97%97%E4%B8%8B%E4%B8%BB%E6%92%AD%23) `348.1K 🔥` `NEW`
1. [陈意礼被骗1700万](https://s.weibo.com/weibo?q=%23%E9%99%88%E6%84%8F%E7%A4%BC%E8%A2%AB%E9%AA%971700%E4%B8%87%23) `340.2K 🔥` `NEW`
1. [官方回应女子柬埔寨产子后商场流浪](https://s.weibo.com/weibo?q=%23%E5%AE%98%E6%96%B9%E5%9B%9E%E5%BA%94%E5%A5%B3%E5%AD%90%E6%9F%AC%E5%9F%94%E5%AF%A8%E4%BA%A7%E5%AD%90%E5%90%8E%E5%95%86%E5%9C%BA%E6%B5%81%E6%B5%AA%23) `329.0K 🔥` `NEW`
1. [天霸刺激杯排名](https://s.weibo.com/weibo?q=%23%E5%A4%A9%E9%9C%B8%E5%88%BA%E6%BF%80%E6%9D%AF%E6%8E%92%E5%90%8D%23) `327.9K 🔥` `NEW`
1. [突然理解为什么有人学东西快了](https://s.weibo.com/weibo?q=%23%E7%AA%81%E7%84%B6%E7%90%86%E8%A7%A3%E4%B8%BA%E4%BB%80%E4%B9%88%E6%9C%89%E4%BA%BA%E5%AD%A6%E4%B8%9C%E8%A5%BF%E5%BF%AB%E4%BA%86%23) `327.9K 🔥` `NEW`
1. [贾冰都不敢发了](https://s.weibo.com/weibo?q=%23%E8%B4%BE%E5%86%B0%E9%83%BD%E4%B8%8D%E6%95%A2%E5%8F%91%E4%BA%86%23) `326.9K 🔥` `NEW`
1. [宇树科技拟用35亿闲置资金理财](https://s.weibo.com/weibo?q=%23%E5%AE%87%E6%A0%91%E7%A7%91%E6%8A%80%E6%8B%9F%E7%94%A835%E4%BA%BF%E9%97%B2%E7%BD%AE%E8%B5%84%E9%87%91%E7%90%86%E8%B4%A2%23) `317.5K 🔥` `NEW`
1. [许飞杭州活动哭了](https://s.weibo.com/weibo?q=%23%E8%AE%B8%E9%A3%9E%E6%9D%AD%E5%B7%9E%E6%B4%BB%E5%8A%A8%E5%93%AD%E4%BA%86%23) `310.5K 🔥` `NEW`
1. [刺激杯排名](https://s.weibo.com/weibo?q=%23%E5%88%BA%E6%BF%80%E6%9D%AF%E6%8E%92%E5%90%8D%23) `298.2K 🔥` `NEW`
1. [体坛 烧心](https://s.weibo.com/weibo?q=%23%E4%BD%93%E5%9D%9B%20%E7%83%A7%E5%BF%83%23) `292.5K 🔥` `NEW`
1. [青稚抽白小纯](https://s.weibo.com/weibo?q=%23%E9%9D%92%E7%A8%9A%E6%8A%BD%E7%99%BD%E5%B0%8F%E7%BA%AF%23) `286.7K 🔥` `NEW`
1. [短剧演员赵早儿离世](https://s.weibo.com/weibo?q=%23%E7%9F%AD%E5%89%A7%E6%BC%94%E5%91%98%E8%B5%B5%E6%97%A9%E5%84%BF%E7%A6%BB%E4%B8%96%23) `286.5K 🔥` `NEW`
1. [黄景瑜王楚然 京洛再无佳人](https://s.weibo.com/weibo?q=%23%E9%BB%84%E6%99%AF%E7%91%9C%E7%8E%8B%E6%A5%9A%E7%84%B6%20%E4%BA%AC%E6%B4%9B%E5%86%8D%E6%97%A0%E4%BD%B3%E4%BA%BA%23) `284.2K 🔥` `NEW`
1. [吴奇隆带刘诗诗去韩国玩](https://s.weibo.com/weibo?q=%23%E5%90%B4%E5%A5%87%E9%9A%86%E5%B8%A6%E5%88%98%E8%AF%97%E8%AF%97%E5%8E%BB%E9%9F%A9%E5%9B%BD%E7%8E%A9%23) `282.0K 🔥` `NEW`
1. [体坛谁架枪](https://s.weibo.com/weibo?q=%23%E4%BD%93%E5%9D%9B%E8%B0%81%E6%9E%B6%E6%9E%AA%23) `280.9K 🔥` `NEW`
1. [暖阳阳回应猪被吃掉传言](https://s.weibo.com/weibo?q=%23%E6%9A%96%E9%98%B3%E9%98%B3%E5%9B%9E%E5%BA%94%E7%8C%AA%E8%A2%AB%E5%90%83%E6%8E%89%E4%BC%A0%E8%A8%80%23) `267.5K 🔥` `NEW`
1. [云初令热度](https://s.weibo.com/weibo?q=%23%E4%BA%91%E5%88%9D%E4%BB%A4%E7%83%AD%E5%BA%A6%23) `260.8K 🔥` `NEW`
1. [养猪博主暖阳阳被扒猪疑被吃掉](https://s.weibo.com/weibo?q=%23%E5%85%BB%E7%8C%AA%E5%8D%9A%E4%B8%BB%E6%9A%96%E9%98%B3%E9%98%B3%E8%A2%AB%E6%89%92%E7%8C%AA%E7%96%91%E8%A2%AB%E5%90%83%E6%8E%89%23) `257.3K 🔥` `NEW`
1. [你看到的碗是顺时针还是逆时针](https://s.weibo.com/weibo?q=%23%E4%BD%A0%E7%9C%8B%E5%88%B0%E7%9A%84%E7%A2%97%E6%98%AF%E9%A1%BA%E6%97%B6%E9%92%88%E8%BF%98%E6%98%AF%E9%80%86%E6%97%B6%E9%92%88%23) `249.2K 🔥` `NEW`
1. [特斯拉员工工作10年的奖励](https://s.weibo.com/weibo?q=%23%E7%89%B9%E6%96%AF%E6%8B%89%E5%91%98%E5%B7%A5%E5%B7%A5%E4%BD%9C10%E5%B9%B4%E7%9A%84%E5%A5%96%E5%8A%B1%23) `248.0K 🔥` `NEW`
1. [文吉儿王子璇线 消失](https://s.weibo.com/weibo?q=%23%E6%96%87%E5%90%89%E5%84%BF%E7%8E%8B%E5%AD%90%E7%92%87%E7%BA%BF%20%E6%B6%88%E5%A4%B1%23) `247.9K 🔥` `NEW`
1. [范丞丞金晨三年没有互关](https://s.weibo.com/weibo?q=%23%E8%8C%83%E4%B8%9E%E4%B8%9E%E9%87%91%E6%99%A8%E4%B8%89%E5%B9%B4%E6%B2%A1%E6%9C%89%E4%BA%92%E5%85%B3%23) `245.3K 🔥` `NEW`
1. [被嫖客杀害母亲不让女儿碰自己毛巾](https://s.weibo.com/weibo?q=%23%E8%A2%AB%E5%AB%96%E5%AE%A2%E6%9D%80%E5%AE%B3%E6%AF%8D%E4%BA%B2%E4%B8%8D%E8%AE%A9%E5%A5%B3%E5%84%BF%E7%A2%B0%E8%87%AA%E5%B7%B1%E6%AF%9B%E5%B7%BE%23) `244.8K 🔥` `NEW`
1. [4个月宝宝戴矫正头盔致头脸偏斜](https://s.weibo.com/weibo?q=%234%E4%B8%AA%E6%9C%88%E5%AE%9D%E5%AE%9D%E6%88%B4%E7%9F%AB%E6%AD%A3%E5%A4%B4%E7%9B%94%E8%87%B4%E5%A4%B4%E8%84%B8%E5%81%8F%E6%96%9C%23) `239.3K 🔥` `NEW`
1. [纽约华人男子开枪致非裔等劫匪死伤](https://s.weibo.com/weibo?q=%23%E7%BA%BD%E7%BA%A6%E5%8D%8E%E4%BA%BA%E7%94%B7%E5%AD%90%E5%BC%80%E6%9E%AA%E8%87%B4%E9%9D%9E%E8%A3%94%E7%AD%89%E5%8A%AB%E5%8C%AA%E6%AD%BB%E4%BC%A4%23) `237.6K 🔥` `NEW`
1. [特朗普要求G20额外受邀领导人安静点](https://s.weibo.com/weibo?q=%23%E7%89%B9%E6%9C%97%E6%99%AE%E8%A6%81%E6%B1%82G20%E9%A2%9D%E5%A4%96%E5%8F%97%E9%82%80%E9%A2%86%E5%AF%BC%E4%BA%BA%E5%AE%89%E9%9D%99%E7%82%B9%23) `222.0K 🔥` `NEW`
1. [咚咚 4AM](https://s.weibo.com/weibo?q=%23%E5%92%9A%E5%92%9A%204AM%23) `215.2K 🔥` `NEW`
1. [水谷隼拿奥运会奖金炒股瞬间亏完](https://s.weibo.com/weibo?q=%23%E6%B0%B4%E8%B0%B7%E9%9A%BC%E6%8B%BF%E5%A5%A5%E8%BF%90%E4%BC%9A%E5%A5%96%E9%87%91%E7%82%92%E8%82%A1%E7%9E%AC%E9%97%B4%E4%BA%8F%E5%AE%8C%23) `215.1K 🔥` `NEW`
1. [霍启刚差点错过郭晶晶](https://s.weibo.com/weibo?q=%23%E9%9C%8D%E5%90%AF%E5%88%9A%E5%B7%AE%E7%82%B9%E9%94%99%E8%BF%87%E9%83%AD%E6%99%B6%E6%99%B6%23) `214.3K 🔥` `NEW`
1. [此刻的生活大结局](https://s.weibo.com/weibo?q=%23%E6%AD%A4%E5%88%BB%E7%9A%84%E7%94%9F%E6%B4%BB%E5%A4%A7%E7%BB%93%E5%B1%80%23) `213.9K 🔥` `NEW`
1. [郑帝元ins回归](https://s.weibo.com/weibo?q=%23%E9%83%91%E5%B8%9D%E5%85%83ins%E5%9B%9E%E5%BD%92%23) `213.5K 🔥` `NEW`
1. [你升级iOS27.3了吗](https://s.weibo.com/weibo?q=%23%E4%BD%A0%E5%8D%87%E7%BA%A7iOS27.3%E4%BA%86%E5%90%97%23) `213.1K 🔥` `NEW`
1. [岳云鹏准备当大厨了](https://s.weibo.com/weibo?q=%23%E5%B2%B3%E4%BA%91%E9%B9%8F%E5%87%86%E5%A4%87%E5%BD%93%E5%A4%A7%E5%8E%A8%E4%BA%86%23) `212.4K 🔥` `NEW`
1. [王菲疑似为了分享自拍发的EP](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E8%8F%B2%E7%96%91%E4%BC%BC%E4%B8%BA%E4%BA%86%E5%88%86%E4%BA%AB%E8%87%AA%E6%8B%8D%E5%8F%91%E7%9A%84EP%23) `212.1K 🔥` `NEW`

Updated at 2026-12-15 23:45:04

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
