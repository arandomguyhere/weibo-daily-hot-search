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

1. [现在就出发](https://s.weibo.com/weibo?q=%23%E7%8E%B0%E5%9C%A8%E5%B0%B1%E5%87%BA%E5%8F%91%23) `1.1M 🔥` `NEW`
1. [女子公筷吃散装区面食超市整盆销毁](https://s.weibo.com/weibo?q=%23%E5%A5%B3%E5%AD%90%E5%85%AC%E7%AD%B7%E5%90%83%E6%95%A3%E8%A3%85%E5%8C%BA%E9%9D%A2%E9%A3%9F%E8%B6%85%E5%B8%82%E6%95%B4%E7%9B%86%E9%94%80%E6%AF%81%23) `1.1M 🔥` `NEW`
1. [一组产业数据读懂中国经济韧性](https://s.weibo.com/weibo?q=%23%E4%B8%80%E7%BB%84%E4%BA%A7%E4%B8%9A%E6%95%B0%E6%8D%AE%E8%AF%BB%E6%87%82%E4%B8%AD%E5%9B%BD%E7%BB%8F%E6%B5%8E%E9%9F%A7%E6%80%A7%23) `1.1M 🔥` `NEW`
1. [美顺与长生作者没等到开播](https://s.weibo.com/weibo?q=%23%E7%BE%8E%E9%A1%BA%E4%B8%8E%E9%95%BF%E7%94%9F%E4%BD%9C%E8%80%85%E6%B2%A1%E7%AD%89%E5%88%B0%E5%BC%80%E6%92%AD%23) `1.1M 🔥` `NEW`
1. [越来越多攻击者尝试入侵银行系统](https://s.weibo.com/weibo?q=%23%E8%B6%8A%E6%9D%A5%E8%B6%8A%E5%A4%9A%E6%94%BB%E5%87%BB%E8%80%85%E5%B0%9D%E8%AF%95%E5%85%A5%E4%BE%B5%E9%93%B6%E8%A1%8C%E7%B3%BB%E7%BB%9F%23) `1.1M 🔥` `NEW`
1. [苏醒夸青稚白小纯](https://s.weibo.com/weibo?q=%23%E8%8B%8F%E9%86%92%E5%A4%B8%E9%9D%92%E7%A8%9A%E7%99%BD%E5%B0%8F%E7%BA%AF%23) `1.1M 🔥` `NEW`
1. [小米机器人洗衣叠衣超25分钟](https://s.weibo.com/weibo?q=%23%E5%B0%8F%E7%B1%B3%E6%9C%BA%E5%99%A8%E4%BA%BA%E6%B4%97%E8%A1%A3%E5%8F%A0%E8%A1%A3%E8%B6%8525%E5%88%86%E9%92%9F%23) `1.1M 🔥` `NEW`
1. [现金或将重回主流支付手段宝座](https://s.weibo.com/weibo?q=%23%E7%8E%B0%E9%87%91%E6%88%96%E5%B0%86%E9%87%8D%E5%9B%9E%E4%B8%BB%E6%B5%81%E6%94%AF%E4%BB%98%E6%89%8B%E6%AE%B5%E5%AE%9D%E5%BA%A7%23) `1.1M 🔥` `NEW`
1. [宁德时代广告商标缩到和大众一样大](https://s.weibo.com/weibo?q=%23%E5%AE%81%E5%BE%B7%E6%97%B6%E4%BB%A3%E5%B9%BF%E5%91%8A%E5%95%86%E6%A0%87%E7%BC%A9%E5%88%B0%E5%92%8C%E5%A4%A7%E4%BC%97%E4%B8%80%E6%A0%B7%E5%A4%A7%23) `1.1M 🔥` `NEW`
1. [教育局回应班主任用戒尺打伤学生](https://s.weibo.com/weibo?q=%23%E6%95%99%E8%82%B2%E5%B1%80%E5%9B%9E%E5%BA%94%E7%8F%AD%E4%B8%BB%E4%BB%BB%E7%94%A8%E6%88%92%E5%B0%BA%E6%89%93%E4%BC%A4%E5%AD%A6%E7%94%9F%23) `1.0M 🔥` `NEW`
1. [爆料人还在锤孙怡](https://s.weibo.com/weibo?q=%23%E7%88%86%E6%96%99%E4%BA%BA%E8%BF%98%E5%9C%A8%E9%94%A4%E5%AD%99%E6%80%A1%23) `1.0M 🔥` `NEW`
1. [董子健评论区现状](https://s.weibo.com/weibo?q=%23%E8%91%A3%E5%AD%90%E5%81%A5%E8%AF%84%E8%AE%BA%E5%8C%BA%E7%8E%B0%E7%8A%B6%23) `1.0M 🔥` `NEW`
1. [吴宜泽这是承认了吗](https://s.weibo.com/weibo?q=%23%E5%90%B4%E5%AE%9C%E6%B3%BD%E8%BF%99%E6%98%AF%E6%89%BF%E8%AE%A4%E4%BA%86%E5%90%97%23) `734.7K 🔥` `NEW`
1. [A股全球排名倒数第二](https://s.weibo.com/weibo?q=%23A%E8%82%A1%E5%85%A8%E7%90%83%E6%8E%92%E5%90%8D%E5%80%92%E6%95%B0%E7%AC%AC%E4%BA%8C%23) `519.4K 🔥` `NEW`
1. [跨年瓜](https://s.weibo.com/weibo?q=%23%E8%B7%A8%E5%B9%B4%E7%93%9C%23) `426.2K 🔥` `NEW`
1. [日本85岁独居老太一天只吃一顿饭](https://s.weibo.com/weibo?q=%23%E6%97%A5%E6%9C%AC85%E5%B2%81%E7%8B%AC%E5%B1%85%E8%80%81%E5%A4%AA%E4%B8%80%E5%A4%A9%E5%8F%AA%E5%90%83%E4%B8%80%E9%A1%BF%E9%A5%AD%23) `299.2K 🔥` `NEW`
1. [金价700多专柜1000多的原因](https://s.weibo.com/weibo?q=%23%E9%87%91%E4%BB%B7700%E5%A4%9A%E4%B8%93%E6%9F%9C1000%E5%A4%9A%E7%9A%84%E5%8E%9F%E5%9B%A0%23) `296.1K 🔥` `NEW`
1. [专访吴宜泽](https://s.weibo.com/weibo?q=%23%E4%B8%93%E8%AE%BF%E5%90%B4%E5%AE%9C%E6%B3%BD%23) `271.6K 🔥` `NEW`
1. [谭秦东13岁女儿获资助至18岁](https://s.weibo.com/weibo?q=%23%E8%B0%AD%E7%A7%A6%E4%B8%9C13%E5%B2%81%E5%A5%B3%E5%84%BF%E8%8E%B7%E8%B5%84%E5%8A%A9%E8%87%B318%E5%B2%81%23) `211.2K 🔥` `NEW`
1. [张凌赫辟谣在工地直播](https://s.weibo.com/weibo?q=%23%E5%BC%A0%E5%87%8C%E8%B5%AB%E8%BE%9F%E8%B0%A3%E5%9C%A8%E5%B7%A5%E5%9C%B0%E7%9B%B4%E6%92%AD%23) `211.1K 🔥` `NEW`
1. [张凌赫说没有年龄焦虑](https://s.weibo.com/weibo?q=%23%E5%BC%A0%E5%87%8C%E8%B5%AB%E8%AF%B4%E6%B2%A1%E6%9C%89%E5%B9%B4%E9%BE%84%E7%84%A6%E8%99%91%23) `210.4K 🔥` `NEW`
1. [膨大剂入侵中药材](https://s.weibo.com/weibo?q=%23%E8%86%A8%E5%A4%A7%E5%89%82%E5%85%A5%E4%BE%B5%E4%B8%AD%E8%8D%AF%E6%9D%90%23) `210.3K 🔥` `NEW`
1. [蒙淇淇为孙怡发声](https://s.weibo.com/weibo?q=%23%E8%92%99%E6%B7%87%E6%B7%87%E4%B8%BA%E5%AD%99%E6%80%A1%E5%8F%91%E5%A3%B0%23) `209.7K 🔥` `NEW`
1. [许晴快58岁了](https://s.weibo.com/weibo?q=%23%E8%AE%B8%E6%99%B4%E5%BF%AB58%E5%B2%81%E4%BA%86%23) `209.1K 🔥` `NEW`
1. [前经纪人回应金晨人品](https://s.weibo.com/weibo?q=%23%E5%89%8D%E7%BB%8F%E7%BA%AA%E4%BA%BA%E5%9B%9E%E5%BA%94%E9%87%91%E6%99%A8%E4%BA%BA%E5%93%81%23) `209.0K 🔥` `NEW`
1. [年度心情 别到时候抓小三抓到我了](https://s.weibo.com/weibo?q=%23%E5%B9%B4%E5%BA%A6%E5%BF%83%E6%83%85%20%E5%88%AB%E5%88%B0%E6%97%B6%E5%80%99%E6%8A%93%E5%B0%8F%E4%B8%89%E6%8A%93%E5%88%B0%E6%88%91%E4%BA%86%23) `208.6K 🔥` `NEW`
1. [爽全曝青稚机场走V被临时加价2万](https://s.weibo.com/weibo?q=%23%E7%88%BD%E5%85%A8%E6%9B%9D%E9%9D%92%E7%A8%9A%E6%9C%BA%E5%9C%BA%E8%B5%B0V%E8%A2%AB%E4%B8%B4%E6%97%B6%E5%8A%A0%E4%BB%B72%E4%B8%87%23) `185.1K 🔥` `NEW`
1. [三星堆时间管理中](https://s.weibo.com/weibo?q=%23%E4%B8%89%E6%98%9F%E5%A0%86%E6%97%B6%E9%97%B4%E7%AE%A1%E7%90%86%E4%B8%AD%23) `183.8K 🔥` `NEW`
1. [各大卫视跨年门面汇总](https://s.weibo.com/weibo?q=%23%E5%90%84%E5%A4%A7%E5%8D%AB%E8%A7%86%E8%B7%A8%E5%B9%B4%E9%97%A8%E9%9D%A2%E6%B1%87%E6%80%BB%23) `140.5K 🔥` `NEW`
1. [妈妈才50多岁就不愿学买票](https://s.weibo.com/weibo?q=%23%E5%A6%88%E5%A6%88%E6%89%8D50%E5%A4%9A%E5%B2%81%E5%B0%B1%E4%B8%8D%E6%84%BF%E5%AD%A6%E4%B9%B0%E7%A5%A8%23) `139.2K 🔥` `NEW`
1. [对白小纯朋友多有实感了](https://s.weibo.com/weibo?q=%23%E5%AF%B9%E7%99%BD%E5%B0%8F%E7%BA%AF%E6%9C%8B%E5%8F%8B%E5%A4%9A%E6%9C%89%E5%AE%9E%E6%84%9F%E4%BA%86%23) `135.7K 🔥` `NEW`
1. [妈妈每月给女儿3000不催婚](https://s.weibo.com/weibo?q=%23%E5%A6%88%E5%A6%88%E6%AF%8F%E6%9C%88%E7%BB%99%E5%A5%B3%E5%84%BF3000%E4%B8%8D%E5%82%AC%E5%A9%9A%23) `132.2K 🔥` `NEW`
1. [2026年被严重低估的家电](https://s.weibo.com/weibo?q=%232026%E5%B9%B4%E8%A2%AB%E4%B8%A5%E9%87%8D%E4%BD%8E%E4%BC%B0%E7%9A%84%E5%AE%B6%E7%94%B5%23) `128.0K 🔥` `NEW`
1. [关晓彤素颜彩排直拍](https://s.weibo.com/weibo?q=%23%E5%85%B3%E6%99%93%E5%BD%A4%E7%B4%A0%E9%A2%9C%E5%BD%A9%E6%8E%92%E7%9B%B4%E6%8B%8D%23) `127.9K 🔥` `NEW`
1. [wbg第五人格](https://s.weibo.com/weibo?q=%23wbg%E7%AC%AC%E4%BA%94%E4%BA%BA%E6%A0%BC%23) `127.9K 🔥` `NEW`
1. [发明这样种菜的简直天才](https://s.weibo.com/weibo?q=%23%E5%8F%91%E6%98%8E%E8%BF%99%E6%A0%B7%E7%A7%8D%E8%8F%9C%E7%9A%84%E7%AE%80%E7%9B%B4%E5%A4%A9%E6%89%8D%23) `127.8K 🔥` `NEW`
1. [美团因拼好饭违规被罚200万](https://s.weibo.com/weibo?q=%23%E7%BE%8E%E5%9B%A2%E5%9B%A0%E6%8B%BC%E5%A5%BD%E9%A5%AD%E8%BF%9D%E8%A7%84%E8%A2%AB%E7%BD%9A200%E4%B8%87%23) `127.7K 🔥` `NEW`
1. [桑托斯25岁门将遇难](https://s.weibo.com/weibo?q=%23%E6%A1%91%E6%89%98%E6%96%AF25%E5%B2%81%E9%97%A8%E5%B0%86%E9%81%87%E9%9A%BE%23) `127.7K 🔥` `NEW`
1. [金莎可以原谅我吗](https://s.weibo.com/weibo?q=%23%E9%87%91%E8%8E%8E%E5%8F%AF%E4%BB%A5%E5%8E%9F%E8%B0%85%E6%88%91%E5%90%97%23) `127.6K 🔥` `NEW`
1. [大雷说刘诗诗表里如一](https://s.weibo.com/weibo?q=%23%E5%A4%A7%E9%9B%B7%E8%AF%B4%E5%88%98%E8%AF%97%E8%AF%97%E8%A1%A8%E9%87%8C%E5%A6%82%E4%B8%80%23) `127.5K 🔥` `NEW`
1. [野桃 会不会有一天](https://s.weibo.com/weibo?q=%23%E9%87%8E%E6%A1%83%20%E4%BC%9A%E4%B8%8D%E4%BC%9A%E6%9C%89%E4%B8%80%E5%A4%A9%23) `127.5K 🔥` `NEW`
1. [狼队对战WB](https://s.weibo.com/weibo?q=%23%E7%8B%BC%E9%98%9F%E5%AF%B9%E6%88%98WB%23) `127.4K 🔥` `NEW`
1. [4AM六张拍立得](https://s.weibo.com/weibo?q=%234AM%E5%85%AD%E5%BC%A0%E6%8B%8D%E7%AB%8B%E5%BE%97%23) `127.3K 🔥` `NEW`
1. [琉玄说许飞根本就不惨](https://s.weibo.com/weibo?q=%23%E7%90%89%E7%8E%84%E8%AF%B4%E8%AE%B8%E9%A3%9E%E6%A0%B9%E6%9C%AC%E5%B0%B1%E4%B8%8D%E6%83%A8%23) `127.3K 🔥` `NEW`
1. [甲类非处方药鸿茅药酒怎成送礼佳品](https://s.weibo.com/weibo?q=%23%E7%94%B2%E7%B1%BB%E9%9D%9E%E5%A4%84%E6%96%B9%E8%8D%AF%E9%B8%BF%E8%8C%85%E8%8D%AF%E9%85%92%E6%80%8E%E6%88%90%E9%80%81%E7%A4%BC%E4%BD%B3%E5%93%81%23) `127.2K 🔥` `NEW`
1. [鲁比奥或成美国对古巴动武首个输家](https://s.weibo.com/weibo?q=%23%E9%B2%81%E6%AF%94%E5%A5%A5%E6%88%96%E6%88%90%E7%BE%8E%E5%9B%BD%E5%AF%B9%E5%8F%A4%E5%B7%B4%E5%8A%A8%E6%AD%A6%E9%A6%96%E4%B8%AA%E8%BE%93%E5%AE%B6%23) `127.2K 🔥` `NEW`
1. [婆婆不让长生抱儿子的原因](https://s.weibo.com/weibo?q=%23%E5%A9%86%E5%A9%86%E4%B8%8D%E8%AE%A9%E9%95%BF%E7%94%9F%E6%8A%B1%E5%84%BF%E5%AD%90%E7%9A%84%E5%8E%9F%E5%9B%A0%23) `127.1K 🔥` `NEW`
1. [AI发展到了可用性极高的程度](https://s.weibo.com/weibo?q=%23AI%E5%8F%91%E5%B1%95%E5%88%B0%E4%BA%86%E5%8F%AF%E7%94%A8%E6%80%A7%E6%9E%81%E9%AB%98%E7%9A%84%E7%A8%8B%E5%BA%A6%23) `127.1K 🔥` `NEW`
1. [我的秀案被张杰选中了](https://s.weibo.com/weibo?q=%23%E6%88%91%E7%9A%84%E7%A7%80%E6%A1%88%E8%A2%AB%E5%BC%A0%E6%9D%B0%E9%80%89%E4%B8%AD%E4%BA%86%23) `127.0K 🔥` `NEW`
1. [李嘉格与男友领证](https://s.weibo.com/weibo?q=%23%E6%9D%8E%E5%98%89%E6%A0%BC%E4%B8%8E%E7%94%B7%E5%8F%8B%E9%A2%86%E8%AF%81%23) `127.8K 🔥` `-87%`

Updated at 2026-12-30 23:59:14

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
