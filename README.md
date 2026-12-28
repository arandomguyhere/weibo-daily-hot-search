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

1. [美国打击古巴 (US attacks Cuba)](https://s.weibo.com/weibo?q=%23%E7%BE%8E%E5%9B%BD%E6%89%93%E5%87%BB%E5%8F%A4%E5%B7%B4%23) `1.4M 🔥` `NEW`
1. [男子勒死母亲藏尸后备箱被判无期](https://s.weibo.com/weibo?q=%23%E7%94%B7%E5%AD%90%E5%8B%92%E6%AD%BB%E6%AF%8D%E4%BA%B2%E8%97%8F%E5%B0%B8%E5%90%8E%E5%A4%87%E7%AE%B1%E8%A2%AB%E5%88%A4%E6%97%A0%E6%9C%9F%23) `863.5K 🔥` `NEW`
1. [视频回顾2026十大新闻](https://s.weibo.com/weibo?q=%23%E8%A7%86%E9%A2%91%E5%9B%9E%E9%A1%BE2026%E5%8D%81%E5%A4%A7%E6%96%B0%E9%97%BB%23) `700.2K 🔥` `NEW`
1. [字节86名员工被辞退](https://s.weibo.com/weibo?q=%23%E5%AD%97%E8%8A%8286%E5%90%8D%E5%91%98%E5%B7%A5%E8%A2%AB%E8%BE%9E%E9%80%80%23) `550.7K 🔥` `NEW`
1. [浙大成立天文学系康熙担任系主任](https://s.weibo.com/weibo?q=%23%E6%B5%99%E5%A4%A7%E6%88%90%E7%AB%8B%E5%A4%A9%E6%96%87%E5%AD%A6%E7%B3%BB%E5%BA%B7%E7%86%99%E6%8B%85%E4%BB%BB%E7%B3%BB%E4%B8%BB%E4%BB%BB%23) `439.4K 🔥` `NEW`
1. [特朗普称向古巴投下32枚导弹](https://s.weibo.com/weibo?q=%23%E7%89%B9%E6%9C%97%E6%99%AE%E7%A7%B0%E5%90%91%E5%8F%A4%E5%B7%B4%E6%8A%95%E4%B8%8B32%E6%9E%9A%E5%AF%BC%E5%BC%B9%23) `420.4K 🔥` `NEW`
1. [美顺与长生](https://s.weibo.com/weibo?q=%23%E7%BE%8E%E9%A1%BA%E4%B8%8E%E9%95%BF%E7%94%9F%23) `420.1K 🔥` `NEW`
1. [鲁比奥就美国袭击古巴发声](https://s.weibo.com/weibo?q=%23%E9%B2%81%E6%AF%94%E5%A5%A5%E5%B0%B1%E7%BE%8E%E5%9B%BD%E8%A2%AD%E5%87%BB%E5%8F%A4%E5%B7%B4%E5%8F%91%E5%A3%B0%23) `420.0K 🔥` `NEW`
1. [青稚成立新公司](https://s.weibo.com/weibo?q=%23%E9%9D%92%E7%A8%9A%E6%88%90%E7%AB%8B%E6%96%B0%E5%85%AC%E5%8F%B8%23) `419.3K 🔥` `NEW`
1. [米村拌饭涉罚站员工门店被差评](https://s.weibo.com/weibo?q=%23%E7%B1%B3%E6%9D%91%E6%8B%8C%E9%A5%AD%E6%B6%89%E7%BD%9A%E7%AB%99%E5%91%98%E5%B7%A5%E9%97%A8%E5%BA%97%E8%A2%AB%E5%B7%AE%E8%AF%84%23) `418.9K 🔥` `NEW`
1. [遭霸凌的女教师需要的到底是什么 (What exactly does a bullied female teacher need?)](https://s.weibo.com/weibo?q=%23%E9%81%AD%E9%9C%B8%E5%87%8C%E7%9A%84%E5%A5%B3%E6%95%99%E5%B8%88%E9%9C%80%E8%A6%81%E7%9A%84%E5%88%B0%E5%BA%95%E6%98%AF%E4%BB%80%E4%B9%88%23) `418.7K 🔥` `NEW`
1. [文王美颜掉了](https://s.weibo.com/weibo?q=%23%E6%96%87%E7%8E%8B%E7%BE%8E%E9%A2%9C%E6%8E%89%E4%BA%86%23) `417.9K 🔥` `NEW`
1. [井柏然刚落地韩国就逛街](https://s.weibo.com/weibo?q=%23%E4%BA%95%E6%9F%8F%E7%84%B6%E5%88%9A%E8%90%BD%E5%9C%B0%E9%9F%A9%E5%9B%BD%E5%B0%B1%E9%80%9B%E8%A1%97%23) `417.8K 🔥` `NEW`
1. [青稚白小纯彩排坐一起](https://s.weibo.com/weibo?q=%23%E9%9D%92%E7%A8%9A%E7%99%BD%E5%B0%8F%E7%BA%AF%E5%BD%A9%E6%8E%92%E5%9D%90%E4%B8%80%E8%B5%B7%23) `371.9K 🔥` `NEW`
1. [古巴哈瓦那港军事设施遭袭后现场](https://s.weibo.com/weibo?q=%23%E5%8F%A4%E5%B7%B4%E5%93%88%E7%93%A6%E9%82%A3%E6%B8%AF%E5%86%9B%E4%BA%8B%E8%AE%BE%E6%96%BD%E9%81%AD%E8%A2%AD%E5%90%8E%E7%8E%B0%E5%9C%BA%23) `317.7K 🔥` `NEW`
1. [女子3个月不交物业费怼哑物业](https://s.weibo.com/weibo?q=%23%E5%A5%B3%E5%AD%903%E4%B8%AA%E6%9C%88%E4%B8%8D%E4%BA%A4%E7%89%A9%E4%B8%9A%E8%B4%B9%E6%80%BC%E5%93%91%E7%89%A9%E4%B8%9A%23) `313.0K 🔥` `NEW`
1. [曾辉躺韩雨彤怀里睡觉](https://s.weibo.com/weibo?q=%23%E6%9B%BE%E8%BE%89%E8%BA%BA%E9%9F%A9%E9%9B%A8%E5%BD%A4%E6%80%80%E9%87%8C%E7%9D%A1%E8%A7%89%23) `298.6K 🔥` `NEW`
1. [刘浩存被提问哭了](https://s.weibo.com/weibo?q=%23%E5%88%98%E6%B5%A9%E5%AD%98%E8%A2%AB%E6%8F%90%E9%97%AE%E5%93%AD%E4%BA%86%23) `271.4K 🔥` `NEW`
1. [宁波地铁辟谣](https://s.weibo.com/weibo?q=%23%E5%AE%81%E6%B3%A2%E5%9C%B0%E9%93%81%E8%BE%9F%E8%B0%A3%23) `268.9K 🔥` `NEW`
1. [Anthropic员工发表争议言论](https://s.weibo.com/weibo?q=%23Anthropic%E5%91%98%E5%B7%A5%E5%8F%91%E8%A1%A8%E4%BA%89%E8%AE%AE%E8%A8%80%E8%AE%BA%23) `267.8K 🔥` `NEW`
1. [美F35战机打击古巴 (U.S. F35 fighter jets attack Cuba)](https://s.weibo.com/weibo?q=%23%E7%BE%8EF35%E6%88%98%E6%9C%BA%E6%89%93%E5%87%BB%E5%8F%A4%E5%B7%B4%23) `267.7K 🔥` `NEW`
1. [不打HPV疫苗不让入团](https://s.weibo.com/weibo?q=%23%E4%B8%8D%E6%89%93HPV%E7%96%AB%E8%8B%97%E4%B8%8D%E8%AE%A9%E5%85%A5%E5%9B%A2%23) `238.4K 🔥` `NEW`
1. [许飞厉娜 熬过窒息迎来爽文大结局](https://s.weibo.com/weibo?q=%23%E8%AE%B8%E9%A3%9E%E5%8E%89%E5%A8%9C%20%E7%86%AC%E8%BF%87%E7%AA%92%E6%81%AF%E8%BF%8E%E6%9D%A5%E7%88%BD%E6%96%87%E5%A4%A7%E7%BB%93%E5%B1%80%23) `209.0K 🔥` `NEW`
1. [儿子瞒父母攒五年买45平二手房](https://s.weibo.com/weibo?q=%23%E5%84%BF%E5%AD%90%E7%9E%92%E7%88%B6%E6%AF%8D%E6%94%92%E4%BA%94%E5%B9%B4%E4%B9%B045%E5%B9%B3%E4%BA%8C%E6%89%8B%E6%88%BF%23) `203.7K 🔥` `NEW`
1. [打假网红铁头案二审维持原判](https://s.weibo.com/weibo?q=%23%E6%89%93%E5%81%87%E7%BD%91%E7%BA%A2%E9%93%81%E5%A4%B4%E6%A1%88%E4%BA%8C%E5%AE%A1%E7%BB%B4%E6%8C%81%E5%8E%9F%E5%88%A4%23) `195.5K 🔥` `NEW`
1. [井柏然嘴角都要压不住了](https://s.weibo.com/weibo?q=%23%E4%BA%95%E6%9F%8F%E7%84%B6%E5%98%B4%E8%A7%92%E9%83%BD%E8%A6%81%E5%8E%8B%E4%B8%8D%E4%BD%8F%E4%BA%86%23) `192.1K 🔥` `NEW`
1. [有些体检指标暗示有病](https://s.weibo.com/weibo?q=%23%E6%9C%89%E4%BA%9B%E4%BD%93%E6%A3%80%E6%8C%87%E6%A0%87%E6%9A%97%E7%A4%BA%E6%9C%89%E7%97%85%23) `181.5K 🔥` `NEW`
1. [DeepSeek工程师称要转业](https://s.weibo.com/weibo?q=%23DeepSeek%E5%B7%A5%E7%A8%8B%E5%B8%88%E7%A7%B0%E8%A6%81%E8%BD%AC%E4%B8%9A%23) `177.5K 🔥` `NEW`
1. [米津玄师疑似发表不当言论](https://s.weibo.com/weibo?q=%23%E7%B1%B3%E6%B4%A5%E7%8E%84%E5%B8%88%E7%96%91%E4%BC%BC%E5%8F%91%E8%A1%A8%E4%B8%8D%E5%BD%93%E8%A8%80%E8%AE%BA%23) `175.5K 🔥` `NEW`
1. [古巴副外长发声](https://s.weibo.com/weibo?q=%23%E5%8F%A4%E5%B7%B4%E5%89%AF%E5%A4%96%E9%95%BF%E5%8F%91%E5%A3%B0%23) `174.4K 🔥` `NEW`
1. [第一批依赖智能手表的人出现了 (The first people to rely on smartwatches appear)](https://s.weibo.com/weibo?q=%23%E7%AC%AC%E4%B8%80%E6%89%B9%E4%BE%9D%E8%B5%96%E6%99%BA%E8%83%BD%E6%89%8B%E8%A1%A8%E7%9A%84%E4%BA%BA%E5%87%BA%E7%8E%B0%E4%BA%86%23) `174.4K 🔥` `NEW`
1. [胡歌发文宣传美顺与长生](https://s.weibo.com/weibo?q=%23%E8%83%A1%E6%AD%8C%E5%8F%91%E6%96%87%E5%AE%A3%E4%BC%A0%E7%BE%8E%E9%A1%BA%E4%B8%8E%E9%95%BF%E7%94%9F%23) `173.8K 🔥` `NEW`
1. [文王被指辱女](https://s.weibo.com/weibo?q=%23%E6%96%87%E7%8E%8B%E8%A2%AB%E6%8C%87%E8%BE%B1%E5%A5%B3%23) `152.6K 🔥` `NEW`
1. [44岁AI公司创始人坠楼身亡](https://s.weibo.com/weibo?q=%2344%E5%B2%81AI%E5%85%AC%E5%8F%B8%E5%88%9B%E5%A7%8B%E4%BA%BA%E5%9D%A0%E6%A5%BC%E8%BA%AB%E4%BA%A1%23) `146.2K 🔥` `NEW`
1. [孙怡带女儿回娘家奔驰大G停门口](https://s.weibo.com/weibo?q=%23%E5%AD%99%E6%80%A1%E5%B8%A6%E5%A5%B3%E5%84%BF%E5%9B%9E%E5%A8%98%E5%AE%B6%E5%A5%94%E9%A9%B0%E5%A4%A7G%E5%81%9C%E9%97%A8%E5%8F%A3%23) `133.2K 🔥` `NEW`
1. [特朗普称袭击前接触古巴领导人](https://s.weibo.com/weibo?q=%23%E7%89%B9%E6%9C%97%E6%99%AE%E7%A7%B0%E8%A2%AD%E5%87%BB%E5%89%8D%E6%8E%A5%E8%A7%A6%E5%8F%A4%E5%B7%B4%E9%A2%86%E5%AF%BC%E4%BA%BA%23) `132.1K 🔥` `NEW`
1. [王者荣耀元旦12款皮肤](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E8%80%85%E8%8D%A3%E8%80%80%E5%85%83%E6%97%A612%E6%AC%BE%E7%9A%AE%E8%82%A4%23) `131.2K 🔥` `NEW`
1. [海口马拉松致歉](https://s.weibo.com/weibo?q=%23%E6%B5%B7%E5%8F%A3%E9%A9%AC%E6%8B%89%E6%9D%BE%E8%87%B4%E6%AD%89%23) `127.0K 🔥` `NEW`
1. [古巴首都响起爆炸声](https://s.weibo.com/weibo?q=%23%E5%8F%A4%E5%B7%B4%E9%A6%96%E9%83%BD%E5%93%8D%E8%B5%B7%E7%88%86%E7%82%B8%E5%A3%B0%23) `126.6K 🔥` `NEW`
1. [9岁男孩楼下超市买东西后走失3天](https://s.weibo.com/weibo?q=%239%E5%B2%81%E7%94%B7%E5%AD%A9%E6%A5%BC%E4%B8%8B%E8%B6%85%E5%B8%82%E4%B9%B0%E4%B8%9C%E8%A5%BF%E5%90%8E%E8%B5%B0%E5%A4%B13%E5%A4%A9%23) `124.1K 🔥` `NEW`
1. [李雪琴以为李路导演找她演精英 (Li Xueqin thought Director Li Lu asked her to play the role of Elite)](https://s.weibo.com/weibo?q=%23%E6%9D%8E%E9%9B%AA%E7%90%B4%E4%BB%A5%E4%B8%BA%E6%9D%8E%E8%B7%AF%E5%AF%BC%E6%BC%94%E6%89%BE%E5%A5%B9%E6%BC%94%E7%B2%BE%E8%8B%B1%23) `123.3K 🔥` `NEW`
1. [刘雯全家福等我回来拍](https://s.weibo.com/weibo?q=%23%E5%88%98%E9%9B%AF%E5%85%A8%E5%AE%B6%E7%A6%8F%E7%AD%89%E6%88%91%E5%9B%9E%E6%9D%A5%E6%8B%8D%23) `122.8K 🔥` `NEW`
1. [有娃家庭洗衣机真的不嫌多](https://s.weibo.com/weibo?q=%23%E6%9C%89%E5%A8%83%E5%AE%B6%E5%BA%AD%E6%B4%97%E8%A1%A3%E6%9C%BA%E7%9C%9F%E7%9A%84%E4%B8%8D%E5%AB%8C%E5%A4%9A%23) `120.9K 🔥` `NEW`
1. [真范伟一出手AI范伟白干了](https://s.weibo.com/weibo?q=%23%E7%9C%9F%E8%8C%83%E4%BC%9F%E4%B8%80%E5%87%BA%E6%89%8BAI%E8%8C%83%E4%BC%9F%E7%99%BD%E5%B9%B2%E4%BA%86%23) `119.4K 🔥` `NEW`
1. [92岁教授不去上海女儿找的养老院](https://s.weibo.com/weibo?q=%2392%E5%B2%81%E6%95%99%E6%8E%88%E4%B8%8D%E5%8E%BB%E4%B8%8A%E6%B5%B7%E5%A5%B3%E5%84%BF%E6%89%BE%E7%9A%84%E5%85%BB%E8%80%81%E9%99%A2%23) `119.4K 🔥` `NEW`
1. [曝iPhone18屏幕降级](https://s.weibo.com/weibo?q=%23%E6%9B%9DiPhone18%E5%B1%8F%E5%B9%95%E9%99%8D%E7%BA%A7%23) `111.6K 🔥` `NEW`
1. [郑合惠子回应被任宥纶说狡猾](https://s.weibo.com/weibo?q=%23%E9%83%91%E5%90%88%E6%83%A0%E5%AD%90%E5%9B%9E%E5%BA%94%E8%A2%AB%E4%BB%BB%E5%AE%A5%E7%BA%B6%E8%AF%B4%E7%8B%A1%E7%8C%BE%23) `111.2K 🔥` `NEW`
1. [A股成交1.13万亿](https://s.weibo.com/weibo?q=%23A%E8%82%A1%E6%88%90%E4%BA%A41.13%E4%B8%87%E4%BA%BF%23) `110.7K 🔥` `NEW`
1. [孙怡 吴宜泽](https://s.weibo.com/weibo?q=%23%E5%AD%99%E6%80%A1%20%E5%90%B4%E5%AE%9C%E6%B3%BD%23) `109.6K 🔥` `NEW`
1. [许飞 退群](https://s.weibo.com/weibo?q=%23%E8%AE%B8%E9%A3%9E%20%E9%80%80%E7%BE%A4%23) `117.5K 🔥` `-61%`

Updated at 2026-12-28 19:12:54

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
