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

1. [央视跨年阵容官宣](https://s.weibo.com/weibo?q=%23%E5%A4%AE%E8%A7%86%E8%B7%A8%E5%B9%B4%E9%98%B5%E5%AE%B9%E5%AE%98%E5%AE%A3%23) `1.7M 🔥` `NEW`
1. [多国提醒民众备现金](https://s.weibo.com/weibo?q=%23%E5%A4%9A%E5%9B%BD%E6%8F%90%E9%86%92%E6%B0%91%E4%BC%97%E5%A4%87%E7%8E%B0%E9%87%91%23) `1.4M 🔥` `NEW`
1. [china热词照见开放中国](https://s.weibo.com/weibo?q=%23china%E7%83%AD%E8%AF%8D%E7%85%A7%E8%A7%81%E5%BC%80%E6%94%BE%E4%B8%AD%E5%9B%BD%23) `1.3M 🔥` `NEW`
1. [沈腾贾冰早就提醒金晨祸从口出](https://s.weibo.com/weibo?q=%23%E6%B2%88%E8%85%BE%E8%B4%BE%E5%86%B0%E6%97%A9%E5%B0%B1%E6%8F%90%E9%86%92%E9%87%91%E6%99%A8%E7%A5%B8%E4%BB%8E%E5%8F%A3%E5%87%BA%23) `1.3M 🔥` `NEW`
1. [白虎宫百万吞咽功能受损](https://s.weibo.com/weibo?q=%23%E7%99%BD%E8%99%8E%E5%AE%AB%E7%99%BE%E4%B8%87%E5%90%9E%E5%92%BD%E5%8A%9F%E8%83%BD%E5%8F%97%E6%8D%9F%23) `1.1M 🔥` `NEW`
1. [李嘉格与男友领证](https://s.weibo.com/weibo?q=%23%E6%9D%8E%E5%98%89%E6%A0%BC%E4%B8%8E%E7%94%B7%E5%8F%8B%E9%A2%86%E8%AF%81%23) `1.0M 🔥` `NEW`
1. [纯稚ID被改成陈礼根张庆波](https://s.weibo.com/weibo?q=%23%E7%BA%AF%E7%A8%9AID%E8%A2%AB%E6%94%B9%E6%88%90%E9%99%88%E7%A4%BC%E6%A0%B9%E5%BC%A0%E5%BA%86%E6%B3%A2%23) `460.3K 🔥` `NEW`
1. [中美日韩APP下载量排名变化](https://s.weibo.com/weibo?q=%23%E4%B8%AD%E7%BE%8E%E6%97%A5%E9%9F%A9APP%E4%B8%8B%E8%BD%BD%E9%87%8F%E6%8E%92%E5%90%8D%E5%8F%98%E5%8C%96%23) `453.1K 🔥` `NEW`
1. [全球程序员反击Anthropic](https://s.weibo.com/weibo?q=%23%E5%85%A8%E7%90%83%E7%A8%8B%E5%BA%8F%E5%91%98%E5%8F%8D%E5%87%BBAnthropic%23) `443.1K 🔥` `NEW`
1. [詹姆斯因浓眉拒绝勇士](https://s.weibo.com/weibo?q=%23%E8%A9%B9%E5%A7%86%E6%96%AF%E5%9B%A0%E6%B5%93%E7%9C%89%E6%8B%92%E7%BB%9D%E5%8B%87%E5%A3%AB%23) `435.2K 🔥` `NEW`
1. [鸿茅药酒老板500万买下药厂](https://s.weibo.com/weibo?q=%23%E9%B8%BF%E8%8C%85%E8%8D%AF%E9%85%92%E8%80%81%E6%9D%BF500%E4%B8%87%E4%B9%B0%E4%B8%8B%E8%8D%AF%E5%8E%82%23) `422.0K 🔥` `NEW`
1. [华为称该关闭的关闭](https://s.weibo.com/weibo?q=%23%E5%8D%8E%E4%B8%BA%E7%A7%B0%E8%AF%A5%E5%85%B3%E9%97%AD%E7%9A%84%E5%85%B3%E9%97%AD%23) `417.5K 🔥` `NEW`
1. [曝孙怡知道吴宜泽有女朋友](https://s.weibo.com/weibo?q=%23%E6%9B%9D%E5%AD%99%E6%80%A1%E7%9F%A5%E9%81%93%E5%90%B4%E5%AE%9C%E6%B3%BD%E6%9C%89%E5%A5%B3%E6%9C%8B%E5%8F%8B%23) `403.4K 🔥` `NEW`
1. [曝刘浩存王安宇恋情](https://s.weibo.com/weibo?q=%23%E6%9B%9D%E5%88%98%E6%B5%A9%E5%AD%98%E7%8E%8B%E5%AE%89%E5%AE%87%E6%81%8B%E6%83%85%23) `399.2K 🔥` `NEW`
1. [日本人跑到合肥看羊羊女团](https://s.weibo.com/weibo?q=%23%E6%97%A5%E6%9C%AC%E4%BA%BA%E8%B7%91%E5%88%B0%E5%90%88%E8%82%A5%E7%9C%8B%E7%BE%8A%E7%BE%8A%E5%A5%B3%E5%9B%A2%23) `389.0K 🔥` `NEW`
1. [国补取消后的第一波新机](https://s.weibo.com/weibo?q=%23%E5%9B%BD%E8%A1%A5%E5%8F%96%E6%B6%88%E5%90%8E%E7%9A%84%E7%AC%AC%E4%B8%80%E6%B3%A2%E6%96%B0%E6%9C%BA%23) `363.6K 🔥` `NEW`
1. [CBX将不再是EXO成员](https://s.weibo.com/weibo?q=%23CBX%E5%B0%86%E4%B8%8D%E5%86%8D%E6%98%AFEXO%E6%88%90%E5%91%98%23) `343.9K 🔥` `NEW`
1. [曝孙怡说吴宜泽比董子健好看多了](https://s.weibo.com/weibo?q=%23%E6%9B%9D%E5%AD%99%E6%80%A1%E8%AF%B4%E5%90%B4%E5%AE%9C%E6%B3%BD%E6%AF%94%E8%91%A3%E5%AD%90%E5%81%A5%E5%A5%BD%E7%9C%8B%E5%A4%9A%E4%BA%86%23) `338.9K 🔥` `NEW`
1. [白宫称打古巴因其距美仅90英里](https://s.weibo.com/weibo?q=%23%E7%99%BD%E5%AE%AB%E7%A7%B0%E6%89%93%E5%8F%A4%E5%B7%B4%E5%9B%A0%E5%85%B6%E8%B7%9D%E7%BE%8E%E4%BB%8590%E8%8B%B1%E9%87%8C%23) `333.8K 🔥` `NEW`
1. [詹姆斯生涯最快三双](https://s.weibo.com/weibo?q=%23%E8%A9%B9%E5%A7%86%E6%96%AF%E7%94%9F%E6%B6%AF%E6%9C%80%E5%BF%AB%E4%B8%89%E5%8F%8C%23) `327.6K 🔥` `NEW`
1. [鸿蒙为什么能闯出来](https://s.weibo.com/weibo?q=%23%E9%B8%BF%E8%92%99%E4%B8%BA%E4%BB%80%E4%B9%88%E8%83%BD%E9%97%AF%E5%87%BA%E6%9D%A5%23) `323.1K 🔥` `NEW`
1. [你能接受参加火锅婚宴吗](https://s.weibo.com/weibo?q=%23%E4%BD%A0%E8%83%BD%E6%8E%A5%E5%8F%97%E5%8F%82%E5%8A%A0%E7%81%AB%E9%94%85%E5%A9%9A%E5%AE%B4%E5%90%97%23) `322.1K 🔥` `NEW`
1. [赵丽颖怎么帅成这样](https://s.weibo.com/weibo?q=%23%E8%B5%B5%E4%B8%BD%E9%A2%96%E6%80%8E%E4%B9%88%E5%B8%85%E6%88%90%E8%BF%99%E6%A0%B7%23) `315.1K 🔥` `NEW`
1. [丁程鑫听到青稚名字的反应](https://s.weibo.com/weibo?q=%23%E4%B8%81%E7%A8%8B%E9%91%AB%E5%90%AC%E5%88%B0%E9%9D%92%E7%A8%9A%E5%90%8D%E5%AD%97%E7%9A%84%E5%8F%8D%E5%BA%94%23) `310.4K 🔥` `NEW`
1. [白小纯逛起湖南卫视跨年超话了](https://s.weibo.com/weibo?q=%23%E7%99%BD%E5%B0%8F%E7%BA%AF%E9%80%9B%E8%B5%B7%E6%B9%96%E5%8D%97%E5%8D%AB%E8%A7%86%E8%B7%A8%E5%B9%B4%E8%B6%85%E8%AF%9D%E4%BA%86%23) `305.4K 🔥` `NEW`
1. [鸿茅药业曾被撤销社会责任奖表彰](https://s.weibo.com/weibo?q=%23%E9%B8%BF%E8%8C%85%E8%8D%AF%E4%B8%9A%E6%9B%BE%E8%A2%AB%E6%92%A4%E9%94%80%E7%A4%BE%E4%BC%9A%E8%B4%A3%E4%BB%BB%E5%A5%96%E8%A1%A8%E5%BD%B0%23) `295.5K 🔥` `NEW`
1. [赵丽颖学会了游泳](https://s.weibo.com/weibo?q=%23%E8%B5%B5%E4%B8%BD%E9%A2%96%E5%AD%A6%E4%BC%9A%E4%BA%86%E6%B8%B8%E6%B3%B3%23) `295.2K 🔥` `NEW`
1. [黄金](https://s.weibo.com/weibo?q=%23%E9%BB%84%E9%87%91%23) `271.2K 🔥` `NEW`
1. [中国大姐28天闪婚美国低保老人](https://s.weibo.com/weibo?q=%23%E4%B8%AD%E5%9B%BD%E5%A4%A7%E5%A7%9028%E5%A4%A9%E9%97%AA%E5%A9%9A%E7%BE%8E%E5%9B%BD%E4%BD%8E%E4%BF%9D%E8%80%81%E4%BA%BA%23) `251.9K 🔥` `NEW`
1. [凡人修仙传2](https://s.weibo.com/weibo?q=%23%E5%87%A1%E4%BA%BA%E4%BF%AE%E4%BB%99%E4%BC%A02%23) `249.3K 🔥` `NEW`
1. [曝时代少年团2027个人外务](https://s.weibo.com/weibo?q=%23%E6%9B%9D%E6%97%B6%E4%BB%A3%E5%B0%91%E5%B9%B4%E5%9B%A22027%E4%B8%AA%E4%BA%BA%E5%A4%96%E5%8A%A1%23) `235.1K 🔥` `NEW`
1. [曝马丁院士论文11285数据异常](https://s.weibo.com/weibo?q=%23%E6%9B%9D%E9%A9%AC%E4%B8%81%E9%99%A2%E5%A3%AB%E8%AE%BA%E6%96%8711285%E6%95%B0%E6%8D%AE%E5%BC%82%E5%B8%B8%23) `225.5K 🔥` `NEW`
1. [孟子义问丁程鑫姐姐多大](https://s.weibo.com/weibo?q=%23%E5%AD%9F%E5%AD%90%E4%B9%89%E9%97%AE%E4%B8%81%E7%A8%8B%E9%91%AB%E5%A7%90%E5%A7%90%E5%A4%9A%E5%A4%A7%23) `198.9K 🔥` `NEW`
1. [高梓淇成功求婚女友](https://s.weibo.com/weibo?q=%23%E9%AB%98%E6%A2%93%E6%B7%87%E6%88%90%E5%8A%9F%E6%B1%82%E5%A9%9A%E5%A5%B3%E5%8F%8B%23) `197.8K 🔥` `NEW`
1. [白小纯超话回复CP粉](https://s.weibo.com/weibo?q=%23%E7%99%BD%E5%B0%8F%E7%BA%AF%E8%B6%85%E8%AF%9D%E5%9B%9E%E5%A4%8DCP%E7%B2%89%23) `194.0K 🔥` `NEW`
1. [杨洋不让江山官宣](https://s.weibo.com/weibo?q=%23%E6%9D%A8%E6%B4%8B%E4%B8%8D%E8%AE%A9%E6%B1%9F%E5%B1%B1%E5%AE%98%E5%AE%A3%23) `184.1K 🔥` `NEW`
1. [Token](https://s.weibo.com/weibo?q=%23Token%23) `176.9K 🔥` `NEW`
1. [张泉灵说一亿之后鸿蒙新故事才开始](https://s.weibo.com/weibo?q=%23%E5%BC%A0%E6%B3%89%E7%81%B5%E8%AF%B4%E4%B8%80%E4%BA%BF%E4%B9%8B%E5%90%8E%E9%B8%BF%E8%92%99%E6%96%B0%E6%95%85%E4%BA%8B%E6%89%8D%E5%BC%80%E5%A7%8B%23) `157.1K 🔥` `NEW`
1. [黄轩回应长生被儿子嫌弃是傻子](https://s.weibo.com/weibo?q=%23%E9%BB%84%E8%BD%A9%E5%9B%9E%E5%BA%94%E9%95%BF%E7%94%9F%E8%A2%AB%E5%84%BF%E5%AD%90%E5%AB%8C%E5%BC%83%E6%98%AF%E5%82%BB%E5%AD%90%23) `157.0K 🔥` `NEW`
1. [终极三国把炎亚纶P掉了](https://s.weibo.com/weibo?q=%23%E7%BB%88%E6%9E%81%E4%B8%89%E5%9B%BD%E6%8A%8A%E7%82%8E%E4%BA%9A%E7%BA%B6P%E6%8E%89%E4%BA%86%23) `156.0K 🔥` `NEW`
1. [男子说用8元套餐被称低端客户](https://s.weibo.com/weibo?q=%23%E7%94%B7%E5%AD%90%E8%AF%B4%E7%94%A88%E5%85%83%E5%A5%97%E9%A4%90%E8%A2%AB%E7%A7%B0%E4%BD%8E%E7%AB%AF%E5%AE%A2%E6%88%B7%23) `155.3K 🔥` `NEW`
1. [华山欠债80亿 牛首山250亿](https://s.weibo.com/weibo?q=%23%E5%8D%8E%E5%B1%B1%E6%AC%A0%E5%80%BA80%E4%BA%BF%20%E7%89%9B%E9%A6%96%E5%B1%B1250%E4%BA%BF%23) `154.9K 🔥` `NEW`
1. [羊羊女团](https://s.weibo.com/weibo?q=%23%E7%BE%8A%E7%BE%8A%E5%A5%B3%E5%9B%A2%23) `154.6K 🔥` `NEW`
1. [詹姆斯回应浓眉格林交易](https://s.weibo.com/weibo?q=%23%E8%A9%B9%E5%A7%86%E6%96%AF%E5%9B%9E%E5%BA%94%E6%B5%93%E7%9C%89%E6%A0%BC%E6%9E%97%E4%BA%A4%E6%98%93%23) `152.9K 🔥` `NEW`
1. [90岁老人把60岁子女熬干了](https://s.weibo.com/weibo?q=%2390%E5%B2%81%E8%80%81%E4%BA%BA%E6%8A%8A60%E5%B2%81%E5%AD%90%E5%A5%B3%E7%86%AC%E5%B9%B2%E4%BA%86%23) `152.8K 🔥` `NEW`
1. [朱伯丞你怎会留下这样的证据](https://s.weibo.com/weibo?q=%23%E6%9C%B1%E4%BC%AF%E4%B8%9E%E4%BD%A0%E6%80%8E%E4%BC%9A%E7%95%99%E4%B8%8B%E8%BF%99%E6%A0%B7%E7%9A%84%E8%AF%81%E6%8D%AE%23) `141.7K 🔥` `NEW`
1. [湖南卫视跨年彩排](https://s.weibo.com/weibo?q=%23%E6%B9%96%E5%8D%97%E5%8D%AB%E8%A7%86%E8%B7%A8%E5%B9%B4%E5%BD%A9%E6%8E%92%23) `138.5K 🔥` `NEW`
1. [WE对战DYG](https://s.weibo.com/weibo?q=%23WE%E5%AF%B9%E6%88%98DYG%23) `134.5K 🔥` `NEW`
1. [易烊千玺说上千问给新年开好头](https://s.weibo.com/weibo?q=%23%E6%98%93%E7%83%8A%E5%8D%83%E7%8E%BA%E8%AF%B4%E4%B8%8A%E5%8D%83%E9%97%AE%E7%BB%99%E6%96%B0%E5%B9%B4%E5%BC%80%E5%A5%BD%E5%A4%B4%23) `707.8K 🔥` `+1225%`
1. [演员袁某某被判赔补拍损失2489万](https://s.weibo.com/weibo?q=%23%E6%BC%94%E5%91%98%E8%A2%81%E6%9F%90%E6%9F%90%E8%A2%AB%E5%88%A4%E8%B5%94%E8%A1%A5%E6%8B%8D%E6%8D%9F%E5%A4%B12489%E4%B8%87%23) `295.3K 🔥` `-27%`
1. [国补](https://s.weibo.com/weibo?q=%23%E5%9B%BD%E8%A1%A5%23) `146.9K 🔥` `-63%`

Updated at 2026-12-30 16:02:34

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
