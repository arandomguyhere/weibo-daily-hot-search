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

1. [儿子400元帽子被亲妈给牛犊戴上了](https://s.weibo.com/weibo?q=%23%E5%84%BF%E5%AD%90400%E5%85%83%E5%B8%BD%E5%AD%90%E8%A2%AB%E4%BA%B2%E5%A6%88%E7%BB%99%E7%89%9B%E7%8A%8A%E6%88%B4%E4%B8%8A%E4%BA%86%23) `200.0K 🔥` `NEW`
1. [买车买首饰消费税新规来了](https://s.weibo.com/weibo?q=%23%E4%B9%B0%E8%BD%A6%E4%B9%B0%E9%A6%96%E9%A5%B0%E6%B6%88%E8%B4%B9%E7%A8%8E%E6%96%B0%E8%A7%84%E6%9D%A5%E4%BA%86%23) `146.0K 🔥` `NEW`
1. [外媒聚焦G20中国方案](https://s.weibo.com/weibo?q=%23%E5%A4%96%E5%AA%92%E8%81%9A%E7%84%A6G20%E4%B8%AD%E5%9B%BD%E6%96%B9%E6%A1%88%23) `116.6K 🔥` `NEW`
1. [鸿蒙座舱能聊能干](https://s.weibo.com/weibo?q=%23%E9%B8%BF%E8%92%99%E5%BA%A7%E8%88%B1%E8%83%BD%E8%81%8A%E8%83%BD%E5%B9%B2%23) `106.0K 🔥` `NEW`
1. [贾冰编辑记录](https://s.weibo.com/weibo?q=%23%E8%B4%BE%E5%86%B0%E7%BC%96%E8%BE%91%E8%AE%B0%E5%BD%95%23) `75.7K 🔥` `NEW`
1. [G20](https://s.weibo.com/weibo?q=%23G20%23) `46.4K 🔥` `NEW`
1. [李嘉欣全程低头没看何超琼](https://s.weibo.com/weibo?q=%23%E6%9D%8E%E5%98%89%E6%AC%A3%E5%85%A8%E7%A8%8B%E4%BD%8E%E5%A4%B4%E6%B2%A1%E7%9C%8B%E4%BD%95%E8%B6%85%E7%90%BC%23) `43.7K 🔥` `NEW`
1. [郭麒麟的本命金麒麟](https://s.weibo.com/weibo?q=%23%E9%83%AD%E9%BA%92%E9%BA%9F%E7%9A%84%E6%9C%AC%E5%91%BD%E9%87%91%E9%BA%92%E9%BA%9F%23) `43.3K 🔥` `NEW`
1. [吴彤拿病危通知单后暂停工作](https://s.weibo.com/weibo?q=%23%E5%90%B4%E5%BD%A4%E6%8B%BF%E7%97%85%E5%8D%B1%E9%80%9A%E7%9F%A5%E5%8D%95%E5%90%8E%E6%9A%82%E5%81%9C%E5%B7%A5%E4%BD%9C%23) `43.3K 🔥` `NEW`
1. [何超琼许晋亨离婚18年后再同框](https://s.weibo.com/weibo?q=%23%E4%BD%95%E8%B6%85%E7%90%BC%E8%AE%B8%E6%99%8B%E4%BA%A8%E7%A6%BB%E5%A9%9A18%E5%B9%B4%E5%90%8E%E5%86%8D%E5%90%8C%E6%A1%86%23) `40.4K 🔥` `NEW`
1. [G20迈阿密峰会开幕](https://s.weibo.com/weibo?q=%23G20%E8%BF%88%E9%98%BF%E5%AF%86%E5%B3%B0%E4%BC%9A%E5%BC%80%E5%B9%95%23) `40.0K 🔥` `NEW`
1. [黑人男子挑衅亚裔老兵挨回旋踢](https://s.weibo.com/weibo?q=%23%E9%BB%91%E4%BA%BA%E7%94%B7%E5%AD%90%E6%8C%91%E8%A1%85%E4%BA%9A%E8%A3%94%E8%80%81%E5%85%B5%E6%8C%A8%E5%9B%9E%E6%97%8B%E8%B8%A2%23) `39.9K 🔥` `NEW`
1. [郭晶晶在霍家的家庭地位有多高](https://s.weibo.com/weibo?q=%23%E9%83%AD%E6%99%B6%E6%99%B6%E5%9C%A8%E9%9C%8D%E5%AE%B6%E7%9A%84%E5%AE%B6%E5%BA%AD%E5%9C%B0%E4%BD%8D%E6%9C%89%E5%A4%9A%E9%AB%98%23) `39.9K 🔥` `NEW`
1. [男护工因百元嫖资杀害53岁女子](https://s.weibo.com/weibo?q=%23%E7%94%B7%E6%8A%A4%E5%B7%A5%E5%9B%A0%E7%99%BE%E5%85%83%E5%AB%96%E8%B5%84%E6%9D%80%E5%AE%B353%E5%B2%81%E5%A5%B3%E5%AD%90%23) `39.7K 🔥` `NEW`
1. [许飞发文称我永远爱着这片国土](https://s.weibo.com/weibo?q=%23%E8%AE%B8%E9%A3%9E%E5%8F%91%E6%96%87%E7%A7%B0%E6%88%91%E6%B0%B8%E8%BF%9C%E7%88%B1%E7%9D%80%E8%BF%99%E7%89%87%E5%9B%BD%E5%9C%9F%23) `39.7K 🔥` `NEW`
1. [甲亢哥喜欢中国不是你们想的那样](https://s.weibo.com/weibo?q=%23%E7%94%B2%E4%BA%A2%E5%93%A5%E5%96%9C%E6%AC%A2%E4%B8%AD%E5%9B%BD%E4%B8%8D%E6%98%AF%E4%BD%A0%E4%BB%AC%E6%83%B3%E7%9A%84%E9%82%A3%E6%A0%B7%23) `39.5K 🔥` `NEW`
1. [问GPT6.3如何毁掉年轻人](https://s.weibo.com/weibo?q=%23%E9%97%AEGPT6.3%E5%A6%82%E4%BD%95%E6%AF%81%E6%8E%89%E5%B9%B4%E8%BD%BB%E4%BA%BA%23) `39.4K 🔥` `NEW`
1. [因百元嫖资被害母亲曾担心影响孩子](https://s.weibo.com/weibo?q=%23%E5%9B%A0%E7%99%BE%E5%85%83%E5%AB%96%E8%B5%84%E8%A2%AB%E5%AE%B3%E6%AF%8D%E4%BA%B2%E6%9B%BE%E6%8B%85%E5%BF%83%E5%BD%B1%E5%93%8D%E5%AD%A9%E5%AD%90%23) `39.3K 🔥` `NEW`
1. [维嘉自曝父亲快忘了自己](https://s.weibo.com/weibo?q=%23%E7%BB%B4%E5%98%89%E8%87%AA%E6%9B%9D%E7%88%B6%E4%BA%B2%E5%BF%AB%E5%BF%98%E4%BA%86%E8%87%AA%E5%B7%B1%23) `39.2K 🔥` `NEW`
1. [娜然家世背景](https://s.weibo.com/weibo?q=%23%E5%A8%9C%E7%84%B6%E5%AE%B6%E4%B8%96%E8%83%8C%E6%99%AF%23) `39.1K 🔥` `NEW`
1. [调整消费税](https://s.weibo.com/weibo?q=%23%E8%B0%83%E6%95%B4%E6%B6%88%E8%B4%B9%E7%A8%8E%23) `38.1K 🔥` `NEW`
1. [聚焦G20峰会](https://s.weibo.com/weibo?q=%23%E8%81%9A%E7%84%A6G20%E5%B3%B0%E4%BC%9A%23) `38.0K 🔥` `NEW`
1. [我求你们都去吃水煮蛋](https://s.weibo.com/weibo?q=%23%E6%88%91%E6%B1%82%E4%BD%A0%E4%BB%AC%E9%83%BD%E5%8E%BB%E5%90%83%E6%B0%B4%E7%85%AE%E8%9B%8B%23) `38.0K 🔥` `NEW`
1. [小泡芙疑因月嫂呛奶离世](https://s.weibo.com/weibo?q=%23%E5%B0%8F%E6%B3%A1%E8%8A%99%E7%96%91%E5%9B%A0%E6%9C%88%E5%AB%82%E5%91%9B%E5%A5%B6%E7%A6%BB%E4%B8%96%23) `38.0K 🔥` `NEW`
1. [娜然妹妹婚礼甜妹私下假小子](https://s.weibo.com/weibo?q=%23%E5%A8%9C%E7%84%B6%E5%A6%B9%E5%A6%B9%E5%A9%9A%E7%A4%BC%E7%94%9C%E5%A6%B9%E7%A7%81%E4%B8%8B%E5%81%87%E5%B0%8F%E5%AD%90%23) `37.3K 🔥` `NEW`
1. [白小纯连麦天霸护青稚](https://s.weibo.com/weibo?q=%23%E7%99%BD%E5%B0%8F%E7%BA%AF%E8%BF%9E%E9%BA%A6%E5%A4%A9%E9%9C%B8%E6%8A%A4%E9%9D%92%E7%A8%9A%23) `36.2K 🔥` `NEW`
1. [打工后不敢小瞧任何打工人](https://s.weibo.com/weibo?q=%23%E6%89%93%E5%B7%A5%E5%90%8E%E4%B8%8D%E6%95%A2%E5%B0%8F%E7%9E%A7%E4%BB%BB%E4%BD%95%E6%89%93%E5%B7%A5%E4%BA%BA%23) `33.9K 🔥` `NEW`
1. [DeepSeek成本仅GPT零头](https://s.weibo.com/weibo?q=%23DeepSeek%E6%88%90%E6%9C%AC%E4%BB%85GPT%E9%9B%B6%E5%A4%B4%23) `30.8K 🔥` `NEW`
1. [郭晶晶的婚礼主桌有多难上](https://s.weibo.com/weibo?q=%23%E9%83%AD%E6%99%B6%E6%99%B6%E7%9A%84%E5%A9%9A%E7%A4%BC%E4%B8%BB%E6%A1%8C%E6%9C%89%E5%A4%9A%E9%9A%BE%E4%B8%8A%23) `30.7K 🔥` `NEW`
1. [DeepSeek正式发布新模型](https://s.weibo.com/weibo?q=%23DeepSeek%E6%AD%A3%E5%BC%8F%E5%8F%91%E5%B8%83%E6%96%B0%E6%A8%A1%E5%9E%8B%23) `30.6K 🔥` `NEW`
1. [会宁5.8级地震已安置甘肃受灾群众7525人](https://s.weibo.com/weibo?q=%23%E4%BC%9A%E5%AE%815.8%E7%BA%A7%E5%9C%B0%E9%9C%87%E5%B7%B2%E5%AE%89%E7%BD%AE%E7%94%98%E8%82%83%E5%8F%97%E7%81%BE%E7%BE%A4%E4%BC%977525%E4%BA%BA%23) `30.3K 🔥` `NEW`
1. [郑钦文获年度最佳复出球员](https://s.weibo.com/weibo?q=%23%E9%83%91%E9%92%A6%E6%96%87%E8%8E%B7%E5%B9%B4%E5%BA%A6%E6%9C%80%E4%BD%B3%E5%A4%8D%E5%87%BA%E7%90%83%E5%91%98%23) `29.8K 🔥` `NEW`
1. [胡先煦王安宇黄景瑜身高差](https://s.weibo.com/weibo?q=%23%E8%83%A1%E5%85%88%E7%85%A6%E7%8E%8B%E5%AE%89%E5%AE%87%E9%BB%84%E6%99%AF%E7%91%9C%E8%BA%AB%E9%AB%98%E5%B7%AE%23) `28.5K 🔥` `NEW`
1. [人类幼崽一岁练记忆力三岁过目不忘](https://s.weibo.com/weibo?q=%23%E4%BA%BA%E7%B1%BB%E5%B9%BC%E5%B4%BD%E4%B8%80%E5%B2%81%E7%BB%83%E8%AE%B0%E5%BF%86%E5%8A%9B%E4%B8%89%E5%B2%81%E8%BF%87%E7%9B%AE%E4%B8%8D%E5%BF%98%23) `27.5K 🔥` `NEW`
1. [女儿曾劝遇害母亲转行却未有出路](https://s.weibo.com/weibo?q=%23%E5%A5%B3%E5%84%BF%E6%9B%BE%E5%8A%9D%E9%81%87%E5%AE%B3%E6%AF%8D%E4%BA%B2%E8%BD%AC%E8%A1%8C%E5%8D%B4%E6%9C%AA%E6%9C%89%E5%87%BA%E8%B7%AF%23) `27.3K 🔥` `NEW`
1. [沈腾晒现发4收官合照](https://s.weibo.com/weibo?q=%23%E6%B2%88%E8%85%BE%E6%99%92%E7%8E%B0%E5%8F%914%E6%94%B6%E5%AE%98%E5%90%88%E7%85%A7%23) `25.6K 🔥` `NEW`
1. [王楚然黑裙红唇](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E6%A5%9A%E7%84%B6%E9%BB%91%E8%A3%99%E7%BA%A2%E5%94%87%23) `25.1K 🔥` `NEW`
1. [周震南粉丝因冷处理失望](https://s.weibo.com/weibo?q=%23%E5%91%A8%E9%9C%87%E5%8D%97%E7%B2%89%E4%B8%9D%E5%9B%A0%E5%86%B7%E5%A4%84%E7%90%86%E5%A4%B1%E6%9C%9B%23) `24.8K 🔥` `NEW`
1. [专家解读G20迈阿密峰会](https://s.weibo.com/weibo?q=%23%E4%B8%93%E5%AE%B6%E8%A7%A3%E8%AF%BBG20%E8%BF%88%E9%98%BF%E5%AF%86%E5%B3%B0%E4%BC%9A%23) `24.8K 🔥` `NEW`
1. [会宁地震亲历者说救援物资陆续到了](https://s.weibo.com/weibo?q=%23%E4%BC%9A%E5%AE%81%E5%9C%B0%E9%9C%87%E4%BA%B2%E5%8E%86%E8%80%85%E8%AF%B4%E6%95%91%E6%8F%B4%E7%89%A9%E8%B5%84%E9%99%86%E7%BB%AD%E5%88%B0%E4%BA%86%23) `24.8K 🔥` `NEW`
1. [2026国剧盛典阵容发布](https://s.weibo.com/weibo?q=%232026%E5%9B%BD%E5%89%A7%E7%9B%9B%E5%85%B8%E9%98%B5%E5%AE%B9%E5%8F%91%E5%B8%83%23) `24.8K 🔥` `NEW`
1. [消费税改革跟你有啥关系](https://s.weibo.com/weibo?q=%23%E6%B6%88%E8%B4%B9%E7%A8%8E%E6%94%B9%E9%9D%A9%E8%B7%9F%E4%BD%A0%E6%9C%89%E5%95%A5%E5%85%B3%E7%B3%BB%23) `24.8K 🔥` `NEW`
1. [许飞置顶](https://s.weibo.com/weibo?q=%23%E8%AE%B8%E9%A3%9E%E7%BD%AE%E9%A1%B6%23) `24.8K 🔥` `NEW`
1. [白敬亭确实被现发养得很好](https://s.weibo.com/weibo?q=%23%E7%99%BD%E6%95%AC%E4%BA%AD%E7%A1%AE%E5%AE%9E%E8%A2%AB%E7%8E%B0%E5%8F%91%E5%85%BB%E5%BE%97%E5%BE%88%E5%A5%BD%23) `24.8K 🔥` `NEW`
1. [特朗普将送G20领导人高尔夫球杆](https://s.weibo.com/weibo?q=%23%E7%89%B9%E6%9C%97%E6%99%AE%E5%B0%86%E9%80%81G20%E9%A2%86%E5%AF%BC%E4%BA%BA%E9%AB%98%E5%B0%94%E5%A4%AB%E7%90%83%E6%9D%86%23) `24.8K 🔥` `NEW`
1. [日本男偷拍被抓英语道歉后日语喊痛](https://s.weibo.com/weibo?q=%23%E6%97%A5%E6%9C%AC%E7%94%B7%E5%81%B7%E6%8B%8D%E8%A2%AB%E6%8A%93%E8%8B%B1%E8%AF%AD%E9%81%93%E6%AD%89%E5%90%8E%E6%97%A5%E8%AF%AD%E5%96%8A%E7%97%9B%23) `24.8K 🔥` `NEW`
1. [范丞丞 你要哥哥死吗](https://s.weibo.com/weibo?q=%23%E8%8C%83%E4%B8%9E%E4%B8%9E%20%E4%BD%A0%E8%A6%81%E5%93%A5%E5%93%A5%E6%AD%BB%E5%90%97%23) `24.8K 🔥` `NEW`
1. [男子假死了19年](https://s.weibo.com/weibo?q=%23%E7%94%B7%E5%AD%90%E5%81%87%E6%AD%BB%E4%BA%8619%E5%B9%B4%23) `24.8K 🔥` `NEW`
1. [脂肪含量超级高的6种肉](https://s.weibo.com/weibo?q=%23%E8%84%82%E8%82%AA%E5%90%AB%E9%87%8F%E8%B6%85%E7%BA%A7%E9%AB%98%E7%9A%846%E7%A7%8D%E8%82%89%23) `24.8K 🔥` `NEW`
1. [白小纯远点双杀](https://s.weibo.com/weibo?q=%23%E7%99%BD%E5%B0%8F%E7%BA%AF%E8%BF%9C%E7%82%B9%E5%8F%8C%E6%9D%80%23) `24.8K 🔥` `NEW`
1. [特朗普计划送G20领导人高尔夫球杆](https://s.weibo.com/weibo?q=%23%E7%89%B9%E6%9C%97%E6%99%AE%E8%AE%A1%E5%88%92%E9%80%81G20%E9%A2%86%E5%AF%BC%E4%BA%BA%E9%AB%98%E5%B0%94%E5%A4%AB%E7%90%83%E6%9D%86%23) `24.8K 🔥` `NEW`
1. [白银红十字会公布会宁地震捐赠渠道](https://s.weibo.com/weibo?q=%23%E7%99%BD%E9%93%B6%E7%BA%A2%E5%8D%81%E5%AD%97%E4%BC%9A%E5%85%AC%E5%B8%83%E4%BC%9A%E5%AE%81%E5%9C%B0%E9%9C%87%E6%8D%90%E8%B5%A0%E6%B8%A0%E9%81%93%23) `24.8K 🔥` `NEW`

Updated at 2026-12-15 05:42:18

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
