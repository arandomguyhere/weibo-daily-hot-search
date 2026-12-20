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

1. [领导要求43秒无删减剪成30秒](https://s.weibo.com/weibo?q=%23%E9%A2%86%E5%AF%BC%E8%A6%81%E6%B1%8243%E7%A7%92%E6%97%A0%E5%88%A0%E5%87%8F%E5%89%AA%E6%88%9030%E7%A7%92%23) `2.1M 🔥` `NEW`
1. [星光大赏红毯](https://s.weibo.com/weibo?q=%23%E6%98%9F%E5%85%89%E5%A4%A7%E8%B5%8F%E7%BA%A2%E6%AF%AF%23) `1.6M 🔥` `NEW`
1. [一组数据读懂经济脉动新活力](https://s.weibo.com/weibo?q=%23%E4%B8%80%E7%BB%84%E6%95%B0%E6%8D%AE%E8%AF%BB%E6%87%82%E7%BB%8F%E6%B5%8E%E8%84%89%E5%8A%A8%E6%96%B0%E6%B4%BB%E5%8A%9B%23) `1.5M 🔥` `NEW`
1. [横店暴雪必出爆剧](https://s.weibo.com/weibo?q=%23%E6%A8%AA%E5%BA%97%E6%9A%B4%E9%9B%AA%E5%BF%85%E5%87%BA%E7%88%86%E5%89%A7%23) `1.4M 🔥` `NEW`
1. [张凌赫田曦薇跟宋威龙赵今麦打招呼](https://s.weibo.com/weibo?q=%23%E5%BC%A0%E5%87%8C%E8%B5%AB%E7%94%B0%E6%9B%A6%E8%96%87%E8%B7%9F%E5%AE%8B%E5%A8%81%E9%BE%99%E8%B5%B5%E4%BB%8A%E9%BA%A6%E6%89%93%E6%8B%9B%E5%91%BC%23) `1.2M 🔥` `NEW`
1. [念不雅ID是在消耗职业身份公信力](https://s.weibo.com/weibo?q=%23%E5%BF%B5%E4%B8%8D%E9%9B%85ID%E6%98%AF%E5%9C%A8%E6%B6%88%E8%80%97%E8%81%8C%E4%B8%9A%E8%BA%AB%E4%BB%BD%E5%85%AC%E4%BF%A1%E5%8A%9B%23) `669.0K 🔥` `NEW`
1. [年轻人的冰箱是没有塑料袋的](https://s.weibo.com/weibo?q=%23%E5%B9%B4%E8%BD%BB%E4%BA%BA%E7%9A%84%E5%86%B0%E7%AE%B1%E6%98%AF%E6%B2%A1%E6%9C%89%E5%A1%91%E6%96%99%E8%A2%8B%E7%9A%84%23) `540.9K 🔥` `NEW`
1. [奥司他韦或增危重流感患者死亡风险](https://s.weibo.com/weibo?q=%23%E5%A5%A5%E5%8F%B8%E4%BB%96%E9%9F%A6%E6%88%96%E5%A2%9E%E5%8D%B1%E9%87%8D%E6%B5%81%E6%84%9F%E6%82%A3%E8%80%85%E6%AD%BB%E4%BA%A1%E9%A3%8E%E9%99%A9%23) `528.8K 🔥` `NEW`
1. [星光大赏节目单](https://s.weibo.com/weibo?q=%23%E6%98%9F%E5%85%89%E5%A4%A7%E8%B5%8F%E8%8A%82%E7%9B%AE%E5%8D%95%23) `474.1K 🔥` `NEW`
1. [人民日报谈发朋友圈幸福者退让](https://s.weibo.com/weibo?q=%23%E4%BA%BA%E6%B0%91%E6%97%A5%E6%8A%A5%E8%B0%88%E5%8F%91%E6%9C%8B%E5%8F%8B%E5%9C%88%E5%B9%B8%E7%A6%8F%E8%80%85%E9%80%80%E8%AE%A9%23) `428.5K 🔥` `NEW`
1. [曝许飞被加拿大开发商告了](https://s.weibo.com/weibo?q=%23%E6%9B%9D%E8%AE%B8%E9%A3%9E%E8%A2%AB%E5%8A%A0%E6%8B%BF%E5%A4%A7%E5%BC%80%E5%8F%91%E5%95%86%E5%91%8A%E4%BA%86%23) `427.2K 🔥` `NEW`
1. [赵今麦宋威龙走红毯下雪了](https://s.weibo.com/weibo?q=%23%E8%B5%B5%E4%BB%8A%E9%BA%A6%E5%AE%8B%E5%A8%81%E9%BE%99%E8%B5%B0%E7%BA%A2%E6%AF%AF%E4%B8%8B%E9%9B%AA%E4%BA%86%23) `426.8K 🔥` `NEW`
1. [Ming加入WBG](https://s.weibo.com/weibo?q=%23Ming%E5%8A%A0%E5%85%A5WBG%23) `424.9K 🔥` `NEW`
1. [张凌赫田曦薇手挽手走红毯](https://s.weibo.com/weibo?q=%23%E5%BC%A0%E5%87%8C%E8%B5%AB%E7%94%B0%E6%9B%A6%E8%96%87%E6%89%8B%E6%8C%BD%E6%89%8B%E8%B5%B0%E7%BA%A2%E6%AF%AF%23) `424.1K 🔥` `NEW`
1. [宫百万主人连夜回国](https://s.weibo.com/weibo?q=%23%E5%AE%AB%E7%99%BE%E4%B8%87%E4%B8%BB%E4%BA%BA%E8%BF%9E%E5%A4%9C%E5%9B%9E%E5%9B%BD%23) `423.0K 🔥` `NEW`
1. [日本人做的中日对比图中国多笑脸](https://s.weibo.com/weibo?q=%23%E6%97%A5%E6%9C%AC%E4%BA%BA%E5%81%9A%E7%9A%84%E4%B8%AD%E6%97%A5%E5%AF%B9%E6%AF%94%E5%9B%BE%E4%B8%AD%E5%9B%BD%E5%A4%9A%E7%AC%91%E8%84%B8%23) `420.6K 🔥` `NEW`
1. [明年国家将适当提高养老金](https://s.weibo.com/weibo?q=%23%E6%98%8E%E5%B9%B4%E5%9B%BD%E5%AE%B6%E5%B0%86%E9%80%82%E5%BD%93%E6%8F%90%E9%AB%98%E5%85%BB%E8%80%81%E9%87%91%23) `420.4K 🔥` `NEW`
1. [共享单车五个创始人现状令人唏嘘](https://s.weibo.com/weibo?q=%23%E5%85%B1%E4%BA%AB%E5%8D%95%E8%BD%A6%E4%BA%94%E4%B8%AA%E5%88%9B%E5%A7%8B%E4%BA%BA%E7%8E%B0%E7%8A%B6%E4%BB%A4%E4%BA%BA%E5%94%8F%E5%98%98%23) `418.8K 🔥` `NEW`
1. [考研数学](https://s.weibo.com/weibo?q=%23%E8%80%83%E7%A0%94%E6%95%B0%E5%AD%A6%23) `415.8K 🔥` `NEW`
1. [36岁文科状元称空气有毒食物有害](https://s.weibo.com/weibo?q=%2336%E5%B2%81%E6%96%87%E7%A7%91%E7%8A%B6%E5%85%83%E7%A7%B0%E7%A9%BA%E6%B0%94%E6%9C%89%E6%AF%92%E9%A3%9F%E7%89%A9%E6%9C%89%E5%AE%B3%23) `414.5K 🔥` `NEW`
1. [suk](https://s.weibo.com/weibo?q=%23suk%23) `412.9K 🔥` `NEW`
1. [孙俪即将成为全家最矮的人](https://s.weibo.com/weibo?q=%23%E5%AD%99%E4%BF%AA%E5%8D%B3%E5%B0%86%E6%88%90%E4%B8%BA%E5%85%A8%E5%AE%B6%E6%9C%80%E7%9F%AE%E7%9A%84%E4%BA%BA%23) `412.0K 🔥` `NEW`
1. [许飞被曝买房不结尾款](https://s.weibo.com/weibo?q=%23%E8%AE%B8%E9%A3%9E%E8%A2%AB%E6%9B%9D%E4%B9%B0%E6%88%BF%E4%B8%8D%E7%BB%93%E5%B0%BE%E6%AC%BE%23) `411.1K 🔥` `NEW`
1. [AG领域直播念不雅ID是引导打赏吗](https://s.weibo.com/weibo?q=%23AG%E9%A2%86%E5%9F%9F%E7%9B%B4%E6%92%AD%E5%BF%B5%E4%B8%8D%E9%9B%85ID%E6%98%AF%E5%BC%95%E5%AF%BC%E6%89%93%E8%B5%8F%E5%90%97%23) `391.2K 🔥` `NEW`
1. [中国不打第一枪也绝不让日本打第二枪](https://s.weibo.com/weibo?q=%23%E4%B8%AD%E5%9B%BD%E4%B8%8D%E6%89%93%E7%AC%AC%E4%B8%80%E6%9E%AA%E4%B9%9F%E7%BB%9D%E4%B8%8D%E8%AE%A9%E6%97%A5%E6%9C%AC%E6%89%93%E7%AC%AC%E4%BA%8C%E6%9E%AA%23) `384.8K 🔥` `NEW`
1. [成都大批市民在一拱桥下挖铜钱](https://s.weibo.com/weibo?q=%23%E6%88%90%E9%83%BD%E5%A4%A7%E6%89%B9%E5%B8%82%E6%B0%91%E5%9C%A8%E4%B8%80%E6%8B%B1%E6%A1%A5%E4%B8%8B%E6%8C%96%E9%93%9C%E9%92%B1%23) `375.3K 🔥` `NEW`
1. [魅族前高管称烧Token能写出鸿蒙系统](https://s.weibo.com/weibo?q=%23%E9%AD%85%E6%97%8F%E5%89%8D%E9%AB%98%E7%AE%A1%E7%A7%B0%E7%83%A7Token%E8%83%BD%E5%86%99%E5%87%BA%E9%B8%BF%E8%92%99%E7%B3%BB%E7%BB%9F%23) `368.7K 🔥` `NEW`
1. [人民日报评读书不如当主播](https://s.weibo.com/weibo?q=%23%E4%BA%BA%E6%B0%91%E6%97%A5%E6%8A%A5%E8%AF%84%E8%AF%BB%E4%B9%A6%E4%B8%8D%E5%A6%82%E5%BD%93%E4%B8%BB%E6%92%AD%23) `359.9K 🔥` `NEW`
1. [孙颖莎寄语励志又暖心](https://s.weibo.com/weibo?q=%23%E5%AD%99%E9%A2%96%E8%8E%8E%E5%AF%84%E8%AF%AD%E5%8A%B1%E5%BF%97%E5%8F%88%E6%9A%96%E5%BF%83%23) `346.4K 🔥` `NEW`
1. [现在就出发](https://s.weibo.com/weibo?q=%23%E7%8E%B0%E5%9C%A8%E5%B0%B1%E5%87%BA%E5%8F%91%23) `345.8K 🔥` `NEW`
1. [AG领域该为直播争议道歉吗](https://s.weibo.com/weibo?q=%23AG%E9%A2%86%E5%9F%9F%E8%AF%A5%E4%B8%BA%E7%9B%B4%E6%92%AD%E4%BA%89%E8%AE%AE%E9%81%93%E6%AD%89%E5%90%97%23) `336.3K 🔥` `NEW`
1. [美瞳怎么突然这么便宜了](https://s.weibo.com/weibo?q=%23%E7%BE%8E%E7%9E%B3%E6%80%8E%E4%B9%88%E7%AA%81%E7%84%B6%E8%BF%99%E4%B9%88%E4%BE%BF%E5%AE%9C%E4%BA%86%23) `327.7K 🔥` `NEW`
1. [PEL选手AG领域直播念不雅ID](https://s.weibo.com/weibo?q=%23PEL%E9%80%89%E6%89%8BAG%E9%A2%86%E5%9F%9F%E7%9B%B4%E6%92%AD%E5%BF%B5%E4%B8%8D%E9%9B%85ID%23) `313.8K 🔥` `NEW`
1. [澳大利亚ICU几乎停用奥司他韦治疗流感](https://s.weibo.com/weibo?q=%23%E6%BE%B3%E5%A4%A7%E5%88%A9%E4%BA%9AICU%E5%87%A0%E4%B9%8E%E5%81%9C%E7%94%A8%E5%A5%A5%E5%8F%B8%E4%BB%96%E9%9F%A6%E6%B2%BB%E7%96%97%E6%B5%81%E6%84%9F%23) `293.8K 🔥` `NEW`
1. [郭晓婷王天辰一起走红毯](https://s.weibo.com/weibo?q=%23%E9%83%AD%E6%99%93%E5%A9%B7%E7%8E%8B%E5%A4%A9%E8%BE%B0%E4%B8%80%E8%B5%B7%E8%B5%B0%E7%BA%A2%E6%AF%AF%23) `293.5K 🔥` `NEW`
1. [宫百万案反转基辅警方刑事立案](https://s.weibo.com/weibo?q=%23%E5%AE%AB%E7%99%BE%E4%B8%87%E6%A1%88%E5%8F%8D%E8%BD%AC%E5%9F%BA%E8%BE%85%E8%AD%A6%E6%96%B9%E5%88%91%E4%BA%8B%E7%AB%8B%E6%A1%88%23) `289.7K 🔥` `NEW`
1. [吃400海底捞妈妈让交500房租](https://s.weibo.com/weibo?q=%23%E5%90%83400%E6%B5%B7%E5%BA%95%E6%8D%9E%E5%A6%88%E5%A6%88%E8%AE%A9%E4%BA%A4500%E6%88%BF%E7%A7%9F%23) `289.4K 🔥` `NEW`
1. [起底外卖偷换主料的三道障眼法](https://s.weibo.com/weibo?q=%23%E8%B5%B7%E5%BA%95%E5%A4%96%E5%8D%96%E5%81%B7%E6%8D%A2%E4%B8%BB%E6%96%99%E7%9A%84%E4%B8%89%E9%81%93%E9%9A%9C%E7%9C%BC%E6%B3%95%23) `288.5K 🔥` `NEW`
1. [别人喷香水我腌出黑糖珍珠味](https://s.weibo.com/weibo?q=%23%E5%88%AB%E4%BA%BA%E5%96%B7%E9%A6%99%E6%B0%B4%E6%88%91%E8%85%8C%E5%87%BA%E9%BB%91%E7%B3%96%E7%8F%8D%E7%8F%A0%E5%91%B3%23) `288.1K 🔥` `NEW`
1. [湖南卫视跨年第三波阵容](https://s.weibo.com/weibo?q=%23%E6%B9%96%E5%8D%97%E5%8D%AB%E8%A7%86%E8%B7%A8%E5%B9%B4%E7%AC%AC%E4%B8%89%E6%B3%A2%E9%98%B5%E5%AE%B9%23) `287.7K 🔥` `NEW`
1. [李现东帝汶拍到蓝鲸](https://s.weibo.com/weibo?q=%23%E6%9D%8E%E7%8E%B0%E4%B8%9C%E5%B8%9D%E6%B1%B6%E6%8B%8D%E5%88%B0%E8%93%9D%E9%B2%B8%23) `286.7K 🔥` `NEW`
1. [王俊凯说我明年都可以去披荆斩棘了](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E4%BF%8A%E5%87%AF%E8%AF%B4%E6%88%91%E6%98%8E%E5%B9%B4%E9%83%BD%E5%8F%AF%E4%BB%A5%E5%8E%BB%E6%8A%AB%E8%8D%86%E6%96%A9%E6%A3%98%E4%BA%86%23) `286.4K 🔥` `NEW`
1. [龙麦](https://s.weibo.com/weibo?q=%23%E9%BE%99%E9%BA%A6%23) `285.8K 🔥` `NEW`
1. [领域 青稚](https://s.weibo.com/weibo?q=%23%E9%A2%86%E5%9F%9F%20%E9%9D%92%E7%A8%9A%23) `285.2K 🔥` `NEW`
1. [檀健次的手机](https://s.weibo.com/weibo?q=%23%E6%AA%80%E5%81%A5%E6%AC%A1%E7%9A%84%E6%89%8B%E6%9C%BA%23) `284.2K 🔥` `NEW`
1. [曝任程程23年就离婚了](https://s.weibo.com/weibo?q=%23%E6%9B%9D%E4%BB%BB%E7%A8%8B%E7%A8%8B23%E5%B9%B4%E5%B0%B1%E7%A6%BB%E5%A9%9A%E4%BA%86%23) `283.8K 🔥` `NEW`
1. [韩路公司每天睁眼支出39万](https://s.weibo.com/weibo?q=%23%E9%9F%A9%E8%B7%AF%E5%85%AC%E5%8F%B8%E6%AF%8F%E5%A4%A9%E7%9D%81%E7%9C%BC%E6%94%AF%E5%87%BA39%E4%B8%87%23) `282.8K 🔥` `NEW`
1. [受月薪1万5000元诱骗44人赴缅电诈](https://s.weibo.com/weibo?q=%23%E5%8F%97%E6%9C%88%E8%96%AA1%E4%B8%875000%E5%85%83%E8%AF%B1%E9%AA%9744%E4%BA%BA%E8%B5%B4%E7%BC%85%E7%94%B5%E8%AF%88%23) `282.2K 🔥` `NEW`
1. [机器人都已经发展成这样了吗](https://s.weibo.com/weibo?q=%23%E6%9C%BA%E5%99%A8%E4%BA%BA%E9%83%BD%E5%B7%B2%E7%BB%8F%E5%8F%91%E5%B1%95%E6%88%90%E8%BF%99%E6%A0%B7%E4%BA%86%E5%90%97%23) `281.6K 🔥` `NEW`
1. [华莱士百事撕哈拍档超好吃](https://s.weibo.com/weibo?q=%23%E5%8D%8E%E8%8E%B1%E5%A3%AB%E7%99%BE%E4%BA%8B%E6%92%95%E5%93%88%E6%8B%8D%E6%A1%A3%E8%B6%85%E5%A5%BD%E5%90%83%23) `660.0K 🔥` `+850%`
1. [脑瘫女孩被帅小伙倒追已结婚怀孕](https://s.weibo.com/weibo?q=%23%E8%84%91%E7%98%AB%E5%A5%B3%E5%AD%A9%E8%A2%AB%E5%B8%85%E5%B0%8F%E4%BC%99%E5%80%92%E8%BF%BD%E5%B7%B2%E7%BB%93%E5%A9%9A%E6%80%80%E5%AD%95%23) `417.2K 🔥` `-76%`

Updated at 2026-12-20 15:59:49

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
