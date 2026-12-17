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

1. [圆明园出现罕见冰蝴蝶景观](https://s.weibo.com/weibo?q=%23%E5%9C%86%E6%98%8E%E5%9B%AD%E5%87%BA%E7%8E%B0%E7%BD%95%E8%A7%81%E5%86%B0%E8%9D%B4%E8%9D%B6%E6%99%AF%E8%A7%82%23) `1.2M 🔥` `NEW`
1. [明年AI带来的冲击感将是今年十倍](https://s.weibo.com/weibo?q=%23%E6%98%8E%E5%B9%B4AI%E5%B8%A6%E6%9D%A5%E7%9A%84%E5%86%B2%E5%87%BB%E6%84%9F%E5%B0%86%E6%98%AF%E4%BB%8A%E5%B9%B4%E5%8D%81%E5%80%8D%23) `814.9K 🔥` `NEW`
1. [极氪009光辉顶流云集](https://s.weibo.com/weibo?q=%23%E6%9E%81%E6%B0%AA009%E5%85%89%E8%BE%89%E9%A1%B6%E6%B5%81%E4%BA%91%E9%9B%86%23) `254.9K 🔥` `NEW`
1. [聊斋五个人头咬炸弹同归于尽](https://s.weibo.com/weibo?q=%23%E8%81%8A%E6%96%8B%E4%BA%94%E4%B8%AA%E4%BA%BA%E5%A4%B4%E5%92%AC%E7%82%B8%E5%BC%B9%E5%90%8C%E5%BD%92%E4%BA%8E%E5%B0%BD%23) `254.7K 🔥` `NEW`
1. [外卖员称想趁雨雪天多挣点钱](https://s.weibo.com/weibo?q=%23%E5%A4%96%E5%8D%96%E5%91%98%E7%A7%B0%E6%83%B3%E8%B6%81%E9%9B%A8%E9%9B%AA%E5%A4%A9%E5%A4%9A%E6%8C%A3%E7%82%B9%E9%92%B1%23) `252.4K 🔥` `NEW`
1. [董璇说是于正找小酒窝演白鹿小时候](https://s.weibo.com/weibo?q=%23%E8%91%A3%E7%92%87%E8%AF%B4%E6%98%AF%E4%BA%8E%E6%AD%A3%E6%89%BE%E5%B0%8F%E9%85%92%E7%AA%9D%E6%BC%94%E7%99%BD%E9%B9%BF%E5%B0%8F%E6%97%B6%E5%80%99%23) `250.8K 🔥` `NEW`
1. [5岁孩子疑因流感引发心肌炎去世](https://s.weibo.com/weibo?q=%235%E5%B2%81%E5%AD%A9%E5%AD%90%E7%96%91%E5%9B%A0%E6%B5%81%E6%84%9F%E5%BC%95%E5%8F%91%E5%BF%83%E8%82%8C%E7%82%8E%E5%8E%BB%E4%B8%96%23) `248.7K 🔥` `NEW`
1. [刘诗诗因行程冲突缺席星光大赏](https://s.weibo.com/weibo?q=%23%E5%88%98%E8%AF%97%E8%AF%97%E5%9B%A0%E8%A1%8C%E7%A8%8B%E5%86%B2%E7%AA%81%E7%BC%BA%E5%B8%AD%E6%98%9F%E5%85%89%E5%A4%A7%E8%B5%8F%23) `247.1K 🔥` `NEW`
1. [年度精品国剧](https://s.weibo.com/weibo?q=%23%E5%B9%B4%E5%BA%A6%E7%B2%BE%E5%93%81%E5%9B%BD%E5%89%A7%23) `223.9K 🔥` `NEW`
1. [张家齐首次澄清搬家原因](https://s.weibo.com/weibo?q=%23%E5%BC%A0%E5%AE%B6%E9%BD%90%E9%A6%96%E6%AC%A1%E6%BE%84%E6%B8%85%E6%90%AC%E5%AE%B6%E5%8E%9F%E5%9B%A0%23) `156.5K 🔥` `NEW`
1. [印度公布军用人形机器人](https://s.weibo.com/weibo?q=%23%E5%8D%B0%E5%BA%A6%E5%85%AC%E5%B8%83%E5%86%9B%E7%94%A8%E4%BA%BA%E5%BD%A2%E6%9C%BA%E5%99%A8%E4%BA%BA%23) `156.5K 🔥` `NEW`
1. [费城半导体指数涨近6%](https://s.weibo.com/weibo?q=%23%E8%B4%B9%E5%9F%8E%E5%8D%8A%E5%AF%BC%E4%BD%93%E6%8C%87%E6%95%B0%E6%B6%A8%E8%BF%916%25%23) `153.7K 🔥` `NEW`
1. [男子买冰柜多付10800元被拉黑](https://s.weibo.com/weibo?q=%23%E7%94%B7%E5%AD%90%E4%B9%B0%E5%86%B0%E6%9F%9C%E5%A4%9A%E4%BB%9810800%E5%85%83%E8%A2%AB%E6%8B%89%E9%BB%91%23) `119.4K 🔥` `NEW`
1. [利物浦4比2伯恩茅斯](https://s.weibo.com/weibo?q=%23%E5%88%A9%E7%89%A9%E6%B5%A64%E6%AF%942%E4%BC%AF%E6%81%A9%E8%8C%85%E6%96%AF%23) `108.6K 🔥` `NEW`
1. [许晋亨有多爱李嘉欣](https://s.weibo.com/weibo?q=%23%E8%AE%B8%E6%99%8B%E4%BA%A8%E6%9C%89%E5%A4%9A%E7%88%B1%E6%9D%8E%E5%98%89%E6%AC%A3%23) `108.6K 🔥` `NEW`
1. [李雪琴张月的身形](https://s.weibo.com/weibo?q=%23%E6%9D%8E%E9%9B%AA%E7%90%B4%E5%BC%A0%E6%9C%88%E7%9A%84%E8%BA%AB%E5%BD%A2%23) `96.4K 🔥` `NEW`
1. [女子带狗吃自助火锅店长劝阻未果](https://s.weibo.com/weibo?q=%23%E5%A5%B3%E5%AD%90%E5%B8%A6%E7%8B%97%E5%90%83%E8%87%AA%E5%8A%A9%E7%81%AB%E9%94%85%E5%BA%97%E9%95%BF%E5%8A%9D%E9%98%BB%E6%9C%AA%E6%9E%9C%23) `96.1K 🔥` `NEW`
1. [青稚美谈](https://s.weibo.com/weibo?q=%23%E9%9D%92%E7%A8%9A%E7%BE%8E%E8%B0%88%23) `95.5K 🔥` `NEW`
1. [复联5 神君杜姆](https://s.weibo.com/weibo?q=%23%E5%A4%8D%E8%81%945%20%E7%A5%9E%E5%90%9B%E6%9D%9C%E5%A7%86%23) `93.8K 🔥` `NEW`
1. [娜然现在的黑头发都是染的](https://s.weibo.com/weibo?q=%23%E5%A8%9C%E7%84%B6%E7%8E%B0%E5%9C%A8%E7%9A%84%E9%BB%91%E5%A4%B4%E5%8F%91%E9%83%BD%E6%98%AF%E6%9F%93%E7%9A%84%23) `93.1K 🔥` `NEW`
1. [赵丽颖嘉人的关系](https://s.weibo.com/weibo?q=%23%E8%B5%B5%E4%B8%BD%E9%A2%96%E5%98%89%E4%BA%BA%E7%9A%84%E5%85%B3%E7%B3%BB%23) `88.9K 🔥` `NEW`
1. [中国首次迈入极高人类发展水平](https://s.weibo.com/weibo?q=%23%E4%B8%AD%E5%9B%BD%E9%A6%96%E6%AC%A1%E8%BF%88%E5%85%A5%E6%9E%81%E9%AB%98%E4%BA%BA%E7%B1%BB%E5%8F%91%E5%B1%95%E6%B0%B4%E5%B9%B3%23) `80.6K 🔥` `NEW`
1. [王鹤润获奖感谢了任嘉伦](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E9%B9%A4%E6%B6%A6%E8%8E%B7%E5%A5%96%E6%84%9F%E8%B0%A2%E4%BA%86%E4%BB%BB%E5%98%89%E4%BC%A6%23) `80.6K 🔥` `NEW`
1. [郭宇欣获奖发言感谢刘敏涛](https://s.weibo.com/weibo?q=%23%E9%83%AD%E5%AE%87%E6%AC%A3%E8%8E%B7%E5%A5%96%E5%8F%91%E8%A8%80%E6%84%9F%E8%B0%A2%E5%88%98%E6%95%8F%E6%B6%9B%23) `72.3K 🔥` `NEW`
1. [夏之光说出了演员们的心声](https://s.weibo.com/weibo?q=%23%E5%A4%8F%E4%B9%8B%E5%85%89%E8%AF%B4%E5%87%BA%E4%BA%86%E6%BC%94%E5%91%98%E4%BB%AC%E7%9A%84%E5%BF%83%E5%A3%B0%23) `71.4K 🔥` `NEW`
1. [任嘉伦这段发言的台词功底](https://s.weibo.com/weibo?q=%23%E4%BB%BB%E5%98%89%E4%BC%A6%E8%BF%99%E6%AE%B5%E5%8F%91%E8%A8%80%E7%9A%84%E5%8F%B0%E8%AF%8D%E5%8A%9F%E5%BA%95%23) `71.2K 🔥` `NEW`
1. [合肥高架桥积雪直播在线5000人](https://s.weibo.com/weibo?q=%23%E5%90%88%E8%82%A5%E9%AB%98%E6%9E%B6%E6%A1%A5%E7%A7%AF%E9%9B%AA%E7%9B%B4%E6%92%AD%E5%9C%A8%E7%BA%BF5000%E4%BA%BA%23) `66.4K 🔥` `NEW`
1. [AI抗癌药研发或迎3年突破](https://s.weibo.com/weibo?q=%23AI%E6%8A%97%E7%99%8C%E8%8D%AF%E7%A0%94%E5%8F%91%E6%88%96%E8%BF%8E3%E5%B9%B4%E7%AA%81%E7%A0%B4%23) `66.2K 🔥` `NEW`
1. [两场峰会中国主张如一](https://s.weibo.com/weibo?q=%23%E4%B8%A4%E5%9C%BA%E5%B3%B0%E4%BC%9A%E4%B8%AD%E5%9B%BD%E4%B8%BB%E5%BC%A0%E5%A6%82%E4%B8%80%23) `675.0K 🔥` `+336%`
1. [高市早苗被35分钟日美会谈泼冷水](https://s.weibo.com/weibo?q=%23%E9%AB%98%E5%B8%82%E6%97%A9%E8%8B%97%E8%A2%AB35%E5%88%86%E9%92%9F%E6%97%A5%E7%BE%8E%E4%BC%9A%E8%B0%88%E6%B3%BC%E5%86%B7%E6%B0%B4%23) `514.4K 🔥` `+690%`
1. [民航局回应充电宝新规](https://s.weibo.com/weibo?q=%23%E6%B0%91%E8%88%AA%E5%B1%80%E5%9B%9E%E5%BA%94%E5%85%85%E7%94%B5%E5%AE%9D%E6%96%B0%E8%A7%84%23) `275.1K 🔥` `+115%`
1. [复联5 滥用死亡](https://s.weibo.com/weibo?q=%23%E5%A4%8D%E8%81%945%20%E6%BB%A5%E7%94%A8%E6%AD%BB%E4%BA%A1%23) `255.0K 🔥` `+70%`
1. [甲亢哥弟弟沉迷中式零食吃不停](https://s.weibo.com/weibo?q=%23%E7%94%B2%E4%BA%A2%E5%93%A5%E5%BC%9F%E5%BC%9F%E6%B2%89%E8%BF%B7%E4%B8%AD%E5%BC%8F%E9%9B%B6%E9%A3%9F%E5%90%83%E4%B8%8D%E5%81%9C%23) `253.6K 🔥` `+151%`
1. [女子带狗吃自助火锅门店永久关停](https://s.weibo.com/weibo?q=%23%E5%A5%B3%E5%AD%90%E5%B8%A6%E7%8B%97%E5%90%83%E8%87%AA%E5%8A%A9%E7%81%AB%E9%94%85%E9%97%A8%E5%BA%97%E6%B0%B8%E4%B9%85%E5%85%B3%E5%81%9C%23) `250.0K 🔥` `+96%`
1. [向太透露霍启山娜然婚礼有几千人去](https://s.weibo.com/weibo?q=%23%E5%90%91%E5%A4%AA%E9%80%8F%E9%9C%B2%E9%9C%8D%E5%90%AF%E5%B1%B1%E5%A8%9C%E7%84%B6%E5%A9%9A%E7%A4%BC%E6%9C%89%E5%87%A0%E5%8D%83%E4%BA%BA%E5%8E%BB%23) `247.4K 🔥` `+217%`
1. [33svan回应](https://s.weibo.com/weibo?q=%2333svan%E5%9B%9E%E5%BA%94%23) `215.9K 🔥` `+69%`
1. [李雪琴脸没什么变化只有身体瘦了](https://s.weibo.com/weibo?q=%23%E6%9D%8E%E9%9B%AA%E7%90%B4%E8%84%B8%E6%B2%A1%E4%BB%80%E4%B9%88%E5%8F%98%E5%8C%96%E5%8F%AA%E6%9C%89%E8%BA%AB%E4%BD%93%E7%98%A6%E4%BA%86%23) `202.0K 🔥` `+57%`
1. [3纯](https://s.weibo.com/weibo?q=%233%E7%BA%AF%23) `164.0K 🔥` `+32%`
1. [手握5部以上爆剧的演员](https://s.weibo.com/weibo?q=%23%E6%89%8B%E6%8F%A15%E9%83%A8%E4%BB%A5%E4%B8%8A%E7%88%86%E5%89%A7%E7%9A%84%E6%BC%94%E5%91%98%23) `156.3K 🔥` `+65%`
1. [看似在控糖实则巨升糖的食物](https://s.weibo.com/weibo?q=%23%E7%9C%8B%E4%BC%BC%E5%9C%A8%E6%8E%A7%E7%B3%96%E5%AE%9E%E5%88%99%E5%B7%A8%E5%8D%87%E7%B3%96%E7%9A%84%E9%A3%9F%E7%89%A9%23) `156.0K 🔥` `+65%`
1. [章莹颖父母仍在小红书直播带货](https://s.weibo.com/weibo?q=%23%E7%AB%A0%E8%8E%B9%E9%A2%96%E7%88%B6%E6%AF%8D%E4%BB%8D%E5%9C%A8%E5%B0%8F%E7%BA%A2%E4%B9%A6%E7%9B%B4%E6%92%AD%E5%B8%A6%E8%B4%A7%23) `155.8K 🔥` `+65%`
1. [博主晒百万捐款截图实际捐一毛](https://s.weibo.com/weibo?q=%23%E5%8D%9A%E4%B8%BB%E6%99%92%E7%99%BE%E4%B8%87%E6%8D%90%E6%AC%BE%E6%88%AA%E5%9B%BE%E5%AE%9E%E9%99%85%E6%8D%90%E4%B8%80%E6%AF%9B%23) `155.8K 🔥` `+22%`
1. [青稚被夺取淘汰次数最多](https://s.weibo.com/weibo?q=%23%E9%9D%92%E7%A8%9A%E8%A2%AB%E5%A4%BA%E5%8F%96%E6%B7%98%E6%B1%B0%E6%AC%A1%E6%95%B0%E6%9C%80%E5%A4%9A%23) `155.2K 🔥` `+71%`
1. [脂肪肝发展到肝癌只有4步](https://s.weibo.com/weibo?q=%23%E8%84%82%E8%82%AA%E8%82%9D%E5%8F%91%E5%B1%95%E5%88%B0%E8%82%9D%E7%99%8C%E5%8F%AA%E6%9C%894%E6%AD%A5%23) `151.7K 🔥` `+121%`
1. [45岁前患脂肪肝的人多年后患癌风险更高](https://s.weibo.com/weibo?q=%2345%E5%B2%81%E5%89%8D%E6%82%A3%E8%84%82%E8%82%AA%E8%82%9D%E7%9A%84%E4%BA%BA%E5%A4%9A%E5%B9%B4%E5%90%8E%E6%82%A3%E7%99%8C%E9%A3%8E%E9%99%A9%E6%9B%B4%E9%AB%98%23) `111.6K 🔥` `+71%`
1. [王一博已续签乐华独家经纪合约](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E4%B8%80%E5%8D%9A%E5%B7%B2%E7%BB%AD%E7%AD%BE%E4%B9%90%E5%8D%8E%E7%8B%AC%E5%AE%B6%E7%BB%8F%E7%BA%AA%E5%90%88%E7%BA%A6%23) `108.0K 🔥` `+66%`
1. [父母用孩子身份证买一等座自己坐](https://s.weibo.com/weibo?q=%23%E7%88%B6%E6%AF%8D%E7%94%A8%E5%AD%A9%E5%AD%90%E8%BA%AB%E4%BB%BD%E8%AF%81%E4%B9%B0%E4%B8%80%E7%AD%89%E5%BA%A7%E8%87%AA%E5%B7%B1%E5%9D%90%23) `101.8K 🔥` `+21%`
1. [关晓彤被李佳琦的狗震惊了](https://s.weibo.com/weibo?q=%23%E5%85%B3%E6%99%93%E5%BD%A4%E8%A2%AB%E6%9D%8E%E4%BD%B3%E7%90%A6%E7%9A%84%E7%8B%97%E9%9C%87%E6%83%8A%E4%BA%86%23) `80.4K 🔥` `-41%`
1. [白小纯咚咚最后一把连追14分](https://s.weibo.com/weibo?q=%23%E7%99%BD%E5%B0%8F%E7%BA%AF%E5%92%9A%E5%92%9A%E6%9C%80%E5%90%8E%E4%B8%80%E6%8A%8A%E8%BF%9E%E8%BF%BD14%E5%88%86%23) `73.0K 🔥` `-43%`
1. [复仇者联盟5真是塑料感满满](https://s.weibo.com/weibo?q=%23%E5%A4%8D%E4%BB%87%E8%80%85%E8%81%94%E7%9B%9F5%E7%9C%9F%E6%98%AF%E5%A1%91%E6%96%99%E6%84%9F%E6%BB%A1%E6%BB%A1%23) `67.7K 🔥` `-47%`
1. [Suk回应TEC无缘刺激杯决赛](https://s.weibo.com/weibo?q=%23Suk%E5%9B%9E%E5%BA%94TEC%E6%97%A0%E7%BC%98%E5%88%BA%E6%BF%80%E6%9D%AF%E5%86%B3%E8%B5%9B%23) `67.1K 🔥` `-58%`

Updated at 2026-12-17 08:22:18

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
