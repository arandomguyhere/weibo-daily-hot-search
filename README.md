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

1. [VOGUE主编去优衣库叠穿](https://s.weibo.com/weibo?q=%23VOGUE%E4%B8%BB%E7%BC%96%E5%8E%BB%E4%BC%98%E8%A1%A3%E5%BA%93%E5%8F%A0%E7%A9%BF%23) `1.1M 🔥` `NEW`
1. [张雪峰妈妈和女儿现状](https://s.weibo.com/weibo?q=%23%E5%BC%A0%E9%9B%AA%E5%B3%B0%E5%A6%88%E5%A6%88%E5%92%8C%E5%A5%B3%E5%84%BF%E7%8E%B0%E7%8A%B6%23) `828.4K 🔥` `NEW`
1. [中国人的三餐四季正在被世界看见](https://s.weibo.com/weibo?q=%23%E4%B8%AD%E5%9B%BD%E4%BA%BA%E7%9A%84%E4%B8%89%E9%A4%90%E5%9B%9B%E5%AD%A3%E6%AD%A3%E5%9C%A8%E8%A2%AB%E4%B8%96%E7%95%8C%E7%9C%8B%E8%A7%81%23) `640.0K 🔥` `NEW`
1. [白小纯青稚夏决官方高清互动来了](https://s.weibo.com/weibo?q=%23%E7%99%BD%E5%B0%8F%E7%BA%AF%E9%9D%92%E7%A8%9A%E5%A4%8F%E5%86%B3%E5%AE%98%E6%96%B9%E9%AB%98%E6%B8%85%E4%BA%92%E5%8A%A8%E6%9D%A5%E4%BA%86%23) `624.5K 🔥` `NEW`
1. [曝央视跨年晚会阵容](https://s.weibo.com/weibo?q=%23%E6%9B%9D%E5%A4%AE%E8%A7%86%E8%B7%A8%E5%B9%B4%E6%99%9A%E4%BC%9A%E9%98%B5%E5%AE%B9%23) `349.1K 🔥` `NEW`
1. [王一博新歌翻译](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E4%B8%80%E5%8D%9A%E6%96%B0%E6%AD%8C%E7%BF%BB%E8%AF%91%23) `348.4K 🔥` `NEW`
1. [巴菲特去世](https://s.weibo.com/weibo?q=%23%E5%B7%B4%E8%8F%B2%E7%89%B9%E5%8E%BB%E4%B8%96%23) `245.8K 🔥` `NEW`
1. [初中仅3名新生成绩将稳居年级前三](https://s.weibo.com/weibo?q=%23%E5%88%9D%E4%B8%AD%E4%BB%853%E5%90%8D%E6%96%B0%E7%94%9F%E6%88%90%E7%BB%A9%E5%B0%86%E7%A8%B3%E5%B1%85%E5%B9%B4%E7%BA%A7%E5%89%8D%E4%B8%89%23) `238.1K 🔥` `NEW`
1. [哈尔滨洗浴中心已报警](https://s.weibo.com/weibo?q=%23%E5%93%88%E5%B0%94%E6%BB%A8%E6%B4%97%E6%B5%B4%E4%B8%AD%E5%BF%83%E5%B7%B2%E6%8A%A5%E8%AD%A6%23) `228.2K 🔥` `NEW`
1. [无畏直播](https://s.weibo.com/weibo?q=%23%E6%97%A0%E7%95%8F%E7%9B%B4%E6%92%AD%23) `228.1K 🔥` `NEW`
1. [杨博文 数学43分](https://s.weibo.com/weibo?q=%23%E6%9D%A8%E5%8D%9A%E6%96%87%20%E6%95%B0%E5%AD%A643%E5%88%86%23) `225.6K 🔥` `NEW`
1. [王力宏天价离婚费](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E5%8A%9B%E5%AE%8F%E5%A4%A9%E4%BB%B7%E7%A6%BB%E5%A9%9A%E8%B4%B9%23) `223.0K 🔥` `NEW`
1. [苹果新旗舰销量近华为10倍](https://s.weibo.com/weibo?q=%23%E8%8B%B9%E6%9E%9C%E6%96%B0%E6%97%97%E8%88%B0%E9%94%80%E9%87%8F%E8%BF%91%E5%8D%8E%E4%B8%BA10%E5%80%8D%23) `218.8K 🔥` `NEW`
1. [房东房租3千涨2万被拒当街泼粪围车](https://s.weibo.com/weibo?q=%23%E6%88%BF%E4%B8%9C%E6%88%BF%E7%A7%9F3%E5%8D%83%E6%B6%A82%E4%B8%87%E8%A2%AB%E6%8B%92%E5%BD%93%E8%A1%97%E6%B3%BC%E7%B2%AA%E5%9B%B4%E8%BD%A6%23) `216.3K 🔥` `NEW`
1. [青稚训练赛甩狙操作](https://s.weibo.com/weibo?q=%23%E9%9D%92%E7%A8%9A%E8%AE%AD%E7%BB%83%E8%B5%9B%E7%94%A9%E7%8B%99%E6%93%8D%E4%BD%9C%23) `215.8K 🔥` `NEW`
1. [日本推人男子或自毁式报复母亲](https://s.weibo.com/weibo?q=%23%E6%97%A5%E6%9C%AC%E6%8E%A8%E4%BA%BA%E7%94%B7%E5%AD%90%E6%88%96%E8%87%AA%E6%AF%81%E5%BC%8F%E6%8A%A5%E5%A4%8D%E6%AF%8D%E4%BA%B2%23) `212.9K 🔥` `NEW`
1. [王力宏三个孩子均未入读常规学校](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E5%8A%9B%E5%AE%8F%E4%B8%89%E4%B8%AA%E5%AD%A9%E5%AD%90%E5%9D%87%E6%9C%AA%E5%85%A5%E8%AF%BB%E5%B8%B8%E8%A7%84%E5%AD%A6%E6%A0%A1%23) `209.9K 🔥` `NEW`
1. [哈尔滨洗浴中心](https://s.weibo.com/weibo?q=%23%E5%93%88%E5%B0%94%E6%BB%A8%E6%B4%97%E6%B5%B4%E4%B8%AD%E5%BF%83%23) `208.4K 🔥` `NEW`
1. [王一博新歌LETGO歌词尺度](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E4%B8%80%E5%8D%9A%E6%96%B0%E6%AD%8CLETGO%E6%AD%8C%E8%AF%8D%E5%B0%BA%E5%BA%A6%23) `206.3K 🔥` `NEW`
1. [曝腾讯拟砍半英伟达预算转向本地](https://s.weibo.com/weibo?q=%23%E6%9B%9D%E8%85%BE%E8%AE%AF%E6%8B%9F%E7%A0%8D%E5%8D%8A%E8%8B%B1%E4%BC%9F%E8%BE%BE%E9%A2%84%E7%AE%97%E8%BD%AC%E5%90%91%E6%9C%AC%E5%9C%B0%23) `204.4K 🔥` `NEW`
1. [空军参加航展战机已全部抵达](https://s.weibo.com/weibo?q=%23%E7%A9%BA%E5%86%9B%E5%8F%82%E5%8A%A0%E8%88%AA%E5%B1%95%E6%88%98%E6%9C%BA%E5%B7%B2%E5%85%A8%E9%83%A8%E6%8A%B5%E8%BE%BE%23) `204.4K 🔥` `NEW`
1. [杨洋拍亲密戏被造谣性骚扰](https://s.weibo.com/weibo?q=%23%E6%9D%A8%E6%B4%8B%E6%8B%8D%E4%BA%B2%E5%AF%86%E6%88%8F%E8%A2%AB%E9%80%A0%E8%B0%A3%E6%80%A7%E9%AA%9A%E6%89%B0%23) `204.3K 🔥` `NEW`
1. [杉杉来了分明就是恐怖片](https://s.weibo.com/weibo?q=%23%E6%9D%89%E6%9D%89%E6%9D%A5%E4%BA%86%E5%88%86%E6%98%8E%E5%B0%B1%E6%98%AF%E6%81%90%E6%80%96%E7%89%87%23) `203.4K 🔥` `NEW`
1. [日本90岁拉面仙人拌面养活自己](https://s.weibo.com/weibo?q=%23%E6%97%A5%E6%9C%AC90%E5%B2%81%E6%8B%89%E9%9D%A2%E4%BB%99%E4%BA%BA%E6%8B%8C%E9%9D%A2%E5%85%BB%E6%B4%BB%E8%87%AA%E5%B7%B1%23) `202.2K 🔥` `NEW`
1. [iPad买了就忘了它多老](https://s.weibo.com/weibo?q=%23iPad%E4%B9%B0%E4%BA%86%E5%B0%B1%E5%BF%98%E4%BA%86%E5%AE%83%E5%A4%9A%E8%80%81%23) `201.7K 🔥` `NEW`
1. [宝妈买3套老破小赚60万靠的是学区房](https://s.weibo.com/weibo?q=%23%E5%AE%9D%E5%A6%88%E4%B9%B03%E5%A5%97%E8%80%81%E7%A0%B4%E5%B0%8F%E8%B5%9A60%E4%B8%87%E9%9D%A0%E7%9A%84%E6%98%AF%E5%AD%A6%E5%8C%BA%E6%88%BF%23) `200.4K 🔥` `NEW`
1. [嚼槟榔20年被割左脸](https://s.weibo.com/weibo?q=%23%E5%9A%BC%E6%A7%9F%E6%A6%9420%E5%B9%B4%E8%A2%AB%E5%89%B2%E5%B7%A6%E8%84%B8%23) `200.1K 🔥` `NEW`
1. [大美回应谭开心道歉](https://s.weibo.com/weibo?q=%23%E5%A4%A7%E7%BE%8E%E5%9B%9E%E5%BA%94%E8%B0%AD%E5%BC%80%E5%BF%83%E9%81%93%E6%AD%89%23) `178.9K 🔥` `NEW`
1. [杨博文 数学成绩](https://s.weibo.com/weibo?q=%23%E6%9D%A8%E5%8D%9A%E6%96%87%20%E6%95%B0%E5%AD%A6%E6%88%90%E7%BB%A9%23) `174.9K 🔥` `NEW`
1. [国乒留洋延续樊振东效应](https://s.weibo.com/weibo?q=%23%E5%9B%BD%E4%B9%92%E7%95%99%E6%B4%8B%E5%BB%B6%E7%BB%AD%E6%A8%8A%E6%8C%AF%E4%B8%9C%E6%95%88%E5%BA%94%23) `174.1K 🔥` `NEW`
1. [Gucci男模95vs25](https://s.weibo.com/weibo?q=%23Gucci%E7%94%B7%E6%A8%A195vs25%23) `174.0K 🔥` `NEW`
1. [等风热吻你亲密戏是否构成性骚扰](https://s.weibo.com/weibo?q=%23%E7%AD%89%E9%A3%8E%E7%83%AD%E5%90%BB%E4%BD%A0%E4%BA%B2%E5%AF%86%E6%88%8F%E6%98%AF%E5%90%A6%E6%9E%84%E6%88%90%E6%80%A7%E9%AA%9A%E6%89%B0%23) `173.6K 🔥` `NEW`
1. [一个人怎么能捅这么大篓子](https://s.weibo.com/weibo?q=%23%E4%B8%80%E4%B8%AA%E4%BA%BA%E6%80%8E%E4%B9%88%E8%83%BD%E6%8D%85%E8%BF%99%E4%B9%88%E5%A4%A7%E7%AF%93%E5%AD%90%23) `173.1K 🔥` `NEW`
1. [官方辟谣涉哈尔滨洗浴中心警情通报](https://s.weibo.com/weibo?q=%23%E5%AE%98%E6%96%B9%E8%BE%9F%E8%B0%A3%E6%B6%89%E5%93%88%E5%B0%94%E6%BB%A8%E6%B4%97%E6%B5%B4%E4%B8%AD%E5%BF%83%E8%AD%A6%E6%83%85%E9%80%9A%E6%8A%A5%23) `171.3K 🔥` `NEW`
1. [美团红灯停表已为骑手单均补时63秒](https://s.weibo.com/weibo?q=%23%E7%BE%8E%E5%9B%A2%E7%BA%A2%E7%81%AF%E5%81%9C%E8%A1%A8%E5%B7%B2%E4%B8%BA%E9%AA%91%E6%89%8B%E5%8D%95%E5%9D%87%E8%A1%A5%E6%97%B663%E7%A7%92%23) `170.5K 🔥` `NEW`
1. [厉娜业内口碑](https://s.weibo.com/weibo?q=%23%E5%8E%89%E5%A8%9C%E4%B8%9A%E5%86%85%E5%8F%A3%E7%A2%91%23) `170.3K 🔥` `NEW`
1. [巴菲特曾发誓终生不再吃日本料理](https://s.weibo.com/weibo?q=%23%E5%B7%B4%E8%8F%B2%E7%89%B9%E6%9B%BE%E5%8F%91%E8%AA%93%E7%BB%88%E7%94%9F%E4%B8%8D%E5%86%8D%E5%90%83%E6%97%A5%E6%9C%AC%E6%96%99%E7%90%86%23) `158.7K 🔥` `NEW`
1. [田曦薇陈昊宇身高反了](https://s.weibo.com/weibo?q=%23%E7%94%B0%E6%9B%A6%E8%96%87%E9%99%88%E6%98%8A%E5%AE%87%E8%BA%AB%E9%AB%98%E5%8F%8D%E4%BA%86%23) `151.5K 🔥` `NEW`
1. [警方通报广西一珠宝店被抢](https://s.weibo.com/weibo?q=%23%E8%AD%A6%E6%96%B9%E9%80%9A%E6%8A%A5%E5%B9%BF%E8%A5%BF%E4%B8%80%E7%8F%A0%E5%AE%9D%E5%BA%97%E8%A2%AB%E6%8A%A2%23) `145.0K 🔥` `NEW`
1. [父亲催女儿试管要男孩延续血脉](https://s.weibo.com/weibo?q=%23%E7%88%B6%E4%BA%B2%E5%82%AC%E5%A5%B3%E5%84%BF%E8%AF%95%E7%AE%A1%E8%A6%81%E7%94%B7%E5%AD%A9%E5%BB%B6%E7%BB%AD%E8%A1%80%E8%84%89%23) `143.9K 🔥` `NEW`
1. [井迪自曝做医美的原因](https://s.weibo.com/weibo?q=%23%E4%BA%95%E8%BF%AA%E8%87%AA%E6%9B%9D%E5%81%9A%E5%8C%BB%E7%BE%8E%E7%9A%84%E5%8E%9F%E5%9B%A0%23) `142.8K 🔥` `NEW`
1. [央视网评97岁老人被三送养老院](https://s.weibo.com/weibo?q=%23%E5%A4%AE%E8%A7%86%E7%BD%91%E8%AF%8497%E5%B2%81%E8%80%81%E4%BA%BA%E8%A2%AB%E4%B8%89%E9%80%81%E5%85%BB%E8%80%81%E9%99%A2%23) `141.7K 🔥` `NEW`
1. [曝DRG要改名](https://s.weibo.com/weibo?q=%23%E6%9B%9DDRG%E8%A6%81%E6%94%B9%E5%90%8D%23) `141.7K 🔥` `NEW`
1. [欧阳娜娜腰间被勒出小肚子](https://s.weibo.com/weibo?q=%23%E6%AC%A7%E9%98%B3%E5%A8%9C%E5%A8%9C%E8%85%B0%E9%97%B4%E8%A2%AB%E5%8B%92%E5%87%BA%E5%B0%8F%E8%82%9A%E5%AD%90%23) `141.2K 🔥` `NEW`
1. [巴菲特买度假别墅只因太太喜欢](https://s.weibo.com/weibo?q=%23%E5%B7%B4%E8%8F%B2%E7%89%B9%E4%B9%B0%E5%BA%A6%E5%81%87%E5%88%AB%E5%A2%85%E5%8F%AA%E5%9B%A0%E5%A4%AA%E5%A4%AA%E5%96%9C%E6%AC%A2%23) `132.0K 🔥` `NEW`
1. [AG 教练](https://s.weibo.com/weibo?q=%23AG%20%E6%95%99%E7%BB%83%23) `131.3K 🔥` `NEW`
1. [KPL转会期你别闹了](https://s.weibo.com/weibo?q=%23KPL%E8%BD%AC%E4%BC%9A%E6%9C%9F%E4%BD%A0%E5%88%AB%E9%97%B9%E4%BA%86%23) `123.0K 🔥` `NEW`
1. [薛杉杉后赵丽颖再也不演傻白甜了](https://s.weibo.com/weibo?q=%23%E8%96%9B%E6%9D%89%E6%9D%89%E5%90%8E%E8%B5%B5%E4%B8%BD%E9%A2%96%E5%86%8D%E4%B9%9F%E4%B8%8D%E6%BC%94%E5%82%BB%E7%99%BD%E7%94%9C%E4%BA%86%23) `117.5K 🔥` `NEW`
1. [巴菲特去世 一个时代结束](https://s.weibo.com/weibo?q=%23%E5%B7%B4%E8%8F%B2%E7%89%B9%E5%8E%BB%E4%B8%96%20%E4%B8%80%E4%B8%AA%E6%97%B6%E4%BB%A3%E7%BB%93%E6%9D%9F%23) `117.4K 🔥` `NEW`
1. [一句谢谢背后是多少token](https://s.weibo.com/weibo?q=%23%E4%B8%80%E5%8F%A5%E8%B0%A2%E8%B0%A2%E8%83%8C%E5%90%8E%E6%98%AF%E5%A4%9A%E5%B0%91token%23) `116.7K 🔥` `NEW`

Updated at 2026-12-02 17:25:56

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
