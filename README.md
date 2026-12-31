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

1. [策划小米SU7对撞测试博主获刑 (Blogger who orchestrated Xiaomi SU7 crash test jailed)](https://s.weibo.com/weibo?q=%23%E7%AD%96%E5%88%92%E5%B0%8F%E7%B1%B3SU7%E5%AF%B9%E6%92%9E%E6%B5%8B%E8%AF%95%E5%8D%9A%E4%B8%BB%E8%8E%B7%E5%88%91%23) `1.2M 🔥` `NEW`
1. [节前市场供应丰富消费持续升温](https://s.weibo.com/weibo?q=%23%E8%8A%82%E5%89%8D%E5%B8%82%E5%9C%BA%E4%BE%9B%E5%BA%94%E4%B8%B0%E5%AF%8C%E6%B6%88%E8%B4%B9%E6%8C%81%E7%BB%AD%E5%8D%87%E6%B8%A9%23) `673.3K 🔥` `NEW`
1. [华为Mate90系列降价](https://s.weibo.com/weibo?q=%23%E5%8D%8E%E4%B8%BAMate90%E7%B3%BB%E5%88%97%E9%99%8D%E4%BB%B7%23) `667.6K 🔥` `NEW`
1. [医生谈小羊蹄美甲健康风险](https://s.weibo.com/weibo?q=%23%E5%8C%BB%E7%94%9F%E8%B0%88%E5%B0%8F%E7%BE%8A%E8%B9%84%E7%BE%8E%E7%94%B2%E5%81%A5%E5%BA%B7%E9%A3%8E%E9%99%A9%23) `661.4K 🔥` `NEW`
1. [吴宜泽成为世界第一后的采访](https://s.weibo.com/weibo?q=%23%E5%90%B4%E5%AE%9C%E6%B3%BD%E6%88%90%E4%B8%BA%E4%B8%96%E7%95%8C%E7%AC%AC%E4%B8%80%E5%90%8E%E7%9A%84%E9%87%87%E8%AE%BF%23) `655.7K 🔥` `NEW`
1. [羽绒服造假商家发货退货地址均虚假](https://s.weibo.com/weibo?q=%23%E7%BE%BD%E7%BB%92%E6%9C%8D%E9%80%A0%E5%81%87%E5%95%86%E5%AE%B6%E5%8F%91%E8%B4%A7%E9%80%80%E8%B4%A7%E5%9C%B0%E5%9D%80%E5%9D%87%E8%99%9A%E5%81%87%23) `650.8K 🔥` `NEW`
1. [2027江苏卫视跨年节目单官宣](https://s.weibo.com/weibo?q=%232027%E6%B1%9F%E8%8B%8F%E5%8D%AB%E8%A7%86%E8%B7%A8%E5%B9%B4%E8%8A%82%E7%9B%AE%E5%8D%95%E5%AE%98%E5%AE%A3%23) `649.7K 🔥` `NEW`
1. [湖南跨年彩排节目单](https://s.weibo.com/weibo?q=%23%E6%B9%96%E5%8D%97%E8%B7%A8%E5%B9%B4%E5%BD%A9%E6%8E%92%E8%8A%82%E7%9B%AE%E5%8D%95%23) `645.6K 🔥` `NEW`
1. [孙子不顾反对抱起弥留奶奶](https://s.weibo.com/weibo?q=%23%E5%AD%99%E5%AD%90%E4%B8%8D%E9%A1%BE%E5%8F%8D%E5%AF%B9%E6%8A%B1%E8%B5%B7%E5%BC%A5%E7%95%99%E5%A5%B6%E5%A5%B6%23) `641.1K 🔥` `NEW`
1. [古巴民众庆祝美国行动实为AI](https://s.weibo.com/weibo?q=%23%E5%8F%A4%E5%B7%B4%E6%B0%91%E4%BC%97%E5%BA%86%E7%A5%9D%E7%BE%8E%E5%9B%BD%E8%A1%8C%E5%8A%A8%E5%AE%9E%E4%B8%BAAI%23) `636.5K 🔥` `NEW`
1. [孙怡之前发的手机壳写着远离男人 (The mobile phone case that Sun Yi sent out before said "Stay away from men")](https://s.weibo.com/weibo?q=%23%E5%AD%99%E6%80%A1%E4%B9%8B%E5%89%8D%E5%8F%91%E7%9A%84%E6%89%8B%E6%9C%BA%E5%A3%B3%E5%86%99%E7%9D%80%E8%BF%9C%E7%A6%BB%E7%94%B7%E4%BA%BA%23) `622.9K 🔥` `NEW`
1. [跨年红包](https://s.weibo.com/weibo?q=%23%E8%B7%A8%E5%B9%B4%E7%BA%A2%E5%8C%85%23) `615.4K 🔥` `NEW`
1. [田曦薇告别2026](https://s.weibo.com/weibo?q=%23%E7%94%B0%E6%9B%A6%E8%96%87%E5%91%8A%E5%88%AB2026%23) `612.4K 🔥` `NEW`
1. [吴宜泽将举行粉丝见面会](https://s.weibo.com/weibo?q=%23%E5%90%B4%E5%AE%9C%E6%B3%BD%E5%B0%86%E4%B8%BE%E8%A1%8C%E7%B2%89%E4%B8%9D%E8%A7%81%E9%9D%A2%E4%BC%9A%23) `603.2K 🔥` `NEW`
1. [刘宇红包](https://s.weibo.com/weibo?q=%23%E5%88%98%E5%AE%87%E7%BA%A2%E5%8C%85%23) `593.6K 🔥` `NEW`
1. [孙怡曾说李小冉只能找二婚带孩子的](https://s.weibo.com/weibo?q=%23%E5%AD%99%E6%80%A1%E6%9B%BE%E8%AF%B4%E6%9D%8E%E5%B0%8F%E5%86%89%E5%8F%AA%E8%83%BD%E6%89%BE%E4%BA%8C%E5%A9%9A%E5%B8%A6%E5%AD%A9%E5%AD%90%E7%9A%84%23) `584.8K 🔥` `NEW`
1. [20岁医学生五台山徒步遇难](https://s.weibo.com/weibo?q=%2320%E5%B2%81%E5%8C%BB%E5%AD%A6%E7%94%9F%E4%BA%94%E5%8F%B0%E5%B1%B1%E5%BE%92%E6%AD%A5%E9%81%87%E9%9A%BE%23) `581.9K 🔥` `NEW`
1. [双手做羊蹄美甲要800元](https://s.weibo.com/weibo?q=%23%E5%8F%8C%E6%89%8B%E5%81%9A%E7%BE%8A%E8%B9%84%E7%BE%8E%E7%94%B2%E8%A6%81800%E5%85%83%23) `573.6K 🔥` `NEW`
1. [宣萱 正常人是不会嫁给傻子](https://s.weibo.com/weibo?q=%23%E5%AE%A3%E8%90%B1%20%E6%AD%A3%E5%B8%B8%E4%BA%BA%E6%98%AF%E4%B8%8D%E4%BC%9A%E5%AB%81%E7%BB%99%E5%82%BB%E5%AD%90%23) `568.2K 🔥` `NEW`
1. [桂海潮论文被拒11次差点放弃科研](https://s.weibo.com/weibo?q=%23%E6%A1%82%E6%B5%B7%E6%BD%AE%E8%AE%BA%E6%96%87%E8%A2%AB%E6%8B%9211%E6%AC%A1%E5%B7%AE%E7%82%B9%E6%94%BE%E5%BC%83%E7%A7%91%E7%A0%94%23) `562.8K 🔥` `NEW`
1. [行程图 (Itinerary)](https://s.weibo.com/weibo?q=%23%E8%A1%8C%E7%A8%8B%E5%9B%BE%23) `558.0K 🔥` `NEW`
1. [19年那晚的朋友全失联了](https://s.weibo.com/weibo?q=%2319%E5%B9%B4%E9%82%A3%E6%99%9A%E7%9A%84%E6%9C%8B%E5%8F%8B%E5%85%A8%E5%A4%B1%E8%81%94%E4%BA%86%23) `542.3K 🔥` `NEW`
1. [孙丞潇长期腹泻查出癌变风险](https://s.weibo.com/weibo?q=%23%E5%AD%99%E4%B8%9E%E6%BD%87%E9%95%BF%E6%9C%9F%E8%85%B9%E6%B3%BB%E6%9F%A5%E5%87%BA%E7%99%8C%E5%8F%98%E9%A3%8E%E9%99%A9%23) `539.1K 🔥` `NEW`
1. [TFING红包](https://s.weibo.com/weibo?q=%23TFING%E7%BA%A2%E5%8C%85%23) `533.6K 🔥` `NEW`
1. [三毛扮演者消失近三十年后近况](https://s.weibo.com/weibo?q=%23%E4%B8%89%E6%AF%9B%E6%89%AE%E6%BC%94%E8%80%85%E6%B6%88%E5%A4%B1%E8%BF%91%E4%B8%89%E5%8D%81%E5%B9%B4%E5%90%8E%E8%BF%91%E5%86%B5%23) `522.9K 🔥` `NEW`
1. [原来不是178不高](https://s.weibo.com/weibo?q=%23%E5%8E%9F%E6%9D%A5%E4%B8%8D%E6%98%AF178%E4%B8%8D%E9%AB%98%23) `516.5K 🔥` `NEW`
1. [两京对比带火朱亚文朱瞻基](https://s.weibo.com/weibo?q=%23%E4%B8%A4%E4%BA%AC%E5%AF%B9%E6%AF%94%E5%B8%A6%E7%81%AB%E6%9C%B1%E4%BA%9A%E6%96%87%E6%9C%B1%E7%9E%BB%E5%9F%BA%23) `510.5K 🔥` `NEW`
1. [红包分组](https://s.weibo.com/weibo?q=%23%E7%BA%A2%E5%8C%85%E5%88%86%E7%BB%84%23) `509.8K 🔥` `NEW`
1. [白鹿红包](https://s.weibo.com/weibo?q=%23%E7%99%BD%E9%B9%BF%E7%BA%A2%E5%8C%85%23) `509.2K 🔥` `NEW`
1. [吉隆坡偶遇霍震霆娜然](https://s.weibo.com/weibo?q=%23%E5%90%89%E9%9A%86%E5%9D%A1%E5%81%B6%E9%81%87%E9%9C%8D%E9%9C%87%E9%9C%86%E5%A8%9C%E7%84%B6%23) `506.3K 🔥` `NEW`
1. [金正恩最新涉华表态 (Kim Jong-un’s latest statement on China)](https://s.weibo.com/weibo?q=%23%E9%87%91%E6%AD%A3%E6%81%A9%E6%9C%80%E6%96%B0%E6%B6%89%E5%8D%8E%E8%A1%A8%E6%80%81%23) `503.0K 🔥` `NEW`
1. [登陆少年红包](https://s.weibo.com/weibo?q=%23%E7%99%BB%E9%99%86%E5%B0%91%E5%B9%B4%E7%BA%A2%E5%8C%85%23) `499.7K 🔥` `NEW`
1. [正规黄金回收不会完全烧化别被忽悠](https://s.weibo.com/weibo?q=%23%E6%AD%A3%E8%A7%84%E9%BB%84%E9%87%91%E5%9B%9E%E6%94%B6%E4%B8%8D%E4%BC%9A%E5%AE%8C%E5%85%A8%E7%83%A7%E5%8C%96%E5%88%AB%E8%A2%AB%E5%BF%BD%E6%82%A0%23) `498.2K 🔥` `NEW`
1. [台湾女生用AI成为中国烹饪大师了](https://s.weibo.com/weibo?q=%23%E5%8F%B0%E6%B9%BE%E5%A5%B3%E7%94%9F%E7%94%A8AI%E6%88%90%E4%B8%BA%E4%B8%AD%E5%9B%BD%E7%83%B9%E9%A5%AA%E5%A4%A7%E5%B8%88%E4%BA%86%23) `496.9K 🔥` `NEW`
1. [05后男生为给crush点奶茶请了全班](https://s.weibo.com/weibo?q=%2305%E5%90%8E%E7%94%B7%E7%94%9F%E4%B8%BA%E7%BB%99crush%E7%82%B9%E5%A5%B6%E8%8C%B6%E8%AF%B7%E4%BA%86%E5%85%A8%E7%8F%AD%23) `494.9K 🔥` `NEW`
1. [酒馆被偷到这种程度算搬家了](https://s.weibo.com/weibo?q=%23%E9%85%92%E9%A6%86%E8%A2%AB%E5%81%B7%E5%88%B0%E8%BF%99%E7%A7%8D%E7%A8%8B%E5%BA%A6%E7%AE%97%E6%90%AC%E5%AE%B6%E4%BA%86%23) `492.8K 🔥` `NEW`
1. [美国军事介入台海能力持续衰退](https://s.weibo.com/weibo?q=%23%E7%BE%8E%E5%9B%BD%E5%86%9B%E4%BA%8B%E4%BB%8B%E5%85%A5%E5%8F%B0%E6%B5%B7%E8%83%BD%E5%8A%9B%E6%8C%81%E7%BB%AD%E8%A1%B0%E9%80%80%23) `490.8K 🔥` `NEW`
1. [SpaceX特斯拉Anthropic](https://s.weibo.com/weibo?q=%23SpaceX%E7%89%B9%E6%96%AF%E6%8B%89Anthropic%23) `489.6K 🔥` `NEW`
1. [A股2026年最后1个交易日](https://s.weibo.com/weibo?q=%23A%E8%82%A12026%E5%B9%B4%E6%9C%80%E5%90%8E1%E4%B8%AA%E4%BA%A4%E6%98%93%E6%97%A5%23) `488.6K 🔥` `NEW`
1. [杨紫时隔6年再登东方跨年](https://s.weibo.com/weibo?q=%23%E6%9D%A8%E7%B4%AB%E6%97%B6%E9%9A%946%E5%B9%B4%E5%86%8D%E7%99%BB%E4%B8%9C%E6%96%B9%E8%B7%A8%E5%B9%B4%23) `487.4K 🔥` `NEW`
1. [金价700多专柜1000多的原因 (The reason why gold price is more than 700 and counters are more than 1,000)](https://s.weibo.com/weibo?q=%23%E9%87%91%E4%BB%B7700%E5%A4%9A%E4%B8%93%E6%9F%9C1000%E5%A4%9A%E7%9A%84%E5%8E%9F%E5%9B%A0%23) `862.1K 🔥` `+815%`
1. [和千玺一起期待更好的2027](https://s.weibo.com/weibo?q=%23%E5%92%8C%E5%8D%83%E7%8E%BA%E4%B8%80%E8%B5%B7%E6%9C%9F%E5%BE%85%E6%9B%B4%E5%A5%BD%E7%9A%842027%23) `673.0K 🔥` `+355%`
1. [董子健评论区现状](https://s.weibo.com/weibo?q=%23%E8%91%A3%E5%AD%90%E5%81%A5%E8%AF%84%E8%AE%BA%E5%8C%BA%E7%8E%B0%E7%8A%B6%23) `629.3K 🔥` `+422%`
1. [这种后背痛不是肩周炎是心梗](https://s.weibo.com/weibo?q=%23%E8%BF%99%E7%A7%8D%E5%90%8E%E8%83%8C%E7%97%9B%E4%B8%8D%E6%98%AF%E8%82%A9%E5%91%A8%E7%82%8E%E6%98%AF%E5%BF%83%E6%A2%97%23) `599.3K 🔥` `+314%`
1. [许晴快58岁了](https://s.weibo.com/weibo?q=%23%E8%AE%B8%E6%99%B4%E5%BF%AB58%E5%B2%81%E4%BA%86%23) `551.0K 🔥` `+476%`
1. [发朋友圈忘记屏蔽房东](https://s.weibo.com/weibo?q=%23%E5%8F%91%E6%9C%8B%E5%8F%8B%E5%9C%88%E5%BF%98%E8%AE%B0%E5%B1%8F%E8%94%BD%E6%88%BF%E4%B8%9C%23) `507.2K 🔥` `+451%`
1. [三星堆时间管理中](https://s.weibo.com/weibo?q=%23%E4%B8%89%E6%98%9F%E5%A0%86%E6%97%B6%E9%97%B4%E7%AE%A1%E7%90%86%E4%B8%AD%23) `504.8K 🔥` `+442%`
1. [科技巨头承认破坏性扫描纸质书训练AI](https://s.weibo.com/weibo?q=%23%E7%A7%91%E6%8A%80%E5%B7%A8%E5%A4%B4%E6%89%BF%E8%AE%A4%E7%A0%B4%E5%9D%8F%E6%80%A7%E6%89%AB%E6%8F%8F%E7%BA%B8%E8%B4%A8%E4%B9%A6%E8%AE%AD%E7%BB%83AI%23) `504.6K 🔥` `+281%`
1. [2027新国补来了](https://s.weibo.com/weibo?q=%232027%E6%96%B0%E5%9B%BD%E8%A1%A5%E6%9D%A5%E4%BA%86%23) `501.3K 🔥` `+463%`
1. [宫百万已玩上新玩具活泼不少 (Gong Wanwan is already playing with new toys and is much more lively)](https://s.weibo.com/weibo?q=%23%E5%AE%AB%E7%99%BE%E4%B8%87%E5%B7%B2%E7%8E%A9%E4%B8%8A%E6%96%B0%E7%8E%A9%E5%85%B7%E6%B4%BB%E6%B3%BC%E4%B8%8D%E5%B0%91%23) `499.1K 🔥` `+439%`
1. [现在就出发 (Let's go now)](https://s.weibo.com/weibo?q=%23%E7%8E%B0%E5%9C%A8%E5%B0%B1%E5%87%BA%E5%8F%91%23) `494.2K 🔥` `+97%`
1. [刘宇宁男人最好的医美](https://s.weibo.com/weibo?q=%23%E5%88%98%E5%AE%87%E5%AE%81%E7%94%B7%E4%BA%BA%E6%9C%80%E5%A5%BD%E7%9A%84%E5%8C%BB%E7%BE%8E%23) `486.1K 🔥` `+430%`

Updated at 2026-12-31 10:23:58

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
