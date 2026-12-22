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

1. [中国半导体行业协会呼吁反制](https://s.weibo.com/weibo?q=%23%E4%B8%AD%E5%9B%BD%E5%8D%8A%E5%AF%BC%E4%BD%93%E8%A1%8C%E4%B8%9A%E5%8D%8F%E4%BC%9A%E5%91%BC%E5%90%81%E5%8F%8D%E5%88%B6%23) `624.0K 🔥` `NEW`
1. [美国芯片管制遭盟友抵制](https://s.weibo.com/weibo?q=%23%E7%BE%8E%E5%9B%BD%E8%8A%AF%E7%89%87%E7%AE%A1%E5%88%B6%E9%81%AD%E7%9B%9F%E5%8F%8B%E6%8A%B5%E5%88%B6%23) `467.3K 🔥` `NEW`
1. [我国邮政快递市场规模持续壮大](https://s.weibo.com/weibo?q=%23%E6%88%91%E5%9B%BD%E9%82%AE%E6%94%BF%E5%BF%AB%E9%80%92%E5%B8%82%E5%9C%BA%E8%A7%84%E6%A8%A1%E6%8C%81%E7%BB%AD%E5%A3%AE%E5%A4%A7%23) `368.5K 🔥` `NEW`
1. [小艺Work上线鸿蒙智能手表](https://s.weibo.com/weibo?q=%23%E5%B0%8F%E8%89%BAWork%E4%B8%8A%E7%BA%BF%E9%B8%BF%E8%92%99%E6%99%BA%E8%83%BD%E6%89%8B%E8%A1%A8%23) `192.7K 🔥` `NEW`
1. [女子存款少1700元涉事行长已道歉](https://s.weibo.com/weibo?q=%23%E5%A5%B3%E5%AD%90%E5%AD%98%E6%AC%BE%E5%B0%911700%E5%85%83%E6%B6%89%E4%BA%8B%E8%A1%8C%E9%95%BF%E5%B7%B2%E9%81%93%E6%AD%89%23) `156.7K 🔥` `NEW`
1. [小孩最大的挫折可能来自父母](https://s.weibo.com/weibo?q=%23%E5%B0%8F%E5%AD%A9%E6%9C%80%E5%A4%A7%E7%9A%84%E6%8C%AB%E6%8A%98%E5%8F%AF%E8%83%BD%E6%9D%A5%E8%87%AA%E7%88%B6%E6%AF%8D%23) `151.5K 🔥` `NEW`
1. [吃鱼油能够预防心脏病系谣言](https://s.weibo.com/weibo?q=%23%E5%90%83%E9%B1%BC%E6%B2%B9%E8%83%BD%E5%A4%9F%E9%A2%84%E9%98%B2%E5%BF%83%E8%84%8F%E7%97%85%E7%B3%BB%E8%B0%A3%E8%A8%80%23) `138.6K 🔥` `NEW`
1. [谢娜缺席芒果跨年主持](https://s.weibo.com/weibo?q=%23%E8%B0%A2%E5%A8%9C%E7%BC%BA%E5%B8%AD%E8%8A%92%E6%9E%9C%E8%B7%A8%E5%B9%B4%E4%B8%BB%E6%8C%81%23) `123.2K 🔥` `NEW`
1. [小店唯一员工刚交社保就说怀孕](https://s.weibo.com/weibo?q=%23%E5%B0%8F%E5%BA%97%E5%94%AF%E4%B8%80%E5%91%98%E5%B7%A5%E5%88%9A%E4%BA%A4%E7%A4%BE%E4%BF%9D%E5%B0%B1%E8%AF%B4%E6%80%80%E5%AD%95%23) `61.6K 🔥` `NEW`
1. [逼生3胎男子称心疼妻子熬夜上班](https://s.weibo.com/weibo?q=%23%E9%80%BC%E7%94%9F3%E8%83%8E%E7%94%B7%E5%AD%90%E7%A7%B0%E5%BF%83%E7%96%BC%E5%A6%BB%E5%AD%90%E7%86%AC%E5%A4%9C%E4%B8%8A%E7%8F%AD%23) `59.7K 🔥` `NEW`
1. [宫百万主人火车上炫耀养虎](https://s.weibo.com/weibo?q=%23%E5%AE%AB%E7%99%BE%E4%B8%87%E4%B8%BB%E4%BA%BA%E7%81%AB%E8%BD%A6%E4%B8%8A%E7%82%AB%E8%80%80%E5%85%BB%E8%99%8E%23) `59.4K 🔥` `NEW`
1. [赵丽颖两个月创造两个最年轻记录](https://s.weibo.com/weibo?q=%23%E8%B5%B5%E4%B8%BD%E9%A2%96%E4%B8%A4%E4%B8%AA%E6%9C%88%E5%88%9B%E9%80%A0%E4%B8%A4%E4%B8%AA%E6%9C%80%E5%B9%B4%E8%BD%BB%E8%AE%B0%E5%BD%95%23) `58.5K 🔥` `NEW`
1. [卢昱晓现在才43公斤](https://s.weibo.com/weibo?q=%23%E5%8D%A2%E6%98%B1%E6%99%93%E7%8E%B0%E5%9C%A8%E6%89%8D43%E5%85%AC%E6%96%A4%23) `56.7K 🔥` `NEW`
1. [李嘉欣许晋亨日本二世谷度假](https://s.weibo.com/weibo?q=%23%E6%9D%8E%E5%98%89%E6%AC%A3%E8%AE%B8%E6%99%8B%E4%BA%A8%E6%97%A5%E6%9C%AC%E4%BA%8C%E4%B8%96%E8%B0%B7%E5%BA%A6%E5%81%87%23) `49.0K 🔥` `NEW`
1. [俄罗斯一地近零下60度被冻雾笼罩](https://s.weibo.com/weibo?q=%23%E4%BF%84%E7%BD%97%E6%96%AF%E4%B8%80%E5%9C%B0%E8%BF%91%E9%9B%B6%E4%B8%8B60%E5%BA%A6%E8%A2%AB%E5%86%BB%E9%9B%BE%E7%AC%BC%E7%BD%A9%23) `48.7K 🔥` `NEW`
1. [单依纯工作室切错单依纯账号](https://s.weibo.com/weibo?q=%23%E5%8D%95%E4%BE%9D%E7%BA%AF%E5%B7%A5%E4%BD%9C%E5%AE%A4%E5%88%87%E9%94%99%E5%8D%95%E4%BE%9D%E7%BA%AF%E8%B4%A6%E5%8F%B7%23) `48.5K 🔥` `NEW`
1. [三个月减四十斤考上却不快乐](https://s.weibo.com/weibo?q=%23%E4%B8%89%E4%B8%AA%E6%9C%88%E5%87%8F%E5%9B%9B%E5%8D%81%E6%96%A4%E8%80%83%E4%B8%8A%E5%8D%B4%E4%B8%8D%E5%BF%AB%E4%B9%90%23) `48.1K 🔥` `NEW`
1. [无业男子逼妻子生3胎父母发声](https://s.weibo.com/weibo?q=%23%E6%97%A0%E4%B8%9A%E7%94%B7%E5%AD%90%E9%80%BC%E5%A6%BB%E5%AD%90%E7%94%9F3%E8%83%8E%E7%88%B6%E6%AF%8D%E5%8F%91%E5%A3%B0%23) `47.6K 🔥` `NEW`
1. [孙千绝对是没少看卖包的直播](https://s.weibo.com/weibo?q=%23%E5%AD%99%E5%8D%83%E7%BB%9D%E5%AF%B9%E6%98%AF%E6%B2%A1%E5%B0%91%E7%9C%8B%E5%8D%96%E5%8C%85%E7%9A%84%E7%9B%B4%E6%92%AD%23) `47.6K 🔥` `NEW`
1. [土耳其国民香肠被曝掺猪肉](https://s.weibo.com/weibo?q=%23%E5%9C%9F%E8%80%B3%E5%85%B6%E5%9B%BD%E6%B0%91%E9%A6%99%E8%82%A0%E8%A2%AB%E6%9B%9D%E6%8E%BA%E7%8C%AA%E8%82%89%23) `47.6K 🔥` `NEW`
1. [严浩翔从自己的大屏下出现](https://s.weibo.com/weibo?q=%23%E4%B8%A5%E6%B5%A9%E7%BF%94%E4%BB%8E%E8%87%AA%E5%B7%B1%E7%9A%84%E5%A4%A7%E5%B1%8F%E4%B8%8B%E5%87%BA%E7%8E%B0%23) `47.6K 🔥` `NEW`
1. [PEL 青训](https://s.weibo.com/weibo?q=%23PEL%20%E9%9D%92%E8%AE%AD%23) `47.6K 🔥` `NEW`
1. [塞尔达真人电影预告](https://s.weibo.com/weibo?q=%23%E5%A1%9E%E5%B0%94%E8%BE%BE%E7%9C%9F%E4%BA%BA%E7%94%B5%E5%BD%B1%E9%A2%84%E5%91%8A%23) `47.6K 🔥` `NEW`
1. [周雨摔拍现场视频](https://s.weibo.com/weibo?q=%23%E5%91%A8%E9%9B%A8%E6%91%94%E6%8B%8D%E7%8E%B0%E5%9C%BA%E8%A7%86%E9%A2%91%23) `47.6K 🔥` `NEW`
1. [李乃文在暗示谁](https://s.weibo.com/weibo?q=%23%E6%9D%8E%E4%B9%83%E6%96%87%E5%9C%A8%E6%9A%97%E7%A4%BA%E8%B0%81%23) `135.2K 🔥`
1. [苏梅岛](https://s.weibo.com/weibo?q=%23%E8%8B%8F%E6%A2%85%E5%B2%9B%23) `130.4K 🔥`
1. [谢楠怎么了](https://s.weibo.com/weibo?q=%23%E8%B0%A2%E6%A5%A0%E6%80%8E%E4%B9%88%E4%BA%86%23) `65.9K 🔥`
1. [李乃文成毅走戏两个人吵美了](https://s.weibo.com/weibo?q=%23%E6%9D%8E%E4%B9%83%E6%96%87%E6%88%90%E6%AF%85%E8%B5%B0%E6%88%8F%E4%B8%A4%E4%B8%AA%E4%BA%BA%E5%90%B5%E7%BE%8E%E4%BA%86%23) `59.8K 🔥`
1. [为什么很多女性抗拒妇科检查](https://s.weibo.com/weibo?q=%23%E4%B8%BA%E4%BB%80%E4%B9%88%E5%BE%88%E5%A4%9A%E5%A5%B3%E6%80%A7%E6%8A%97%E6%8B%92%E5%A6%87%E7%A7%91%E6%A3%80%E6%9F%A5%23) `47.6K 🔥`
1. [文王 一周涨粉600万](https://s.weibo.com/weibo?q=%23%E6%96%87%E7%8E%8B%20%E4%B8%80%E5%91%A8%E6%B6%A8%E7%B2%89600%E4%B8%87%23) `70.7K 🔥` `-26%`
1. [多地医保缴费年限延至男30女25](https://s.weibo.com/weibo?q=%23%E5%A4%9A%E5%9C%B0%E5%8C%BB%E4%BF%9D%E7%BC%B4%E8%B4%B9%E5%B9%B4%E9%99%90%E5%BB%B6%E8%87%B3%E7%94%B730%E5%A5%B325%23) `70.5K 🔥` `-36%`
1. [司马懿直播被封禁](https://s.weibo.com/weibo?q=%23%E5%8F%B8%E9%A9%AC%E6%87%BF%E7%9B%B4%E6%92%AD%E8%A2%AB%E5%B0%81%E7%A6%81%23) `68.9K 🔥` `-86%`
1. [王楚然 出圈](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E6%A5%9A%E7%84%B6%20%E5%87%BA%E5%9C%88%23) `67.5K 🔥` `-62%`
1. [妇科检查的鸭嘴钳](https://s.weibo.com/weibo?q=%23%E5%A6%87%E7%A7%91%E6%A3%80%E6%9F%A5%E7%9A%84%E9%B8%AD%E5%98%B4%E9%92%B3%23) `64.8K 🔥` `-41%`
1. [妈妈翻看自闭症女儿小时候的视频](https://s.weibo.com/weibo?q=%23%E5%A6%88%E5%A6%88%E7%BF%BB%E7%9C%8B%E8%87%AA%E9%97%AD%E7%97%87%E5%A5%B3%E5%84%BF%E5%B0%8F%E6%97%B6%E5%80%99%E7%9A%84%E8%A7%86%E9%A2%91%23) `58.9K 🔥` `-24%`
1. [30岁独生女创业失败考编也没进](https://s.weibo.com/weibo?q=%2330%E5%B2%81%E7%8B%AC%E7%94%9F%E5%A5%B3%E5%88%9B%E4%B8%9A%E5%A4%B1%E8%B4%A5%E8%80%83%E7%BC%96%E4%B9%9F%E6%B2%A1%E8%BF%9B%23) `58.8K 🔥` `-40%`
1. [中国半导体行业协会发表最新声明](https://s.weibo.com/weibo?q=%23%E4%B8%AD%E5%9B%BD%E5%8D%8A%E5%AF%BC%E4%BD%93%E8%A1%8C%E4%B8%9A%E5%8D%8F%E4%BC%9A%E5%8F%91%E8%A1%A8%E6%9C%80%E6%96%B0%E5%A3%B0%E6%98%8E%23) `54.5K 🔥` `-80%`
1. [京东称追觅付出沉重代价](https://s.weibo.com/weibo?q=%23%E4%BA%AC%E4%B8%9C%E7%A7%B0%E8%BF%BD%E8%A7%85%E4%BB%98%E5%87%BA%E6%B2%89%E9%87%8D%E4%BB%A3%E4%BB%B7%23) `54.4K 🔥` `-44%`
1. [小公司老板能抠门到什么地步](https://s.weibo.com/weibo?q=%23%E5%B0%8F%E5%85%AC%E5%8F%B8%E8%80%81%E6%9D%BF%E8%83%BD%E6%8A%A0%E9%97%A8%E5%88%B0%E4%BB%80%E4%B9%88%E5%9C%B0%E6%AD%A5%23) `53.7K 🔥` `-45%`
1. [王鸥变样了](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E9%B8%A5%E5%8F%98%E6%A0%B7%E4%BA%86%23) `53.0K 🔥` `-56%`
1. [浏阳烟花厂爆炸73名公职人员被问责](https://s.weibo.com/weibo?q=%23%E6%B5%8F%E9%98%B3%E7%83%9F%E8%8A%B1%E5%8E%82%E7%88%86%E7%82%B873%E5%90%8D%E5%85%AC%E8%81%8C%E4%BA%BA%E5%91%98%E8%A2%AB%E9%97%AE%E8%B4%A3%23) `49.0K 🔥` `-37%`
1. [张凌赫外网断层](https://s.weibo.com/weibo?q=%23%E5%BC%A0%E5%87%8C%E8%B5%AB%E5%A4%96%E7%BD%91%E6%96%AD%E5%B1%82%23) `48.4K 🔥` `-50%`
1. [张昊玥直播砍鳄鱼](https://s.weibo.com/weibo?q=%23%E5%BC%A0%E6%98%8A%E7%8E%A5%E7%9B%B4%E6%92%AD%E7%A0%8D%E9%B3%84%E9%B1%BC%23) `48.3K 🔥` `-51%`
1. [沈阳保洁大叔母亲像极了伯爵夫人](https://s.weibo.com/weibo?q=%23%E6%B2%88%E9%98%B3%E4%BF%9D%E6%B4%81%E5%A4%A7%E5%8F%94%E6%AF%8D%E4%BA%B2%E5%83%8F%E6%9E%81%E4%BA%86%E4%BC%AF%E7%88%B5%E5%A4%AB%E4%BA%BA%23) `47.6K 🔥` `-31%`
1. [麦当劳8年前卖大陆业务又买回](https://s.weibo.com/weibo?q=%23%E9%BA%A6%E5%BD%93%E5%8A%B38%E5%B9%B4%E5%89%8D%E5%8D%96%E5%A4%A7%E9%99%86%E4%B8%9A%E5%8A%A1%E5%8F%88%E4%B9%B0%E5%9B%9E%23) `47.6K 🔥` `-56%`
1. [文王](https://s.weibo.com/weibo?q=%23%E6%96%87%E7%8E%8B%23) `47.6K 🔥` `-56%`
1. [赵丽颖谭松韵同框](https://s.weibo.com/weibo?q=%23%E8%B5%B5%E4%B8%BD%E9%A2%96%E8%B0%AD%E6%9D%BE%E9%9F%B5%E5%90%8C%E6%A1%86%23) `47.6K 🔥` `-51%`
1. [京东为什么救追觅](https://s.weibo.com/weibo?q=%23%E4%BA%AC%E4%B8%9C%E4%B8%BA%E4%BB%80%E4%B9%88%E6%95%91%E8%BF%BD%E8%A7%85%23) `47.6K 🔥` `-21%`
1. [ally自曝39岁恋综资料24岁](https://s.weibo.com/weibo?q=%23ally%E8%87%AA%E6%9B%9D39%E5%B2%81%E6%81%8B%E7%BB%BC%E8%B5%84%E6%96%9924%E5%B2%81%23) `47.6K 🔥` `-41%`
1. [京东旗下公司间接持股追觅](https://s.weibo.com/weibo?q=%23%E4%BA%AC%E4%B8%9C%E6%97%97%E4%B8%8B%E5%85%AC%E5%8F%B8%E9%97%B4%E6%8E%A5%E6%8C%81%E8%82%A1%E8%BF%BD%E8%A7%85%23) `47.6K 🔥` `-34%`

Updated at 2026-12-23 06:57:47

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
