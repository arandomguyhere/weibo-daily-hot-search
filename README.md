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

1. [那威去世](https://s.weibo.com/weibo?q=%23%E9%82%A3%E5%A8%81%E5%8E%BB%E4%B8%96%23) `1.2M 🔥` `NEW`
1. [金正恩逛天津提走一袋特产麻花](https://s.weibo.com/weibo?q=%23%E9%87%91%E6%AD%A3%E6%81%A9%E9%80%9B%E5%A4%A9%E6%B4%A5%E6%8F%90%E8%B5%B0%E4%B8%80%E8%A2%8B%E7%89%B9%E4%BA%A7%E9%BA%BB%E8%8A%B1%23) `839.2K 🔥` `NEW`
1. [6图看中老铁路5年成绩单](https://s.weibo.com/weibo?q=%236%E5%9B%BE%E7%9C%8B%E4%B8%AD%E8%80%81%E9%93%81%E8%B7%AF5%E5%B9%B4%E6%88%90%E7%BB%A9%E5%8D%95%23) `665.1K 🔥` `NEW`
1. [承重800公斤电梯被1.5吨景观石压沉](https://s.weibo.com/weibo?q=%23%E6%89%BF%E9%87%8D800%E5%85%AC%E6%96%A4%E7%94%B5%E6%A2%AF%E8%A2%AB1.5%E5%90%A8%E6%99%AF%E8%A7%82%E7%9F%B3%E5%8E%8B%E6%B2%89%23) `544.0K 🔥` `NEW`
1. [华为正式员工月薪多少](https://s.weibo.com/weibo?q=%23%E5%8D%8E%E4%B8%BA%E6%AD%A3%E5%BC%8F%E5%91%98%E5%B7%A5%E6%9C%88%E8%96%AA%E5%A4%9A%E5%B0%91%23) `469.6K 🔥` `NEW`
1. [后会友期把TJB战绩挡住了](https://s.weibo.com/weibo?q=%23%E5%90%8E%E4%BC%9A%E5%8F%8B%E6%9C%9F%E6%8A%8ATJB%E6%88%98%E7%BB%A9%E6%8C%A1%E4%BD%8F%E4%BA%86%23) `305.3K 🔥` `NEW`
1. [颜宁团队Nature论文被指篡改数据](https://s.weibo.com/weibo?q=%23%E9%A2%9C%E5%AE%81%E5%9B%A2%E9%98%9FNature%E8%AE%BA%E6%96%87%E8%A2%AB%E6%8C%87%E7%AF%A1%E6%94%B9%E6%95%B0%E6%8D%AE%23) `304.9K 🔥` `NEW`
1. [后会友期 伟大的中医](https://s.weibo.com/weibo?q=%23%E5%90%8E%E4%BC%9A%E5%8F%8B%E6%9C%9F%20%E4%BC%9F%E5%A4%A7%E7%9A%84%E4%B8%AD%E5%8C%BB%23) `300.2K 🔥` `NEW`
1. [法润青春宪在启程](https://s.weibo.com/weibo?q=%23%E6%B3%95%E6%B6%A6%E9%9D%92%E6%98%A5%E5%AE%AA%E5%9C%A8%E5%90%AF%E7%A8%8B%23) `296.5K 🔥` `NEW`
1. [GTA6把台湾地区旗帜混进主权国家](https://s.weibo.com/weibo?q=%23GTA6%E6%8A%8A%E5%8F%B0%E6%B9%BE%E5%9C%B0%E5%8C%BA%E6%97%97%E5%B8%9C%E6%B7%B7%E8%BF%9B%E4%B8%BB%E6%9D%83%E5%9B%BD%E5%AE%B6%23) `290.7K 🔥` `NEW`
1. [花海发怒了](https://s.weibo.com/weibo?q=%23%E8%8A%B1%E6%B5%B7%E5%8F%91%E6%80%92%E4%BA%86%23) `287.5K 🔥` `NEW`
1. [文吉儿 打码](https://s.weibo.com/weibo?q=%23%E6%96%87%E5%90%89%E5%84%BF%20%E6%89%93%E7%A0%81%23) `285.9K 🔥` `NEW`
1. [许飞最大的心结是王牌事件](https://s.weibo.com/weibo?q=%23%E8%AE%B8%E9%A3%9E%E6%9C%80%E5%A4%A7%E7%9A%84%E5%BF%83%E7%BB%93%E6%98%AF%E7%8E%8B%E7%89%8C%E4%BA%8B%E4%BB%B6%23) `281.1K 🔥` `NEW`
1. [马天宇你是懂粉丝想看什么的](https://s.weibo.com/weibo?q=%23%E9%A9%AC%E5%A4%A9%E5%AE%87%E4%BD%A0%E6%98%AF%E6%87%82%E7%B2%89%E4%B8%9D%E6%83%B3%E7%9C%8B%E4%BB%80%E4%B9%88%E7%9A%84%23) `276.9K 🔥` `NEW`
1. [GTA6被曝涉台错误标识](https://s.weibo.com/weibo?q=%23GTA6%E8%A2%AB%E6%9B%9D%E6%B6%89%E5%8F%B0%E9%94%99%E8%AF%AF%E6%A0%87%E8%AF%86%23) `273.9K 🔥` `NEW`
1. [小城良方收视热度获认证](https://s.weibo.com/weibo?q=%23%E5%B0%8F%E5%9F%8E%E8%89%AF%E6%96%B9%E6%94%B6%E8%A7%86%E7%83%AD%E5%BA%A6%E8%8E%B7%E8%AE%A4%E8%AF%81%23) `269.2K 🔥` `NEW`
1. [刘冲穿搭热议](https://s.weibo.com/weibo?q=%23%E5%88%98%E5%86%B2%E7%A9%BF%E6%90%AD%E7%83%AD%E8%AE%AE%23) `263.8K 🔥` `NEW`
1. [九尾天云访谈](https://s.weibo.com/weibo?q=%23%E4%B9%9D%E5%B0%BE%E5%A4%A9%E4%BA%91%E8%AE%BF%E8%B0%88%23) `262.6K 🔥` `NEW`
1. [金正恩参观乳品公司现场喝牛奶](https://s.weibo.com/weibo?q=%23%E9%87%91%E6%AD%A3%E6%81%A9%E5%8F%82%E8%A7%82%E4%B9%B3%E5%93%81%E5%85%AC%E5%8F%B8%E7%8E%B0%E5%9C%BA%E5%96%9D%E7%89%9B%E5%A5%B6%23) `257.9K 🔥` `NEW`
1. [央视披露中国人形机器兵](https://s.weibo.com/weibo?q=%23%E5%A4%AE%E8%A7%86%E6%8A%AB%E9%9C%B2%E4%B8%AD%E5%9B%BD%E4%BA%BA%E5%BD%A2%E6%9C%BA%E5%99%A8%E5%85%B5%23) `257.9K 🔥` `NEW`
1. [厉娜舆论反转](https://s.weibo.com/weibo?q=%23%E5%8E%89%E5%A8%9C%E8%88%86%E8%AE%BA%E5%8F%8D%E8%BD%AC%23) `257.1K 🔥` `NEW`
1. [芒果对待麦琳和文吉儿的态度](https://s.weibo.com/weibo?q=%23%E8%8A%92%E6%9E%9C%E5%AF%B9%E5%BE%85%E9%BA%A6%E7%90%B3%E5%92%8C%E6%96%87%E5%90%89%E5%84%BF%E7%9A%84%E6%80%81%E5%BA%A6%23) `256.1K 🔥` `NEW`
1. [iPhoneDuo已全面适配微信](https://s.weibo.com/weibo?q=%23iPhoneDuo%E5%B7%B2%E5%85%A8%E9%9D%A2%E9%80%82%E9%85%8D%E5%BE%AE%E4%BF%A1%23) `255.8K 🔥` `NEW`
1. [老人猥亵8岁女童辩称是长辈式关心](https://s.weibo.com/weibo?q=%23%E8%80%81%E4%BA%BA%E7%8C%A5%E4%BA%B58%E5%B2%81%E5%A5%B3%E7%AB%A5%E8%BE%A9%E7%A7%B0%E6%98%AF%E9%95%BF%E8%BE%88%E5%BC%8F%E5%85%B3%E5%BF%83%23) `255.0K 🔥` `NEW`
1. [好险阚清子差点就过上苦日子了](https://s.weibo.com/weibo?q=%23%E5%A5%BD%E9%99%A9%E9%98%9A%E6%B8%85%E5%AD%90%E5%B7%AE%E7%82%B9%E5%B0%B1%E8%BF%87%E4%B8%8A%E8%8B%A6%E6%97%A5%E5%AD%90%E4%BA%86%23) `254.9K 🔥` `NEW`
1. [嘉宾对白小纯态度温差](https://s.weibo.com/weibo?q=%23%E5%98%89%E5%AE%BE%E5%AF%B9%E7%99%BD%E5%B0%8F%E7%BA%AF%E6%80%81%E5%BA%A6%E6%B8%A9%E5%B7%AE%23) `235.0K 🔥` `NEW`
1. [魏晨 大侦探](https://s.weibo.com/weibo?q=%23%E9%AD%8F%E6%99%A8%20%E5%A4%A7%E4%BE%A6%E6%8E%A2%23) `230.5K 🔥` `NEW`
1. [金价或跌至3000美元](https://s.weibo.com/weibo?q=%23%E9%87%91%E4%BB%B7%E6%88%96%E8%B7%8C%E8%87%B33000%E7%BE%8E%E5%85%83%23) `229.7K 🔥` `NEW`
1. [金正恩参观天津港](https://s.weibo.com/weibo?q=%23%E9%87%91%E6%AD%A3%E6%81%A9%E5%8F%82%E8%A7%82%E5%A4%A9%E6%B4%A5%E6%B8%AF%23) `228.4K 🔥` `NEW`
1. [金价卡住了](https://s.weibo.com/weibo?q=%23%E9%87%91%E4%BB%B7%E5%8D%A1%E4%BD%8F%E4%BA%86%23) `227.3K 🔥` `NEW`
1. [2026网络执法成效主题宣传](https://s.weibo.com/weibo?q=%232026%E7%BD%91%E7%BB%9C%E6%89%A7%E6%B3%95%E6%88%90%E6%95%88%E4%B8%BB%E9%A2%98%E5%AE%A3%E4%BC%A0%23) `225.9K 🔥` `NEW`
1. [老婆名牌被冠夫姓我当场改了](https://s.weibo.com/weibo?q=%23%E8%80%81%E5%A9%86%E5%90%8D%E7%89%8C%E8%A2%AB%E5%86%A0%E5%A4%AB%E5%A7%93%E6%88%91%E5%BD%93%E5%9C%BA%E6%94%B9%E4%BA%86%23) `225.3K 🔥` `NEW`
1. [巴菲特语录](https://s.weibo.com/weibo?q=%23%E5%B7%B4%E8%8F%B2%E7%89%B9%E8%AF%AD%E5%BD%95%23) `223.1K 🔥` `NEW`
1. [延长义务教育年限意味着直升高中吗](https://s.weibo.com/weibo?q=%23%E5%BB%B6%E9%95%BF%E4%B9%89%E5%8A%A1%E6%95%99%E8%82%B2%E5%B9%B4%E9%99%90%E6%84%8F%E5%91%B3%E7%9D%80%E7%9B%B4%E5%8D%87%E9%AB%98%E4%B8%AD%E5%90%97%23) `202.8K 🔥` `NEW`
1. [逐玉尖叫之夜C位](https://s.weibo.com/weibo?q=%23%E9%80%90%E7%8E%89%E5%B0%96%E5%8F%AB%E4%B9%8B%E5%A4%9CC%E4%BD%8D%23) `192.1K 🔥` `NEW`
1. [十四五岁打工原来一眼就是小孩](https://s.weibo.com/weibo?q=%23%E5%8D%81%E5%9B%9B%E4%BA%94%E5%B2%81%E6%89%93%E5%B7%A5%E5%8E%9F%E6%9D%A5%E4%B8%80%E7%9C%BC%E5%B0%B1%E6%98%AF%E5%B0%8F%E5%AD%A9%23) `189.5K 🔥` `NEW`
1. [中国人的故事从一顿饭开始](https://s.weibo.com/weibo?q=%23%E4%B8%AD%E5%9B%BD%E4%BA%BA%E7%9A%84%E6%95%85%E4%BA%8B%E4%BB%8E%E4%B8%80%E9%A1%BF%E9%A5%AD%E5%BC%80%E5%A7%8B%23) `184.7K 🔥` `NEW`
1. [朱丹说没钱不能娶李嘉格](https://s.weibo.com/weibo?q=%23%E6%9C%B1%E4%B8%B9%E8%AF%B4%E6%B2%A1%E9%92%B1%E4%B8%8D%E8%83%BD%E5%A8%B6%E6%9D%8E%E5%98%89%E6%A0%BC%23) `181.7K 🔥` `NEW`
1. [曝田曦薇张凌赫尖叫之夜主桌](https://s.weibo.com/weibo?q=%23%E6%9B%9D%E7%94%B0%E6%9B%A6%E8%96%87%E5%BC%A0%E5%87%8C%E8%B5%AB%E5%B0%96%E5%8F%AB%E4%B9%8B%E5%A4%9C%E4%B8%BB%E6%A1%8C%23) `162.0K 🔥` `NEW`
1. [福州6岁男童遭公交车碾压身亡](https://s.weibo.com/weibo?q=%23%E7%A6%8F%E5%B7%9E6%E5%B2%81%E7%94%B7%E7%AB%A5%E9%81%AD%E5%85%AC%E4%BA%A4%E8%BD%A6%E7%A2%BE%E5%8E%8B%E8%BA%AB%E4%BA%A1%23) `154.2K 🔥` `NEW`
1. [这一期的后会友期有多离谱](https://s.weibo.com/weibo?q=%23%E8%BF%99%E4%B8%80%E6%9C%9F%E7%9A%84%E5%90%8E%E4%BC%9A%E5%8F%8B%E6%9C%9F%E6%9C%89%E5%A4%9A%E7%A6%BB%E8%B0%B1%23) `153.9K 🔥` `NEW`
1. [买热泵空调你选国产还是进口](https://s.weibo.com/weibo?q=%23%E4%B9%B0%E7%83%AD%E6%B3%B5%E7%A9%BA%E8%B0%83%E4%BD%A0%E9%80%89%E5%9B%BD%E4%BA%A7%E8%BF%98%E6%98%AF%E8%BF%9B%E5%8F%A3%23) `150.5K 🔥` `NEW`
1. [厉娜回应许飞针灸后爆哭](https://s.weibo.com/weibo?q=%23%E5%8E%89%E5%A8%9C%E5%9B%9E%E5%BA%94%E8%AE%B8%E9%A3%9E%E9%92%88%E7%81%B8%E5%90%8E%E7%88%86%E5%93%AD%23) `149.7K 🔥` `NEW`
1. [孙俪分享去黑头护肤技巧](https://s.weibo.com/weibo?q=%23%E5%AD%99%E4%BF%AA%E5%88%86%E4%BA%AB%E5%8E%BB%E9%BB%91%E5%A4%B4%E6%8A%A4%E8%82%A4%E6%8A%80%E5%B7%A7%23) `148.1K 🔥` `NEW`
1. [谢娜如果去实拍是有底片的](https://s.weibo.com/weibo?q=%23%E8%B0%A2%E5%A8%9C%E5%A6%82%E6%9E%9C%E5%8E%BB%E5%AE%9E%E6%8B%8D%E6%98%AF%E6%9C%89%E5%BA%95%E7%89%87%E7%9A%84%23) `139.3K 🔥` `NEW`
1. [智己全新内饰曝光](https://s.weibo.com/weibo?q=%23%E6%99%BA%E5%B7%B1%E5%85%A8%E6%96%B0%E5%86%85%E9%A5%B0%E6%9B%9D%E5%85%89%23) `130.6K 🔥` `NEW`
1. [医院回应女子术后体内发现手套](https://s.weibo.com/weibo?q=%23%E5%8C%BB%E9%99%A2%E5%9B%9E%E5%BA%94%E5%A5%B3%E5%AD%90%E6%9C%AF%E5%90%8E%E4%BD%93%E5%86%85%E5%8F%91%E7%8E%B0%E6%89%8B%E5%A5%97%23) `130.3K 🔥` `NEW`
1. [小区400多户欠水费800多户全体停水](https://s.weibo.com/weibo?q=%23%E5%B0%8F%E5%8C%BA400%E5%A4%9A%E6%88%B7%E6%AC%A0%E6%B0%B4%E8%B4%B9800%E5%A4%9A%E6%88%B7%E5%85%A8%E4%BD%93%E5%81%9C%E6%B0%B4%23) `129.3K 🔥` `NEW`
1. [惠州145万房挂45万没卖出](https://s.weibo.com/weibo?q=%23%E6%83%A0%E5%B7%9E145%E4%B8%87%E6%88%BF%E6%8C%8245%E4%B8%87%E6%B2%A1%E5%8D%96%E5%87%BA%23) `129.0K 🔥` `NEW`

Updated at 2026-12-03 19:56:03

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
