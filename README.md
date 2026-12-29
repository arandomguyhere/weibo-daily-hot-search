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

1. [长白头发可能是身体在保护你](https://s.weibo.com/weibo?q=%23%E9%95%BF%E7%99%BD%E5%A4%B4%E5%8F%91%E5%8F%AF%E8%83%BD%E6%98%AF%E8%BA%AB%E4%BD%93%E5%9C%A8%E4%BF%9D%E6%8A%A4%E4%BD%A0%23) `90.3K 🔥` `NEW`
1. [内娱拍不出的上位感AI短剧给了](https://s.weibo.com/weibo?q=%23%E5%86%85%E5%A8%B1%E6%8B%8D%E4%B8%8D%E5%87%BA%E7%9A%84%E4%B8%8A%E4%BD%8D%E6%84%9FAI%E7%9F%AD%E5%89%A7%E7%BB%99%E4%BA%86%23) `78.4K 🔥` `NEW`
1. [一组数据感知中国经济发展活力](https://s.weibo.com/weibo?q=%23%E4%B8%80%E7%BB%84%E6%95%B0%E6%8D%AE%E6%84%9F%E7%9F%A5%E4%B8%AD%E5%9B%BD%E7%BB%8F%E6%B5%8E%E5%8F%91%E5%B1%95%E6%B4%BB%E5%8A%9B%23) `70.4K 🔥` `NEW`
1. [王天辰郭晓婷吻戏激烈](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E5%A4%A9%E8%BE%B0%E9%83%AD%E6%99%93%E5%A9%B7%E5%90%BB%E6%88%8F%E6%BF%80%E7%83%88%23) `64.1K 🔥` `NEW`
1. [谭秦东曾说当年是被校友举报](https://s.weibo.com/weibo?q=%23%E8%B0%AD%E7%A7%A6%E4%B8%9C%E6%9B%BE%E8%AF%B4%E5%BD%93%E5%B9%B4%E6%98%AF%E8%A2%AB%E6%A0%A1%E5%8F%8B%E4%B8%BE%E6%8A%A5%23) `53.5K 🔥` `NEW`
1. [杨超越一直聊八卦被限流](https://s.weibo.com/weibo?q=%23%E6%9D%A8%E8%B6%85%E8%B6%8A%E4%B8%80%E7%9B%B4%E8%81%8A%E5%85%AB%E5%8D%A6%E8%A2%AB%E9%99%90%E6%B5%81%23) `53.5K 🔥` `NEW`
1. [易烊千玺说上千问给新年开好头](https://s.weibo.com/weibo?q=%23%E6%98%93%E7%83%8A%E5%8D%83%E7%8E%BA%E8%AF%B4%E4%B8%8A%E5%8D%83%E9%97%AE%E7%BB%99%E6%96%B0%E5%B9%B4%E5%BC%80%E5%A5%BD%E5%A4%B4%23) `53.4K 🔥` `NEW`
1. [金晨路人缘](https://s.weibo.com/weibo?q=%23%E9%87%91%E6%99%A8%E8%B7%AF%E4%BA%BA%E7%BC%98%23) `53.4K 🔥` `NEW`
1. [谭秦东去世妻子发讣告](https://s.weibo.com/weibo?q=%23%E8%B0%AD%E7%A7%A6%E4%B8%9C%E5%8E%BB%E4%B8%96%E5%A6%BB%E5%AD%90%E5%8F%91%E8%AE%A3%E5%91%8A%23) `53.3K 🔥` `NEW`
1. [发现AI的浓度越来越高了](https://s.weibo.com/weibo?q=%23%E5%8F%91%E7%8E%B0AI%E7%9A%84%E6%B5%93%E5%BA%A6%E8%B6%8A%E6%9D%A5%E8%B6%8A%E9%AB%98%E4%BA%86%23) `53.3K 🔥` `NEW`
1. [文王回应整容](https://s.weibo.com/weibo?q=%23%E6%96%87%E7%8E%8B%E5%9B%9E%E5%BA%94%E6%95%B4%E5%AE%B9%23) `53.2K 🔥` `NEW`
1. [嗯哼男版霍思燕](https://s.weibo.com/weibo?q=%23%E5%97%AF%E5%93%BC%E7%94%B7%E7%89%88%E9%9C%8D%E6%80%9D%E7%87%95%23) `53.1K 🔥` `NEW`
1. [国补](https://s.weibo.com/weibo?q=%23%E5%9B%BD%E8%A1%A5%23) `53.1K 🔥` `NEW`
1. [鸿茅药酒事件后谭秦东接受精神治疗](https://s.weibo.com/weibo?q=%23%E9%B8%BF%E8%8C%85%E8%8D%AF%E9%85%92%E4%BA%8B%E4%BB%B6%E5%90%8E%E8%B0%AD%E7%A7%A6%E4%B8%9C%E6%8E%A5%E5%8F%97%E7%B2%BE%E7%A5%9E%E6%B2%BB%E7%96%97%23) `53.0K 🔥` `NEW`
1. [朴灿烈澄清](https://s.weibo.com/weibo?q=%23%E6%9C%B4%E7%81%BF%E7%83%88%E6%BE%84%E6%B8%85%23) `53.0K 🔥` `NEW`
1. [2027燃油车退出国补](https://s.weibo.com/weibo?q=%232027%E7%87%83%E6%B2%B9%E8%BD%A6%E9%80%80%E5%87%BA%E5%9B%BD%E8%A1%A5%23) `53.0K 🔥` `NEW`
1. [于正吐槽后会友期不真实](https://s.weibo.com/weibo?q=%23%E4%BA%8E%E6%AD%A3%E5%90%90%E6%A7%BD%E5%90%8E%E4%BC%9A%E5%8F%8B%E6%9C%9F%E4%B8%8D%E7%9C%9F%E5%AE%9E%23) `52.9K 🔥` `NEW`
1. [鸿茅官方店铺恢复商品链接](https://s.weibo.com/weibo?q=%23%E9%B8%BF%E8%8C%85%E5%AE%98%E6%96%B9%E5%BA%97%E9%93%BA%E6%81%A2%E5%A4%8D%E5%95%86%E5%93%81%E9%93%BE%E6%8E%A5%23) `52.7K 🔥` `NEW`
1. [喜羊羊为何没成春晚吉祥物](https://s.weibo.com/weibo?q=%23%E5%96%9C%E7%BE%8A%E7%BE%8A%E4%B8%BA%E4%BD%95%E6%B2%A1%E6%88%90%E6%98%A5%E6%99%9A%E5%90%89%E7%A5%A5%E7%89%A9%23) `52.6K 🔥` `NEW`
1. [谭秦东本月初仍在讨论槟榔危害](https://s.weibo.com/weibo?q=%23%E8%B0%AD%E7%A7%A6%E4%B8%9C%E6%9C%AC%E6%9C%88%E5%88%9D%E4%BB%8D%E5%9C%A8%E8%AE%A8%E8%AE%BA%E6%A7%9F%E6%A6%94%E5%8D%B1%E5%AE%B3%23) `52.4K 🔥` `NEW`
1. [古巴问题或成中俄美关系新变量](https://s.weibo.com/weibo?q=%23%E5%8F%A4%E5%B7%B4%E9%97%AE%E9%A2%98%E6%88%96%E6%88%90%E4%B8%AD%E4%BF%84%E7%BE%8E%E5%85%B3%E7%B3%BB%E6%96%B0%E5%8F%98%E9%87%8F%23) `52.2K 🔥` `NEW`
1. [2027年手机国补正式退出](https://s.weibo.com/weibo?q=%232027%E5%B9%B4%E6%89%8B%E6%9C%BA%E5%9B%BD%E8%A1%A5%E6%AD%A3%E5%BC%8F%E9%80%80%E5%87%BA%23) `52.2K 🔥` `NEW`
1. [张维伊赚点钱都给董璇花了](https://s.weibo.com/weibo?q=%23%E5%BC%A0%E7%BB%B4%E4%BC%8A%E8%B5%9A%E7%82%B9%E9%92%B1%E9%83%BD%E7%BB%99%E8%91%A3%E7%92%87%E8%8A%B1%E4%BA%86%23) `49.6K 🔥` `NEW`
1. [张萌回应后会友期有剧本吗](https://s.weibo.com/weibo?q=%23%E5%BC%A0%E8%90%8C%E5%9B%9E%E5%BA%94%E5%90%8E%E4%BC%9A%E5%8F%8B%E6%9C%9F%E6%9C%89%E5%89%A7%E6%9C%AC%E5%90%97%23) `49.2K 🔥` `NEW`
1. [41万卖儿子画有人问还在吗](https://s.weibo.com/weibo?q=%2341%E4%B8%87%E5%8D%96%E5%84%BF%E5%AD%90%E7%94%BB%E6%9C%89%E4%BA%BA%E9%97%AE%E8%BF%98%E5%9C%A8%E5%90%97%23) `41.5K 🔥` `NEW`
1. [无畏直播](https://s.weibo.com/weibo?q=%23%E6%97%A0%E7%95%8F%E7%9B%B4%E6%92%AD%23) `40.5K 🔥` `NEW`
1. [感觉赵又廷好想牵高圆圆的手](https://s.weibo.com/weibo?q=%23%E6%84%9F%E8%A7%89%E8%B5%B5%E5%8F%88%E5%BB%B7%E5%A5%BD%E6%83%B3%E7%89%B5%E9%AB%98%E5%9C%86%E5%9C%86%E7%9A%84%E6%89%8B%23) `40.4K 🔥` `NEW`
1. [优化消费品以旧换新实施方式](https://s.weibo.com/weibo?q=%23%E4%BC%98%E5%8C%96%E6%B6%88%E8%B4%B9%E5%93%81%E4%BB%A5%E6%97%A7%E6%8D%A2%E6%96%B0%E5%AE%9E%E6%96%BD%E6%96%B9%E5%BC%8F%23) `40.0K 🔥` `NEW`
1. [王楚钦感谢大家一年又一年的陪伴](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E6%A5%9A%E9%92%A6%E6%84%9F%E8%B0%A2%E5%A4%A7%E5%AE%B6%E4%B8%80%E5%B9%B4%E5%8F%88%E4%B8%80%E5%B9%B4%E7%9A%84%E9%99%AA%E4%BC%B4%23) `40.0K 🔥` `NEW`
1. [AI越来越聪明我们咋越来越忙](https://s.weibo.com/weibo?q=%23AI%E8%B6%8A%E6%9D%A5%E8%B6%8A%E8%81%AA%E6%98%8E%E6%88%91%E4%BB%AC%E5%92%8B%E8%B6%8A%E6%9D%A5%E8%B6%8A%E5%BF%99%23) `39.2K 🔥` `NEW`
1. [2026中国体育十大新闻](https://s.weibo.com/weibo?q=%232026%E4%B8%AD%E5%9B%BD%E4%BD%93%E8%82%B2%E5%8D%81%E5%A4%A7%E6%96%B0%E9%97%BB%23) `38.9K 🔥` `NEW`
1. [朴灿烈 赵贤善](https://s.weibo.com/weibo?q=%23%E6%9C%B4%E7%81%BF%E7%83%88%20%E8%B5%B5%E8%B4%A4%E5%96%84%23) `38.6K 🔥` `NEW`
1. [谭秦东曾说鸿茅药酒事件是被老天选中](https://s.weibo.com/weibo?q=%23%E8%B0%AD%E7%A7%A6%E4%B8%9C%E6%9B%BE%E8%AF%B4%E9%B8%BF%E8%8C%85%E8%8D%AF%E9%85%92%E4%BA%8B%E4%BB%B6%E6%98%AF%E8%A2%AB%E8%80%81%E5%A4%A9%E9%80%89%E4%B8%AD%23) `38.1K 🔥` `NEW`
1. [谭秦东被羁押97天](https://s.weibo.com/weibo?q=%23%E8%B0%AD%E7%A7%A6%E4%B8%9C%E8%A2%AB%E7%BE%81%E6%8A%BC97%E5%A4%A9%23) `37.9K 🔥` `NEW`
1. [天霸](https://s.weibo.com/weibo?q=%23%E5%A4%A9%E9%9C%B8%23) `37.4K 🔥` `NEW`
1. [白小纯青稚九尾TOP3](https://s.weibo.com/weibo?q=%23%E7%99%BD%E5%B0%8F%E7%BA%AF%E9%9D%92%E7%A8%9A%E4%B9%9D%E5%B0%BETOP3%23) `35.2K 🔥` `NEW`
1. [AI黑客偷钱损失谁承担](https://s.weibo.com/weibo?q=%23AI%E9%BB%91%E5%AE%A2%E5%81%B7%E9%92%B1%E6%8D%9F%E5%A4%B1%E8%B0%81%E6%89%BF%E6%8B%85%23) `34.6K 🔥` `NEW`
1. [爷爷被爷爷的爷爷教育了](https://s.weibo.com/weibo?q=%23%E7%88%B7%E7%88%B7%E8%A2%AB%E7%88%B7%E7%88%B7%E7%9A%84%E7%88%B7%E7%88%B7%E6%95%99%E8%82%B2%E4%BA%86%23) `33.2K 🔥` `NEW`
1. [谭秦东曾说1天需吃8种药](https://s.weibo.com/weibo?q=%23%E8%B0%AD%E7%A7%A6%E4%B8%9C%E6%9B%BE%E8%AF%B41%E5%A4%A9%E9%9C%80%E5%90%838%E7%A7%8D%E8%8D%AF%23) `32.9K 🔥` `NEW`
1. [周杰伦单曲摇滚圣徒上线](https://s.weibo.com/weibo?q=%23%E5%91%A8%E6%9D%B0%E4%BC%A6%E5%8D%95%E6%9B%B2%E6%91%87%E6%BB%9A%E5%9C%A3%E5%BE%92%E4%B8%8A%E7%BA%BF%23) `32.8K 🔥` `NEW`
1. [AI黑客打穿50多家银企通道](https://s.weibo.com/weibo?q=%23AI%E9%BB%91%E5%AE%A2%E6%89%93%E7%A9%BF50%E5%A4%9A%E5%AE%B6%E9%93%B6%E4%BC%81%E9%80%9A%E9%81%93%23) `32.8K 🔥` `NEW`
1. [刘浩存黄轩就是教科书版的大大方方](https://s.weibo.com/weibo?q=%23%E5%88%98%E6%B5%A9%E5%AD%98%E9%BB%84%E8%BD%A9%E5%B0%B1%E6%98%AF%E6%95%99%E7%A7%91%E4%B9%A6%E7%89%88%E7%9A%84%E5%A4%A7%E5%A4%A7%E6%96%B9%E6%96%B9%23) `32.1K 🔥` `NEW`
1. [周深四个月把橘猫养成橘猪](https://s.weibo.com/weibo?q=%23%E5%91%A8%E6%B7%B1%E5%9B%9B%E4%B8%AA%E6%9C%88%E6%8A%8A%E6%A9%98%E7%8C%AB%E5%85%BB%E6%88%90%E6%A9%98%E7%8C%AA%23) `30.2K 🔥` `NEW`
1. [青稚PEL运动会旋转桶游戏](https://s.weibo.com/weibo?q=%23%E9%9D%92%E7%A8%9APEL%E8%BF%90%E5%8A%A8%E4%BC%9A%E6%97%8B%E8%BD%AC%E6%A1%B6%E6%B8%B8%E6%88%8F%23) `29.8K 🔥` `NEW`
1. [养猫后发现自己像讨厌的家长](https://s.weibo.com/weibo?q=%23%E5%85%BB%E7%8C%AB%E5%90%8E%E5%8F%91%E7%8E%B0%E8%87%AA%E5%B7%B1%E5%83%8F%E8%AE%A8%E5%8E%8C%E7%9A%84%E5%AE%B6%E9%95%BF%23) `29.1K 🔥` `NEW`
1. [花稚](https://s.weibo.com/weibo?q=%23%E8%8A%B1%E7%A8%9A%23) `28.9K 🔥` `NEW`
1. [谭秦东曾称鸿茅药酒不治病](https://s.weibo.com/weibo?q=%23%E8%B0%AD%E7%A7%A6%E4%B8%9C%E6%9B%BE%E7%A7%B0%E9%B8%BF%E8%8C%85%E8%8D%AF%E9%85%92%E4%B8%8D%E6%B2%BB%E7%97%85%23) `28.9K 🔥` `NEW`
1. [喜人十大名著诞生](https://s.weibo.com/weibo?q=%23%E5%96%9C%E4%BA%BA%E5%8D%81%E5%A4%A7%E5%90%8D%E8%91%97%E8%AF%9E%E7%94%9F%23) `28.9K 🔥` `NEW`
1. [两对夫妻拼车自驾318到波密散伙](https://s.weibo.com/weibo?q=%23%E4%B8%A4%E5%AF%B9%E5%A4%AB%E5%A6%BB%E6%8B%BC%E8%BD%A6%E8%87%AA%E9%A9%BE318%E5%88%B0%E6%B3%A2%E5%AF%86%E6%95%A3%E4%BC%99%23) `28.9K 🔥` `NEW`
1. [央企增持股票稳市](https://s.weibo.com/weibo?q=%23%E5%A4%AE%E4%BC%81%E5%A2%9E%E6%8C%81%E8%82%A1%E7%A5%A8%E7%A8%B3%E5%B8%82%23) `28.9K 🔥` `NEW`
1. [手机补贴或靠厂商与地方接力](https://s.weibo.com/weibo?q=%23%E6%89%8B%E6%9C%BA%E8%A1%A5%E8%B4%B4%E6%88%96%E9%9D%A0%E5%8E%82%E5%95%86%E4%B8%8E%E5%9C%B0%E6%96%B9%E6%8E%A5%E5%8A%9B%23) `28.9K 🔥` `NEW`

Updated at 2026-12-30 04:08:50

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
