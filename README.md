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

1. [对哈尔滨猪肉事件挂牌督办](https://s.weibo.com/weibo?q=%23%E5%AF%B9%E5%93%88%E5%B0%94%E6%BB%A8%E7%8C%AA%E8%82%89%E4%BA%8B%E4%BB%B6%E6%8C%82%E7%89%8C%E7%9D%A3%E5%8A%9E%23) `1.2M 🔥` `NEW`
1. [霍震霆卸任港奥委会会长霍启刚接棒](https://s.weibo.com/weibo?q=%23%E9%9C%8D%E9%9C%87%E9%9C%86%E5%8D%B8%E4%BB%BB%E6%B8%AF%E5%A5%A5%E5%A7%94%E4%BC%9A%E4%BC%9A%E9%95%BF%E9%9C%8D%E5%90%AF%E5%88%9A%E6%8E%A5%E6%A3%92%23) `870.3K 🔥` `NEW`
1. [我国三农发展成果亮眼](https://s.weibo.com/weibo?q=%23%E6%88%91%E5%9B%BD%E4%B8%89%E5%86%9C%E5%8F%91%E5%B1%95%E6%88%90%E6%9E%9C%E4%BA%AE%E7%9C%BC%23) `765.7K 🔥` `NEW`
1. [鸿蒙智行智界品牌之夜](https://s.weibo.com/weibo?q=%23%E9%B8%BF%E8%92%99%E6%99%BA%E8%A1%8C%E6%99%BA%E7%95%8C%E5%93%81%E7%89%8C%E4%B9%8B%E5%A4%9C%23) `729.5K 🔥` `NEW`
1. [星星人春晚吉祥物](https://s.weibo.com/weibo?q=%23%E6%98%9F%E6%98%9F%E4%BA%BA%E6%98%A5%E6%99%9A%E5%90%89%E7%A5%A5%E7%89%A9%23) `717.4K 🔥` `NEW`
1. [一天三顿热饭把德国女友逼疯了](https://s.weibo.com/weibo?q=%23%E4%B8%80%E5%A4%A9%E4%B8%89%E9%A1%BF%E7%83%AD%E9%A5%AD%E6%8A%8A%E5%BE%B7%E5%9B%BD%E5%A5%B3%E5%8F%8B%E9%80%BC%E7%96%AF%E4%BA%86%23) `496.2K 🔥` `NEW`
1. [雪中悍刀行](https://s.weibo.com/weibo?q=%23%E9%9B%AA%E4%B8%AD%E6%82%8D%E5%88%80%E8%A1%8C%23) `470.8K 🔥` `NEW`
1. [一汽大众纯电轿车L5今日上市](https://s.weibo.com/weibo?q=%23%E4%B8%80%E6%B1%BD%E5%A4%A7%E4%BC%97%E7%BA%AF%E7%94%B5%E8%BD%BF%E8%BD%A6L5%E4%BB%8A%E6%97%A5%E4%B8%8A%E5%B8%82%23) `454.7K 🔥` `NEW`
1. [虞书欣 谢谢小石榴们和达令们](https://s.weibo.com/weibo?q=%23%E8%99%9E%E4%B9%A6%E6%AC%A3%20%E8%B0%A2%E8%B0%A2%E5%B0%8F%E7%9F%B3%E6%A6%B4%E4%BB%AC%E5%92%8C%E8%BE%BE%E4%BB%A4%E4%BB%AC%23) `394.1K 🔥` `NEW`
1. [一只虾为了不被吃逃遍中国美术史](https://s.weibo.com/weibo?q=%23%E4%B8%80%E5%8F%AA%E8%99%BE%E4%B8%BA%E4%BA%86%E4%B8%8D%E8%A2%AB%E5%90%83%E9%80%83%E9%81%8D%E4%B8%AD%E5%9B%BD%E7%BE%8E%E6%9C%AF%E5%8F%B2%23) `312.2K 🔥` `NEW`
1. [后会友期这段空镜请神上身了](https://s.weibo.com/weibo?q=%23%E5%90%8E%E4%BC%9A%E5%8F%8B%E6%9C%9F%E8%BF%99%E6%AE%B5%E7%A9%BA%E9%95%9C%E8%AF%B7%E7%A5%9E%E4%B8%8A%E8%BA%AB%E4%BA%86%23) `312.2K 🔥` `NEW`
1. [凌杀 白小纯](https://s.weibo.com/weibo?q=%23%E5%87%8C%E6%9D%80%20%E7%99%BD%E5%B0%8F%E7%BA%AF%23) `309.3K 🔥` `NEW`
1. [对濒死猪肉事件必须一查到底](https://s.weibo.com/weibo?q=%23%E5%AF%B9%E6%BF%92%E6%AD%BB%E7%8C%AA%E8%82%89%E4%BA%8B%E4%BB%B6%E5%BF%85%E9%A1%BB%E4%B8%80%E6%9F%A5%E5%88%B0%E5%BA%95%23) `308.4K 🔥` `NEW`
1. [截瘫女孩术后被爸妈关电暖气](https://s.weibo.com/weibo?q=%23%E6%88%AA%E7%98%AB%E5%A5%B3%E5%AD%A9%E6%9C%AF%E5%90%8E%E8%A2%AB%E7%88%B8%E5%A6%88%E5%85%B3%E7%94%B5%E6%9A%96%E6%B0%94%23) `304.9K 🔥` `NEW`
1. [韩国人都在中国爽吃](https://s.weibo.com/weibo?q=%23%E9%9F%A9%E5%9B%BD%E4%BA%BA%E9%83%BD%E5%9C%A8%E4%B8%AD%E5%9B%BD%E7%88%BD%E5%90%83%23) `300.7K 🔥` `NEW`
1. [歌手2027名单](https://s.weibo.com/weibo?q=%23%E6%AD%8C%E6%89%8B2027%E5%90%8D%E5%8D%95%23) `299.4K 🔥` `NEW`
1. [云初令破万](https://s.weibo.com/weibo?q=%23%E4%BA%91%E5%88%9D%E4%BB%A4%E7%A0%B4%E4%B8%87%23) `290.9K 🔥` `NEW`
1. [白小纯赢了凌杀](https://s.weibo.com/weibo?q=%23%E7%99%BD%E5%B0%8F%E7%BA%AF%E8%B5%A2%E4%BA%86%E5%87%8C%E6%9D%80%23) `290.1K 🔥` `NEW`
1. [ally给张元英姐姐颁奖](https://s.weibo.com/weibo?q=%23ally%E7%BB%99%E5%BC%A0%E5%85%83%E8%8B%B1%E5%A7%90%E5%A7%90%E9%A2%81%E5%A5%96%23) `276.7K 🔥` `NEW`
1. [DeepSeek投资了一位95后](https://s.weibo.com/weibo?q=%23DeepSeek%E6%8A%95%E8%B5%84%E4%BA%86%E4%B8%80%E4%BD%8D95%E5%90%8E%23) `274.9K 🔥` `NEW`
1. [AI越懂孩子父母越要在场](https://s.weibo.com/weibo?q=%23AI%E8%B6%8A%E6%87%82%E5%AD%A9%E5%AD%90%E7%88%B6%E6%AF%8D%E8%B6%8A%E8%A6%81%E5%9C%A8%E5%9C%BA%23) `266.9K 🔥` `NEW`
1. [在公寓死亡中国留学生事发前已被退学](https://s.weibo.com/weibo?q=%23%E5%9C%A8%E5%85%AC%E5%AF%93%E6%AD%BB%E4%BA%A1%E4%B8%AD%E5%9B%BD%E7%95%99%E5%AD%A6%E7%94%9F%E4%BA%8B%E5%8F%91%E5%89%8D%E5%B7%B2%E8%A2%AB%E9%80%80%E5%AD%A6%23) `263.5K 🔥` `NEW`
1. [哈利波特为小演员在片场建了真学校](https://s.weibo.com/weibo?q=%23%E5%93%88%E5%88%A9%E6%B3%A2%E7%89%B9%E4%B8%BA%E5%B0%8F%E6%BC%94%E5%91%98%E5%9C%A8%E7%89%87%E5%9C%BA%E5%BB%BA%E4%BA%86%E7%9C%9F%E5%AD%A6%E6%A0%A1%23) `261.3K 🔥` `NEW`
1. [虞书欣首位三平台一番四破万女演员](https://s.weibo.com/weibo?q=%23%E8%99%9E%E4%B9%A6%E6%AC%A3%E9%A6%96%E4%BD%8D%E4%B8%89%E5%B9%B3%E5%8F%B0%E4%B8%80%E7%95%AA%E5%9B%9B%E7%A0%B4%E4%B8%87%E5%A5%B3%E6%BC%94%E5%91%98%23) `253.1K 🔥` `NEW`
1. [怪不得南方人有钱是真能吃苦](https://s.weibo.com/weibo?q=%23%E6%80%AA%E4%B8%8D%E5%BE%97%E5%8D%97%E6%96%B9%E4%BA%BA%E6%9C%89%E9%92%B1%E6%98%AF%E7%9C%9F%E8%83%BD%E5%90%83%E8%8B%A6%23) `251.4K 🔥` `NEW`
1. [高迪大美正式离婚](https://s.weibo.com/weibo?q=%23%E9%AB%98%E8%BF%AA%E5%A4%A7%E7%BE%8E%E6%AD%A3%E5%BC%8F%E7%A6%BB%E5%A9%9A%23) `244.8K 🔥` `NEW`
1. [极氪推出光辉车型专属徽标](https://s.weibo.com/weibo?q=%23%E6%9E%81%E6%B0%AA%E6%8E%A8%E5%87%BA%E5%85%89%E8%BE%89%E8%BD%A6%E5%9E%8B%E4%B8%93%E5%B1%9E%E5%BE%BD%E6%A0%87%23) `236.9K 🔥` `NEW`
1. [羊年春晚彩排的明星](https://s.weibo.com/weibo?q=%23%E7%BE%8A%E5%B9%B4%E6%98%A5%E6%99%9A%E5%BD%A9%E6%8E%92%E7%9A%84%E6%98%8E%E6%98%9F%23) `236.4K 🔥` `NEW`
1. [复联5票房预期已崩溃](https://s.weibo.com/weibo?q=%23%E5%A4%8D%E8%81%945%E7%A5%A8%E6%88%BF%E9%A2%84%E6%9C%9F%E5%B7%B2%E5%B4%A9%E6%BA%83%23) `228.7K 🔥` `NEW`
1. [姑姑姑父抚养去世弟弟3个儿子10年](https://s.weibo.com/weibo?q=%23%E5%A7%91%E5%A7%91%E5%A7%91%E7%88%B6%E6%8A%9A%E5%85%BB%E5%8E%BB%E4%B8%96%E5%BC%9F%E5%BC%9F3%E4%B8%AA%E5%84%BF%E5%AD%9010%E5%B9%B4%23) `227.8K 🔥` `NEW`
1. [欧洲人突然称赞人民币大骂欧元](https://s.weibo.com/weibo?q=%23%E6%AC%A7%E6%B4%B2%E4%BA%BA%E7%AA%81%E7%84%B6%E7%A7%B0%E8%B5%9E%E4%BA%BA%E6%B0%91%E5%B8%81%E5%A4%A7%E9%AA%82%E6%AC%A7%E5%85%83%23) `227.0K 🔥` `NEW`
1. [恋与深空实习生泄密](https://s.weibo.com/weibo?q=%23%E6%81%8B%E4%B8%8E%E6%B7%B1%E7%A9%BA%E5%AE%9E%E4%B9%A0%E7%94%9F%E6%B3%84%E5%AF%86%23) `225.6K 🔥` `NEW`
1. [余承东称智界已有60多项首发技术](https://s.weibo.com/weibo?q=%23%E4%BD%99%E6%89%BF%E4%B8%9C%E7%A7%B0%E6%99%BA%E7%95%8C%E5%B7%B2%E6%9C%8960%E5%A4%9A%E9%A1%B9%E9%A6%96%E5%8F%91%E6%8A%80%E6%9C%AF%23) `223.6K 🔥` `NEW`
1. [大美晒跟高迪聊天记录](https://s.weibo.com/weibo?q=%23%E5%A4%A7%E7%BE%8E%E6%99%92%E8%B7%9F%E9%AB%98%E8%BF%AA%E8%81%8A%E5%A4%A9%E8%AE%B0%E5%BD%95%23) `222.5K 🔥` `NEW`
1. [胡一菲回来了](https://s.weibo.com/weibo?q=%23%E8%83%A1%E4%B8%80%E8%8F%B2%E5%9B%9E%E6%9D%A5%E4%BA%86%23) `218.9K 🔥` `NEW`
1. [女子雪天坐塑料袋滑雪一路滑进汉江](https://s.weibo.com/weibo?q=%23%E5%A5%B3%E5%AD%90%E9%9B%AA%E5%A4%A9%E5%9D%90%E5%A1%91%E6%96%99%E8%A2%8B%E6%BB%91%E9%9B%AA%E4%B8%80%E8%B7%AF%E6%BB%91%E8%BF%9B%E6%B1%89%E6%B1%9F%23) `189.6K 🔥` `NEW`
1. [怪不得老一辈觉得考公简单](https://s.weibo.com/weibo?q=%23%E6%80%AA%E4%B8%8D%E5%BE%97%E8%80%81%E4%B8%80%E8%BE%88%E8%A7%89%E5%BE%97%E8%80%83%E5%85%AC%E7%AE%80%E5%8D%95%23) `182.1K 🔥` `NEW`
1. [时代峰峻已固定证据](https://s.weibo.com/weibo?q=%23%E6%97%B6%E4%BB%A3%E5%B3%B0%E5%B3%BB%E5%B7%B2%E5%9B%BA%E5%AE%9A%E8%AF%81%E6%8D%AE%23) `180.2K 🔥` `NEW`
1. [龚俊工作室 造型](https://s.weibo.com/weibo?q=%23%E9%BE%9A%E4%BF%8A%E5%B7%A5%E4%BD%9C%E5%AE%A4%20%E9%80%A0%E5%9E%8B%23) `175.9K 🔥` `NEW`
1. [薛凯琪眼神比娜然还像妲己](https://s.weibo.com/weibo?q=%23%E8%96%9B%E5%87%AF%E7%90%AA%E7%9C%BC%E7%A5%9E%E6%AF%94%E5%A8%9C%E7%84%B6%E8%BF%98%E5%83%8F%E5%A6%B2%E5%B7%B1%23) `170.3K 🔥` `NEW`
1. [影视寒冬已经寒到代拍了](https://s.weibo.com/weibo?q=%23%E5%BD%B1%E8%A7%86%E5%AF%92%E5%86%AC%E5%B7%B2%E7%BB%8F%E5%AF%92%E5%88%B0%E4%BB%A3%E6%8B%8D%E4%BA%86%23) `167.8K 🔥` `NEW`
1. [女生一定要注意对卵巢的抗衰养护](https://s.weibo.com/weibo?q=%23%E5%A5%B3%E7%94%9F%E4%B8%80%E5%AE%9A%E8%A6%81%E6%B3%A8%E6%84%8F%E5%AF%B9%E5%8D%B5%E5%B7%A2%E7%9A%84%E6%8A%97%E8%A1%B0%E5%85%BB%E6%8A%A4%23) `167.8K 🔥` `NEW`
1. [王俊凯王源易烊千玺暴力长开](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E4%BF%8A%E5%87%AF%E7%8E%8B%E6%BA%90%E6%98%93%E7%83%8A%E5%8D%83%E7%8E%BA%E6%9A%B4%E5%8A%9B%E9%95%BF%E5%BC%80%23) `167.4K 🔥` `NEW`
1. [许飞没有回应厉娜的loveyou](https://s.weibo.com/weibo?q=%23%E8%AE%B8%E9%A3%9E%E6%B2%A1%E6%9C%89%E5%9B%9E%E5%BA%94%E5%8E%89%E5%A8%9C%E7%9A%84loveyou%23) `167.2K 🔥` `NEW`
1. [云初令破万联欢会](https://s.weibo.com/weibo?q=%23%E4%BA%91%E5%88%9D%E4%BB%A4%E7%A0%B4%E4%B8%87%E8%81%94%E6%AC%A2%E4%BC%9A%23) `166.9K 🔥` `NEW`
1. [月嫂谎称40多岁雇主发现实为29岁](https://s.weibo.com/weibo?q=%23%E6%9C%88%E5%AB%82%E8%B0%8E%E7%A7%B040%E5%A4%9A%E5%B2%81%E9%9B%87%E4%B8%BB%E5%8F%91%E7%8E%B0%E5%AE%9E%E4%B8%BA29%E5%B2%81%23) `166.8K 🔥` `NEW`
1. [善绵绵星星人](https://s.weibo.com/weibo?q=%23%E5%96%84%E7%BB%B5%E7%BB%B5%E6%98%9F%E6%98%9F%E4%BA%BA%23) `166.6K 🔥` `NEW`
1. [鞠婧祎七星彩班底](https://s.weibo.com/weibo?q=%23%E9%9E%A0%E5%A9%A7%E7%A5%8E%E4%B8%83%E6%98%9F%E5%BD%A9%E7%8F%AD%E5%BA%95%23) `166.4K 🔥` `NEW`
1. [张馨予官宣央视跨年](https://s.weibo.com/weibo?q=%23%E5%BC%A0%E9%A6%A8%E4%BA%88%E5%AE%98%E5%AE%A3%E5%A4%AE%E8%A7%86%E8%B7%A8%E5%B9%B4%23) `166.2K 🔥` `NEW`
1. [杜伦大学前中国留学生尸体木乃伊化](https://s.weibo.com/weibo?q=%23%E6%9D%9C%E4%BC%A6%E5%A4%A7%E5%AD%A6%E5%89%8D%E4%B8%AD%E5%9B%BD%E7%95%99%E5%AD%A6%E7%94%9F%E5%B0%B8%E4%BD%93%E6%9C%A8%E4%B9%83%E4%BC%8A%E5%8C%96%23) `166.0K 🔥` `NEW`
1. [羊年春晚官宣](https://s.weibo.com/weibo?q=%23%E7%BE%8A%E5%B9%B4%E6%98%A5%E6%99%9A%E5%AE%98%E5%AE%A3%23) `312.5K 🔥` `-80%`
1. [现在就出发](https://s.weibo.com/weibo?q=%23%E7%8E%B0%E5%9C%A8%E5%B0%B1%E5%87%BA%E5%8F%91%23) `167.4K 🔥` `-50%`

Updated at 2026-12-17 21:30:24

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
