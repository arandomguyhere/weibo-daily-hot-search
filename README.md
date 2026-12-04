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

1. [特斯拉FSD付费租赁体验](https://s.weibo.com/weibo?q=%23%E7%89%B9%E6%96%AF%E6%8B%89FSD%E4%BB%98%E8%B4%B9%E7%A7%9F%E8%B5%81%E4%BD%93%E9%AA%8C%23) `773.7K 🔥` `NEW`
1. [探访海南热带雨林国家公园](https://s.weibo.com/weibo?q=%23%E6%8E%A2%E8%AE%BF%E6%B5%B7%E5%8D%97%E7%83%AD%E5%B8%A6%E9%9B%A8%E6%9E%97%E5%9B%BD%E5%AE%B6%E5%85%AC%E5%9B%AD%23) `435.5K 🔥` `NEW`
1. [亿起奔赴鸿蒙星光](https://s.weibo.com/weibo?q=%23%E4%BA%BF%E8%B5%B7%E5%A5%94%E8%B5%B4%E9%B8%BF%E8%92%99%E6%98%9F%E5%85%89%23) `431.8K 🔥` `NEW`
1. [唐嫣新剧一个月房贷还八万](https://s.weibo.com/weibo?q=%23%E5%94%90%E5%AB%A3%E6%96%B0%E5%89%A7%E4%B8%80%E4%B8%AA%E6%9C%88%E6%88%BF%E8%B4%B7%E8%BF%98%E5%85%AB%E4%B8%87%23) `313.3K 🔥` `NEW`
1. [纳斯达克23小时交易](https://s.weibo.com/weibo?q=%23%E7%BA%B3%E6%96%AF%E8%BE%BE%E5%85%8B23%E5%B0%8F%E6%97%B6%E4%BA%A4%E6%98%93%23) `175.9K 🔥` `NEW`
1. [婚姻里的钱该谁说了算](https://s.weibo.com/weibo?q=%23%E5%A9%9A%E5%A7%BB%E9%87%8C%E7%9A%84%E9%92%B1%E8%AF%A5%E8%B0%81%E8%AF%B4%E4%BA%86%E7%AE%97%23) `142.3K 🔥` `NEW`
1. [非农 美联储](https://s.weibo.com/weibo?q=%23%E9%9D%9E%E5%86%9C%20%E7%BE%8E%E8%81%94%E5%82%A8%23) `120.1K 🔥` `NEW`
1. [特斯拉FSD入华鲶鱼效应](https://s.weibo.com/weibo?q=%23%E7%89%B9%E6%96%AF%E6%8B%89FSD%E5%85%A5%E5%8D%8E%E9%B2%B6%E9%B1%BC%E6%95%88%E5%BA%94%23) `77.4K 🔥` `NEW`
1. [中国乘客遭美联航强行要求换座](https://s.weibo.com/weibo?q=%23%E4%B8%AD%E5%9B%BD%E4%B9%98%E5%AE%A2%E9%81%AD%E7%BE%8E%E8%81%94%E8%88%AA%E5%BC%BA%E8%A1%8C%E8%A6%81%E6%B1%82%E6%8D%A2%E5%BA%A7%23) `77.4K 🔥` `NEW`
1. [田曦薇](https://s.weibo.com/weibo?q=%23%E7%94%B0%E6%9B%A6%E8%96%87%23) `76.9K 🔥` `NEW`
1. [Lisa圣诞服装原来不是P图是真造型](https://s.weibo.com/weibo?q=%23Lisa%E5%9C%A3%E8%AF%9E%E6%9C%8D%E8%A3%85%E5%8E%9F%E6%9D%A5%E4%B8%8D%E6%98%AFP%E5%9B%BE%E6%98%AF%E7%9C%9F%E9%80%A0%E5%9E%8B%23) `75.4K 🔥` `NEW`
1. [骑手凌晨引诱家猫靠近后将其摔死](https://s.weibo.com/weibo?q=%23%E9%AA%91%E6%89%8B%E5%87%8C%E6%99%A8%E5%BC%95%E8%AF%B1%E5%AE%B6%E7%8C%AB%E9%9D%A0%E8%BF%91%E5%90%8E%E5%B0%86%E5%85%B6%E6%91%94%E6%AD%BB%23) `75.0K 🔥` `NEW`
1. [云之羽丞磊还在给张凌赫当配角](https://s.weibo.com/weibo?q=%23%E4%BA%91%E4%B9%8B%E7%BE%BD%E4%B8%9E%E7%A3%8A%E8%BF%98%E5%9C%A8%E7%BB%99%E5%BC%A0%E5%87%8C%E8%B5%AB%E5%BD%93%E9%85%8D%E8%A7%92%23) `74.9K 🔥` `NEW`
1. [杨博文澄清数学43分](https://s.weibo.com/weibo?q=%23%E6%9D%A8%E5%8D%9A%E6%96%87%E6%BE%84%E6%B8%85%E6%95%B0%E5%AD%A643%E5%88%86%23) `74.4K 🔥` `NEW`
1. [黄仁勋听证会揭了国会山的老底](https://s.weibo.com/weibo?q=%23%E9%BB%84%E4%BB%81%E5%8B%8B%E5%90%AC%E8%AF%81%E4%BC%9A%E6%8F%AD%E4%BA%86%E5%9B%BD%E4%BC%9A%E5%B1%B1%E7%9A%84%E8%80%81%E5%BA%95%23) `74.2K 🔥` `NEW`
1. [尖叫之夜获奖名单预测](https://s.weibo.com/weibo?q=%23%E5%B0%96%E5%8F%AB%E4%B9%8B%E5%A4%9C%E8%8E%B7%E5%A5%96%E5%90%8D%E5%8D%95%E9%A2%84%E6%B5%8B%23) `71.1K 🔥` `NEW`
1. [业内认可杨紫咖位](https://s.weibo.com/weibo?q=%23%E4%B8%9A%E5%86%85%E8%AE%A4%E5%8F%AF%E6%9D%A8%E7%B4%AB%E5%92%96%E4%BD%8D%23) `65.9K 🔥` `NEW`
1. [河南这轮雨雪到底有多大](https://s.weibo.com/weibo?q=%23%E6%B2%B3%E5%8D%97%E8%BF%99%E8%BD%AE%E9%9B%A8%E9%9B%AA%E5%88%B0%E5%BA%95%E6%9C%89%E5%A4%9A%E5%A4%A7%23) `58.9K 🔥` `NEW`
1. [混团世界杯四强出炉](https://s.weibo.com/weibo?q=%23%E6%B7%B7%E5%9B%A2%E4%B8%96%E7%95%8C%E6%9D%AF%E5%9B%9B%E5%BC%BA%E5%87%BA%E7%82%89%23) `58.8K 🔥` `NEW`
1. [华裔网红泰国失踪5日在草丛被发现](https://s.weibo.com/weibo?q=%23%E5%8D%8E%E8%A3%94%E7%BD%91%E7%BA%A2%E6%B3%B0%E5%9B%BD%E5%A4%B1%E8%B8%AA5%E6%97%A5%E5%9C%A8%E8%8D%89%E4%B8%9B%E8%A2%AB%E5%8F%91%E7%8E%B0%23) `58.7K 🔥` `NEW`
1. [面包树设计师怕麻雀咬不动提前开口](https://s.weibo.com/weibo?q=%23%E9%9D%A2%E5%8C%85%E6%A0%91%E8%AE%BE%E8%AE%A1%E5%B8%88%E6%80%95%E9%BA%BB%E9%9B%80%E5%92%AC%E4%B8%8D%E5%8A%A8%E6%8F%90%E5%89%8D%E5%BC%80%E5%8F%A3%23) `58.5K 🔥` `NEW`
1. [美议员称中国自己也能造芯片](https://s.weibo.com/weibo?q=%23%E7%BE%8E%E8%AE%AE%E5%91%98%E7%A7%B0%E4%B8%AD%E5%9B%BD%E8%87%AA%E5%B7%B1%E4%B9%9F%E8%83%BD%E9%80%A0%E8%8A%AF%E7%89%87%23) `58.2K 🔥` `NEW`
1. [麦琳在杭州租了一个公寓](https://s.weibo.com/weibo?q=%23%E9%BA%A6%E7%90%B3%E5%9C%A8%E6%9D%AD%E5%B7%9E%E7%A7%9F%E4%BA%86%E4%B8%80%E4%B8%AA%E5%85%AC%E5%AF%93%23) `58.1K 🔥` `NEW`
1. [GTA6含有大量暴力不良内容](https://s.weibo.com/weibo?q=%23GTA6%E5%90%AB%E6%9C%89%E5%A4%A7%E9%87%8F%E6%9A%B4%E5%8A%9B%E4%B8%8D%E8%89%AF%E5%86%85%E5%AE%B9%23) `58.0K 🔥` `NEW`
1. [为什么码农的结局都是开嘀嘀](https://s.weibo.com/weibo?q=%23%E4%B8%BA%E4%BB%80%E4%B9%88%E7%A0%81%E5%86%9C%E7%9A%84%E7%BB%93%E5%B1%80%E9%83%BD%E6%98%AF%E5%BC%80%E5%98%80%E5%98%80%23) `56.3K 🔥` `NEW`
1. [4岁男孩被姐姐踢中腹部意外发现肿瘤](https://s.weibo.com/weibo?q=%234%E5%B2%81%E7%94%B7%E5%AD%A9%E8%A2%AB%E5%A7%90%E5%A7%90%E8%B8%A2%E4%B8%AD%E8%85%B9%E9%83%A8%E6%84%8F%E5%A4%96%E5%8F%91%E7%8E%B0%E8%82%BF%E7%98%A4%23) `56.2K 🔥` `NEW`
1. [雷军求伯君终止投票同意协议](https://s.weibo.com/weibo?q=%23%E9%9B%B7%E5%86%9B%E6%B1%82%E4%BC%AF%E5%90%9B%E7%BB%88%E6%AD%A2%E6%8A%95%E7%A5%A8%E5%90%8C%E6%84%8F%E5%8D%8F%E8%AE%AE%23) `53.6K 🔥` `NEW`
1. [麦琳瘦下来完全变成高精力人](https://s.weibo.com/weibo?q=%23%E9%BA%A6%E7%90%B3%E7%98%A6%E4%B8%8B%E6%9D%A5%E5%AE%8C%E5%85%A8%E5%8F%98%E6%88%90%E9%AB%98%E7%B2%BE%E5%8A%9B%E4%BA%BA%23) `53.6K 🔥` `NEW`
1. [李一桐澳门机场被挤倒](https://s.weibo.com/weibo?q=%23%E6%9D%8E%E4%B8%80%E6%A1%90%E6%BE%B3%E9%97%A8%E6%9C%BA%E5%9C%BA%E8%A2%AB%E6%8C%A4%E5%80%92%23) `53.6K 🔥` `NEW`
1. [A股美股交易时段重叠](https://s.weibo.com/weibo?q=%23A%E8%82%A1%E7%BE%8E%E8%82%A1%E4%BA%A4%E6%98%93%E6%97%B6%E6%AE%B5%E9%87%8D%E5%8F%A0%23) `53.6K 🔥` `NEW`
1. [张馨予何捷甘肃从早吃到晚](https://s.weibo.com/weibo?q=%23%E5%BC%A0%E9%A6%A8%E4%BA%88%E4%BD%95%E6%8D%B7%E7%94%98%E8%82%83%E4%BB%8E%E6%97%A9%E5%90%83%E5%88%B0%E6%99%9A%23) `51.9K 🔥` `NEW`
1. [鬼鬼意外自己拍戏0邀约](https://s.weibo.com/weibo?q=%23%E9%AC%BC%E9%AC%BC%E6%84%8F%E5%A4%96%E8%87%AA%E5%B7%B1%E6%8B%8D%E6%88%8F0%E9%82%80%E7%BA%A6%23) `51.4K 🔥` `NEW`
1. [强烈建议大家不要放弃自媒体](https://s.weibo.com/weibo?q=%23%E5%BC%BA%E7%83%88%E5%BB%BA%E8%AE%AE%E5%A4%A7%E5%AE%B6%E4%B8%8D%E8%A6%81%E6%94%BE%E5%BC%83%E8%87%AA%E5%AA%92%E4%BD%93%23) `50.9K 🔥` `NEW`
1. [周深当导师的后台运行画面](https://s.weibo.com/weibo?q=%23%E5%91%A8%E6%B7%B1%E5%BD%93%E5%AF%BC%E5%B8%88%E7%9A%84%E5%90%8E%E5%8F%B0%E8%BF%90%E8%A1%8C%E7%94%BB%E9%9D%A2%23) `49.3K 🔥` `NEW`
1. [张晚意哄马思纯一哄一个好](https://s.weibo.com/weibo?q=%23%E5%BC%A0%E6%99%9A%E6%84%8F%E5%93%84%E9%A9%AC%E6%80%9D%E7%BA%AF%E4%B8%80%E5%93%84%E4%B8%80%E4%B8%AA%E5%A5%BD%23) `49.1K 🔥` `NEW`
1. [美议员称黄仁勋事件是某些人的借口](https://s.weibo.com/weibo?q=%23%E7%BE%8E%E8%AE%AE%E5%91%98%E7%A7%B0%E9%BB%84%E4%BB%81%E5%8B%8B%E4%BA%8B%E4%BB%B6%E6%98%AF%E6%9F%90%E4%BA%9B%E4%BA%BA%E7%9A%84%E5%80%9F%E5%8F%A3%23) `46.8K 🔥` `NEW`
1. [香港13名公职人员涉集体偷懒被拘捕](https://s.weibo.com/weibo?q=%23%E9%A6%99%E6%B8%AF13%E5%90%8D%E5%85%AC%E8%81%8C%E4%BA%BA%E5%91%98%E6%B6%89%E9%9B%86%E4%BD%93%E5%81%B7%E6%87%92%E8%A2%AB%E6%8B%98%E6%8D%95%23) `46.0K 🔥` `NEW`
1. [小林制药毒保健品已致数百人死亡](https://s.weibo.com/weibo?q=%23%E5%B0%8F%E6%9E%97%E5%88%B6%E8%8D%AF%E6%AF%92%E4%BF%9D%E5%81%A5%E5%93%81%E5%B7%B2%E8%87%B4%E6%95%B0%E7%99%BE%E4%BA%BA%E6%AD%BB%E4%BA%A1%23) `552.5K 🔥` `-41%`
1. [网友找芒果tv退会员费](https://s.weibo.com/weibo?q=%23%E7%BD%91%E5%8F%8B%E6%89%BE%E8%8A%92%E6%9E%9Ctv%E9%80%80%E4%BC%9A%E5%91%98%E8%B4%B9%23) `100.2K 🔥` `-85%`
1. [张佳宁营业照旁有婴儿车](https://s.weibo.com/weibo?q=%23%E5%BC%A0%E4%BD%B3%E5%AE%81%E8%90%A5%E4%B8%9A%E7%85%A7%E6%97%81%E6%9C%89%E5%A9%B4%E5%84%BF%E8%BD%A6%23) `76.2K 🔥` `-42%`
1. [杨洋陈都灵以后咋剧宣](https://s.weibo.com/weibo?q=%23%E6%9D%A8%E6%B4%8B%E9%99%88%E9%83%BD%E7%81%B5%E4%BB%A5%E5%90%8E%E5%92%8B%E5%89%A7%E5%AE%A3%23) `76.0K 🔥` `-80%`
1. [张佳宁高龄产妇](https://s.weibo.com/weibo?q=%23%E5%BC%A0%E4%BD%B3%E5%AE%81%E9%AB%98%E9%BE%84%E4%BA%A7%E5%A6%87%23) `74.8K 🔥` `-79%`
1. [九点睡觉触及太多人的利益](https://s.weibo.com/weibo?q=%23%E4%B9%9D%E7%82%B9%E7%9D%A1%E8%A7%89%E8%A7%A6%E5%8F%8A%E5%A4%AA%E5%A4%9A%E4%BA%BA%E7%9A%84%E5%88%A9%E7%9B%8A%23) `74.0K 🔥` `-60%`
1. [第一批感统失调的孩子上不去中铺](https://s.weibo.com/weibo?q=%23%E7%AC%AC%E4%B8%80%E6%89%B9%E6%84%9F%E7%BB%9F%E5%A4%B1%E8%B0%83%E7%9A%84%E5%AD%A9%E5%AD%90%E4%B8%8A%E4%B8%8D%E5%8E%BB%E4%B8%AD%E9%93%BA%23) `74.0K 🔥` `-61%`
1. [长期睡眠不足身体会发生什么变化](https://s.weibo.com/weibo?q=%23%E9%95%BF%E6%9C%9F%E7%9D%A1%E7%9C%A0%E4%B8%8D%E8%B6%B3%E8%BA%AB%E4%BD%93%E4%BC%9A%E5%8F%91%E7%94%9F%E4%BB%80%E4%B9%88%E5%8F%98%E5%8C%96%23) `73.7K 🔥` `-50%`
1. [Lisa圣诞造型再引争议](https://s.weibo.com/weibo?q=%23Lisa%E5%9C%A3%E8%AF%9E%E9%80%A0%E5%9E%8B%E5%86%8D%E5%BC%95%E4%BA%89%E8%AE%AE%23) `73.4K 🔥` `-56%`
1. [妻子转卖亡夫4盒止痛药获刑6个月](https://s.weibo.com/weibo?q=%23%E5%A6%BB%E5%AD%90%E8%BD%AC%E5%8D%96%E4%BA%A1%E5%A4%AB4%E7%9B%92%E6%AD%A2%E7%97%9B%E8%8D%AF%E8%8E%B7%E5%88%916%E4%B8%AA%E6%9C%88%23) `73.4K 🔥` `-79%`
1. [张萌文吉儿 不止吵了一次架](https://s.weibo.com/weibo?q=%23%E5%BC%A0%E8%90%8C%E6%96%87%E5%90%89%E5%84%BF%20%E4%B8%8D%E6%AD%A2%E5%90%B5%E4%BA%86%E4%B8%80%E6%AC%A1%E6%9E%B6%23) `66.2K 🔥` `-65%`
1. [周末了但降温](https://s.weibo.com/weibo?q=%23%E5%91%A8%E6%9C%AB%E4%BA%86%E4%BD%86%E9%99%8D%E6%B8%A9%23) `51.4K 🔥` `-61%`

Updated at 2026-12-05 07:25:42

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
