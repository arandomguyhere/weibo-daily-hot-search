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

1. [跨年演唱会各卫视收视率 (Ratings of various satellite TV stations for the New Year’s Eve concert)](https://s.weibo.com/weibo?q=%23%E8%B7%A8%E5%B9%B4%E6%BC%94%E5%94%B1%E4%BC%9A%E5%90%84%E5%8D%AB%E8%A7%86%E6%94%B6%E8%A7%86%E7%8E%87%23) `434.3K 🔥` `NEW`
1. [新年贺词的暖心话](https://s.weibo.com/weibo?q=%23%E6%96%B0%E5%B9%B4%E8%B4%BA%E8%AF%8D%E7%9A%84%E6%9A%96%E5%BF%83%E8%AF%9D%23) `292.9K 🔥` `NEW`
1. [上美团外卖喝新年的第一杯奶茶](https://s.weibo.com/weibo?q=%23%E4%B8%8A%E7%BE%8E%E5%9B%A2%E5%A4%96%E5%8D%96%E5%96%9D%E6%96%B0%E5%B9%B4%E7%9A%84%E7%AC%AC%E4%B8%80%E6%9D%AF%E5%A5%B6%E8%8C%B6%23) `282.3K 🔥` `NEW`
1. [邓超回应舞台疯了](https://s.weibo.com/weibo?q=%23%E9%82%93%E8%B6%85%E5%9B%9E%E5%BA%94%E8%88%9E%E5%8F%B0%E7%96%AF%E4%BA%86%23) `217.8K 🔥` `NEW`
1. [幸福是点亮千家万户的那盏灯](https://s.weibo.com/weibo?q=%23%E5%B9%B8%E7%A6%8F%E6%98%AF%E7%82%B9%E4%BA%AE%E5%8D%83%E5%AE%B6%E4%B8%87%E6%88%B7%E7%9A%84%E9%82%A3%E7%9B%8F%E7%81%AF%23) `193.6K 🔥` `NEW`
1. [车厘子自由了但不好吃了](https://s.weibo.com/weibo?q=%23%E8%BD%A6%E5%8E%98%E5%AD%90%E8%87%AA%E7%94%B1%E4%BA%86%E4%BD%86%E4%B8%8D%E5%A5%BD%E5%90%83%E4%BA%86%23) `102.2K 🔥` `NEW`
1. [刘浩存一开口我惊呆了](https://s.weibo.com/weibo?q=%23%E5%88%98%E6%B5%A9%E5%AD%98%E4%B8%80%E5%BC%80%E5%8F%A3%E6%88%91%E6%83%8A%E5%91%86%E4%BA%86%23) `99.8K 🔥` `NEW`
1. [丞磊徐若晗跨年舞台收视第一](https://s.weibo.com/weibo?q=%23%E4%B8%9E%E7%A3%8A%E5%BE%90%E8%8B%A5%E6%99%97%E8%B7%A8%E5%B9%B4%E8%88%9E%E5%8F%B0%E6%94%B6%E8%A7%86%E7%AC%AC%E4%B8%80%23) `78.3K 🔥` `NEW`
1. [感觉章若楠的手要被捏断了](https://s.weibo.com/weibo?q=%23%E6%84%9F%E8%A7%89%E7%AB%A0%E8%8B%A5%E6%A5%A0%E7%9A%84%E6%89%8B%E8%A6%81%E8%A2%AB%E6%8D%8F%E6%96%AD%E4%BA%86%23) `78.2K 🔥` `NEW`
1. [历任美国总统都支持一个中国](https://s.weibo.com/weibo?q=%23%E5%8E%86%E4%BB%BB%E7%BE%8E%E5%9B%BD%E6%80%BB%E7%BB%9F%E9%83%BD%E6%94%AF%E6%8C%81%E4%B8%80%E4%B8%AA%E4%B8%AD%E5%9B%BD%23) `77.5K 🔥` `NEW`
1. [李宇春 一边攀岩一边唱歌 (Li Yuchun singing while rock climbing)](https://s.weibo.com/weibo?q=%23%E6%9D%8E%E5%AE%87%E6%98%A5%20%E4%B8%80%E8%BE%B9%E6%94%80%E5%B2%A9%E4%B8%80%E8%BE%B9%E5%94%B1%E6%AD%8C%23) `77.4K 🔥` `NEW`
1. [樊振东的2026](https://s.weibo.com/weibo?q=%23%E6%A8%8A%E6%8C%AF%E4%B8%9C%E7%9A%842026%23) `77.3K 🔥` `NEW`
1. [微博年度报告](https://s.weibo.com/weibo?q=%23%E5%BE%AE%E5%8D%9A%E5%B9%B4%E5%BA%A6%E6%8A%A5%E5%91%8A%23) `77.1K 🔥` `NEW`
1. [2027新年贺词 (2027 New Year's greetings)](https://s.weibo.com/weibo?q=%232027%E6%96%B0%E5%B9%B4%E8%B4%BA%E8%AF%8D%23) `496.4K 🔥`
1. [2027壁纸](https://s.weibo.com/weibo?q=%232027%E5%A3%81%E7%BA%B8%23) `266.5K 🔥` `-43%`
1. [新年红包](https://s.weibo.com/weibo?q=%23%E6%96%B0%E5%B9%B4%E7%BA%A2%E5%8C%85%23) `220.3K 🔥` `-52%`
1. [湖南卫视杀疯了](https://s.weibo.com/weibo?q=%23%E6%B9%96%E5%8D%97%E5%8D%AB%E8%A7%86%E6%9D%80%E7%96%AF%E4%BA%86%23) `214.1K 🔥` `-53%`
1. [马天宇晒后会友期合照](https://s.weibo.com/weibo?q=%23%E9%A9%AC%E5%A4%A9%E5%AE%87%E6%99%92%E5%90%8E%E4%BC%9A%E5%8F%8B%E6%9C%9F%E5%90%88%E7%85%A7%23) `197.3K 🔥` `-57%`
1. [国防部回应南天门计划](https://s.weibo.com/weibo?q=%23%E5%9B%BD%E9%98%B2%E9%83%A8%E5%9B%9E%E5%BA%94%E5%8D%97%E5%A4%A9%E9%97%A8%E8%AE%A1%E5%88%92%23) `194.8K 🔥` `-27%`
1. [阿信 假唱](https://s.weibo.com/weibo?q=%23%E9%98%BF%E4%BF%A1%20%E5%81%87%E5%94%B1%23) `193.6K 🔥` `-57%`
1. [张凌赫摘面纱已经成神了](https://s.weibo.com/weibo?q=%23%E5%BC%A0%E5%87%8C%E8%B5%AB%E6%91%98%E9%9D%A2%E7%BA%B1%E5%B7%B2%E7%BB%8F%E6%88%90%E7%A5%9E%E4%BA%86%23) `191.2K 🔥` `-57%`
1. [王楚然穿这么美也跟陶喆怪叫吗 (Does Wang Churan scream like Tao Zhe when he wears such beautiful clothes?)](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E6%A5%9A%E7%84%B6%E7%A9%BF%E8%BF%99%E4%B9%88%E7%BE%8E%E4%B9%9F%E8%B7%9F%E9%99%B6%E5%96%86%E6%80%AA%E5%8F%AB%E5%90%97%23) `186.2K 🔥` `-59%`
1. [贝儿 难听](https://s.weibo.com/weibo?q=%23%E8%B4%9D%E5%84%BF%20%E9%9A%BE%E5%90%AC%23) `110.1K 🔥` `-75%`
1. [许飞厉娜同台 气氛微妙](https://s.weibo.com/weibo?q=%23%E8%AE%B8%E9%A3%9E%E5%8E%89%E5%A8%9C%E5%90%8C%E5%8F%B0%20%E6%B0%94%E6%B0%9B%E5%BE%AE%E5%A6%99%23) `104.2K 🔥` `-76%`
1. [跨年 吃葡萄](https://s.weibo.com/weibo?q=%23%E8%B7%A8%E5%B9%B4%20%E5%90%83%E8%91%A1%E8%90%84%23) `103.3K 🔥` `-77%`
1. [新年快乐](https://s.weibo.com/weibo?q=%23%E6%96%B0%E5%B9%B4%E5%BF%AB%E4%B9%90%23) `101.8K 🔥` `-78%`
1. [祝祖国时和岁稔物阜民丰 (I wish the motherland a prosperous and prosperous year, prosperity and prosperity for the people.)](https://s.weibo.com/weibo?q=%23%E7%A5%9D%E7%A5%96%E5%9B%BD%E6%97%B6%E5%92%8C%E5%B2%81%E7%A8%94%E7%89%A9%E9%98%9C%E6%B0%91%E4%B8%B0%23) `100.6K 🔥` `-78%`
1. [张凌赫耍帅忘了流程](https://s.weibo.com/weibo?q=%23%E5%BC%A0%E5%87%8C%E8%B5%AB%E8%80%8D%E5%B8%85%E5%BF%98%E4%BA%86%E6%B5%81%E7%A8%8B%23) `98.8K 🔥` `-79%`
1. [明天开始就是10后的天下了](https://s.weibo.com/weibo?q=%23%E6%98%8E%E5%A4%A9%E5%BC%80%E5%A7%8B%E5%B0%B1%E6%98%AF10%E5%90%8E%E7%9A%84%E5%A4%A9%E4%B8%8B%E4%BA%86%23) `89.2K 🔥` `-75%`
1. [伴舞跳得这么骚 转头发现是邓超](https://s.weibo.com/weibo?q=%23%E4%BC%B4%E8%88%9E%E8%B7%B3%E5%BE%97%E8%BF%99%E4%B9%88%E9%AA%9A%20%E8%BD%AC%E5%A4%B4%E5%8F%91%E7%8E%B0%E6%98%AF%E9%82%93%E8%B6%85%23) `88.2K 🔥` `-73%`
1. [鞠婧祎公主切 少女暴君](https://s.weibo.com/weibo?q=%23%E9%9E%A0%E5%A9%A7%E7%A5%8E%E5%85%AC%E4%B8%BB%E5%88%87%20%E5%B0%91%E5%A5%B3%E6%9A%B4%E5%90%9B%23) `78.8K 🔥` `-82%`
1. [夫妻撕下新电视保护膜铺在餐桌上](https://s.weibo.com/weibo?q=%23%E5%A4%AB%E5%A6%BB%E6%92%95%E4%B8%8B%E6%96%B0%E7%94%B5%E8%A7%86%E4%BF%9D%E6%8A%A4%E8%86%9C%E9%93%BA%E5%9C%A8%E9%A4%90%E6%A1%8C%E4%B8%8A%23) `78.8K 🔥` `-70%`
1. [跨年 (New Year's Eve)](https://s.weibo.com/weibo?q=%23%E8%B7%A8%E5%B9%B4%23) `78.7K 🔥` `-78%`
1. [客服说你以后上班的地方](https://s.weibo.com/weibo?q=%23%E5%AE%A2%E6%9C%8D%E8%AF%B4%E4%BD%A0%E4%BB%A5%E5%90%8E%E4%B8%8A%E7%8F%AD%E7%9A%84%E5%9C%B0%E6%96%B9%23) `78.6K 🔥` `-78%`
1. [用纸切冰冻牛肉竟然真的可以](https://s.weibo.com/weibo?q=%23%E7%94%A8%E7%BA%B8%E5%88%87%E5%86%B0%E5%86%BB%E7%89%9B%E8%82%89%E7%AB%9F%E7%84%B6%E7%9C%9F%E7%9A%84%E5%8F%AF%E4%BB%A5%23) `78.5K 🔥` `-70%`
1. [第一次看到这么势均力敌的脸](https://s.weibo.com/weibo?q=%23%E7%AC%AC%E4%B8%80%E6%AC%A1%E7%9C%8B%E5%88%B0%E8%BF%99%E4%B9%88%E5%8A%BF%E5%9D%87%E5%8A%9B%E6%95%8C%E7%9A%84%E8%84%B8%23) `78.5K 🔥` `-77%`
1. [2027第一条微博](https://s.weibo.com/weibo?q=%232027%E7%AC%AC%E4%B8%80%E6%9D%A1%E5%BE%AE%E5%8D%9A%23) `78.4K 🔥` `-71%`
1. [带着热爱和期许奔赴2027](https://s.weibo.com/weibo?q=%23%E5%B8%A6%E7%9D%80%E7%83%AD%E7%88%B1%E5%92%8C%E6%9C%9F%E8%AE%B8%E5%A5%94%E8%B5%B42027%23) `78.1K 🔥` `-71%`
1. [杨紫唱歌怎么这么好听 (Why does Yang Zi sing so beautifully?)](https://s.weibo.com/weibo?q=%23%E6%9D%A8%E7%B4%AB%E5%94%B1%E6%AD%8C%E6%80%8E%E4%B9%88%E8%BF%99%E4%B9%88%E5%A5%BD%E5%90%AC%23) `78.0K 🔥` `-78%`
1. [名侦探柯南](https://s.weibo.com/weibo?q=%23%E5%90%8D%E4%BE%A6%E6%8E%A2%E6%9F%AF%E5%8D%97%23) `78.0K 🔥` `-82%`
1. [华晨宇肋骨断了还唱成这样](https://s.weibo.com/weibo?q=%23%E5%8D%8E%E6%99%A8%E5%AE%87%E8%82%8B%E9%AA%A8%E6%96%AD%E4%BA%86%E8%BF%98%E5%94%B1%E6%88%90%E8%BF%99%E6%A0%B7%23) `77.9K 🔥` `-76%`
1. [张杰吉尼斯世界纪录](https://s.weibo.com/weibo?q=%23%E5%BC%A0%E6%9D%B0%E5%90%89%E5%B0%BC%E6%96%AF%E4%B8%96%E7%95%8C%E7%BA%AA%E5%BD%95%23) `77.8K 🔥` `-79%`
1. [TOP直播](https://s.weibo.com/weibo?q=%23TOP%E7%9B%B4%E6%92%AD%23) `77.7K 🔥` `-78%`
1. [湖南卫视30年母带 (Hunan Satellite TV 30 years of master tapes)](https://s.weibo.com/weibo?q=%23%E6%B9%96%E5%8D%97%E5%8D%AB%E8%A7%8630%E5%B9%B4%E6%AF%8D%E5%B8%A6%23) `77.6K 🔥` `-83%`
1. [薛之谦把万兽之王搬上跨年舞台](https://s.weibo.com/weibo?q=%23%E8%96%9B%E4%B9%8B%E8%B0%A6%E6%8A%8A%E4%B8%87%E5%85%BD%E4%B9%8B%E7%8E%8B%E6%90%AC%E4%B8%8A%E8%B7%A8%E5%B9%B4%E8%88%9E%E5%8F%B0%23) `77.6K 🔥` `-82%`
1. [新年贺词全文](https://s.weibo.com/weibo?q=%23%E6%96%B0%E5%B9%B4%E8%B4%BA%E8%AF%8D%E5%85%A8%E6%96%87%23) `77.2K 🔥` `-71%`
1. [白小纯给鞠婧祎报幕](https://s.weibo.com/weibo?q=%23%E7%99%BD%E5%B0%8F%E7%BA%AF%E7%BB%99%E9%9E%A0%E5%A9%A7%E7%A5%8E%E6%8A%A5%E5%B9%95%23) `77.1K 🔥` `-72%`
1. [2027新年贺词金句](https://s.weibo.com/weibo?q=%232027%E6%96%B0%E5%B9%B4%E8%B4%BA%E8%AF%8D%E9%87%91%E5%8F%A5%23) `77.0K 🔥` `-84%`
1. [跨年文案](https://s.weibo.com/weibo?q=%23%E8%B7%A8%E5%B9%B4%E6%96%87%E6%A1%88%23) `76.9K 🔥` `-83%`

Updated at 2027-01-01 06:49:29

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
