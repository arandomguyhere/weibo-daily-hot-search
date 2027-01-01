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

1. [新年贺词温暖人心凝聚奋进力量 (New Year's greetings warm people's hearts and gather strength for progress)](https://s.weibo.com/weibo?q=%23%E6%96%B0%E5%B9%B4%E8%B4%BA%E8%AF%8D%E6%B8%A9%E6%9A%96%E4%BA%BA%E5%BF%83%E5%87%9D%E8%81%9A%E5%A5%8B%E8%BF%9B%E5%8A%9B%E9%87%8F%23) `936.6K 🔥` `NEW`
1. [80亿砸算力选华为乾崑智驾更安全](https://s.weibo.com/weibo?q=%2380%E4%BA%BF%E7%A0%B8%E7%AE%97%E5%8A%9B%E9%80%89%E5%8D%8E%E4%B8%BA%E4%B9%BE%E5%B4%91%E6%99%BA%E9%A9%BE%E6%9B%B4%E5%AE%89%E5%85%A8%23) `885.4K 🔥` `NEW`
1. [小米汽车2026年交付量](https://s.weibo.com/weibo?q=%23%E5%B0%8F%E7%B1%B3%E6%B1%BD%E8%BD%A62026%E5%B9%B4%E4%BA%A4%E4%BB%98%E9%87%8F%23) `781.2K 🔥` `NEW`
1. [白小纯青稚抱着必出神图的决心](https://s.weibo.com/weibo?q=%23%E7%99%BD%E5%B0%8F%E7%BA%AF%E9%9D%92%E7%A8%9A%E6%8A%B1%E7%9D%80%E5%BF%85%E5%87%BA%E7%A5%9E%E5%9B%BE%E7%9A%84%E5%86%B3%E5%BF%83%23) `762.3K 🔥` `NEW`
1. [阿信回应被质疑跨年舞台假唱](https://s.weibo.com/weibo?q=%23%E9%98%BF%E4%BF%A1%E5%9B%9E%E5%BA%94%E8%A2%AB%E8%B4%A8%E7%96%91%E8%B7%A8%E5%B9%B4%E8%88%9E%E5%8F%B0%E5%81%87%E5%94%B1%23) `644.8K 🔥` `NEW`
1. [BLG](https://s.weibo.com/weibo?q=%23BLG%23) `633.5K 🔥` `NEW`
1. [九江舰官宣舷号111](https://s.weibo.com/weibo?q=%23%E4%B9%9D%E6%B1%9F%E8%88%B0%E5%AE%98%E5%AE%A3%E8%88%B7%E5%8F%B7111%23) `621.7K 🔥` `NEW`
1. [中华儿女血脉相连](https://s.weibo.com/weibo?q=%23%E4%B8%AD%E5%8D%8E%E5%84%BF%E5%A5%B3%E8%A1%80%E8%84%89%E7%9B%B8%E8%BF%9E%23) `600.5K 🔥` `NEW`
1. [孙怡工作室硬刚汤晶媚工作室](https://s.weibo.com/weibo?q=%23%E5%AD%99%E6%80%A1%E5%B7%A5%E4%BD%9C%E5%AE%A4%E7%A1%AC%E5%88%9A%E6%B1%A4%E6%99%B6%E5%AA%9A%E5%B7%A5%E4%BD%9C%E5%AE%A4%23) `596.9K 🔥` `NEW`
1. [ally黄思洋分手](https://s.weibo.com/weibo?q=%23ally%E9%BB%84%E6%80%9D%E6%B4%8B%E5%88%86%E6%89%8B%23) `568.1K 🔥` `NEW`
1. [汤晶媚工作室明涵孙怡 (Tang Jingmei Studio Minghan Sun Yi)](https://s.weibo.com/weibo?q=%23%E6%B1%A4%E6%99%B6%E5%AA%9A%E5%B7%A5%E4%BD%9C%E5%AE%A4%E6%98%8E%E6%B6%B5%E5%AD%99%E6%80%A1%23) `565.6K 🔥` `NEW`
1. [张雨霏晒男友背影照](https://s.weibo.com/weibo?q=%23%E5%BC%A0%E9%9B%A8%E9%9C%8F%E6%99%92%E7%94%B7%E5%8F%8B%E8%83%8C%E5%BD%B1%E7%85%A7%23) `564.5K 🔥` `NEW`
1. [美联储明年1月加息概率大增](https://s.weibo.com/weibo?q=%23%E7%BE%8E%E8%81%94%E5%82%A8%E6%98%8E%E5%B9%B41%E6%9C%88%E5%8A%A0%E6%81%AF%E6%A6%82%E7%8E%87%E5%A4%A7%E5%A2%9E%23) `513.5K 🔥` `NEW`
1. [腾讯混元合作论文因数据污染撤稿](https://s.weibo.com/weibo?q=%23%E8%85%BE%E8%AE%AF%E6%B7%B7%E5%85%83%E5%90%88%E4%BD%9C%E8%AE%BA%E6%96%87%E5%9B%A0%E6%95%B0%E6%8D%AE%E6%B1%A1%E6%9F%93%E6%92%A4%E7%A8%BF%23) `513.2K 🔥` `NEW`
1. [马天宇公主抱青稚](https://s.weibo.com/weibo?q=%23%E9%A9%AC%E5%A4%A9%E5%AE%87%E5%85%AC%E4%B8%BB%E6%8A%B1%E9%9D%92%E7%A8%9A%23) `513.2K 🔥` `NEW`
1. [普京发表2027年新年致辞](https://s.weibo.com/weibo?q=%23%E6%99%AE%E4%BA%AC%E5%8F%91%E8%A1%A82027%E5%B9%B4%E6%96%B0%E5%B9%B4%E8%87%B4%E8%BE%9E%23) `501.2K 🔥` `NEW`
1. [张凌赫祝你新年大吉](https://s.weibo.com/weibo?q=%23%E5%BC%A0%E5%87%8C%E8%B5%AB%E7%A5%9D%E4%BD%A0%E6%96%B0%E5%B9%B4%E5%A4%A7%E5%90%89%23) `497.9K 🔥` `NEW`
1. [土豆碎了](https://s.weibo.com/weibo?q=%23%E5%9C%9F%E8%B1%86%E7%A2%8E%E4%BA%86%23) `496.1K 🔥` `NEW`
1. [董思成青稚合照了](https://s.weibo.com/weibo?q=%23%E8%91%A3%E6%80%9D%E6%88%90%E9%9D%92%E7%A8%9A%E5%90%88%E7%85%A7%E4%BA%86%23) `393.1K 🔥` `NEW`
1. [张凌赫候场时临时决定摘掉一只手套](https://s.weibo.com/weibo?q=%23%E5%BC%A0%E5%87%8C%E8%B5%AB%E5%80%99%E5%9C%BA%E6%97%B6%E4%B8%B4%E6%97%B6%E5%86%B3%E5%AE%9A%E6%91%98%E6%8E%89%E4%B8%80%E5%8F%AA%E6%89%8B%E5%A5%97%23) `357.6K 🔥` `NEW`
1. [126岁奶奶坚持每天晚上八点睡觉 (126-year-old grandma insists on going to bed at 8pm every night)](https://s.weibo.com/weibo?q=%23126%E5%B2%81%E5%A5%B6%E5%A5%B6%E5%9D%9A%E6%8C%81%E6%AF%8F%E5%A4%A9%E6%99%9A%E4%B8%8A%E5%85%AB%E7%82%B9%E7%9D%A1%E8%A7%89%23) `284.0K 🔥` `NEW`
1. [张雨霏回应理想男友](https://s.weibo.com/weibo?q=%23%E5%BC%A0%E9%9B%A8%E9%9C%8F%E5%9B%9E%E5%BA%94%E7%90%86%E6%83%B3%E7%94%B7%E5%8F%8B%23) `283.3K 🔥` `NEW`
1. [许飞在恶作剧都不忘给她萌姐提裙子](https://s.weibo.com/weibo?q=%23%E8%AE%B8%E9%A3%9E%E5%9C%A8%E6%81%B6%E4%BD%9C%E5%89%A7%E9%83%BD%E4%B8%8D%E5%BF%98%E7%BB%99%E5%A5%B9%E8%90%8C%E5%A7%90%E6%8F%90%E8%A3%99%E5%AD%90%23) `263.7K 🔥` `NEW`
1. [斋藤飞鸟结婚](https://s.weibo.com/weibo?q=%23%E6%96%8B%E8%97%A4%E9%A3%9E%E9%B8%9F%E7%BB%93%E5%A9%9A%23) `259.4K 🔥` `NEW`
1. [法院裁定恒大地产集团破产](https://s.weibo.com/weibo?q=%23%E6%B3%95%E9%99%A2%E8%A3%81%E5%AE%9A%E6%81%92%E5%A4%A7%E5%9C%B0%E4%BA%A7%E9%9B%86%E5%9B%A2%E7%A0%B4%E4%BA%A7%23) `255.8K 🔥` `NEW`
1. [迪丽热巴一月都在剧组拍戏](https://s.weibo.com/weibo?q=%23%E8%BF%AA%E4%B8%BD%E7%83%AD%E5%B7%B4%E4%B8%80%E6%9C%88%E9%83%BD%E5%9C%A8%E5%89%A7%E7%BB%84%E6%8B%8D%E6%88%8F%23) `237.4K 🔥` `NEW`
1. [香港烟花](https://s.weibo.com/weibo?q=%23%E9%A6%99%E6%B8%AF%E7%83%9F%E8%8A%B1%23) `237.3K 🔥` `NEW`
1. [跨年吃12颗葡萄差点噎死](https://s.weibo.com/weibo?q=%23%E8%B7%A8%E5%B9%B4%E5%90%8312%E9%A2%97%E8%91%A1%E8%90%84%E5%B7%AE%E7%82%B9%E5%99%8E%E6%AD%BB%23) `229.3K 🔥` `NEW`
1. [周子瑜手写信宣布离开JYP](https://s.weibo.com/weibo?q=%23%E5%91%A8%E5%AD%90%E7%91%9C%E6%89%8B%E5%86%99%E4%BF%A1%E5%AE%A3%E5%B8%83%E7%A6%BB%E5%BC%80JYP%23) `203.3K 🔥` `NEW`
1. [游本昌账号跨年夜送祝福](https://s.weibo.com/weibo?q=%23%E6%B8%B8%E6%9C%AC%E6%98%8C%E8%B4%A6%E5%8F%B7%E8%B7%A8%E5%B9%B4%E5%A4%9C%E9%80%81%E7%A5%9D%E7%A6%8F%23) `202.8K 🔥` `NEW`
1. [湖南卫视倒数 (Hunan Satellite TV Countdown)](https://s.weibo.com/weibo?q=%23%E6%B9%96%E5%8D%97%E5%8D%AB%E8%A7%86%E5%80%92%E6%95%B0%23) `195.0K 🔥` `NEW`
1. [比亚迪电子执行董事江向荣被刑拘](https://s.weibo.com/weibo?q=%23%E6%AF%94%E4%BA%9A%E8%BF%AA%E7%94%B5%E5%AD%90%E6%89%A7%E8%A1%8C%E8%91%A3%E4%BA%8B%E6%B1%9F%E5%90%91%E8%8D%A3%E8%A2%AB%E5%88%91%E6%8B%98%23) `194.4K 🔥` `NEW`
1. [易烊千玺的头发被风吹成啥了](https://s.weibo.com/weibo?q=%23%E6%98%93%E7%83%8A%E5%8D%83%E7%8E%BA%E7%9A%84%E5%A4%B4%E5%8F%91%E8%A2%AB%E9%A3%8E%E5%90%B9%E6%88%90%E5%95%A5%E4%BA%86%23) `191.8K 🔥` `NEW`
1. [纯稚](https://s.weibo.com/weibo?q=%23%E7%BA%AF%E7%A8%9A%23) `190.5K 🔥` `NEW`
1. [特斯拉第三代人形机器人亮相](https://s.weibo.com/weibo?q=%23%E7%89%B9%E6%96%AF%E6%8B%89%E7%AC%AC%E4%B8%89%E4%BB%A3%E4%BA%BA%E5%BD%A2%E6%9C%BA%E5%99%A8%E4%BA%BA%E4%BA%AE%E7%9B%B8%23) `187.5K 🔥` `NEW`
1. [雷军回应小米汽车2026年销量超43万](https://s.weibo.com/weibo?q=%23%E9%9B%B7%E5%86%9B%E5%9B%9E%E5%BA%94%E5%B0%8F%E7%B1%B3%E6%B1%BD%E8%BD%A62026%E5%B9%B4%E9%94%80%E9%87%8F%E8%B6%8543%E4%B8%87%23) `186.2K 🔥` `NEW`
1. [把刘旸和牛羊放在一起的人站出来](https://s.weibo.com/weibo?q=%23%E6%8A%8A%E5%88%98%E6%97%B8%E5%92%8C%E7%89%9B%E7%BE%8A%E6%94%BE%E5%9C%A8%E4%B8%80%E8%B5%B7%E7%9A%84%E4%BA%BA%E7%AB%99%E5%87%BA%E6%9D%A5%23) `186.1K 🔥` `NEW`
1. [为什么直播带货很难再出顶流了](https://s.weibo.com/weibo?q=%23%E4%B8%BA%E4%BB%80%E4%B9%88%E7%9B%B4%E6%92%AD%E5%B8%A6%E8%B4%A7%E5%BE%88%E9%9A%BE%E5%86%8D%E5%87%BA%E9%A1%B6%E6%B5%81%E4%BA%86%23) `184.2K 🔥` `NEW`
1. [2027新年贺词 (2027 New Year's greetings)](https://s.weibo.com/weibo?q=%232027%E6%96%B0%E5%B9%B4%E8%B4%BA%E8%AF%8D%23) `1.0M 🔥` `+110%`
1. [跨年演唱会各卫视收视率 (Ratings of various satellite TV stations for the New Year’s Eve concert)](https://s.weibo.com/weibo?q=%23%E8%B7%A8%E5%B9%B4%E6%BC%94%E5%94%B1%E4%BC%9A%E5%90%84%E5%8D%AB%E8%A7%86%E6%94%B6%E8%A7%86%E7%8E%87%23) `974.7K 🔥` `+124%`
1. [车厘子自由了但不好吃了](https://s.weibo.com/weibo?q=%23%E8%BD%A6%E5%8E%98%E5%AD%90%E8%87%AA%E7%94%B1%E4%BA%86%E4%BD%86%E4%B8%8D%E5%A5%BD%E5%90%83%E4%BA%86%23) `861.2K 🔥` `+743%`
1. [新年快乐](https://s.weibo.com/weibo?q=%23%E6%96%B0%E5%B9%B4%E5%BF%AB%E4%B9%90%23) `584.1K 🔥` `+474%`
1. [湖南卫视杀疯了 (Hunan Satellite TV went crazy)](https://s.weibo.com/weibo?q=%23%E6%B9%96%E5%8D%97%E5%8D%AB%E8%A7%86%E6%9D%80%E7%96%AF%E4%BA%86%23) `569.2K 🔥` `+166%`
1. [邓超回应舞台疯了](https://s.weibo.com/weibo?q=%23%E9%82%93%E8%B6%85%E5%9B%9E%E5%BA%94%E8%88%9E%E5%8F%B0%E7%96%AF%E4%BA%86%23) `564.5K 🔥` `+159%`
1. [带着热爱和期许奔赴2027](https://s.weibo.com/weibo?q=%23%E5%B8%A6%E7%9D%80%E7%83%AD%E7%88%B1%E5%92%8C%E6%9C%9F%E8%AE%B8%E5%A5%94%E8%B5%B42027%23) `459.4K 🔥` `+488%`
1. [阿信 假唱](https://s.weibo.com/weibo?q=%23%E9%98%BF%E4%BF%A1%20%E5%81%87%E5%94%B1%23) `366.3K 🔥` `+89%`
1. [王楚然穿这么美也跟陶喆怪叫吗 (Does Wang Churan scream like Tao Zhe when he wears such beautiful clothes?)](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E6%A5%9A%E7%84%B6%E7%A9%BF%E8%BF%99%E4%B9%88%E7%BE%8E%E4%B9%9F%E8%B7%9F%E9%99%B6%E5%96%86%E6%80%AA%E5%8F%AB%E5%90%97%23) `325.6K 🔥` `+75%`
1. [新年贺词全文](https://s.weibo.com/weibo?q=%23%E6%96%B0%E5%B9%B4%E8%B4%BA%E8%AF%8D%E5%85%A8%E6%96%87%23) `192.9K 🔥` `+150%`
1. [第一次看到这么势均力敌的脸](https://s.weibo.com/weibo?q=%23%E7%AC%AC%E4%B8%80%E6%AC%A1%E7%9C%8B%E5%88%B0%E8%BF%99%E4%B9%88%E5%8A%BF%E5%9D%87%E5%8A%9B%E6%95%8C%E7%9A%84%E8%84%B8%23) `189.3K 🔥` `+141%`

Updated at 2027-01-01 11:20:41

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
