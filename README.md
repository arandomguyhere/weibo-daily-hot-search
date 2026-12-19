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

1. [警方通报西安赛格商场坠亡事件 (Police report on fatal fall at SEG mall in Xi'an)](https://s.weibo.com/weibo?q=%23%E8%AD%A6%E6%96%B9%E9%80%9A%E6%8A%A5%E8%A5%BF%E5%AE%89%E8%B5%9B%E6%A0%BC%E5%95%86%E5%9C%BA%E5%9D%A0%E4%BA%A1%E4%BA%8B%E4%BB%B6%23) `2.8M 🔥` `NEW`
1. [孩子偷拿12700元买手机家长退费遭拒](https://s.weibo.com/weibo?q=%23%E5%AD%A9%E5%AD%90%E5%81%B7%E6%8B%BF12700%E5%85%83%E4%B9%B0%E6%89%8B%E6%9C%BA%E5%AE%B6%E9%95%BF%E9%80%80%E8%B4%B9%E9%81%AD%E6%8B%92%23) `1.1M 🔥` `NEW`
1. [中国在G20发出强音](https://s.weibo.com/weibo?q=%23%E4%B8%AD%E5%9B%BD%E5%9C%A8G20%E5%8F%91%E5%87%BA%E5%BC%BA%E9%9F%B3%23) `866.8K 🔥` `NEW`
1. [云南白药气血康热爱回响共声之夜](https://s.weibo.com/weibo?q=%23%E4%BA%91%E5%8D%97%E7%99%BD%E8%8D%AF%E6%B0%94%E8%A1%80%E5%BA%B7%E7%83%AD%E7%88%B1%E5%9B%9E%E5%93%8D%E5%85%B1%E5%A3%B0%E4%B9%8B%E5%A4%9C%23) `859.8K 🔥` `NEW`
1. [唐艺昕瘦成这样了礼服还勒](https://s.weibo.com/weibo?q=%23%E5%94%90%E8%89%BA%E6%98%95%E7%98%A6%E6%88%90%E8%BF%99%E6%A0%B7%E4%BA%86%E7%A4%BC%E6%9C%8D%E8%BF%98%E5%8B%92%23) `837.8K 🔥` `NEW`
1. [奶奶床上铺了32层床单](https://s.weibo.com/weibo?q=%23%E5%A5%B6%E5%A5%B6%E5%BA%8A%E4%B8%8A%E9%93%BA%E4%BA%8632%E5%B1%82%E5%BA%8A%E5%8D%95%23) `726.9K 🔥` `NEW`
1. [青稚直播规定](https://s.weibo.com/weibo?q=%23%E9%9D%92%E7%A8%9A%E7%9B%B4%E6%92%AD%E8%A7%84%E5%AE%9A%23) `661.2K 🔥` `NEW`
1. [蔡司眼镜背后2上镜标配](https://s.weibo.com/weibo?q=%23%E8%94%A1%E5%8F%B8%E7%9C%BC%E9%95%9C%E8%83%8C%E5%90%8E2%E4%B8%8A%E9%95%9C%E6%A0%87%E9%85%8D%23) `532.1K 🔥` `NEW`
1. [导师 别让你粉丝骂我](https://s.weibo.com/weibo?q=%23%E5%AF%BC%E5%B8%88%20%E5%88%AB%E8%AE%A9%E4%BD%A0%E7%B2%89%E4%B8%9D%E9%AA%82%E6%88%91%23) `353.8K 🔥` `NEW`
1. [考研英语二](https://s.weibo.com/weibo?q=%23%E8%80%83%E7%A0%94%E8%8B%B1%E8%AF%AD%E4%BA%8C%23) `336.4K 🔥` `NEW`
1. [PEL刺激杯单挑王8强 (PEL Stimulation Cup Singles King Top 8)](https://s.weibo.com/weibo?q=%23PEL%E5%88%BA%E6%BF%80%E6%9D%AF%E5%8D%95%E6%8C%91%E7%8E%8B8%E5%BC%BA%23) `331.0K 🔥` `NEW`
1. [新聊斋陆判睁眼太聊斋了](https://s.weibo.com/weibo?q=%23%E6%96%B0%E8%81%8A%E6%96%8B%E9%99%86%E5%88%A4%E7%9D%81%E7%9C%BC%E5%A4%AA%E8%81%8A%E6%96%8B%E4%BA%86%23) `327.2K 🔥` `NEW`
1. [白小纯下去吧不打了](https://s.weibo.com/weibo?q=%23%E7%99%BD%E5%B0%8F%E7%BA%AF%E4%B8%8B%E5%8E%BB%E5%90%A7%E4%B8%8D%E6%89%93%E4%BA%86%23) `326.8K 🔥` `NEW`
1. [王楚然丞磊否认恋情](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E6%A5%9A%E7%84%B6%E4%B8%9E%E7%A3%8A%E5%90%A6%E8%AE%A4%E6%81%8B%E6%83%85%23) `325.2K 🔥` `NEW`
1. [法医刘良称近一年来处于抑郁状态](https://s.weibo.com/weibo?q=%23%E6%B3%95%E5%8C%BB%E5%88%98%E8%89%AF%E7%A7%B0%E8%BF%91%E4%B8%80%E5%B9%B4%E6%9D%A5%E5%A4%84%E4%BA%8E%E6%8A%91%E9%83%81%E7%8A%B6%E6%80%81%23) `324.1K 🔥` `NEW`
1. [考研英语一](https://s.weibo.com/weibo?q=%23%E8%80%83%E7%A0%94%E8%8B%B1%E8%AF%AD%E4%B8%80%23) `322.4K 🔥` `NEW`
1. [刘宪华发微博全是拼音](https://s.weibo.com/weibo?q=%23%E5%88%98%E5%AE%AA%E5%8D%8E%E5%8F%91%E5%BE%AE%E5%8D%9A%E5%85%A8%E6%98%AF%E6%8B%BC%E9%9F%B3%23) `320.8K 🔥` `NEW`
1. [被青稚白小纯粉丝全说中了](https://s.weibo.com/weibo?q=%23%E8%A2%AB%E9%9D%92%E7%A8%9A%E7%99%BD%E5%B0%8F%E7%BA%AF%E7%B2%89%E4%B8%9D%E5%85%A8%E8%AF%B4%E4%B8%AD%E4%BA%86%23) `320.6K 🔥` `NEW`
1. [宋亚轩刘耀文又去滑雪了](https://s.weibo.com/weibo?q=%23%E5%AE%8B%E4%BA%9A%E8%BD%A9%E5%88%98%E8%80%80%E6%96%87%E5%8F%88%E5%8E%BB%E6%BB%91%E9%9B%AA%E4%BA%86%23) `319.4K 🔥` `NEW`
1. [男子签1321万补偿协议反获刑](https://s.weibo.com/weibo?q=%23%E7%94%B7%E5%AD%90%E7%AD%BE1321%E4%B8%87%E8%A1%A5%E5%81%BF%E5%8D%8F%E8%AE%AE%E5%8F%8D%E8%8E%B7%E5%88%91%23) `312.9K 🔥` `NEW`
1. [特朗普涉华最新表态 (Trump’s latest statements on China)](https://s.weibo.com/weibo?q=%23%E7%89%B9%E6%9C%97%E6%99%AE%E6%B6%89%E5%8D%8E%E6%9C%80%E6%96%B0%E8%A1%A8%E6%80%81%23) `309.5K 🔥` `NEW`
1. [马斯克称对中国怀有极大敬意](https://s.weibo.com/weibo?q=%23%E9%A9%AC%E6%96%AF%E5%85%8B%E7%A7%B0%E5%AF%B9%E4%B8%AD%E5%9B%BD%E6%80%80%E6%9C%89%E6%9E%81%E5%A4%A7%E6%95%AC%E6%84%8F%23) `308.0K 🔥` `NEW`
1. [格力高管直播上演神级救场](https://s.weibo.com/weibo?q=%23%E6%A0%BC%E5%8A%9B%E9%AB%98%E7%AE%A1%E7%9B%B4%E6%92%AD%E4%B8%8A%E6%BC%94%E7%A5%9E%E7%BA%A7%E6%95%91%E5%9C%BA%23) `298.7K 🔥` `NEW`
1. [原来男女肠道有很多信息差](https://s.weibo.com/weibo?q=%23%E5%8E%9F%E6%9D%A5%E7%94%B7%E5%A5%B3%E8%82%A0%E9%81%93%E6%9C%89%E5%BE%88%E5%A4%9A%E4%BF%A1%E6%81%AF%E5%B7%AE%23) `296.3K 🔥` `NEW`
1. [原来通勤真的会把人耗光](https://s.weibo.com/weibo?q=%23%E5%8E%9F%E6%9D%A5%E9%80%9A%E5%8B%A4%E7%9C%9F%E7%9A%84%E4%BC%9A%E6%8A%8A%E4%BA%BA%E8%80%97%E5%85%89%23) `292.3K 🔥` `NEW`
1. [王楚然 丞磊](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E6%A5%9A%E7%84%B6%20%E4%B8%9E%E7%A3%8A%23) `271.0K 🔥` `NEW`
1. [章莹颖父亲想再次赴美](https://s.weibo.com/weibo?q=%23%E7%AB%A0%E8%8E%B9%E9%A2%96%E7%88%B6%E4%BA%B2%E6%83%B3%E5%86%8D%E6%AC%A1%E8%B5%B4%E7%BE%8E%23) `269.9K 🔥` `NEW`
1. [龙丹妮回应张萌](https://s.weibo.com/weibo?q=%23%E9%BE%99%E4%B8%B9%E5%A6%AE%E5%9B%9E%E5%BA%94%E5%BC%A0%E8%90%8C%23) `265.2K 🔥` `NEW`
1. [交出重农爱农强农优异答卷](https://s.weibo.com/weibo?q=%23%E4%BA%A4%E5%87%BA%E9%87%8D%E5%86%9C%E7%88%B1%E5%86%9C%E5%BC%BA%E5%86%9C%E4%BC%98%E5%BC%82%E7%AD%94%E5%8D%B7%23) `262.9K 🔥` `NEW`
1. [上海女生说有房月生活费3000够](https://s.weibo.com/weibo?q=%23%E4%B8%8A%E6%B5%B7%E5%A5%B3%E7%94%9F%E8%AF%B4%E6%9C%89%E6%88%BF%E6%9C%88%E7%94%9F%E6%B4%BB%E8%B4%B93000%E5%A4%9F%23) `258.4K 🔥` `NEW`
1. [考研政治答案 (Postgraduate Entrance Examination Politics Answers)](https://s.weibo.com/weibo?q=%23%E8%80%83%E7%A0%94%E6%94%BF%E6%B2%BB%E7%AD%94%E6%A1%88%23) `254.9K 🔥` `NEW`
1. [虞书欣飞机晚点爸爸一直都在等她吃饭](https://s.weibo.com/weibo?q=%23%E8%99%9E%E4%B9%A6%E6%AC%A3%E9%A3%9E%E6%9C%BA%E6%99%9A%E7%82%B9%E7%88%B8%E7%88%B8%E4%B8%80%E7%9B%B4%E9%83%BD%E5%9C%A8%E7%AD%89%E5%A5%B9%E5%90%83%E9%A5%AD%23) `254.2K 🔥` `NEW`
1. [英语一 难过专八](https://s.weibo.com/weibo?q=%23%E8%8B%B1%E8%AF%AD%E4%B8%80%20%E9%9A%BE%E8%BF%87%E4%B8%93%E5%85%AB%23) `243.5K 🔥` `NEW`
1. [两个6寸披萨只有12寸一半](https://s.weibo.com/weibo?q=%23%E4%B8%A4%E4%B8%AA6%E5%AF%B8%E6%8A%AB%E8%90%A8%E5%8F%AA%E6%9C%8912%E5%AF%B8%E4%B8%80%E5%8D%8A%23) `232.4K 🔥` `NEW`
1. [40.9%员工自费买AI工具](https://s.weibo.com/weibo?q=%2340.9%25%E5%91%98%E5%B7%A5%E8%87%AA%E8%B4%B9%E4%B9%B0AI%E5%B7%A5%E5%85%B7%23) `224.4K 🔥` `NEW`
1. [爬火山口坠亡男子坠落前双手紧扒岩壁](https://s.weibo.com/weibo?q=%23%E7%88%AC%E7%81%AB%E5%B1%B1%E5%8F%A3%E5%9D%A0%E4%BA%A1%E7%94%B7%E5%AD%90%E5%9D%A0%E8%90%BD%E5%89%8D%E5%8F%8C%E6%89%8B%E7%B4%A7%E6%89%92%E5%B2%A9%E5%A3%81%23) `219.9K 🔥` `NEW`
1. [霍启山娜然婚后首次现身](https://s.weibo.com/weibo?q=%23%E9%9C%8D%E5%90%AF%E5%B1%B1%E5%A8%9C%E7%84%B6%E5%A9%9A%E5%90%8E%E9%A6%96%E6%AC%A1%E7%8E%B0%E8%BA%AB%23) `219.2K 🔥` `NEW`
1. [刘德华老婆朱丽倩家世](https://s.weibo.com/weibo?q=%23%E5%88%98%E5%BE%B7%E5%8D%8E%E8%80%81%E5%A9%86%E6%9C%B1%E4%B8%BD%E5%80%A9%E5%AE%B6%E4%B8%96%23) `210.0K 🔥` `NEW`
1. [考研英语结束晓艳老师发文](https://s.weibo.com/weibo?q=%23%E8%80%83%E7%A0%94%E8%8B%B1%E8%AF%AD%E7%BB%93%E6%9D%9F%E6%99%93%E8%89%B3%E8%80%81%E5%B8%88%E5%8F%91%E6%96%87%23) `207.6K 🔥` `NEW`
1. [骄阳似我一晚拿了4个奖](https://s.weibo.com/weibo?q=%23%E9%AA%84%E9%98%B3%E4%BC%BC%E6%88%91%E4%B8%80%E6%99%9A%E6%8B%BF%E4%BA%864%E4%B8%AA%E5%A5%96%23) `204.5K 🔥` `NEW`
1. [曝谭松韵座位旁边不是刘学义 (It was revealed that Liu Xueyi was not sitting next to Tan Songyun)](https://s.weibo.com/weibo?q=%23%E6%9B%9D%E8%B0%AD%E6%9D%BE%E9%9F%B5%E5%BA%A7%E4%BD%8D%E6%97%81%E8%BE%B9%E4%B8%8D%E6%98%AF%E5%88%98%E5%AD%A6%E4%B9%89%23) `197.6K 🔥` `NEW`
1. [吴青峰删博](https://s.weibo.com/weibo?q=%23%E5%90%B4%E9%9D%92%E5%B3%B0%E5%88%A0%E5%8D%9A%23) `196.2K 🔥` `NEW`
1. [骄阳似我](https://s.weibo.com/weibo?q=%23%E9%AA%84%E9%98%B3%E4%BC%BC%E6%88%91%23) `179.9K 🔥` `NEW`
1. [男朋友说一上来就索取很反感](https://s.weibo.com/weibo?q=%23%E7%94%B7%E6%9C%8B%E5%8F%8B%E8%AF%B4%E4%B8%80%E4%B8%8A%E6%9D%A5%E5%B0%B1%E7%B4%A2%E5%8F%96%E5%BE%88%E5%8F%8D%E6%84%9F%23) `160.3K 🔥` `NEW`
1. [淑元去做拼豆了](https://s.weibo.com/weibo?q=%23%E6%B7%91%E5%85%83%E5%8E%BB%E5%81%9A%E6%8B%BC%E8%B1%86%E4%BA%86%23) `146.5K 🔥` `NEW`
1. [让尊界事件成为中国汽车向上支点](https://s.weibo.com/weibo?q=%23%E8%AE%A9%E5%B0%8A%E7%95%8C%E4%BA%8B%E4%BB%B6%E6%88%90%E4%B8%BA%E4%B8%AD%E5%9B%BD%E6%B1%BD%E8%BD%A6%E5%90%91%E4%B8%8A%E6%94%AF%E7%82%B9%23) `146.4K 🔥` `NEW`
1. [刘宇宁铁证座谈会](https://s.weibo.com/weibo?q=%23%E5%88%98%E5%AE%87%E5%AE%81%E9%93%81%E8%AF%81%E5%BA%A7%E8%B0%88%E4%BC%9A%23) `146.0K 🔥` `NEW`
1. [石宇奇2比1逆转机器人](https://s.weibo.com/weibo?q=%23%E7%9F%B3%E5%AE%87%E5%A5%872%E6%AF%941%E9%80%86%E8%BD%AC%E6%9C%BA%E5%99%A8%E4%BA%BA%23) `145.4K 🔥` `NEW`
1. [中国俄罗斯投弃权票](https://s.weibo.com/weibo?q=%23%E4%B8%AD%E5%9B%BD%E4%BF%84%E7%BD%97%E6%96%AF%E6%8A%95%E5%BC%83%E6%9D%83%E7%A5%A8%23) `145.3K 🔥` `NEW`
1. [刘德华公开结婚日期](https://s.weibo.com/weibo?q=%23%E5%88%98%E5%BE%B7%E5%8D%8E%E5%85%AC%E5%BC%80%E7%BB%93%E5%A9%9A%E6%97%A5%E6%9C%9F%23) `304.1K 🔥` `-66%`
1. [考研政治](https://s.weibo.com/weibo?q=%23%E8%80%83%E7%A0%94%E6%94%BF%E6%B2%BB%23) `151.4K 🔥` `-69%`
1. [王鹤棣亲自打假做手术](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E9%B9%A4%E6%A3%A3%E4%BA%B2%E8%87%AA%E6%89%93%E5%81%87%E5%81%9A%E6%89%8B%E6%9C%AF%23) `145.4K 🔥` `-82%`

Updated at 2026-12-19 21:00:59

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
