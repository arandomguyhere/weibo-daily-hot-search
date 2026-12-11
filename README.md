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

1. [中央定调生育政策](https://s.weibo.com/weibo?q=%23%E4%B8%AD%E5%A4%AE%E5%AE%9A%E8%B0%83%E7%94%9F%E8%82%B2%E6%94%BF%E7%AD%96%23) `2.0M 🔥` `NEW`
1. [妈妈嫉妒女儿过得好去看心理医生](https://s.weibo.com/weibo?q=%23%E5%A6%88%E5%A6%88%E5%AB%89%E5%A6%92%E5%A5%B3%E5%84%BF%E8%BF%87%E5%BE%97%E5%A5%BD%E5%8E%BB%E7%9C%8B%E5%BF%83%E7%90%86%E5%8C%BB%E7%94%9F%23) `1.6M 🔥` `NEW`
1. [中国制造持续向新向优](https://s.weibo.com/weibo?q=%23%E4%B8%AD%E5%9B%BD%E5%88%B6%E9%80%A0%E6%8C%81%E7%BB%AD%E5%90%91%E6%96%B0%E5%90%91%E4%BC%98%23) `1.3M 🔥` `NEW`
1. [爱吃苹果糖的人天塌了](https://s.weibo.com/weibo?q=%23%E7%88%B1%E5%90%83%E8%8B%B9%E6%9E%9C%E7%B3%96%E7%9A%84%E4%BA%BA%E5%A4%A9%E5%A1%8C%E4%BA%86%23) `1.0M 🔥` `NEW`
1. [内塔尼亚胡正式下台](https://s.weibo.com/weibo?q=%23%E5%86%85%E5%A1%94%E5%B0%BC%E4%BA%9A%E8%83%A1%E6%AD%A3%E5%BC%8F%E4%B8%8B%E5%8F%B0%23) `916.3K 🔥` `NEW`
1. [曝iPhone20Pro有4款机型](https://s.weibo.com/weibo?q=%23%E6%9B%9DiPhone20Pro%E6%9C%894%E6%AC%BE%E6%9C%BA%E5%9E%8B%23) `654.4K 🔥` `NEW`
1. [全线控三激光全新智己LS9开售](https://s.weibo.com/weibo?q=%23%E5%85%A8%E7%BA%BF%E6%8E%A7%E4%B8%89%E6%BF%80%E5%85%89%E5%85%A8%E6%96%B0%E6%99%BA%E5%B7%B1LS9%E5%BC%80%E5%94%AE%23) `625.6K 🔥` `NEW`
1. [美股](https://s.weibo.com/weibo?q=%23%E7%BE%8E%E8%82%A1%23) `529.2K 🔥` `NEW`
1. [夫妻长期凌晨1点睡觉先后患癌](https://s.weibo.com/weibo?q=%23%E5%A4%AB%E5%A6%BB%E9%95%BF%E6%9C%9F%E5%87%8C%E6%99%A81%E7%82%B9%E7%9D%A1%E8%A7%89%E5%85%88%E5%90%8E%E6%82%A3%E7%99%8C%23) `513.3K 🔥` `NEW`
1. [许飞在机场大厅哭到凌晨1点](https://s.weibo.com/weibo?q=%23%E8%AE%B8%E9%A3%9E%E5%9C%A8%E6%9C%BA%E5%9C%BA%E5%A4%A7%E5%8E%85%E5%93%AD%E5%88%B0%E5%87%8C%E6%99%A81%E7%82%B9%23) `306.5K 🔥` `NEW`
1. [谭松韵兰香如故](https://s.weibo.com/weibo?q=%23%E8%B0%AD%E6%9D%BE%E9%9F%B5%E5%85%B0%E9%A6%99%E5%A6%82%E6%95%85%23) `306.3K 🔥` `NEW`
1. [白鹿陈哲远这是喝了多少](https://s.weibo.com/weibo?q=%23%E7%99%BD%E9%B9%BF%E9%99%88%E5%93%B2%E8%BF%9C%E8%BF%99%E6%98%AF%E5%96%9D%E4%BA%86%E5%A4%9A%E5%B0%91%23) `304.1K 🔥` `NEW`
1. [虞书欣 宋亚轩](https://s.weibo.com/weibo?q=%23%E8%99%9E%E4%B9%A6%E6%AC%A3%20%E5%AE%8B%E4%BA%9A%E8%BD%A9%23) `303.7K 🔥` `NEW`
1. [特朗普炮轰美联储降息致美股暴跌](https://s.weibo.com/weibo?q=%23%E7%89%B9%E6%9C%97%E6%99%AE%E7%82%AE%E8%BD%B0%E7%BE%8E%E8%81%94%E5%82%A8%E9%99%8D%E6%81%AF%E8%87%B4%E7%BE%8E%E8%82%A1%E6%9A%B4%E8%B7%8C%23) `302.5K 🔥` `NEW`
1. [很多人存一笔钱就不上班了](https://s.weibo.com/weibo?q=%23%E5%BE%88%E5%A4%9A%E4%BA%BA%E5%AD%98%E4%B8%80%E7%AC%94%E9%92%B1%E5%B0%B1%E4%B8%8D%E4%B8%8A%E7%8F%AD%E4%BA%86%23) `301.4K 🔥` `NEW`
1. [玛莎拉蒂纯电挂尊界标](https://s.weibo.com/weibo?q=%23%E7%8E%9B%E8%8E%8E%E6%8B%89%E8%92%82%E7%BA%AF%E7%94%B5%E6%8C%82%E5%B0%8A%E7%95%8C%E6%A0%87%23) `284.7K 🔥` `NEW`
1. [互扇事件后老师还敢管吗](https://s.weibo.com/weibo?q=%23%E4%BA%92%E6%89%87%E4%BA%8B%E4%BB%B6%E5%90%8E%E8%80%81%E5%B8%88%E8%BF%98%E6%95%A2%E7%AE%A1%E5%90%97%23) `280.5K 🔥` `NEW`
1. [厉娜 你好关注我哦](https://s.weibo.com/weibo?q=%23%E5%8E%89%E5%A8%9C%20%E4%BD%A0%E5%A5%BD%E5%85%B3%E6%B3%A8%E6%88%91%E5%93%A6%23) `276.3K 🔥` `NEW`
1. [中央定调居民增收](https://s.weibo.com/weibo?q=%23%E4%B8%AD%E5%A4%AE%E5%AE%9A%E8%B0%83%E5%B1%85%E6%B0%91%E5%A2%9E%E6%94%B6%23) `254.9K 🔥` `NEW`
1. [甲亢哥被中国机器人复刻动作](https://s.weibo.com/weibo?q=%23%E7%94%B2%E4%BA%A2%E5%93%A5%E8%A2%AB%E4%B8%AD%E5%9B%BD%E6%9C%BA%E5%99%A8%E4%BA%BA%E5%A4%8D%E5%88%BB%E5%8A%A8%E4%BD%9C%23) `251.2K 🔥` `NEW`
1. [剧集十日终焉](https://s.weibo.com/weibo?q=%23%E5%89%A7%E9%9B%86%E5%8D%81%E6%97%A5%E7%BB%88%E7%84%89%23) `249.7K 🔥` `NEW`
1. [女子花11万打造庭院却撞款墓地](https://s.weibo.com/weibo?q=%23%E5%A5%B3%E5%AD%90%E8%8A%B111%E4%B8%87%E6%89%93%E9%80%A0%E5%BA%AD%E9%99%A2%E5%8D%B4%E6%92%9E%E6%AC%BE%E5%A2%93%E5%9C%B0%23) `249.3K 🔥` `NEW`
1. [师生互扇遭解聘别让老师不敢再管](https://s.weibo.com/weibo?q=%23%E5%B8%88%E7%94%9F%E4%BA%92%E6%89%87%E9%81%AD%E8%A7%A3%E8%81%98%E5%88%AB%E8%AE%A9%E8%80%81%E5%B8%88%E4%B8%8D%E6%95%A2%E5%86%8D%E7%AE%A1%23) `247.7K 🔥` `NEW`
1. [意识到真的有人被托举成这样](https://s.weibo.com/weibo?q=%23%E6%84%8F%E8%AF%86%E5%88%B0%E7%9C%9F%E7%9A%84%E6%9C%89%E4%BA%BA%E8%A2%AB%E6%89%98%E4%B8%BE%E6%88%90%E8%BF%99%E6%A0%B7%23) `245.4K 🔥` `NEW`
1. [小米18首发不冲了](https://s.weibo.com/weibo?q=%23%E5%B0%8F%E7%B1%B318%E9%A6%96%E5%8F%91%E4%B8%8D%E5%86%B2%E4%BA%86%23) `245.4K 🔥` `NEW`
1. [李现演我追星](https://s.weibo.com/weibo?q=%23%E6%9D%8E%E7%8E%B0%E6%BC%94%E6%88%91%E8%BF%BD%E6%98%9F%23) `245.3K 🔥` `NEW`
1. [妈妈带娃想给三千怕公婆不舒服](https://s.weibo.com/weibo?q=%23%E5%A6%88%E5%A6%88%E5%B8%A6%E5%A8%83%E6%83%B3%E7%BB%99%E4%B8%89%E5%8D%83%E6%80%95%E5%85%AC%E5%A9%86%E4%B8%8D%E8%88%92%E6%9C%8D%23) `245.2K 🔥` `NEW`
1. [生肉不能直接冲洗那怎么洗](https://s.weibo.com/weibo?q=%23%E7%94%9F%E8%82%89%E4%B8%8D%E8%83%BD%E7%9B%B4%E6%8E%A5%E5%86%B2%E6%B4%97%E9%82%A3%E6%80%8E%E4%B9%88%E6%B4%97%23) `245.2K 🔥` `NEW`
1. [预计明年房贷贴息力度加大](https://s.weibo.com/weibo?q=%23%E9%A2%84%E8%AE%A1%E6%98%8E%E5%B9%B4%E6%88%BF%E8%B4%B7%E8%B4%B4%E6%81%AF%E5%8A%9B%E5%BA%A6%E5%8A%A0%E5%A4%A7%23) `245.1K 🔥` `NEW`
1. [谍报上不封顶](https://s.weibo.com/weibo?q=%23%E8%B0%8D%E6%8A%A5%E4%B8%8A%E4%B8%8D%E5%B0%81%E9%A1%B6%23) `245.1K 🔥` `NEW`
1. [娜扎冯佳晶的大恩人来了](https://s.weibo.com/weibo?q=%23%E5%A8%9C%E6%89%8E%E5%86%AF%E4%BD%B3%E6%99%B6%E7%9A%84%E5%A4%A7%E6%81%A9%E4%BA%BA%E6%9D%A5%E4%BA%86%23) `245.1K 🔥` `NEW`
1. [以色列新总理的儿子侄子外甥均阵亡](https://s.weibo.com/weibo?q=%23%E4%BB%A5%E8%89%B2%E5%88%97%E6%96%B0%E6%80%BB%E7%90%86%E7%9A%84%E5%84%BF%E5%AD%90%E4%BE%84%E5%AD%90%E5%A4%96%E7%94%A5%E5%9D%87%E9%98%B5%E4%BA%A1%23) `245.0K 🔥` `NEW`
1. [特朗普提议严重暴力少年判终身监禁](https://s.weibo.com/weibo?q=%23%E7%89%B9%E6%9C%97%E6%99%AE%E6%8F%90%E8%AE%AE%E4%B8%A5%E9%87%8D%E6%9A%B4%E5%8A%9B%E5%B0%91%E5%B9%B4%E5%88%A4%E7%BB%88%E8%BA%AB%E7%9B%91%E7%A6%81%23) `244.9K 🔥` `NEW`
1. [被报道后镇政府4小时还清44万欠款](https://s.weibo.com/weibo?q=%23%E8%A2%AB%E6%8A%A5%E9%81%93%E5%90%8E%E9%95%87%E6%94%BF%E5%BA%9C4%E5%B0%8F%E6%97%B6%E8%BF%98%E6%B8%8544%E4%B8%87%E6%AC%A0%E6%AC%BE%23) `244.9K 🔥` `NEW`
1. [IU清空ins帖子删除头像](https://s.weibo.com/weibo?q=%23IU%E6%B8%85%E7%A9%BAins%E5%B8%96%E5%AD%90%E5%88%A0%E9%99%A4%E5%A4%B4%E5%83%8F%23) `244.8K 🔥` `NEW`
1. [适当提高退休人员基本养老金](https://s.weibo.com/weibo?q=%23%E9%80%82%E5%BD%93%E6%8F%90%E9%AB%98%E9%80%80%E4%BC%91%E4%BA%BA%E5%91%98%E5%9F%BA%E6%9C%AC%E5%85%BB%E8%80%81%E9%87%91%23) `244.8K 🔥` `NEW`
1. [孟子义从九月不吃猪肉两年没碰牛肉](https://s.weibo.com/weibo?q=%23%E5%AD%9F%E5%AD%90%E4%B9%89%E4%BB%8E%E4%B9%9D%E6%9C%88%E4%B8%8D%E5%90%83%E7%8C%AA%E8%82%89%E4%B8%A4%E5%B9%B4%E6%B2%A1%E7%A2%B0%E7%89%9B%E8%82%89%23) `244.7K 🔥` `NEW`
1. [叶舒华回怼网友](https://s.weibo.com/weibo?q=%23%E5%8F%B6%E8%88%92%E5%8D%8E%E5%9B%9E%E6%80%BC%E7%BD%91%E5%8F%8B%23) `244.7K 🔥` `NEW`
1. [LGD告了白小纯粉丝](https://s.weibo.com/weibo?q=%23LGD%E5%91%8A%E4%BA%86%E7%99%BD%E5%B0%8F%E7%BA%AF%E7%B2%89%E4%B8%9D%23) `244.6K 🔥` `NEW`
1. [厉娜始终认为是许飞推开了自己](https://s.weibo.com/weibo?q=%23%E5%8E%89%E5%A8%9C%E5%A7%8B%E7%BB%88%E8%AE%A4%E4%B8%BA%E6%98%AF%E8%AE%B8%E9%A3%9E%E6%8E%A8%E5%BC%80%E4%BA%86%E8%87%AA%E5%B7%B1%23) `244.5K 🔥` `NEW`
1. [大量印度人排队申请中国签证原因](https://s.weibo.com/weibo?q=%23%E5%A4%A7%E9%87%8F%E5%8D%B0%E5%BA%A6%E4%BA%BA%E6%8E%92%E9%98%9F%E7%94%B3%E8%AF%B7%E4%B8%AD%E5%9B%BD%E7%AD%BE%E8%AF%81%E5%8E%9F%E5%9B%A0%23) `244.5K 🔥` `NEW`
1. [熬夜对内分泌的破坏是毁灭性的](https://s.weibo.com/weibo?q=%23%E7%86%AC%E5%A4%9C%E5%AF%B9%E5%86%85%E5%88%86%E6%B3%8C%E7%9A%84%E7%A0%B4%E5%9D%8F%E6%98%AF%E6%AF%81%E7%81%AD%E6%80%A7%E7%9A%84%23) `244.4K 🔥` `NEW`
1. [任达华晒孙颖莎陈幸同入场](https://s.weibo.com/weibo?q=%23%E4%BB%BB%E8%BE%BE%E5%8D%8E%E6%99%92%E5%AD%99%E9%A2%96%E8%8E%8E%E9%99%88%E5%B9%B8%E5%90%8C%E5%85%A5%E5%9C%BA%23) `244.4K 🔥` `NEW`
1. [汪苏泷说章若楠和李现不一样](https://s.weibo.com/weibo?q=%23%E6%B1%AA%E8%8B%8F%E6%B3%B7%E8%AF%B4%E7%AB%A0%E8%8B%A5%E6%A5%A0%E5%92%8C%E6%9D%8E%E7%8E%B0%E4%B8%8D%E4%B8%80%E6%A0%B7%23) `244.3K 🔥` `NEW`
1. [奥巴马夫妇曾15次为弗洛伊德发声](https://s.weibo.com/weibo?q=%23%E5%A5%A5%E5%B7%B4%E9%A9%AC%E5%A4%AB%E5%A6%87%E6%9B%BE15%E6%AC%A1%E4%B8%BA%E5%BC%97%E6%B4%9B%E4%BC%8A%E5%BE%B7%E5%8F%91%E5%A3%B0%23) `244.3K 🔥` `NEW`
1. [PEL](https://s.weibo.com/weibo?q=%23PEL%23) `244.2K 🔥` `NEW`
1. [艾森科特宣誓就任以色列总理](https://s.weibo.com/weibo?q=%23%E8%89%BE%E6%A3%AE%E7%A7%91%E7%89%B9%E5%AE%A3%E8%AA%93%E5%B0%B1%E4%BB%BB%E4%BB%A5%E8%89%B2%E5%88%97%E6%80%BB%E7%90%86%23) `244.2K 🔥` `NEW`
1. [云初令男女主现状](https://s.weibo.com/weibo?q=%23%E4%BA%91%E5%88%9D%E4%BB%A4%E7%94%B7%E5%A5%B3%E4%B8%BB%E7%8E%B0%E7%8A%B6%23) `244.1K 🔥` `NEW`
1. [甲亢哥为了踹倒机器人累惨了](https://s.weibo.com/weibo?q=%23%E7%94%B2%E4%BA%A2%E5%93%A5%E4%B8%BA%E4%BA%86%E8%B8%B9%E5%80%92%E6%9C%BA%E5%99%A8%E4%BA%BA%E7%B4%AF%E6%83%A8%E4%BA%86%23) `244.0K 🔥` `NEW`
1. [王牌对王牌](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E7%89%8C%E5%AF%B9%E7%8E%8B%E7%89%8C%23) `244.0K 🔥` `NEW`

Updated at 2026-12-11 09:30:57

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
