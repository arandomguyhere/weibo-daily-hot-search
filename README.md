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

1. [青稚觉得白小纯不努力](https://s.weibo.com/weibo?q=%23%E9%9D%92%E7%A8%9A%E8%A7%89%E5%BE%97%E7%99%BD%E5%B0%8F%E7%BA%AF%E4%B8%8D%E5%8A%AA%E5%8A%9B%23) `117.3K 🔥` `NEW`
1. [李在明登山鞋底开裂脱落画面](https://s.weibo.com/weibo?q=%23%E6%9D%8E%E5%9C%A8%E6%98%8E%E7%99%BB%E5%B1%B1%E9%9E%8B%E5%BA%95%E5%BC%80%E8%A3%82%E8%84%B1%E8%90%BD%E7%94%BB%E9%9D%A2%23) `88.3K 🔥` `NEW`
1. [服务消费上新解锁美好生活新体验](https://s.weibo.com/weibo?q=%23%E6%9C%8D%E5%8A%A1%E6%B6%88%E8%B4%B9%E4%B8%8A%E6%96%B0%E8%A7%A3%E9%94%81%E7%BE%8E%E5%A5%BD%E7%94%9F%E6%B4%BB%E6%96%B0%E4%BD%93%E9%AA%8C%23) `84.0K 🔥` `NEW`
1. [好羽绒服总要有个答案](https://s.weibo.com/weibo?q=%23%E5%A5%BD%E7%BE%BD%E7%BB%92%E6%9C%8D%E6%80%BB%E8%A6%81%E6%9C%89%E4%B8%AA%E7%AD%94%E6%A1%88%23) `83.9K 🔥` `NEW`
1. [厉娜和何洁谁在说谎](https://s.weibo.com/weibo?q=%23%E5%8E%89%E5%A8%9C%E5%92%8C%E4%BD%95%E6%B4%81%E8%B0%81%E5%9C%A8%E8%AF%B4%E8%B0%8E%23) `83.8K 🔥` `NEW`
1. [曝沈佳润黄忆慈陆雨萱确定参加浪妹](https://s.weibo.com/weibo?q=%23%E6%9B%9D%E6%B2%88%E4%BD%B3%E6%B6%A6%E9%BB%84%E5%BF%86%E6%85%88%E9%99%86%E9%9B%A8%E8%90%B1%E7%A1%AE%E5%AE%9A%E5%8F%82%E5%8A%A0%E6%B5%AA%E5%A6%B9%23) `83.8K 🔥` `NEW`
1. [神23回地球](https://s.weibo.com/weibo?q=%23%E7%A5%9E23%E5%9B%9E%E5%9C%B0%E7%90%83%23) `83.0K 🔥` `NEW`
1. [阿森纳2比2曼城](https://s.weibo.com/weibo?q=%23%E9%98%BF%E6%A3%AE%E7%BA%B32%E6%AF%942%E6%9B%BC%E5%9F%8E%23) `82.9K 🔥` `NEW`
1. [女子双腿绑21条活蛇过海关被拦](https://s.weibo.com/weibo?q=%23%E5%A5%B3%E5%AD%90%E5%8F%8C%E8%85%BF%E7%BB%9121%E6%9D%A1%E6%B4%BB%E8%9B%87%E8%BF%87%E6%B5%B7%E5%85%B3%E8%A2%AB%E6%8B%A6%23) `82.6K 🔥` `NEW`
1. [深层龋齿怎么处理](https://s.weibo.com/weibo?q=%23%E6%B7%B1%E5%B1%82%E9%BE%8B%E9%BD%BF%E6%80%8E%E4%B9%88%E5%A4%84%E7%90%86%23) `82.4K 🔥` `NEW`
1. [中国男篮vs黎巴嫩男篮](https://s.weibo.com/weibo?q=%23%E4%B8%AD%E5%9B%BD%E7%94%B7%E7%AF%AEvs%E9%BB%8E%E5%B7%B4%E5%AB%A9%E7%94%B7%E7%AF%AE%23) `82.2K 🔥` `NEW`
1. [王子璇评论区](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E5%AD%90%E7%92%87%E8%AF%84%E8%AE%BA%E5%8C%BA%23) `82.0K 🔥` `NEW`
1. [Lisa伴舞拍Lisa屁股](https://s.weibo.com/weibo?q=%23Lisa%E4%BC%B4%E8%88%9E%E6%8B%8DLisa%E5%B1%81%E8%82%A1%23) `81.7K 🔥` `NEW`
1. [厉娜怕自己影响何洁掉粉](https://s.weibo.com/weibo?q=%23%E5%8E%89%E5%A8%9C%E6%80%95%E8%87%AA%E5%B7%B1%E5%BD%B1%E5%93%8D%E4%BD%95%E6%B4%81%E6%8E%89%E7%B2%89%23) `81.5K 🔥` `NEW`
1. [今年是暖冬前冬冷后冬暖](https://s.weibo.com/weibo?q=%23%E4%BB%8A%E5%B9%B4%E6%98%AF%E6%9A%96%E5%86%AC%E5%89%8D%E5%86%AC%E5%86%B7%E5%90%8E%E5%86%AC%E6%9A%96%23) `81.4K 🔥` `NEW`
1. [于谦墓前摆满止咳片和手写信](https://s.weibo.com/weibo?q=%23%E4%BA%8E%E8%B0%A6%E5%A2%93%E5%89%8D%E6%91%86%E6%BB%A1%E6%AD%A2%E5%92%B3%E7%89%87%E5%92%8C%E6%89%8B%E5%86%99%E4%BF%A1%23) `81.0K 🔥` `NEW`
1. [孙千完全千颂伊](https://s.weibo.com/weibo?q=%23%E5%AD%99%E5%8D%83%E5%AE%8C%E5%85%A8%E5%8D%83%E9%A2%82%E4%BC%8A%23) `81.0K 🔥` `NEW`
1. [白敬亭 造梗](https://s.weibo.com/weibo?q=%23%E7%99%BD%E6%95%AC%E4%BA%AD%20%E9%80%A0%E6%A2%97%23) `79.8K 🔥` `NEW`
1. [你看见我的辛苦我就不辛苦](https://s.weibo.com/weibo?q=%23%E4%BD%A0%E7%9C%8B%E8%A7%81%E6%88%91%E7%9A%84%E8%BE%9B%E8%8B%A6%E6%88%91%E5%B0%B1%E4%B8%8D%E8%BE%9B%E8%8B%A6%23) `77.9K 🔥` `NEW`
1. [青稚平时成绩](https://s.weibo.com/weibo?q=%23%E9%9D%92%E7%A8%9A%E5%B9%B3%E6%97%B6%E6%88%90%E7%BB%A9%23) `74.2K 🔥` `NEW`
1. [曝大美助理聊天记录](https://s.weibo.com/weibo?q=%23%E6%9B%9D%E5%A4%A7%E7%BE%8E%E5%8A%A9%E7%90%86%E8%81%8A%E5%A4%A9%E8%AE%B0%E5%BD%95%23) `69.9K 🔥` `NEW`
1. [王子璇卷发教程翻车](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E5%AD%90%E7%92%87%E5%8D%B7%E5%8F%91%E6%95%99%E7%A8%8B%E7%BF%BB%E8%BD%A6%23) `69.6K 🔥` `NEW`
1. [鲁豫被14岁女孩的表达惊艳到](https://s.weibo.com/weibo?q=%23%E9%B2%81%E8%B1%AB%E8%A2%AB14%E5%B2%81%E5%A5%B3%E5%AD%A9%E7%9A%84%E8%A1%A8%E8%BE%BE%E6%83%8A%E8%89%B3%E5%88%B0%23) `68.6K 🔥` `NEW`
1. [央行26年来首次大修存贷款利率](https://s.weibo.com/weibo?q=%23%E5%A4%AE%E8%A1%8C26%E5%B9%B4%E6%9D%A5%E9%A6%96%E6%AC%A1%E5%A4%A7%E4%BF%AE%E5%AD%98%E8%B4%B7%E6%AC%BE%E5%88%A9%E7%8E%87%23) `67.6K 🔥` `NEW`
1. [白小纯夏决数据](https://s.weibo.com/weibo?q=%23%E7%99%BD%E5%B0%8F%E7%BA%AF%E5%A4%8F%E5%86%B3%E6%95%B0%E6%8D%AE%23) `67.4K 🔥` `NEW`
1. [曝高迪抢大美手机删证据](https://s.weibo.com/weibo?q=%23%E6%9B%9D%E9%AB%98%E8%BF%AA%E6%8A%A2%E5%A4%A7%E7%BE%8E%E6%89%8B%E6%9C%BA%E5%88%A0%E8%AF%81%E6%8D%AE%23) `65.5K 🔥` `NEW`
1. [曾艳芬黄婷婷聊天记录](https://s.weibo.com/weibo?q=%23%E6%9B%BE%E8%89%B3%E8%8A%AC%E9%BB%84%E5%A9%B7%E5%A9%B7%E8%81%8A%E5%A4%A9%E8%AE%B0%E5%BD%95%23) `64.9K 🔥` `NEW`
1. [蔡徐坤清唱情人给许佳琪安崎伴奏](https://s.weibo.com/weibo?q=%23%E8%94%A1%E5%BE%90%E5%9D%A4%E6%B8%85%E5%94%B1%E6%83%85%E4%BA%BA%E7%BB%99%E8%AE%B8%E4%BD%B3%E7%90%AA%E5%AE%89%E5%B4%8E%E4%BC%B4%E5%A5%8F%23) `63.6K 🔥` `NEW`
1. [半个娱乐圈歌手在看蔡徐坤演唱会](https://s.weibo.com/weibo?q=%23%E5%8D%8A%E4%B8%AA%E5%A8%B1%E4%B9%90%E5%9C%88%E6%AD%8C%E6%89%8B%E5%9C%A8%E7%9C%8B%E8%94%A1%E5%BE%90%E5%9D%A4%E6%BC%94%E5%94%B1%E4%BC%9A%23) `59.9K 🔥` `NEW`
1. [香港餐厅说普通话遭甩脸](https://s.weibo.com/weibo?q=%23%E9%A6%99%E6%B8%AF%E9%A4%90%E5%8E%85%E8%AF%B4%E6%99%AE%E9%80%9A%E8%AF%9D%E9%81%AD%E7%94%A9%E8%84%B8%23) `51.0K 🔥` `NEW`
1. [大叔谎称在跑车实际刷抖音](https://s.weibo.com/weibo?q=%23%E5%A4%A7%E5%8F%94%E8%B0%8E%E7%A7%B0%E5%9C%A8%E8%B7%91%E8%BD%A6%E5%AE%9E%E9%99%85%E5%88%B7%E6%8A%96%E9%9F%B3%23) `51.0K 🔥` `NEW`
1. [3名航天员踏上回家之旅](https://s.weibo.com/weibo?q=%233%E5%90%8D%E8%88%AA%E5%A4%A9%E5%91%98%E8%B8%8F%E4%B8%8A%E5%9B%9E%E5%AE%B6%E4%B9%8B%E6%97%85%23) `50.1K 🔥` `NEW`
1. [许飞说别听我说看我做什么](https://s.weibo.com/weibo?q=%23%E8%AE%B8%E9%A3%9E%E8%AF%B4%E5%88%AB%E5%90%AC%E6%88%91%E8%AF%B4%E7%9C%8B%E6%88%91%E5%81%9A%E4%BB%80%E4%B9%88%23) `49.6K 🔥` `NEW`
1. [花2800万元建饮水工程却没水喝](https://s.weibo.com/weibo?q=%23%E8%8A%B12800%E4%B8%87%E5%85%83%E5%BB%BA%E9%A5%AE%E6%B0%B4%E5%B7%A5%E7%A8%8B%E5%8D%B4%E6%B2%A1%E6%B0%B4%E5%96%9D%23) `48.7K 🔥` `NEW`
1. [WBG世界赛小组赛状态](https://s.weibo.com/weibo?q=%23WBG%E4%B8%96%E7%95%8C%E8%B5%9B%E5%B0%8F%E7%BB%84%E8%B5%9B%E7%8A%B6%E6%80%81%23) `47.6K 🔥` `NEW`
1. [经常吃4种食物胃癌风险低](https://s.weibo.com/weibo?q=%23%E7%BB%8F%E5%B8%B8%E5%90%834%E7%A7%8D%E9%A3%9F%E7%89%A9%E8%83%83%E7%99%8C%E9%A3%8E%E9%99%A9%E4%BD%8E%23) `45.8K 🔥` `NEW`
1. [迪丽热巴扯披肩这一下](https://s.weibo.com/weibo?q=%23%E8%BF%AA%E4%B8%BD%E7%83%AD%E5%B7%B4%E6%89%AF%E6%8A%AB%E8%82%A9%E8%BF%99%E4%B8%80%E4%B8%8B%23) `45.0K 🔥` `NEW`
1. [时代峰峻回应左奇函相册](https://s.weibo.com/weibo?q=%23%E6%97%B6%E4%BB%A3%E5%B3%B0%E5%B3%BB%E5%9B%9E%E5%BA%94%E5%B7%A6%E5%A5%87%E5%87%BD%E7%9B%B8%E5%86%8C%23) `43.7K 🔥` `NEW`
1. [成毅莲花楼两京十五日双破万](https://s.weibo.com/weibo?q=%23%E6%88%90%E6%AF%85%E8%8E%B2%E8%8A%B1%E6%A5%BC%E4%B8%A4%E4%BA%AC%E5%8D%81%E4%BA%94%E6%97%A5%E5%8F%8C%E7%A0%B4%E4%B8%87%23) `42.7K 🔥` `NEW`
1. [鹿晗gapday放的烟花是七彩祥云](https://s.weibo.com/weibo?q=%23%E9%B9%BF%E6%99%97gapday%E6%94%BE%E7%9A%84%E7%83%9F%E8%8A%B1%E6%98%AF%E4%B8%83%E5%BD%A9%E7%A5%A5%E4%BA%91%23) `42.7K 🔥` `NEW`
1. [张杰回到酒店竟然还有美食在等我](https://s.weibo.com/weibo?q=%23%E5%BC%A0%E6%9D%B0%E5%9B%9E%E5%88%B0%E9%85%92%E5%BA%97%E7%AB%9F%E7%84%B6%E8%BF%98%E6%9C%89%E7%BE%8E%E9%A3%9F%E5%9C%A8%E7%AD%89%E6%88%91%23) `42.4K 🔥` `NEW`
1. [范丞丞开跑车上班](https://s.weibo.com/weibo?q=%23%E8%8C%83%E4%B8%9E%E4%B8%9E%E5%BC%80%E8%B7%91%E8%BD%A6%E4%B8%8A%E7%8F%AD%23) `40.6K 🔥` `NEW`
1. [被65岁婆婆的身材管理卷到了](https://s.weibo.com/weibo?q=%23%E8%A2%AB65%E5%B2%81%E5%A9%86%E5%A9%86%E7%9A%84%E8%BA%AB%E6%9D%90%E7%AE%A1%E7%90%86%E5%8D%B7%E5%88%B0%E4%BA%86%23) `39.2K 🔥` `NEW`
1. [JackeyLove辟谣转会传闻](https://s.weibo.com/weibo?q=%23JackeyLove%E8%BE%9F%E8%B0%A3%E8%BD%AC%E4%BC%9A%E4%BC%A0%E9%97%BB%23) `37.5K 🔥` `NEW`
1. [学生如厕四分钟后突然会写](https://s.weibo.com/weibo?q=%23%E5%AD%A6%E7%94%9F%E5%A6%82%E5%8E%95%E5%9B%9B%E5%88%86%E9%92%9F%E5%90%8E%E7%AA%81%E7%84%B6%E4%BC%9A%E5%86%99%23) `37.1K 🔥` `NEW`
1. [宋亚轩鞋子上这是什么](https://s.weibo.com/weibo?q=%23%E5%AE%8B%E4%BA%9A%E8%BD%A9%E9%9E%8B%E5%AD%90%E4%B8%8A%E8%BF%99%E6%98%AF%E4%BB%80%E4%B9%88%23) `36.9K 🔥` `NEW`
1. [神23采用3圈快速返回方案](https://s.weibo.com/weibo?q=%23%E7%A5%9E23%E9%87%87%E7%94%A83%E5%9C%88%E5%BF%AB%E9%80%9F%E8%BF%94%E5%9B%9E%E6%96%B9%E6%A1%88%23) `36.9K 🔥` `NEW`
1. [许飞说付三万可以写序](https://s.weibo.com/weibo?q=%23%E8%AE%B8%E9%A3%9E%E8%AF%B4%E4%BB%98%E4%B8%89%E4%B8%87%E5%8F%AF%E4%BB%A5%E5%86%99%E5%BA%8F%23) `36.9K 🔥` `NEW`
1. [suk摘墨镜](https://s.weibo.com/weibo?q=%23suk%E6%91%98%E5%A2%A8%E9%95%9C%23) `36.9K 🔥` `NEW`
1. [国考行测难度引考生吐槽](https://s.weibo.com/weibo?q=%23%E5%9B%BD%E8%80%83%E8%A1%8C%E6%B5%8B%E9%9A%BE%E5%BA%A6%E5%BC%95%E8%80%83%E7%94%9F%E5%90%90%E6%A7%BD%23) `36.9K 🔥` `NEW`

Updated at 2026-11-30 02:55:15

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
