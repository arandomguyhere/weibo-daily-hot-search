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

1. [2027新年贺词 (2027 New Year's greetings)](https://s.weibo.com/weibo?q=%232027%E6%96%B0%E5%B9%B4%E8%B4%BA%E8%AF%8D%23) `468.9K 🔥` `NEW`
1. [新年快乐](https://s.weibo.com/weibo?q=%23%E6%96%B0%E5%B9%B4%E5%BF%AB%E4%B9%90%23) `467.6K 🔥` `NEW`
1. [2027新年贺词金句](https://s.weibo.com/weibo?q=%232027%E6%96%B0%E5%B9%B4%E8%B4%BA%E8%AF%8D%E9%87%91%E5%8F%A5%23) `466.6K 🔥` `NEW`
1. [2027壁纸](https://s.weibo.com/weibo?q=%232027%E5%A3%81%E7%BA%B8%23) `464.5K 🔥` `NEW`
1. [湖南卫视30年母带](https://s.weibo.com/weibo?q=%23%E6%B9%96%E5%8D%97%E5%8D%AB%E8%A7%8630%E5%B9%B4%E6%AF%8D%E5%B8%A6%23) `463.8K 🔥` `NEW`
1. [马天宇晒后会友期合照](https://s.weibo.com/weibo?q=%23%E9%A9%AC%E5%A4%A9%E5%AE%87%E6%99%92%E5%90%8E%E4%BC%9A%E5%8F%8B%E6%9C%9F%E5%90%88%E7%85%A7%23) `461.4K 🔥` `NEW`
1. [新年第一份善意来自无名之辈](https://s.weibo.com/weibo?q=%23%E6%96%B0%E5%B9%B4%E7%AC%AC%E4%B8%80%E4%BB%BD%E5%96%84%E6%84%8F%E6%9D%A5%E8%87%AA%E6%97%A0%E5%90%8D%E4%B9%8B%E8%BE%88%23) `461.2K 🔥` `NEW`
1. [张凌赫耍帅忘了流程](https://s.weibo.com/weibo?q=%23%E5%BC%A0%E5%87%8C%E8%B5%AB%E8%80%8D%E5%B8%85%E5%BF%98%E4%BA%86%E6%B5%81%E7%A8%8B%23) `461.2K 🔥` `NEW`
1. [新年红包](https://s.weibo.com/weibo?q=%23%E6%96%B0%E5%B9%B4%E7%BA%A2%E5%8C%85%23) `459.4K 🔥` `NEW`
1. [湖南卫视杀疯了](https://s.weibo.com/weibo?q=%23%E6%B9%96%E5%8D%97%E5%8D%AB%E8%A7%86%E6%9D%80%E7%96%AF%E4%BA%86%23) `457.4K 🔥` `NEW`
1. [祝祖国时和岁稔物阜民丰 (I wish the motherland a prosperous and prosperous year, prosperity and prosperity for the people.)](https://s.weibo.com/weibo?q=%23%E7%A5%9D%E7%A5%96%E5%9B%BD%E6%97%B6%E5%92%8C%E5%B2%81%E7%A8%94%E7%89%A9%E9%98%9C%E6%B0%91%E4%B8%B0%23) `456.5K 🔥` `NEW`
1. [阿信 假唱](https://s.weibo.com/weibo?q=%23%E9%98%BF%E4%BF%A1%20%E5%81%87%E5%94%B1%23) `454.8K 🔥` `NEW`
1. [王楚然穿这么美也跟陶喆怪叫吗](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E6%A5%9A%E7%84%B6%E7%A9%BF%E8%BF%99%E4%B9%88%E7%BE%8E%E4%B9%9F%E8%B7%9F%E9%99%B6%E5%96%86%E6%80%AA%E5%8F%AB%E5%90%97%23) `451.4K 🔥` `NEW`
1. [鞠婧祎公主切 少女暴君](https://s.weibo.com/weibo?q=%23%E9%9E%A0%E5%A9%A7%E7%A5%8E%E5%85%AC%E4%B8%BB%E5%88%87%20%E5%B0%91%E5%A5%B3%E6%9A%B4%E5%90%9B%23) `450.0K 🔥` `NEW`
1. [贝儿 难听](https://s.weibo.com/weibo?q=%23%E8%B4%9D%E5%84%BF%20%E9%9A%BE%E5%90%AC%23) `448.7K 🔥` `NEW`
1. [张凌赫摘面纱已经成神了](https://s.weibo.com/weibo?q=%23%E5%BC%A0%E5%87%8C%E8%B5%AB%E6%91%98%E9%9D%A2%E7%BA%B1%E5%B7%B2%E7%BB%8F%E6%88%90%E7%A5%9E%E4%BA%86%23) `447.1K 🔥` `NEW`
1. [名侦探柯南](https://s.weibo.com/weibo?q=%23%E5%90%8D%E4%BE%A6%E6%8E%A2%E6%9F%AF%E5%8D%97%23) `445.3K 🔥` `NEW`
1. [跨年 吃葡萄](https://s.weibo.com/weibo?q=%23%E8%B7%A8%E5%B9%B4%20%E5%90%83%E8%91%A1%E8%90%84%23) `443.0K 🔥` `NEW`
1. [跨年文案](https://s.weibo.com/weibo?q=%23%E8%B7%A8%E5%B9%B4%E6%96%87%E6%A1%88%23) `442.0K 🔥` `NEW`
1. [旧版iPhone零点击攻击](https://s.weibo.com/weibo?q=%23%E6%97%A7%E7%89%88iPhone%E9%9B%B6%E7%82%B9%E5%87%BB%E6%94%BB%E5%87%BB%23) `440.8K 🔥` `NEW`
1. [徐明浩好稳 (Xu Minghao is so stable)](https://s.weibo.com/weibo?q=%23%E5%BE%90%E6%98%8E%E6%B5%A9%E5%A5%BD%E7%A8%B3%23) `438.7K 🔥` `NEW`
1. [薛之谦把万兽之王搬上跨年舞台](https://s.weibo.com/weibo?q=%23%E8%96%9B%E4%B9%8B%E8%B0%A6%E6%8A%8A%E4%B8%87%E5%85%BD%E4%B9%8B%E7%8E%8B%E6%90%AC%E4%B8%8A%E8%B7%A8%E5%B9%B4%E8%88%9E%E5%8F%B0%23) `437.9K 🔥` `NEW`
1. [许飞厉娜同台 气氛微妙](https://s.weibo.com/weibo?q=%23%E8%AE%B8%E9%A3%9E%E5%8E%89%E5%A8%9C%E5%90%8C%E5%8F%B0%20%E6%B0%94%E6%B0%9B%E5%BE%AE%E5%A6%99%23) `436.1K 🔥` `NEW`
1. [青稚把奖杯自拍放C位](https://s.weibo.com/weibo?q=%23%E9%9D%92%E7%A8%9A%E6%8A%8A%E5%A5%96%E6%9D%AF%E8%87%AA%E6%8B%8D%E6%94%BEC%E4%BD%8D%23) `433.8K 🔥` `NEW`
1. [张杰吉尼斯世界纪录](https://s.weibo.com/weibo?q=%23%E5%BC%A0%E6%9D%B0%E5%90%89%E5%B0%BC%E6%96%AF%E4%B8%96%E7%95%8C%E7%BA%AA%E5%BD%95%23) `367.8K 🔥` `NEW`
1. [跨年](https://s.weibo.com/weibo?q=%23%E8%B7%A8%E5%B9%B4%23) `360.4K 🔥` `NEW`
1. [伞兵走的这段完全铸就经典了](https://s.weibo.com/weibo?q=%23%E4%BC%9E%E5%85%B5%E8%B5%B0%E7%9A%84%E8%BF%99%E6%AE%B5%E5%AE%8C%E5%85%A8%E9%93%B8%E5%B0%B1%E7%BB%8F%E5%85%B8%E4%BA%86%23) `359.3K 🔥` `NEW`
1. [明天开始就是10后的天下了](https://s.weibo.com/weibo?q=%23%E6%98%8E%E5%A4%A9%E5%BC%80%E5%A7%8B%E5%B0%B1%E6%98%AF10%E5%90%8E%E7%9A%84%E5%A4%A9%E4%B8%8B%E4%BA%86%23) `357.7K 🔥` `NEW`
1. [客服说你以后上班的地方](https://s.weibo.com/weibo?q=%23%E5%AE%A2%E6%9C%8D%E8%AF%B4%E4%BD%A0%E4%BB%A5%E5%90%8E%E4%B8%8A%E7%8F%AD%E7%9A%84%E5%9C%B0%E6%96%B9%23) `353.4K 🔥` `NEW`
1. [马天宇拉开白小纯捂嘴手](https://s.weibo.com/weibo?q=%23%E9%A9%AC%E5%A4%A9%E5%AE%87%E6%8B%89%E5%BC%80%E7%99%BD%E5%B0%8F%E7%BA%AF%E6%8D%82%E5%98%B4%E6%89%8B%23) `351.1K 🔥` `NEW`
1. [杨紫唱歌怎么这么好听 (Why does Yang Zi sing so beautifully?)](https://s.weibo.com/weibo?q=%23%E6%9D%A8%E7%B4%AB%E5%94%B1%E6%AD%8C%E6%80%8E%E4%B9%88%E8%BF%99%E4%B9%88%E5%A5%BD%E5%90%AC%23) `349.5K 🔥` `NEW`
1. [第一次看到这么势均力敌的脸](https://s.weibo.com/weibo?q=%23%E7%AC%AC%E4%B8%80%E6%AC%A1%E7%9C%8B%E5%88%B0%E8%BF%99%E4%B9%88%E5%8A%BF%E5%9D%87%E5%8A%9B%E6%95%8C%E7%9A%84%E8%84%B8%23) `347.0K 🔥` `NEW`
1. [TOP直播](https://s.weibo.com/weibo?q=%23TOP%E7%9B%B4%E6%92%AD%23) `345.9K 🔥` `NEW`
1. [华晨宇肋骨断了还唱成这样](https://s.weibo.com/weibo?q=%23%E5%8D%8E%E6%99%A8%E5%AE%87%E8%82%8B%E9%AA%A8%E6%96%AD%E4%BA%86%E8%BF%98%E5%94%B1%E6%88%90%E8%BF%99%E6%A0%B7%23) `325.3K 🔥` `NEW`
1. [伴舞跳得这么骚 转头发现是邓超](https://s.weibo.com/weibo?q=%23%E4%BC%B4%E8%88%9E%E8%B7%B3%E5%BE%97%E8%BF%99%E4%B9%88%E9%AA%9A%20%E8%BD%AC%E5%A4%B4%E5%8F%91%E7%8E%B0%E6%98%AF%E9%82%93%E8%B6%85%23) `321.3K 🔥` `NEW`
1. [邓超闫妮孟子义 三个疯子](https://s.weibo.com/weibo?q=%23%E9%82%93%E8%B6%85%E9%97%AB%E5%A6%AE%E5%AD%9F%E5%AD%90%E4%B9%89%20%E4%B8%89%E4%B8%AA%E7%96%AF%E5%AD%90%23) `295.3K 🔥` `NEW`
1. [李宇春跨年零点首唱燃烧](https://s.weibo.com/weibo?q=%23%E6%9D%8E%E5%AE%87%E6%98%A5%E8%B7%A8%E5%B9%B4%E9%9B%B6%E7%82%B9%E9%A6%96%E5%94%B1%E7%87%83%E7%83%A7%23) `277.1K 🔥` `NEW`
1. [白小纯给鞠婧祎报幕](https://s.weibo.com/weibo?q=%23%E7%99%BD%E5%B0%8F%E7%BA%AF%E7%BB%99%E9%9E%A0%E5%A9%A7%E7%A5%8E%E6%8A%A5%E5%B9%95%23) `273.6K 🔥` `NEW`
1. [2027第一条微博](https://s.weibo.com/weibo?q=%232027%E7%AC%AC%E4%B8%80%E6%9D%A1%E5%BE%AE%E5%8D%9A%23) `272.9K 🔥` `NEW`
1. [带着热爱和期许奔赴2027](https://s.weibo.com/weibo?q=%23%E5%B8%A6%E7%9D%80%E7%83%AD%E7%88%B1%E5%92%8C%E6%9C%9F%E8%AE%B8%E5%A5%94%E8%B5%B42027%23) `271.3K 🔥` `NEW`
1. [曾舜晞粤语歌从不失手 (Tsang Shun-hsi never fails to sing Cantonese songs)](https://s.weibo.com/weibo?q=%23%E6%9B%BE%E8%88%9C%E6%99%9E%E7%B2%A4%E8%AF%AD%E6%AD%8C%E4%BB%8E%E4%B8%8D%E5%A4%B1%E6%89%8B%23) `270.3K 🔥` `NEW`
1. [伞兵帮青稚拿手机](https://s.weibo.com/weibo?q=%23%E4%BC%9E%E5%85%B5%E5%B8%AE%E9%9D%92%E7%A8%9A%E6%8B%BF%E6%89%8B%E6%9C%BA%23) `269.4K 🔥` `NEW`
1. [国防部回应南天门计划](https://s.weibo.com/weibo?q=%23%E5%9B%BD%E9%98%B2%E9%83%A8%E5%9B%9E%E5%BA%94%E5%8D%97%E5%A4%A9%E9%97%A8%E8%AE%A1%E5%88%92%23) `267.4K 🔥` `NEW`
1. [关晓彤被说穿太少秒换厚衣服](https://s.weibo.com/weibo?q=%23%E5%85%B3%E6%99%93%E5%BD%A4%E8%A2%AB%E8%AF%B4%E7%A9%BF%E5%A4%AA%E5%B0%91%E7%A7%92%E6%8D%A2%E5%8E%9A%E8%A1%A3%E6%9C%8D%23) `266.2K 🔥` `NEW`
1. [夫妻撕下新电视保护膜铺在餐桌上](https://s.weibo.com/weibo?q=%23%E5%A4%AB%E5%A6%BB%E6%92%95%E4%B8%8B%E6%96%B0%E7%94%B5%E8%A7%86%E4%BF%9D%E6%8A%A4%E8%86%9C%E9%93%BA%E5%9C%A8%E9%A4%90%E6%A1%8C%E4%B8%8A%23) `265.5K 🔥` `NEW`
1. [新年贺词全文](https://s.weibo.com/weibo?q=%23%E6%96%B0%E5%B9%B4%E8%B4%BA%E8%AF%8D%E5%85%A8%E6%96%87%23) `264.0K 🔥` `NEW`
1. [用纸切冰冻牛肉竟然真的可以](https://s.weibo.com/weibo?q=%23%E7%94%A8%E7%BA%B8%E5%88%87%E5%86%B0%E5%86%BB%E7%89%9B%E8%82%89%E7%AB%9F%E7%84%B6%E7%9C%9F%E7%9A%84%E5%8F%AF%E4%BB%A5%23) `261.8K 🔥` `NEW`
1. [特仑苏陪我们迈向更好的2027](https://s.weibo.com/weibo?q=%23%E7%89%B9%E4%BB%91%E8%8B%8F%E9%99%AA%E6%88%91%E4%BB%AC%E8%BF%88%E5%90%91%E6%9B%B4%E5%A5%BD%E7%9A%842027%23) `261.1K 🔥` `NEW`
1. [特朗普禁止中国汽车进入美国市场](https://s.weibo.com/weibo?q=%23%E7%89%B9%E6%9C%97%E6%99%AE%E7%A6%81%E6%AD%A2%E4%B8%AD%E5%9B%BD%E6%B1%BD%E8%BD%A6%E8%BF%9B%E5%85%A5%E7%BE%8E%E5%9B%BD%E5%B8%82%E5%9C%BA%23) `259.6K 🔥` `NEW`

Updated at 2027-01-01 01:31:44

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
