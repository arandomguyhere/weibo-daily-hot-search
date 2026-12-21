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

1. [女子买18pm被强卖配件当场摔新机](https://s.weibo.com/weibo?q=%23%E5%A5%B3%E5%AD%90%E4%B9%B018pm%E8%A2%AB%E5%BC%BA%E5%8D%96%E9%85%8D%E4%BB%B6%E5%BD%93%E5%9C%BA%E6%91%94%E6%96%B0%E6%9C%BA%23) `1.3M 🔥` `NEW`
1. [AG领域风波不能一罚了之](https://s.weibo.com/weibo?q=%23AG%E9%A2%86%E5%9F%9F%E9%A3%8E%E6%B3%A2%E4%B8%8D%E8%83%BD%E4%B8%80%E7%BD%9A%E4%BA%86%E4%B9%8B%23) `1.1M 🔥` `NEW`
1. [致敬冰天雪地中的温暖守护](https://s.weibo.com/weibo?q=%23%E8%87%B4%E6%95%AC%E5%86%B0%E5%A4%A9%E9%9B%AA%E5%9C%B0%E4%B8%AD%E7%9A%84%E6%B8%A9%E6%9A%96%E5%AE%88%E6%8A%A4%23) `798.2K 🔥` `NEW`
1. [找对象千万不能找岁数大的](https://s.weibo.com/weibo?q=%23%E6%89%BE%E5%AF%B9%E8%B1%A1%E5%8D%83%E4%B8%87%E4%B8%8D%E8%83%BD%E6%89%BE%E5%B2%81%E6%95%B0%E5%A4%A7%E7%9A%84%23) `792.2K 🔥` `NEW`
1. [王楚然座位从第六排到第一排](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E6%A5%9A%E7%84%B6%E5%BA%A7%E4%BD%8D%E4%BB%8E%E7%AC%AC%E5%85%AD%E6%8E%92%E5%88%B0%E7%AC%AC%E4%B8%80%E6%8E%92%23) `790.6K 🔥` `NEW`
1. [孙浩曝胡歌随身携带除颤仪](https://s.weibo.com/weibo?q=%23%E5%AD%99%E6%B5%A9%E6%9B%9D%E8%83%A1%E6%AD%8C%E9%9A%8F%E8%BA%AB%E6%90%BA%E5%B8%A6%E9%99%A4%E9%A2%A4%E4%BB%AA%23) `752.3K 🔥` `NEW`
1. [香港缤纷冬日巡礼](https://s.weibo.com/weibo?q=%23%E9%A6%99%E6%B8%AF%E7%BC%A4%E7%BA%B7%E5%86%AC%E6%97%A5%E5%B7%A1%E7%A4%BC%23) `596.7K 🔥` `NEW`
1. [发1.8亿老板辞退嫌母丑员工](https://s.weibo.com/weibo?q=%23%E5%8F%911.8%E4%BA%BF%E8%80%81%E6%9D%BF%E8%BE%9E%E9%80%80%E5%AB%8C%E6%AF%8D%E4%B8%91%E5%91%98%E5%B7%A5%23) `544.8K 🔥` `NEW`
1. [这哥们娶个戏精又生个戏精](https://s.weibo.com/weibo?q=%23%E8%BF%99%E5%93%A5%E4%BB%AC%E5%A8%B6%E4%B8%AA%E6%88%8F%E7%B2%BE%E5%8F%88%E7%94%9F%E4%B8%AA%E6%88%8F%E7%B2%BE%23) `373.5K 🔥` `NEW`
1. [立春除夕春节三连下次在2084年](https://s.weibo.com/weibo?q=%23%E7%AB%8B%E6%98%A5%E9%99%A4%E5%A4%95%E6%98%A5%E8%8A%82%E4%B8%89%E8%BF%9E%E4%B8%8B%E6%AC%A1%E5%9C%A82084%E5%B9%B4%23) `370.3K 🔥` `NEW`
1. [湖南卫视跨年第四波阵容](https://s.weibo.com/weibo?q=%23%E6%B9%96%E5%8D%97%E5%8D%AB%E8%A7%86%E8%B7%A8%E5%B9%B4%E7%AC%AC%E5%9B%9B%E6%B3%A2%E9%98%B5%E5%AE%B9%23) `315.1K 🔥` `NEW`
1. [上海打车新规下的司机与乘客](https://s.weibo.com/weibo?q=%23%E4%B8%8A%E6%B5%B7%E6%89%93%E8%BD%A6%E6%96%B0%E8%A7%84%E4%B8%8B%E7%9A%84%E5%8F%B8%E6%9C%BA%E4%B8%8E%E4%B9%98%E5%AE%A2%23) `310.3K 🔥` `NEW`
1. [多个头部吃播被禁言](https://s.weibo.com/weibo?q=%23%E5%A4%9A%E4%B8%AA%E5%A4%B4%E9%83%A8%E5%90%83%E6%92%AD%E8%A2%AB%E7%A6%81%E8%A8%80%23) `303.3K 🔥` `NEW`
1. [五个上海人却无法成为朋友](https://s.weibo.com/weibo?q=%23%E4%BA%94%E4%B8%AA%E4%B8%8A%E6%B5%B7%E4%BA%BA%E5%8D%B4%E6%97%A0%E6%B3%95%E6%88%90%E4%B8%BA%E6%9C%8B%E5%8F%8B%23) `299.7K 🔥` `NEW`
1. [周佑凌回应和前女友传闻](https://s.weibo.com/weibo?q=%23%E5%91%A8%E4%BD%91%E5%87%8C%E5%9B%9E%E5%BA%94%E5%92%8C%E5%89%8D%E5%A5%B3%E5%8F%8B%E4%BC%A0%E9%97%BB%23) `298.9K 🔥` `NEW`
1. [GPT6.3提效后我被毕业了](https://s.weibo.com/weibo?q=%23GPT6.3%E6%8F%90%E6%95%88%E5%90%8E%E6%88%91%E8%A2%AB%E6%AF%95%E4%B8%9A%E4%BA%86%23) `279.3K 🔥` `NEW`
1. [DYG合影价格](https://s.weibo.com/weibo?q=%23DYG%E5%90%88%E5%BD%B1%E4%BB%B7%E6%A0%BC%23) `277.4K 🔥` `NEW`
1. [DeepSeek包揽全球调用量前三](https://s.weibo.com/weibo?q=%23DeepSeek%E5%8C%85%E6%8F%BD%E5%85%A8%E7%90%83%E8%B0%83%E7%94%A8%E9%87%8F%E5%89%8D%E4%B8%89%23) `271.6K 🔥` `NEW`
1. [上海将整治臭车](https://s.weibo.com/weibo?q=%23%E4%B8%8A%E6%B5%B7%E5%B0%86%E6%95%B4%E6%B2%BB%E8%87%AD%E8%BD%A6%23) `267.7K 🔥` `NEW`
1. [以色列会失控吗](https://s.weibo.com/weibo?q=%23%E4%BB%A5%E8%89%B2%E5%88%97%E4%BC%9A%E5%A4%B1%E6%8E%A7%E5%90%97%23) `267.6K 🔥` `NEW`
1. [许飞反超十个勤天登顶明星榜](https://s.weibo.com/weibo?q=%23%E8%AE%B8%E9%A3%9E%E5%8F%8D%E8%B6%85%E5%8D%81%E4%B8%AA%E5%8B%A4%E5%A4%A9%E7%99%BB%E9%A1%B6%E6%98%8E%E6%98%9F%E6%A6%9C%23) `267.6K 🔥` `NEW`
1. [孙千防走光意识很强](https://s.weibo.com/weibo?q=%23%E5%AD%99%E5%8D%83%E9%98%B2%E8%B5%B0%E5%85%89%E6%84%8F%E8%AF%86%E5%BE%88%E5%BC%BA%23) `264.4K 🔥` `NEW`
1. [京沪专线的AI浓度太高了](https://s.weibo.com/weibo?q=%23%E4%BA%AC%E6%B2%AA%E4%B8%93%E7%BA%BF%E7%9A%84AI%E6%B5%93%E5%BA%A6%E5%A4%AA%E9%AB%98%E4%BA%86%23) `255.0K 🔥` `NEW`
1. [主角](https://s.weibo.com/weibo?q=%23%E4%B8%BB%E8%A7%92%23) `254.6K 🔥` `NEW`
1. [陶勇谈规培生干活是医生待遇是学生](https://s.weibo.com/weibo?q=%23%E9%99%B6%E5%8B%87%E8%B0%88%E8%A7%84%E5%9F%B9%E7%94%9F%E5%B9%B2%E6%B4%BB%E6%98%AF%E5%8C%BB%E7%94%9F%E5%BE%85%E9%81%87%E6%98%AF%E5%AD%A6%E7%94%9F%23) `251.5K 🔥` `NEW`
1. [上海网约车司机称不加5块钱不接](https://s.weibo.com/weibo?q=%23%E4%B8%8A%E6%B5%B7%E7%BD%91%E7%BA%A6%E8%BD%A6%E5%8F%B8%E6%9C%BA%E7%A7%B0%E4%B8%8D%E5%8A%A05%E5%9D%97%E9%92%B1%E4%B8%8D%E6%8E%A5%23) `248.2K 🔥` `NEW`
1. [章莹颖妈妈含泪提醒年轻人](https://s.weibo.com/weibo?q=%23%E7%AB%A0%E8%8E%B9%E9%A2%96%E5%A6%88%E5%A6%88%E5%90%AB%E6%B3%AA%E6%8F%90%E9%86%92%E5%B9%B4%E8%BD%BB%E4%BA%BA%23) `246.2K 🔥` `NEW`
1. [王楚钦2026年度单打外战胜率](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E6%A5%9A%E9%92%A62026%E5%B9%B4%E5%BA%A6%E5%8D%95%E6%89%93%E5%A4%96%E6%88%98%E8%83%9C%E7%8E%87%23) `244.3K 🔥` `NEW`
1. [多位艺人没绷住](https://s.weibo.com/weibo?q=%23%E5%A4%9A%E4%BD%8D%E8%89%BA%E4%BA%BA%E6%B2%A1%E7%BB%B7%E4%BD%8F%23) `241.9K 🔥` `NEW`
1. [大众安徽的新鹏友有点不一样](https://s.weibo.com/weibo?q=%23%E5%A4%A7%E4%BC%97%E5%AE%89%E5%BE%BD%E7%9A%84%E6%96%B0%E9%B9%8F%E5%8F%8B%E6%9C%89%E7%82%B9%E4%B8%8D%E4%B8%80%E6%A0%B7%23) `241.2K 🔥` `NEW`
1. [甲亢哥日本行遇冷](https://s.weibo.com/weibo?q=%23%E7%94%B2%E4%BA%A2%E5%93%A5%E6%97%A5%E6%9C%AC%E8%A1%8C%E9%81%87%E5%86%B7%23) `225.7K 🔥` `NEW`
1. [谭松韵让官摄拍了她和刘学义](https://s.weibo.com/weibo?q=%23%E8%B0%AD%E6%9D%BE%E9%9F%B5%E8%AE%A9%E5%AE%98%E6%91%84%E6%8B%8D%E4%BA%86%E5%A5%B9%E5%92%8C%E5%88%98%E5%AD%A6%E4%B9%89%23) `224.7K 🔥` `NEW`
1. [胡先煦李宛妲恋爱时间线](https://s.weibo.com/weibo?q=%23%E8%83%A1%E5%85%88%E7%85%A6%E6%9D%8E%E5%AE%9B%E5%A6%B2%E6%81%8B%E7%88%B1%E6%97%B6%E9%97%B4%E7%BA%BF%23) `222.4K 🔥` `NEW`
1. [为什么字节做大众产品这么牛](https://s.weibo.com/weibo?q=%23%E4%B8%BA%E4%BB%80%E4%B9%88%E5%AD%97%E8%8A%82%E5%81%9A%E5%A4%A7%E4%BC%97%E4%BA%A7%E5%93%81%E8%BF%99%E4%B9%88%E7%89%9B%23) `214.3K 🔥` `NEW`
1. [张凌赫走秀全场沸腾](https://s.weibo.com/weibo?q=%23%E5%BC%A0%E5%87%8C%E8%B5%AB%E8%B5%B0%E7%A7%80%E5%85%A8%E5%9C%BA%E6%B2%B8%E8%85%BE%23) `213.9K 🔥` `NEW`
1. [张萌否认介绍白小纯客串告别信](https://s.weibo.com/weibo?q=%23%E5%BC%A0%E8%90%8C%E5%90%A6%E8%AE%A4%E4%BB%8B%E7%BB%8D%E7%99%BD%E5%B0%8F%E7%BA%AF%E5%AE%A2%E4%B8%B2%E5%91%8A%E5%88%AB%E4%BF%A1%23) `212.9K 🔥` `NEW`
1. [湖南卫视跨晚舞台首个破百万](https://s.weibo.com/weibo?q=%23%E6%B9%96%E5%8D%97%E5%8D%AB%E8%A7%86%E8%B7%A8%E6%99%9A%E8%88%9E%E5%8F%B0%E9%A6%96%E4%B8%AA%E7%A0%B4%E7%99%BE%E4%B8%87%23) `204.9K 🔥` `NEW`
1. [时代少年团今年没有团体奖](https://s.weibo.com/weibo?q=%23%E6%97%B6%E4%BB%A3%E5%B0%91%E5%B9%B4%E5%9B%A2%E4%BB%8A%E5%B9%B4%E6%B2%A1%E6%9C%89%E5%9B%A2%E4%BD%93%E5%A5%96%23) `202.1K 🔥` `NEW`
1. [嫌母丑员工被辞退后下跪认错被拒](https://s.weibo.com/weibo?q=%23%E5%AB%8C%E6%AF%8D%E4%B8%91%E5%91%98%E5%B7%A5%E8%A2%AB%E8%BE%9E%E9%80%80%E5%90%8E%E4%B8%8B%E8%B7%AA%E8%AE%A4%E9%94%99%E8%A2%AB%E6%8B%92%23) `202.0K 🔥` `NEW`
1. [姐姐帮加名读书却被办成卖房过户](https://s.weibo.com/weibo?q=%23%E5%A7%90%E5%A7%90%E5%B8%AE%E5%8A%A0%E5%90%8D%E8%AF%BB%E4%B9%A6%E5%8D%B4%E8%A2%AB%E5%8A%9E%E6%88%90%E5%8D%96%E6%88%BF%E8%BF%87%E6%88%B7%23) `199.1K 🔥` `NEW`
1. [稳定从事5年以上的骑手不足10%](https://s.weibo.com/weibo?q=%23%E7%A8%B3%E5%AE%9A%E4%BB%8E%E4%BA%8B5%E5%B9%B4%E4%BB%A5%E4%B8%8A%E7%9A%84%E9%AA%91%E6%89%8B%E4%B8%8D%E8%B6%B310%25%23) `195.1K 🔥` `NEW`
1. [上海交通委回应清退几万辆网约车](https://s.weibo.com/weibo?q=%23%E4%B8%8A%E6%B5%B7%E4%BA%A4%E9%80%9A%E5%A7%94%E5%9B%9E%E5%BA%94%E6%B8%85%E9%80%80%E5%87%A0%E4%B8%87%E8%BE%86%E7%BD%91%E7%BA%A6%E8%BD%A6%23) `194.3K 🔥` `NEW`
1. [张凌赫林允大大方方的](https://s.weibo.com/weibo?q=%23%E5%BC%A0%E5%87%8C%E8%B5%AB%E6%9E%97%E5%85%81%E5%A4%A7%E5%A4%A7%E6%96%B9%E6%96%B9%E7%9A%84%23) `190.8K 🔥` `NEW`
1. [蒙淇淇为关晓彤发声](https://s.weibo.com/weibo?q=%23%E8%92%99%E6%B7%87%E6%B7%87%E4%B8%BA%E5%85%B3%E6%99%93%E5%BD%A4%E5%8F%91%E5%A3%B0%23) `187.7K 🔥` `NEW`
1. [AG领域事件处罚该看事实还是情绪](https://s.weibo.com/weibo?q=%23AG%E9%A2%86%E5%9F%9F%E4%BA%8B%E4%BB%B6%E5%A4%84%E7%BD%9A%E8%AF%A5%E7%9C%8B%E4%BA%8B%E5%AE%9E%E8%BF%98%E6%98%AF%E6%83%85%E7%BB%AA%23) `184.6K 🔥` `NEW`
1. [东方卫视今年跨年又赢麻了](https://s.weibo.com/weibo?q=%23%E4%B8%9C%E6%96%B9%E5%8D%AB%E8%A7%86%E4%BB%8A%E5%B9%B4%E8%B7%A8%E5%B9%B4%E5%8F%88%E8%B5%A2%E9%BA%BB%E4%BA%86%23) `178.8K 🔥` `NEW`
1. [虞书欣小兰花一半青涩一半纯真](https://s.weibo.com/weibo?q=%23%E8%99%9E%E4%B9%A6%E6%AC%A3%E5%B0%8F%E5%85%B0%E8%8A%B1%E4%B8%80%E5%8D%8A%E9%9D%92%E6%B6%A9%E4%B8%80%E5%8D%8A%E7%BA%AF%E7%9C%9F%23) `169.9K 🔥` `NEW`
1. [喜人版叮铃铃来了](https://s.weibo.com/weibo?q=%23%E5%96%9C%E4%BA%BA%E7%89%88%E5%8F%AE%E9%93%83%E9%93%83%E6%9D%A5%E4%BA%86%23) `159.9K 🔥` `NEW`
1. [宫百万主人成立公司](https://s.weibo.com/weibo?q=%23%E5%AE%AB%E7%99%BE%E4%B8%87%E4%B8%BB%E4%BA%BA%E6%88%90%E7%AB%8B%E5%85%AC%E5%8F%B8%23) `159.6K 🔥` `NEW`
1. [下载京东JoyAI APP送你去跨晚第一排](https://s.weibo.com/weibo?q=%23%E4%B8%8B%E8%BD%BD%E4%BA%AC%E4%B8%9CJoyAI%20APP%E9%80%81%E4%BD%A0%E5%8E%BB%E8%B7%A8%E6%99%9A%E7%AC%AC%E4%B8%80%E6%8E%92%23) `796.1K 🔥` `+479%`
1. [胡先煦李宛妲是圈内公开了吧](https://s.weibo.com/weibo?q=%23%E8%83%A1%E5%85%88%E7%85%A6%E6%9D%8E%E5%AE%9B%E5%A6%B2%E6%98%AF%E5%9C%88%E5%86%85%E5%85%AC%E5%BC%80%E4%BA%86%E5%90%A7%23) `314.8K 🔥`

Updated at 2026-12-21 15:05:28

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
