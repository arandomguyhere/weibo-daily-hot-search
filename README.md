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

1. [曝后会友期第二季选人](https://s.weibo.com/weibo?q=%23%E6%9B%9D%E5%90%8E%E4%BC%9A%E5%8F%8B%E6%9C%9F%E7%AC%AC%E4%BA%8C%E5%AD%A3%E9%80%89%E4%BA%BA%23) `1.5M 🔥` `NEW`
1. [探访海南热带雨林国家公园](https://s.weibo.com/weibo?q=%23%E6%8E%A2%E8%AE%BF%E6%B5%B7%E5%8D%97%E7%83%AD%E5%B8%A6%E9%9B%A8%E6%9E%97%E5%9B%BD%E5%AE%B6%E5%85%AC%E5%9B%AD%23) `703.2K 🔥` `NEW`
1. [鸿蒙星光盛典小艺作的曲炸场了](https://s.weibo.com/weibo?q=%23%E9%B8%BF%E8%92%99%E6%98%9F%E5%85%89%E7%9B%9B%E5%85%B8%E5%B0%8F%E8%89%BA%E4%BD%9C%E7%9A%84%E6%9B%B2%E7%82%B8%E5%9C%BA%E4%BA%86%23) `676.8K 🔥` `NEW`
1. [逐玉年度剧王争议](https://s.weibo.com/weibo?q=%23%E9%80%90%E7%8E%89%E5%B9%B4%E5%BA%A6%E5%89%A7%E7%8E%8B%E4%BA%89%E8%AE%AE%23) `593.2K 🔥` `NEW`
1. [北京积雪厚到盖住实拍相机](https://s.weibo.com/weibo?q=%23%E5%8C%97%E4%BA%AC%E7%A7%AF%E9%9B%AA%E5%8E%9A%E5%88%B0%E7%9B%96%E4%BD%8F%E5%AE%9E%E6%8B%8D%E7%9B%B8%E6%9C%BA%23) `576.7K 🔥` `NEW`
1. [现在就出发](https://s.weibo.com/weibo?q=%23%E7%8E%B0%E5%9C%A8%E5%B0%B1%E5%87%BA%E5%8F%91%23) `571.3K 🔥` `NEW`
1. [现熬东阿阿胶京东送到家](https://s.weibo.com/weibo?q=%23%E7%8E%B0%E7%86%AC%E4%B8%9C%E9%98%BF%E9%98%BF%E8%83%B6%E4%BA%AC%E4%B8%9C%E9%80%81%E5%88%B0%E5%AE%B6%23) `513.2K 🔥` `NEW`
1. [大雪](https://s.weibo.com/weibo?q=%23%E5%A4%A7%E9%9B%AA%23) `506.8K 🔥` `NEW`
1. [美股交易将与A股重合3.5小时](https://s.weibo.com/weibo?q=%23%E7%BE%8E%E8%82%A1%E4%BA%A4%E6%98%93%E5%B0%86%E4%B8%8EA%E8%82%A1%E9%87%8D%E5%90%883.5%E5%B0%8F%E6%97%B6%23) `387.3K 🔥` `NEW`
1. [字节腾讯等算力饥渴](https://s.weibo.com/weibo?q=%23%E5%AD%97%E8%8A%82%E8%85%BE%E8%AE%AF%E7%AD%89%E7%AE%97%E5%8A%9B%E9%A5%A5%E6%B8%B4%23) `386.9K 🔥` `NEW`
1. [赵丽颖当年被问儿子暖还是羊绒暖](https://s.weibo.com/weibo?q=%23%E8%B5%B5%E4%B8%BD%E9%A2%96%E5%BD%93%E5%B9%B4%E8%A2%AB%E9%97%AE%E5%84%BF%E5%AD%90%E6%9A%96%E8%BF%98%E6%98%AF%E7%BE%8A%E7%BB%92%E6%9A%96%23) `379.6K 🔥` `NEW`
1. [黑人博主哭诉美国到底怎么了](https://s.weibo.com/weibo?q=%23%E9%BB%91%E4%BA%BA%E5%8D%9A%E4%B8%BB%E5%93%AD%E8%AF%89%E7%BE%8E%E5%9B%BD%E5%88%B0%E5%BA%95%E6%80%8E%E4%B9%88%E4%BA%86%23) `370.4K 🔥` `NEW`
1. [F1阿布扎比收官战](https://s.weibo.com/weibo?q=%23F1%E9%98%BF%E5%B8%83%E6%89%8E%E6%AF%94%E6%94%B6%E5%AE%98%E6%88%98%23) `357.3K 🔥` `NEW`
1. [浪琴 公关能力](https://s.weibo.com/weibo?q=%23%E6%B5%AA%E7%90%B4%20%E5%85%AC%E5%85%B3%E8%83%BD%E5%8A%9B%23) `334.7K 🔥` `NEW`
1. [中小幼学生上下学都要有警察在场](https://s.weibo.com/weibo?q=%23%E4%B8%AD%E5%B0%8F%E5%B9%BC%E5%AD%A6%E7%94%9F%E4%B8%8A%E4%B8%8B%E5%AD%A6%E9%83%BD%E8%A6%81%E6%9C%89%E8%AD%A6%E5%AF%9F%E5%9C%A8%E5%9C%BA%23) `284.8K 🔥` `NEW`
1. [iPhoneDuo销量表现引热议](https://s.weibo.com/weibo?q=%23iPhoneDuo%E9%94%80%E9%87%8F%E8%A1%A8%E7%8E%B0%E5%BC%95%E7%83%AD%E8%AE%AE%23) `275.9K 🔥` `NEW`
1. [特鲁姆普说吴宜泽天赋惊人](https://s.weibo.com/weibo?q=%23%E7%89%B9%E9%B2%81%E5%A7%86%E6%99%AE%E8%AF%B4%E5%90%B4%E5%AE%9C%E6%B3%BD%E5%A4%A9%E8%B5%8B%E6%83%8A%E4%BA%BA%23) `262.3K 🔥` `NEW`
1. [王晨正说晋妈李勒优不敢和好](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E6%99%A8%E6%AD%A3%E8%AF%B4%E6%99%8B%E5%A6%88%E6%9D%8E%E5%8B%92%E4%BC%98%E4%B8%8D%E6%95%A2%E5%92%8C%E5%A5%BD%23) `260.6K 🔥` `NEW`
1. [陈赫一家人的鞋子全都摆在一起](https://s.weibo.com/weibo?q=%23%E9%99%88%E8%B5%AB%E4%B8%80%E5%AE%B6%E4%BA%BA%E7%9A%84%E9%9E%8B%E5%AD%90%E5%85%A8%E9%83%BD%E6%91%86%E5%9C%A8%E4%B8%80%E8%B5%B7%23) `254.9K 🔥` `NEW`
1. [36岁妈妈满头白发去墓地看望孩子](https://s.weibo.com/weibo?q=%2336%E5%B2%81%E5%A6%88%E5%A6%88%E6%BB%A1%E5%A4%B4%E7%99%BD%E5%8F%91%E5%8E%BB%E5%A2%93%E5%9C%B0%E7%9C%8B%E6%9C%9B%E5%AD%A9%E5%AD%90%23) `242.1K 🔥` `NEW`
1. [影视寒冬寒到徐冬冬](https://s.weibo.com/weibo?q=%23%E5%BD%B1%E8%A7%86%E5%AF%92%E5%86%AC%E5%AF%92%E5%88%B0%E5%BE%90%E5%86%AC%E5%86%AC%23) `184.3K 🔥` `NEW`
1. [王楚然丞磊合影](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E6%A5%9A%E7%84%B6%E4%B8%9E%E7%A3%8A%E5%90%88%E5%BD%B1%23) `179.4K 🔥` `NEW`
1. [王楚钦顺走熊猫玩偶](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E6%A5%9A%E9%92%A6%E9%A1%BA%E8%B5%B0%E7%86%8A%E7%8C%AB%E7%8E%A9%E5%81%B6%23) `175.4K 🔥` `NEW`
1. [浪琴未官宣杨紫代言](https://s.weibo.com/weibo?q=%23%E6%B5%AA%E7%90%B4%E6%9C%AA%E5%AE%98%E5%AE%A3%E6%9D%A8%E7%B4%AB%E4%BB%A3%E8%A8%80%23) `173.1K 🔥` `NEW`
1. [奥迪中国裁员](https://s.weibo.com/weibo?q=%23%E5%A5%A5%E8%BF%AA%E4%B8%AD%E5%9B%BD%E8%A3%81%E5%91%98%23) `160.7K 🔥` `NEW`
1. [马雪阳承认投李茂退团票](https://s.weibo.com/weibo?q=%23%E9%A9%AC%E9%9B%AA%E9%98%B3%E6%89%BF%E8%AE%A4%E6%8A%95%E6%9D%8E%E8%8C%82%E9%80%80%E5%9B%A2%E7%A5%A8%23) `159.4K 🔥` `NEW`
1. [莫斯科再遭大规模无人机袭击](https://s.weibo.com/weibo?q=%23%E8%8E%AB%E6%96%AF%E7%A7%91%E5%86%8D%E9%81%AD%E5%A4%A7%E8%A7%84%E6%A8%A1%E6%97%A0%E4%BA%BA%E6%9C%BA%E8%A2%AD%E5%87%BB%23) `158.9K 🔥` `NEW`
1. [刘宇宁男艺人热度断层第一](https://s.weibo.com/weibo?q=%23%E5%88%98%E5%AE%87%E5%AE%81%E7%94%B7%E8%89%BA%E4%BA%BA%E7%83%AD%E5%BA%A6%E6%96%AD%E5%B1%82%E7%AC%AC%E4%B8%80%23) `147.3K 🔥` `NEW`
1. [吴宣仪的脸肿么了](https://s.weibo.com/weibo?q=%23%E5%90%B4%E5%AE%A3%E4%BB%AA%E7%9A%84%E8%84%B8%E8%82%BF%E4%B9%88%E4%BA%86%23) `139.3K 🔥` `NEW`
1. [二年级女孩回家像拍科幻片](https://s.weibo.com/weibo?q=%23%E4%BA%8C%E5%B9%B4%E7%BA%A7%E5%A5%B3%E5%AD%A9%E5%9B%9E%E5%AE%B6%E5%83%8F%E6%8B%8D%E7%A7%91%E5%B9%BB%E7%89%87%23) `122.8K 🔥` `NEW`
1. [浪琴致歉不能只停留在口头安抚](https://s.weibo.com/weibo?q=%23%E6%B5%AA%E7%90%B4%E8%87%B4%E6%AD%89%E4%B8%8D%E8%83%BD%E5%8F%AA%E5%81%9C%E7%95%99%E5%9C%A8%E5%8F%A3%E5%A4%B4%E5%AE%89%E6%8A%9A%23) `120.6K 🔥` `NEW`
1. [黄仁勋无犯罪证据](https://s.weibo.com/weibo?q=%23%E9%BB%84%E4%BB%81%E5%8B%8B%E6%97%A0%E7%8A%AF%E7%BD%AA%E8%AF%81%E6%8D%AE%23) `113.6K 🔥` `NEW`
1. [华人厨师遇害案12岁嫌疑人否认指控](https://s.weibo.com/weibo?q=%23%E5%8D%8E%E4%BA%BA%E5%8E%A8%E5%B8%88%E9%81%87%E5%AE%B3%E6%A1%8812%E5%B2%81%E5%AB%8C%E7%96%91%E4%BA%BA%E5%90%A6%E8%AE%A4%E6%8C%87%E6%8E%A7%23) `108.5K 🔥` `NEW`
1. [张馨予170被何捷拍成小矮人](https://s.weibo.com/weibo?q=%23%E5%BC%A0%E9%A6%A8%E4%BA%88170%E8%A2%AB%E4%BD%95%E6%8D%B7%E6%8B%8D%E6%88%90%E5%B0%8F%E7%9F%AE%E4%BA%BA%23) `108.2K 🔥` `NEW`
1. [低收入家庭上普拉提课](https://s.weibo.com/weibo?q=%23%E4%BD%8E%E6%94%B6%E5%85%A5%E5%AE%B6%E5%BA%AD%E4%B8%8A%E6%99%AE%E6%8B%89%E6%8F%90%E8%AF%BE%23) `107.5K 🔥` `NEW`
1. [吴宜泽无缘英锦赛冠军](https://s.weibo.com/weibo?q=%23%E5%90%B4%E5%AE%9C%E6%B3%BD%E6%97%A0%E7%BC%98%E8%8B%B1%E9%94%A6%E8%B5%9B%E5%86%A0%E5%86%9B%23) `103.5K 🔥` `NEW`
1. [TOP登陆少年最贴合头像的一集](https://s.weibo.com/weibo?q=%23TOP%E7%99%BB%E9%99%86%E5%B0%91%E5%B9%B4%E6%9C%80%E8%B4%B4%E5%90%88%E5%A4%B4%E5%83%8F%E7%9A%84%E4%B8%80%E9%9B%86%23) `102.1K 🔥` `NEW`
1. [任贤齐感谢刘宇宁](https://s.weibo.com/weibo?q=%23%E4%BB%BB%E8%B4%A4%E9%BD%90%E6%84%9F%E8%B0%A2%E5%88%98%E5%AE%87%E5%AE%81%23) `100.6K 🔥` `NEW`
1. [尖叫之夜微指前十](https://s.weibo.com/weibo?q=%23%E5%B0%96%E5%8F%AB%E4%B9%8B%E5%A4%9C%E5%BE%AE%E6%8C%87%E5%89%8D%E5%8D%81%23) `100.6K 🔥` `NEW`
1. [小米澎程N70闯1000辆电动车](https://s.weibo.com/weibo?q=%23%E5%B0%8F%E7%B1%B3%E6%BE%8E%E7%A8%8BN70%E9%97%AF1000%E8%BE%86%E7%94%B5%E5%8A%A8%E8%BD%A6%23) `100.4K 🔥` `NEW`
1. [12岁男孩踩死华人厨师最多只关18个月](https://s.weibo.com/weibo?q=%2312%E5%B2%81%E7%94%B7%E5%AD%A9%E8%B8%A9%E6%AD%BB%E5%8D%8E%E4%BA%BA%E5%8E%A8%E5%B8%88%E6%9C%80%E5%A4%9A%E5%8F%AA%E5%85%B318%E4%B8%AA%E6%9C%88%23) `873.8K 🔥` `+581%`
1. [孙颖莎把张本美和打到快哭了](https://s.weibo.com/weibo?q=%23%E5%AD%99%E9%A2%96%E8%8E%8E%E6%8A%8A%E5%BC%A0%E6%9C%AC%E7%BE%8E%E5%92%8C%E6%89%93%E5%88%B0%E5%BF%AB%E5%93%AD%E4%BA%86%23) `482.6K 🔥` `+539%`
1. [浪琴致歉](https://s.weibo.com/weibo?q=%23%E6%B5%AA%E7%90%B4%E8%87%B4%E6%AD%89%23) `379.2K 🔥` `+431%`
1. [曝吃播邓炫疯假吃](https://s.weibo.com/weibo?q=%23%E6%9B%9D%E5%90%83%E6%92%AD%E9%82%93%E7%82%AB%E7%96%AF%E5%81%87%E5%90%83%23) `340.5K 🔥` `+369%`
1. [男的不是不爱吃是没吃过](https://s.weibo.com/weibo?q=%23%E7%94%B7%E7%9A%84%E4%B8%8D%E6%98%AF%E4%B8%8D%E7%88%B1%E5%90%83%E6%98%AF%E6%B2%A1%E5%90%83%E8%BF%87%23) `260.9K 🔥` `+368%`
1. [田曦薇李一桐真的回不去了吗](https://s.weibo.com/weibo?q=%23%E7%94%B0%E6%9B%A6%E8%96%87%E6%9D%8E%E4%B8%80%E6%A1%90%E7%9C%9F%E7%9A%84%E5%9B%9E%E4%B8%8D%E5%8E%BB%E4%BA%86%E5%90%97%23) `217.5K 🔥` `+130%`
1. [陆毅女儿长相酷似张家齐](https://s.weibo.com/weibo?q=%23%E9%99%86%E6%AF%85%E5%A5%B3%E5%84%BF%E9%95%BF%E7%9B%B8%E9%85%B7%E4%BC%BC%E5%BC%A0%E5%AE%B6%E9%BD%90%23) `200.0K 🔥` `+185%`
1. [小猫脚受伤看病被大狗插队](https://s.weibo.com/weibo?q=%23%E5%B0%8F%E7%8C%AB%E8%84%9A%E5%8F%97%E4%BC%A4%E7%9C%8B%E7%97%85%E8%A2%AB%E5%A4%A7%E7%8B%97%E6%8F%92%E9%98%9F%23) `189.9K 🔥` `+354%`
1. [闺蜜八年不吃辣新男友做到了](https://s.weibo.com/weibo?q=%23%E9%97%BA%E8%9C%9C%E5%85%AB%E5%B9%B4%E4%B8%8D%E5%90%83%E8%BE%A3%E6%96%B0%E7%94%B7%E5%8F%8B%E5%81%9A%E5%88%B0%E4%BA%86%23) `156.6K 🔥` `+183%`
1. [Suk点赞粉丝](https://s.weibo.com/weibo?q=%23Suk%E7%82%B9%E8%B5%9E%E7%B2%89%E4%B8%9D%23) `125.1K 🔥` `+198%`

Updated at 2026-12-07 09:09:53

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
