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

1. [白小纯转会挂牌](https://s.weibo.com/weibo?q=%23%E7%99%BD%E5%B0%8F%E7%BA%AF%E8%BD%AC%E4%BC%9A%E6%8C%82%E7%89%8C%23) `1.8M 🔥` `NEW`
1. [为什么戴智能手表的人越来越多了](https://s.weibo.com/weibo?q=%23%E4%B8%BA%E4%BB%80%E4%B9%88%E6%88%B4%E6%99%BA%E8%83%BD%E6%89%8B%E8%A1%A8%E7%9A%84%E4%BA%BA%E8%B6%8A%E6%9D%A5%E8%B6%8A%E5%A4%9A%E4%BA%86%23) `952.1K 🔥` `NEW`
1. [济滨高铁今天通车](https://s.weibo.com/weibo?q=%23%E6%B5%8E%E6%BB%A8%E9%AB%98%E9%93%81%E4%BB%8A%E5%A4%A9%E9%80%9A%E8%BD%A6%23) `769.4K 🔥` `NEW`
1. [范伟搭出乐高新年](https://s.weibo.com/weibo?q=%23%E8%8C%83%E4%BC%9F%E6%90%AD%E5%87%BA%E4%B9%90%E9%AB%98%E6%96%B0%E5%B9%B4%23) `707.4K 🔥` `NEW`
1. [科学家发现幽门螺杆菌天然抗体](https://s.weibo.com/weibo?q=%23%E7%A7%91%E5%AD%A6%E5%AE%B6%E5%8F%91%E7%8E%B0%E5%B9%BD%E9%97%A8%E8%9E%BA%E6%9D%86%E8%8F%8C%E5%A4%A9%E7%84%B6%E6%8A%97%E4%BD%93%23) `683.3K 🔥` `NEW`
1. [39.9元一斤卤牛肉竟是纯猪肉](https://s.weibo.com/weibo?q=%2339.9%E5%85%83%E4%B8%80%E6%96%A4%E5%8D%A4%E7%89%9B%E8%82%89%E7%AB%9F%E6%98%AF%E7%BA%AF%E7%8C%AA%E8%82%89%23) `342.6K 🔥` `NEW`
1. [那英唱了王菲的主角](https://s.weibo.com/weibo?q=%23%E9%82%A3%E8%8B%B1%E5%94%B1%E4%BA%86%E7%8E%8B%E8%8F%B2%E7%9A%84%E4%B8%BB%E8%A7%92%23) `336.9K 🔥` `NEW`
1. [一年一度笑声大会](https://s.weibo.com/weibo?q=%23%E4%B8%80%E5%B9%B4%E4%B8%80%E5%BA%A6%E7%AC%91%E5%A3%B0%E5%A4%A7%E4%BC%9A%23) `283.5K 🔥` `NEW`
1. [王楚钦接住了向鹏挑来的高球](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E6%A5%9A%E9%92%A6%E6%8E%A5%E4%BD%8F%E4%BA%86%E5%90%91%E9%B9%8F%E6%8C%91%E6%9D%A5%E7%9A%84%E9%AB%98%E7%90%83%23) `283.1K 🔥` `NEW`
1. [王者瑶霜冬藏皮肤PV](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E8%80%85%E7%91%B6%E9%9C%9C%E5%86%AC%E8%97%8F%E7%9A%AE%E8%82%A4PV%23) `282.4K 🔥` `NEW`
1. [女子捡2.7万元手机称损坏已丢弃](https://s.weibo.com/weibo?q=%23%E5%A5%B3%E5%AD%90%E6%8D%A12.7%E4%B8%87%E5%85%83%E6%89%8B%E6%9C%BA%E7%A7%B0%E6%8D%9F%E5%9D%8F%E5%B7%B2%E4%B8%A2%E5%BC%83%23) `282.2K 🔥` `NEW`
1. [一个综艺咋闹成这样了](https://s.weibo.com/weibo?q=%23%E4%B8%80%E4%B8%AA%E7%BB%BC%E8%89%BA%E5%92%8B%E9%97%B9%E6%88%90%E8%BF%99%E6%A0%B7%E4%BA%86%23) `281.5K 🔥` `NEW`
1. [华晨宇肋骨摔断了](https://s.weibo.com/weibo?q=%23%E5%8D%8E%E6%99%A8%E5%AE%87%E8%82%8B%E9%AA%A8%E6%91%94%E6%96%AD%E4%BA%86%23) `281.0K 🔥` `NEW`
1. [厉娜 唱功](https://s.weibo.com/weibo?q=%23%E5%8E%89%E5%A8%9C%20%E5%94%B1%E5%8A%9F%23) `280.2K 🔥` `NEW`
1. [虹桥机场千余叫车仅35名司机](https://s.weibo.com/weibo?q=%23%E8%99%B9%E6%A1%A5%E6%9C%BA%E5%9C%BA%E5%8D%83%E4%BD%99%E5%8F%AB%E8%BD%A6%E4%BB%8535%E5%90%8D%E5%8F%B8%E6%9C%BA%23) `279.7K 🔥` `NEW`
1. [迪士尼在逃公主](https://s.weibo.com/weibo?q=%23%E8%BF%AA%E5%A3%AB%E5%B0%BC%E5%9C%A8%E9%80%83%E5%85%AC%E4%B8%BB%23) `278.9K 🔥` `NEW`
1. [PEL选手挂牌名单公示](https://s.weibo.com/weibo?q=%23PEL%E9%80%89%E6%89%8B%E6%8C%82%E7%89%8C%E5%90%8D%E5%8D%95%E5%85%AC%E7%A4%BA%23) `278.5K 🔥` `NEW`
1. [孙凡清演技](https://s.weibo.com/weibo?q=%23%E5%AD%99%E5%87%A1%E6%B8%85%E6%BC%94%E6%8A%80%23) `277.8K 🔥` `NEW`
1. [古巴](https://s.weibo.com/weibo?q=%23%E5%8F%A4%E5%B7%B4%23) `277.5K 🔥` `NEW`
1. [美军舰距古巴海岸仅12公里](https://s.weibo.com/weibo?q=%23%E7%BE%8E%E5%86%9B%E8%88%B0%E8%B7%9D%E5%8F%A4%E5%B7%B4%E6%B5%B7%E5%B2%B8%E4%BB%8512%E5%85%AC%E9%87%8C%23) `276.9K 🔥` `NEW`
1. [青稚刺激杯单局MVP](https://s.weibo.com/weibo?q=%23%E9%9D%92%E7%A8%9A%E5%88%BA%E6%BF%80%E6%9D%AF%E5%8D%95%E5%B1%80MVP%23) `275.5K 🔥` `NEW`
1. [黄晓明 闹太套去你的](https://s.weibo.com/weibo?q=%23%E9%BB%84%E6%99%93%E6%98%8E%20%E9%97%B9%E5%A4%AA%E5%A5%97%E5%8E%BB%E4%BD%A0%E7%9A%84%23) `275.1K 🔥` `NEW`
1. [白小纯不补强就放人](https://s.weibo.com/weibo?q=%23%E7%99%BD%E5%B0%8F%E7%BA%AF%E4%B8%8D%E8%A1%A5%E5%BC%BA%E5%B0%B1%E6%94%BE%E4%BA%BA%23) `274.6K 🔥` `NEW`
1. [林更新虞书欣澄清恋情传闻](https://s.weibo.com/weibo?q=%23%E6%9E%97%E6%9B%B4%E6%96%B0%E8%99%9E%E4%B9%A6%E6%AC%A3%E6%BE%84%E6%B8%85%E6%81%8B%E6%83%85%E4%BC%A0%E9%97%BB%23) `274.2K 🔥` `NEW`
1. [韩国前总统千金离婚分走47亿](https://s.weibo.com/weibo?q=%23%E9%9F%A9%E5%9B%BD%E5%89%8D%E6%80%BB%E7%BB%9F%E5%8D%83%E9%87%91%E7%A6%BB%E5%A9%9A%E5%88%86%E8%B5%B047%E4%BA%BF%23) `266.9K 🔥` `NEW`
1. [上海出租车司机考证场场爆满](https://s.weibo.com/weibo?q=%23%E4%B8%8A%E6%B5%B7%E5%87%BA%E7%A7%9F%E8%BD%A6%E5%8F%B8%E6%9C%BA%E8%80%83%E8%AF%81%E5%9C%BA%E5%9C%BA%E7%88%86%E6%BB%A1%23) `264.9K 🔥` `NEW`
1. [青稚淘汰榜第二](https://s.weibo.com/weibo?q=%23%E9%9D%92%E7%A8%9A%E6%B7%98%E6%B1%B0%E6%A6%9C%E7%AC%AC%E4%BA%8C%23) `264.9K 🔥` `NEW`
1. [总在凌晨2到4点醒可能是身体在求救](https://s.weibo.com/weibo?q=%23%E6%80%BB%E5%9C%A8%E5%87%8C%E6%99%A82%E5%88%B04%E7%82%B9%E9%86%92%E5%8F%AF%E8%83%BD%E6%98%AF%E8%BA%AB%E4%BD%93%E5%9C%A8%E6%B1%82%E6%95%91%23) `264.7K 🔥` `NEW`
1. [金价暴跌金饰还卖1095元](https://s.weibo.com/weibo?q=%23%E9%87%91%E4%BB%B7%E6%9A%B4%E8%B7%8C%E9%87%91%E9%A5%B0%E8%BF%98%E5%8D%961095%E5%85%83%23) `261.0K 🔥` `NEW`
1. [一诺语音](https://s.weibo.com/weibo?q=%23%E4%B8%80%E8%AF%BA%E8%AF%AD%E9%9F%B3%23) `257.4K 🔥` `NEW`
1. [多方回应百斤成人踩孩子做康复](https://s.weibo.com/weibo?q=%23%E5%A4%9A%E6%96%B9%E5%9B%9E%E5%BA%94%E7%99%BE%E6%96%A4%E6%88%90%E4%BA%BA%E8%B8%A9%E5%AD%A9%E5%AD%90%E5%81%9A%E5%BA%B7%E5%A4%8D%23) `249.5K 🔥` `NEW`
1. [一诺说戈娅FMVP皮肤手感很好](https://s.weibo.com/weibo?q=%23%E4%B8%80%E8%AF%BA%E8%AF%B4%E6%88%88%E5%A8%85FMVP%E7%9A%AE%E8%82%A4%E6%89%8B%E6%84%9F%E5%BE%88%E5%A5%BD%23) `248.9K 🔥` `NEW`
1. [王楚然热巴后第二个综艺大爆流量花](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E6%A5%9A%E7%84%B6%E7%83%AD%E5%B7%B4%E5%90%8E%E7%AC%AC%E4%BA%8C%E4%B8%AA%E7%BB%BC%E8%89%BA%E5%A4%A7%E7%88%86%E6%B5%81%E9%87%8F%E8%8A%B1%23) `247.9K 🔥` `NEW`
1. [个人税费](https://s.weibo.com/weibo?q=%23%E4%B8%AA%E4%BA%BA%E7%A8%8E%E8%B4%B9%23) `231.4K 🔥` `NEW`
1. [汪苏泷演唱会看台有大炮](https://s.weibo.com/weibo?q=%23%E6%B1%AA%E8%8B%8F%E6%B3%B7%E6%BC%94%E5%94%B1%E4%BC%9A%E7%9C%8B%E5%8F%B0%E6%9C%89%E5%A4%A7%E7%82%AE%23) `228.1K 🔥` `NEW`
1. [追竞在浙江诸暨追到大结果](https://s.weibo.com/weibo?q=%23%E8%BF%BD%E7%AB%9E%E5%9C%A8%E6%B5%99%E6%B1%9F%E8%AF%B8%E6%9A%A8%E8%BF%BD%E5%88%B0%E5%A4%A7%E7%BB%93%E6%9E%9C%23) `225.6K 🔥` `NEW`
1. [辛芷蕾听到李宇春说有午餐肉的反应](https://s.weibo.com/weibo?q=%23%E8%BE%9B%E8%8A%B7%E8%95%BE%E5%90%AC%E5%88%B0%E6%9D%8E%E5%AE%87%E6%98%A5%E8%AF%B4%E6%9C%89%E5%8D%88%E9%A4%90%E8%82%89%E7%9A%84%E5%8F%8D%E5%BA%94%23) `224.9K 🔥` `NEW`
1. [曝王楚然工作人员朋友圈没有发绿茶](https://s.weibo.com/weibo?q=%23%E6%9B%9D%E7%8E%8B%E6%A5%9A%E7%84%B6%E5%B7%A5%E4%BD%9C%E4%BA%BA%E5%91%98%E6%9C%8B%E5%8F%8B%E5%9C%88%E6%B2%A1%E6%9C%89%E5%8F%91%E7%BB%BF%E8%8C%B6%23) `218.3K 🔥` `NEW`
1. [白小纯青稚33雕稳健跨年陪看](https://s.weibo.com/weibo?q=%23%E7%99%BD%E5%B0%8F%E7%BA%AF%E9%9D%92%E7%A8%9A33%E9%9B%95%E7%A8%B3%E5%81%A5%E8%B7%A8%E5%B9%B4%E9%99%AA%E7%9C%8B%23) `207.8K 🔥` `NEW`
1. [山东魏桥vs黄石东楚](https://s.weibo.com/weibo?q=%23%E5%B1%B1%E4%B8%9C%E9%AD%8F%E6%A1%A5vs%E9%BB%84%E7%9F%B3%E4%B8%9C%E6%A5%9A%23) `204.4K 🔥` `NEW`
1. [丁程鑫刘浩存互怼](https://s.weibo.com/weibo?q=%23%E4%B8%81%E7%A8%8B%E9%91%AB%E5%88%98%E6%B5%A9%E5%AD%98%E4%BA%92%E6%80%BC%23) `202.7K 🔥` `NEW`
1. [刘雨昕张碧晨合唱匿名的朋友](https://s.weibo.com/weibo?q=%23%E5%88%98%E9%9B%A8%E6%98%95%E5%BC%A0%E7%A2%A7%E6%99%A8%E5%90%88%E5%94%B1%E5%8C%BF%E5%90%8D%E7%9A%84%E6%9C%8B%E5%8F%8B%23) `197.8K 🔥` `NEW`
1. [刺激杯成绩](https://s.weibo.com/weibo?q=%23%E5%88%BA%E6%BF%80%E6%9D%AF%E6%88%90%E7%BB%A9%23) `196.9K 🔥` `NEW`
1. [原来羽绒服充绒是这样充的](https://s.weibo.com/weibo?q=%23%E5%8E%9F%E6%9D%A5%E7%BE%BD%E7%BB%92%E6%9C%8D%E5%85%85%E7%BB%92%E6%98%AF%E8%BF%99%E6%A0%B7%E5%85%85%E7%9A%84%23) `190.6K 🔥` `NEW`
1. [颜如晶减肥3年省下14万饭钱](https://s.weibo.com/weibo?q=%23%E9%A2%9C%E5%A6%82%E6%99%B6%E5%87%8F%E8%82%A53%E5%B9%B4%E7%9C%81%E4%B8%8B14%E4%B8%87%E9%A5%AD%E9%92%B1%23) `164.1K 🔥` `NEW`
1. [高叶问辛芷蕾的牙刷是不是酒店顺的](https://s.weibo.com/weibo?q=%23%E9%AB%98%E5%8F%B6%E9%97%AE%E8%BE%9B%E8%8A%B7%E8%95%BE%E7%9A%84%E7%89%99%E5%88%B7%E6%98%AF%E4%B8%8D%E6%98%AF%E9%85%92%E5%BA%97%E9%A1%BA%E7%9A%84%23) `147.1K 🔥` `NEW`
1. [王楚钦等助山东魏桥队晋级乒超男团决赛](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E6%A5%9A%E9%92%A6%E7%AD%89%E5%8A%A9%E5%B1%B1%E4%B8%9C%E9%AD%8F%E6%A1%A5%E9%98%9F%E6%99%8B%E7%BA%A7%E4%B9%92%E8%B6%85%E7%94%B7%E5%9B%A2%E5%86%B3%E8%B5%9B%23) `142.4K 🔥` `NEW`
1. [梁靖崑1比2温瑞博](https://s.weibo.com/weibo?q=%23%E6%A2%81%E9%9D%96%E5%B4%911%E6%AF%942%E6%B8%A9%E7%91%9E%E5%8D%9A%23) `141.6K 🔥` `NEW`
1. [施乐柯达居然被AI救活了](https://s.weibo.com/weibo?q=%23%E6%96%BD%E4%B9%90%E6%9F%AF%E8%BE%BE%E5%B1%85%E7%84%B6%E8%A2%ABAI%E6%95%91%E6%B4%BB%E4%BA%86%23) `141.6K 🔥` `NEW`
1. [豆包反复提醒男子就医查出颅内出血](https://s.weibo.com/weibo?q=%23%E8%B1%86%E5%8C%85%E5%8F%8D%E5%A4%8D%E6%8F%90%E9%86%92%E7%94%B7%E5%AD%90%E5%B0%B1%E5%8C%BB%E6%9F%A5%E5%87%BA%E9%A2%85%E5%86%85%E5%87%BA%E8%A1%80%23) `276.2K 🔥` `+138%`
1. [海底捞 金晨](https://s.weibo.com/weibo?q=%23%E6%B5%B7%E5%BA%95%E6%8D%9E%20%E9%87%91%E6%99%A8%23) `169.2K 🔥` `-35%`

Updated at 2026-12-26 22:04:15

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
