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

1. [微博时尚盛典](https://s.weibo.com/weibo?q=%23%E5%BE%AE%E5%8D%9A%E6%97%B6%E5%B0%9A%E7%9B%9B%E5%85%B8%23) `2.8M 🔥` `NEW`
1. [潘石屹](https://s.weibo.com/weibo?q=%23%E6%BD%98%E7%9F%B3%E5%B1%B9%23) `1.7M 🔥` `NEW`
1. [热雪新疆e起来](https://s.weibo.com/weibo?q=%23%E7%83%AD%E9%9B%AA%E6%96%B0%E7%96%86e%E8%B5%B7%E6%9D%A5%23) `1.6M 🔥` `NEW`
1. [寻常处见非凡](https://s.weibo.com/weibo?q=%23%E5%AF%BB%E5%B8%B8%E5%A4%84%E8%A7%81%E9%9D%9E%E5%87%A1%23) `1.5M 🔥` `NEW`
1. [郭二娃被执行死刑](https://s.weibo.com/weibo?q=%23%E9%83%AD%E4%BA%8C%E5%A8%83%E8%A2%AB%E6%89%A7%E8%A1%8C%E6%AD%BB%E5%88%91%23) `1.5M 🔥` `NEW`
1. [微博时尚盛典红毯](https://s.weibo.com/weibo?q=%23%E5%BE%AE%E5%8D%9A%E6%97%B6%E5%B0%9A%E7%9B%9B%E5%85%B8%E7%BA%A2%E6%AF%AF%23) `1.4M 🔥` `NEW`
1. [税务部门联系不上潘张欣等人](https://s.weibo.com/weibo?q=%23%E7%A8%8E%E5%8A%A1%E9%83%A8%E9%97%A8%E8%81%94%E7%B3%BB%E4%B8%8D%E4%B8%8A%E6%BD%98%E5%BC%A0%E6%AC%A3%E7%AD%89%E4%BA%BA%23) `915.8K 🔥` `NEW`
1. [贵州懿玖跨界时尚盛典](https://s.weibo.com/weibo?q=%23%E8%B4%B5%E5%B7%9E%E6%87%BF%E7%8E%96%E8%B7%A8%E7%95%8C%E6%97%B6%E5%B0%9A%E7%9B%9B%E5%85%B8%23) `748.4K 🔥` `NEW`
1. [白小纯穿得像是去结婚的](https://s.weibo.com/weibo?q=%23%E7%99%BD%E5%B0%8F%E7%BA%AF%E7%A9%BF%E5%BE%97%E5%83%8F%E6%98%AF%E5%8E%BB%E7%BB%93%E5%A9%9A%E7%9A%84%23) `741.5K 🔥` `NEW`
1. [晒完被子躺下爸爸就走了](https://s.weibo.com/weibo?q=%23%E6%99%92%E5%AE%8C%E8%A2%AB%E5%AD%90%E8%BA%BA%E4%B8%8B%E7%88%B8%E7%88%B8%E5%B0%B1%E8%B5%B0%E4%BA%86%23) `724.1K 🔥` `NEW`
1. [花少2和一年级不可能有母带了](https://s.weibo.com/weibo?q=%23%E8%8A%B1%E5%B0%912%E5%92%8C%E4%B8%80%E5%B9%B4%E7%BA%A7%E4%B8%8D%E5%8F%AF%E8%83%BD%E6%9C%89%E6%AF%8D%E5%B8%A6%E4%BA%86%23) `314.4K 🔥` `NEW`
1. [李宇春辛芷蕾高叶倪妮综艺官宣](https://s.weibo.com/weibo?q=%23%E6%9D%8E%E5%AE%87%E6%98%A5%E8%BE%9B%E8%8A%B7%E8%95%BE%E9%AB%98%E5%8F%B6%E5%80%AA%E5%A6%AE%E7%BB%BC%E8%89%BA%E5%AE%98%E5%AE%A3%23) `314.3K 🔥` `NEW`
1. [原来亲嘴的时候嘴里这么热闹](https://s.weibo.com/weibo?q=%23%E5%8E%9F%E6%9D%A5%E4%BA%B2%E5%98%B4%E7%9A%84%E6%97%B6%E5%80%99%E5%98%B4%E9%87%8C%E8%BF%99%E4%B9%88%E7%83%AD%E9%97%B9%23) `309.0K 🔥` `NEW`
1. [重庆幼童坠亡母亲不服警方不立案](https://s.weibo.com/weibo?q=%23%E9%87%8D%E5%BA%86%E5%B9%BC%E7%AB%A5%E5%9D%A0%E4%BA%A1%E6%AF%8D%E4%BA%B2%E4%B8%8D%E6%9C%8D%E8%AD%A6%E6%96%B9%E4%B8%8D%E7%AB%8B%E6%A1%88%23) `307.4K 🔥` `NEW`
1. [沈腾老婆瘦身成功](https://s.weibo.com/weibo?q=%23%E6%B2%88%E8%85%BE%E8%80%81%E5%A9%86%E7%98%A6%E8%BA%AB%E6%88%90%E5%8A%9F%23) `302.7K 🔥` `NEW`
1. [曝虞书欣不告张昊玥的原因](https://s.weibo.com/weibo?q=%23%E6%9B%9D%E8%99%9E%E4%B9%A6%E6%AC%A3%E4%B8%8D%E5%91%8A%E5%BC%A0%E6%98%8A%E7%8E%A5%E7%9A%84%E5%8E%9F%E5%9B%A0%23) `301.1K 🔥` `NEW`
1. [张萌求医多年慢慢恢复原生脸](https://s.weibo.com/weibo?q=%23%E5%BC%A0%E8%90%8C%E6%B1%82%E5%8C%BB%E5%A4%9A%E5%B9%B4%E6%85%A2%E6%85%A2%E6%81%A2%E5%A4%8D%E5%8E%9F%E7%94%9F%E8%84%B8%23) `296.7K 🔥` `NEW`
1. [外面世界AI到底发展成什么样子了](https://s.weibo.com/weibo?q=%23%E5%A4%96%E9%9D%A2%E4%B8%96%E7%95%8CAI%E5%88%B0%E5%BA%95%E5%8F%91%E5%B1%95%E6%88%90%E4%BB%80%E4%B9%88%E6%A0%B7%E5%AD%90%E4%BA%86%23) `294.3K 🔥` `NEW`
1. [郭艾伦称CBA合同不签等于退役](https://s.weibo.com/weibo?q=%23%E9%83%AD%E8%89%BE%E4%BC%A6%E7%A7%B0CBA%E5%90%88%E5%90%8C%E4%B8%8D%E7%AD%BE%E7%AD%89%E4%BA%8E%E9%80%80%E5%BD%B9%23) `289.4K 🔥` `NEW`
1. [黄景瑜说现发团最近在互相考古](https://s.weibo.com/weibo?q=%23%E9%BB%84%E6%99%AF%E7%91%9C%E8%AF%B4%E7%8E%B0%E5%8F%91%E5%9B%A2%E6%9C%80%E8%BF%91%E5%9C%A8%E4%BA%92%E7%9B%B8%E8%80%83%E5%8F%A4%23) `285.9K 🔥` `NEW`
1. [A股横盘12天后选择下蹲蓄力](https://s.weibo.com/weibo?q=%23A%E8%82%A1%E6%A8%AA%E7%9B%9812%E5%A4%A9%E5%90%8E%E9%80%89%E6%8B%A9%E4%B8%8B%E8%B9%B2%E8%93%84%E5%8A%9B%23) `285.0K 🔥` `NEW`
1. [给小鸟胃老婆的晚餐在外网火了](https://s.weibo.com/weibo?q=%23%E7%BB%99%E5%B0%8F%E9%B8%9F%E8%83%83%E8%80%81%E5%A9%86%E7%9A%84%E6%99%9A%E9%A4%90%E5%9C%A8%E5%A4%96%E7%BD%91%E7%81%AB%E4%BA%86%23) `280.8K 🔥` `NEW`
1. [上海新规后有司机说接不到单](https://s.weibo.com/weibo?q=%23%E4%B8%8A%E6%B5%B7%E6%96%B0%E8%A7%84%E5%90%8E%E6%9C%89%E5%8F%B8%E6%9C%BA%E8%AF%B4%E6%8E%A5%E4%B8%8D%E5%88%B0%E5%8D%95%23) `274.8K 🔥` `NEW`
1. [大妈卡在旋转门禁里出不去了](https://s.weibo.com/weibo?q=%23%E5%A4%A7%E5%A6%88%E5%8D%A1%E5%9C%A8%E6%97%8B%E8%BD%AC%E9%97%A8%E7%A6%81%E9%87%8C%E5%87%BA%E4%B8%8D%E5%8E%BB%E4%BA%86%23) `269.5K 🔥` `NEW`
1. [新款保时捷十几万拿下](https://s.weibo.com/weibo?q=%23%E6%96%B0%E6%AC%BE%E4%BF%9D%E6%97%B6%E6%8D%B7%E5%8D%81%E5%87%A0%E4%B8%87%E6%8B%BF%E4%B8%8B%23) `268.8K 🔥` `NEW`
1. [LPL联盟之夜](https://s.weibo.com/weibo?q=%23LPL%E8%81%94%E7%9B%9F%E4%B9%8B%E5%A4%9C%23) `266.6K 🔥` `NEW`
1. [白小纯破亿](https://s.weibo.com/weibo?q=%23%E7%99%BD%E5%B0%8F%E7%BA%AF%E7%A0%B4%E4%BA%BF%23) `230.3K 🔥` `NEW`
1. [纽约地铁施暴女子抛撒粉末](https://s.weibo.com/weibo?q=%23%E7%BA%BD%E7%BA%A6%E5%9C%B0%E9%93%81%E6%96%BD%E6%9A%B4%E5%A5%B3%E5%AD%90%E6%8A%9B%E6%92%92%E7%B2%89%E6%9C%AB%23) `229.9K 🔥` `NEW`
1. [李昊 第一期就让我当总导演吧](https://s.weibo.com/weibo?q=%23%E6%9D%8E%E6%98%8A%20%E7%AC%AC%E4%B8%80%E6%9C%9F%E5%B0%B1%E8%AE%A9%E6%88%91%E5%BD%93%E6%80%BB%E5%AF%BC%E6%BC%94%E5%90%A7%23) `229.5K 🔥` `NEW`
1. [发烧带病工作有多消耗身体](https://s.weibo.com/weibo?q=%23%E5%8F%91%E7%83%A7%E5%B8%A6%E7%97%85%E5%B7%A5%E4%BD%9C%E6%9C%89%E5%A4%9A%E6%B6%88%E8%80%97%E8%BA%AB%E4%BD%93%23) `229.4K 🔥` `NEW`
1. [郭碧婷美貌基因好强大](https://s.weibo.com/weibo?q=%23%E9%83%AD%E7%A2%A7%E5%A9%B7%E7%BE%8E%E8%B2%8C%E5%9F%BA%E5%9B%A0%E5%A5%BD%E5%BC%BA%E5%A4%A7%23) `229.1K 🔥` `NEW`
1. [祖坟撤回了一缕青烟](https://s.weibo.com/weibo?q=%23%E7%A5%96%E5%9D%9F%E6%92%A4%E5%9B%9E%E4%BA%86%E4%B8%80%E7%BC%95%E9%9D%92%E7%83%9F%23) `228.9K 🔥` `NEW`
1. [白小纯芭莎上班](https://s.weibo.com/weibo?q=%23%E7%99%BD%E5%B0%8F%E7%BA%AF%E8%8A%AD%E8%8E%8E%E4%B8%8A%E7%8F%AD%23) `228.5K 🔥` `NEW`
1. [揭秘白敬亭沈腾夫妇商业关联](https://s.weibo.com/weibo?q=%23%E6%8F%AD%E7%A7%98%E7%99%BD%E6%95%AC%E4%BA%AD%E6%B2%88%E8%85%BE%E5%A4%AB%E5%A6%87%E5%95%86%E4%B8%9A%E5%85%B3%E8%81%94%23) `228.4K 🔥` `NEW`
1. [到底是谁设计这种停车位啊](https://s.weibo.com/weibo?q=%23%E5%88%B0%E5%BA%95%E6%98%AF%E8%B0%81%E8%AE%BE%E8%AE%A1%E8%BF%99%E7%A7%8D%E5%81%9C%E8%BD%A6%E4%BD%8D%E5%95%8A%23) `216.3K 🔥` `NEW`
1. [被送戒瘾机构女孩有研究生](https://s.weibo.com/weibo?q=%23%E8%A2%AB%E9%80%81%E6%88%92%E7%98%BE%E6%9C%BA%E6%9E%84%E5%A5%B3%E5%AD%A9%E6%9C%89%E7%A0%94%E7%A9%B6%E7%94%9F%23) `214.7K 🔥` `NEW`
1. [白小纯你们更该天天开心](https://s.weibo.com/weibo?q=%23%E7%99%BD%E5%B0%8F%E7%BA%AF%E4%BD%A0%E4%BB%AC%E6%9B%B4%E8%AF%A5%E5%A4%A9%E5%A4%A9%E5%BC%80%E5%BF%83%23) `209.1K 🔥` `NEW`
1. [恋与深空](https://s.weibo.com/weibo?q=%23%E6%81%8B%E4%B8%8E%E6%B7%B1%E7%A9%BA%23) `208.0K 🔥` `NEW`
1. [刘佳玺 巨星幼年体](https://s.weibo.com/weibo?q=%23%E5%88%98%E4%BD%B3%E7%8E%BA%20%E5%B7%A8%E6%98%9F%E5%B9%BC%E5%B9%B4%E4%BD%93%23) `206.9K 🔥` `NEW`
1. [睡眠界的差生文具多](https://s.weibo.com/weibo?q=%23%E7%9D%A1%E7%9C%A0%E7%95%8C%E7%9A%84%E5%B7%AE%E7%94%9F%E6%96%87%E5%85%B7%E5%A4%9A%23) `206.5K 🔥` `NEW`
1. [2027年混动还是购车好选择么](https://s.weibo.com/weibo?q=%232027%E5%B9%B4%E6%B7%B7%E5%8A%A8%E8%BF%98%E6%98%AF%E8%B4%AD%E8%BD%A6%E5%A5%BD%E9%80%89%E6%8B%A9%E4%B9%88%23) `206.2K 🔥` `NEW`
1. [村驴家麻辣烫销量超百万单](https://s.weibo.com/weibo?q=%23%E6%9D%91%E9%A9%B4%E5%AE%B6%E9%BA%BB%E8%BE%A3%E7%83%AB%E9%94%80%E9%87%8F%E8%B6%85%E7%99%BE%E4%B8%87%E5%8D%95%23) `206.1K 🔥` `NEW`
1. [胡衡华被双开](https://s.weibo.com/weibo?q=%23%E8%83%A1%E8%A1%A1%E5%8D%8E%E8%A2%AB%E5%8F%8C%E5%BC%80%23) `205.9K 🔥` `NEW`
1. [恋与深空三周年](https://s.weibo.com/weibo?q=%23%E6%81%8B%E4%B8%8E%E6%B7%B1%E7%A9%BA%E4%B8%89%E5%91%A8%E5%B9%B4%23) `200.6K 🔥` `NEW`
1. [郭艾伦直播澄清转会风波](https://s.weibo.com/weibo?q=%23%E9%83%AD%E8%89%BE%E4%BC%A6%E7%9B%B4%E6%92%AD%E6%BE%84%E6%B8%85%E8%BD%AC%E4%BC%9A%E9%A3%8E%E6%B3%A2%23) `197.4K 🔥` `NEW`
1. [聊斋审美降级](https://s.weibo.com/weibo?q=%23%E8%81%8A%E6%96%8B%E5%AE%A1%E7%BE%8E%E9%99%8D%E7%BA%A7%23) `190.7K 🔥` `NEW`
1. [灵光PayTI消费人格测试](https://s.weibo.com/weibo?q=%23%E7%81%B5%E5%85%89PayTI%E6%B6%88%E8%B4%B9%E4%BA%BA%E6%A0%BC%E6%B5%8B%E8%AF%95%23) `187.3K 🔥` `NEW`
1. [冯薪朵的荧幕初吻给钟正了](https://s.weibo.com/weibo?q=%23%E5%86%AF%E8%96%AA%E6%9C%B5%E7%9A%84%E8%8D%A7%E5%B9%95%E5%88%9D%E5%90%BB%E7%BB%99%E9%92%9F%E6%AD%A3%E4%BA%86%23) `183.1K 🔥` `NEW`
1. [俄方称已掌握证据英法有意对俄开战](https://s.weibo.com/weibo?q=%23%E4%BF%84%E6%96%B9%E7%A7%B0%E5%B7%B2%E6%8E%8C%E6%8F%A1%E8%AF%81%E6%8D%AE%E8%8B%B1%E6%B3%95%E6%9C%89%E6%84%8F%E5%AF%B9%E4%BF%84%E5%BC%80%E6%88%98%23) `179.8K 🔥` `NEW`
1. [关晓彤星光大赏衣服如果换成斜肩的](https://s.weibo.com/weibo?q=%23%E5%85%B3%E6%99%93%E5%BD%A4%E6%98%9F%E5%85%89%E5%A4%A7%E8%B5%8F%E8%A1%A3%E6%9C%8D%E5%A6%82%E6%9E%9C%E6%8D%A2%E6%88%90%E6%96%9C%E8%82%A9%E7%9A%84%23) `176.9K 🔥` `NEW`

Updated at 2026-12-23 18:16:56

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
