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

1. [尖叫之夜内场](https://s.weibo.com/weibo?q=%23%E5%B0%96%E5%8F%AB%E4%B9%8B%E5%A4%9C%E5%86%85%E5%9C%BA%23) `1.3M 🔥` `NEW`
1. [一诺不打春季赛是自己决定的](https://s.weibo.com/weibo?q=%23%E4%B8%80%E8%AF%BA%E4%B8%8D%E6%89%93%E6%98%A5%E5%AD%A3%E8%B5%9B%E6%98%AF%E8%87%AA%E5%B7%B1%E5%86%B3%E5%AE%9A%E7%9A%84%23) `848.2K 🔥` `NEW`
1. [稳供应保民生我国能源安全底气足](https://s.weibo.com/weibo?q=%23%E7%A8%B3%E4%BE%9B%E5%BA%94%E4%BF%9D%E6%B0%91%E7%94%9F%E6%88%91%E5%9B%BD%E8%83%BD%E6%BA%90%E5%AE%89%E5%85%A8%E5%BA%95%E6%B0%94%E8%B6%B3%23) `847.3K 🔥` `NEW`
1. [白鹿反戴皇冠](https://s.weibo.com/weibo?q=%23%E7%99%BD%E9%B9%BF%E5%8F%8D%E6%88%B4%E7%9A%87%E5%86%A0%23) `833.2K 🔥` `NEW`
1. [沈海高速隧道事故涉事客车被熏得漆黑](https://s.weibo.com/weibo?q=%23%E6%B2%88%E6%B5%B7%E9%AB%98%E9%80%9F%E9%9A%A7%E9%81%93%E4%BA%8B%E6%95%85%E6%B6%89%E4%BA%8B%E5%AE%A2%E8%BD%A6%E8%A2%AB%E7%86%8F%E5%BE%97%E6%BC%86%E9%BB%91%23) `821.5K 🔥` `NEW`
1. [王楚然不让丞磊晃椅子](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E6%A5%9A%E7%84%B6%E4%B8%8D%E8%AE%A9%E4%B8%9E%E7%A3%8A%E6%99%83%E6%A4%85%E5%AD%90%23) `819.0K 🔥` `NEW`
1. [遇难者全部为鲁BC3986乘客](https://s.weibo.com/weibo?q=%23%E9%81%87%E9%9A%BE%E8%80%85%E5%85%A8%E9%83%A8%E4%B8%BA%E9%B2%81BC3986%E4%B9%98%E5%AE%A2%23) `804.1K 🔥` `NEW`
1. [越南人想2500元玩深圳一周](https://s.weibo.com/weibo?q=%23%E8%B6%8A%E5%8D%97%E4%BA%BA%E6%83%B32500%E5%85%83%E7%8E%A9%E6%B7%B1%E5%9C%B3%E4%B8%80%E5%91%A8%23) `799.7K 🔥` `NEW`
1. [孙颖莎说温特已是超一流](https://s.weibo.com/weibo?q=%23%E5%AD%99%E9%A2%96%E8%8E%8E%E8%AF%B4%E6%B8%A9%E7%89%B9%E5%B7%B2%E6%98%AF%E8%B6%85%E4%B8%80%E6%B5%81%23) `786.8K 🔥` `NEW`
1. [尖叫之夜红毯](https://s.weibo.com/weibo?q=%23%E5%B0%96%E5%8F%AB%E4%B9%8B%E5%A4%9C%E7%BA%A2%E6%AF%AF%23) `778.7K 🔥` `NEW`
1. [赵丽颖 浪琴](https://s.weibo.com/weibo?q=%23%E8%B5%B5%E4%B8%BD%E9%A2%96%20%E6%B5%AA%E7%90%B4%23) `769.1K 🔥` `NEW`
1. [沈腾边吃边和白鹿聊天](https://s.weibo.com/weibo?q=%23%E6%B2%88%E8%85%BE%E8%BE%B9%E5%90%83%E8%BE%B9%E5%92%8C%E7%99%BD%E9%B9%BF%E8%81%8A%E5%A4%A9%23) `766.7K 🔥` `NEW`
1. [加班一周陪老婆旅游他提离婚](https://s.weibo.com/weibo?q=%23%E5%8A%A0%E7%8F%AD%E4%B8%80%E5%91%A8%E9%99%AA%E8%80%81%E5%A9%86%E6%97%85%E6%B8%B8%E4%BB%96%E6%8F%90%E7%A6%BB%E5%A9%9A%23) `766.0K 🔥` `NEW`
1. [美航逼华人女子降舱给白人让座](https://s.weibo.com/weibo?q=%23%E7%BE%8E%E8%88%AA%E9%80%BC%E5%8D%8E%E4%BA%BA%E5%A5%B3%E5%AD%90%E9%99%8D%E8%88%B1%E7%BB%99%E7%99%BD%E4%BA%BA%E8%AE%A9%E5%BA%A7%23) `760.4K 🔥` `NEW`
1. [沈腾黄景瑜孙千三个东北人唠嗑](https://s.weibo.com/weibo?q=%23%E6%B2%88%E8%85%BE%E9%BB%84%E6%99%AF%E7%91%9C%E5%AD%99%E5%8D%83%E4%B8%89%E4%B8%AA%E4%B8%9C%E5%8C%97%E4%BA%BA%E5%94%A0%E5%97%91%23) `759.0K 🔥` `NEW`
1. [王楚然周也隔着丞磊传话](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E6%A5%9A%E7%84%B6%E5%91%A8%E4%B9%9F%E9%9A%94%E7%9D%80%E4%B8%9E%E7%A3%8A%E4%BC%A0%E8%AF%9D%23) `754.7K 🔥` `NEW`
1. [Suk怒怼绝交粉](https://s.weibo.com/weibo?q=%23Suk%E6%80%92%E6%80%BC%E7%BB%9D%E4%BA%A4%E7%B2%89%23) `752.2K 🔥` `NEW`
1. [刘宇宁直播](https://s.weibo.com/weibo?q=%23%E5%88%98%E5%AE%87%E5%AE%81%E7%9B%B4%E6%92%AD%23) `747.7K 🔥` `NEW`
1. [隧道事故遇难者中有分拣鲍鱼苗女工](https://s.weibo.com/weibo?q=%23%E9%9A%A7%E9%81%93%E4%BA%8B%E6%95%85%E9%81%87%E9%9A%BE%E8%80%85%E4%B8%AD%E6%9C%89%E5%88%86%E6%8B%A3%E9%B2%8D%E9%B1%BC%E8%8B%97%E5%A5%B3%E5%B7%A5%23) `744.5K 🔥` `NEW`
1. [特斯拉FSD6.4万买断或将取消](https://s.weibo.com/weibo?q=%23%E7%89%B9%E6%96%AF%E6%8B%89FSD6.4%E4%B8%87%E4%B9%B0%E6%96%AD%E6%88%96%E5%B0%86%E5%8F%96%E6%B6%88%23) `740.2K 🔥` `NEW`
1. [杨紫张凌赫内场热聊](https://s.weibo.com/weibo?q=%23%E6%9D%A8%E7%B4%AB%E5%BC%A0%E5%87%8C%E8%B5%AB%E5%86%85%E5%9C%BA%E7%83%AD%E8%81%8A%23) `738.7K 🔥` `NEW`
1. [徐志胜喝了20多年的陈皮洗皮水](https://s.weibo.com/weibo?q=%23%E5%BE%90%E5%BF%97%E8%83%9C%E5%96%9D%E4%BA%8620%E5%A4%9A%E5%B9%B4%E7%9A%84%E9%99%88%E7%9A%AE%E6%B4%97%E7%9A%AE%E6%B0%B4%23) `735.4K 🔥` `NEW`
1. [抑郁症病人的大脑到底发生了什么](https://s.weibo.com/weibo?q=%23%E6%8A%91%E9%83%81%E7%97%87%E7%97%85%E4%BA%BA%E7%9A%84%E5%A4%A7%E8%84%91%E5%88%B0%E5%BA%95%E5%8F%91%E7%94%9F%E4%BA%86%E4%BB%80%E4%B9%88%23) `732.7K 🔥` `NEW`
1. [白小纯放话喊亲友团谴责青稚](https://s.weibo.com/weibo?q=%23%E7%99%BD%E5%B0%8F%E7%BA%AF%E6%94%BE%E8%AF%9D%E5%96%8A%E4%BA%B2%E5%8F%8B%E5%9B%A2%E8%B0%B4%E8%B4%A3%E9%9D%92%E7%A8%9A%23) `725.9K 🔥` `NEW`
1. [虞书欣人没到尖叫之夜作品到了](https://s.weibo.com/weibo?q=%23%E8%99%9E%E4%B9%A6%E6%AC%A3%E4%BA%BA%E6%B2%A1%E5%88%B0%E5%B0%96%E5%8F%AB%E4%B9%8B%E5%A4%9C%E4%BD%9C%E5%93%81%E5%88%B0%E4%BA%86%23) `724.7K 🔥` `NEW`
1. [杨紫台下聊嗨了](https://s.weibo.com/weibo?q=%23%E6%9D%A8%E7%B4%AB%E5%8F%B0%E4%B8%8B%E8%81%8A%E5%97%A8%E4%BA%86%23) `717.6K 🔥` `NEW`
1. [亲戚连送四五箱甜饮料给孩子](https://s.weibo.com/weibo?q=%23%E4%BA%B2%E6%88%9A%E8%BF%9E%E9%80%81%E5%9B%9B%E4%BA%94%E7%AE%B1%E7%94%9C%E9%A5%AE%E6%96%99%E7%BB%99%E5%AD%A9%E5%AD%90%23) `713.2K 🔥` `NEW`
1. [你好星期六](https://s.weibo.com/weibo?q=%23%E4%BD%A0%E5%A5%BD%E6%98%9F%E6%9C%9F%E5%85%AD%23) `707.6K 🔥` `NEW`
1. [字节Seed将用国产卡训练更大模型](https://s.weibo.com/weibo?q=%23%E5%AD%97%E8%8A%82Seed%E5%B0%86%E7%94%A8%E5%9B%BD%E4%BA%A7%E5%8D%A1%E8%AE%AD%E7%BB%83%E6%9B%B4%E5%A4%A7%E6%A8%A1%E5%9E%8B%23) `706.2K 🔥` `NEW`
1. [Suk回国开始整顿PEL风气](https://s.weibo.com/weibo?q=%23Suk%E5%9B%9E%E5%9B%BD%E5%BC%80%E5%A7%8B%E6%95%B4%E9%A1%BFPEL%E9%A3%8E%E6%B0%94%23) `699.6K 🔥` `NEW`
1. [黄景瑜关晓彤红毯好酷](https://s.weibo.com/weibo?q=%23%E9%BB%84%E6%99%AF%E7%91%9C%E5%85%B3%E6%99%93%E5%BD%A4%E7%BA%A2%E6%AF%AF%E5%A5%BD%E9%85%B7%23) `697.1K 🔥` `NEW`
1. [同事颈椎病站着办公](https://s.weibo.com/weibo?q=%23%E5%90%8C%E4%BA%8B%E9%A2%88%E6%A4%8E%E7%97%85%E7%AB%99%E7%9D%80%E5%8A%9E%E5%85%AC%23) `687.7K 🔥` `NEW`
1. [鸿蒙星光盛典把排面留给伙伴](https://s.weibo.com/weibo?q=%23%E9%B8%BF%E8%92%99%E6%98%9F%E5%85%89%E7%9B%9B%E5%85%B8%E6%8A%8A%E6%8E%92%E9%9D%A2%E7%95%99%E7%BB%99%E4%BC%99%E4%BC%B4%23) `681.1K 🔥` `NEW`
1. [青稚回归天霸训练赛断层第一](https://s.weibo.com/weibo?q=%23%E9%9D%92%E7%A8%9A%E5%9B%9E%E5%BD%92%E5%A4%A9%E9%9C%B8%E8%AE%AD%E7%BB%83%E8%B5%9B%E6%96%AD%E5%B1%82%E7%AC%AC%E4%B8%80%23) `676.7K 🔥` `NEW`
1. [头等舱第一排几乎全是iPhoneDuo](https://s.weibo.com/weibo?q=%23%E5%A4%B4%E7%AD%89%E8%88%B1%E7%AC%AC%E4%B8%80%E6%8E%92%E5%87%A0%E4%B9%8E%E5%85%A8%E6%98%AFiPhoneDuo%23) `669.9K 🔥` `NEW`
1. [35岁后女性要重点关注4个健康变量](https://s.weibo.com/weibo?q=%2335%E5%B2%81%E5%90%8E%E5%A5%B3%E6%80%A7%E8%A6%81%E9%87%8D%E7%82%B9%E5%85%B3%E6%B3%A84%E4%B8%AA%E5%81%A5%E5%BA%B7%E5%8F%98%E9%87%8F%23) `668.0K 🔥` `NEW`
1. [沈海高速大量车辆滞留隧道](https://s.weibo.com/weibo?q=%23%E6%B2%88%E6%B5%B7%E9%AB%98%E9%80%9F%E5%A4%A7%E9%87%8F%E8%BD%A6%E8%BE%86%E6%BB%9E%E7%95%99%E9%9A%A7%E9%81%93%23) `660.6K 🔥` `NEW`
1. [国乒vs德国](https://s.weibo.com/weibo?q=%23%E5%9B%BD%E4%B9%92vs%E5%BE%B7%E5%9B%BD%23) `657.9K 🔥` `NEW`
1. [德国教练拉住王楚钦热聊](https://s.weibo.com/weibo?q=%23%E5%BE%B7%E5%9B%BD%E6%95%99%E7%BB%83%E6%8B%89%E4%BD%8F%E7%8E%8B%E6%A5%9A%E9%92%A6%E7%83%AD%E8%81%8A%23) `653.8K 🔥` `NEW`
1. [华为Mate90巨炮成新一代追星神器](https://s.weibo.com/weibo?q=%23%E5%8D%8E%E4%B8%BAMate90%E5%B7%A8%E7%82%AE%E6%88%90%E6%96%B0%E4%B8%80%E4%BB%A3%E8%BF%BD%E6%98%9F%E7%A5%9E%E5%99%A8%23) `650.0K 🔥` `NEW`
1. [鸿蒙生态成熟好用体验质变](https://s.weibo.com/weibo?q=%23%E9%B8%BF%E8%92%99%E7%94%9F%E6%80%81%E6%88%90%E7%86%9F%E5%A5%BD%E7%94%A8%E4%BD%93%E9%AA%8C%E8%B4%A8%E5%8F%98%23) `645.3K 🔥` `NEW`
1. [曼联vs考文垂](https://s.weibo.com/weibo?q=%23%E6%9B%BC%E8%81%94vs%E8%80%83%E6%96%87%E5%9E%82%23) `641.3K 🔥` `NEW`
1. [茶园](https://s.weibo.com/weibo?q=%23%E8%8C%B6%E5%9B%AD%23) `633.7K 🔥` `NEW`
1. [薛之谦 疲劳性失聪](https://s.weibo.com/weibo?q=%23%E8%96%9B%E4%B9%8B%E8%B0%A6%20%E7%96%B2%E5%8A%B3%E6%80%A7%E5%A4%B1%E8%81%AA%23) `630.3K 🔥` `NEW`
1. [口服减重药国内上市](https://s.weibo.com/weibo?q=%23%E5%8F%A3%E6%9C%8D%E5%87%8F%E9%87%8D%E8%8D%AF%E5%9B%BD%E5%86%85%E4%B8%8A%E5%B8%82%23) `624.6K 🔥` `NEW`
1. [张雨霏100蝶破亚洲纪录](https://s.weibo.com/weibo?q=%23%E5%BC%A0%E9%9B%A8%E9%9C%8F100%E8%9D%B6%E7%A0%B4%E4%BA%9A%E6%B4%B2%E7%BA%AA%E5%BD%95%23) `619.4K 🔥` `NEW`
1. [纽约地铁重罪袭击案涨88%](https://s.weibo.com/weibo?q=%23%E7%BA%BD%E7%BA%A6%E5%9C%B0%E9%93%81%E9%87%8D%E7%BD%AA%E8%A2%AD%E5%87%BB%E6%A1%88%E6%B6%A888%25%23) `615.4K 🔥` `NEW`
1. [字节说蒸馏是最容易选择但不做](https://s.weibo.com/weibo?q=%23%E5%AD%97%E8%8A%82%E8%AF%B4%E8%92%B8%E9%A6%8F%E6%98%AF%E6%9C%80%E5%AE%B9%E6%98%93%E9%80%89%E6%8B%A9%E4%BD%86%E4%B8%8D%E5%81%9A%23) `612.4K 🔥` `NEW`
1. [比特币再闪崩](https://s.weibo.com/weibo?q=%23%E6%AF%94%E7%89%B9%E5%B8%81%E5%86%8D%E9%97%AA%E5%B4%A9%23) `607.5K 🔥` `NEW`
1. [尖叫之夜](https://s.weibo.com/weibo?q=%23%E5%B0%96%E5%8F%AB%E4%B9%8B%E5%A4%9C%23) `690.5K 🔥` `+93%`
1. [千问和许飞就这样拿下大芒果](https://s.weibo.com/weibo?q=%23%E5%8D%83%E9%97%AE%E5%92%8C%E8%AE%B8%E9%A3%9E%E5%B0%B1%E8%BF%99%E6%A0%B7%E6%8B%BF%E4%B8%8B%E5%A4%A7%E8%8A%92%E6%9E%9C%23) `834.9K 🔥`

Updated at 2026-12-05 21:45:47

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
