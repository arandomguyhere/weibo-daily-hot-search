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

1. [妈妈回应27岁脑瘫女孩结婚怀孕](https://s.weibo.com/weibo?q=%23%E5%A6%88%E5%A6%88%E5%9B%9E%E5%BA%9427%E5%B2%81%E8%84%91%E7%98%AB%E5%A5%B3%E5%AD%A9%E7%BB%93%E5%A9%9A%E6%80%80%E5%AD%95%23) `905.1K 🔥` `NEW`
1. [特朗普直接表态台湾属于中国](https://s.weibo.com/weibo?q=%23%E7%89%B9%E6%9C%97%E6%99%AE%E7%9B%B4%E6%8E%A5%E8%A1%A8%E6%80%81%E5%8F%B0%E6%B9%BE%E5%B1%9E%E4%BA%8E%E4%B8%AD%E5%9B%BD%23) `399.8K 🔥` `NEW`
1. [在微博云逛CP33](https://s.weibo.com/weibo?q=%23%E5%9C%A8%E5%BE%AE%E5%8D%9A%E4%BA%91%E9%80%9BCP33%23) `397.0K 🔥` `NEW`
1. [男友和异性抖音养火花该分吗](https://s.weibo.com/weibo?q=%23%E7%94%B7%E5%8F%8B%E5%92%8C%E5%BC%82%E6%80%A7%E6%8A%96%E9%9F%B3%E5%85%BB%E7%81%AB%E8%8A%B1%E8%AF%A5%E5%88%86%E5%90%97%23) `388.7K 🔥` `NEW`
1. [沙丘3](https://s.weibo.com/weibo?q=%23%E6%B2%99%E4%B8%983%23) `369.9K 🔥` `NEW`
1. [纯稚](https://s.weibo.com/weibo?q=%23%E7%BA%AF%E7%A8%9A%23) `360.7K 🔥` `NEW`
1. [白小纯输了粉丝群发言](https://s.weibo.com/weibo?q=%23%E7%99%BD%E5%B0%8F%E7%BA%AF%E8%BE%93%E4%BA%86%E7%B2%89%E4%B8%9D%E7%BE%A4%E5%8F%91%E8%A8%80%23) `359.0K 🔥` `NEW`
1. [曼城门将超级巨大离谱失误](https://s.weibo.com/weibo?q=%23%E6%9B%BC%E5%9F%8E%E9%97%A8%E5%B0%86%E8%B6%85%E7%BA%A7%E5%B7%A8%E5%A4%A7%E7%A6%BB%E8%B0%B1%E5%A4%B1%E8%AF%AF%23) `294.2K 🔥` `NEW`
1. [澳门庆回归升旗仪式首次使用中式步操](https://s.weibo.com/weibo?q=%23%E6%BE%B3%E9%97%A8%E5%BA%86%E5%9B%9E%E5%BD%92%E5%8D%87%E6%97%97%E4%BB%AA%E5%BC%8F%E9%A6%96%E6%AC%A1%E4%BD%BF%E7%94%A8%E4%B8%AD%E5%BC%8F%E6%AD%A5%E6%93%8D%23) `278.0K 🔥` `NEW`
1. [微信马赛克无法被AI还原](https://s.weibo.com/weibo?q=%23%E5%BE%AE%E4%BF%A1%E9%A9%AC%E8%B5%9B%E5%85%8B%E6%97%A0%E6%B3%95%E8%A2%ABAI%E8%BF%98%E5%8E%9F%23) `273.8K 🔥` `NEW`
1. [能打败沪币的只有港币](https://s.weibo.com/weibo?q=%23%E8%83%BD%E6%89%93%E8%B4%A5%E6%B2%AA%E5%B8%81%E7%9A%84%E5%8F%AA%E6%9C%89%E6%B8%AF%E5%B8%81%23) `268.6K 🔥` `NEW`
1. [PEL选手领域直播念ID被指低俗](https://s.weibo.com/weibo?q=%23PEL%E9%80%89%E6%89%8B%E9%A2%86%E5%9F%9F%E7%9B%B4%E6%92%AD%E5%BF%B5ID%E8%A2%AB%E6%8C%87%E4%BD%8E%E4%BF%97%23) `239.6K 🔥` `NEW`
1. [22岁的张杰vs44岁的张杰](https://s.weibo.com/weibo?q=%2322%E5%B2%81%E7%9A%84%E5%BC%A0%E6%9D%B0vs44%E5%B2%81%E7%9A%84%E5%BC%A0%E6%9D%B0%23) `238.1K 🔥` `NEW`
1. [AG领域直播](https://s.weibo.com/weibo?q=%23AG%E9%A2%86%E5%9F%9F%E7%9B%B4%E6%92%AD%23) `231.9K 🔥` `NEW`
1. [有乡镇理发店被英国公司索赔50万](https://s.weibo.com/weibo?q=%23%E6%9C%89%E4%B9%A1%E9%95%87%E7%90%86%E5%8F%91%E5%BA%97%E8%A2%AB%E8%8B%B1%E5%9B%BD%E5%85%AC%E5%8F%B8%E7%B4%A2%E8%B5%9450%E4%B8%87%23) `231.0K 🔥` `NEW`
1. [刘德华14岁女儿正面照](https://s.weibo.com/weibo?q=%23%E5%88%98%E5%BE%B7%E5%8D%8E14%E5%B2%81%E5%A5%B3%E5%84%BF%E6%AD%A3%E9%9D%A2%E7%85%A7%23) `222.1K 🔥` `NEW`
1. [新聊斋朱尔旦换心后嫌弃妻子](https://s.weibo.com/weibo?q=%23%E6%96%B0%E8%81%8A%E6%96%8B%E6%9C%B1%E5%B0%94%E6%97%A6%E6%8D%A2%E5%BF%83%E5%90%8E%E5%AB%8C%E5%BC%83%E5%A6%BB%E5%AD%90%23) `221.8K 🔥` `NEW`
1. [青稚选择吒宝](https://s.weibo.com/weibo?q=%23%E9%9D%92%E7%A8%9A%E9%80%89%E6%8B%A9%E5%90%92%E5%AE%9D%23) `221.6K 🔥` `NEW`
1. [张杰这不是在勾引是在什么](https://s.weibo.com/weibo?q=%23%E5%BC%A0%E6%9D%B0%E8%BF%99%E4%B8%8D%E6%98%AF%E5%9C%A8%E5%8B%BE%E5%BC%95%E6%98%AF%E5%9C%A8%E4%BB%80%E4%B9%88%23) `171.0K 🔥` `NEW`
1. [负债300万武汉单亲妈妈摆摊卖卤味](https://s.weibo.com/weibo?q=%23%E8%B4%9F%E5%80%BA300%E4%B8%87%E6%AD%A6%E6%B1%89%E5%8D%95%E4%BA%B2%E5%A6%88%E5%A6%88%E6%91%86%E6%91%8A%E5%8D%96%E5%8D%A4%E5%91%B3%23) `133.4K 🔥` `NEW`
1. [王鹤棣28岁生日下沉市场口碑](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E9%B9%A4%E6%A3%A328%E5%B2%81%E7%94%9F%E6%97%A5%E4%B8%8B%E6%B2%89%E5%B8%82%E5%9C%BA%E5%8F%A3%E7%A2%91%23) `122.5K 🔥` `NEW`
1. [迪丽热巴剧组解救陷沙游客](https://s.weibo.com/weibo?q=%23%E8%BF%AA%E4%B8%BD%E7%83%AD%E5%B7%B4%E5%89%A7%E7%BB%84%E8%A7%A3%E6%95%91%E9%99%B7%E6%B2%99%E6%B8%B8%E5%AE%A2%23) `119.0K 🔥` `NEW`
1. [梁文锋投的项目为何让投资人看不懂](https://s.weibo.com/weibo?q=%23%E6%A2%81%E6%96%87%E9%94%8B%E6%8A%95%E7%9A%84%E9%A1%B9%E7%9B%AE%E4%B8%BA%E4%BD%95%E8%AE%A9%E6%8A%95%E8%B5%84%E4%BA%BA%E7%9C%8B%E4%B8%8D%E6%87%82%23) `105.5K 🔥` `NEW`
1. [费曼看复联五气得睡不着](https://s.weibo.com/weibo?q=%23%E8%B4%B9%E6%9B%BC%E7%9C%8B%E5%A4%8D%E8%81%94%E4%BA%94%E6%B0%94%E5%BE%97%E7%9D%A1%E4%B8%8D%E7%9D%80%23) `105.1K 🔥` `NEW`
1. [为什么说改善睡眠质量要从晚餐开始](https://s.weibo.com/weibo?q=%23%E4%B8%BA%E4%BB%80%E4%B9%88%E8%AF%B4%E6%94%B9%E5%96%84%E7%9D%A1%E7%9C%A0%E8%B4%A8%E9%87%8F%E8%A6%81%E4%BB%8E%E6%99%9A%E9%A4%90%E5%BC%80%E5%A7%8B%23) `102.2K 🔥` `NEW`
1. [脑瘫女孩被帅小伙倒追已结婚怀孕](https://s.weibo.com/weibo?q=%23%E8%84%91%E7%98%AB%E5%A5%B3%E5%AD%A9%E8%A2%AB%E5%B8%85%E5%B0%8F%E4%BC%99%E5%80%92%E8%BF%BD%E5%B7%B2%E7%BB%93%E5%A9%9A%E6%80%80%E5%AD%95%23) `1.7M 🔥` `+2285%`
1. [中国以自身发展为世界提供新机遇](https://s.weibo.com/weibo?q=%23%E4%B8%AD%E5%9B%BD%E4%BB%A5%E8%87%AA%E8%BA%AB%E5%8F%91%E5%B1%95%E4%B8%BA%E4%B8%96%E7%95%8C%E6%8F%90%E4%BE%9B%E6%96%B0%E6%9C%BA%E9%81%87%23) `753.1K 🔥` `+60%`
1. [特朗普称中国台湾让台当局气急败坏](https://s.weibo.com/weibo?q=%23%E7%89%B9%E6%9C%97%E6%99%AE%E7%A7%B0%E4%B8%AD%E5%9B%BD%E5%8F%B0%E6%B9%BE%E8%AE%A9%E5%8F%B0%E5%BD%93%E5%B1%80%E6%B0%94%E6%80%A5%E8%B4%A5%E5%9D%8F%23) `469.7K 🔥` `+191%`
1. [10多只老虎组团上冰玩把冰踩塌了](https://s.weibo.com/weibo?q=%2310%E5%A4%9A%E5%8F%AA%E8%80%81%E8%99%8E%E7%BB%84%E5%9B%A2%E4%B8%8A%E5%86%B0%E7%8E%A9%E6%8A%8A%E5%86%B0%E8%B8%A9%E5%A1%8C%E4%BA%86%23) `370.2K 🔥` `+710%`
1. [兰香如故一晚拿了8个奖](https://s.weibo.com/weibo?q=%23%E5%85%B0%E9%A6%99%E5%A6%82%E6%95%85%E4%B8%80%E6%99%9A%E6%8B%BF%E4%BA%868%E4%B8%AA%E5%A5%96%23) `367.7K 🔥` `+246%`
1. [钟丽缇冻得全程捂着肚子](https://s.weibo.com/weibo?q=%23%E9%92%9F%E4%B8%BD%E7%BC%87%E5%86%BB%E5%BE%97%E5%85%A8%E7%A8%8B%E6%8D%82%E7%9D%80%E8%82%9A%E5%AD%90%23) `364.7K 🔥` `+424%`
1. [金价震荡下跌](https://s.weibo.com/weibo?q=%23%E9%87%91%E4%BB%B7%E9%9C%87%E8%8D%A1%E4%B8%8B%E8%B7%8C%23) `363.1K 🔥` `+698%`
1. [唐艺昕瘦成这样了礼服还勒](https://s.weibo.com/weibo?q=%23%E5%94%90%E8%89%BA%E6%98%95%E7%98%A6%E6%88%90%E8%BF%99%E6%A0%B7%E4%BA%86%E7%A4%BC%E6%9C%8D%E8%BF%98%E5%8B%92%23) `358.6K 🔥` `+426%`
1. [泰国艺人ppkrit的演唱会舞台](https://s.weibo.com/weibo?q=%23%E6%B3%B0%E5%9B%BD%E8%89%BA%E4%BA%BAppkrit%E7%9A%84%E6%BC%94%E5%94%B1%E4%BC%9A%E8%88%9E%E5%8F%B0%23) `277.2K 🔥` `+454%`
1. [倒车10分钟被奔驰男求加微信](https://s.weibo.com/weibo?q=%23%E5%80%92%E8%BD%A610%E5%88%86%E9%92%9F%E8%A2%AB%E5%A5%94%E9%A9%B0%E7%94%B7%E6%B1%82%E5%8A%A0%E5%BE%AE%E4%BF%A1%23) `272.6K 🔥` `+408%`
1. [降低体脂率的7个技巧](https://s.weibo.com/weibo?q=%23%E9%99%8D%E4%BD%8E%E4%BD%93%E8%84%82%E7%8E%87%E7%9A%847%E4%B8%AA%E6%8A%80%E5%B7%A7%23) `267.8K 🔥` `+398%`
1. [大奉打更人](https://s.weibo.com/weibo?q=%23%E5%A4%A7%E5%A5%89%E6%89%93%E6%9B%B4%E4%BA%BA%23) `221.6K 🔥` `+319%`
1. [章莹颖男友讲述遗体搜寻受阻原因](https://s.weibo.com/weibo?q=%23%E7%AB%A0%E8%8E%B9%E9%A2%96%E7%94%B7%E5%8F%8B%E8%AE%B2%E8%BF%B0%E9%81%97%E4%BD%93%E6%90%9C%E5%AF%BB%E5%8F%97%E9%98%BB%E5%8E%9F%E5%9B%A0%23) `205.1K 🔥` `+33%`
1. [王鹤棣圈内人口碑](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E9%B9%A4%E6%A3%A3%E5%9C%88%E5%86%85%E4%BA%BA%E5%8F%A3%E7%A2%91%23) `184.8K 🔥` `+306%`
1. [白敬亭给鹅加了范丞丞欧巴BGM](https://s.weibo.com/weibo?q=%23%E7%99%BD%E6%95%AC%E4%BA%AD%E7%BB%99%E9%B9%85%E5%8A%A0%E4%BA%86%E8%8C%83%E4%B8%9E%E4%B8%9E%E6%AC%A7%E5%B7%B4BGM%23) `181.9K 🔥` `+241%`
1. [领域](https://s.weibo.com/weibo?q=%23%E9%A2%86%E5%9F%9F%23) `169.5K 🔥` `+185%`
1. [领域铁了心要嗑纯稚](https://s.weibo.com/weibo?q=%23%E9%A2%86%E5%9F%9F%E9%93%81%E4%BA%86%E5%BF%83%E8%A6%81%E5%97%91%E7%BA%AF%E7%A8%9A%23) `168.2K 🔥` `+269%`
1. [金饰克价年内已暴跌超600元](https://s.weibo.com/weibo?q=%23%E9%87%91%E9%A5%B0%E5%85%8B%E4%BB%B7%E5%B9%B4%E5%86%85%E5%B7%B2%E6%9A%B4%E8%B7%8C%E8%B6%85600%E5%85%83%23) `149.5K 🔥` `+55%`
1. [纯稚混合双打吒宝](https://s.weibo.com/weibo?q=%23%E7%BA%AF%E7%A8%9A%E6%B7%B7%E5%90%88%E5%8F%8C%E6%89%93%E5%90%92%E5%AE%9D%23) `127.2K 🔥` `+101%`
1. [星星人跟羊有啥关系](https://s.weibo.com/weibo?q=%23%E6%98%9F%E6%98%9F%E4%BA%BA%E8%B7%9F%E7%BE%8A%E6%9C%89%E5%95%A5%E5%85%B3%E7%B3%BB%23) `123.0K 🔥` `+169%`
1. [白鹿陈哲远朝玉阶横店下雪玄学](https://s.weibo.com/weibo?q=%23%E7%99%BD%E9%B9%BF%E9%99%88%E5%93%B2%E8%BF%9C%E6%9C%9D%E7%8E%89%E9%98%B6%E6%A8%AA%E5%BA%97%E4%B8%8B%E9%9B%AA%E7%8E%84%E5%AD%A6%23) `102.1K 🔥` `+108%`
1. [金鹅荣誉没有尚公主](https://s.weibo.com/weibo?q=%23%E9%87%91%E9%B9%85%E8%8D%A3%E8%AA%89%E6%B2%A1%E6%9C%89%E5%B0%9A%E5%85%AC%E4%B8%BB%23) `101.7K 🔥` `+39%`
1. [白小纯输了](https://s.weibo.com/weibo?q=%23%E7%99%BD%E5%B0%8F%E7%BA%AF%E8%BE%93%E4%BA%86%23) `134.1K 🔥`
1. [日本上空出现大量乌鸦宛如末日景象](https://s.weibo.com/weibo?q=%23%E6%97%A5%E6%9C%AC%E4%B8%8A%E7%A9%BA%E5%87%BA%E7%8E%B0%E5%A4%A7%E9%87%8F%E4%B9%8C%E9%B8%A6%E5%AE%9B%E5%A6%82%E6%9C%AB%E6%97%A5%E6%99%AF%E8%B1%A1%23) `603.7K 🔥` `-27%`
1. [好声音学员伍佳丽离世](https://s.weibo.com/weibo?q=%23%E5%A5%BD%E5%A3%B0%E9%9F%B3%E5%AD%A6%E5%91%98%E4%BC%8D%E4%BD%B3%E4%B8%BD%E7%A6%BB%E4%B8%96%23) `366.6K 🔥` `-40%`
1. [笔记本电脑价格涨疯了商家愁死了](https://s.weibo.com/weibo?q=%23%E7%AC%94%E8%AE%B0%E6%9C%AC%E7%94%B5%E8%84%91%E4%BB%B7%E6%A0%BC%E6%B6%A8%E7%96%AF%E4%BA%86%E5%95%86%E5%AE%B6%E6%84%81%E6%AD%BB%E4%BA%86%23) `104.2K 🔥` `-36%`

Updated at 2026-12-20 10:06:40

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
