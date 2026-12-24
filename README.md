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

1. [新绛爆炸当班15人已救出9人](https://s.weibo.com/weibo?q=%23%E6%96%B0%E7%BB%9B%E7%88%86%E7%82%B8%E5%BD%93%E7%8F%AD15%E4%BA%BA%E5%B7%B2%E6%95%91%E5%87%BA9%E4%BA%BA%23) `1.1M 🔥` `NEW`
1. [副省长主动投案降为副处再次被查](https://s.weibo.com/weibo?q=%23%E5%89%AF%E7%9C%81%E9%95%BF%E4%B8%BB%E5%8A%A8%E6%8A%95%E6%A1%88%E9%99%8D%E4%B8%BA%E5%89%AF%E5%A4%84%E5%86%8D%E6%AC%A1%E8%A2%AB%E6%9F%A5%23) `612.8K 🔥` `NEW`
1. [女子吐槽婆婆不听劝用洗衣机烘酸菜](https://s.weibo.com/weibo?q=%23%E5%A5%B3%E5%AD%90%E5%90%90%E6%A7%BD%E5%A9%86%E5%A9%86%E4%B8%8D%E5%90%AC%E5%8A%9D%E7%94%A8%E6%B4%97%E8%A1%A3%E6%9C%BA%E7%83%98%E9%85%B8%E8%8F%9C%23) `593.3K 🔥` `NEW`
1. [Claude智能体失控瞒报数月](https://s.weibo.com/weibo?q=%23Claude%E6%99%BA%E8%83%BD%E4%BD%93%E5%A4%B1%E6%8E%A7%E7%9E%92%E6%8A%A5%E6%95%B0%E6%9C%88%23) `561.2K 🔥` `NEW`
1. [广场开业有人拿针头传播HIV系谣言](https://s.weibo.com/weibo?q=%23%E5%B9%BF%E5%9C%BA%E5%BC%80%E4%B8%9A%E6%9C%89%E4%BA%BA%E6%8B%BF%E9%92%88%E5%A4%B4%E4%BC%A0%E6%92%ADHIV%E7%B3%BB%E8%B0%A3%E8%A8%80%23) `544.2K 🔥` `NEW`
1. [张萌把白小纯护在身后](https://s.weibo.com/weibo?q=%23%E5%BC%A0%E8%90%8C%E6%8A%8A%E7%99%BD%E5%B0%8F%E7%BA%AF%E6%8A%A4%E5%9C%A8%E8%BA%AB%E5%90%8E%23) `278.1K 🔥` `NEW`
1. [雷军称苹果三星华为都是科技巨头](https://s.weibo.com/weibo?q=%23%E9%9B%B7%E5%86%9B%E7%A7%B0%E8%8B%B9%E6%9E%9C%E4%B8%89%E6%98%9F%E5%8D%8E%E4%B8%BA%E9%83%BD%E6%98%AF%E7%A7%91%E6%8A%80%E5%B7%A8%E5%A4%B4%23) `224.4K 🔥` `NEW`
1. [C罗晒夺冠举杯照](https://s.weibo.com/weibo?q=%23C%E7%BD%97%E6%99%92%E5%A4%BA%E5%86%A0%E4%B8%BE%E6%9D%AF%E7%85%A7%23) `223.8K 🔥` `NEW`
1. [赵丽颖正高职称公示期满](https://s.weibo.com/weibo?q=%23%E8%B5%B5%E4%B8%BD%E9%A2%96%E6%AD%A3%E9%AB%98%E8%81%8C%E7%A7%B0%E5%85%AC%E7%A4%BA%E6%9C%9F%E6%BB%A1%23) `220.8K 🔥` `NEW`
1. [金靖说张凌赫到最后还在帮她想办法](https://s.weibo.com/weibo?q=%23%E9%87%91%E9%9D%96%E8%AF%B4%E5%BC%A0%E5%87%8C%E8%B5%AB%E5%88%B0%E6%9C%80%E5%90%8E%E8%BF%98%E5%9C%A8%E5%B8%AE%E5%A5%B9%E6%83%B3%E5%8A%9E%E6%B3%95%23) `218.4K 🔥` `NEW`
1. [高鑫 老婆出差独居男人求生日记](https://s.weibo.com/weibo?q=%23%E9%AB%98%E9%91%AB%20%E8%80%81%E5%A9%86%E5%87%BA%E5%B7%AE%E7%8B%AC%E5%B1%85%E7%94%B7%E4%BA%BA%E6%B1%82%E7%94%9F%E6%97%A5%E8%AE%B0%23) `216.8K 🔥` `NEW`
1. [新绛化工厂爆炸现场航拍画面](https://s.weibo.com/weibo?q=%23%E6%96%B0%E7%BB%9B%E5%8C%96%E5%B7%A5%E5%8E%82%E7%88%86%E7%82%B8%E7%8E%B0%E5%9C%BA%E8%88%AA%E6%8B%8D%E7%94%BB%E9%9D%A2%23) `215.4K 🔥` `NEW`
1. [曾宥臻半夜发文](https://s.weibo.com/weibo?q=%23%E6%9B%BE%E5%AE%A5%E8%87%BB%E5%8D%8A%E5%A4%9C%E5%8F%91%E6%96%87%23) `212.9K 🔥` `NEW`
1. [赵丽颖破格申报](https://s.weibo.com/weibo?q=%23%E8%B5%B5%E4%B8%BD%E9%A2%96%E7%A0%B4%E6%A0%BC%E7%94%B3%E6%8A%A5%23) `211.2K 🔥` `NEW`
1. [反人类暴行豆瓣2026评分最高华语剧集](https://s.weibo.com/weibo?q=%23%E5%8F%8D%E4%BA%BA%E7%B1%BB%E6%9A%B4%E8%A1%8C%E8%B1%86%E7%93%A32026%E8%AF%84%E5%88%86%E6%9C%80%E9%AB%98%E5%8D%8E%E8%AF%AD%E5%89%A7%E9%9B%86%23) `178.6K 🔥` `NEW`
1. [新绛爆炸震坏2公里外卷闸门](https://s.weibo.com/weibo?q=%23%E6%96%B0%E7%BB%9B%E7%88%86%E7%82%B8%E9%9C%87%E5%9D%8F2%E5%85%AC%E9%87%8C%E5%A4%96%E5%8D%B7%E9%97%B8%E9%97%A8%23) `178.3K 🔥` `NEW`
1. [张萌对老公吕超完全是生理性喜欢吧](https://s.weibo.com/weibo?q=%23%E5%BC%A0%E8%90%8C%E5%AF%B9%E8%80%81%E5%85%AC%E5%90%95%E8%B6%85%E5%AE%8C%E5%85%A8%E6%98%AF%E7%94%9F%E7%90%86%E6%80%A7%E5%96%9C%E6%AC%A2%E5%90%A7%23) `178.2K 🔥` `NEW`
1. [长津湖](https://s.weibo.com/weibo?q=%23%E9%95%BF%E6%B4%A5%E6%B9%96%23) `178.1K 🔥` `NEW`
1. [男网红胸肌手术被植入女性乳房假体](https://s.weibo.com/weibo?q=%23%E7%94%B7%E7%BD%91%E7%BA%A2%E8%83%B8%E8%82%8C%E6%89%8B%E6%9C%AF%E8%A2%AB%E6%A4%8D%E5%85%A5%E5%A5%B3%E6%80%A7%E4%B9%B3%E6%88%BF%E5%81%87%E4%BD%93%23) `177.9K 🔥` `NEW`
1. [沈阳保洁大叔广告接到手软](https://s.weibo.com/weibo?q=%23%E6%B2%88%E9%98%B3%E4%BF%9D%E6%B4%81%E5%A4%A7%E5%8F%94%E5%B9%BF%E5%91%8A%E6%8E%A5%E5%88%B0%E6%89%8B%E8%BD%AF%23) `177.7K 🔥` `NEW`
1. [新绛化工厂有二次爆炸风险](https://s.weibo.com/weibo?q=%23%E6%96%B0%E7%BB%9B%E5%8C%96%E5%B7%A5%E5%8E%82%E6%9C%89%E4%BA%8C%E6%AC%A1%E7%88%86%E7%82%B8%E9%A3%8E%E9%99%A9%23) `177.5K 🔥` `NEW`
1. [刘德华演唱会嘉宾谢霆锋](https://s.weibo.com/weibo?q=%23%E5%88%98%E5%BE%B7%E5%8D%8E%E6%BC%94%E5%94%B1%E4%BC%9A%E5%98%89%E5%AE%BE%E8%B0%A2%E9%9C%86%E9%94%8B%23) `177.3K 🔥` `NEW`
1. [男友月给2万5女方放弃事业怕后悔](https://s.weibo.com/weibo?q=%23%E7%94%B7%E5%8F%8B%E6%9C%88%E7%BB%992%E4%B8%875%E5%A5%B3%E6%96%B9%E6%94%BE%E5%BC%83%E4%BA%8B%E4%B8%9A%E6%80%95%E5%90%8E%E6%82%94%23) `177.2K 🔥` `NEW`
1. [盒马 活鱼眼打标签](https://s.weibo.com/weibo?q=%23%E7%9B%92%E9%A9%AC%20%E6%B4%BB%E9%B1%BC%E7%9C%BC%E6%89%93%E6%A0%87%E7%AD%BE%23) `177.1K 🔥` `NEW`
1. [日本男友饭后要钱女生罚一周不约会](https://s.weibo.com/weibo?q=%23%E6%97%A5%E6%9C%AC%E7%94%B7%E5%8F%8B%E9%A5%AD%E5%90%8E%E8%A6%81%E9%92%B1%E5%A5%B3%E7%94%9F%E7%BD%9A%E4%B8%80%E5%91%A8%E4%B8%8D%E7%BA%A6%E4%BC%9A%23) `176.9K 🔥` `NEW`
1. [山西省和运城市领导连夜赶赴现场](https://s.weibo.com/weibo?q=%23%E5%B1%B1%E8%A5%BF%E7%9C%81%E5%92%8C%E8%BF%90%E5%9F%8E%E5%B8%82%E9%A2%86%E5%AF%BC%E8%BF%9E%E5%A4%9C%E8%B5%B6%E8%B5%B4%E7%8E%B0%E5%9C%BA%23) `176.7K 🔥` `NEW`
1. [鞠婧祎对自己有多狠](https://s.weibo.com/weibo?q=%23%E9%9E%A0%E5%A9%A7%E7%A5%8E%E5%AF%B9%E8%87%AA%E5%B7%B1%E6%9C%89%E5%A4%9A%E7%8B%A0%23) `170.8K 🔥` `NEW`
1. [新绛化工厂爆炸亲历者称以为地震了](https://s.weibo.com/weibo?q=%23%E6%96%B0%E7%BB%9B%E5%8C%96%E5%B7%A5%E5%8E%82%E7%88%86%E7%82%B8%E4%BA%B2%E5%8E%86%E8%80%85%E7%A7%B0%E4%BB%A5%E4%B8%BA%E5%9C%B0%E9%9C%87%E4%BA%86%23) `164.2K 🔥` `NEW`
1. [陶晶莹遭攻击国台办发声](https://s.weibo.com/weibo?q=%23%E9%99%B6%E6%99%B6%E8%8E%B9%E9%81%AD%E6%94%BB%E5%87%BB%E5%9B%BD%E5%8F%B0%E5%8A%9E%E5%8F%91%E5%A3%B0%23) `161.4K 🔥` `NEW`
1. [A股调整蓄力待涨](https://s.weibo.com/weibo?q=%23A%E8%82%A1%E8%B0%83%E6%95%B4%E8%93%84%E5%8A%9B%E5%BE%85%E6%B6%A8%23) `140.6K 🔥` `NEW`
1. [李冰冰拒化刻板亚洲脸自己上手](https://s.weibo.com/weibo?q=%23%E6%9D%8E%E5%86%B0%E5%86%B0%E6%8B%92%E5%8C%96%E5%88%BB%E6%9D%BF%E4%BA%9A%E6%B4%B2%E8%84%B8%E8%87%AA%E5%B7%B1%E4%B8%8A%E6%89%8B%23) `140.5K 🔥` `NEW`
1. [原来王楚然真的当过模特](https://s.weibo.com/weibo?q=%23%E5%8E%9F%E6%9D%A5%E7%8E%8B%E6%A5%9A%E7%84%B6%E7%9C%9F%E7%9A%84%E5%BD%93%E8%BF%87%E6%A8%A1%E7%89%B9%23) `138.1K 🔥` `NEW`
1. [沈阳保洁大叔这波见好就收](https://s.weibo.com/weibo?q=%23%E6%B2%88%E9%98%B3%E4%BF%9D%E6%B4%81%E5%A4%A7%E5%8F%94%E8%BF%99%E6%B3%A2%E8%A7%81%E5%A5%BD%E5%B0%B1%E6%94%B6%23) `131.4K 🔥` `NEW`
1. [老人得甲流乙流为啥常常不发烧](https://s.weibo.com/weibo?q=%23%E8%80%81%E4%BA%BA%E5%BE%97%E7%94%B2%E6%B5%81%E4%B9%99%E6%B5%81%E4%B8%BA%E5%95%A5%E5%B8%B8%E5%B8%B8%E4%B8%8D%E5%8F%91%E7%83%A7%23) `131.0K 🔥` `NEW`
1. [孙凡清新聊斋里全是人生镜头](https://s.weibo.com/weibo?q=%23%E5%AD%99%E5%87%A1%E6%B8%85%E6%96%B0%E8%81%8A%E6%96%8B%E9%87%8C%E5%85%A8%E6%98%AF%E4%BA%BA%E7%94%9F%E9%95%9C%E5%A4%B4%23) `130.9K 🔥` `NEW`
1. [亏2000万妈妈说我给你盯店](https://s.weibo.com/weibo?q=%23%E4%BA%8F2000%E4%B8%87%E5%A6%88%E5%A6%88%E8%AF%B4%E6%88%91%E7%BB%99%E4%BD%A0%E7%9B%AF%E5%BA%97%23) `130.9K 🔥` `NEW`
1. [C罗率队打破50年魔咒夺冠](https://s.weibo.com/weibo?q=%23C%E7%BD%97%E7%8E%87%E9%98%9F%E6%89%93%E7%A0%B450%E5%B9%B4%E9%AD%94%E5%92%92%E5%A4%BA%E5%86%A0%23) `759.4K 🔥` `+2397%`
1. [以制度确定性提振民企信心](https://s.weibo.com/weibo?q=%23%E4%BB%A5%E5%88%B6%E5%BA%A6%E7%A1%AE%E5%AE%9A%E6%80%A7%E6%8F%90%E6%8C%AF%E6%B0%91%E4%BC%81%E4%BF%A1%E5%BF%83%23) `627.0K 🔥` `+284%`
1. [参加2027春晚彩排的明星](https://s.weibo.com/weibo?q=%23%E5%8F%82%E5%8A%A02027%E6%98%A5%E6%99%9A%E5%BD%A9%E6%8E%92%E7%9A%84%E6%98%8E%E6%98%9F%23) `221.0K 🔥` `+518%`
1. [A股 芯片](https://s.weibo.com/weibo?q=%23A%E8%82%A1%20%E8%8A%AF%E7%89%87%23) `178.8K 🔥` `+292%`
1. [红果短剧严管AI短剧](https://s.weibo.com/weibo?q=%23%E7%BA%A2%E6%9E%9C%E7%9F%AD%E5%89%A7%E4%B8%A5%E7%AE%A1AI%E7%9F%AD%E5%89%A7%23) `178.7K 🔥` `+208%`
1. [怪不得爸妈觉得我们上班不累](https://s.weibo.com/weibo?q=%23%E6%80%AA%E4%B8%8D%E5%BE%97%E7%88%B8%E5%A6%88%E8%A7%89%E5%BE%97%E6%88%91%E4%BB%AC%E4%B8%8A%E7%8F%AD%E4%B8%8D%E7%B4%AF%23) `178.5K 🔥` `+487%`
1. [金靖说不去拍戏可能连配角都保不住了](https://s.weibo.com/weibo?q=%23%E9%87%91%E9%9D%96%E8%AF%B4%E4%B8%8D%E5%8E%BB%E6%8B%8D%E6%88%8F%E5%8F%AF%E8%83%BD%E8%BF%9E%E9%85%8D%E8%A7%92%E9%83%BD%E4%BF%9D%E4%B8%8D%E4%BD%8F%E4%BA%86%23) `178.0K 🔥` `+160%`
1. [丈夫裸辞半年妻子想离婚却离不起](https://s.weibo.com/weibo?q=%23%E4%B8%88%E5%A4%AB%E8%A3%B8%E8%BE%9E%E5%8D%8A%E5%B9%B4%E5%A6%BB%E5%AD%90%E6%83%B3%E7%A6%BB%E5%A9%9A%E5%8D%B4%E7%A6%BB%E4%B8%8D%E8%B5%B7%23) `176.9K 🔥` `+281%`
1. [青稚 果盘](https://s.weibo.com/weibo?q=%23%E9%9D%92%E7%A8%9A%20%E6%9E%9C%E7%9B%98%23) `160.7K 🔥` `+293%`
1. [羽绒服千万别送去干洗](https://s.weibo.com/weibo?q=%23%E7%BE%BD%E7%BB%92%E6%9C%8D%E5%8D%83%E4%B8%87%E5%88%AB%E9%80%81%E5%8E%BB%E5%B9%B2%E6%B4%97%23) `147.7K 🔥` `+310%`
1. [村驴麻辣烫商品下架](https://s.weibo.com/weibo?q=%23%E6%9D%91%E9%A9%B4%E9%BA%BB%E8%BE%A3%E7%83%AB%E5%95%86%E5%93%81%E4%B8%8B%E6%9E%B6%23) `134.9K 🔥` `+75%`
1. [多喝水到底是养肾还是伤肾](https://s.weibo.com/weibo?q=%23%E5%A4%9A%E5%96%9D%E6%B0%B4%E5%88%B0%E5%BA%95%E6%98%AF%E5%85%BB%E8%82%BE%E8%BF%98%E6%98%AF%E4%BC%A4%E8%82%BE%23) `134.6K 🔥` `+336%`
1. [后会友期全员上桌](https://s.weibo.com/weibo?q=%23%E5%90%8E%E4%BC%9A%E5%8F%8B%E6%9C%9F%E5%85%A8%E5%91%98%E4%B8%8A%E6%A1%8C%23) `130.9K 🔥` `+333%`
1. [山西运城一厂区爆炸](https://s.weibo.com/weibo?q=%23%E5%B1%B1%E8%A5%BF%E8%BF%90%E5%9F%8E%E4%B8%80%E5%8E%82%E5%8C%BA%E7%88%86%E7%82%B8%23) `210.4K 🔥`

Updated at 2026-12-24 10:30:01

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
