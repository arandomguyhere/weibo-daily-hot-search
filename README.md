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

1. [山东艺考被曝多名考生睫毛被剪掉](https://s.weibo.com/weibo?q=%23%E5%B1%B1%E4%B8%9C%E8%89%BA%E8%80%83%E8%A2%AB%E6%9B%9D%E5%A4%9A%E5%90%8D%E8%80%83%E7%94%9F%E7%9D%AB%E6%AF%9B%E8%A2%AB%E5%89%AA%E6%8E%89%23) `1.1M 🔥` `NEW`
1. [华为星芒降价](https://s.weibo.com/weibo?q=%23%E5%8D%8E%E4%B8%BA%E6%98%9F%E8%8A%92%E9%99%8D%E4%BB%B7%23) `783.6K 🔥` `NEW`
1. [高铁将2分钟水下穿长江](https://s.weibo.com/weibo?q=%23%E9%AB%98%E9%93%81%E5%B0%862%E5%88%86%E9%92%9F%E6%B0%B4%E4%B8%8B%E7%A9%BF%E9%95%BF%E6%B1%9F%23) `609.9K 🔥` `NEW`
1. [马天宇穿王子璇的毛衣](https://s.weibo.com/weibo?q=%23%E9%A9%AC%E5%A4%A9%E5%AE%87%E7%A9%BF%E7%8E%8B%E5%AD%90%E7%92%87%E7%9A%84%E6%AF%9B%E8%A1%A3%23) `600.9K 🔥` `NEW`
1. [美国游客在菲律宾当众割喉大学生](https://s.weibo.com/weibo?q=%23%E7%BE%8E%E5%9B%BD%E6%B8%B8%E5%AE%A2%E5%9C%A8%E8%8F%B2%E5%BE%8B%E5%AE%BE%E5%BD%93%E4%BC%97%E5%89%B2%E5%96%89%E5%A4%A7%E5%AD%A6%E7%94%9F%23) `482.7K 🔥` `NEW`
1. [唐九洲曾被通知不许和某位艺人同台](https://s.weibo.com/weibo?q=%23%E5%94%90%E4%B9%9D%E6%B4%B2%E6%9B%BE%E8%A2%AB%E9%80%9A%E7%9F%A5%E4%B8%8D%E8%AE%B8%E5%92%8C%E6%9F%90%E4%BD%8D%E8%89%BA%E4%BA%BA%E5%90%8C%E5%8F%B0%23) `480.4K 🔥` `NEW`
1. [王一博同款岚图梦想家](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E4%B8%80%E5%8D%9A%E5%90%8C%E6%AC%BE%E5%B2%9A%E5%9B%BE%E6%A2%A6%E6%83%B3%E5%AE%B6%23) `474.6K 🔥` `NEW`
1. [扇巴掌老师被辞是否得当学校发声](https://s.weibo.com/weibo?q=%23%E6%89%87%E5%B7%B4%E6%8E%8C%E8%80%81%E5%B8%88%E8%A2%AB%E8%BE%9E%E6%98%AF%E5%90%A6%E5%BE%97%E5%BD%93%E5%AD%A6%E6%A0%A1%E5%8F%91%E5%A3%B0%23) `474.3K 🔥` `NEW`
1. [连出国上学也能通勤了](https://s.weibo.com/weibo?q=%23%E8%BF%9E%E5%87%BA%E5%9B%BD%E4%B8%8A%E5%AD%A6%E4%B9%9F%E8%83%BD%E9%80%9A%E5%8B%A4%E4%BA%86%23) `462.8K 🔥` `NEW`
1. [湖南卫视跨年演唱会官宣](https://s.weibo.com/weibo?q=%23%E6%B9%96%E5%8D%97%E5%8D%AB%E8%A7%86%E8%B7%A8%E5%B9%B4%E6%BC%94%E5%94%B1%E4%BC%9A%E5%AE%98%E5%AE%A3%23) `457.3K 🔥` `NEW`
1. [体检空腹8小时到底能喝水吗](https://s.weibo.com/weibo?q=%23%E4%BD%93%E6%A3%80%E7%A9%BA%E8%85%B98%E5%B0%8F%E6%97%B6%E5%88%B0%E5%BA%95%E8%83%BD%E5%96%9D%E6%B0%B4%E5%90%97%23) `448.9K 🔥` `NEW`
1. [烟台科技学院](https://s.weibo.com/weibo?q=%23%E7%83%9F%E5%8F%B0%E7%A7%91%E6%8A%80%E5%AD%A6%E9%99%A2%23) `442.1K 🔥` `NEW`
1. [梁杰财死因鉴定公布](https://s.weibo.com/weibo?q=%23%E6%A2%81%E6%9D%B0%E8%B4%A2%E6%AD%BB%E5%9B%A0%E9%89%B4%E5%AE%9A%E5%85%AC%E5%B8%83%23) `429.7K 🔥` `NEW`
1. [特朗普演讲时突然叫外孙女上台](https://s.weibo.com/weibo?q=%23%E7%89%B9%E6%9C%97%E6%99%AE%E6%BC%94%E8%AE%B2%E6%97%B6%E7%AA%81%E7%84%B6%E5%8F%AB%E5%A4%96%E5%AD%99%E5%A5%B3%E4%B8%8A%E5%8F%B0%23) `422.9K 🔥` `NEW`
1. [厉娜 赛级忍人](https://s.weibo.com/weibo?q=%23%E5%8E%89%E5%A8%9C%20%E8%B5%9B%E7%BA%A7%E5%BF%8D%E4%BA%BA%23) `417.4K 🔥` `NEW`
1. [奥巴马发帖不提梁杰财遇害](https://s.weibo.com/weibo?q=%23%E5%A5%A5%E5%B7%B4%E9%A9%AC%E5%8F%91%E5%B8%96%E4%B8%8D%E6%8F%90%E6%A2%81%E6%9D%B0%E8%B4%A2%E9%81%87%E5%AE%B3%23) `410.5K 🔥` `NEW`
1. [刘力扬来这一趟把该骂的全骂了](https://s.weibo.com/weibo?q=%23%E5%88%98%E5%8A%9B%E6%89%AC%E6%9D%A5%E8%BF%99%E4%B8%80%E8%B6%9F%E6%8A%8A%E8%AF%A5%E9%AA%82%E7%9A%84%E5%85%A8%E9%AA%82%E4%BA%86%23) `406.1K 🔥` `NEW`
1. [王俊凯还回内娱吗](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E4%BF%8A%E5%87%AF%E8%BF%98%E5%9B%9E%E5%86%85%E5%A8%B1%E5%90%97%23) `322.7K 🔥` `NEW`
1. [纽约62岁华裔妇女遭入室性侵并杀害](https://s.weibo.com/weibo?q=%23%E7%BA%BD%E7%BA%A662%E5%B2%81%E5%8D%8E%E8%A3%94%E5%A6%87%E5%A5%B3%E9%81%AD%E5%85%A5%E5%AE%A4%E6%80%A7%E4%BE%B5%E5%B9%B6%E6%9D%80%E5%AE%B3%23) `276.7K 🔥` `NEW`
1. [创业板 科创50](https://s.weibo.com/weibo?q=%23%E5%88%9B%E4%B8%9A%E6%9D%BF%20%E7%A7%91%E5%88%9B50%23) `274.6K 🔥` `NEW`
1. [王牌事件厉娜采访的电话录音](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E7%89%8C%E4%BA%8B%E4%BB%B6%E5%8E%89%E5%A8%9C%E9%87%87%E8%AE%BF%E7%9A%84%E7%94%B5%E8%AF%9D%E5%BD%95%E9%9F%B3%23) `269.4K 🔥` `NEW`
1. [33白小纯太敢说了](https://s.weibo.com/weibo?q=%2333%E7%99%BD%E5%B0%8F%E7%BA%AF%E5%A4%AA%E6%95%A2%E8%AF%B4%E4%BA%86%23) `263.9K 🔥` `NEW`
1. [罗翔谈梁杰财被害案](https://s.weibo.com/weibo?q=%23%E7%BD%97%E7%BF%94%E8%B0%88%E6%A2%81%E6%9D%B0%E8%B4%A2%E8%A2%AB%E5%AE%B3%E6%A1%88%23) `258.6K 🔥` `NEW`
1. [刘力扬真是我嘴替](https://s.weibo.com/weibo?q=%23%E5%88%98%E5%8A%9B%E6%89%AC%E7%9C%9F%E6%98%AF%E6%88%91%E5%98%B4%E6%9B%BF%23) `250.5K 🔥` `NEW`
1. [女子长期吃生牛肉排出4米长寄生虫](https://s.weibo.com/weibo?q=%23%E5%A5%B3%E5%AD%90%E9%95%BF%E6%9C%9F%E5%90%83%E7%94%9F%E7%89%9B%E8%82%89%E6%8E%92%E5%87%BA4%E7%B1%B3%E9%95%BF%E5%AF%84%E7%94%9F%E8%99%AB%23) `246.3K 🔥` `NEW`
1. [身体发出异味可能是疾病信号](https://s.weibo.com/weibo?q=%23%E8%BA%AB%E4%BD%93%E5%8F%91%E5%87%BA%E5%BC%82%E5%91%B3%E5%8F%AF%E8%83%BD%E6%98%AF%E7%96%BE%E7%97%85%E4%BF%A1%E5%8F%B7%23) `238.7K 🔥` `NEW`
1. [沈腾演斯内普霍格沃茨教中药](https://s.weibo.com/weibo?q=%23%E6%B2%88%E8%85%BE%E6%BC%94%E6%96%AF%E5%86%85%E6%99%AE%E9%9C%8D%E6%A0%BC%E6%B2%83%E8%8C%A8%E6%95%99%E4%B8%AD%E8%8D%AF%23) `230.6K 🔥` `NEW`
1. [男生追人只买一份早餐室友追着要钱](https://s.weibo.com/weibo?q=%23%E7%94%B7%E7%94%9F%E8%BF%BD%E4%BA%BA%E5%8F%AA%E4%B9%B0%E4%B8%80%E4%BB%BD%E6%97%A9%E9%A4%90%E5%AE%A4%E5%8F%8B%E8%BF%BD%E7%9D%80%E8%A6%81%E9%92%B1%23) `229.3K 🔥` `NEW`
1. [退休前1年漏办4件事养老金晚发](https://s.weibo.com/weibo?q=%23%E9%80%80%E4%BC%91%E5%89%8D1%E5%B9%B4%E6%BC%8F%E5%8A%9E4%E4%BB%B6%E4%BA%8B%E5%85%BB%E8%80%81%E9%87%91%E6%99%9A%E5%8F%91%23) `229.2K 🔥` `NEW`
1. [为什么空调一开热风就有酸臭味](https://s.weibo.com/weibo?q=%23%E4%B8%BA%E4%BB%80%E4%B9%88%E7%A9%BA%E8%B0%83%E4%B8%80%E5%BC%80%E7%83%AD%E9%A3%8E%E5%B0%B1%E6%9C%89%E9%85%B8%E8%87%AD%E5%91%B3%23) `229.1K 🔥` `NEW`
1. [教育局回应盛两碗饭事件](https://s.weibo.com/weibo?q=%23%E6%95%99%E8%82%B2%E5%B1%80%E5%9B%9E%E5%BA%94%E7%9B%9B%E4%B8%A4%E7%A2%97%E9%A5%AD%E4%BA%8B%E4%BB%B6%23) `229.0K 🔥` `NEW`
1. [九尾 白小纯](https://s.weibo.com/weibo?q=%23%E4%B9%9D%E5%B0%BE%20%E7%99%BD%E5%B0%8F%E7%BA%AF%23) `228.8K 🔥` `NEW`
1. [大众36万离职奖只限德国员工](https://s.weibo.com/weibo?q=%23%E5%A4%A7%E4%BC%9736%E4%B8%87%E7%A6%BB%E8%81%8C%E5%A5%96%E5%8F%AA%E9%99%90%E5%BE%B7%E5%9B%BD%E5%91%98%E5%B7%A5%23) `228.8K 🔥` `NEW`
1. [张萌质问马天宇为什么和公司艺人泄密](https://s.weibo.com/weibo?q=%23%E5%BC%A0%E8%90%8C%E8%B4%A8%E9%97%AE%E9%A9%AC%E5%A4%A9%E5%AE%87%E4%B8%BA%E4%BB%80%E4%B9%88%E5%92%8C%E5%85%AC%E5%8F%B8%E8%89%BA%E4%BA%BA%E6%B3%84%E5%AF%86%23) `226.3K 🔥` `NEW`
1. [王安宇手握5部待播作品](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E5%AE%89%E5%AE%87%E6%89%8B%E6%8F%A15%E9%83%A8%E5%BE%85%E6%92%AD%E4%BD%9C%E5%93%81%23) `219.0K 🔥` `NEW`
1. [西安交大车辆被贴举报副教授信件](https://s.weibo.com/weibo?q=%23%E8%A5%BF%E5%AE%89%E4%BA%A4%E5%A4%A7%E8%BD%A6%E8%BE%86%E8%A2%AB%E8%B4%B4%E4%B8%BE%E6%8A%A5%E5%89%AF%E6%95%99%E6%8E%88%E4%BF%A1%E4%BB%B6%23) `216.5K 🔥` `NEW`
1. [公婆默许儿子出轨与对方父母互称亲家](https://s.weibo.com/weibo?q=%23%E5%85%AC%E5%A9%86%E9%BB%98%E8%AE%B8%E5%84%BF%E5%AD%90%E5%87%BA%E8%BD%A8%E4%B8%8E%E5%AF%B9%E6%96%B9%E7%88%B6%E6%AF%8D%E4%BA%92%E7%A7%B0%E4%BA%B2%E5%AE%B6%23) `193.0K 🔥` `NEW`
1. [虞书欣王牌对王牌上班造型](https://s.weibo.com/weibo?q=%23%E8%99%9E%E4%B9%A6%E6%AC%A3%E7%8E%8B%E7%89%8C%E5%AF%B9%E7%8E%8B%E7%89%8C%E4%B8%8A%E7%8F%AD%E9%80%A0%E5%9E%8B%23) `169.0K 🔥` `NEW`
1. [云旗郝熠然](https://s.weibo.com/weibo?q=%23%E4%BA%91%E6%97%97%E9%83%9D%E7%86%A0%E7%84%B6%23) `155.4K 🔥` `NEW`
1. [邱泽许玮宁竟然已经结婚五年了](https://s.weibo.com/weibo?q=%23%E9%82%B1%E6%B3%BD%E8%AE%B8%E7%8E%AE%E5%AE%81%E7%AB%9F%E7%84%B6%E5%B7%B2%E7%BB%8F%E7%BB%93%E5%A9%9A%E4%BA%94%E5%B9%B4%E4%BA%86%23) `154.0K 🔥` `NEW`
1. [烟台科技学院再通报师生互扇巴掌](https://s.weibo.com/weibo?q=%23%E7%83%9F%E5%8F%B0%E7%A7%91%E6%8A%80%E5%AD%A6%E9%99%A2%E5%86%8D%E9%80%9A%E6%8A%A5%E5%B8%88%E7%94%9F%E4%BA%92%E6%89%87%E5%B7%B4%E6%8E%8C%23) `149.7K 🔥` `NEW`
1. [云初令](https://s.weibo.com/weibo?q=%23%E4%BA%91%E5%88%9D%E4%BB%A4%23) `147.5K 🔥` `NEW`
1. [新闻联播镜头下的惠英红](https://s.weibo.com/weibo?q=%23%E6%96%B0%E9%97%BB%E8%81%94%E6%92%AD%E9%95%9C%E5%A4%B4%E4%B8%8B%E7%9A%84%E6%83%A0%E8%8B%B1%E7%BA%A2%23) `143.5K 🔥` `NEW`
1. [虞书欣云初令站内热度24小时内破9000](https://s.weibo.com/weibo?q=%23%E8%99%9E%E4%B9%A6%E6%AC%A3%E4%BA%91%E5%88%9D%E4%BB%A4%E7%AB%99%E5%86%85%E7%83%AD%E5%BA%A624%E5%B0%8F%E6%97%B6%E5%86%85%E7%A0%B49000%23) `143.2K 🔥` `NEW`
1. [GTA6获IGN年度最佳游戏](https://s.weibo.com/weibo?q=%23GTA6%E8%8E%B7IGN%E5%B9%B4%E5%BA%A6%E6%9C%80%E4%BD%B3%E6%B8%B8%E6%88%8F%23) `134.9K 🔥` `NEW`
1. [屋顶韩国人唯一打死的是自己人](https://s.weibo.com/weibo?q=%23%E5%B1%8B%E9%A1%B6%E9%9F%A9%E5%9B%BD%E4%BA%BA%E5%94%AF%E4%B8%80%E6%89%93%E6%AD%BB%E7%9A%84%E6%98%AF%E8%87%AA%E5%B7%B1%E4%BA%BA%23) `132.0K 🔥` `NEW`
1. [丁禹兮联合国总部述职](https://s.weibo.com/weibo?q=%23%E4%B8%81%E7%A6%B9%E5%85%AE%E8%81%94%E5%90%88%E5%9B%BD%E6%80%BB%E9%83%A8%E8%BF%B0%E8%81%8C%23) `130.8K 🔥` `NEW`
1. [iPhone Duo秒变全息投影](https://s.weibo.com/weibo?q=%23iPhone%20Duo%E7%A7%92%E5%8F%98%E5%85%A8%E6%81%AF%E6%8A%95%E5%BD%B1%23) `113.1K 🔥` `NEW`
1. [曝何与丞磊骑摩托车违规](https://s.weibo.com/weibo?q=%23%E6%9B%9D%E4%BD%95%E4%B8%8E%E4%B8%9E%E7%A3%8A%E9%AA%91%E6%91%A9%E6%89%98%E8%BD%A6%E8%BF%9D%E8%A7%84%23) `110.0K 🔥` `NEW`
1. [为什么王一博选了岚图](https://s.weibo.com/weibo?q=%23%E4%B8%BA%E4%BB%80%E4%B9%88%E7%8E%8B%E4%B8%80%E5%8D%9A%E9%80%89%E4%BA%86%E5%B2%9A%E5%9B%BE%23) `109.9K 🔥` `NEW`
1. [孙颖莎混双想搭档单打自己扛](https://s.weibo.com/weibo?q=%23%E5%AD%99%E9%A2%96%E8%8E%8E%E6%B7%B7%E5%8F%8C%E6%83%B3%E6%90%AD%E6%A1%A3%E5%8D%95%E6%89%93%E8%87%AA%E5%B7%B1%E6%89%9B%23) `109.4K 🔥` `NEW`

Updated at 2026-12-10 16:08:04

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
