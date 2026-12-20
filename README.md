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

1. [AG领域被禁赛](https://s.weibo.com/weibo?q=%23AG%E9%A2%86%E5%9F%9F%E8%A2%AB%E7%A6%81%E8%B5%9B%23) `7.8M 🔥` `NEW`
1. [AG领域道歉](https://s.weibo.com/weibo?q=%23AG%E9%A2%86%E5%9F%9F%E9%81%93%E6%AD%89%23) `2.8M 🔥` `NEW`
1. [我国能源家底更加殷实](https://s.weibo.com/weibo?q=%23%E6%88%91%E5%9B%BD%E8%83%BD%E6%BA%90%E5%AE%B6%E5%BA%95%E6%9B%B4%E5%8A%A0%E6%AE%B7%E5%AE%9E%23) `1.7M 🔥` `NEW`
1. [林允摔了](https://s.weibo.com/weibo?q=%23%E6%9E%97%E5%85%81%E6%91%94%E4%BA%86%23) `1.6M 🔥` `NEW`
1. [PEL处罚争议](https://s.weibo.com/weibo?q=%23PEL%E5%A4%84%E7%BD%9A%E4%BA%89%E8%AE%AE%23) `1.3M 🔥` `NEW`
1. [王楚然美甲掉进厕所](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E6%A5%9A%E7%84%B6%E7%BE%8E%E7%94%B2%E6%8E%89%E8%BF%9B%E5%8E%95%E6%89%80%23) `984.7K 🔥` `NEW`
1. [吴小姐韩代发文](https://s.weibo.com/weibo?q=%23%E5%90%B4%E5%B0%8F%E5%A7%90%E9%9F%A9%E4%BB%A3%E5%8F%91%E6%96%87%23) `594.3K 🔥` `NEW`
1. [星光大赏](https://s.weibo.com/weibo?q=%23%E6%98%9F%E5%85%89%E5%A4%A7%E8%B5%8F%23) `555.1K 🔥` `NEW`
1. [黑龙江省纪委监委已对5人采取留置措施](https://s.weibo.com/weibo?q=%23%E9%BB%91%E9%BE%99%E6%B1%9F%E7%9C%81%E7%BA%AA%E5%A7%94%E7%9B%91%E5%A7%94%E5%B7%B2%E5%AF%B95%E4%BA%BA%E9%87%87%E5%8F%96%E7%95%99%E7%BD%AE%E6%8E%AA%E6%96%BD%23) `490.7K 🔥` `NEW`
1. [星光大赏座位图](https://s.weibo.com/weibo?q=%23%E6%98%9F%E5%85%89%E5%A4%A7%E8%B5%8F%E5%BA%A7%E4%BD%8D%E5%9B%BE%23) `478.0K 🔥` `NEW`
1. [王楚然现场教沈腾黄景瑜说山东话](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E6%A5%9A%E7%84%B6%E7%8E%B0%E5%9C%BA%E6%95%99%E6%B2%88%E8%85%BE%E9%BB%84%E6%99%AF%E7%91%9C%E8%AF%B4%E5%B1%B1%E4%B8%9C%E8%AF%9D%23) `477.5K 🔥` `NEW`
1. [她是小胡的女朋友吗](https://s.weibo.com/weibo?q=%23%E5%A5%B9%E6%98%AF%E5%B0%8F%E8%83%A1%E7%9A%84%E5%A5%B3%E6%9C%8B%E5%8F%8B%E5%90%97%23) `477.1K 🔥` `NEW`
1. [青稚战胜吒宝](https://s.weibo.com/weibo?q=%23%E9%9D%92%E7%A8%9A%E6%88%98%E8%83%9C%E5%90%92%E5%AE%9D%23) `476.0K 🔥` `NEW`
1. [鞠婧祎看林允摔倒的反应](https://s.weibo.com/weibo?q=%23%E9%9E%A0%E5%A9%A7%E7%A5%8E%E7%9C%8B%E6%9E%97%E5%85%81%E6%91%94%E5%80%92%E7%9A%84%E5%8F%8D%E5%BA%94%23) `475.6K 🔥` `NEW`
1. [沈腾听到周深得奖的反应](https://s.weibo.com/weibo?q=%23%E6%B2%88%E8%85%BE%E5%90%AC%E5%88%B0%E5%91%A8%E6%B7%B1%E5%BE%97%E5%A5%96%E7%9A%84%E5%8F%8D%E5%BA%94%23) `474.6K 🔥` `NEW`
1. [李楠改口鸿蒙重写需221万美元](https://s.weibo.com/weibo?q=%23%E6%9D%8E%E6%A5%A0%E6%94%B9%E5%8F%A3%E9%B8%BF%E8%92%99%E9%87%8D%E5%86%99%E9%9C%80221%E4%B8%87%E7%BE%8E%E5%85%83%23) `473.7K 🔥` `NEW`
1. [央视曝光吴小姐韩代物流造假](https://s.weibo.com/weibo?q=%23%E5%A4%AE%E8%A7%86%E6%9B%9D%E5%85%89%E5%90%B4%E5%B0%8F%E5%A7%90%E9%9F%A9%E4%BB%A3%E7%89%A9%E6%B5%81%E9%80%A0%E5%81%87%23) `472.9K 🔥` `NEW`
1. [年轻人发朋友圈幸福者退让](https://s.weibo.com/weibo?q=%23%E5%B9%B4%E8%BD%BB%E4%BA%BA%E5%8F%91%E6%9C%8B%E5%8F%8B%E5%9C%88%E5%B9%B8%E7%A6%8F%E8%80%85%E9%80%80%E8%AE%A9%23) `472.0K 🔥` `NEW`
1. [宗馥莉单飞推新品牌目标300亿](https://s.weibo.com/weibo?q=%23%E5%AE%97%E9%A6%A5%E8%8E%89%E5%8D%95%E9%A3%9E%E6%8E%A8%E6%96%B0%E5%93%81%E7%89%8C%E7%9B%AE%E6%A0%87300%E4%BA%BF%23) `471.3K 🔥` `NEW`
1. [央视曝光农机骗补](https://s.weibo.com/weibo?q=%23%E5%A4%AE%E8%A7%86%E6%9B%9D%E5%85%89%E5%86%9C%E6%9C%BA%E9%AA%97%E8%A1%A5%23) `470.6K 🔥` `NEW`
1. [关晓彤星光大赏坐第二排](https://s.weibo.com/weibo?q=%23%E5%85%B3%E6%99%93%E5%BD%A4%E6%98%9F%E5%85%89%E5%A4%A7%E8%B5%8F%E5%9D%90%E7%AC%AC%E4%BA%8C%E6%8E%92%23) `470.3K 🔥` `NEW`
1. [白小纯客串告别信](https://s.weibo.com/weibo?q=%23%E7%99%BD%E5%B0%8F%E7%BA%AF%E5%AE%A2%E4%B8%B2%E5%91%8A%E5%88%AB%E4%BF%A1%23) `469.9K 🔥` `NEW`
1. [北京人 黑色羽绒服](https://s.weibo.com/weibo?q=%23%E5%8C%97%E4%BA%AC%E4%BA%BA%20%E9%BB%91%E8%89%B2%E7%BE%BD%E7%BB%92%E6%9C%8D%23) `463.8K 🔥` `NEW`
1. [司马光 首发](https://s.weibo.com/weibo?q=%23%E5%8F%B8%E9%A9%AC%E5%85%89%20%E9%A6%96%E5%8F%91%23) `393.1K 🔥` `NEW`
1. [爱洗澡听歌的人天塌了](https://s.weibo.com/weibo?q=%23%E7%88%B1%E6%B4%97%E6%BE%A1%E5%90%AC%E6%AD%8C%E7%9A%84%E4%BA%BA%E5%A4%A9%E5%A1%8C%E4%BA%86%23) `370.1K 🔥` `NEW`
1. [肝硬化男子吃整颗鸡蛋诱发脑病离世](https://s.weibo.com/weibo?q=%23%E8%82%9D%E7%A1%AC%E5%8C%96%E7%94%B7%E5%AD%90%E5%90%83%E6%95%B4%E9%A2%97%E9%B8%A1%E8%9B%8B%E8%AF%B1%E5%8F%91%E8%84%91%E7%97%85%E7%A6%BB%E4%B8%96%23) `367.7K 🔥` `NEW`
1. [14岁孩子瞒父母2.87克金饰卖了774元](https://s.weibo.com/weibo?q=%2314%E5%B2%81%E5%AD%A9%E5%AD%90%E7%9E%92%E7%88%B6%E6%AF%8D2.87%E5%85%8B%E9%87%91%E9%A5%B0%E5%8D%96%E4%BA%86774%E5%85%83%23) `362.3K 🔥` `NEW`
1. [央视曝学生藏手机神器](https://s.weibo.com/weibo?q=%23%E5%A4%AE%E8%A7%86%E6%9B%9D%E5%AD%A6%E7%94%9F%E8%97%8F%E6%89%8B%E6%9C%BA%E7%A5%9E%E5%99%A8%23) `358.2K 🔥` `NEW`
1. [宫百万住所内其他野生动物未被带走](https://s.weibo.com/weibo?q=%23%E5%AE%AB%E7%99%BE%E4%B8%87%E4%BD%8F%E6%89%80%E5%86%85%E5%85%B6%E4%BB%96%E9%87%8E%E7%94%9F%E5%8A%A8%E7%89%A9%E6%9C%AA%E8%A2%AB%E5%B8%A6%E8%B5%B0%23) `354.7K 🔥` `NEW`
1. [白小纯进组了](https://s.weibo.com/weibo?q=%23%E7%99%BD%E5%B0%8F%E7%BA%AF%E8%BF%9B%E7%BB%84%E4%BA%86%23) `349.8K 🔥` `NEW`
1. [念不雅ID暴露AG俱乐部前置教育短板](https://s.weibo.com/weibo?q=%23%E5%BF%B5%E4%B8%8D%E9%9B%85ID%E6%9A%B4%E9%9C%B2AG%E4%BF%B1%E4%B9%90%E9%83%A8%E5%89%8D%E7%BD%AE%E6%95%99%E8%82%B2%E7%9F%AD%E6%9D%BF%23) `348.3K 🔥` `NEW`
1. [宫百万](https://s.weibo.com/weibo?q=%23%E5%AE%AB%E7%99%BE%E4%B8%87%23) `327.4K 🔥` `NEW`
1. [单依纯新歌](https://s.weibo.com/weibo?q=%23%E5%8D%95%E4%BE%9D%E7%BA%AF%E6%96%B0%E6%AD%8C%23) `302.6K 🔥` `NEW`
1. [腾讯星光大赏第一排](https://s.weibo.com/weibo?q=%23%E8%85%BE%E8%AE%AF%E6%98%9F%E5%85%89%E5%A4%A7%E8%B5%8F%E7%AC%AC%E4%B8%80%E6%8E%92%23) `290.9K 🔥` `NEW`
1. [田曦薇 执金钗](https://s.weibo.com/weibo?q=%23%E7%94%B0%E6%9B%A6%E8%96%87%20%E6%89%A7%E9%87%91%E9%92%97%23) `246.2K 🔥` `NEW`
1. [李楠 鸿蒙](https://s.weibo.com/weibo?q=%23%E6%9D%8E%E6%A5%A0%20%E9%B8%BF%E8%92%99%23) `245.1K 🔥` `NEW`
1. [张若昀关晓彤这是我能听的吗](https://s.weibo.com/weibo?q=%23%E5%BC%A0%E8%8B%A5%E6%98%80%E5%85%B3%E6%99%93%E5%BD%A4%E8%BF%99%E6%98%AF%E6%88%91%E8%83%BD%E5%90%AC%E7%9A%84%E5%90%97%23) `236.8K 🔥` `NEW`
1. [厉娜好友说许飞执念特别深](https://s.weibo.com/weibo?q=%23%E5%8E%89%E5%A8%9C%E5%A5%BD%E5%8F%8B%E8%AF%B4%E8%AE%B8%E9%A3%9E%E6%89%A7%E5%BF%B5%E7%89%B9%E5%88%AB%E6%B7%B1%23) `235.0K 🔥` `NEW`
1. [男子称订婚花17万后被女方诈骗4.5万](https://s.weibo.com/weibo?q=%23%E7%94%B7%E5%AD%90%E7%A7%B0%E8%AE%A2%E5%A9%9A%E8%8A%B117%E4%B8%87%E5%90%8E%E8%A2%AB%E5%A5%B3%E6%96%B9%E8%AF%88%E9%AA%974.5%E4%B8%87%23) `231.9K 🔥` `NEW`
1. [领域越骂越疯](https://s.weibo.com/weibo?q=%23%E9%A2%86%E5%9F%9F%E8%B6%8A%E9%AA%82%E8%B6%8A%E7%96%AF%23) `231.0K 🔥` `NEW`
1. [今年汽车召回记录一百多个](https://s.weibo.com/weibo?q=%23%E4%BB%8A%E5%B9%B4%E6%B1%BD%E8%BD%A6%E5%8F%AC%E5%9B%9E%E8%AE%B0%E5%BD%95%E4%B8%80%E7%99%BE%E5%A4%9A%E4%B8%AA%23) `209.9K 🔥` `NEW`
1. [宫百万主人回应争议](https://s.weibo.com/weibo?q=%23%E5%AE%AB%E7%99%BE%E4%B8%87%E4%B8%BB%E4%BA%BA%E5%9B%9E%E5%BA%94%E4%BA%89%E8%AE%AE%23) `209.6K 🔥` `NEW`
1. [猪皮再炸一会能当被子盖了](https://s.weibo.com/weibo?q=%23%E7%8C%AA%E7%9A%AE%E5%86%8D%E7%82%B8%E4%B8%80%E4%BC%9A%E8%83%BD%E5%BD%93%E8%A2%AB%E5%AD%90%E7%9B%96%E4%BA%86%23) `208.8K 🔥` `NEW`
1. [樊振东vs贝尔佐萨](https://s.weibo.com/weibo?q=%23%E6%A8%8A%E6%8C%AF%E4%B8%9Cvs%E8%B4%9D%E5%B0%94%E4%BD%90%E8%90%A8%23) `208.2K 🔥` `NEW`
1. [樊振东2026年收官战](https://s.weibo.com/weibo?q=%23%E6%A8%8A%E6%8C%AF%E4%B8%9C2026%E5%B9%B4%E6%94%B6%E5%AE%98%E6%88%98%23) `207.7K 🔥` `NEW`
1. [单依纯演唱会](https://s.weibo.com/weibo?q=%23%E5%8D%95%E4%BE%9D%E7%BA%AF%E6%BC%94%E5%94%B1%E4%BC%9A%23) `207.3K 🔥` `NEW`
1. [万斯演讲被打断后当众爆粗口](https://s.weibo.com/weibo?q=%23%E4%B8%87%E6%96%AF%E6%BC%94%E8%AE%B2%E8%A2%AB%E6%89%93%E6%96%AD%E5%90%8E%E5%BD%93%E4%BC%97%E7%88%86%E7%B2%97%E5%8F%A3%23) `206.6K 🔥` `NEW`
1. [纯稚](https://s.weibo.com/weibo?q=%23%E7%BA%AF%E7%A8%9A%23) `474.9K 🔥` `+32%`
1. [曝许飞被加拿大开发商告了](https://s.weibo.com/weibo?q=%23%E6%9B%9D%E8%AE%B8%E9%A3%9E%E8%A2%AB%E5%8A%A0%E6%8B%BF%E5%A4%A7%E5%BC%80%E5%8F%91%E5%95%86%E5%91%8A%E4%BA%86%23) `272.0K 🔥` `-36%`
1. [领导要求43秒无删减剪成30秒](https://s.weibo.com/weibo?q=%23%E9%A2%86%E5%AF%BC%E8%A6%81%E6%B1%8243%E7%A7%92%E6%97%A0%E5%88%A0%E5%87%8F%E5%89%AA%E6%88%9030%E7%A7%92%23) `246.4K 🔥` `-88%`

Updated at 2026-12-20 22:20:57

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
