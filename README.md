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

1. [纽约市长就华人厨师遇袭身亡表态](https://s.weibo.com/weibo?q=%23%E7%BA%BD%E7%BA%A6%E5%B8%82%E9%95%BF%E5%B0%B1%E5%8D%8E%E4%BA%BA%E5%8E%A8%E5%B8%88%E9%81%87%E8%A2%AD%E8%BA%AB%E4%BA%A1%E8%A1%A8%E6%80%81%23) `1.1M 🔥` `NEW`
1. [马航MH370搜寻公司签4.7亿对赌协议](https://s.weibo.com/weibo?q=%23%E9%A9%AC%E8%88%AAMH370%E6%90%9C%E5%AF%BB%E5%85%AC%E5%8F%B8%E7%AD%BE4.7%E4%BA%BF%E5%AF%B9%E8%B5%8C%E5%8D%8F%E8%AE%AE%23) `817.7K 🔥` `NEW`
1. [城市更新迈入全面推进新阶段](https://s.weibo.com/weibo?q=%23%E5%9F%8E%E5%B8%82%E6%9B%B4%E6%96%B0%E8%BF%88%E5%85%A5%E5%85%A8%E9%9D%A2%E6%8E%A8%E8%BF%9B%E6%96%B0%E9%98%B6%E6%AE%B5%23) `815.9K 🔥` `NEW`
1. [纽约华人社区已为梁杰才募集300万元](https://s.weibo.com/weibo?q=%23%E7%BA%BD%E7%BA%A6%E5%8D%8E%E4%BA%BA%E7%A4%BE%E5%8C%BA%E5%B7%B2%E4%B8%BA%E6%A2%81%E6%9D%B0%E6%89%8D%E5%8B%9F%E9%9B%86300%E4%B8%87%E5%85%83%23) `811.4K 🔥` `NEW`
1. [四川省考申论](https://s.weibo.com/weibo?q=%23%E5%9B%9B%E5%B7%9D%E7%9C%81%E8%80%83%E7%94%B3%E8%AE%BA%23) `809.6K 🔥` `NEW`
1. [美联储将公布利率决议](https://s.weibo.com/weibo?q=%23%E7%BE%8E%E8%81%94%E5%82%A8%E5%B0%86%E5%85%AC%E5%B8%83%E5%88%A9%E7%8E%87%E5%86%B3%E8%AE%AE%23) `807.5K 🔥` `NEW`
1. [第八届海影节开幕式](https://s.weibo.com/weibo?q=%23%E7%AC%AC%E5%85%AB%E5%B1%8A%E6%B5%B7%E5%BD%B1%E8%8A%82%E5%BC%80%E5%B9%95%E5%BC%8F%23) `807.3K 🔥` `NEW`
1. [曝BLG四等一](https://s.weibo.com/weibo?q=%23%E6%9B%9DBLG%E5%9B%9B%E7%AD%89%E4%B8%80%23) `803.1K 🔥` `NEW`
1. [北京下雪](https://s.weibo.com/weibo?q=%23%E5%8C%97%E4%BA%AC%E4%B8%8B%E9%9B%AA%23) `800.3K 🔥` `NEW`
1. [惠英红9分42秒金蝉脱壳](https://s.weibo.com/weibo?q=%23%E6%83%A0%E8%8B%B1%E7%BA%A29%E5%88%8642%E7%A7%92%E9%87%91%E8%9D%89%E8%84%B1%E5%A3%B3%23) `795.7K 🔥` `NEW`
1. [王楚然你怎么也脱衣服](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E6%A5%9A%E7%84%B6%E4%BD%A0%E6%80%8E%E4%B9%88%E4%B9%9F%E8%84%B1%E8%A1%A3%E6%9C%8D%23) `792.8K 🔥` `NEW`
1. [时代峰峻高会 违约退款处罚](https://s.weibo.com/weibo?q=%23%E6%97%B6%E4%BB%A3%E5%B3%B0%E5%B3%BB%E9%AB%98%E4%BC%9A%20%E8%BF%9D%E7%BA%A6%E9%80%80%E6%AC%BE%E5%A4%84%E7%BD%9A%23) `790.5K 🔥` `NEW`
1. [女孩退婚未退20万彩礼反诉男方强奸](https://s.weibo.com/weibo?q=%23%E5%A5%B3%E5%AD%A9%E9%80%80%E5%A9%9A%E6%9C%AA%E9%80%8020%E4%B8%87%E5%BD%A9%E7%A4%BC%E5%8F%8D%E8%AF%89%E7%94%B7%E6%96%B9%E5%BC%BA%E5%A5%B8%23) `785.1K 🔥` `NEW`
1. [赵丽颖方发布声明](https://s.weibo.com/weibo?q=%23%E8%B5%B5%E4%B8%BD%E9%A2%96%E6%96%B9%E5%8F%91%E5%B8%83%E5%A3%B0%E6%98%8E%23) `784.7K 🔥` `NEW`
1. [杨紫尖叫之夜换了三块浪琴表](https://s.weibo.com/weibo?q=%23%E6%9D%A8%E7%B4%AB%E5%B0%96%E5%8F%AB%E4%B9%8B%E5%A4%9C%E6%8D%A2%E4%BA%86%E4%B8%89%E5%9D%97%E6%B5%AA%E7%90%B4%E8%A1%A8%23) `528.5K 🔥` `NEW`
1. [王安宇王一博张凌赫微指前三](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E5%AE%89%E5%AE%87%E7%8E%8B%E4%B8%80%E5%8D%9A%E5%BC%A0%E5%87%8C%E8%B5%AB%E5%BE%AE%E6%8C%87%E5%89%8D%E4%B8%89%23) `395.0K 🔥` `NEW`
1. [徐冬冬称明年退出演员行业](https://s.weibo.com/weibo?q=%23%E5%BE%90%E5%86%AC%E5%86%AC%E7%A7%B0%E6%98%8E%E5%B9%B4%E9%80%80%E5%87%BA%E6%BC%94%E5%91%98%E8%A1%8C%E4%B8%9A%23) `325.9K 🔥` `NEW`
1. [短道速滑](https://s.weibo.com/weibo?q=%23%E7%9F%AD%E9%81%93%E9%80%9F%E6%BB%91%23) `257.6K 🔥` `NEW`
1. [欧阳靖声援遇袭华人厨师](https://s.weibo.com/weibo?q=%23%E6%AC%A7%E9%98%B3%E9%9D%96%E5%A3%B0%E6%8F%B4%E9%81%87%E8%A2%AD%E5%8D%8E%E4%BA%BA%E5%8E%A8%E5%B8%88%23) `257.5K 🔥` `NEW`
1. [陈妍希儿子颜值](https://s.weibo.com/weibo?q=%23%E9%99%88%E5%A6%8D%E5%B8%8C%E5%84%BF%E5%AD%90%E9%A2%9C%E5%80%BC%23) `255.6K 🔥` `NEW`
1. [你敢信这是AI生成的吗](https://s.weibo.com/weibo?q=%23%E4%BD%A0%E6%95%A2%E4%BF%A1%E8%BF%99%E6%98%AFAI%E7%94%9F%E6%88%90%E7%9A%84%E5%90%97%23) `254.6K 🔥` `NEW`
1. [王楚然叫金晨姐](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E6%A5%9A%E7%84%B6%E5%8F%AB%E9%87%91%E6%99%A8%E5%A7%90%23) `253.1K 🔥` `NEW`
1. [田曦薇又断层了](https://s.weibo.com/weibo?q=%23%E7%94%B0%E6%9B%A6%E8%96%87%E5%8F%88%E6%96%AD%E5%B1%82%E4%BA%86%23) `251.4K 🔥` `NEW`
1. [青稚回复粉丝](https://s.weibo.com/weibo?q=%23%E9%9D%92%E7%A8%9A%E5%9B%9E%E5%A4%8D%E7%B2%89%E4%B8%9D%23) `251.0K 🔥` `NEW`
1. [北京西北部暴雪](https://s.weibo.com/weibo?q=%23%E5%8C%97%E4%BA%AC%E8%A5%BF%E5%8C%97%E9%83%A8%E6%9A%B4%E9%9B%AA%23) `249.5K 🔥` `NEW`
1. [范丞丞恨不得把黄景瑜白敬亭衣服扒掉](https://s.weibo.com/weibo?q=%23%E8%8C%83%E4%B8%9E%E4%B8%9E%E6%81%A8%E4%B8%8D%E5%BE%97%E6%8A%8A%E9%BB%84%E6%99%AF%E7%91%9C%E7%99%BD%E6%95%AC%E4%BA%AD%E8%A1%A3%E6%9C%8D%E6%89%92%E6%8E%89%23) `248.5K 🔥` `NEW`
1. [许飞才是最大的受害者](https://s.weibo.com/weibo?q=%23%E8%AE%B8%E9%A3%9E%E6%89%8D%E6%98%AF%E6%9C%80%E5%A4%A7%E7%9A%84%E5%8F%97%E5%AE%B3%E8%80%85%23) `247.2K 🔥` `NEW`
1. [王橹杰点赞朱志鑫](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E6%A9%B9%E6%9D%B0%E7%82%B9%E8%B5%9E%E6%9C%B1%E5%BF%97%E9%91%AB%23) `246.1K 🔥` `NEW`
1. [Lisa怀孕 谣言](https://s.weibo.com/weibo?q=%23Lisa%E6%80%80%E5%AD%95%20%E8%B0%A3%E8%A8%80%23) `244.5K 🔥` `NEW`
1. [孙颖莎说混团是为国而战的比赛](https://s.weibo.com/weibo?q=%23%E5%AD%99%E9%A2%96%E8%8E%8E%E8%AF%B4%E6%B7%B7%E5%9B%A2%E6%98%AF%E4%B8%BA%E5%9B%BD%E8%80%8C%E6%88%98%E7%9A%84%E6%AF%94%E8%B5%9B%23) `243.1K 🔥` `NEW`
1. [人人人雪中故宫人人人](https://s.weibo.com/weibo?q=%23%E4%BA%BA%E4%BA%BA%E4%BA%BA%E9%9B%AA%E4%B8%AD%E6%95%85%E5%AE%AB%E4%BA%BA%E4%BA%BA%E4%BA%BA%23) `242.2K 🔥` `NEW`
1. [年轻人开店取名没轻没重的](https://s.weibo.com/weibo?q=%23%E5%B9%B4%E8%BD%BB%E4%BA%BA%E5%BC%80%E5%BA%97%E5%8F%96%E5%90%8D%E6%B2%A1%E8%BD%BB%E6%B2%A1%E9%87%8D%E7%9A%84%23) `240.2K 🔥` `NEW`
1. [一个人去KTV怒唱3小时](https://s.weibo.com/weibo?q=%23%E4%B8%80%E4%B8%AA%E4%BA%BA%E5%8E%BBKTV%E6%80%92%E5%94%B13%E5%B0%8F%E6%97%B6%23) `239.9K 🔥` `NEW`
1. [青稚Suk完全是知己来的](https://s.weibo.com/weibo?q=%23%E9%9D%92%E7%A8%9ASuk%E5%AE%8C%E5%85%A8%E6%98%AF%E7%9F%A5%E5%B7%B1%E6%9D%A5%E7%9A%84%23) `200.2K 🔥` `NEW`
1. [陈妍希晒陈星星首秀](https://s.weibo.com/weibo?q=%23%E9%99%88%E5%A6%8D%E5%B8%8C%E6%99%92%E9%99%88%E6%98%9F%E6%98%9F%E9%A6%96%E7%A7%80%23) `198.3K 🔥` `NEW`
1. [BLG运营](https://s.weibo.com/weibo?q=%23BLG%E8%BF%90%E8%90%A5%23) `198.0K 🔥` `NEW`
1. [法拉第未来被纳斯达克通知退市](https://s.weibo.com/weibo?q=%23%E6%B3%95%E6%8B%89%E7%AC%AC%E6%9C%AA%E6%9D%A5%E8%A2%AB%E7%BA%B3%E6%96%AF%E8%BE%BE%E5%85%8B%E9%80%9A%E7%9F%A5%E9%80%80%E5%B8%82%23) `196.9K 🔥` `NEW`
1. [董璇晒小酒窝堆雪人](https://s.weibo.com/weibo?q=%23%E8%91%A3%E7%92%87%E6%99%92%E5%B0%8F%E9%85%92%E7%AA%9D%E5%A0%86%E9%9B%AA%E4%BA%BA%23) `196.5K 🔥` `NEW`
1. [巴旦木公主回应奉子成婚](https://s.weibo.com/weibo?q=%23%E5%B7%B4%E6%97%A6%E6%9C%A8%E5%85%AC%E4%B8%BB%E5%9B%9E%E5%BA%94%E5%A5%89%E5%AD%90%E6%88%90%E5%A9%9A%23) `195.4K 🔥` `NEW`
1. [公安部原副部长孟庆丰被查](https://s.weibo.com/weibo?q=%23%E5%85%AC%E5%AE%89%E9%83%A8%E5%8E%9F%E5%89%AF%E9%83%A8%E9%95%BF%E5%AD%9F%E5%BA%86%E4%B8%B0%E8%A2%AB%E6%9F%A5%23) `193.8K 🔥` `NEW`
1. [天霸回应夺冠](https://s.weibo.com/weibo?q=%23%E5%A4%A9%E9%9C%B8%E5%9B%9E%E5%BA%94%E5%A4%BA%E5%86%A0%23) `193.3K 🔥` `NEW`
1. [自助餐超时顾客请看VCR](https://s.weibo.com/weibo?q=%23%E8%87%AA%E5%8A%A9%E9%A4%90%E8%B6%85%E6%97%B6%E9%A1%BE%E5%AE%A2%E8%AF%B7%E7%9C%8BVCR%23) `191.6K 🔥` `NEW`
1. [浙江省考](https://s.weibo.com/weibo?q=%23%E6%B5%99%E6%B1%9F%E7%9C%81%E8%80%83%23) `191.1K 🔥` `NEW`
1. [都说了Excel不要直接拉](https://s.weibo.com/weibo?q=%23%E9%83%BD%E8%AF%B4%E4%BA%86Excel%E4%B8%8D%E8%A6%81%E7%9B%B4%E6%8E%A5%E6%8B%89%23) `190.0K 🔥` `NEW`
1. [山东申论 难](https://s.weibo.com/weibo?q=%23%E5%B1%B1%E4%B8%9C%E7%94%B3%E8%AE%BA%20%E9%9A%BE%23) `188.5K 🔥` `NEW`
1. [TF家族舞蹈练习记录](https://s.weibo.com/weibo?q=%23TF%E5%AE%B6%E6%97%8F%E8%88%9E%E8%B9%88%E7%BB%83%E4%B9%A0%E8%AE%B0%E5%BD%95%23) `187.7K 🔥` `NEW`
1. [江苏申论](https://s.weibo.com/weibo?q=%23%E6%B1%9F%E8%8B%8F%E7%94%B3%E8%AE%BA%23) `186.2K 🔥` `NEW`
1. [留学生寄来和去世狗狗超像的礼物](https://s.weibo.com/weibo?q=%23%E7%95%99%E5%AD%A6%E7%94%9F%E5%AF%84%E6%9D%A5%E5%92%8C%E5%8E%BB%E4%B8%96%E7%8B%97%E7%8B%97%E8%B6%85%E5%83%8F%E7%9A%84%E7%A4%BC%E7%89%A9%23) `184.7K 🔥` `NEW`
1. [浪琴恨不得每一块表都让视后戴上](https://s.weibo.com/weibo?q=%23%E6%B5%AA%E7%90%B4%E6%81%A8%E4%B8%8D%E5%BE%97%E6%AF%8F%E4%B8%80%E5%9D%97%E8%A1%A8%E9%83%BD%E8%AE%A9%E8%A7%86%E5%90%8E%E6%88%B4%E4%B8%8A%23) `183.9K 🔥` `NEW`
1. [尖叫之夜数据](https://s.weibo.com/weibo?q=%23%E5%B0%96%E5%8F%AB%E4%B9%8B%E5%A4%9C%E6%95%B0%E6%8D%AE%23) `183.0K 🔥` `NEW`
1. [iPhoneDuo单周销量第一](https://s.weibo.com/weibo?q=%23iPhoneDuo%E5%8D%95%E5%91%A8%E9%94%80%E9%87%8F%E7%AC%AC%E4%B8%80%23) `181.6K 🔥` `NEW`

Updated at 2026-12-06 18:56:22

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
