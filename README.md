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

1. [小林制药毒保健品已致数百人死亡](https://s.weibo.com/weibo?q=%23%E5%B0%8F%E6%9E%97%E5%88%B6%E8%8D%AF%E6%AF%92%E4%BF%9D%E5%81%A5%E5%93%81%E5%B7%B2%E8%87%B4%E6%95%B0%E7%99%BE%E4%BA%BA%E6%AD%BB%E4%BA%A1%23) `935.0K 🔥` `NEW`
1. [网友找芒果tv退会员费](https://s.weibo.com/weibo?q=%23%E7%BD%91%E5%8F%8B%E6%89%BE%E8%8A%92%E6%9E%9Ctv%E9%80%80%E4%BC%9A%E5%91%98%E8%B4%B9%23) `674.5K 🔥` `NEW`
1. [智慧物流助力快递业驶上发展快车道](https://s.weibo.com/weibo?q=%23%E6%99%BA%E6%85%A7%E7%89%A9%E6%B5%81%E5%8A%A9%E5%8A%9B%E5%BF%AB%E9%80%92%E4%B8%9A%E9%A9%B6%E4%B8%8A%E5%8F%91%E5%B1%95%E5%BF%AB%E8%BD%A6%E9%81%93%23) `535.8K 🔥` `NEW`
1. [抖音商城年终狂欢季好券超省心](https://s.weibo.com/weibo?q=%23%E6%8A%96%E9%9F%B3%E5%95%86%E5%9F%8E%E5%B9%B4%E7%BB%88%E7%8B%82%E6%AC%A2%E5%AD%A3%E5%A5%BD%E5%88%B8%E8%B6%85%E7%9C%81%E5%BF%83%23) `479.6K 🔥` `NEW`
1. [青稚安慰suk](https://s.weibo.com/weibo?q=%23%E9%9D%92%E7%A8%9A%E5%AE%89%E6%85%B0suk%23) `388.0K 🔥` `NEW`
1. [发明这样吃苹果的简直天才](https://s.weibo.com/weibo?q=%23%E5%8F%91%E6%98%8E%E8%BF%99%E6%A0%B7%E5%90%83%E8%8B%B9%E6%9E%9C%E7%9A%84%E7%AE%80%E7%9B%B4%E5%A4%A9%E6%89%8D%23) `383.8K 🔥` `NEW`
1. [杨洋陈都灵以后咋剧宣](https://s.weibo.com/weibo?q=%23%E6%9D%A8%E6%B4%8B%E9%99%88%E9%83%BD%E7%81%B5%E4%BB%A5%E5%90%8E%E5%92%8B%E5%89%A7%E5%AE%A3%23) `382.9K 🔥` `NEW`
1. [网传氨糖可根治关节炎系谣言](https://s.weibo.com/weibo?q=%23%E7%BD%91%E4%BC%A0%E6%B0%A8%E7%B3%96%E5%8F%AF%E6%A0%B9%E6%B2%BB%E5%85%B3%E8%8A%82%E7%82%8E%E7%B3%BB%E8%B0%A3%E8%A8%80%23) `380.8K 🔥` `NEW`
1. [小林制药收到430件死亡相关通报](https://s.weibo.com/weibo?q=%23%E5%B0%8F%E6%9E%97%E5%88%B6%E8%8D%AF%E6%94%B6%E5%88%B0430%E4%BB%B6%E6%AD%BB%E4%BA%A1%E7%9B%B8%E5%85%B3%E9%80%9A%E6%8A%A5%23) `377.7K 🔥` `NEW`
1. [加油加满和加200元有什么区别](https://s.weibo.com/weibo?q=%23%E5%8A%A0%E6%B2%B9%E5%8A%A0%E6%BB%A1%E5%92%8C%E5%8A%A0200%E5%85%83%E6%9C%89%E4%BB%80%E4%B9%88%E5%8C%BA%E5%88%AB%23) `371.0K 🔥` `NEW`
1. [5部破万剧豆瓣分差1.8](https://s.weibo.com/weibo?q=%235%E9%83%A8%E7%A0%B4%E4%B8%87%E5%89%A7%E8%B1%86%E7%93%A3%E5%88%86%E5%B7%AE1.8%23) `365.5K 🔥` `NEW`
1. [非农](https://s.weibo.com/weibo?q=%23%E9%9D%9E%E5%86%9C%23) `357.8K 🔥` `NEW`
1. [张佳宁高龄产妇](https://s.weibo.com/weibo?q=%23%E5%BC%A0%E4%BD%B3%E5%AE%81%E9%AB%98%E9%BE%84%E4%BA%A7%E5%A6%87%23) `354.6K 🔥` `NEW`
1. [曝后会友期制片人被领导骂了](https://s.weibo.com/weibo?q=%23%E6%9B%9D%E5%90%8E%E4%BC%9A%E5%8F%8B%E6%9C%9F%E5%88%B6%E7%89%87%E4%BA%BA%E8%A2%AB%E9%A2%86%E5%AF%BC%E9%AA%82%E4%BA%86%23) `351.0K 🔥` `NEW`
1. [Dior都柏林秀场](https://s.weibo.com/weibo?q=%23Dior%E9%83%BD%E6%9F%8F%E6%9E%97%E7%A7%80%E5%9C%BA%23) `343.3K 🔥` `NEW`
1. [妻子转卖亡夫4盒止痛药获刑6个月](https://s.weibo.com/weibo?q=%23%E5%A6%BB%E5%AD%90%E8%BD%AC%E5%8D%96%E4%BA%A1%E5%A4%AB4%E7%9B%92%E6%AD%A2%E7%97%9B%E8%8D%AF%E8%8E%B7%E5%88%916%E4%B8%AA%E6%9C%88%23) `342.3K 🔥` `NEW`
1. [李马克谈退出NCT原因](https://s.weibo.com/weibo?q=%23%E6%9D%8E%E9%A9%AC%E5%85%8B%E8%B0%88%E9%80%80%E5%87%BANCT%E5%8E%9F%E5%9B%A0%23) `337.8K 🔥` `NEW`
1. [陈赫创办的贤合庄已成老赖](https://s.weibo.com/weibo?q=%23%E9%99%88%E8%B5%AB%E5%88%9B%E5%8A%9E%E7%9A%84%E8%B4%A4%E5%90%88%E5%BA%84%E5%B7%B2%E6%88%90%E8%80%81%E8%B5%96%23) `221.2K 🔥` `NEW`
1. [suk说白小纯青稚让PEL吃上大蛋糕了](https://s.weibo.com/weibo?q=%23suk%E8%AF%B4%E7%99%BD%E5%B0%8F%E7%BA%AF%E9%9D%92%E7%A8%9A%E8%AE%A9PEL%E5%90%83%E4%B8%8A%E5%A4%A7%E8%9B%8B%E7%B3%95%E4%BA%86%23) `215.6K 🔥` `NEW`
1. [张艺凡腿长到用膝盖当枕头](https://s.weibo.com/weibo?q=%23%E5%BC%A0%E8%89%BA%E5%87%A1%E8%85%BF%E9%95%BF%E5%88%B0%E7%94%A8%E8%86%9D%E7%9B%96%E5%BD%93%E6%9E%95%E5%A4%B4%23) `214.8K 🔥` `NEW`
1. [白鹿鞋穿反了](https://s.weibo.com/weibo?q=%23%E7%99%BD%E9%B9%BF%E9%9E%8B%E7%A9%BF%E5%8F%8D%E4%BA%86%23) `187.6K 🔥` `NEW`
1. [特斯拉FSD首批仅HW4车型](https://s.weibo.com/weibo?q=%23%E7%89%B9%E6%96%AF%E6%8B%89FSD%E9%A6%96%E6%89%B9%E4%BB%85HW4%E8%BD%A6%E5%9E%8B%23) `187.6K 🔥` `NEW`
1. [义务教育免试就近入学全面落地](https://s.weibo.com/weibo?q=%23%E4%B9%89%E5%8A%A1%E6%95%99%E8%82%B2%E5%85%8D%E8%AF%95%E5%B0%B1%E8%BF%91%E5%85%A5%E5%AD%A6%E5%85%A8%E9%9D%A2%E8%90%BD%E5%9C%B0%23) `187.5K 🔥` `NEW`
1. [suk直播](https://s.weibo.com/weibo?q=%23suk%E7%9B%B4%E6%92%AD%23) `187.4K 🔥` `NEW`
1. [张萌文吉儿 不止吵了一次架](https://s.weibo.com/weibo?q=%23%E5%BC%A0%E8%90%8C%E6%96%87%E5%90%89%E5%84%BF%20%E4%B8%8D%E6%AD%A2%E5%90%B5%E4%BA%86%E4%B8%80%E6%AC%A1%E6%9E%B6%23) `187.4K 🔥` `NEW`
1. [第一批感统失调的孩子上不去中铺](https://s.weibo.com/weibo?q=%23%E7%AC%AC%E4%B8%80%E6%89%B9%E6%84%9F%E7%BB%9F%E5%A4%B1%E8%B0%83%E7%9A%84%E5%AD%A9%E5%AD%90%E4%B8%8A%E4%B8%8D%E5%8E%BB%E4%B8%AD%E9%93%BA%23) `187.3K 🔥` `NEW`
1. [高铁上买2元水要靠脸皮厚](https://s.weibo.com/weibo?q=%23%E9%AB%98%E9%93%81%E4%B8%8A%E4%B9%B02%E5%85%83%E6%B0%B4%E8%A6%81%E9%9D%A0%E8%84%B8%E7%9A%AE%E5%8E%9A%23) `187.2K 🔥` `NEW`
1. [九点睡觉触及太多人的利益](https://s.weibo.com/weibo?q=%23%E4%B9%9D%E7%82%B9%E7%9D%A1%E8%A7%89%E8%A7%A6%E5%8F%8A%E5%A4%AA%E5%A4%9A%E4%BA%BA%E7%9A%84%E5%88%A9%E7%9B%8A%23) `187.1K 🔥` `NEW`
1. [白小纯被suk制裁了](https://s.weibo.com/weibo?q=%23%E7%99%BD%E5%B0%8F%E7%BA%AF%E8%A2%ABsuk%E5%88%B6%E8%A3%81%E4%BA%86%23) `187.1K 🔥` `NEW`
1. [伞兵谈suk被开](https://s.weibo.com/weibo?q=%23%E4%BC%9E%E5%85%B5%E8%B0%88suk%E8%A2%AB%E5%BC%80%23) `183.0K 🔥` `NEW`
1. [黄仁勋听证会两党罕见一致强硬](https://s.weibo.com/weibo?q=%23%E9%BB%84%E4%BB%81%E5%8B%8B%E5%90%AC%E8%AF%81%E4%BC%9A%E4%B8%A4%E5%85%9A%E7%BD%95%E8%A7%81%E4%B8%80%E8%87%B4%E5%BC%BA%E7%A1%AC%23) `172.3K 🔥` `NEW`
1. [丈夫质疑借呗5万额度](https://s.weibo.com/weibo?q=%23%E4%B8%88%E5%A4%AB%E8%B4%A8%E7%96%91%E5%80%9F%E5%91%975%E4%B8%87%E9%A2%9D%E5%BA%A6%23) `168.6K 🔥` `NEW`
1. [Lisa圣诞造型再引争议](https://s.weibo.com/weibo?q=%23Lisa%E5%9C%A3%E8%AF%9E%E9%80%A0%E5%9E%8B%E5%86%8D%E5%BC%95%E4%BA%89%E8%AE%AE%23) `168.5K 🔥` `NEW`
1. [张馨予让老公何捷买消食片接着吃](https://s.weibo.com/weibo?q=%23%E5%BC%A0%E9%A6%A8%E4%BA%88%E8%AE%A9%E8%80%81%E5%85%AC%E4%BD%95%E6%8D%B7%E4%B9%B0%E6%B6%88%E9%A3%9F%E7%89%87%E6%8E%A5%E7%9D%80%E5%90%83%23) `168.5K 🔥` `NEW`
1. [长期睡眠不足身体会发生什么变化](https://s.weibo.com/weibo?q=%23%E9%95%BF%E6%9C%9F%E7%9D%A1%E7%9C%A0%E4%B8%8D%E8%B6%B3%E8%BA%AB%E4%BD%93%E4%BC%9A%E5%8F%91%E7%94%9F%E4%BB%80%E4%B9%88%E5%8F%98%E5%8C%96%23) `148.0K 🔥` `NEW`
1. [美议员威胁黄仁勋这只是开始](https://s.weibo.com/weibo?q=%23%E7%BE%8E%E8%AE%AE%E5%91%98%E5%A8%81%E8%83%81%E9%BB%84%E4%BB%81%E5%8B%8B%E8%BF%99%E5%8F%AA%E6%98%AF%E5%BC%80%E5%A7%8B%23) `147.3K 🔥` `NEW`
1. [徐志胜说完读博一周就接触了脱口秀](https://s.weibo.com/weibo?q=%23%E5%BE%90%E5%BF%97%E8%83%9C%E8%AF%B4%E5%AE%8C%E8%AF%BB%E5%8D%9A%E4%B8%80%E5%91%A8%E5%B0%B1%E6%8E%A5%E8%A7%A6%E4%BA%86%E8%84%B1%E5%8F%A3%E7%A7%80%23) `145.9K 🔥` `NEW`
1. [沙溢周深张真源跑男出勤率](https://s.weibo.com/weibo?q=%23%E6%B2%99%E6%BA%A2%E5%91%A8%E6%B7%B1%E5%BC%A0%E7%9C%9F%E6%BA%90%E8%B7%91%E7%94%B7%E5%87%BA%E5%8B%A4%E7%8E%87%23) `132.8K 🔥` `NEW`
1. [张佳宁营业照旁有婴儿车](https://s.weibo.com/weibo?q=%23%E5%BC%A0%E4%BD%B3%E5%AE%81%E8%90%A5%E4%B8%9A%E7%85%A7%E6%97%81%E6%9C%89%E5%A9%B4%E5%84%BF%E8%BD%A6%23) `131.1K 🔥` `NEW`
1. [周末了但降温](https://s.weibo.com/weibo?q=%23%E5%91%A8%E6%9C%AB%E4%BA%86%E4%BD%86%E9%99%8D%E6%B8%A9%23) `131.0K 🔥` `NEW`
1. [印4岁女童参加婚礼遭诱拐倒血泊中](https://s.weibo.com/weibo?q=%23%E5%8D%B04%E5%B2%81%E5%A5%B3%E7%AB%A5%E5%8F%82%E5%8A%A0%E5%A9%9A%E7%A4%BC%E9%81%AD%E8%AF%B1%E6%8B%90%E5%80%92%E8%A1%80%E6%B3%8A%E4%B8%AD%23) `125.1K 🔥` `NEW`
1. [罗小黑战记](https://s.weibo.com/weibo?q=%23%E7%BD%97%E5%B0%8F%E9%BB%91%E6%88%98%E8%AE%B0%23) `124.6K 🔥` `NEW`
1. [白小纯青稚已和好](https://s.weibo.com/weibo?q=%23%E7%99%BD%E5%B0%8F%E7%BA%AF%E9%9D%92%E7%A8%9A%E5%B7%B2%E5%92%8C%E5%A5%BD%23) `123.5K 🔥` `NEW`
1. [一诺回应休息](https://s.weibo.com/weibo?q=%23%E4%B8%80%E8%AF%BA%E5%9B%9E%E5%BA%94%E4%BC%91%E6%81%AF%23) `115.4K 🔥` `NEW`
1. [艾米代言被说人没品牌有名](https://s.weibo.com/weibo?q=%23%E8%89%BE%E7%B1%B3%E4%BB%A3%E8%A8%80%E8%A2%AB%E8%AF%B4%E4%BA%BA%E6%B2%A1%E5%93%81%E7%89%8C%E6%9C%89%E5%90%8D%23) `114.3K 🔥` `NEW`
1. [唐嫣新剧收视率破2.4](https://s.weibo.com/weibo?q=%23%E5%94%90%E5%AB%A3%E6%96%B0%E5%89%A7%E6%94%B6%E8%A7%86%E7%8E%87%E7%A0%B42.4%23) `113.9K 🔥` `NEW`
1. [终于知道王俊凯在家穿什么了](https://s.weibo.com/weibo?q=%23%E7%BB%88%E4%BA%8E%E7%9F%A5%E9%81%93%E7%8E%8B%E4%BF%8A%E5%87%AF%E5%9C%A8%E5%AE%B6%E7%A9%BF%E4%BB%80%E4%B9%88%E4%BA%86%23) `112.2K 🔥` `NEW`
1. [一个爱吃土豆的人天亮了](https://s.weibo.com/weibo?q=%23%E4%B8%80%E4%B8%AA%E7%88%B1%E5%90%83%E5%9C%9F%E8%B1%86%E7%9A%84%E4%BA%BA%E5%A4%A9%E4%BA%AE%E4%BA%86%23) `111.8K 🔥` `NEW`
1. [黄仁勋听证会马斯克看不下去了](https://s.weibo.com/weibo?q=%23%E9%BB%84%E4%BB%81%E5%8B%8B%E5%90%AC%E8%AF%81%E4%BC%9A%E9%A9%AC%E6%96%AF%E5%85%8B%E7%9C%8B%E4%B8%8D%E4%B8%8B%E5%8E%BB%E4%BA%86%23) `109.3K 🔥` `NEW`
1. [王子璇预判了观众的预判](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E5%AD%90%E7%92%87%E9%A2%84%E5%88%A4%E4%BA%86%E8%A7%82%E4%BC%97%E7%9A%84%E9%A2%84%E5%88%A4%23) `107.2K 🔥` `NEW`
1. [马思纯让张晚意帮自己物色对象](https://s.weibo.com/weibo?q=%23%E9%A9%AC%E6%80%9D%E7%BA%AF%E8%AE%A9%E5%BC%A0%E6%99%9A%E6%84%8F%E5%B8%AE%E8%87%AA%E5%B7%B1%E7%89%A9%E8%89%B2%E5%AF%B9%E8%B1%A1%23) `101.4K 🔥` `NEW`

Updated at 2026-12-05 00:23:59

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
