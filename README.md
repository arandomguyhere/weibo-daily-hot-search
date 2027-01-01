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

1. [宝马召回近69万辆汽车 (BMW recalls nearly 690,000 vehicles)](https://s.weibo.com/weibo?q=%23%E5%AE%9D%E9%A9%AC%E5%8F%AC%E5%9B%9E%E8%BF%9169%E4%B8%87%E8%BE%86%E6%B1%BD%E8%BD%A6%23) `740.9K 🔥` `NEW`
1. [带着热爱和期许一起奔赴2027年](https://s.weibo.com/weibo?q=%23%E5%B8%A6%E7%9D%80%E7%83%AD%E7%88%B1%E5%92%8C%E6%9C%9F%E8%AE%B8%E4%B8%80%E8%B5%B7%E5%A5%94%E8%B5%B42027%E5%B9%B4%23) `591.8K 🔥` `NEW`
1. [一诺到底送了多少个皮肤](https://s.weibo.com/weibo?q=%23%E4%B8%80%E8%AF%BA%E5%88%B0%E5%BA%95%E9%80%81%E4%BA%86%E5%A4%9A%E5%B0%91%E4%B8%AA%E7%9A%AE%E8%82%A4%23) `323.6K 🔥` `NEW`
1. [军人家属证正式启用](https://s.weibo.com/weibo?q=%23%E5%86%9B%E4%BA%BA%E5%AE%B6%E5%B1%9E%E8%AF%81%E6%AD%A3%E5%BC%8F%E5%90%AF%E7%94%A8%23) `295.6K 🔥` `NEW`
1. [复联5](https://s.weibo.com/weibo?q=%23%E5%A4%8D%E8%81%945%23) `274.0K 🔥` `NEW`
1. [明日乐园](https://s.weibo.com/weibo?q=%23%E6%98%8E%E6%97%A5%E4%B9%90%E5%9B%AD%23) `229.1K 🔥` `NEW`
1. [国补上限五百旗舰降一千](https://s.weibo.com/weibo?q=%23%E5%9B%BD%E8%A1%A5%E4%B8%8A%E9%99%90%E4%BA%94%E7%99%BE%E6%97%97%E8%88%B0%E9%99%8D%E4%B8%80%E5%8D%83%23) `228.5K 🔥` `NEW`
1. [新新三样擦亮中国名片](https://s.weibo.com/weibo?q=%23%E6%96%B0%E6%96%B0%E4%B8%89%E6%A0%B7%E6%93%A6%E4%BA%AE%E4%B8%AD%E5%9B%BD%E5%90%8D%E7%89%87%23) `226.1K 🔥` `NEW`
1. [2027大湾区新年音乐会节目单](https://s.weibo.com/weibo?q=%232027%E5%A4%A7%E6%B9%BE%E5%8C%BA%E6%96%B0%E5%B9%B4%E9%9F%B3%E4%B9%90%E4%BC%9A%E8%8A%82%E7%9B%AE%E5%8D%95%23) `224.6K 🔥` `NEW`
1. [张萌马天宇和好之后昭告天下](https://s.weibo.com/weibo?q=%23%E5%BC%A0%E8%90%8C%E9%A9%AC%E5%A4%A9%E5%AE%87%E5%92%8C%E5%A5%BD%E4%B9%8B%E5%90%8E%E6%98%AD%E5%91%8A%E5%A4%A9%E4%B8%8B%23) `223.6K 🔥` `NEW`
1. [唐嫣说女儿上海话比自己还正宗 (Tang Yan said her daughter’s Shanghainese dialect is more authentic than hers)](https://s.weibo.com/weibo?q=%23%E5%94%90%E5%AB%A3%E8%AF%B4%E5%A5%B3%E5%84%BF%E4%B8%8A%E6%B5%B7%E8%AF%9D%E6%AF%94%E8%87%AA%E5%B7%B1%E8%BF%98%E6%AD%A3%E5%AE%97%23) `221.5K 🔥` `NEW`
1. [港迪偶遇赵丽颖](https://s.weibo.com/weibo?q=%23%E6%B8%AF%E8%BF%AA%E5%81%B6%E9%81%87%E8%B5%B5%E4%B8%BD%E9%A2%96%23) `219.7K 🔥` `NEW`
1. [80元一根手指羊年羊蹄美甲走红](https://s.weibo.com/weibo?q=%2380%E5%85%83%E4%B8%80%E6%A0%B9%E6%89%8B%E6%8C%87%E7%BE%8A%E5%B9%B4%E7%BE%8A%E8%B9%84%E7%BE%8E%E7%94%B2%E8%B5%B0%E7%BA%A2%23) `218.1K 🔥` `NEW`
1. [张元英金泰亨绯闻时间线](https://s.weibo.com/weibo?q=%23%E5%BC%A0%E5%85%83%E8%8B%B1%E9%87%91%E6%B3%B0%E4%BA%A8%E7%BB%AF%E9%97%BB%E6%97%B6%E9%97%B4%E7%BA%BF%23) `216.8K 🔥` `NEW`
1. [斗鱼平台故障](https://s.weibo.com/weibo?q=%23%E6%96%97%E9%B1%BC%E5%B9%B3%E5%8F%B0%E6%95%85%E9%9A%9C%23) `216.0K 🔥` `NEW`
1. [2027全球股市推演](https://s.weibo.com/weibo?q=%232027%E5%85%A8%E7%90%83%E8%82%A1%E5%B8%82%E6%8E%A8%E6%BC%94%23) `215.8K 🔥` `NEW`
1. [安徽卫视跨年主持人演员观众都是AI](https://s.weibo.com/weibo?q=%23%E5%AE%89%E5%BE%BD%E5%8D%AB%E8%A7%86%E8%B7%A8%E5%B9%B4%E4%B8%BB%E6%8C%81%E4%BA%BA%E6%BC%94%E5%91%98%E8%A7%82%E4%BC%97%E9%83%BD%E6%98%AFAI%23) `215.7K 🔥` `NEW`
1. [Gucci母公司一年扔15.7万个包和鞋](https://s.weibo.com/weibo?q=%23Gucci%E6%AF%8D%E5%85%AC%E5%8F%B8%E4%B8%80%E5%B9%B4%E6%89%9415.7%E4%B8%87%E4%B8%AA%E5%8C%85%E5%92%8C%E9%9E%8B%23) `215.6K 🔥` `NEW`
1. [女子用紫甘蓝水煮出青蓝色虾](https://s.weibo.com/weibo?q=%23%E5%A5%B3%E5%AD%90%E7%94%A8%E7%B4%AB%E7%94%98%E8%93%9D%E6%B0%B4%E7%85%AE%E5%87%BA%E9%9D%92%E8%93%9D%E8%89%B2%E8%99%BE%23) `215.3K 🔥` `NEW`
1. [张元英 金泰亨](https://s.weibo.com/weibo?q=%23%E5%BC%A0%E5%85%83%E8%8B%B1%20%E9%87%91%E6%B3%B0%E4%BA%A8%23) `215.1K 🔥` `NEW`
1. [孟子义请粉丝吃海底捞 (Meng Ziyi invites fans to eat Haidilao)](https://s.weibo.com/weibo?q=%23%E5%AD%9F%E5%AD%90%E4%B9%89%E8%AF%B7%E7%B2%89%E4%B8%9D%E5%90%83%E6%B5%B7%E5%BA%95%E6%8D%9E%23) `214.9K 🔥` `NEW`
1. [原来我一直都在无效省钱](https://s.weibo.com/weibo?q=%23%E5%8E%9F%E6%9D%A5%E6%88%91%E4%B8%80%E7%9B%B4%E9%83%BD%E5%9C%A8%E6%97%A0%E6%95%88%E7%9C%81%E9%92%B1%23) `214.8K 🔥` `NEW`
1. [Angelababy 大家不要黑我](https://s.weibo.com/weibo?q=%23Angelababy%20%E5%A4%A7%E5%AE%B6%E4%B8%8D%E8%A6%81%E9%BB%91%E6%88%91%23) `214.5K 🔥` `NEW`
1. [西安交警通报车辆冲撞收费车道](https://s.weibo.com/weibo?q=%23%E8%A5%BF%E5%AE%89%E4%BA%A4%E8%AD%A6%E9%80%9A%E6%8A%A5%E8%BD%A6%E8%BE%86%E5%86%B2%E6%92%9E%E6%94%B6%E8%B4%B9%E8%BD%A6%E9%81%93%23) `214.4K 🔥` `NEW`
1. [张萌回复马天宇](https://s.weibo.com/weibo?q=%23%E5%BC%A0%E8%90%8C%E5%9B%9E%E5%A4%8D%E9%A9%AC%E5%A4%A9%E5%AE%87%23) `214.3K 🔥` `NEW`
1. [网红天蚕土豆挣钱后给妈妈买栋楼](https://s.weibo.com/weibo?q=%23%E7%BD%91%E7%BA%A2%E5%A4%A9%E8%9A%95%E5%9C%9F%E8%B1%86%E6%8C%A3%E9%92%B1%E5%90%8E%E7%BB%99%E5%A6%88%E5%A6%88%E4%B9%B0%E6%A0%8B%E6%A5%BC%23) `214.2K 🔥` `NEW`
1. [杭州宝妈10分钟生下元旦宝宝](https://s.weibo.com/weibo?q=%23%E6%9D%AD%E5%B7%9E%E5%AE%9D%E5%A6%8810%E5%88%86%E9%92%9F%E7%94%9F%E4%B8%8B%E5%85%83%E6%97%A6%E5%AE%9D%E5%AE%9D%23) `212.9K 🔥` `NEW`
1. [青岛保时捷女销售连续4年夺销冠](https://s.weibo.com/weibo?q=%23%E9%9D%92%E5%B2%9B%E4%BF%9D%E6%97%B6%E6%8D%B7%E5%A5%B3%E9%94%80%E5%94%AE%E8%BF%9E%E7%BB%AD4%E5%B9%B4%E5%A4%BA%E9%94%80%E5%86%A0%23) `212.3K 🔥` `NEW`
1. [美国正在撤侨](https://s.weibo.com/weibo?q=%23%E7%BE%8E%E5%9B%BD%E6%AD%A3%E5%9C%A8%E6%92%A4%E4%BE%A8%23) `212.0K 🔥` `NEW`
1. [哈利波特](https://s.weibo.com/weibo?q=%23%E5%93%88%E5%88%A9%E6%B3%A2%E7%89%B9%23) `212.0K 🔥` `NEW`
1. [正午阳光2027片单 (Noon Sun 2027 movie list)](https://s.weibo.com/weibo?q=%23%E6%AD%A3%E5%8D%88%E9%98%B3%E5%85%892027%E7%89%87%E5%8D%95%23) `211.9K 🔥` `NEW`
1. [DYG拿到2027年KPL第一个蛋](https://s.weibo.com/weibo?q=%23DYG%E6%8B%BF%E5%88%B02027%E5%B9%B4KPL%E7%AC%AC%E4%B8%80%E4%B8%AA%E8%9B%8B%23) `211.5K 🔥` `NEW`
1. [宋亚轩到底几岁](https://s.weibo.com/weibo?q=%23%E5%AE%8B%E4%BA%9A%E8%BD%A9%E5%88%B0%E5%BA%95%E5%87%A0%E5%B2%81%23) `190.1K 🔥` `NEW`
1. [白小纯新年直播](https://s.weibo.com/weibo?q=%23%E7%99%BD%E5%B0%8F%E7%BA%AF%E6%96%B0%E5%B9%B4%E7%9B%B4%E6%92%AD%23) `187.2K 🔥` `NEW`
1. [黄思洋回应与ally分手](https://s.weibo.com/weibo?q=%23%E9%BB%84%E6%80%9D%E6%B4%8B%E5%9B%9E%E5%BA%94%E4%B8%8Eally%E5%88%86%E6%89%8B%23) `176.5K 🔥` `NEW`
1. [跨年夜上海酒店188888元](https://s.weibo.com/weibo?q=%23%E8%B7%A8%E5%B9%B4%E5%A4%9C%E4%B8%8A%E6%B5%B7%E9%85%92%E5%BA%97188888%E5%85%83%23) `171.2K 🔥` `NEW`
1. [PEL迎来了后会友期大时代](https://s.weibo.com/weibo?q=%23PEL%E8%BF%8E%E6%9D%A5%E4%BA%86%E5%90%8E%E4%BC%9A%E5%8F%8B%E6%9C%9F%E5%A4%A7%E6%97%B6%E4%BB%A3%23) `166.3K 🔥` `NEW`
1. [吴宜泽父亲称人就有点不太舒服](https://s.weibo.com/weibo?q=%23%E5%90%B4%E5%AE%9C%E6%B3%BD%E7%88%B6%E4%BA%B2%E7%A7%B0%E4%BA%BA%E5%B0%B1%E6%9C%89%E7%82%B9%E4%B8%8D%E5%A4%AA%E8%88%92%E6%9C%8D%23) `166.2K 🔥` `NEW`
1. [白小纯和平精英梦男](https://s.weibo.com/weibo?q=%23%E7%99%BD%E5%B0%8F%E7%BA%AF%E5%92%8C%E5%B9%B3%E7%B2%BE%E8%8B%B1%E6%A2%A6%E7%94%B7%23) `166.2K 🔥` `NEW`
1. [贾玲说关晓彤还是年轻](https://s.weibo.com/weibo?q=%23%E8%B4%BE%E7%8E%B2%E8%AF%B4%E5%85%B3%E6%99%93%E5%BD%A4%E8%BF%98%E6%98%AF%E5%B9%B4%E8%BD%BB%23) `166.1K 🔥` `NEW`
1. [Angelababy 别给我打赏 (Angelababy don’t tip me)](https://s.weibo.com/weibo?q=%23Angelababy%20%E5%88%AB%E7%BB%99%E6%88%91%E6%89%93%E8%B5%8F%23) `158.9K 🔥` `NEW`
1. [王安宇说反正综艺都和胡先煦在一块](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E5%AE%89%E5%AE%87%E8%AF%B4%E5%8F%8D%E6%AD%A3%E7%BB%BC%E8%89%BA%E9%83%BD%E5%92%8C%E8%83%A1%E5%85%88%E7%85%A6%E5%9C%A8%E4%B8%80%E5%9D%97%23) `158.9K 🔥` `NEW`
1. [小田去当爱豆算是屈才了](https://s.weibo.com/weibo?q=%23%E5%B0%8F%E7%94%B0%E5%8E%BB%E5%BD%93%E7%88%B1%E8%B1%86%E7%AE%97%E6%98%AF%E5%B1%88%E6%89%8D%E4%BA%86%23) `153.5K 🔥` `NEW`
1. [比亚迪2026年销售超460万辆](https://s.weibo.com/weibo?q=%23%E6%AF%94%E4%BA%9A%E8%BF%AA2026%E5%B9%B4%E9%94%80%E5%94%AE%E8%B6%85460%E4%B8%87%E8%BE%86%23) `153.1K 🔥` `NEW`
1. [央视复播西甲](https://s.weibo.com/weibo?q=%23%E5%A4%AE%E8%A7%86%E5%A4%8D%E6%92%AD%E8%A5%BF%E7%94%B2%23) `152.6K 🔥` `NEW`
1. [金正恩携家人出席朝鲜新年庆典](https://s.weibo.com/weibo?q=%23%E9%87%91%E6%AD%A3%E6%81%A9%E6%90%BA%E5%AE%B6%E4%BA%BA%E5%87%BA%E5%B8%AD%E6%9C%9D%E9%B2%9C%E6%96%B0%E5%B9%B4%E5%BA%86%E5%85%B8%23) `151.8K 🔥` `NEW`
1. [蔡磊谈AI](https://s.weibo.com/weibo?q=%23%E8%94%A1%E7%A3%8A%E8%B0%88AI%23) `151.3K 🔥` `NEW`
1. [2027新年贺词 (2027 New Year's greetings)](https://s.weibo.com/weibo?q=%232027%E6%96%B0%E5%B9%B4%E8%B4%BA%E8%AF%8D%23) `1.0M 🔥`
1. [80亿砸算力选华为乾崑智驾更安全](https://s.weibo.com/weibo?q=%2380%E4%BA%BF%E7%A0%B8%E7%AE%97%E5%8A%9B%E9%80%89%E5%8D%8E%E4%B8%BA%E4%B9%BE%E5%B4%91%E6%99%BA%E9%A9%BE%E6%9B%B4%E5%AE%89%E5%85%A8%23) `409.5K 🔥` `-54%`
1. [新年第一份善意来自无名之辈](https://s.weibo.com/weibo?q=%23%E6%96%B0%E5%B9%B4%E7%AC%AC%E4%B8%80%E4%BB%BD%E5%96%84%E6%84%8F%E6%9D%A5%E8%87%AA%E6%97%A0%E5%90%8D%E4%B9%8B%E8%BE%88%23) `235.4K 🔥` `-49%`
1. [汤晶媚工作室明涵孙怡 (Tang Jingmei Studio Minghan Sun Yi)](https://s.weibo.com/weibo?q=%23%E6%B1%A4%E6%99%B6%E5%AA%9A%E5%B7%A5%E4%BD%9C%E5%AE%A4%E6%98%8E%E6%B6%B5%E5%AD%99%E6%80%A1%23) `175.3K 🔥` `-69%`

Updated at 2027-01-01 19:32:22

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
