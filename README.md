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

1. [新绛爆炸至少造成2人死亡](https://s.weibo.com/weibo?q=%23%E6%96%B0%E7%BB%9B%E7%88%86%E7%82%B8%E8%87%B3%E5%B0%91%E9%80%A0%E6%88%902%E4%BA%BA%E6%AD%BB%E4%BA%A1%23) `93.1K 🔥` `NEW`
1. [C罗夺得沙特超级杯冠军](https://s.weibo.com/weibo?q=%23C%E7%BD%97%E5%A4%BA%E5%BE%97%E6%B2%99%E7%89%B9%E8%B6%85%E7%BA%A7%E6%9D%AF%E5%86%A0%E5%86%9B%23) `92.7K 🔥` `NEW`
1. [红果短剧严管AI短剧](https://s.weibo.com/weibo?q=%23%E7%BA%A2%E6%9E%9C%E7%9F%AD%E5%89%A7%E4%B8%A5%E7%AE%A1AI%E7%9F%AD%E5%89%A7%23) `58.0K 🔥` `NEW`
1. [上海深夜打车等1个半小时](https://s.weibo.com/weibo?q=%23%E4%B8%8A%E6%B5%B7%E6%B7%B1%E5%A4%9C%E6%89%93%E8%BD%A6%E7%AD%891%E4%B8%AA%E5%8D%8A%E5%B0%8F%E6%97%B6%23) `43.1K 🔥` `NEW`
1. [丰田全固态电池进入生产线准备阶段](https://s.weibo.com/weibo?q=%23%E4%B8%B0%E7%94%B0%E5%85%A8%E5%9B%BA%E6%80%81%E7%94%B5%E6%B1%A0%E8%BF%9B%E5%85%A5%E7%94%9F%E4%BA%A7%E7%BA%BF%E5%87%86%E5%A4%87%E9%98%B6%E6%AE%B5%23) `38.1K 🔥` `NEW`
1. [吉达国民vs利雅得胜利](https://s.weibo.com/weibo?q=%23%E5%90%89%E8%BE%BE%E5%9B%BD%E6%B0%91vs%E5%88%A9%E9%9B%85%E5%BE%97%E8%83%9C%E5%88%A9%23) `36.2K 🔥` `NEW`
1. [参加2027春晚彩排的明星](https://s.weibo.com/weibo?q=%23%E5%8F%82%E5%8A%A02027%E6%98%A5%E6%99%9A%E5%BD%A9%E6%8E%92%E7%9A%84%E6%98%8E%E6%98%9F%23) `35.7K 🔥` `NEW`
1. [芭莎大合影厉娜白小纯站最角落](https://s.weibo.com/weibo?q=%23%E8%8A%AD%E8%8E%8E%E5%A4%A7%E5%90%88%E5%BD%B1%E5%8E%89%E5%A8%9C%E7%99%BD%E5%B0%8F%E7%BA%AF%E7%AB%99%E6%9C%80%E8%A7%92%E8%90%BD%23) `30.8K 🔥` `NEW`
1. [C罗率队打破50年魔咒夺冠](https://s.weibo.com/weibo?q=%23C%E7%BD%97%E7%8E%87%E9%98%9F%E6%89%93%E7%A0%B450%E5%B9%B4%E9%AD%94%E5%92%92%E5%A4%BA%E5%86%A0%23) `30.4K 🔥` `NEW`
1. [怪不得爸妈觉得我们上班不累](https://s.weibo.com/weibo?q=%23%E6%80%AA%E4%B8%8D%E5%BE%97%E7%88%B8%E5%A6%88%E8%A7%89%E5%BE%97%E6%88%91%E4%BB%AC%E4%B8%8A%E7%8F%AD%E4%B8%8D%E7%B4%AF%23) `30.4K 🔥` `NEW`
1. [后会友期全员上桌](https://s.weibo.com/weibo?q=%23%E5%90%8E%E4%BC%9A%E5%8F%8B%E6%9C%9F%E5%85%A8%E5%91%98%E4%B8%8A%E6%A1%8C%23) `30.3K 🔥` `NEW`
1. [TTG让三追四WB](https://s.weibo.com/weibo?q=%23TTG%E8%AE%A9%E4%B8%89%E8%BF%BD%E5%9B%9BWB%23) `28.9K 🔥` `NEW`
1. [恋与深空大婚卡二创](https://s.weibo.com/weibo?q=%23%E6%81%8B%E4%B8%8E%E6%B7%B1%E7%A9%BA%E5%A4%A7%E5%A9%9A%E5%8D%A1%E4%BA%8C%E5%88%9B%23) `25.8K 🔥` `NEW`
1. [微博时尚盛典](https://s.weibo.com/weibo?q=%23%E5%BE%AE%E5%8D%9A%E6%97%B6%E5%B0%9A%E7%9B%9B%E5%85%B8%23) `24.9K 🔥` `NEW`
1. [DeepSeek 芯片人才](https://s.weibo.com/weibo?q=%23DeepSeek%20%E8%8A%AF%E7%89%87%E4%BA%BA%E6%89%8D%23) `24.9K 🔥` `NEW`
1. [程序员被AI烤到0.74](https://s.weibo.com/weibo?q=%23%E7%A8%8B%E5%BA%8F%E5%91%98%E8%A2%ABAI%E7%83%A4%E5%88%B00.74%23) `283.5K 🔥` `-36%`
1. [山西运城一厂区爆炸](https://s.weibo.com/weibo?q=%23%E5%B1%B1%E8%A5%BF%E8%BF%90%E5%9F%8E%E4%B8%80%E5%8E%82%E5%8C%BA%E7%88%86%E7%82%B8%23) `205.7K 🔥` `-37%`
1. [以制度确定性提振民企信心](https://s.weibo.com/weibo?q=%23%E4%BB%A5%E5%88%B6%E5%BA%A6%E7%A1%AE%E5%AE%9A%E6%80%A7%E6%8F%90%E6%8C%AF%E6%B0%91%E4%BC%81%E4%BF%A1%E5%BF%83%23) `163.3K 🔥` `-51%`
1. [赵丽颖一级演员](https://s.weibo.com/weibo?q=%23%E8%B5%B5%E4%B8%BD%E9%A2%96%E4%B8%80%E7%BA%A7%E6%BC%94%E5%91%98%23) `86.0K 🔥` `-66%`
1. [村驴麻辣烫商品下架](https://s.weibo.com/weibo?q=%23%E6%9D%91%E9%A9%B4%E9%BA%BB%E8%BE%A3%E7%83%AB%E5%95%86%E5%93%81%E4%B8%8B%E6%9E%B6%23) `77.1K 🔥` `-84%`
1. [金靖说不去拍戏可能连配角都保不住了](https://s.weibo.com/weibo?q=%23%E9%87%91%E9%9D%96%E8%AF%B4%E4%B8%8D%E5%8E%BB%E6%8B%8D%E6%88%8F%E5%8F%AF%E8%83%BD%E8%BF%9E%E9%85%8D%E8%A7%92%E9%83%BD%E4%BF%9D%E4%B8%8D%E4%BD%8F%E4%BA%86%23) `68.4K 🔥` `-78%`
1. [郭二娃被执行死刑](https://s.weibo.com/weibo?q=%23%E9%83%AD%E4%BA%8C%E5%A8%83%E8%A2%AB%E6%89%A7%E8%A1%8C%E6%AD%BB%E5%88%91%23) `46.8K 🔥` `-80%`
1. [丈夫裸辞半年妻子想离婚却离不起](https://s.weibo.com/weibo?q=%23%E4%B8%88%E5%A4%AB%E8%A3%B8%E8%BE%9E%E5%8D%8A%E5%B9%B4%E5%A6%BB%E5%AD%90%E6%83%B3%E7%A6%BB%E5%A9%9A%E5%8D%B4%E7%A6%BB%E4%B8%8D%E8%B5%B7%23) `46.5K 🔥` `-79%`
1. [A股 芯片](https://s.weibo.com/weibo?q=%23A%E8%82%A1%20%E8%8A%AF%E7%89%87%23) `45.6K 🔥` `-36%`
1. [Anthropic宣布将对人类实施知识禁运](https://s.weibo.com/weibo?q=%23Anthropic%E5%AE%A3%E5%B8%83%E5%B0%86%E5%AF%B9%E4%BA%BA%E7%B1%BB%E5%AE%9E%E6%96%BD%E7%9F%A5%E8%AF%86%E7%A6%81%E8%BF%90%23) `44.8K 🔥` `-81%`
1. [恨意是真的不离婚也是理性的](https://s.weibo.com/weibo?q=%23%E6%81%A8%E6%84%8F%E6%98%AF%E7%9C%9F%E7%9A%84%E4%B8%8D%E7%A6%BB%E5%A9%9A%E4%B9%9F%E6%98%AF%E7%90%86%E6%80%A7%E7%9A%84%23) `43.9K 🔥` `-39%`
1. [张萌给白小纯当保镖](https://s.weibo.com/weibo?q=%23%E5%BC%A0%E8%90%8C%E7%BB%99%E7%99%BD%E5%B0%8F%E7%BA%AF%E5%BD%93%E4%BF%9D%E9%95%96%23) `42.3K 🔥` `-79%`
1. [青稚 果盘](https://s.weibo.com/weibo?q=%23%E9%9D%92%E7%A8%9A%20%E6%9E%9C%E7%9B%98%23) `40.8K 🔥` `-75%`
1. [追觅 迪士尼](https://s.weibo.com/weibo?q=%23%E8%BF%BD%E8%A7%85%20%E8%BF%AA%E5%A3%AB%E5%B0%BC%23) `40.8K 🔥` `-76%`
1. [羽绒服千万别送去干洗](https://s.weibo.com/weibo?q=%23%E7%BE%BD%E7%BB%92%E6%9C%8D%E5%8D%83%E4%B8%87%E5%88%AB%E9%80%81%E5%8E%BB%E5%B9%B2%E6%B4%97%23) `36.0K 🔥` `-71%`
1. [原来吃火锅蘸油碟是有说法的](https://s.weibo.com/weibo?q=%23%E5%8E%9F%E6%9D%A5%E5%90%83%E7%81%AB%E9%94%85%E8%98%B8%E6%B2%B9%E7%A2%9F%E6%98%AF%E6%9C%89%E8%AF%B4%E6%B3%95%E7%9A%84%23) `32.9K 🔥` `-80%`
1. [青稚和AG的关系之前不是挺好的吗](https://s.weibo.com/weibo?q=%23%E9%9D%92%E7%A8%9A%E5%92%8CAG%E7%9A%84%E5%85%B3%E7%B3%BB%E4%B9%8B%E5%89%8D%E4%B8%8D%E6%98%AF%E6%8C%BA%E5%A5%BD%E7%9A%84%E5%90%97%23) `32.5K 🔥` `-81%`
1. [白小纯内场](https://s.weibo.com/weibo?q=%23%E7%99%BD%E5%B0%8F%E7%BA%AF%E5%86%85%E5%9C%BA%23) `32.4K 🔥` `-80%`
1. [住院114天44万账单自付9万4](https://s.weibo.com/weibo?q=%23%E4%BD%8F%E9%99%A2114%E5%A4%A944%E4%B8%87%E8%B4%A6%E5%8D%95%E8%87%AA%E4%BB%989%E4%B8%874%23) `31.6K 🔥` `-85%`
1. [微博时尚盛典内场](https://s.weibo.com/weibo?q=%23%E5%BE%AE%E5%8D%9A%E6%97%B6%E5%B0%9A%E7%9B%9B%E5%85%B8%E5%86%85%E5%9C%BA%23) `31.4K 🔥` `-65%`
1. [多喝水到底是养肾还是伤肾](https://s.weibo.com/weibo?q=%23%E5%A4%9A%E5%96%9D%E6%B0%B4%E5%88%B0%E5%BA%95%E6%98%AF%E5%85%BB%E8%82%BE%E8%BF%98%E6%98%AF%E4%BC%A4%E8%82%BE%23) `30.9K 🔥` `-63%`
1. [DeepSeek开到1000万招人](https://s.weibo.com/weibo?q=%23DeepSeek%E5%BC%80%E5%88%B01000%E4%B8%87%E6%8B%9B%E4%BA%BA%23) `30.1K 🔥` `-90%`
1. [虞书欣贴脸开大林更新好敢说](https://s.weibo.com/weibo?q=%23%E8%99%9E%E4%B9%A6%E6%AC%A3%E8%B4%B4%E8%84%B8%E5%BC%80%E5%A4%A7%E6%9E%97%E6%9B%B4%E6%96%B0%E5%A5%BD%E6%95%A2%E8%AF%B4%23) `29.0K 🔥` `-85%`
1. [白敬亭沈腾开公司叫开门见衫](https://s.weibo.com/weibo?q=%23%E7%99%BD%E6%95%AC%E4%BA%AD%E6%B2%88%E8%85%BE%E5%BC%80%E5%85%AC%E5%8F%B8%E5%8F%AB%E5%BC%80%E9%97%A8%E8%A7%81%E8%A1%AB%23) `28.3K 🔥` `-68%`
1. [蒙淇淇说云初令成绩让不少人破防](https://s.weibo.com/weibo?q=%23%E8%92%99%E6%B7%87%E6%B7%87%E8%AF%B4%E4%BA%91%E5%88%9D%E4%BB%A4%E6%88%90%E7%BB%A9%E8%AE%A9%E4%B8%8D%E5%B0%91%E4%BA%BA%E7%A0%B4%E9%98%B2%23) `27.8K 🔥` `-61%`
1. [郭艾伦说打了十多年最后换来几百条罪名](https://s.weibo.com/weibo?q=%23%E9%83%AD%E8%89%BE%E4%BC%A6%E8%AF%B4%E6%89%93%E4%BA%86%E5%8D%81%E5%A4%9A%E5%B9%B4%E6%9C%80%E5%90%8E%E6%8D%A2%E6%9D%A5%E5%87%A0%E7%99%BE%E6%9D%A1%E7%BD%AA%E5%90%8D%23) `27.6K 🔥` `-87%`
1. [薛仁雅感谢的话说了无数遍](https://s.weibo.com/weibo?q=%23%E8%96%9B%E4%BB%81%E9%9B%85%E6%84%9F%E8%B0%A2%E7%9A%84%E8%AF%9D%E8%AF%B4%E4%BA%86%E6%97%A0%E6%95%B0%E9%81%8D%23) `26.8K 🔥` `-75%`
1. [王子璇张萌厉娜现在就要看到这条](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E5%AD%90%E7%92%87%E5%BC%A0%E8%90%8C%E5%8E%89%E5%A8%9C%E7%8E%B0%E5%9C%A8%E5%B0%B1%E8%A6%81%E7%9C%8B%E5%88%B0%E8%BF%99%E6%9D%A1%23) `26.5K 🔥` `-73%`
1. [刘宇宁给金靖发开推团彩排视频](https://s.weibo.com/weibo?q=%23%E5%88%98%E5%AE%87%E5%AE%81%E7%BB%99%E9%87%91%E9%9D%96%E5%8F%91%E5%BC%80%E6%8E%A8%E5%9B%A2%E5%BD%A9%E6%8E%92%E8%A7%86%E9%A2%91%23) `25.6K 🔥` `-67%`
1. [马天宇叫白小纯宝贝疙瘩](https://s.weibo.com/weibo?q=%23%E9%A9%AC%E5%A4%A9%E5%AE%87%E5%8F%AB%E7%99%BD%E5%B0%8F%E7%BA%AF%E5%AE%9D%E8%B4%9D%E7%96%99%E7%98%A9%23) `25.3K 🔥` `-86%`
1. [白鹿撒娇裙子开了](https://s.weibo.com/weibo?q=%23%E7%99%BD%E9%B9%BF%E6%92%92%E5%A8%87%E8%A3%99%E5%AD%90%E5%BC%80%E4%BA%86%23) `24.9K 🔥` `-92%`
1. [王子璇又在台上忙活](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E5%AD%90%E7%92%87%E5%8F%88%E5%9C%A8%E5%8F%B0%E4%B8%8A%E5%BF%99%E6%B4%BB%23) `24.9K 🔥` `-85%`
1. [国乒仅孙颖莎登顶年终第一](https://s.weibo.com/weibo?q=%23%E5%9B%BD%E4%B9%92%E4%BB%85%E5%AD%99%E9%A2%96%E8%8E%8E%E7%99%BB%E9%A1%B6%E5%B9%B4%E7%BB%88%E7%AC%AC%E4%B8%80%23) `24.9K 🔥` `-69%`
1. [肉眼可见孙千的时尚资源好起来了](https://s.weibo.com/weibo?q=%23%E8%82%89%E7%9C%BC%E5%8F%AF%E8%A7%81%E5%AD%99%E5%8D%83%E7%9A%84%E6%97%B6%E5%B0%9A%E8%B5%84%E6%BA%90%E5%A5%BD%E8%B5%B7%E6%9D%A5%E4%BA%86%23) `24.9K 🔥` `-76%`
1. [香港屯门沙井挖出55块人类骸骨](https://s.weibo.com/weibo?q=%23%E9%A6%99%E6%B8%AF%E5%B1%AF%E9%97%A8%E6%B2%99%E4%BA%95%E6%8C%96%E5%87%BA55%E5%9D%97%E4%BA%BA%E7%B1%BB%E9%AA%B8%E9%AA%A8%23) `24.8K 🔥` `-85%`

Updated at 2026-12-24 06:04:22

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
