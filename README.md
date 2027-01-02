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

1. [伊朗回应最高领袖遇害传言](https://s.weibo.com/weibo?q=%23%E4%BC%8A%E6%9C%97%E5%9B%9E%E5%BA%94%E6%9C%80%E9%AB%98%E9%A2%86%E8%A2%96%E9%81%87%E5%AE%B3%E4%BC%A0%E8%A8%80%23) `1.6M 🔥` `NEW`
1. [杨阳洋每个月生活费3500](https://s.weibo.com/weibo?q=%23%E6%9D%A8%E9%98%B3%E6%B4%8B%E6%AF%8F%E4%B8%AA%E6%9C%88%E7%94%9F%E6%B4%BB%E8%B4%B93500%23) `940.2K 🔥` `NEW`
1. [元旦假期出行火热](https://s.weibo.com/weibo?q=%23%E5%85%83%E6%97%A6%E5%81%87%E6%9C%9F%E5%87%BA%E8%A1%8C%E7%81%AB%E7%83%AD%23) `746.8K 🔥` `NEW`
1. [曝王励勤任乒羽中心主任](https://s.weibo.com/weibo?q=%23%E6%9B%9D%E7%8E%8B%E5%8A%B1%E5%8B%A4%E4%BB%BB%E4%B9%92%E7%BE%BD%E4%B8%AD%E5%BF%83%E4%B8%BB%E4%BB%BB%23) `401.0K 🔥` `NEW`
1. [伊朗晒出红布遮面的神秘大杀器](https://s.weibo.com/weibo?q=%23%E4%BC%8A%E6%9C%97%E6%99%92%E5%87%BA%E7%BA%A2%E5%B8%83%E9%81%AE%E9%9D%A2%E7%9A%84%E7%A5%9E%E7%A7%98%E5%A4%A7%E6%9D%80%E5%99%A8%23) `367.0K 🔥` `NEW`
1. [南京公安刑侦局回应南大碎尸案](https://s.weibo.com/weibo?q=%23%E5%8D%97%E4%BA%AC%E5%85%AC%E5%AE%89%E5%88%91%E4%BE%A6%E5%B1%80%E5%9B%9E%E5%BA%94%E5%8D%97%E5%A4%A7%E7%A2%8E%E5%B0%B8%E6%A1%88%23) `365.3K 🔥` `NEW`
1. [美顺与长生](https://s.weibo.com/weibo?q=%23%E7%BE%8E%E9%A1%BA%E4%B8%8E%E9%95%BF%E7%94%9F%23) `359.9K 🔥` `NEW`
1. [沈腾叫张维伊姐夫](https://s.weibo.com/weibo?q=%23%E6%B2%88%E8%85%BE%E5%8F%AB%E5%BC%A0%E7%BB%B4%E4%BC%8A%E5%A7%90%E5%A4%AB%23) `359.5K 🔥` `NEW`
1. [美以袭击致伊朗97死389伤](https://s.weibo.com/weibo?q=%23%E7%BE%8E%E4%BB%A5%E8%A2%AD%E5%87%BB%E8%87%B4%E4%BC%8A%E6%9C%9797%E6%AD%BB389%E4%BC%A4%23) `309.6K 🔥` `NEW`
1. [布莱顿vs曼联](https://s.weibo.com/weibo?q=%23%E5%B8%83%E8%8E%B1%E9%A1%BFvs%E6%9B%BC%E8%81%94%23) `309.3K 🔥` `NEW`
1. [孙俪回应邓超油腻](https://s.weibo.com/weibo?q=%23%E5%AD%99%E4%BF%AA%E5%9B%9E%E5%BA%94%E9%82%93%E8%B6%85%E6%B2%B9%E8%85%BB%23) `309.1K 🔥` `NEW`
1. [曝马丁Somi恋情](https://s.weibo.com/weibo?q=%23%E6%9B%9D%E9%A9%AC%E4%B8%81Somi%E6%81%8B%E6%83%85%23) `308.5K 🔥` `NEW`
1. [李宇春化妆要背着人](https://s.weibo.com/weibo?q=%23%E6%9D%8E%E5%AE%87%E6%98%A5%E5%8C%96%E5%A6%86%E8%A6%81%E8%83%8C%E7%9D%80%E4%BA%BA%23) `308.3K 🔥` `NEW`
1. [南大碎尸案](https://s.weibo.com/weibo?q=%23%E5%8D%97%E5%A4%A7%E7%A2%8E%E5%B0%B8%E6%A1%88%23) `307.8K 🔥` `NEW`
1. [挪威司机把中国女乘客从台阶拎下](https://s.weibo.com/weibo?q=%23%E6%8C%AA%E5%A8%81%E5%8F%B8%E6%9C%BA%E6%8A%8A%E4%B8%AD%E5%9B%BD%E5%A5%B3%E4%B9%98%E5%AE%A2%E4%BB%8E%E5%8F%B0%E9%98%B6%E6%8B%8E%E4%B8%8B%23) `307.2K 🔥` `NEW`
1. [中东媒体称伊朗最高领袖身亡](https://s.weibo.com/weibo?q=%23%E4%B8%AD%E4%B8%9C%E5%AA%92%E4%BD%93%E7%A7%B0%E4%BC%8A%E6%9C%97%E6%9C%80%E9%AB%98%E9%A2%86%E8%A2%96%E8%BA%AB%E4%BA%A1%23) `306.4K 🔥` `NEW`
1. [程潇身材状态原来这么绝](https://s.weibo.com/weibo?q=%23%E7%A8%8B%E6%BD%87%E8%BA%AB%E6%9D%90%E7%8A%B6%E6%80%81%E5%8E%9F%E6%9D%A5%E8%BF%99%E4%B9%88%E7%BB%9D%23) `305.7K 🔥` `NEW`
1. [羊年央视春晚彩排的明星](https://s.weibo.com/weibo?q=%23%E7%BE%8A%E5%B9%B4%E5%A4%AE%E8%A7%86%E6%98%A5%E6%99%9A%E5%BD%A9%E6%8E%92%E7%9A%84%E6%98%8E%E6%98%9F%23) `305.6K 🔥` `NEW`
1. [韩路谈理想汽车2026年销量](https://s.weibo.com/weibo?q=%23%E9%9F%A9%E8%B7%AF%E8%B0%88%E7%90%86%E6%83%B3%E6%B1%BD%E8%BD%A62026%E5%B9%B4%E9%94%80%E9%87%8F%23) `304.9K 🔥` `NEW`
1. [伊朗革命卫队总司令发声](https://s.weibo.com/weibo?q=%23%E4%BC%8A%E6%9C%97%E9%9D%A9%E5%91%BD%E5%8D%AB%E9%98%9F%E6%80%BB%E5%8F%B8%E4%BB%A4%E5%8F%91%E5%A3%B0%23) `304.4K 🔥` `NEW`
1. [王鹤棣回应被造谣](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E9%B9%A4%E6%A3%A3%E5%9B%9E%E5%BA%94%E8%A2%AB%E9%80%A0%E8%B0%A3%23) `304.0K 🔥` `NEW`
1. [文王回应被指辱女](https://s.weibo.com/weibo?q=%23%E6%96%87%E7%8E%8B%E5%9B%9E%E5%BA%94%E8%A2%AB%E6%8C%87%E8%BE%B1%E5%A5%B3%23) `303.8K 🔥` `NEW`
1. [海南一中学校徽用北美洲地图引争议](https://s.weibo.com/weibo?q=%23%E6%B5%B7%E5%8D%97%E4%B8%80%E4%B8%AD%E5%AD%A6%E6%A0%A1%E5%BE%BD%E7%94%A8%E5%8C%97%E7%BE%8E%E6%B4%B2%E5%9C%B0%E5%9B%BE%E5%BC%95%E4%BA%89%E8%AE%AE%23) `303.4K 🔥` `NEW`
1. [特朗普将宣布胜利并撤军](https://s.weibo.com/weibo?q=%23%E7%89%B9%E6%9C%97%E6%99%AE%E5%B0%86%E5%AE%A3%E5%B8%83%E8%83%9C%E5%88%A9%E5%B9%B6%E6%92%A4%E5%86%9B%23) `302.7K 🔥` `NEW`
1. [许飞说青稚跳得太那个了](https://s.weibo.com/weibo?q=%23%E8%AE%B8%E9%A3%9E%E8%AF%B4%E9%9D%92%E7%A8%9A%E8%B7%B3%E5%BE%97%E5%A4%AA%E9%82%A3%E4%B8%AA%E4%BA%86%23) `302.5K 🔥` `NEW`
1. [李宇春说倪妮吃芒果吃出了鸡腿的感觉](https://s.weibo.com/weibo?q=%23%E6%9D%8E%E5%AE%87%E6%98%A5%E8%AF%B4%E5%80%AA%E5%A6%AE%E5%90%83%E8%8A%92%E6%9E%9C%E5%90%83%E5%87%BA%E4%BA%86%E9%B8%A1%E8%85%BF%E7%9A%84%E6%84%9F%E8%A7%89%23) `301.9K 🔥` `NEW`
1. [南大碎尸案30年的真相不必急于一时](https://s.weibo.com/weibo?q=%23%E5%8D%97%E5%A4%A7%E7%A2%8E%E5%B0%B8%E6%A1%8830%E5%B9%B4%E7%9A%84%E7%9C%9F%E7%9B%B8%E4%B8%8D%E5%BF%85%E6%80%A5%E4%BA%8E%E4%B8%80%E6%97%B6%23) `301.3K 🔥` `NEW`
1. [医生回应女子自称28年没睡过觉](https://s.weibo.com/weibo?q=%23%E5%8C%BB%E7%94%9F%E5%9B%9E%E5%BA%94%E5%A5%B3%E5%AD%90%E8%87%AA%E7%A7%B028%E5%B9%B4%E6%B2%A1%E7%9D%A1%E8%BF%87%E8%A7%89%23) `301.1K 🔥` `NEW`
1. [李艺彤 黄婷婷](https://s.weibo.com/weibo?q=%23%E6%9D%8E%E8%89%BA%E5%BD%A4%20%E9%BB%84%E5%A9%B7%E5%A9%B7%23) `300.8K 🔥` `NEW`
1. [鸿蒙智行全年交付476762辆](https://s.weibo.com/weibo?q=%23%E9%B8%BF%E8%92%99%E6%99%BA%E8%A1%8C%E5%85%A8%E5%B9%B4%E4%BA%A4%E4%BB%98476762%E8%BE%86%23) `298.8K 🔥` `NEW`
1. [KPL](https://s.weibo.com/weibo?q=%23KPL%23) `298.1K 🔥` `NEW`
1. [AG战胜JDG](https://s.weibo.com/weibo?q=%23AG%E6%88%98%E8%83%9CJDG%23) `297.1K 🔥` `NEW`
1. [南大碎尸案死者母亲靠干活疲劳入睡](https://s.weibo.com/weibo?q=%23%E5%8D%97%E5%A4%A7%E7%A2%8E%E5%B0%B8%E6%A1%88%E6%AD%BB%E8%80%85%E6%AF%8D%E4%BA%B2%E9%9D%A0%E5%B9%B2%E6%B4%BB%E7%96%B2%E5%8A%B3%E5%85%A5%E7%9D%A1%23) `234.3K 🔥` `NEW`
1. [挪威公交司机拒载中国游客后续](https://s.weibo.com/weibo?q=%23%E6%8C%AA%E5%A8%81%E5%85%AC%E4%BA%A4%E5%8F%B8%E6%9C%BA%E6%8B%92%E8%BD%BD%E4%B8%AD%E5%9B%BD%E6%B8%B8%E5%AE%A2%E5%90%8E%E7%BB%AD%23) `226.5K 🔥` `NEW`
1. [D社把平井桃认成朴宝英](https://s.weibo.com/weibo?q=%23D%E7%A4%BE%E6%8A%8A%E5%B9%B3%E4%BA%95%E6%A1%83%E8%AE%A4%E6%88%90%E6%9C%B4%E5%AE%9D%E8%8B%B1%23) `221.5K 🔥` `NEW`
1. [赵一鸣门店420万营业额能剩多少](https://s.weibo.com/weibo?q=%23%E8%B5%B5%E4%B8%80%E9%B8%A3%E9%97%A8%E5%BA%97420%E4%B8%87%E8%90%A5%E4%B8%9A%E9%A2%9D%E8%83%BD%E5%89%A9%E5%A4%9A%E5%B0%91%23) `219.4K 🔥` `NEW`
1. [维嘉给白小纯加了蝴蝶结](https://s.weibo.com/weibo?q=%23%E7%BB%B4%E5%98%89%E7%BB%99%E7%99%BD%E5%B0%8F%E7%BA%AF%E5%8A%A0%E4%BA%86%E8%9D%B4%E8%9D%B6%E7%BB%93%23) `214.4K 🔥` `NEW`
1. [高迪让大美跟段旭桐好好处](https://s.weibo.com/weibo?q=%23%E9%AB%98%E8%BF%AA%E8%AE%A9%E5%A4%A7%E7%BE%8E%E8%B7%9F%E6%AE%B5%E6%97%AD%E6%A1%90%E5%A5%BD%E5%A5%BD%E5%A4%84%23) `210.4K 🔥` `NEW`
1. [多架飞阿联酋航班挂出7700紧急代码](https://s.weibo.com/weibo?q=%23%E5%A4%9A%E6%9E%B6%E9%A3%9E%E9%98%BF%E8%81%94%E9%85%8B%E8%88%AA%E7%8F%AD%E6%8C%82%E5%87%BA7700%E7%B4%A7%E6%80%A5%E4%BB%A3%E7%A0%81%23) `207.0K 🔥` `NEW`
1. [美顺与长生王鸥上线](https://s.weibo.com/weibo?q=%23%E7%BE%8E%E9%A1%BA%E4%B8%8E%E9%95%BF%E7%94%9F%E7%8E%8B%E9%B8%A5%E4%B8%8A%E7%BA%BF%23) `206.8K 🔥` `NEW`
1. [宋亚轩刘耀文黏成啥了](https://s.weibo.com/weibo?q=%23%E5%AE%8B%E4%BA%9A%E8%BD%A9%E5%88%98%E8%80%80%E6%96%87%E9%BB%8F%E6%88%90%E5%95%A5%E4%BA%86%23) `206.7K 🔥` `NEW`
1. [何超莲跨年聚餐的美食都是她自己做的](https://s.weibo.com/weibo?q=%23%E4%BD%95%E8%B6%85%E8%8E%B2%E8%B7%A8%E5%B9%B4%E8%81%9A%E9%A4%90%E7%9A%84%E7%BE%8E%E9%A3%9F%E9%83%BD%E6%98%AF%E5%A5%B9%E8%87%AA%E5%B7%B1%E5%81%9A%E7%9A%84%23) `206.7K 🔥` `NEW`
1. [伊朗外长称相信最高领袖安然无恙](https://s.weibo.com/weibo?q=%23%E4%BC%8A%E6%9C%97%E5%A4%96%E9%95%BF%E7%A7%B0%E7%9B%B8%E4%BF%A1%E6%9C%80%E9%AB%98%E9%A2%86%E8%A2%96%E5%AE%89%E7%84%B6%E6%97%A0%E6%81%99%23) `194.1K 🔥` `NEW`
1. [钟薛高回归雪糕降至6.9元](https://s.weibo.com/weibo?q=%23%E9%92%9F%E8%96%9B%E9%AB%98%E5%9B%9E%E5%BD%92%E9%9B%AA%E7%B3%95%E9%99%8D%E8%87%B36.9%E5%85%83%23) `193.5K 🔥` `NEW`
1. [挪威公交公司否认种族歧视](https://s.weibo.com/weibo?q=%23%E6%8C%AA%E5%A8%81%E5%85%AC%E4%BA%A4%E5%85%AC%E5%8F%B8%E5%90%A6%E8%AE%A4%E7%A7%8D%E6%97%8F%E6%AD%A7%E8%A7%86%23) `190.7K 🔥` `NEW`
1. [刘耀文回应家人被骂](https://s.weibo.com/weibo?q=%23%E5%88%98%E8%80%80%E6%96%87%E5%9B%9E%E5%BA%94%E5%AE%B6%E4%BA%BA%E8%A2%AB%E9%AA%82%23) `188.7K 🔥` `NEW`
1. [AI短剧已经对凤凰传奇下手了](https://s.weibo.com/weibo?q=%23AI%E7%9F%AD%E5%89%A7%E5%B7%B2%E7%BB%8F%E5%AF%B9%E5%87%A4%E5%87%B0%E4%BC%A0%E5%A5%87%E4%B8%8B%E6%89%8B%E4%BA%86%23) `186.6K 🔥` `NEW`
1. [Anthropic Sift](https://s.weibo.com/weibo?q=%23Anthropic%20Sift%23) `170.9K 🔥` `NEW`
1. [杨阳洋脖子上好多草莓印](https://s.weibo.com/weibo?q=%23%E6%9D%A8%E9%98%B3%E6%B4%8B%E8%84%96%E5%AD%90%E4%B8%8A%E5%A5%BD%E5%A4%9A%E8%8D%89%E8%8E%93%E5%8D%B0%23) `306.9K 🔥`
1. [新年启新程识谣守清朗](https://s.weibo.com/weibo?q=%23%E6%96%B0%E5%B9%B4%E5%90%AF%E6%96%B0%E7%A8%8B%E8%AF%86%E8%B0%A3%E5%AE%88%E6%B8%85%E6%9C%97%23) `360.3K 🔥` `-27%`
1. [吴宜泽 孙怡](https://s.weibo.com/weibo?q=%23%E5%90%B4%E5%AE%9C%E6%B3%BD%20%E5%AD%99%E6%80%A1%23) `186.5K 🔥` `-38%`

Updated at 2027-01-02 22:25:13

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
