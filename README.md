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

1. [马航MH370今日重启搜寻](https://s.weibo.com/weibo?q=%23%E9%A9%AC%E8%88%AAMH370%E4%BB%8A%E6%97%A5%E9%87%8D%E5%90%AF%E6%90%9C%E5%AF%BB%23) `1.2M 🔥` `NEW`
1. [吉坑隧道起火现场示意图](https://s.weibo.com/weibo?q=%23%E5%90%89%E5%9D%91%E9%9A%A7%E9%81%93%E8%B5%B7%E7%81%AB%E7%8E%B0%E5%9C%BA%E7%A4%BA%E6%84%8F%E5%9B%BE%23) `1.1M 🔥` `NEW`
1. [中国深空探测新突破](https://s.weibo.com/weibo?q=%23%E4%B8%AD%E5%9B%BD%E6%B7%B1%E7%A9%BA%E6%8E%A2%E6%B5%8B%E6%96%B0%E7%AA%81%E7%A0%B4%23) `1.1M 🔥` `NEW`
1. [田曦薇李一桐怎么了](https://s.weibo.com/weibo?q=%23%E7%94%B0%E6%9B%A6%E8%96%87%E6%9D%8E%E4%B8%80%E6%A1%90%E6%80%8E%E4%B9%88%E4%BA%86%23) `1.1M 🔥` `NEW`
1. [男子编造偷槟榔被砍死谣言受罚](https://s.weibo.com/weibo?q=%23%E7%94%B7%E5%AD%90%E7%BC%96%E9%80%A0%E5%81%B7%E6%A7%9F%E6%A6%94%E8%A2%AB%E7%A0%8D%E6%AD%BB%E8%B0%A3%E8%A8%80%E5%8F%97%E7%BD%9A%23) `1.1M 🔥` `NEW`
1. [近期多位成功学大师集体坍塌](https://s.weibo.com/weibo?q=%23%E8%BF%91%E6%9C%9F%E5%A4%9A%E4%BD%8D%E6%88%90%E5%8A%9F%E5%AD%A6%E5%A4%A7%E5%B8%88%E9%9B%86%E4%BD%93%E5%9D%8D%E5%A1%8C%23) `1.1M 🔥` `NEW`
1. [上海马拉松](https://s.weibo.com/weibo?q=%23%E4%B8%8A%E6%B5%B7%E9%A9%AC%E6%8B%89%E6%9D%BE%23) `1.0M 🔥` `NEW`
1. [曝iPhoneDuo销量约49.91万](https://s.weibo.com/weibo?q=%23%E6%9B%9DiPhoneDuo%E9%94%80%E9%87%8F%E7%BA%A649.91%E4%B8%87%23) `1.0M 🔥` `NEW`
1. [张凌赫跑过去和田曦薇合影](https://s.weibo.com/weibo?q=%23%E5%BC%A0%E5%87%8C%E8%B5%AB%E8%B7%91%E8%BF%87%E5%8E%BB%E5%92%8C%E7%94%B0%E6%9B%A6%E8%96%87%E5%90%88%E5%BD%B1%23) `1.0M 🔥` `NEW`
1. [浪琴柜姐回复前代言人言论](https://s.weibo.com/weibo?q=%23%E6%B5%AA%E7%90%B4%E6%9F%9C%E5%A7%90%E5%9B%9E%E5%A4%8D%E5%89%8D%E4%BB%A3%E8%A8%80%E4%BA%BA%E8%A8%80%E8%AE%BA%23) `920.4K 🔥` `NEW`
1. [纽约声援梁杰才游行现场对峙](https://s.weibo.com/weibo?q=%23%E7%BA%BD%E7%BA%A6%E5%A3%B0%E6%8F%B4%E6%A2%81%E6%9D%B0%E6%89%8D%E6%B8%B8%E8%A1%8C%E7%8E%B0%E5%9C%BA%E5%AF%B9%E5%B3%99%23) `729.1K 🔥` `NEW`
1. [特朗普顺走台积电金铲](https://s.weibo.com/weibo?q=%23%E7%89%B9%E6%9C%97%E6%99%AE%E9%A1%BA%E8%B5%B0%E5%8F%B0%E7%A7%AF%E7%94%B5%E9%87%91%E9%93%B2%23) `562.9K 🔥` `NEW`
1. [杨紫听到年度演员的反应](https://s.weibo.com/weibo?q=%23%E6%9D%A8%E7%B4%AB%E5%90%AC%E5%88%B0%E5%B9%B4%E5%BA%A6%E6%BC%94%E5%91%98%E7%9A%84%E5%8F%8D%E5%BA%94%23) `529.7K 🔥` `NEW`
1. [尖叫之夜提到虞书欣台下表情](https://s.weibo.com/weibo?q=%23%E5%B0%96%E5%8F%AB%E4%B9%8B%E5%A4%9C%E6%8F%90%E5%88%B0%E8%99%9E%E4%B9%A6%E6%AC%A3%E5%8F%B0%E4%B8%8B%E8%A1%A8%E6%83%85%23) `528.9K 🔥` `NEW`
1. [第一次听说大学可以降转](https://s.weibo.com/weibo?q=%23%E7%AC%AC%E4%B8%80%E6%AC%A1%E5%90%AC%E8%AF%B4%E5%A4%A7%E5%AD%A6%E5%8F%AF%E4%BB%A5%E9%99%8D%E8%BD%AC%23) `516.5K 🔥` `NEW`
1. [黄仁勋身后的律师团个个都大有来头](https://s.weibo.com/weibo?q=%23%E9%BB%84%E4%BB%81%E5%8B%8B%E8%BA%AB%E5%90%8E%E7%9A%84%E5%BE%8B%E5%B8%88%E5%9B%A2%E4%B8%AA%E4%B8%AA%E9%83%BD%E5%A4%A7%E6%9C%89%E6%9D%A5%E5%A4%B4%23) `507.2K 🔥` `NEW`
1. [特斯拉FSD 撞车视频频出](https://s.weibo.com/weibo?q=%23%E7%89%B9%E6%96%AF%E6%8B%89FSD%20%E6%92%9E%E8%BD%A6%E8%A7%86%E9%A2%91%E9%A2%91%E5%87%BA%23) `506.2K 🔥` `NEW`
1. [王楚然一对视沈腾就失去表情管理](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E6%A5%9A%E7%84%B6%E4%B8%80%E5%AF%B9%E8%A7%86%E6%B2%88%E8%85%BE%E5%B0%B1%E5%A4%B1%E5%8E%BB%E8%A1%A8%E6%83%85%E7%AE%A1%E7%90%86%23) `387.8K 🔥` `NEW`
1. [周文强被刑拘](https://s.weibo.com/weibo?q=%23%E5%91%A8%E6%96%87%E5%BC%BA%E8%A2%AB%E5%88%91%E6%8B%98%23) `364.1K 🔥` `NEW`
1. [Suk回应白小纯青稚关系争议](https://s.weibo.com/weibo?q=%23Suk%E5%9B%9E%E5%BA%94%E7%99%BD%E5%B0%8F%E7%BA%AF%E9%9D%92%E7%A8%9A%E5%85%B3%E7%B3%BB%E4%BA%89%E8%AE%AE%23) `362.9K 🔥` `NEW`
1. [60万房贷钱炒币全爆仓](https://s.weibo.com/weibo?q=%2360%E4%B8%87%E6%88%BF%E8%B4%B7%E9%92%B1%E7%82%92%E5%B8%81%E5%85%A8%E7%88%86%E4%BB%93%23) `362.7K 🔥` `NEW`
1. [北京菜价都进入几毛时代了](https://s.weibo.com/weibo?q=%23%E5%8C%97%E4%BA%AC%E8%8F%9C%E4%BB%B7%E9%83%BD%E8%BF%9B%E5%85%A5%E5%87%A0%E6%AF%9B%E6%97%B6%E4%BB%A3%E4%BA%86%23) `332.1K 🔥` `NEW`
1. [蒙淇淇谈爱奇艺把年度剧王颁给逐玉](https://s.weibo.com/weibo?q=%23%E8%92%99%E6%B7%87%E6%B7%87%E8%B0%88%E7%88%B1%E5%A5%87%E8%89%BA%E6%8A%8A%E5%B9%B4%E5%BA%A6%E5%89%A7%E7%8E%8B%E9%A2%81%E7%BB%99%E9%80%90%E7%8E%89%23) `288.6K 🔥` `NEW`
1. [吴宜泽回应登顶世一](https://s.weibo.com/weibo?q=%23%E5%90%B4%E5%AE%9C%E6%B3%BD%E5%9B%9E%E5%BA%94%E7%99%BB%E9%A1%B6%E4%B8%96%E4%B8%80%23) `255.2K 🔥` `NEW`
1. [厉娜称许飞上台前说攻击性的话](https://s.weibo.com/weibo?q=%23%E5%8E%89%E5%A8%9C%E7%A7%B0%E8%AE%B8%E9%A3%9E%E4%B8%8A%E5%8F%B0%E5%89%8D%E8%AF%B4%E6%94%BB%E5%87%BB%E6%80%A7%E7%9A%84%E8%AF%9D%23) `247.3K 🔥` `NEW`
1. [隧道事故货车近30天有多条风险记录](https://s.weibo.com/weibo?q=%23%E9%9A%A7%E9%81%93%E4%BA%8B%E6%95%85%E8%B4%A7%E8%BD%A6%E8%BF%9130%E5%A4%A9%E6%9C%89%E5%A4%9A%E6%9D%A1%E9%A3%8E%E9%99%A9%E8%AE%B0%E5%BD%95%23) `241.8K 🔥` `NEW`
1. [薛之谦左耳几乎听不到声音](https://s.weibo.com/weibo?q=%23%E8%96%9B%E4%B9%8B%E8%B0%A6%E5%B7%A6%E8%80%B3%E5%87%A0%E4%B9%8E%E5%90%AC%E4%B8%8D%E5%88%B0%E5%A3%B0%E9%9F%B3%23) `221.0K 🔥` `NEW`
1. [王励勤 孙颖莎](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E5%8A%B1%E5%8B%A4%20%E5%AD%99%E9%A2%96%E8%8E%8E%23) `207.1K 🔥` `NEW`
1. [江疏影唯一公开承认过的恋情](https://s.weibo.com/weibo?q=%23%E6%B1%9F%E7%96%8F%E5%BD%B1%E5%94%AF%E4%B8%80%E5%85%AC%E5%BC%80%E6%89%BF%E8%AE%A4%E8%BF%87%E7%9A%84%E6%81%8B%E6%83%85%23) `203.6K 🔥` `NEW`
1. [张雨轩母亲被全网审判父亲隐身](https://s.weibo.com/weibo?q=%23%E5%BC%A0%E9%9B%A8%E8%BD%A9%E6%AF%8D%E4%BA%B2%E8%A2%AB%E5%85%A8%E7%BD%91%E5%AE%A1%E5%88%A4%E7%88%B6%E4%BA%B2%E9%9A%90%E8%BA%AB%23) `202.2K 🔥` `NEW`
1. [阿Sa提议拉黑阿娇上后会友期](https://s.weibo.com/weibo?q=%23%E9%98%BFSa%E6%8F%90%E8%AE%AE%E6%8B%89%E9%BB%91%E9%98%BF%E5%A8%87%E4%B8%8A%E5%90%8E%E4%BC%9A%E5%8F%8B%E6%9C%9F%23) `170.1K 🔥` `NEW`
1. [杨紫已集齐三平台大奖的终极荣誉](https://s.weibo.com/weibo?q=%23%E6%9D%A8%E7%B4%AB%E5%B7%B2%E9%9B%86%E9%BD%90%E4%B8%89%E5%B9%B3%E5%8F%B0%E5%A4%A7%E5%A5%96%E7%9A%84%E7%BB%88%E6%9E%81%E8%8D%A3%E8%AA%89%23) `170.0K 🔥` `NEW`
1. [深圳27天女婴送医候诊两小时夭折](https://s.weibo.com/weibo?q=%23%E6%B7%B1%E5%9C%B327%E5%A4%A9%E5%A5%B3%E5%A9%B4%E9%80%81%E5%8C%BB%E5%80%99%E8%AF%8A%E4%B8%A4%E5%B0%8F%E6%97%B6%E5%A4%AD%E6%8A%98%23) `169.3K 🔥` `NEW`
1. [娃哈哈下沙基地员工称仓库已搬空](https://s.weibo.com/weibo?q=%23%E5%A8%83%E5%93%88%E5%93%88%E4%B8%8B%E6%B2%99%E5%9F%BA%E5%9C%B0%E5%91%98%E5%B7%A5%E7%A7%B0%E4%BB%93%E5%BA%93%E5%B7%B2%E6%90%AC%E7%A9%BA%23) `168.5K 🔥` `NEW`
1. [福鼎着火隧道部分设施被烧毁熔化](https://s.weibo.com/weibo?q=%23%E7%A6%8F%E9%BC%8E%E7%9D%80%E7%81%AB%E9%9A%A7%E9%81%93%E9%83%A8%E5%88%86%E8%AE%BE%E6%96%BD%E8%A2%AB%E7%83%A7%E6%AF%81%E7%86%94%E5%8C%96%23) `167.6K 🔥` `NEW`
1. [性商教母被封财商教父被抓](https://s.weibo.com/weibo?q=%23%E6%80%A7%E5%95%86%E6%95%99%E6%AF%8D%E8%A2%AB%E5%B0%81%E8%B4%A2%E5%95%86%E6%95%99%E7%88%B6%E8%A2%AB%E6%8A%93%23) `167.1K 🔥` `NEW`
1. [阿勒泰鹅毛大雪竟不是天上下的](https://s.weibo.com/weibo?q=%23%E9%98%BF%E5%8B%92%E6%B3%B0%E9%B9%85%E6%AF%9B%E5%A4%A7%E9%9B%AA%E7%AB%9F%E4%B8%8D%E6%98%AF%E5%A4%A9%E4%B8%8A%E4%B8%8B%E7%9A%84%23) `166.7K 🔥` `NEW`
1. [浪琴营销鬼才 想官宣的心](https://s.weibo.com/weibo?q=%23%E6%B5%AA%E7%90%B4%E8%90%A5%E9%94%80%E9%AC%BC%E6%89%8D%20%E6%83%B3%E5%AE%98%E5%AE%A3%E7%9A%84%E5%BF%83%23) `166.3K 🔥` `NEW`
1. [跟妈妈同住一个月听见衰老](https://s.weibo.com/weibo?q=%23%E8%B7%9F%E5%A6%88%E5%A6%88%E5%90%8C%E4%BD%8F%E4%B8%80%E4%B8%AA%E6%9C%88%E5%90%AC%E8%A7%81%E8%A1%B0%E8%80%81%23) `1.1M 🔥` `+370%`
1. [沈腾站起来帮成毅解围](https://s.weibo.com/weibo?q=%23%E6%B2%88%E8%85%BE%E7%AB%99%E8%B5%B7%E6%9D%A5%E5%B8%AE%E6%88%90%E6%AF%85%E8%A7%A3%E5%9B%B4%23) `1.1M 🔥` `+955%`
1. [南天门计划一战机原地垂直起飞](https://s.weibo.com/weibo?q=%23%E5%8D%97%E5%A4%A9%E9%97%A8%E8%AE%A1%E5%88%92%E4%B8%80%E6%88%98%E6%9C%BA%E5%8E%9F%E5%9C%B0%E5%9E%82%E7%9B%B4%E8%B5%B7%E9%A3%9E%23) `1.0M 🔥` `+2543%`
1. [曝江疏影结婚了](https://s.weibo.com/weibo?q=%23%E6%9B%9D%E6%B1%9F%E7%96%8F%E5%BD%B1%E7%BB%93%E5%A9%9A%E4%BA%86%23) `883.6K 🔥` `+1698%`
1. [陆毅女儿出道首秀](https://s.weibo.com/weibo?q=%23%E9%99%86%E6%AF%85%E5%A5%B3%E5%84%BF%E5%87%BA%E9%81%93%E9%A6%96%E7%A7%80%23) `505.2K 🔥` `+928%`
1. [家里恶臭瘦十几斤竟因楼上私改管道](https://s.weibo.com/weibo?q=%23%E5%AE%B6%E9%87%8C%E6%81%B6%E8%87%AD%E7%98%A6%E5%8D%81%E5%87%A0%E6%96%A4%E7%AB%9F%E5%9B%A0%E6%A5%BC%E4%B8%8A%E7%A7%81%E6%94%B9%E7%AE%A1%E9%81%93%23) `363.1K 🔥` `+640%`
1. [疑似港男怒吼内地酒店前台职员](https://s.weibo.com/weibo?q=%23%E7%96%91%E4%BC%BC%E6%B8%AF%E7%94%B7%E6%80%92%E5%90%BC%E5%86%85%E5%9C%B0%E9%85%92%E5%BA%97%E5%89%8D%E5%8F%B0%E8%81%8C%E5%91%98%23) `271.1K 🔥` `+453%`
1. [王楚然尖叫之夜内场最忙的人](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E6%A5%9A%E7%84%B6%E5%B0%96%E5%8F%AB%E4%B9%8B%E5%A4%9C%E5%86%85%E5%9C%BA%E6%9C%80%E5%BF%99%E7%9A%84%E4%BA%BA%23) `241.3K 🔥` `+126%`
1. [苹果糖到底怎么火的](https://s.weibo.com/weibo?q=%23%E8%8B%B9%E6%9E%9C%E7%B3%96%E5%88%B0%E5%BA%95%E6%80%8E%E4%B9%88%E7%81%AB%E7%9A%84%23) `235.1K 🔥` `+393%`
1. [年入百万老公月给两万](https://s.weibo.com/weibo?q=%23%E5%B9%B4%E5%85%A5%E7%99%BE%E4%B8%87%E8%80%81%E5%85%AC%E6%9C%88%E7%BB%99%E4%B8%A4%E4%B8%87%23) `169.1K 🔥` `+245%`
1. [OpenAI Anthropic](https://s.weibo.com/weibo?q=%23OpenAI%20Anthropic%23) `168.0K 🔥` `+324%`
1. [妈假装手术要钱儿子说不能吃苦](https://s.weibo.com/weibo?q=%23%E5%A6%88%E5%81%87%E8%A3%85%E6%89%8B%E6%9C%AF%E8%A6%81%E9%92%B1%E5%84%BF%E5%AD%90%E8%AF%B4%E4%B8%8D%E8%83%BD%E5%90%83%E8%8B%A6%23) `165.9K 🔥` `+316%`

Updated at 2026-12-06 10:43:09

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
