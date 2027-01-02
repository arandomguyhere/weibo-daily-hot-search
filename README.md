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

1. [韩国人在海底捞0元吃番茄锅 (Koreans eat tomato pot in Haidilao for 0 yuan)](https://s.weibo.com/weibo?q=%23%E9%9F%A9%E5%9B%BD%E4%BA%BA%E5%9C%A8%E6%B5%B7%E5%BA%95%E6%8D%9E0%E5%85%83%E5%90%83%E7%95%AA%E8%8C%84%E9%94%85%23) `1.2M 🔥` `NEW`
1. [喜人奇妙夜3四大喜团集结](https://s.weibo.com/weibo?q=%23%E5%96%9C%E4%BA%BA%E5%A5%87%E5%A6%99%E5%A4%9C3%E5%9B%9B%E5%A4%A7%E5%96%9C%E5%9B%A2%E9%9B%86%E7%BB%93%23) `852.4K 🔥` `NEW`
1. [致敬每一位坚守者奋斗者](https://s.weibo.com/weibo?q=%23%E8%87%B4%E6%95%AC%E6%AF%8F%E4%B8%80%E4%BD%8D%E5%9D%9A%E5%AE%88%E8%80%85%E5%A5%8B%E6%96%97%E8%80%85%23) `690.5K 🔥` `NEW`
1. [以色列声称伊朗最高领袖已身亡](https://s.weibo.com/weibo?q=%23%E4%BB%A5%E8%89%B2%E5%88%97%E5%A3%B0%E7%A7%B0%E4%BC%8A%E6%9C%97%E6%9C%80%E9%AB%98%E9%A2%86%E8%A2%96%E5%B7%B2%E8%BA%AB%E4%BA%A1%23) `678.8K 🔥` `NEW`
1. [郭富城小女儿说不要再拍我了](https://s.weibo.com/weibo?q=%23%E9%83%AD%E5%AF%8C%E5%9F%8E%E5%B0%8F%E5%A5%B3%E5%84%BF%E8%AF%B4%E4%B8%8D%E8%A6%81%E5%86%8D%E6%8B%8D%E6%88%91%E4%BA%86%23) `515.4K 🔥` `NEW`
1. [伊朗最高国家安全委员会副秘书身亡](https://s.weibo.com/weibo?q=%23%E4%BC%8A%E6%9C%97%E6%9C%80%E9%AB%98%E5%9B%BD%E5%AE%B6%E5%AE%89%E5%85%A8%E5%A7%94%E5%91%98%E4%BC%9A%E5%89%AF%E7%A7%98%E4%B9%A6%E8%BA%AB%E4%BA%A1%23) `506.9K 🔥` `NEW`
1. [新年启新程识谣守清朗](https://s.weibo.com/weibo?q=%23%E6%96%B0%E5%B9%B4%E5%90%AF%E6%96%B0%E7%A8%8B%E8%AF%86%E8%B0%A3%E5%AE%88%E6%B8%85%E6%9C%97%23) `492.5K 🔥` `NEW`
1. [沈腾贾玲疯了](https://s.weibo.com/weibo?q=%23%E6%B2%88%E8%85%BE%E8%B4%BE%E7%8E%B2%E7%96%AF%E4%BA%86%23) `491.2K 🔥` `NEW`
1. [车主出国后去世机场停车费用上万](https://s.weibo.com/weibo?q=%23%E8%BD%A6%E4%B8%BB%E5%87%BA%E5%9B%BD%E5%90%8E%E5%8E%BB%E4%B8%96%E6%9C%BA%E5%9C%BA%E5%81%9C%E8%BD%A6%E8%B4%B9%E7%94%A8%E4%B8%8A%E4%B8%87%23) `406.1K 🔥` `NEW`
1. [女子未婚生女被村里停发集体分红](https://s.weibo.com/weibo?q=%23%E5%A5%B3%E5%AD%90%E6%9C%AA%E5%A9%9A%E7%94%9F%E5%A5%B3%E8%A2%AB%E6%9D%91%E9%87%8C%E5%81%9C%E5%8F%91%E9%9B%86%E4%BD%93%E5%88%86%E7%BA%A2%23) `344.0K 🔥` `NEW`
1. [伊朗自杀无人机冲向美军基地 (Iranian suicide drone attacks US military base)](https://s.weibo.com/weibo?q=%23%E4%BC%8A%E6%9C%97%E8%87%AA%E6%9D%80%E6%97%A0%E4%BA%BA%E6%9C%BA%E5%86%B2%E5%90%91%E7%BE%8E%E5%86%9B%E5%9F%BA%E5%9C%B0%23) `303.2K 🔥` `NEW`
1. [杨阳洋脖子上好多草莓印](https://s.weibo.com/weibo?q=%23%E6%9D%A8%E9%98%B3%E6%B4%8B%E8%84%96%E5%AD%90%E4%B8%8A%E5%A5%BD%E5%A4%9A%E8%8D%89%E8%8E%93%E5%8D%B0%23) `302.5K 🔥` `NEW`
1. [哈梅内伊](https://s.weibo.com/weibo?q=%23%E5%93%88%E6%A2%85%E5%86%85%E4%BC%8A%23) `302.1K 🔥` `NEW`
1. [吴宜泽 孙怡](https://s.weibo.com/weibo?q=%23%E5%90%B4%E5%AE%9C%E6%B3%BD%20%E5%AD%99%E6%80%A1%23) `300.4K 🔥` `NEW`
1. [D社曝朴宝英孔明恋爱](https://s.weibo.com/weibo?q=%23D%E7%A4%BE%E6%9B%9D%E6%9C%B4%E5%AE%9D%E8%8B%B1%E5%AD%94%E6%98%8E%E6%81%8B%E7%88%B1%23) `298.6K 🔥` `NEW`
1. [贝儿 张家齐](https://s.weibo.com/weibo?q=%23%E8%B4%9D%E5%84%BF%20%E5%BC%A0%E5%AE%B6%E9%BD%90%23) `297.5K 🔥` `NEW`
1. [30岁内地女子香港跨年遇车祸身亡](https://s.weibo.com/weibo?q=%2330%E5%B2%81%E5%86%85%E5%9C%B0%E5%A5%B3%E5%AD%90%E9%A6%99%E6%B8%AF%E8%B7%A8%E5%B9%B4%E9%81%87%E8%BD%A6%E7%A5%B8%E8%BA%AB%E4%BA%A1%23) `296.3K 🔥` `NEW`
1. [新年第一缕晨光里的暖心守护](https://s.weibo.com/weibo?q=%23%E6%96%B0%E5%B9%B4%E7%AC%AC%E4%B8%80%E7%BC%95%E6%99%A8%E5%85%89%E9%87%8C%E7%9A%84%E6%9A%96%E5%BF%83%E5%AE%88%E6%8A%A4%23) `293.9K 🔥` `NEW`
1. [美军两艘航母对伊朗开展军事行动](https://s.weibo.com/weibo?q=%23%E7%BE%8E%E5%86%9B%E4%B8%A4%E8%89%98%E8%88%AA%E6%AF%8D%E5%AF%B9%E4%BC%8A%E6%9C%97%E5%BC%80%E5%B1%95%E5%86%9B%E4%BA%8B%E8%A1%8C%E5%8A%A8%23) `292.1K 🔥` `NEW`
1. [专家解读南大碎尸案突破核心](https://s.weibo.com/weibo?q=%23%E4%B8%93%E5%AE%B6%E8%A7%A3%E8%AF%BB%E5%8D%97%E5%A4%A7%E7%A2%8E%E5%B0%B8%E6%A1%88%E7%AA%81%E7%A0%B4%E6%A0%B8%E5%BF%83%23) `292.1K 🔥` `NEW`
1. [王传福给经销商发近10亿红包 (Wang Chuanfu sends nearly 1 billion red envelopes to dealers)](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E4%BC%A0%E7%A6%8F%E7%BB%99%E7%BB%8F%E9%94%80%E5%95%86%E5%8F%91%E8%BF%9110%E4%BA%BF%E7%BA%A2%E5%8C%85%23) `291.8K 🔥` `NEW`
1. [绫濑遥杰西结婚](https://s.weibo.com/weibo?q=%23%E7%BB%AB%E6%BF%91%E9%81%A5%E6%9D%B0%E8%A5%BF%E7%BB%93%E5%A9%9A%23) `291.3K 🔥` `NEW`
1. [张艺凡不知情唱了5分钟的歌](https://s.weibo.com/weibo?q=%23%E5%BC%A0%E8%89%BA%E5%87%A1%E4%B8%8D%E7%9F%A5%E6%83%85%E5%94%B1%E4%BA%865%E5%88%86%E9%92%9F%E7%9A%84%E6%AD%8C%23) `287.5K 🔥` `NEW`
1. [穆杰塔巴](https://s.weibo.com/weibo?q=%23%E7%A9%86%E6%9D%B0%E5%A1%94%E5%B7%B4%23) `269.6K 🔥` `NEW`
1. [李宇春听到辛芷蕾高叶聊退圈的反应](https://s.weibo.com/weibo?q=%23%E6%9D%8E%E5%AE%87%E6%98%A5%E5%90%AC%E5%88%B0%E8%BE%9B%E8%8A%B7%E8%95%BE%E9%AB%98%E5%8F%B6%E8%81%8A%E9%80%80%E5%9C%88%E7%9A%84%E5%8F%8D%E5%BA%94%23) `218.8K 🔥` `NEW`
1. [第一次见张靓颖这么有杀气](https://s.weibo.com/weibo?q=%23%E7%AC%AC%E4%B8%80%E6%AC%A1%E8%A7%81%E5%BC%A0%E9%9D%93%E9%A2%96%E8%BF%99%E4%B9%88%E6%9C%89%E6%9D%80%E6%B0%94%23) `218.6K 🔥` `NEW`
1. [女子花10元中765万大奖](https://s.weibo.com/weibo?q=%23%E5%A5%B3%E5%AD%90%E8%8A%B110%E5%85%83%E4%B8%AD765%E4%B8%87%E5%A4%A7%E5%A5%96%23) `218.2K 🔥` `NEW`
1. [箱根驿传](https://s.weibo.com/weibo?q=%23%E7%AE%B1%E6%A0%B9%E9%A9%BF%E4%BC%A0%23) `218.0K 🔥` `NEW`
1. [84岁老太沉迷AI男星出现妄想](https://s.weibo.com/weibo?q=%2384%E5%B2%81%E8%80%81%E5%A4%AA%E6%B2%89%E8%BF%B7AI%E7%94%B7%E6%98%9F%E5%87%BA%E7%8E%B0%E5%A6%84%E6%83%B3%23) `217.5K 🔥` `NEW`
1. [节目组给刘耀文打码](https://s.weibo.com/weibo?q=%23%E8%8A%82%E7%9B%AE%E7%BB%84%E7%BB%99%E5%88%98%E8%80%80%E6%96%87%E6%89%93%E7%A0%81%23) `217.2K 🔥` `NEW`
1. [南大碎尸案侦查警官曾发声 (The investigating police officer of NTU’s dismemberment case once spoke out)](https://s.weibo.com/weibo?q=%23%E5%8D%97%E5%A4%A7%E7%A2%8E%E5%B0%B8%E6%A1%88%E4%BE%A6%E6%9F%A5%E8%AD%A6%E5%AE%98%E6%9B%BE%E5%8F%91%E5%A3%B0%23) `216.8K 🔥` `NEW`
1. [金南俊说我是韩国人用韩语才自然](https://s.weibo.com/weibo?q=%23%E9%87%91%E5%8D%97%E4%BF%8A%E8%AF%B4%E6%88%91%E6%98%AF%E9%9F%A9%E5%9B%BD%E4%BA%BA%E7%94%A8%E9%9F%A9%E8%AF%AD%E6%89%8D%E8%87%AA%E7%84%B6%23) `216.7K 🔥` `NEW`
1. [邓超 谁瘸了](https://s.weibo.com/weibo?q=%23%E9%82%93%E8%B6%85%20%E8%B0%81%E7%98%B8%E4%BA%86%23) `215.0K 🔥` `NEW`
1. [电影无名之辈票房破亿](https://s.weibo.com/weibo?q=%23%E7%94%B5%E5%BD%B1%E6%97%A0%E5%90%8D%E4%B9%8B%E8%BE%88%E7%A5%A8%E6%88%BF%E7%A0%B4%E4%BA%BF%23) `212.6K 🔥` `NEW`
1. [白鹿四大女刊封面首亮相](https://s.weibo.com/weibo?q=%23%E7%99%BD%E9%B9%BF%E5%9B%9B%E5%A4%A7%E5%A5%B3%E5%88%8A%E5%B0%81%E9%9D%A2%E9%A6%96%E4%BA%AE%E7%9B%B8%23) `210.1K 🔥` `NEW`
1. [中国芯片已有7到3纳米性能](https://s.weibo.com/weibo?q=%23%E4%B8%AD%E5%9B%BD%E8%8A%AF%E7%89%87%E5%B7%B2%E6%9C%897%E5%88%B03%E7%BA%B3%E7%B1%B3%E6%80%A7%E8%83%BD%23) `204.3K 🔥` `NEW`
1. [狼队选手试训名单](https://s.weibo.com/weibo?q=%23%E7%8B%BC%E9%98%9F%E9%80%89%E6%89%8B%E8%AF%95%E8%AE%AD%E5%90%8D%E5%8D%95%23) `201.5K 🔥` `NEW`
1. [詹姆斯背传恩比德暴扣](https://s.weibo.com/weibo?q=%23%E8%A9%B9%E5%A7%86%E6%96%AF%E8%83%8C%E4%BC%A0%E6%81%A9%E6%AF%94%E5%BE%B7%E6%9A%B4%E6%89%A3%23) `194.3K 🔥` `NEW`
1. [库里谈勇士王朝落幕](https://s.weibo.com/weibo?q=%23%E5%BA%93%E9%87%8C%E8%B0%88%E5%8B%87%E5%A3%AB%E7%8E%8B%E6%9C%9D%E8%90%BD%E5%B9%95%23) `193.7K 🔥` `NEW`
1. [全圆佑退伍后首播](https://s.weibo.com/weibo?q=%23%E5%85%A8%E5%9C%86%E4%BD%91%E9%80%80%E4%BC%8D%E5%90%8E%E9%A6%96%E6%92%AD%23) `193.3K 🔥` `NEW`
1. [过度坦诚其实是一种创伤 (Excessive honesty is actually a kind of trauma)](https://s.weibo.com/weibo?q=%23%E8%BF%87%E5%BA%A6%E5%9D%A6%E8%AF%9A%E5%85%B6%E5%AE%9E%E6%98%AF%E4%B8%80%E7%A7%8D%E5%88%9B%E4%BC%A4%23) `191.9K 🔥` `NEW`
1. [许飞说自己不会主动说出爱](https://s.weibo.com/weibo?q=%23%E8%AE%B8%E9%A3%9E%E8%AF%B4%E8%87%AA%E5%B7%B1%E4%B8%8D%E4%BC%9A%E4%B8%BB%E5%8A%A8%E8%AF%B4%E5%87%BA%E7%88%B1%23) `182.0K 🔥` `NEW`
1. [美顺与长生冯永坐牢](https://s.weibo.com/weibo?q=%23%E7%BE%8E%E9%A1%BA%E4%B8%8E%E9%95%BF%E7%94%9F%E5%86%AF%E6%B0%B8%E5%9D%90%E7%89%A2%23) `175.5K 🔥` `NEW`
1. [高叶因为李宇春剪短发](https://s.weibo.com/weibo?q=%23%E9%AB%98%E5%8F%B6%E5%9B%A0%E4%B8%BA%E6%9D%8E%E5%AE%87%E6%98%A5%E5%89%AA%E7%9F%AD%E5%8F%91%23) `154.1K 🔥` `NEW`
1. [知道贾玲沈腾为什么不常驻了吧](https://s.weibo.com/weibo?q=%23%E7%9F%A5%E9%81%93%E8%B4%BE%E7%8E%B2%E6%B2%88%E8%85%BE%E4%B8%BA%E4%BB%80%E4%B9%88%E4%B8%8D%E5%B8%B8%E9%A9%BB%E4%BA%86%E5%90%A7%23) `148.6K 🔥` `NEW`
1. [睡眠时间过严或有损大脑](https://s.weibo.com/weibo?q=%23%E7%9D%A1%E7%9C%A0%E6%97%B6%E9%97%B4%E8%BF%87%E4%B8%A5%E6%88%96%E6%9C%89%E6%8D%9F%E5%A4%A7%E8%84%91%23) `145.4K 🔥` `NEW`
1. [泰国男子海滩点跨年烟花被炸飞身亡](https://s.weibo.com/weibo?q=%23%E6%B3%B0%E5%9B%BD%E7%94%B7%E5%AD%90%E6%B5%B7%E6%BB%A9%E7%82%B9%E8%B7%A8%E5%B9%B4%E7%83%9F%E8%8A%B1%E8%A2%AB%E7%82%B8%E9%A3%9E%E8%BA%AB%E4%BA%A1%23) `139.0K 🔥` `NEW`
1. [11行代码复刻宇树转笔](https://s.weibo.com/weibo?q=%2311%E8%A1%8C%E4%BB%A3%E7%A0%81%E5%A4%8D%E5%88%BB%E5%AE%87%E6%A0%91%E8%BD%AC%E7%AC%94%23) `136.2K 🔥` `NEW`
1. [一夜之间伊朗发生了什么](https://s.weibo.com/weibo?q=%23%E4%B8%80%E5%A4%9C%E4%B9%8B%E9%97%B4%E4%BC%8A%E6%9C%97%E5%8F%91%E7%94%9F%E4%BA%86%E4%BB%80%E4%B9%88%23) `299.4K 🔥` `+89%`
1. [爸爸去哪儿杨阳洋官宣恋情](https://s.weibo.com/weibo?q=%23%E7%88%B8%E7%88%B8%E5%8E%BB%E5%93%AA%E5%84%BF%E6%9D%A8%E9%98%B3%E6%B4%8B%E5%AE%98%E5%AE%A3%E6%81%8B%E6%83%85%23) `296.9K 🔥` `+69%`
1. [伊朗 (Iran)](https://s.weibo.com/weibo?q=%23%E4%BC%8A%E6%9C%97%23) `214.1K 🔥` `+27%`

Updated at 2027-01-02 15:05:10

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
