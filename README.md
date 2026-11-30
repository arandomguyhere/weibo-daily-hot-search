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

1. [腿式机器人出口管制](https://s.weibo.com/weibo?q=%23%E8%85%BF%E5%BC%8F%E6%9C%BA%E5%99%A8%E4%BA%BA%E5%87%BA%E5%8F%A3%E7%AE%A1%E5%88%B6%23) `611.4K 🔥` `NEW`
1. [白小纯真显化成功了](https://s.weibo.com/weibo?q=%23%E7%99%BD%E5%B0%8F%E7%BA%AF%E7%9C%9F%E6%98%BE%E5%8C%96%E6%88%90%E5%8A%9F%E4%BA%86%23) `443.4K 🔥` `NEW`
1. [非遗大会首次在中国举办](https://s.weibo.com/weibo?q=%23%E9%9D%9E%E9%81%97%E5%A4%A7%E4%BC%9A%E9%A6%96%E6%AC%A1%E5%9C%A8%E4%B8%AD%E5%9B%BD%E4%B8%BE%E5%8A%9E%23) `365.2K 🔥` `NEW`
1. [医院回应孩子没生殖器产检无异常](https://s.weibo.com/weibo?q=%23%E5%8C%BB%E9%99%A2%E5%9B%9E%E5%BA%94%E5%AD%A9%E5%AD%90%E6%B2%A1%E7%94%9F%E6%AE%96%E5%99%A8%E4%BA%A7%E6%A3%80%E6%97%A0%E5%BC%82%E5%B8%B8%23) `289.3K 🔥` `NEW`
1. [导演说朱瞻基除了成毅还能是谁](https://s.weibo.com/weibo?q=%23%E5%AF%BC%E6%BC%94%E8%AF%B4%E6%9C%B1%E7%9E%BB%E5%9F%BA%E9%99%A4%E4%BA%86%E6%88%90%E6%AF%85%E8%BF%98%E8%83%BD%E6%98%AF%E8%B0%81%23) `279.2K 🔥` `NEW`
1. [越来越多人站厉娜了](https://s.weibo.com/weibo?q=%23%E8%B6%8A%E6%9D%A5%E8%B6%8A%E5%A4%9A%E4%BA%BA%E7%AB%99%E5%8E%89%E5%A8%9C%E4%BA%86%23) `278.9K 🔥` `NEW`
1. [Bin和Knight休息](https://s.weibo.com/weibo?q=%23Bin%E5%92%8CKnight%E4%BC%91%E6%81%AF%23) `273.4K 🔥` `NEW`
1. [孙颖莎11比0后笑了](https://s.weibo.com/weibo?q=%23%E5%AD%99%E9%A2%96%E8%8E%8E11%E6%AF%940%E5%90%8E%E7%AC%91%E4%BA%86%23) `250.6K 🔥` `NEW`
1. [失主向迪士尼捡14万戒指者道歉](https://s.weibo.com/weibo?q=%23%E5%A4%B1%E4%B8%BB%E5%90%91%E8%BF%AA%E5%A3%AB%E5%B0%BC%E6%8D%A114%E4%B8%87%E6%88%92%E6%8C%87%E8%80%85%E9%81%93%E6%AD%89%23) `235.1K 🔥` `NEW`
1. [对部分腿式机器人相关物项实施出口管制](https://s.weibo.com/weibo?q=%23%E5%AF%B9%E9%83%A8%E5%88%86%E8%85%BF%E5%BC%8F%E6%9C%BA%E5%99%A8%E4%BA%BA%E7%9B%B8%E5%85%B3%E7%89%A9%E9%A1%B9%E5%AE%9E%E6%96%BD%E5%87%BA%E5%8F%A3%E7%AE%A1%E5%88%B6%23) `197.3K 🔥` `NEW`
1. [孩子没生殖器产检无异常母亲发声](https://s.weibo.com/weibo?q=%23%E5%AD%A9%E5%AD%90%E6%B2%A1%E7%94%9F%E6%AE%96%E5%99%A8%E4%BA%A7%E6%A3%80%E6%97%A0%E5%BC%82%E5%B8%B8%E6%AF%8D%E4%BA%B2%E5%8F%91%E5%A3%B0%23) `183.2K 🔥` `NEW`
1. [感觉许飞也是一直在表演感情](https://s.weibo.com/weibo?q=%23%E6%84%9F%E8%A7%89%E8%AE%B8%E9%A3%9E%E4%B9%9F%E6%98%AF%E4%B8%80%E7%9B%B4%E5%9C%A8%E8%A1%A8%E6%BC%94%E6%84%9F%E6%83%85%23) `171.3K 🔥` `NEW`
1. [难怪导演找娜然演妲己](https://s.weibo.com/weibo?q=%23%E9%9A%BE%E6%80%AA%E5%AF%BC%E6%BC%94%E6%89%BE%E5%A8%9C%E7%84%B6%E6%BC%94%E5%A6%B2%E5%B7%B1%23) `105.9K 🔥` `NEW`
1. [七个月就挣了辆特斯拉吗](https://s.weibo.com/weibo?q=%23%E4%B8%83%E4%B8%AA%E6%9C%88%E5%B0%B1%E6%8C%A3%E4%BA%86%E8%BE%86%E7%89%B9%E6%96%AF%E6%8B%89%E5%90%97%23) `96.3K 🔥` `NEW`
1. [王楚钦国乒唯一入围体坛榜样男选手](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E6%A5%9A%E9%92%A6%E5%9B%BD%E4%B9%92%E5%94%AF%E4%B8%80%E5%85%A5%E5%9B%B4%E4%BD%93%E5%9D%9B%E6%A6%9C%E6%A0%B7%E7%94%B7%E9%80%89%E6%89%8B%23) `86.7K 🔥` `NEW`
1. [孙颖莎零封苏籽童](https://s.weibo.com/weibo?q=%23%E5%AD%99%E9%A2%96%E8%8E%8E%E9%9B%B6%E5%B0%81%E8%8B%8F%E7%B1%BD%E7%AB%A5%23) `78.1K 🔥` `NEW`
1. [成毅喊吴京谢霆锋李连杰大哥哥](https://s.weibo.com/weibo?q=%23%E6%88%90%E6%AF%85%E5%96%8A%E5%90%B4%E4%BA%AC%E8%B0%A2%E9%9C%86%E9%94%8B%E6%9D%8E%E8%BF%9E%E6%9D%B0%E5%A4%A7%E5%93%A5%E5%93%A5%23) `76.0K 🔥` `NEW`
1. [因为许飞那边站不下了吗](https://s.weibo.com/weibo?q=%23%E5%9B%A0%E4%B8%BA%E8%AE%B8%E9%A3%9E%E9%82%A3%E8%BE%B9%E7%AB%99%E4%B8%8D%E4%B8%8B%E4%BA%86%E5%90%97%23) `74.9K 🔥` `NEW`
1. [许嵩真的是人生赢家](https://s.weibo.com/weibo?q=%23%E8%AE%B8%E5%B5%A9%E7%9C%9F%E7%9A%84%E6%98%AF%E4%BA%BA%E7%94%9F%E8%B5%A2%E5%AE%B6%23) `67.4K 🔥` `NEW`
1. [星光大赏确认出席的明星](https://s.weibo.com/weibo?q=%23%E6%98%9F%E5%85%89%E5%A4%A7%E8%B5%8F%E7%A1%AE%E8%AE%A4%E5%87%BA%E5%B8%AD%E7%9A%84%E6%98%8E%E6%98%9F%23) `66.7K 🔥` `NEW`
1. [日本56岁男子碰到路人肩膀被打死](https://s.weibo.com/weibo?q=%23%E6%97%A5%E6%9C%AC56%E5%B2%81%E7%94%B7%E5%AD%90%E7%A2%B0%E5%88%B0%E8%B7%AF%E4%BA%BA%E8%82%A9%E8%86%80%E8%A2%AB%E6%89%93%E6%AD%BB%23) `66.1K 🔥` `NEW`
1. [大宋大明发饰两个极端](https://s.weibo.com/weibo?q=%23%E5%A4%A7%E5%AE%8B%E5%A4%A7%E6%98%8E%E5%8F%91%E9%A5%B0%E4%B8%A4%E4%B8%AA%E6%9E%81%E7%AB%AF%23) `64.9K 🔥` `NEW`
1. [年轻人的上班思路好通透](https://s.weibo.com/weibo?q=%23%E5%B9%B4%E8%BD%BB%E4%BA%BA%E7%9A%84%E4%B8%8A%E7%8F%AD%E6%80%9D%E8%B7%AF%E5%A5%BD%E9%80%9A%E9%80%8F%23) `63.9K 🔥` `NEW`
1. [维持两性关系像中彩票](https://s.weibo.com/weibo?q=%23%E7%BB%B4%E6%8C%81%E4%B8%A4%E6%80%A7%E5%85%B3%E7%B3%BB%E5%83%8F%E4%B8%AD%E5%BD%A9%E7%A5%A8%23) `63.9K 🔥` `NEW`
1. [印度杀人犯散步式越狱](https://s.weibo.com/weibo?q=%23%E5%8D%B0%E5%BA%A6%E6%9D%80%E4%BA%BA%E7%8A%AF%E6%95%A3%E6%AD%A5%E5%BC%8F%E8%B6%8A%E7%8B%B1%23) `63.0K 🔥` `NEW`
1. [国乒混双丢分](https://s.weibo.com/weibo?q=%23%E5%9B%BD%E4%B9%92%E6%B7%B7%E5%8F%8C%E4%B8%A2%E5%88%86%23) `59.3K 🔥` `NEW`
1. [男子彩票刮出100万先给老婆打电话](https://s.weibo.com/weibo?q=%23%E7%94%B7%E5%AD%90%E5%BD%A9%E7%A5%A8%E5%88%AE%E5%87%BA100%E4%B8%87%E5%85%88%E7%BB%99%E8%80%81%E5%A9%86%E6%89%93%E7%94%B5%E8%AF%9D%23) `59.3K 🔥` `NEW`
1. [妹妹找了份倒水工作月薪4000](https://s.weibo.com/weibo?q=%23%E5%A6%B9%E5%A6%B9%E6%89%BE%E4%BA%86%E4%BB%BD%E5%80%92%E6%B0%B4%E5%B7%A5%E4%BD%9C%E6%9C%88%E8%96%AA4000%23) `59.3K 🔥` `NEW`
1. [伞兵ob到suk说可能退役的时候](https://s.weibo.com/weibo?q=%23%E4%BC%9E%E5%85%B5ob%E5%88%B0suk%E8%AF%B4%E5%8F%AF%E8%83%BD%E9%80%80%E5%BD%B9%E7%9A%84%E6%97%B6%E5%80%99%23) `59.2K 🔥` `NEW`
1. [英媒曝21名驻英美军性侵儿童](https://s.weibo.com/weibo?q=%23%E8%8B%B1%E5%AA%92%E6%9B%9D21%E5%90%8D%E9%A9%BB%E8%8B%B1%E7%BE%8E%E5%86%9B%E6%80%A7%E4%BE%B5%E5%84%BF%E7%AB%A5%23) `59.2K 🔥` `NEW`
1. [suk](https://s.weibo.com/weibo?q=%23suk%23) `59.2K 🔥` `NEW`
1. [2027年四大卫视跨年阵容合集](https://s.weibo.com/weibo?q=%232027%E5%B9%B4%E5%9B%9B%E5%A4%A7%E5%8D%AB%E8%A7%86%E8%B7%A8%E5%B9%B4%E9%98%B5%E5%AE%B9%E5%90%88%E9%9B%86%23) `59.1K 🔥` `NEW`
1. [迪士尼 14万戒指](https://s.weibo.com/weibo?q=%23%E8%BF%AA%E5%A3%AB%E5%B0%BC%2014%E4%B8%87%E6%88%92%E6%8C%87%23) `59.1K 🔥` `NEW`
1. [郭晶晶娜然衣服价格](https://s.weibo.com/weibo?q=%23%E9%83%AD%E6%99%B6%E6%99%B6%E5%A8%9C%E7%84%B6%E8%A1%A3%E6%9C%8D%E4%BB%B7%E6%A0%BC%23) `59.1K 🔥` `NEW`
1. [厉娜否认被男领导性骚扰传闻](https://s.weibo.com/weibo?q=%23%E5%8E%89%E5%A8%9C%E5%90%A6%E8%AE%A4%E8%A2%AB%E7%94%B7%E9%A2%86%E5%AF%BC%E6%80%A7%E9%AA%9A%E6%89%B0%E4%BC%A0%E9%97%BB%23) `59.1K 🔥` `NEW`
1. [电动车主回应被2只萨摩耶拼车](https://s.weibo.com/weibo?q=%23%E7%94%B5%E5%8A%A8%E8%BD%A6%E4%B8%BB%E5%9B%9E%E5%BA%94%E8%A2%AB2%E5%8F%AA%E8%90%A8%E6%91%A9%E8%80%B6%E6%8B%BC%E8%BD%A6%23) `59.0K 🔥` `NEW`
1. [云旗告别十一月plog](https://s.weibo.com/weibo?q=%23%E4%BA%91%E6%97%97%E5%91%8A%E5%88%AB%E5%8D%81%E4%B8%80%E6%9C%88plog%23) `59.0K 🔥` `NEW`
1. [张馨予腰臀比太绝了](https://s.weibo.com/weibo?q=%23%E5%BC%A0%E9%A6%A8%E4%BA%88%E8%85%B0%E8%87%80%E6%AF%94%E5%A4%AA%E7%BB%9D%E4%BA%86%23) `59.0K 🔥` `NEW`
1. [梓渝JMA现场颁奖视频](https://s.weibo.com/weibo?q=%23%E6%A2%93%E6%B8%9DJMA%E7%8E%B0%E5%9C%BA%E9%A2%81%E5%A5%96%E8%A7%86%E9%A2%91%23) `59.0K 🔥` `NEW`
1. [产检无大异常孩子出生没生殖器](https://s.weibo.com/weibo?q=%23%E4%BA%A7%E6%A3%80%E6%97%A0%E5%A4%A7%E5%BC%82%E5%B8%B8%E5%AD%A9%E5%AD%90%E5%87%BA%E7%94%9F%E6%B2%A1%E7%94%9F%E6%AE%96%E5%99%A8%23) `58.9K 🔥` `NEW`
1. [柳智敏丰满之后的梦幻身材](https://s.weibo.com/weibo?q=%23%E6%9F%B3%E6%99%BA%E6%95%8F%E4%B8%B0%E6%BB%A1%E4%B9%8B%E5%90%8E%E7%9A%84%E6%A2%A6%E5%B9%BB%E8%BA%AB%E6%9D%90%23) `58.9K 🔥` `NEW`
1. [看似深情的人往往先离开](https://s.weibo.com/weibo?q=%23%E7%9C%8B%E4%BC%BC%E6%B7%B1%E6%83%85%E7%9A%84%E4%BA%BA%E5%BE%80%E5%BE%80%E5%85%88%E7%A6%BB%E5%BC%80%23) `58.9K 🔥` `NEW`
1. [彭冠英和杨超越的吻戏越看越上头](https://s.weibo.com/weibo?q=%23%E5%BD%AD%E5%86%A0%E8%8B%B1%E5%92%8C%E6%9D%A8%E8%B6%85%E8%B6%8A%E7%9A%84%E5%90%BB%E6%88%8F%E8%B6%8A%E7%9C%8B%E8%B6%8A%E4%B8%8A%E5%A4%B4%23) `58.9K 🔥` `NEW`
1. [曝Diable加入BLG](https://s.weibo.com/weibo?q=%23%E6%9B%9DDiable%E5%8A%A0%E5%85%A5BLG%23) `58.8K 🔥` `NEW`
1. [白小纯米饭按粒吃](https://s.weibo.com/weibo?q=%23%E7%99%BD%E5%B0%8F%E7%BA%AF%E7%B1%B3%E9%A5%AD%E6%8C%89%E7%B2%92%E5%90%83%23) `58.8K 🔥` `NEW`
1. [iPhone18标准版工艺缩水](https://s.weibo.com/weibo?q=%23iPhone18%E6%A0%87%E5%87%86%E7%89%88%E5%B7%A5%E8%89%BA%E7%BC%A9%E6%B0%B4%23) `58.8K 🔥` `NEW`
1. [经常吃不饱一查是胃癌](https://s.weibo.com/weibo?q=%23%E7%BB%8F%E5%B8%B8%E5%90%83%E4%B8%8D%E9%A5%B1%E4%B8%80%E6%9F%A5%E6%98%AF%E8%83%83%E7%99%8C%23) `58.8K 🔥` `NEW`
1. [小米集团入选2026中国企业500强](https://s.weibo.com/weibo?q=%23%E5%B0%8F%E7%B1%B3%E9%9B%86%E5%9B%A2%E5%85%A5%E9%80%892026%E4%B8%AD%E5%9B%BD%E4%BC%81%E4%B8%9A500%E5%BC%BA%23) `58.7K 🔥` `NEW`
1. [李靓蕾真的太瘦了](https://s.weibo.com/weibo?q=%23%E6%9D%8E%E9%9D%93%E8%95%BE%E7%9C%9F%E7%9A%84%E5%A4%AA%E7%98%A6%E4%BA%86%23) `58.7K 🔥` `NEW`
1. [曝JackeyLove暂别赛场](https://s.weibo.com/weibo?q=%23%E6%9B%9DJackeyLove%E6%9A%82%E5%88%AB%E8%B5%9B%E5%9C%BA%23) `58.7K 🔥` `NEW`

Updated at 2026-12-01 06:58:53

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
