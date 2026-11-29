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

1. [人不能到了40岁还活在高考那年](https://s.weibo.com/weibo?q=%23%E4%BA%BA%E4%B8%8D%E8%83%BD%E5%88%B0%E4%BA%8640%E5%B2%81%E8%BF%98%E6%B4%BB%E5%9C%A8%E9%AB%98%E8%80%83%E9%82%A3%E5%B9%B4%23) `1.2M 🔥` `NEW`
1. [申论大作文](https://s.weibo.com/weibo?q=%23%E7%94%B3%E8%AE%BA%E5%A4%A7%E4%BD%9C%E6%96%87%23) `1.1M 🔥` `NEW`
1. [我国成功发射一箭四星](https://s.weibo.com/weibo?q=%23%E6%88%91%E5%9B%BD%E6%88%90%E5%8A%9F%E5%8F%91%E5%B0%84%E4%B8%80%E7%AE%AD%E5%9B%9B%E6%98%9F%23) `684.1K 🔥` `NEW`
1. [Lisa最新演出服装争议](https://s.weibo.com/weibo?q=%23Lisa%E6%9C%80%E6%96%B0%E6%BC%94%E5%87%BA%E6%9C%8D%E8%A3%85%E4%BA%89%E8%AE%AE%23) `682.1K 🔥` `NEW`
1. [申论题目](https://s.weibo.com/weibo?q=%23%E7%94%B3%E8%AE%BA%E9%A2%98%E7%9B%AE%23) `655.0K 🔥` `NEW`
1. [申论](https://s.weibo.com/weibo?q=%23%E7%94%B3%E8%AE%BA%23) `655.0K 🔥` `NEW`
1. [和TA一起关注体重焕活人生](https://s.weibo.com/weibo?q=%23%E5%92%8CTA%E4%B8%80%E8%B5%B7%E5%85%B3%E6%B3%A8%E4%BD%93%E9%87%8D%E7%84%95%E6%B4%BB%E4%BA%BA%E7%94%9F%23) `637.8K 🔥` `NEW`
1. [白小纯商务](https://s.weibo.com/weibo?q=%23%E7%99%BD%E5%B0%8F%E7%BA%AF%E5%95%86%E5%8A%A1%23) `632.6K 🔥` `NEW`
1. [JackeyLove被曝去BLG](https://s.weibo.com/weibo?q=%23JackeyLove%E8%A2%AB%E6%9B%9D%E5%8E%BBBLG%23) `447.4K 🔥` `NEW`
1. [央视曝丹水河变黑水河](https://s.weibo.com/weibo?q=%23%E5%A4%AE%E8%A7%86%E6%9B%9D%E4%B8%B9%E6%B0%B4%E6%B2%B3%E5%8F%98%E9%BB%91%E6%B0%B4%E6%B2%B3%23) `441.8K 🔥` `NEW`
1. [先出发再说首场慢直播](https://s.weibo.com/weibo?q=%23%E5%85%88%E5%87%BA%E5%8F%91%E5%86%8D%E8%AF%B4%E9%A6%96%E5%9C%BA%E6%85%A2%E7%9B%B4%E6%92%AD%23) `435.4K 🔥` `NEW`
1. [女生捡十四万戒指归还后酬谢纠纷](https://s.weibo.com/weibo?q=%23%E5%A5%B3%E7%94%9F%E6%8D%A1%E5%8D%81%E5%9B%9B%E4%B8%87%E6%88%92%E6%8C%87%E5%BD%92%E8%BF%98%E5%90%8E%E9%85%AC%E8%B0%A2%E7%BA%A0%E7%BA%B7%23) `429.2K 🔥` `NEW`
1. [香港餐饮现状让人唏嘘](https://s.weibo.com/weibo?q=%23%E9%A6%99%E6%B8%AF%E9%A4%90%E9%A5%AE%E7%8E%B0%E7%8A%B6%E8%AE%A9%E4%BA%BA%E5%94%8F%E5%98%98%23) `424.3K 🔥` `NEW`
1. [芒果你搞砸了赖伟明的暗恋](https://s.weibo.com/weibo?q=%23%E8%8A%92%E6%9E%9C%E4%BD%A0%E6%90%9E%E7%A0%B8%E4%BA%86%E8%B5%96%E4%BC%9F%E6%98%8E%E7%9A%84%E6%9A%97%E6%81%8B%23) `415.8K 🔥` `NEW`
1. [王楚钦说自己思想上出现了问题](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E6%A5%9A%E9%92%A6%E8%AF%B4%E8%87%AA%E5%B7%B1%E6%80%9D%E6%83%B3%E4%B8%8A%E5%87%BA%E7%8E%B0%E4%BA%86%E9%97%AE%E9%A2%98%23) `410.7K 🔥` `NEW`
1. [先出发再说综艺](https://s.weibo.com/weibo?q=%23%E5%85%88%E5%87%BA%E5%8F%91%E5%86%8D%E8%AF%B4%E7%BB%BC%E8%89%BA%23) `390.5K 🔥` `NEW`
1. [iPhoneDuo直播内屏故障](https://s.weibo.com/weibo?q=%23iPhoneDuo%E7%9B%B4%E6%92%AD%E5%86%85%E5%B1%8F%E6%95%85%E9%9A%9C%23) `384.8K 🔥` `NEW`
1. [许飞厉娜关系现状](https://s.weibo.com/weibo?q=%23%E8%AE%B8%E9%A3%9E%E5%8E%89%E5%A8%9C%E5%85%B3%E7%B3%BB%E7%8E%B0%E7%8A%B6%23) `327.0K 🔥` `NEW`
1. [法国某机场野蛮卸行李画面曝光](https://s.weibo.com/weibo?q=%23%E6%B3%95%E5%9B%BD%E6%9F%90%E6%9C%BA%E5%9C%BA%E9%87%8E%E8%9B%AE%E5%8D%B8%E8%A1%8C%E6%9D%8E%E7%94%BB%E9%9D%A2%E6%9B%9D%E5%85%89%23) `326.1K 🔥` `NEW`
1. [张朝阳庆幸搜狐没做大模型](https://s.weibo.com/weibo?q=%23%E5%BC%A0%E6%9C%9D%E9%98%B3%E5%BA%86%E5%B9%B8%E6%90%9C%E7%8B%90%E6%B2%A1%E5%81%9A%E5%A4%A7%E6%A8%A1%E5%9E%8B%23) `319.7K 🔥` `NEW`
1. [直20F首次公开亮相](https://s.weibo.com/weibo?q=%23%E7%9B%B420F%E9%A6%96%E6%AC%A1%E5%85%AC%E5%BC%80%E4%BA%AE%E7%9B%B8%23) `314.2K 🔥` `NEW`
1. [出发团挑战黄景瑜百万神图](https://s.weibo.com/weibo?q=%23%E5%87%BA%E5%8F%91%E5%9B%A2%E6%8C%91%E6%88%98%E9%BB%84%E6%99%AF%E7%91%9C%E7%99%BE%E4%B8%87%E7%A5%9E%E5%9B%BE%23) `312.7K 🔥` `NEW`
1. [娜然走红后才和霍启山重新联系](https://s.weibo.com/weibo?q=%23%E5%A8%9C%E7%84%B6%E8%B5%B0%E7%BA%A2%E5%90%8E%E6%89%8D%E5%92%8C%E9%9C%8D%E5%90%AF%E5%B1%B1%E9%87%8D%E6%96%B0%E8%81%94%E7%B3%BB%23) `307.0K 🔥` `NEW`
1. [公务员考试](https://s.weibo.com/weibo?q=%23%E5%85%AC%E5%8A%A1%E5%91%98%E8%80%83%E8%AF%95%23) `305.8K 🔥` `NEW`
1. [国考年龄放宽到43岁](https://s.weibo.com/weibo?q=%23%E5%9B%BD%E8%80%83%E5%B9%B4%E9%BE%84%E6%94%BE%E5%AE%BD%E5%88%B043%E5%B2%81%23) `305.3K 🔥` `NEW`
1. [张晚意邀请马思纯上后会友期](https://s.weibo.com/weibo?q=%23%E5%BC%A0%E6%99%9A%E6%84%8F%E9%82%80%E8%AF%B7%E9%A9%AC%E6%80%9D%E7%BA%AF%E4%B8%8A%E5%90%8E%E4%BC%9A%E5%8F%8B%E6%9C%9F%23) `303.4K 🔥` `NEW`
1. [国考多岗位无人报名](https://s.weibo.com/weibo?q=%23%E5%9B%BD%E8%80%83%E5%A4%9A%E5%B2%97%E4%BD%8D%E6%97%A0%E4%BA%BA%E6%8A%A5%E5%90%8D%23) `303.1K 🔥` `NEW`
1. [翁虹自曝前夫婚礼净赚120万美元](https://s.weibo.com/weibo?q=%23%E7%BF%81%E8%99%B9%E8%87%AA%E6%9B%9D%E5%89%8D%E5%A4%AB%E5%A9%9A%E7%A4%BC%E5%87%80%E8%B5%9A120%E4%B8%87%E7%BE%8E%E5%85%83%23) `287.9K 🔥` `NEW`
1. [中国泳协回应运动员婚讯传闻](https://s.weibo.com/weibo?q=%23%E4%B8%AD%E5%9B%BD%E6%B3%B3%E5%8D%8F%E5%9B%9E%E5%BA%94%E8%BF%90%E5%8A%A8%E5%91%98%E5%A9%9A%E8%AE%AF%E4%BC%A0%E9%97%BB%23) `272.2K 🔥` `NEW`
1. [黄金价格最新预测](https://s.weibo.com/weibo?q=%23%E9%BB%84%E9%87%91%E4%BB%B7%E6%A0%BC%E6%9C%80%E6%96%B0%E9%A2%84%E6%B5%8B%23) `260.9K 🔥` `NEW`
1. [第一批00后电商受益者出现了](https://s.weibo.com/weibo?q=%23%E7%AC%AC%E4%B8%80%E6%89%B900%E5%90%8E%E7%94%B5%E5%95%86%E5%8F%97%E7%9B%8A%E8%80%85%E5%87%BA%E7%8E%B0%E4%BA%86%23) `260.6K 🔥` `NEW`
1. [黄景瑜797万点赞神图](https://s.weibo.com/weibo?q=%23%E9%BB%84%E6%99%AF%E7%91%9C797%E4%B8%87%E7%82%B9%E8%B5%9E%E7%A5%9E%E5%9B%BE%23) `260.3K 🔥` `NEW`
1. [青稚 语音转文字无法选中之人](https://s.weibo.com/weibo?q=%23%E9%9D%92%E7%A8%9A%20%E8%AF%AD%E9%9F%B3%E8%BD%AC%E6%96%87%E5%AD%97%E6%97%A0%E6%B3%95%E9%80%89%E4%B8%AD%E4%B9%8B%E4%BA%BA%23) `259.9K 🔥` `NEW`
1. [伞兵杯](https://s.weibo.com/weibo?q=%23%E4%BC%9E%E5%85%B5%E6%9D%AF%23) `256.6K 🔥` `NEW`
1. [胃癌癌前病变科普提醒](https://s.weibo.com/weibo?q=%23%E8%83%83%E7%99%8C%E7%99%8C%E5%89%8D%E7%97%85%E5%8F%98%E7%A7%91%E6%99%AE%E6%8F%90%E9%86%92%23) `245.9K 🔥` `NEW`
1. [iG老板疑似回应ELK加入iG](https://s.weibo.com/weibo?q=%23iG%E8%80%81%E6%9D%BF%E7%96%91%E4%BC%BC%E5%9B%9E%E5%BA%94ELK%E5%8A%A0%E5%85%A5iG%23) `233.2K 🔥` `NEW`
1. [席瑞为白小纯发声](https://s.weibo.com/weibo?q=%23%E5%B8%AD%E7%91%9E%E4%B8%BA%E7%99%BD%E5%B0%8F%E7%BA%AF%E5%8F%91%E5%A3%B0%23) `225.6K 🔥` `NEW`
1. [厉娜商业转化登顶](https://s.weibo.com/weibo?q=%23%E5%8E%89%E5%A8%9C%E5%95%86%E4%B8%9A%E8%BD%AC%E5%8C%96%E7%99%BB%E9%A1%B6%23) `225.1K 🔥` `NEW`
1. [乘风2027 文吉儿](https://s.weibo.com/weibo?q=%23%E4%B9%98%E9%A3%8E2027%20%E6%96%87%E5%90%89%E5%84%BF%23) `209.6K 🔥` `NEW`
1. [厄尔尼诺](https://s.weibo.com/weibo?q=%23%E5%8E%84%E5%B0%94%E5%B0%BC%E8%AF%BA%23) `208.2K 🔥` `NEW`
1. [女主播直播iPhoneDuo内屏漏液迅速扩大](https://s.weibo.com/weibo?q=%23%E5%A5%B3%E4%B8%BB%E6%92%AD%E7%9B%B4%E6%92%ADiPhoneDuo%E5%86%85%E5%B1%8F%E6%BC%8F%E6%B6%B2%E8%BF%85%E9%80%9F%E6%89%A9%E5%A4%A7%23) `204.8K 🔥` `NEW`
1. [朱瞻基进京那叫一个地道](https://s.weibo.com/weibo?q=%23%E6%9C%B1%E7%9E%BB%E5%9F%BA%E8%BF%9B%E4%BA%AC%E9%82%A3%E5%8F%AB%E4%B8%80%E4%B8%AA%E5%9C%B0%E9%81%93%23) `204.2K 🔥` `NEW`
1. [国考行测考完考生集体吐槽](https://s.weibo.com/weibo?q=%23%E5%9B%BD%E8%80%83%E8%A1%8C%E6%B5%8B%E8%80%83%E5%AE%8C%E8%80%83%E7%94%9F%E9%9B%86%E4%BD%93%E5%90%90%E6%A7%BD%23) `204.2K 🔥` `NEW`
1. [青岛游客误入河南婚宴随礼300](https://s.weibo.com/weibo?q=%23%E9%9D%92%E5%B2%9B%E6%B8%B8%E5%AE%A2%E8%AF%AF%E5%85%A5%E6%B2%B3%E5%8D%97%E5%A9%9A%E5%AE%B4%E9%9A%8F%E7%A4%BC300%23) `196.2K 🔥` `NEW`
1. [律师谈女生捡14万戒指酬谢争议](https://s.weibo.com/weibo?q=%23%E5%BE%8B%E5%B8%88%E8%B0%88%E5%A5%B3%E7%94%9F%E6%8D%A114%E4%B8%87%E6%88%92%E6%8C%87%E9%85%AC%E8%B0%A2%E4%BA%89%E8%AE%AE%23) `179.6K 🔥` `NEW`
1. [暮光之城最搞笑的是全员异性恋](https://s.weibo.com/weibo?q=%23%E6%9A%AE%E5%85%89%E4%B9%8B%E5%9F%8E%E6%9C%80%E6%90%9E%E7%AC%91%E7%9A%84%E6%98%AF%E5%85%A8%E5%91%98%E5%BC%82%E6%80%A7%E6%81%8B%23) `168.1K 🔥` `NEW`
1. [王子璇文吉儿没和好](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E5%AD%90%E7%92%87%E6%96%87%E5%90%89%E5%84%BF%E6%B2%A1%E5%92%8C%E5%A5%BD%23) `167.6K 🔥` `NEW`
1. [宋亚轩王牌对王牌](https://s.weibo.com/weibo?q=%23%E5%AE%8B%E4%BA%9A%E8%BD%A9%E7%8E%8B%E7%89%8C%E5%AF%B9%E7%8E%8B%E7%89%8C%23) `157.3K 🔥` `NEW`
1. [SK海力士奖金](https://s.weibo.com/weibo?q=%23SK%E6%B5%B7%E5%8A%9B%E5%A3%AB%E5%A5%96%E9%87%91%23) `157.2K 🔥` `NEW`
1. [Anthropic否认训练Claude](https://s.weibo.com/weibo?q=%23Anthropic%E5%90%A6%E8%AE%A4%E8%AE%AD%E7%BB%83Claude%23) `157.2K 🔥` `NEW`
1. [国考](https://s.weibo.com/weibo?q=%23%E5%9B%BD%E8%80%83%23) `309.8K 🔥` `-28%`

Updated at 2026-11-29 18:49:31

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
