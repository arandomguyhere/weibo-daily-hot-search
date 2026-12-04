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

1. [美议员阿里阿巴黄仁勋一脸疑惑](https://s.weibo.com/weibo?q=%23%E7%BE%8E%E8%AE%AE%E5%91%98%E9%98%BF%E9%87%8C%E9%98%BF%E5%B7%B4%E9%BB%84%E4%BB%81%E5%8B%8B%E4%B8%80%E8%84%B8%E7%96%91%E6%83%91%23) `1.2M 🔥` `NEW`
1. [蔡天凤案宣判](https://s.weibo.com/weibo?q=%23%E8%94%A1%E5%A4%A9%E5%87%A4%E6%A1%88%E5%AE%A3%E5%88%A4%23) `813.1K 🔥` `NEW`
1. [今天国家宪法日](https://s.weibo.com/weibo?q=%23%E4%BB%8A%E5%A4%A9%E5%9B%BD%E5%AE%B6%E5%AE%AA%E6%B3%95%E6%97%A5%23) `648.4K 🔥` `NEW`
1. [华为MateX8今日正式开售](https://s.weibo.com/weibo?q=%23%E5%8D%8E%E4%B8%BAMateX8%E4%BB%8A%E6%97%A5%E6%AD%A3%E5%BC%8F%E5%BC%80%E5%94%AE%23) `647.5K 🔥` `NEW`
1. [多股瞬间跌停谁在砸盘](https://s.weibo.com/weibo?q=%23%E5%A4%9A%E8%82%A1%E7%9E%AC%E9%97%B4%E8%B7%8C%E5%81%9C%E8%B0%81%E5%9C%A8%E7%A0%B8%E7%9B%98%23) `635.7K 🔥` `NEW`
1. [王一博叫杨超越失散多年的父亲](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E4%B8%80%E5%8D%9A%E5%8F%AB%E6%9D%A8%E8%B6%85%E8%B6%8A%E5%A4%B1%E6%95%A3%E5%A4%9A%E5%B9%B4%E7%9A%84%E7%88%B6%E4%BA%B2%23) `554.5K 🔥` `NEW`
1. [张云龙提醒虞书欣讲话注意](https://s.weibo.com/weibo?q=%23%E5%BC%A0%E4%BA%91%E9%BE%99%E6%8F%90%E9%86%92%E8%99%9E%E4%B9%A6%E6%AC%A3%E8%AE%B2%E8%AF%9D%E6%B3%A8%E6%84%8F%23) `503.8K 🔥` `NEW`
1. [央视见证领克10硬核防护](https://s.weibo.com/weibo?q=%23%E5%A4%AE%E8%A7%86%E8%A7%81%E8%AF%81%E9%A2%86%E5%85%8B10%E7%A1%AC%E6%A0%B8%E9%98%B2%E6%8A%A4%23) `475.9K 🔥` `NEW`
1. [24岁独居女生被入室杀害遗体已安葬](https://s.weibo.com/weibo?q=%2324%E5%B2%81%E7%8B%AC%E5%B1%85%E5%A5%B3%E7%94%9F%E8%A2%AB%E5%85%A5%E5%AE%A4%E6%9D%80%E5%AE%B3%E9%81%97%E4%BD%93%E5%B7%B2%E5%AE%89%E8%91%AC%23) `454.1K 🔥` `NEW`
1. [2027LPL新赛制](https://s.weibo.com/weibo?q=%232027LPL%E6%96%B0%E8%B5%9B%E5%88%B6%23) `363.3K 🔥` `NEW`
1. [九尾签对赌协议](https://s.weibo.com/weibo?q=%23%E4%B9%9D%E5%B0%BE%E7%AD%BE%E5%AF%B9%E8%B5%8C%E5%8D%8F%E8%AE%AE%23) `362.2K 🔥` `NEW`
1. [PEL](https://s.weibo.com/weibo?q=%23PEL%23) `360.6K 🔥` `NEW`
1. [曝青稚与前女友新合照](https://s.weibo.com/weibo?q=%23%E6%9B%9D%E9%9D%92%E7%A8%9A%E4%B8%8E%E5%89%8D%E5%A5%B3%E5%8F%8B%E6%96%B0%E5%90%88%E7%85%A7%23) `359.5K 🔥` `NEW`
1. [初代跑男只有杨颖没有综艺和拍戏了](https://s.weibo.com/weibo?q=%23%E5%88%9D%E4%BB%A3%E8%B7%91%E7%94%B7%E5%8F%AA%E6%9C%89%E6%9D%A8%E9%A2%96%E6%B2%A1%E6%9C%89%E7%BB%BC%E8%89%BA%E5%92%8C%E6%8B%8D%E6%88%8F%E4%BA%86%23) `357.3K 🔥` `NEW`
1. [白小纯女友采访](https://s.weibo.com/weibo?q=%23%E7%99%BD%E5%B0%8F%E7%BA%AF%E5%A5%B3%E5%8F%8B%E9%87%87%E8%AE%BF%23) `356.1K 🔥` `NEW`
1. [黎姿 冠夫姓](https://s.weibo.com/weibo?q=%23%E9%BB%8E%E5%A7%BF%20%E5%86%A0%E5%A4%AB%E5%A7%93%23) `353.6K 🔥` `NEW`
1. [黄仁勋再次离职概率飙升](https://s.weibo.com/weibo?q=%23%E9%BB%84%E4%BB%81%E5%8B%8B%E5%86%8D%E6%AC%A1%E7%A6%BB%E8%81%8C%E6%A6%82%E7%8E%87%E9%A3%99%E5%8D%87%23) `352.4K 🔥` `NEW`
1. [angelababy去田嘉瑞生日会了](https://s.weibo.com/weibo?q=%23angelababy%E5%8E%BB%E7%94%B0%E5%98%89%E7%91%9E%E7%94%9F%E6%97%A5%E4%BC%9A%E4%BA%86%23) `351.7K 🔥` `NEW`
1. [男子凌晨赤裸上身躺在小区后离世](https://s.weibo.com/weibo?q=%23%E7%94%B7%E5%AD%90%E5%87%8C%E6%99%A8%E8%B5%A4%E8%A3%B8%E4%B8%8A%E8%BA%AB%E8%BA%BA%E5%9C%A8%E5%B0%8F%E5%8C%BA%E5%90%8E%E7%A6%BB%E4%B8%96%23) `314.5K 🔥` `NEW`
1. [地铁上斥责大爷偷拍2女子已道歉](https://s.weibo.com/weibo?q=%23%E5%9C%B0%E9%93%81%E4%B8%8A%E6%96%A5%E8%B4%A3%E5%A4%A7%E7%88%B7%E5%81%B7%E6%8B%8D2%E5%A5%B3%E5%AD%90%E5%B7%B2%E9%81%93%E6%AD%89%23) `290.8K 🔥` `NEW`
1. [梁文锋身价近1.1万亿](https://s.weibo.com/weibo?q=%23%E6%A2%81%E6%96%87%E9%94%8B%E8%BA%AB%E4%BB%B7%E8%BF%911.1%E4%B8%87%E4%BA%BF%23) `242.5K 🔥` `NEW`
1. [花儿与少年](https://s.weibo.com/weibo?q=%23%E8%8A%B1%E5%84%BF%E4%B8%8E%E5%B0%91%E5%B9%B4%23) `236.8K 🔥` `NEW`
1. [黎姿改名](https://s.weibo.com/weibo?q=%23%E9%BB%8E%E5%A7%BF%E6%94%B9%E5%90%8D%23) `236.6K 🔥` `NEW`
1. [邝家父子3人听到终身监禁神情冷静](https://s.weibo.com/weibo?q=%23%E9%82%9D%E5%AE%B6%E7%88%B6%E5%AD%903%E4%BA%BA%E5%90%AC%E5%88%B0%E7%BB%88%E8%BA%AB%E7%9B%91%E7%A6%81%E7%A5%9E%E6%83%85%E5%86%B7%E9%9D%99%23) `233.3K 🔥` `NEW`
1. [曝张萌文吉儿去波密前吵过架](https://s.weibo.com/weibo?q=%23%E6%9B%9D%E5%BC%A0%E8%90%8C%E6%96%87%E5%90%89%E5%84%BF%E5%8E%BB%E6%B3%A2%E5%AF%86%E5%89%8D%E5%90%B5%E8%BF%87%E6%9E%B6%23) `229.9K 🔥` `NEW`
1. [九尾的猫去世了](https://s.weibo.com/weibo?q=%23%E4%B9%9D%E5%B0%BE%E7%9A%84%E7%8C%AB%E5%8E%BB%E4%B8%96%E4%BA%86%23) `228.6K 🔥` `NEW`
1. [后会友期 蒙太奇](https://s.weibo.com/weibo?q=%23%E5%90%8E%E4%BC%9A%E5%8F%8B%E6%9C%9F%20%E8%92%99%E5%A4%AA%E5%A5%87%23) `224.5K 🔥` `NEW`
1. [Angelababy在最巅峰的时候摔下来](https://s.weibo.com/weibo?q=%23Angelababy%E5%9C%A8%E6%9C%80%E5%B7%85%E5%B3%B0%E7%9A%84%E6%97%B6%E5%80%99%E6%91%94%E4%B8%8B%E6%9D%A5%23) `222.4K 🔥` `NEW`
1. [华为MateX8卖爆了](https://s.weibo.com/weibo?q=%23%E5%8D%8E%E4%B8%BAMateX8%E5%8D%96%E7%88%86%E4%BA%86%23) `218.7K 🔥` `NEW`
1. [白敬亭抢先体验问界新M7](https://s.weibo.com/weibo?q=%23%E7%99%BD%E6%95%AC%E4%BA%AD%E6%8A%A2%E5%85%88%E4%BD%93%E9%AA%8C%E9%97%AE%E7%95%8C%E6%96%B0M7%23) `218.2K 🔥` `NEW`
1. [微信禁止账号多开](https://s.weibo.com/weibo?q=%23%E5%BE%AE%E4%BF%A1%E7%A6%81%E6%AD%A2%E8%B4%A6%E5%8F%B7%E5%A4%9A%E5%BC%80%23) `215.6K 🔥` `NEW`
1. [林诗栋穿错球衣逗笑孙颖莎王曼昱](https://s.weibo.com/weibo?q=%23%E6%9E%97%E8%AF%97%E6%A0%8B%E7%A9%BF%E9%94%99%E7%90%83%E8%A1%A3%E9%80%97%E7%AC%91%E5%AD%99%E9%A2%96%E8%8E%8E%E7%8E%8B%E6%9B%BC%E6%98%B1%23) `209.2K 🔥` `NEW`
1. [Angelababy白鹿宋雨琦跑男出勤率](https://s.weibo.com/weibo?q=%23Angelababy%E7%99%BD%E9%B9%BF%E5%AE%8B%E9%9B%A8%E7%90%A6%E8%B7%91%E7%94%B7%E5%87%BA%E5%8B%A4%E7%8E%87%23) `209.2K 🔥` `NEW`
1. [马天宇跟张萌爸爸聊起来了](https://s.weibo.com/weibo?q=%23%E9%A9%AC%E5%A4%A9%E5%AE%87%E8%B7%9F%E5%BC%A0%E8%90%8C%E7%88%B8%E7%88%B8%E8%81%8A%E8%B5%B7%E6%9D%A5%E4%BA%86%23) `206.7K 🔥` `NEW`
1. [罗小黑战记](https://s.weibo.com/weibo?q=%23%E7%BD%97%E5%B0%8F%E9%BB%91%E6%88%98%E8%AE%B0%23) `204.8K 🔥` `NEW`
1. [张凌赫丞磊合作女主全重复了](https://s.weibo.com/weibo?q=%23%E5%BC%A0%E5%87%8C%E8%B5%AB%E4%B8%9E%E7%A3%8A%E5%90%88%E4%BD%9C%E5%A5%B3%E4%B8%BB%E5%85%A8%E9%87%8D%E5%A4%8D%E4%BA%86%23) `201.0K 🔥` `NEW`
1. [比亚迪欧洲市场再进一步](https://s.weibo.com/weibo?q=%23%E6%AF%94%E4%BA%9A%E8%BF%AA%E6%AC%A7%E6%B4%B2%E5%B8%82%E5%9C%BA%E5%86%8D%E8%BF%9B%E4%B8%80%E6%AD%A5%23) `197.0K 🔥` `NEW`
1. [旅行青蛙宣布继续运营](https://s.weibo.com/weibo?q=%23%E6%97%85%E8%A1%8C%E9%9D%92%E8%9B%99%E5%AE%A3%E5%B8%83%E7%BB%A7%E7%BB%AD%E8%BF%90%E8%90%A5%23) `194.3K 🔥` `NEW`
1. [女子借13万买彩票最高中2000](https://s.weibo.com/weibo?q=%23%E5%A5%B3%E5%AD%90%E5%80%9F13%E4%B8%87%E4%B9%B0%E5%BD%A9%E7%A5%A8%E6%9C%80%E9%AB%98%E4%B8%AD2000%23) `193.9K 🔥` `NEW`
1. [黄金这是咋了](https://s.weibo.com/weibo?q=%23%E9%BB%84%E9%87%91%E8%BF%99%E6%98%AF%E5%92%8B%E4%BA%86%23) `193.2K 🔥` `NEW`
1. [张凌赫张婧仪合作绝无可能](https://s.weibo.com/weibo?q=%23%E5%BC%A0%E5%87%8C%E8%B5%AB%E5%BC%A0%E5%A9%A7%E4%BB%AA%E5%90%88%E4%BD%9C%E7%BB%9D%E6%97%A0%E5%8F%AF%E8%83%BD%23) `192.3K 🔥` `NEW`
1. [A股快速跳水了](https://s.weibo.com/weibo?q=%23A%E8%82%A1%E5%BF%AB%E9%80%9F%E8%B7%B3%E6%B0%B4%E4%BA%86%23) `188.3K 🔥` `NEW`
1. [无畏休息](https://s.weibo.com/weibo?q=%23%E6%97%A0%E7%95%8F%E4%BC%91%E6%81%AF%23) `187.7K 🔥` `NEW`
1. [杨颖的资源](https://s.weibo.com/weibo?q=%23%E6%9D%A8%E9%A2%96%E7%9A%84%E8%B5%84%E6%BA%90%23) `175.8K 🔥` `NEW`
1. [许飞一头扑进曾沛慈怀里](https://s.weibo.com/weibo?q=%23%E8%AE%B8%E9%A3%9E%E4%B8%80%E5%A4%B4%E6%89%91%E8%BF%9B%E6%9B%BE%E6%B2%9B%E6%85%88%E6%80%80%E9%87%8C%23) `167.4K 🔥` `NEW`
1. [唐嫣演技](https://s.weibo.com/weibo?q=%23%E5%94%90%E5%AB%A3%E6%BC%94%E6%8A%80%23) `161.8K 🔥` `NEW`
1. [Viper LPL](https://s.weibo.com/weibo?q=%23Viper%20LPL%23) `154.0K 🔥` `NEW`
1. [孙颖莎3比0博嘉德](https://s.weibo.com/weibo?q=%23%E5%AD%99%E9%A2%96%E8%8E%8E3%E6%AF%940%E5%8D%9A%E5%98%89%E5%BE%B7%23) `151.6K 🔥` `NEW`
1. [跟着谷爱凌解锁冬天的N种可能](https://s.weibo.com/weibo?q=%23%E8%B7%9F%E7%9D%80%E8%B0%B7%E7%88%B1%E5%87%8C%E8%A7%A3%E9%94%81%E5%86%AC%E5%A4%A9%E7%9A%84N%E7%A7%8D%E5%8F%AF%E8%83%BD%23) `146.9K 🔥` `NEW`
1. [曝艺人杂志分成比例这么高](https://s.weibo.com/weibo?q=%23%E6%9B%9D%E8%89%BA%E4%BA%BA%E6%9D%82%E5%BF%97%E5%88%86%E6%88%90%E6%AF%94%E4%BE%8B%E8%BF%99%E4%B9%88%E9%AB%98%23) `146.6K 🔥` `NEW`
1. [大侦探真的演了去芒果偷母带](https://s.weibo.com/weibo?q=%23%E5%A4%A7%E4%BE%A6%E6%8E%A2%E7%9C%9F%E7%9A%84%E6%BC%94%E4%BA%86%E5%8E%BB%E8%8A%92%E6%9E%9C%E5%81%B7%E6%AF%8D%E5%B8%A6%23) `143.0K 🔥` `NEW`
1. [黄仁勋称脱钩将失去中国市场](https://s.weibo.com/weibo?q=%23%E9%BB%84%E4%BB%81%E5%8B%8B%E7%A7%B0%E8%84%B1%E9%92%A9%E5%B0%86%E5%A4%B1%E5%8E%BB%E4%B8%AD%E5%9B%BD%E5%B8%82%E5%9C%BA%23) `142.9K 🔥` `NEW`

Updated at 2026-12-04 15:36:52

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
