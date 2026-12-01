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

1. [转转就5090显卡回收道歉](https://s.weibo.com/weibo?q=%23%E8%BD%AC%E8%BD%AC%E5%B0%B15090%E6%98%BE%E5%8D%A1%E5%9B%9E%E6%94%B6%E9%81%93%E6%AD%89%23) `1.1M 🔥` `NEW`
1. [金正恩访华欢迎仪式](https://s.weibo.com/weibo?q=%23%E9%87%91%E6%AD%A3%E6%81%A9%E8%AE%BF%E5%8D%8E%E6%AC%A2%E8%BF%8E%E4%BB%AA%E5%BC%8F%23) `811.2K 🔥` `NEW`
1. [探访海南热带雨林国家公园](https://s.weibo.com/weibo?q=%23%E6%8E%A2%E8%AE%BF%E6%B5%B7%E5%8D%97%E7%83%AD%E5%B8%A6%E9%9B%A8%E6%9E%97%E5%9B%BD%E5%AE%B6%E5%85%AC%E5%9B%AD%23) `646.5K 🔥` `NEW`
1. [李昀锐喊你冬天上淘宝闪购](https://s.weibo.com/weibo?q=%23%E6%9D%8E%E6%98%80%E9%94%90%E5%96%8A%E4%BD%A0%E5%86%AC%E5%A4%A9%E4%B8%8A%E6%B7%98%E5%AE%9D%E9%97%AA%E8%B4%AD%23) `627.8K 🔥` `NEW`
1. [金正恩首次对中国国事访问](https://s.weibo.com/weibo?q=%23%E9%87%91%E6%AD%A3%E6%81%A9%E9%A6%96%E6%AC%A1%E5%AF%B9%E4%B8%AD%E5%9B%BD%E5%9B%BD%E4%BA%8B%E8%AE%BF%E9%97%AE%23) `476.5K 🔥` `NEW`
1. [叶寒冰受贿2.43亿余元](https://s.weibo.com/weibo?q=%23%E5%8F%B6%E5%AF%92%E5%86%B0%E5%8F%97%E8%B4%BF2.43%E4%BA%BF%E4%BD%99%E5%85%83%23) `400.8K 🔥` `NEW`
1. [字节半年收入1200亿美元](https://s.weibo.com/weibo?q=%23%E5%AD%97%E8%8A%82%E5%8D%8A%E5%B9%B4%E6%94%B6%E5%85%A51200%E4%BA%BF%E7%BE%8E%E5%85%83%23) `400.2K 🔥` `NEW`
1. [星光大赏第一排预测](https://s.weibo.com/weibo?q=%23%E6%98%9F%E5%85%89%E5%A4%A7%E8%B5%8F%E7%AC%AC%E4%B8%80%E6%8E%92%E9%A2%84%E6%B5%8B%23) `398.7K 🔥` `NEW`
1. [王楚钦对孙颖莎说压力不用那么大](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E6%A5%9A%E9%92%A6%E5%AF%B9%E5%AD%99%E9%A2%96%E8%8E%8E%E8%AF%B4%E5%8E%8B%E5%8A%9B%E4%B8%8D%E7%94%A8%E9%82%A3%E4%B9%88%E5%A4%A7%23) `397.3K 🔥` `NEW`
1. [中餐申遗成功](https://s.weibo.com/weibo?q=%23%E4%B8%AD%E9%A4%90%E7%94%B3%E9%81%97%E6%88%90%E5%8A%9F%23) `396.2K 🔥` `NEW`
1. [14岁男孩见网友感染HIV](https://s.weibo.com/weibo?q=%2314%E5%B2%81%E7%94%B7%E5%AD%A9%E8%A7%81%E7%BD%91%E5%8F%8B%E6%84%9F%E6%9F%93HIV%23) `394.8K 🔥` `NEW`
1. [小鱼儿给胡可的祝福错发给沙溢](https://s.weibo.com/weibo?q=%23%E5%B0%8F%E9%B1%BC%E5%84%BF%E7%BB%99%E8%83%A1%E5%8F%AF%E7%9A%84%E7%A5%9D%E7%A6%8F%E9%94%99%E5%8F%91%E7%BB%99%E6%B2%99%E6%BA%A2%23) `394.2K 🔥` `NEW`
1. [曝田曦薇谈过恋爱](https://s.weibo.com/weibo?q=%23%E6%9B%9D%E7%94%B0%E6%9B%A6%E8%96%87%E8%B0%88%E8%BF%87%E6%81%8B%E7%88%B1%23) `391.0K 🔥` `NEW`
1. [省级卫视集体摆烂了吗](https://s.weibo.com/weibo?q=%23%E7%9C%81%E7%BA%A7%E5%8D%AB%E8%A7%86%E9%9B%86%E4%BD%93%E6%91%86%E7%83%82%E4%BA%86%E5%90%97%23) `390.4K 🔥` `NEW`
1. [和平精英全球总决赛](https://s.weibo.com/weibo?q=%23%E5%92%8C%E5%B9%B3%E7%B2%BE%E8%8B%B1%E5%85%A8%E7%90%83%E6%80%BB%E5%86%B3%E8%B5%9B%23) `375.9K 🔥` `NEW`
1. [厉娜商务](https://s.weibo.com/weibo?q=%23%E5%8E%89%E5%A8%9C%E5%95%86%E5%8A%A1%23) `372.6K 🔥` `NEW`
1. [韩国热议中国人生活比想象好太多](https://s.weibo.com/weibo?q=%23%E9%9F%A9%E5%9B%BD%E7%83%AD%E8%AE%AE%E4%B8%AD%E5%9B%BD%E4%BA%BA%E7%94%9F%E6%B4%BB%E6%AF%94%E6%83%B3%E8%B1%A1%E5%A5%BD%E5%A4%AA%E5%A4%9A%23) `329.2K 🔥` `NEW`
1. [许飞粉丝发长文回应法令纹女王](https://s.weibo.com/weibo?q=%23%E8%AE%B8%E9%A3%9E%E7%B2%89%E4%B8%9D%E5%8F%91%E9%95%BF%E6%96%87%E5%9B%9E%E5%BA%94%E6%B3%95%E4%BB%A4%E7%BA%B9%E5%A5%B3%E7%8E%8B%23) `304.1K 🔥` `NEW`
1. [成龙叫王一博小领导](https://s.weibo.com/weibo?q=%23%E6%88%90%E9%BE%99%E5%8F%AB%E7%8E%8B%E4%B8%80%E5%8D%9A%E5%B0%8F%E9%A2%86%E5%AF%BC%23) `301.2K 🔥` `NEW`
1. [英伟达芯片租赁价暴跌40%](https://s.weibo.com/weibo?q=%23%E8%8B%B1%E4%BC%9F%E8%BE%BE%E8%8A%AF%E7%89%87%E7%A7%9F%E8%B5%81%E4%BB%B7%E6%9A%B4%E8%B7%8C40%25%23) `298.5K 🔥` `NEW`
1. [李多海女儿出生了](https://s.weibo.com/weibo?q=%23%E6%9D%8E%E5%A4%9A%E6%B5%B7%E5%A5%B3%E5%84%BF%E5%87%BA%E7%94%9F%E4%BA%86%23) `292.5K 🔥` `NEW`
1. [女孩登顶萨武神山下撤时疑失温身亡](https://s.weibo.com/weibo?q=%23%E5%A5%B3%E5%AD%A9%E7%99%BB%E9%A1%B6%E8%90%A8%E6%AD%A6%E7%A5%9E%E5%B1%B1%E4%B8%8B%E6%92%A4%E6%97%B6%E7%96%91%E5%A4%B1%E6%B8%A9%E8%BA%AB%E4%BA%A1%23) `284.3K 🔥` `NEW`
1. [网传槟榔全面禁售](https://s.weibo.com/weibo?q=%23%E7%BD%91%E4%BC%A0%E6%A7%9F%E6%A6%94%E5%85%A8%E9%9D%A2%E7%A6%81%E5%94%AE%23) `283.7K 🔥` `NEW`
1. [曝红果下架15万部短剧](https://s.weibo.com/weibo?q=%23%E6%9B%9D%E7%BA%A2%E6%9E%9C%E4%B8%8B%E6%9E%B615%E4%B8%87%E9%83%A8%E7%9F%AD%E5%89%A7%23) `283.4K 🔥` `NEW`
1. [狗试穿婴儿衣服后退货](https://s.weibo.com/weibo?q=%23%E7%8B%97%E8%AF%95%E7%A9%BF%E5%A9%B4%E5%84%BF%E8%A1%A3%E6%9C%8D%E5%90%8E%E9%80%80%E8%B4%A7%23) `265.0K 🔥` `NEW`
1. [花54万开瑞幸月净赚1.78万](https://s.weibo.com/weibo?q=%23%E8%8A%B154%E4%B8%87%E5%BC%80%E7%91%9E%E5%B9%B8%E6%9C%88%E5%87%80%E8%B5%9A1.78%E4%B8%87%23) `244.5K 🔥` `NEW`
1. [厉娜18个商务许飞零](https://s.weibo.com/weibo?q=%23%E5%8E%89%E5%A8%9C18%E4%B8%AA%E5%95%86%E5%8A%A1%E8%AE%B8%E9%A3%9E%E9%9B%B6%23) `236.8K 🔥` `NEW`
1. [金正恩离开会谈现场](https://s.weibo.com/weibo?q=%23%E9%87%91%E6%AD%A3%E6%81%A9%E7%A6%BB%E5%BC%80%E4%BC%9A%E8%B0%88%E7%8E%B0%E5%9C%BA%23) `233.5K 🔥` `NEW`
1. [骆驼祥子 翻拍](https://s.weibo.com/weibo?q=%23%E9%AA%86%E9%A9%BC%E7%A5%A5%E5%AD%90%20%E7%BF%BB%E6%8B%8D%23) `223.8K 🔥` `NEW`
1. [王俊凯演唱会大电影](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E4%BF%8A%E5%87%AF%E6%BC%94%E5%94%B1%E4%BC%9A%E5%A4%A7%E7%94%B5%E5%BD%B1%23) `222.6K 🔥` `NEW`
1. [后会友期数据断崖式下跌](https://s.weibo.com/weibo?q=%23%E5%90%8E%E4%BC%9A%E5%8F%8B%E6%9C%9F%E6%95%B0%E6%8D%AE%E6%96%AD%E5%B4%96%E5%BC%8F%E4%B8%8B%E8%B7%8C%23) `217.7K 🔥` `NEW`
1. [刘亦菲素颜和18岁一模一样](https://s.weibo.com/weibo?q=%23%E5%88%98%E4%BA%A6%E8%8F%B2%E7%B4%A0%E9%A2%9C%E5%92%8C18%E5%B2%81%E4%B8%80%E6%A8%A1%E4%B8%80%E6%A0%B7%23) `207.4K 🔥` `NEW`
1. [槟榔政策](https://s.weibo.com/weibo?q=%23%E6%A7%9F%E6%A6%94%E6%94%BF%E7%AD%96%23) `184.7K 🔥` `NEW`
1. [刘亦菲藏了一年的vlog](https://s.weibo.com/weibo?q=%23%E5%88%98%E4%BA%A6%E8%8F%B2%E8%97%8F%E4%BA%86%E4%B8%80%E5%B9%B4%E7%9A%84vlog%23) `182.1K 🔥` `NEW`
1. [网传2027电脑数码国补取消](https://s.weibo.com/weibo?q=%23%E7%BD%91%E4%BC%A02027%E7%94%B5%E8%84%91%E6%95%B0%E7%A0%81%E5%9B%BD%E8%A1%A5%E5%8F%96%E6%B6%88%23) `168.5K 🔥` `NEW`
1. [王鹤棣 我绝对不讹人](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E9%B9%A4%E6%A3%A3%20%E6%88%91%E7%BB%9D%E5%AF%B9%E4%B8%8D%E8%AE%B9%E4%BA%BA%23) `166.8K 🔥` `NEW`
1. [任时完直播](https://s.weibo.com/weibo?q=%23%E4%BB%BB%E6%97%B6%E5%AE%8C%E7%9B%B4%E6%92%AD%23) `162.4K 🔥` `NEW`
1. [TOP终于跳了TOP进行曲](https://s.weibo.com/weibo?q=%23TOP%E7%BB%88%E4%BA%8E%E8%B7%B3%E4%BA%86TOP%E8%BF%9B%E8%A1%8C%E6%9B%B2%23) `161.7K 🔥` `NEW`
1. [星光大赏阵容vs尖叫之夜阵容](https://s.weibo.com/weibo?q=%23%E6%98%9F%E5%85%89%E5%A4%A7%E8%B5%8F%E9%98%B5%E5%AE%B9vs%E5%B0%96%E5%8F%AB%E4%B9%8B%E5%A4%9C%E9%98%B5%E5%AE%B9%23) `161.7K 🔥` `NEW`
1. [369听到Diable加入BLG心乱了](https://s.weibo.com/weibo?q=%23369%E5%90%AC%E5%88%B0Diable%E5%8A%A0%E5%85%A5BLG%E5%BF%83%E4%B9%B1%E4%BA%86%23) `161.4K 🔥` `NEW`
1. [居民真的有钱不愿花吗](https://s.weibo.com/weibo?q=%23%E5%B1%85%E6%B0%91%E7%9C%9F%E7%9A%84%E6%9C%89%E9%92%B1%E4%B8%8D%E6%84%BF%E8%8A%B1%E5%90%97%23) `161.3K 🔥` `NEW`
1. [李想谈特斯拉车主换理想i6](https://s.weibo.com/weibo?q=%23%E6%9D%8E%E6%83%B3%E8%B0%88%E7%89%B9%E6%96%AF%E6%8B%89%E8%BD%A6%E4%B8%BB%E6%8D%A2%E7%90%86%E6%83%B3i6%23) `161.1K 🔥` `NEW`
1. [体重超标为什么会伤肝](https://s.weibo.com/weibo?q=%23%E4%BD%93%E9%87%8D%E8%B6%85%E6%A0%87%E4%B8%BA%E4%BB%80%E4%B9%88%E4%BC%9A%E4%BC%A4%E8%82%9D%23) `160.8K 🔥` `NEW`
1. [王楚钦孙颖莎混双逆转默契](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E6%A5%9A%E9%92%A6%E5%AD%99%E9%A2%96%E8%8E%8E%E6%B7%B7%E5%8F%8C%E9%80%86%E8%BD%AC%E9%BB%98%E5%A5%91%23) `160.6K 🔥` `NEW`
1. [Diable签约BLG后恢复排位训练](https://s.weibo.com/weibo?q=%23Diable%E7%AD%BE%E7%BA%A6BLG%E5%90%8E%E6%81%A2%E5%A4%8D%E6%8E%92%E4%BD%8D%E8%AE%AD%E7%BB%83%23) `160.4K 🔥` `NEW`
1. [金正恩抵达北京](https://s.weibo.com/weibo?q=%23%E9%87%91%E6%AD%A3%E6%81%A9%E6%8A%B5%E8%BE%BE%E5%8C%97%E4%BA%AC%23) `160.4K 🔥` `NEW`
1. [读完研我进不去本科能去的公司了](https://s.weibo.com/weibo?q=%23%E8%AF%BB%E5%AE%8C%E7%A0%94%E6%88%91%E8%BF%9B%E4%B8%8D%E5%8E%BB%E6%9C%AC%E7%A7%91%E8%83%BD%E5%8E%BB%E7%9A%84%E5%85%AC%E5%8F%B8%E4%BA%86%23) `160.2K 🔥` `NEW`
1. [A2olite拉夫劳伦站台](https://s.weibo.com/weibo?q=%23A2olite%E6%8B%89%E5%A4%AB%E5%8A%B3%E4%BC%A6%E7%AB%99%E5%8F%B0%23) `160.1K 🔥` `NEW`
1. [A股为何集体下挫](https://s.weibo.com/weibo?q=%23A%E8%82%A1%E4%B8%BA%E4%BD%95%E9%9B%86%E4%BD%93%E4%B8%8B%E6%8C%AB%23) `159.8K 🔥` `NEW`
1. [DeepSeek被曝招聘具身智能人才](https://s.weibo.com/weibo?q=%23DeepSeek%E8%A2%AB%E6%9B%9D%E6%8B%9B%E8%81%98%E5%85%B7%E8%BA%AB%E6%99%BA%E8%83%BD%E4%BA%BA%E6%89%8D%23) `159.6K 🔥` `NEW`

Updated at 2026-12-01 19:40:12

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
