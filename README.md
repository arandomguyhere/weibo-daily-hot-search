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

1. [疑似VOGUE另一个编辑聊天记录](https://s.weibo.com/weibo?q=%23%E7%96%91%E4%BC%BCVOGUE%E5%8F%A6%E4%B8%80%E4%B8%AA%E7%BC%96%E8%BE%91%E8%81%8A%E5%A4%A9%E8%AE%B0%E5%BD%95%23) `1.7M 🔥` `NEW`
1. [体坛](https://s.weibo.com/weibo?q=%23%E4%BD%93%E5%9D%9B%23) `920.4K 🔥` `NEW`
1. [当前中国经济问答](https://s.weibo.com/weibo?q=%23%E5%BD%93%E5%89%8D%E4%B8%AD%E5%9B%BD%E7%BB%8F%E6%B5%8E%E9%97%AE%E7%AD%94%23) `773.3K 🔥` `NEW`
1. [千问和许飞就这样拿下大芒果](https://s.weibo.com/weibo?q=%23%E5%8D%83%E9%97%AE%E5%92%8C%E8%AE%B8%E9%A3%9E%E5%B0%B1%E8%BF%99%E6%A0%B7%E6%8B%BF%E4%B8%8B%E5%A4%A7%E8%8A%92%E6%9E%9C%23) `770.0K 🔥` `NEW`
1. [宁德福鼎隧道事故致26死](https://s.weibo.com/weibo?q=%23%E5%AE%81%E5%BE%B7%E7%A6%8F%E9%BC%8E%E9%9A%A7%E9%81%93%E4%BA%8B%E6%95%85%E8%87%B426%E6%AD%BB%23) `769.5K 🔥` `NEW`
1. [12岁少年踩断华人厨师气管](https://s.weibo.com/weibo?q=%2312%E5%B2%81%E5%B0%91%E5%B9%B4%E8%B8%A9%E6%96%AD%E5%8D%8E%E4%BA%BA%E5%8E%A8%E5%B8%88%E6%B0%94%E7%AE%A1%23) `767.8K 🔥` `NEW`
1. [腾讯向员工致歉](https://s.weibo.com/weibo?q=%23%E8%85%BE%E8%AE%AF%E5%90%91%E5%91%98%E5%B7%A5%E8%87%B4%E6%AD%89%23) `765.1K 🔥` `NEW`
1. [第一次看到抑郁症发病全过程](https://s.weibo.com/weibo?q=%23%E7%AC%AC%E4%B8%80%E6%AC%A1%E7%9C%8B%E5%88%B0%E6%8A%91%E9%83%81%E7%97%87%E5%8F%91%E7%97%85%E5%85%A8%E8%BF%87%E7%A8%8B%23) `697.4K 🔥` `NEW`
1. [沈海高速火灾现场监控画面曝光](https://s.weibo.com/weibo?q=%23%E6%B2%88%E6%B5%B7%E9%AB%98%E9%80%9F%E7%81%AB%E7%81%BE%E7%8E%B0%E5%9C%BA%E7%9B%91%E6%8E%A7%E7%94%BB%E9%9D%A2%E6%9B%9D%E5%85%89%23) `687.1K 🔥` `NEW`
1. [尖叫之夜杨紫C位](https://s.weibo.com/weibo?q=%23%E5%B0%96%E5%8F%AB%E4%B9%8B%E5%A4%9C%E6%9D%A8%E7%B4%ABC%E4%BD%8D%23) `686.1K 🔥` `NEW`
1. [马思纯结婚张晚意只出200份子钱](https://s.weibo.com/weibo?q=%23%E9%A9%AC%E6%80%9D%E7%BA%AF%E7%BB%93%E5%A9%9A%E5%BC%A0%E6%99%9A%E6%84%8F%E5%8F%AA%E5%87%BA200%E4%BB%BD%E5%AD%90%E9%92%B1%23) `685.5K 🔥` `NEW`
1. [老一辈吃尽时代红利的松弛感](https://s.weibo.com/weibo?q=%23%E8%80%81%E4%B8%80%E8%BE%88%E5%90%83%E5%B0%BD%E6%97%B6%E4%BB%A3%E7%BA%A2%E5%88%A9%E7%9A%84%E6%9D%BE%E5%BC%9B%E6%84%9F%23) `684.6K 🔥` `NEW`
1. [霍启山娜然婚礼邀请函](https://s.weibo.com/weibo?q=%23%E9%9C%8D%E5%90%AF%E5%B1%B1%E5%A8%9C%E7%84%B6%E5%A9%9A%E7%A4%BC%E9%82%80%E8%AF%B7%E5%87%BD%23) `683.7K 🔥` `NEW`
1. [刘冲就VOGUE编辑挂人事件道歉](https://s.weibo.com/weibo?q=%23%E5%88%98%E5%86%B2%E5%B0%B1VOGUE%E7%BC%96%E8%BE%91%E6%8C%82%E4%BA%BA%E4%BA%8B%E4%BB%B6%E9%81%93%E6%AD%89%23) `683.1K 🔥` `NEW`
1. [隧道起火千万别倒车](https://s.weibo.com/weibo?q=%23%E9%9A%A7%E9%81%93%E8%B5%B7%E7%81%AB%E5%8D%83%E4%B8%87%E5%88%AB%E5%80%92%E8%BD%A6%23) `607.6K 🔥` `NEW`
1. [华人厨师遭美未成年围殴身亡](https://s.weibo.com/weibo?q=%23%E5%8D%8E%E4%BA%BA%E5%8E%A8%E5%B8%88%E9%81%AD%E7%BE%8E%E6%9C%AA%E6%88%90%E5%B9%B4%E5%9B%B4%E6%AE%B4%E8%BA%AB%E4%BA%A1%23) `473.6K 🔥` `NEW`
1. [VOGUE编辑 傲慢](https://s.weibo.com/weibo?q=%23VOGUE%E7%BC%96%E8%BE%91%20%E5%82%B2%E6%85%A2%23) `421.9K 🔥` `NEW`
1. [尖叫之夜](https://s.weibo.com/weibo?q=%23%E5%B0%96%E5%8F%AB%E4%B9%8B%E5%A4%9C%23) `357.5K 🔥` `NEW`
1. [陈震实测特斯拉FSD疾驰模式](https://s.weibo.com/weibo?q=%23%E9%99%88%E9%9C%87%E5%AE%9E%E6%B5%8B%E7%89%B9%E6%96%AF%E6%8B%89FSD%E7%96%BE%E9%A9%B0%E6%A8%A1%E5%BC%8F%23) `357.3K 🔥` `NEW`
1. [日本小林制药给我们敲响了警钟](https://s.weibo.com/weibo?q=%23%E6%97%A5%E6%9C%AC%E5%B0%8F%E6%9E%97%E5%88%B6%E8%8D%AF%E7%BB%99%E6%88%91%E4%BB%AC%E6%95%B2%E5%93%8D%E4%BA%86%E8%AD%A6%E9%92%9F%23) `354.6K 🔥` `NEW`
1. [歼35A真机1号馆正式亮相](https://s.weibo.com/weibo?q=%23%E6%AD%BC35A%E7%9C%9F%E6%9C%BA1%E5%8F%B7%E9%A6%86%E6%AD%A3%E5%BC%8F%E4%BA%AE%E7%9B%B8%23) `353.4K 🔥` `NEW`
1. [哥哥给妹妹70万买房嫂子不同意](https://s.weibo.com/weibo?q=%23%E5%93%A5%E5%93%A5%E7%BB%99%E5%A6%B9%E5%A6%B970%E4%B8%87%E4%B9%B0%E6%88%BF%E5%AB%82%E5%AD%90%E4%B8%8D%E5%90%8C%E6%84%8F%23) `350.4K 🔥` `NEW`
1. [和平精英](https://s.weibo.com/weibo?q=%23%E5%92%8C%E5%B9%B3%E7%B2%BE%E8%8B%B1%23) `348.8K 🔥` `NEW`
1. [千万遗产每月1.5万生活费](https://s.weibo.com/weibo?q=%23%E5%8D%83%E4%B8%87%E9%81%97%E4%BA%A7%E6%AF%8F%E6%9C%881.5%E4%B8%87%E7%94%9F%E6%B4%BB%E8%B4%B9%23) `347.0K 🔥` `NEW`
1. [父母去儿子家像客人](https://s.weibo.com/weibo?q=%23%E7%88%B6%E6%AF%8D%E5%8E%BB%E5%84%BF%E5%AD%90%E5%AE%B6%E5%83%8F%E5%AE%A2%E4%BA%BA%23) `346.6K 🔥` `NEW`
1. [宁德福鼎隧道火情已扑灭](https://s.weibo.com/weibo?q=%23%E5%AE%81%E5%BE%B7%E7%A6%8F%E9%BC%8E%E9%9A%A7%E9%81%93%E7%81%AB%E6%83%85%E5%B7%B2%E6%89%91%E7%81%AD%23) `299.3K 🔥` `NEW`
1. [麦琳杭州独居瘦身高精力](https://s.weibo.com/weibo?q=%23%E9%BA%A6%E7%90%B3%E6%9D%AD%E5%B7%9E%E7%8B%AC%E5%B1%85%E7%98%A6%E8%BA%AB%E9%AB%98%E7%B2%BE%E5%8A%9B%23) `286.5K 🔥` `NEW`
1. [白鹿尖叫之夜舞台排练](https://s.weibo.com/weibo?q=%23%E7%99%BD%E9%B9%BF%E5%B0%96%E5%8F%AB%E4%B9%8B%E5%A4%9C%E8%88%9E%E5%8F%B0%E6%8E%92%E7%BB%83%23) `285.0K 🔥` `NEW`
1. [于东来近期行为引网友不解](https://s.weibo.com/weibo?q=%23%E4%BA%8E%E4%B8%9C%E6%9D%A5%E8%BF%91%E6%9C%9F%E8%A1%8C%E4%B8%BA%E5%BC%95%E7%BD%91%E5%8F%8B%E4%B8%8D%E8%A7%A3%23) `253.3K 🔥` `NEW`
1. [尖叫之夜封面](https://s.weibo.com/weibo?q=%23%E5%B0%96%E5%8F%AB%E4%B9%8B%E5%A4%9C%E5%B0%81%E9%9D%A2%23) `245.2K 🔥` `NEW`
1. [中国人好好吃饭被全世界看到了](https://s.weibo.com/weibo?q=%23%E4%B8%AD%E5%9B%BD%E4%BA%BA%E5%A5%BD%E5%A5%BD%E5%90%83%E9%A5%AD%E8%A2%AB%E5%85%A8%E4%B8%96%E7%95%8C%E7%9C%8B%E5%88%B0%E4%BA%86%23) `242.1K 🔥` `NEW`
1. [时代峰峻升级练习生防护](https://s.weibo.com/weibo?q=%23%E6%97%B6%E4%BB%A3%E5%B3%B0%E5%B3%BB%E5%8D%87%E7%BA%A7%E7%BB%83%E4%B9%A0%E7%94%9F%E9%98%B2%E6%8A%A4%23) `242.1K 🔥` `NEW`
1. [隧道内每隔250米就有1条逃生通道](https://s.weibo.com/weibo?q=%23%E9%9A%A7%E9%81%93%E5%86%85%E6%AF%8F%E9%9A%94250%E7%B1%B3%E5%B0%B1%E6%9C%891%E6%9D%A1%E9%80%83%E7%94%9F%E9%80%9A%E9%81%93%23) `242.1K 🔥` `NEW`
1. [尖叫之夜出发图](https://s.weibo.com/weibo?q=%23%E5%B0%96%E5%8F%AB%E4%B9%8B%E5%A4%9C%E5%87%BA%E5%8F%91%E5%9B%BE%23) `238.0K 🔥` `NEW`
1. [VOGUE挂人编辑疑似曾内涵刘雨昕糊](https://s.weibo.com/weibo?q=%23VOGUE%E6%8C%82%E4%BA%BA%E7%BC%96%E8%BE%91%E7%96%91%E4%BC%BC%E6%9B%BE%E5%86%85%E6%B6%B5%E5%88%98%E9%9B%A8%E6%98%95%E7%B3%8A%23) `237.3K 🔥` `NEW`
1. [王楚然丞磊牵手对唱](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E6%A5%9A%E7%84%B6%E4%B8%9E%E7%A3%8A%E7%89%B5%E6%89%8B%E5%AF%B9%E5%94%B1%23) `209.1K 🔥` `NEW`
1. [遭围殴身亡华人厨师生前照片披露](https://s.weibo.com/weibo?q=%23%E9%81%AD%E5%9B%B4%E6%AE%B4%E8%BA%AB%E4%BA%A1%E5%8D%8E%E4%BA%BA%E5%8E%A8%E5%B8%88%E7%94%9F%E5%89%8D%E7%85%A7%E7%89%87%E6%8A%AB%E9%9C%B2%23) `207.7K 🔥` `NEW`
1. [斗罗大陆3龙王传说](https://s.weibo.com/weibo?q=%23%E6%96%97%E7%BD%97%E5%A4%A7%E9%99%863%E9%BE%99%E7%8E%8B%E4%BC%A0%E8%AF%B4%23) `200.3K 🔥` `NEW`
1. [麦琳七个月减重近40斤](https://s.weibo.com/weibo?q=%23%E9%BA%A6%E7%90%B3%E4%B8%83%E4%B8%AA%E6%9C%88%E5%87%8F%E9%87%8D%E8%BF%9140%E6%96%A4%23) `197.9K 🔥` `NEW`
1. [多人强闯周杰伦演唱会目击者发声](https://s.weibo.com/weibo?q=%23%E5%A4%9A%E4%BA%BA%E5%BC%BA%E9%97%AF%E5%91%A8%E6%9D%B0%E4%BC%A6%E6%BC%94%E5%94%B1%E4%BC%9A%E7%9B%AE%E5%87%BB%E8%80%85%E5%8F%91%E5%A3%B0%23) `186.9K 🔥` `NEW`
1. [和领导刮彩票中500万咋办](https://s.weibo.com/weibo?q=%23%E5%92%8C%E9%A2%86%E5%AF%BC%E5%88%AE%E5%BD%A9%E7%A5%A8%E4%B8%AD500%E4%B8%87%E5%92%8B%E5%8A%9E%23) `184.7K 🔥` `NEW`
1. [张真源把白鹿气成啥了](https://s.weibo.com/weibo?q=%23%E5%BC%A0%E7%9C%9F%E6%BA%90%E6%8A%8A%E7%99%BD%E9%B9%BF%E6%B0%94%E6%88%90%E5%95%A5%E4%BA%86%23) `177.6K 🔥` `NEW`
1. [古茗小程序排队超百万](https://s.weibo.com/weibo?q=%23%E5%8F%A4%E8%8C%97%E5%B0%8F%E7%A8%8B%E5%BA%8F%E6%8E%92%E9%98%9F%E8%B6%85%E7%99%BE%E4%B8%87%23) `164.6K 🔥` `NEW`
1. [3岁男童因甲流去世确诊前去过美国](https://s.weibo.com/weibo?q=%233%E5%B2%81%E7%94%B7%E7%AB%A5%E5%9B%A0%E7%94%B2%E6%B5%81%E5%8E%BB%E4%B8%96%E7%A1%AE%E8%AF%8A%E5%89%8D%E5%8E%BB%E8%BF%87%E7%BE%8E%E5%9B%BD%23) `164.4K 🔥` `NEW`
1. [汪海林问8.1分翻拍4.8分](https://s.weibo.com/weibo?q=%23%E6%B1%AA%E6%B5%B7%E6%9E%97%E9%97%AE8.1%E5%88%86%E7%BF%BB%E6%8B%8D4.8%E5%88%86%23) `156.4K 🔥` `NEW`
1. [歼35A当着全场记者的镜头隐身消失](https://s.weibo.com/weibo?q=%23%E6%AD%BC35A%E5%BD%93%E7%9D%80%E5%85%A8%E5%9C%BA%E8%AE%B0%E8%80%85%E7%9A%84%E9%95%9C%E5%A4%B4%E9%9A%90%E8%BA%AB%E6%B6%88%E5%A4%B1%23) `138.9K 🔥` `NEW`
1. [后会友期正片删减](https://s.weibo.com/weibo?q=%23%E5%90%8E%E4%BC%9A%E5%8F%8B%E6%9C%9F%E6%AD%A3%E7%89%87%E5%88%A0%E5%87%8F%23) `138.8K 🔥` `NEW`
1. [VOGUE挂人编辑修改账号主页](https://s.weibo.com/weibo?q=%23VOGUE%E6%8C%82%E4%BA%BA%E7%BC%96%E8%BE%91%E4%BF%AE%E6%94%B9%E8%B4%A6%E5%8F%B7%E4%B8%BB%E9%A1%B5%23) `137.5K 🔥` `NEW`
1. [特斯拉FSD中美差一个版本](https://s.weibo.com/weibo?q=%23%E7%89%B9%E6%96%AF%E6%8B%89FSD%E4%B8%AD%E7%BE%8E%E5%B7%AE%E4%B8%80%E4%B8%AA%E7%89%88%E6%9C%AC%23) `137.1K 🔥` `NEW`
1. [杨博文澄清数学43分](https://s.weibo.com/weibo?q=%23%E6%9D%A8%E5%8D%9A%E6%96%87%E6%BE%84%E6%B8%85%E6%95%B0%E5%AD%A643%E5%88%86%23) `352.7K 🔥` `+374%`
1. [Lisa圣诞服装原来不是P图是真造型](https://s.weibo.com/weibo?q=%23Lisa%E5%9C%A3%E8%AF%9E%E6%9C%8D%E8%A3%85%E5%8E%9F%E6%9D%A5%E4%B8%8D%E6%98%AFP%E5%9B%BE%E6%98%AF%E7%9C%9F%E9%80%A0%E5%9E%8B%23) `185.9K 🔥` `+147%`

Updated at 2026-12-05 12:38:09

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
