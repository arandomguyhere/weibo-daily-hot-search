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

1. [京东上线追觅清仓专题页](https://s.weibo.com/weibo?q=%23%E4%BA%AC%E4%B8%9C%E4%B8%8A%E7%BA%BF%E8%BF%BD%E8%A7%85%E6%B8%85%E4%BB%93%E4%B8%93%E9%A2%98%E9%A1%B5%23) `1.1M 🔥` `NEW`
1. [NBA第31支球队落户拉斯维加斯](https://s.weibo.com/weibo?q=%23NBA%E7%AC%AC31%E6%94%AF%E7%90%83%E9%98%9F%E8%90%BD%E6%88%B7%E6%8B%89%E6%96%AF%E7%BB%B4%E5%8A%A0%E6%96%AF%23) `817.2K 🔥` `NEW`
1. [数说2026年身边新变化](https://s.weibo.com/weibo?q=%23%E6%95%B0%E8%AF%B42026%E5%B9%B4%E8%BA%AB%E8%BE%B9%E6%96%B0%E5%8F%98%E5%8C%96%23) `649.7K 🔥` `NEW`
1. [钦文Go千问Go](https://s.weibo.com/weibo?q=%23%E9%92%A6%E6%96%87Go%E5%8D%83%E9%97%AEGo%23) `599.3K 🔥` `NEW`
1. [原来断掉的腿是这样接回去的](https://s.weibo.com/weibo?q=%23%E5%8E%9F%E6%9D%A5%E6%96%AD%E6%8E%89%E7%9A%84%E8%85%BF%E6%98%AF%E8%BF%99%E6%A0%B7%E6%8E%A5%E5%9B%9E%E5%8E%BB%E7%9A%84%23) `549.0K 🔥` `NEW`
1. [马拉多纳死亡案6名医护获刑](https://s.weibo.com/weibo?q=%23%E9%A9%AC%E6%8B%89%E5%A4%9A%E7%BA%B3%E6%AD%BB%E4%BA%A1%E6%A1%886%E5%90%8D%E5%8C%BB%E6%8A%A4%E8%8E%B7%E5%88%91%23) `420.3K 🔥` `NEW`
1. [31岁女子做游戏陪玩被父亲送戒瘾机构](https://s.weibo.com/weibo?q=%2331%E5%B2%81%E5%A5%B3%E5%AD%90%E5%81%9A%E6%B8%B8%E6%88%8F%E9%99%AA%E7%8E%A9%E8%A2%AB%E7%88%B6%E4%BA%B2%E9%80%81%E6%88%92%E7%98%BE%E6%9C%BA%E6%9E%84%23) `385.1K 🔥` `NEW`
1. [孔刘宋慧乔梦响年代800亿扑了](https://s.weibo.com/weibo?q=%23%E5%AD%94%E5%88%98%E5%AE%8B%E6%85%A7%E4%B9%94%E6%A2%A6%E5%93%8D%E5%B9%B4%E4%BB%A3800%E4%BA%BF%E6%89%91%E4%BA%86%23) `369.7K 🔥` `NEW`
1. [詹姆斯退出未来联赛保耐克合约](https://s.weibo.com/weibo?q=%23%E8%A9%B9%E5%A7%86%E6%96%AF%E9%80%80%E5%87%BA%E6%9C%AA%E6%9D%A5%E8%81%94%E8%B5%9B%E4%BF%9D%E8%80%90%E5%85%8B%E5%90%88%E7%BA%A6%23) `351.9K 🔥` `NEW`
1. [追觅年入400亿为何陷入困境](https://s.weibo.com/weibo?q=%23%E8%BF%BD%E8%A7%85%E5%B9%B4%E5%85%A5400%E4%BA%BF%E4%B8%BA%E4%BD%95%E9%99%B7%E5%85%A5%E5%9B%B0%E5%A2%83%23) `347.6K 🔥` `NEW`
1. [厉娜20年老粉脱粉](https://s.weibo.com/weibo?q=%23%E5%8E%89%E5%A8%9C20%E5%B9%B4%E8%80%81%E7%B2%89%E8%84%B1%E7%B2%89%23) `341.5K 🔥` `NEW`
1. [女子靠邻居地暖过冬家里17度](https://s.weibo.com/weibo?q=%23%E5%A5%B3%E5%AD%90%E9%9D%A0%E9%82%BB%E5%B1%85%E5%9C%B0%E6%9A%96%E8%BF%87%E5%86%AC%E5%AE%B6%E9%87%8C17%E5%BA%A6%23) `333.6K 🔥` `NEW`
1. [张萌自曝得了10年激素依赖性皮炎](https://s.weibo.com/weibo?q=%23%E5%BC%A0%E8%90%8C%E8%87%AA%E6%9B%9D%E5%BE%97%E4%BA%8610%E5%B9%B4%E6%BF%80%E7%B4%A0%E4%BE%9D%E8%B5%96%E6%80%A7%E7%9A%AE%E7%82%8E%23) `325.9K 🔥` `NEW`
1. [老外月付2000美金请中国监工](https://s.weibo.com/weibo?q=%23%E8%80%81%E5%A4%96%E6%9C%88%E4%BB%982000%E7%BE%8E%E9%87%91%E8%AF%B7%E4%B8%AD%E5%9B%BD%E7%9B%91%E5%B7%A5%23) `318.0K 🔥` `NEW`
1. [智力垄断](https://s.weibo.com/weibo?q=%23%E6%99%BA%E5%8A%9B%E5%9E%84%E6%96%AD%23) `313.5K 🔥` `NEW`
1. [女童突然失明家长称遭老师长期辱骂](https://s.weibo.com/weibo?q=%23%E5%A5%B3%E7%AB%A5%E7%AA%81%E7%84%B6%E5%A4%B1%E6%98%8E%E5%AE%B6%E9%95%BF%E7%A7%B0%E9%81%AD%E8%80%81%E5%B8%88%E9%95%BF%E6%9C%9F%E8%BE%B1%E9%AA%82%23) `310.3K 🔥` `NEW`
1. [传奇导演伊斯特伍德去世](https://s.weibo.com/weibo?q=%23%E4%BC%A0%E5%A5%87%E5%AF%BC%E6%BC%94%E4%BC%8A%E6%96%AF%E7%89%B9%E4%BC%8D%E5%BE%B7%E5%8E%BB%E4%B8%96%23) `295.1K 🔥` `NEW`
1. [马嘉祺张子枫领衔主演我们生活在南京](https://s.weibo.com/weibo?q=%23%E9%A9%AC%E5%98%89%E7%A5%BA%E5%BC%A0%E5%AD%90%E6%9E%AB%E9%A2%86%E8%A1%94%E4%B8%BB%E6%BC%94%E6%88%91%E4%BB%AC%E7%94%9F%E6%B4%BB%E5%9C%A8%E5%8D%97%E4%BA%AC%23) `272.4K 🔥` `NEW`
1. [唐尼被曝回归钢铁侠4](https://s.weibo.com/weibo?q=%23%E5%94%90%E5%B0%BC%E8%A2%AB%E6%9B%9D%E5%9B%9E%E5%BD%92%E9%92%A2%E9%93%81%E4%BE%A04%23) `267.7K 🔥` `NEW`
1. [段睿总结2026连说3个艰难](https://s.weibo.com/weibo?q=%23%E6%AE%B5%E7%9D%BF%E6%80%BB%E7%BB%932026%E8%BF%9E%E8%AF%B43%E4%B8%AA%E8%89%B0%E9%9A%BE%23) `252.4K 🔥` `NEW`
1. [李乃文的下沉口碑](https://s.weibo.com/weibo?q=%23%E6%9D%8E%E4%B9%83%E6%96%87%E7%9A%84%E4%B8%8B%E6%B2%89%E5%8F%A3%E7%A2%91%23) `251.5K 🔥` `NEW`
1. [旅游博主为啥集体消失了](https://s.weibo.com/weibo?q=%23%E6%97%85%E6%B8%B8%E5%8D%9A%E4%B8%BB%E4%B8%BA%E5%95%A5%E9%9B%86%E4%BD%93%E6%B6%88%E5%A4%B1%E4%BA%86%23) `224.7K 🔥` `NEW`
1. [躺平男称妻上夜班像放我血](https://s.weibo.com/weibo?q=%23%E8%BA%BA%E5%B9%B3%E7%94%B7%E7%A7%B0%E5%A6%BB%E4%B8%8A%E5%A4%9C%E7%8F%AD%E5%83%8F%E6%94%BE%E6%88%91%E8%A1%80%23) `211.5K 🔥` `NEW`
1. [多年不联系开口借一万](https://s.weibo.com/weibo?q=%23%E5%A4%9A%E5%B9%B4%E4%B8%8D%E8%81%94%E7%B3%BB%E5%BC%80%E5%8F%A3%E5%80%9F%E4%B8%80%E4%B8%87%23) `188.9K 🔥` `NEW`
1. [羊年纪念币钞二手价格翻倍](https://s.weibo.com/weibo?q=%23%E7%BE%8A%E5%B9%B4%E7%BA%AA%E5%BF%B5%E5%B8%81%E9%92%9E%E4%BA%8C%E6%89%8B%E4%BB%B7%E6%A0%BC%E7%BF%BB%E5%80%8D%23) `171.2K 🔥` `NEW`
1. [中日关系不存在什么政经分离](https://s.weibo.com/weibo?q=%23%E4%B8%AD%E6%97%A5%E5%85%B3%E7%B3%BB%E4%B8%8D%E5%AD%98%E5%9C%A8%E4%BB%80%E4%B9%88%E6%94%BF%E7%BB%8F%E5%88%86%E7%A6%BB%23) `166.7K 🔥` `NEW`
1. [红果果然是加强监管了](https://s.weibo.com/weibo?q=%23%E7%BA%A2%E6%9E%9C%E6%9E%9C%E7%84%B6%E6%98%AF%E5%8A%A0%E5%BC%BA%E7%9B%91%E7%AE%A1%E4%BA%86%23) `161.4K 🔥` `NEW`
1. [张萌王楚然互关了](https://s.weibo.com/weibo?q=%23%E5%BC%A0%E8%90%8C%E7%8E%8B%E6%A5%9A%E7%84%B6%E4%BA%92%E5%85%B3%E4%BA%86%23) `159.3K 🔥` `NEW`
1. [魏家凉皮冬天工服还穿短袖](https://s.weibo.com/weibo?q=%23%E9%AD%8F%E5%AE%B6%E5%87%89%E7%9A%AE%E5%86%AC%E5%A4%A9%E5%B7%A5%E6%9C%8D%E8%BF%98%E7%A9%BF%E7%9F%AD%E8%A2%96%23) `142.4K 🔥` `NEW`
1. [青稚没发现白小纯好就喜欢他了](https://s.weibo.com/weibo?q=%23%E9%9D%92%E7%A8%9A%E6%B2%A1%E5%8F%91%E7%8E%B0%E7%99%BD%E5%B0%8F%E7%BA%AF%E5%A5%BD%E5%B0%B1%E5%96%9C%E6%AC%A2%E4%BB%96%E4%BA%86%23) `136.2K 🔥` `NEW`
1. [最帅保洁大叔这才是儿子像妈](https://s.weibo.com/weibo?q=%23%E6%9C%80%E5%B8%85%E4%BF%9D%E6%B4%81%E5%A4%A7%E5%8F%94%E8%BF%99%E6%89%8D%E6%98%AF%E5%84%BF%E5%AD%90%E5%83%8F%E5%A6%88%23) `136.2K 🔥` `NEW`
1. [奚梦瑶何猷君带四太看刘德华演唱会](https://s.weibo.com/weibo?q=%23%E5%A5%9A%E6%A2%A6%E7%91%B6%E4%BD%95%E7%8C%B7%E5%90%9B%E5%B8%A6%E5%9B%9B%E5%A4%AA%E7%9C%8B%E5%88%98%E5%BE%B7%E5%8D%8E%E6%BC%94%E5%94%B1%E4%BC%9A%23) `136.0K 🔥` `NEW`
1. [司马懿被禁播三年](https://s.weibo.com/weibo?q=%23%E5%8F%B8%E9%A9%AC%E6%87%BF%E8%A2%AB%E7%A6%81%E6%92%AD%E4%B8%89%E5%B9%B4%23) `135.8K 🔥` `NEW`
1. [张凌赫完全就是等比例长大](https://s.weibo.com/weibo?q=%23%E5%BC%A0%E5%87%8C%E8%B5%AB%E5%AE%8C%E5%85%A8%E5%B0%B1%E6%98%AF%E7%AD%89%E6%AF%94%E4%BE%8B%E9%95%BF%E5%A4%A7%23) `135.5K 🔥` `NEW`
1. [杰伦布朗发文力挺杜兰特](https://s.weibo.com/weibo?q=%23%E6%9D%B0%E4%BC%A6%E5%B8%83%E6%9C%97%E5%8F%91%E6%96%87%E5%8A%9B%E6%8C%BA%E6%9D%9C%E5%85%B0%E7%89%B9%23) `135.1K 🔥` `NEW`
1. [成毅工作留痕的重要性](https://s.weibo.com/weibo?q=%23%E6%88%90%E6%AF%85%E5%B7%A5%E4%BD%9C%E7%95%99%E7%97%95%E7%9A%84%E9%87%8D%E8%A6%81%E6%80%A7%23) `135.0K 🔥` `NEW`
1. [青稚天天让白小纯加练](https://s.weibo.com/weibo?q=%23%E9%9D%92%E7%A8%9A%E5%A4%A9%E5%A4%A9%E8%AE%A9%E7%99%BD%E5%B0%8F%E7%BA%AF%E5%8A%A0%E7%BB%83%23) `134.9K 🔥` `NEW`
1. [现在就出发4季下沉口碑](https://s.weibo.com/weibo?q=%23%E7%8E%B0%E5%9C%A8%E5%B0%B1%E5%87%BA%E5%8F%914%E5%AD%A3%E4%B8%8B%E6%B2%89%E5%8F%A3%E7%A2%91%23) `134.8K 🔥` `NEW`
1. [曝字节阿里腾讯等预采购英特尔芯片](https://s.weibo.com/weibo?q=%23%E6%9B%9D%E5%AD%97%E8%8A%82%E9%98%BF%E9%87%8C%E8%85%BE%E8%AE%AF%E7%AD%89%E9%A2%84%E9%87%87%E8%B4%AD%E8%8B%B1%E7%89%B9%E5%B0%94%E8%8A%AF%E7%89%87%23) `134.5K 🔥` `NEW`
1. [王楚然 出圈](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E6%A5%9A%E7%84%B6%20%E5%87%BA%E5%9C%88%23) `356.7K 🔥` `+429%`
1. [李乃文在暗示谁](https://s.weibo.com/weibo?q=%23%E6%9D%8E%E4%B9%83%E6%96%87%E5%9C%A8%E6%9A%97%E7%A4%BA%E8%B0%81%23) `291.1K 🔥` `+115%`
1. [多地医保缴费年限延至男30女25](https://s.weibo.com/weibo?q=%23%E5%A4%9A%E5%9C%B0%E5%8C%BB%E4%BF%9D%E7%BC%B4%E8%B4%B9%E5%B9%B4%E9%99%90%E5%BB%B6%E8%87%B3%E7%94%B730%E5%A5%B325%23) `229.1K 🔥` `+225%`
1. [女子存款少1700元涉事行长已道歉](https://s.weibo.com/weibo?q=%23%E5%A5%B3%E5%AD%90%E5%AD%98%E6%AC%BE%E5%B0%911700%E5%85%83%E6%B6%89%E4%BA%8B%E8%A1%8C%E9%95%BF%E5%B7%B2%E9%81%93%E6%AD%89%23) `227.1K 🔥` `+45%`
1. [妇科检查的鸭嘴钳](https://s.weibo.com/weibo?q=%23%E5%A6%87%E7%A7%91%E6%A3%80%E6%9F%A5%E7%9A%84%E9%B8%AD%E5%98%B4%E9%92%B3%23) `149.5K 🔥` `+130%`
1. [卢昱晓现在才43公斤](https://s.weibo.com/weibo?q=%23%E5%8D%A2%E6%98%B1%E6%99%93%E7%8E%B0%E5%9C%A8%E6%89%8D43%E5%85%AC%E6%96%A4%23) `149.3K 🔥` `+163%`
1. [孙千绝对是没少看卖包的直播](https://s.weibo.com/weibo?q=%23%E5%AD%99%E5%8D%83%E7%BB%9D%E5%AF%B9%E6%98%AF%E6%B2%A1%E5%B0%91%E7%9C%8B%E5%8D%96%E5%8C%85%E7%9A%84%E7%9B%B4%E6%92%AD%23) `144.0K 🔥` `+203%`
1. [谢楠怎么了](https://s.weibo.com/weibo?q=%23%E8%B0%A2%E6%A5%A0%E6%80%8E%E4%B9%88%E4%BA%86%23) `135.9K 🔥` `+106%`
1. [单依纯工作室切错单依纯账号](https://s.weibo.com/weibo?q=%23%E5%8D%95%E4%BE%9D%E7%BA%AF%E5%B7%A5%E4%BD%9C%E5%AE%A4%E5%88%87%E9%94%99%E5%8D%95%E4%BE%9D%E7%BA%AF%E8%B4%A6%E5%8F%B7%23) `135.5K 🔥` `+179%`
1. [妈妈翻看自闭症女儿小时候的视频](https://s.weibo.com/weibo?q=%23%E5%A6%88%E5%A6%88%E7%BF%BB%E7%9C%8B%E8%87%AA%E9%97%AD%E7%97%87%E5%A5%B3%E5%84%BF%E5%B0%8F%E6%97%B6%E5%80%99%E7%9A%84%E8%A7%86%E9%A2%91%23) `135.3K 🔥` `+129%`
1. [俄罗斯一地近零下60度被冻雾笼罩](https://s.weibo.com/weibo?q=%23%E4%BF%84%E7%BD%97%E6%96%AF%E4%B8%80%E5%9C%B0%E8%BF%91%E9%9B%B6%E4%B8%8B60%E5%BA%A6%E8%A2%AB%E5%86%BB%E9%9B%BE%E7%AC%BC%E7%BD%A9%23) `134.6K 🔥` `+176%`
1. [中国半导体行业协会呼吁反制](https://s.weibo.com/weibo?q=%23%E4%B8%AD%E5%9B%BD%E5%8D%8A%E5%AF%BC%E4%BD%93%E8%A1%8C%E4%B8%9A%E5%8D%8F%E4%BC%9A%E5%91%BC%E5%90%81%E5%8F%8D%E5%88%B6%23) `267.8K 🔥` `-57%`

Updated at 2026-12-23 11:13:15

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
