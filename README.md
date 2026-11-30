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

1. [一元人民币上66岁贵州女子回应](https://s.weibo.com/weibo?q=%23%E4%B8%80%E5%85%83%E4%BA%BA%E6%B0%91%E5%B8%81%E4%B8%8A66%E5%B2%81%E8%B4%B5%E5%B7%9E%E5%A5%B3%E5%AD%90%E5%9B%9E%E5%BA%94%23) `1.2M 🔥` `NEW`
1. [上迪捡14万戒指事件双方已和解](https://s.weibo.com/weibo?q=%23%E4%B8%8A%E8%BF%AA%E6%8D%A114%E4%B8%87%E6%88%92%E6%8C%87%E4%BA%8B%E4%BB%B6%E5%8F%8C%E6%96%B9%E5%B7%B2%E5%92%8C%E8%A7%A3%23) `868.8K 🔥` `NEW`
1. [用高水平法治护航新质生产力发展](https://s.weibo.com/weibo?q=%23%E7%94%A8%E9%AB%98%E6%B0%B4%E5%B9%B3%E6%B3%95%E6%B2%BB%E6%8A%A4%E8%88%AA%E6%96%B0%E8%B4%A8%E7%94%9F%E4%BA%A7%E5%8A%9B%E5%8F%91%E5%B1%95%23) `705.0K 🔥` `NEW`
1. [广东接连诞生2个哪吒宝宝](https://s.weibo.com/weibo?q=%23%E5%B9%BF%E4%B8%9C%E6%8E%A5%E8%BF%9E%E8%AF%9E%E7%94%9F2%E4%B8%AA%E5%93%AA%E5%90%92%E5%AE%9D%E5%AE%9D%23) `586.0K 🔥` `NEW`
1. [女子救命药被跑腿放电梯遭男子偷走](https://s.weibo.com/weibo?q=%23%E5%A5%B3%E5%AD%90%E6%95%91%E5%91%BD%E8%8D%AF%E8%A2%AB%E8%B7%91%E8%85%BF%E6%94%BE%E7%94%B5%E6%A2%AF%E9%81%AD%E7%94%B7%E5%AD%90%E5%81%B7%E8%B5%B0%23) `565.7K 🔥` `NEW`
1. [张萌根本没有删马天宇](https://s.weibo.com/weibo?q=%23%E5%BC%A0%E8%90%8C%E6%A0%B9%E6%9C%AC%E6%B2%A1%E6%9C%89%E5%88%A0%E9%A9%AC%E5%A4%A9%E5%AE%87%23) `482.7K 🔥` `NEW`
1. [家长驾车入校撞伤11岁学生](https://s.weibo.com/weibo?q=%23%E5%AE%B6%E9%95%BF%E9%A9%BE%E8%BD%A6%E5%85%A5%E6%A0%A1%E6%92%9E%E4%BC%A411%E5%B2%81%E5%AD%A6%E7%94%9F%23) `436.5K 🔥` `NEW`
1. [4500亿元国家队资金扫货A股](https://s.weibo.com/weibo?q=%234500%E4%BA%BF%E5%85%83%E5%9B%BD%E5%AE%B6%E9%98%9F%E8%B5%84%E9%87%91%E6%89%AB%E8%B4%A7A%E8%82%A1%23) `357.2K 🔥` `NEW`
1. [法令纹女王把许飞解读成精神男人](https://s.weibo.com/weibo?q=%23%E6%B3%95%E4%BB%A4%E7%BA%B9%E5%A5%B3%E7%8E%8B%E6%8A%8A%E8%AE%B8%E9%A3%9E%E8%A7%A3%E8%AF%BB%E6%88%90%E7%B2%BE%E7%A5%9E%E7%94%B7%E4%BA%BA%23) `284.0K 🔥` `NEW`
1. [巴基斯坦航天员为何只待5天](https://s.weibo.com/weibo?q=%23%E5%B7%B4%E5%9F%BA%E6%96%AF%E5%9D%A6%E8%88%AA%E5%A4%A9%E5%91%98%E4%B8%BA%E4%BD%95%E5%8F%AA%E5%BE%855%E5%A4%A9%23) `282.4K 🔥` `NEW`
1. [王力宏李靓蕾出庭](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E5%8A%9B%E5%AE%8F%E6%9D%8E%E9%9D%93%E8%95%BE%E5%87%BA%E5%BA%AD%23) `282.2K 🔥` `NEW`
1. [何炅 内娱12月最忙之人](https://s.weibo.com/weibo?q=%23%E4%BD%95%E7%82%85%20%E5%86%85%E5%A8%B112%E6%9C%88%E6%9C%80%E5%BF%99%E4%B9%8B%E4%BA%BA%23) `279.8K 🔥` `NEW`
1. [台湾是中国的一个省没有总统选举](https://s.weibo.com/weibo?q=%23%E5%8F%B0%E6%B9%BE%E6%98%AF%E4%B8%AD%E5%9B%BD%E7%9A%84%E4%B8%80%E4%B8%AA%E7%9C%81%E6%B2%A1%E6%9C%89%E6%80%BB%E7%BB%9F%E9%80%89%E4%B8%BE%23) `278.3K 🔥` `NEW`
1. [两女子诬告强奸被判实刑](https://s.weibo.com/weibo?q=%23%E4%B8%A4%E5%A5%B3%E5%AD%90%E8%AF%AC%E5%91%8A%E5%BC%BA%E5%A5%B8%E8%A2%AB%E5%88%A4%E5%AE%9E%E5%88%91%23) `276.1K 🔥` `NEW`
1. [奈雪创始人夫妇被传资不抵税](https://s.weibo.com/weibo?q=%23%E5%A5%88%E9%9B%AA%E5%88%9B%E5%A7%8B%E4%BA%BA%E5%A4%AB%E5%A6%87%E8%A2%AB%E4%BC%A0%E8%B5%84%E4%B8%8D%E6%8A%B5%E7%A8%8E%23) `274.7K 🔥` `NEW`
1. [许飞踢狗只是一首诗](https://s.weibo.com/weibo?q=%23%E8%AE%B8%E9%A3%9E%E8%B8%A2%E7%8B%97%E5%8F%AA%E6%98%AF%E4%B8%80%E9%A6%96%E8%AF%97%23) `274.1K 🔥` `NEW`
1. [林更新把成毅合照放C位](https://s.weibo.com/weibo?q=%23%E6%9E%97%E6%9B%B4%E6%96%B0%E6%8A%8A%E6%88%90%E6%AF%85%E5%90%88%E7%85%A7%E6%94%BEC%E4%BD%8D%23) `272.7K 🔥` `NEW`
1. [白小纯休赛期试训](https://s.weibo.com/weibo?q=%23%E7%99%BD%E5%B0%8F%E7%BA%AF%E4%BC%91%E8%B5%9B%E6%9C%9F%E8%AF%95%E8%AE%AD%23) `261.2K 🔥` `NEW`
1. [红果AI短剧已经进化到这种水平了](https://s.weibo.com/weibo?q=%23%E7%BA%A2%E6%9E%9CAI%E7%9F%AD%E5%89%A7%E5%B7%B2%E7%BB%8F%E8%BF%9B%E5%8C%96%E5%88%B0%E8%BF%99%E7%A7%8D%E6%B0%B4%E5%B9%B3%E4%BA%86%23) `252.5K 🔥` `NEW`
1. [26岁设计师猝死办公室未认定工伤](https://s.weibo.com/weibo?q=%2326%E5%B2%81%E8%AE%BE%E8%AE%A1%E5%B8%88%E7%8C%9D%E6%AD%BB%E5%8A%9E%E5%85%AC%E5%AE%A4%E6%9C%AA%E8%AE%A4%E5%AE%9A%E5%B7%A5%E4%BC%A4%23) `250.5K 🔥` `NEW`
1. [女子推购物车撞击自动泊车车辆](https://s.weibo.com/weibo?q=%23%E5%A5%B3%E5%AD%90%E6%8E%A8%E8%B4%AD%E7%89%A9%E8%BD%A6%E6%92%9E%E5%87%BB%E8%87%AA%E5%8A%A8%E6%B3%8A%E8%BD%A6%E8%BD%A6%E8%BE%86%23) `250.2K 🔥` `NEW`
1. [曝后续节目文吉儿将彻底不会出现](https://s.weibo.com/weibo?q=%23%E6%9B%9D%E5%90%8E%E7%BB%AD%E8%8A%82%E7%9B%AE%E6%96%87%E5%90%89%E5%84%BF%E5%B0%86%E5%BD%BB%E5%BA%95%E4%B8%8D%E4%BC%9A%E5%87%BA%E7%8E%B0%23) `244.4K 🔥` `NEW`
1. [第五人格](https://s.weibo.com/weibo?q=%23%E7%AC%AC%E4%BA%94%E4%BA%BA%E6%A0%BC%23) `244.3K 🔥` `NEW`
1. [后会友期 法令纹女王](https://s.weibo.com/weibo?q=%23%E5%90%8E%E4%BC%9A%E5%8F%8B%E6%9C%9F%20%E6%B3%95%E4%BB%A4%E7%BA%B9%E5%A5%B3%E7%8E%8B%23) `240.9K 🔥` `NEW`
1. [白小纯微信难加](https://s.weibo.com/weibo?q=%23%E7%99%BD%E5%B0%8F%E7%BA%AF%E5%BE%AE%E4%BF%A1%E9%9A%BE%E5%8A%A0%23) `238.0K 🔥` `NEW`
1. [妈妈重启人生反方是妈妈](https://s.weibo.com/weibo?q=%23%E5%A6%88%E5%A6%88%E9%87%8D%E5%90%AF%E4%BA%BA%E7%94%9F%E5%8F%8D%E6%96%B9%E6%98%AF%E5%A6%88%E5%A6%88%23) `231.8K 🔥` `NEW`
1. [网红财商导师梭哈哥已被刑拘](https://s.weibo.com/weibo?q=%23%E7%BD%91%E7%BA%A2%E8%B4%A2%E5%95%86%E5%AF%BC%E5%B8%88%E6%A2%AD%E5%93%88%E5%93%A5%E5%B7%B2%E8%A2%AB%E5%88%91%E6%8B%98%23) `218.1K 🔥` `NEW`
1. [李锐女儿18岁了](https://s.weibo.com/weibo?q=%23%E6%9D%8E%E9%94%90%E5%A5%B3%E5%84%BF18%E5%B2%81%E4%BA%86%23) `215.5K 🔥` `NEW`
1. [曝Tarzan转会期遇阻](https://s.weibo.com/weibo?q=%23%E6%9B%9DTarzan%E8%BD%AC%E4%BC%9A%E6%9C%9F%E9%81%87%E9%98%BB%23) `209.6K 🔥` `NEW`
1. [2026中国企业500强发布](https://s.weibo.com/weibo?q=%232026%E4%B8%AD%E5%9B%BD%E4%BC%81%E4%B8%9A500%E5%BC%BA%E5%8F%91%E5%B8%83%23) `198.6K 🔥` `NEW`
1. [Tarzan转会期多路爆料](https://s.weibo.com/weibo?q=%23Tarzan%E8%BD%AC%E4%BC%9A%E6%9C%9F%E5%A4%9A%E8%B7%AF%E7%88%86%E6%96%99%23) `196.7K 🔥` `NEW`
1. [段宜恩和老婆合照](https://s.weibo.com/weibo?q=%23%E6%AE%B5%E5%AE%9C%E6%81%A9%E5%92%8C%E8%80%81%E5%A9%86%E5%90%88%E7%85%A7%23) `196.5K 🔥` `NEW`
1. [无法接受几千块拿去玩一下子花掉](https://s.weibo.com/weibo?q=%23%E6%97%A0%E6%B3%95%E6%8E%A5%E5%8F%97%E5%87%A0%E5%8D%83%E5%9D%97%E6%8B%BF%E5%8E%BB%E7%8E%A9%E4%B8%80%E4%B8%8B%E5%AD%90%E8%8A%B1%E6%8E%89%23) `194.5K 🔥` `NEW`
1. [范丞丞胸部健身痕迹](https://s.weibo.com/weibo?q=%23%E8%8C%83%E4%B8%9E%E4%B8%9E%E8%83%B8%E9%83%A8%E5%81%A5%E8%BA%AB%E7%97%95%E8%BF%B9%23) `193.7K 🔥` `NEW`
1. [朋友四十岁存三四百万后不工作](https://s.weibo.com/weibo?q=%23%E6%9C%8B%E5%8F%8B%E5%9B%9B%E5%8D%81%E5%B2%81%E5%AD%98%E4%B8%89%E5%9B%9B%E7%99%BE%E4%B8%87%E5%90%8E%E4%B8%8D%E5%B7%A5%E4%BD%9C%23) `188.0K 🔥` `NEW`
1. [王力宏李靓蕾互指对方不遵守裁定](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E5%8A%9B%E5%AE%8F%E6%9D%8E%E9%9D%93%E8%95%BE%E4%BA%92%E6%8C%87%E5%AF%B9%E6%96%B9%E4%B8%8D%E9%81%B5%E5%AE%88%E8%A3%81%E5%AE%9A%23) `187.7K 🔥` `NEW`
1. [还珠格格当年真是好正常的剧情](https://s.weibo.com/weibo?q=%23%E8%BF%98%E7%8F%A0%E6%A0%BC%E6%A0%BC%E5%BD%93%E5%B9%B4%E7%9C%9F%E6%98%AF%E5%A5%BD%E6%AD%A3%E5%B8%B8%E7%9A%84%E5%89%A7%E6%83%85%23) `181.9K 🔥` `NEW`
1. [李晓霞回复陈梦](https://s.weibo.com/weibo?q=%23%E6%9D%8E%E6%99%93%E9%9C%9E%E5%9B%9E%E5%A4%8D%E9%99%88%E6%A2%A6%23) `169.4K 🔥` `NEW`
1. [国乒vs中国香港阵容出炉](https://s.weibo.com/weibo?q=%23%E5%9B%BD%E4%B9%92vs%E4%B8%AD%E5%9B%BD%E9%A6%99%E6%B8%AF%E9%98%B5%E5%AE%B9%E5%87%BA%E7%82%89%23) `166.5K 🔥` `NEW`
1. [朱自清父亲被指纳妾挪用公款](https://s.weibo.com/weibo?q=%23%E6%9C%B1%E8%87%AA%E6%B8%85%E7%88%B6%E4%BA%B2%E8%A2%AB%E6%8C%87%E7%BA%B3%E5%A6%BE%E6%8C%AA%E7%94%A8%E5%85%AC%E6%AC%BE%23) `162.2K 🔥` `NEW`
1. [张馨予说健身拿到大结果了](https://s.weibo.com/weibo?q=%23%E5%BC%A0%E9%A6%A8%E4%BA%88%E8%AF%B4%E5%81%A5%E8%BA%AB%E6%8B%BF%E5%88%B0%E5%A4%A7%E7%BB%93%E6%9E%9C%E4%BA%86%23) `151.6K 🔥` `NEW`
1. [实习医生破坏门锁逼女同事用偷拍厕所](https://s.weibo.com/weibo?q=%23%E5%AE%9E%E4%B9%A0%E5%8C%BB%E7%94%9F%E7%A0%B4%E5%9D%8F%E9%97%A8%E9%94%81%E9%80%BC%E5%A5%B3%E5%90%8C%E4%BA%8B%E7%94%A8%E5%81%B7%E6%8B%8D%E5%8E%95%E6%89%80%23) `137.9K 🔥` `NEW`
1. [粉丝反对JackeyLove去BLG](https://s.weibo.com/weibo?q=%23%E7%B2%89%E4%B8%9D%E5%8F%8D%E5%AF%B9JackeyLove%E5%8E%BBBLG%23) `131.7K 🔥` `NEW`
1. [女友去世后小伙身亡遗体已找到](https://s.weibo.com/weibo?q=%23%E5%A5%B3%E5%8F%8B%E5%8E%BB%E4%B8%96%E5%90%8E%E5%B0%8F%E4%BC%99%E8%BA%AB%E4%BA%A1%E9%81%97%E4%BD%93%E5%B7%B2%E6%89%BE%E5%88%B0%23) `131.6K 🔥` `NEW`
1. [长期喝白开水与长期喝茶的身体差别](https://s.weibo.com/weibo?q=%23%E9%95%BF%E6%9C%9F%E5%96%9D%E7%99%BD%E5%BC%80%E6%B0%B4%E4%B8%8E%E9%95%BF%E6%9C%9F%E5%96%9D%E8%8C%B6%E7%9A%84%E8%BA%AB%E4%BD%93%E5%B7%AE%E5%88%AB%23) `131.4K 🔥` `NEW`
1. [陈梦邓亚萍李晓霞同框](https://s.weibo.com/weibo?q=%23%E9%99%88%E6%A2%A6%E9%82%93%E4%BA%9A%E8%90%8D%E6%9D%8E%E6%99%93%E9%9C%9E%E5%90%8C%E6%A1%86%23) `131.3K 🔥` `NEW`
1. [张雪计划年底给所有员工发1瓶茅台](https://s.weibo.com/weibo?q=%23%E5%BC%A0%E9%9B%AA%E8%AE%A1%E5%88%92%E5%B9%B4%E5%BA%95%E7%BB%99%E6%89%80%E6%9C%89%E5%91%98%E5%B7%A5%E5%8F%911%E7%93%B6%E8%8C%85%E5%8F%B0%23) `129.0K 🔥` `NEW`
1. [明星跨年演唱会阵容](https://s.weibo.com/weibo?q=%23%E6%98%8E%E6%98%9F%E8%B7%A8%E5%B9%B4%E6%BC%94%E5%94%B1%E4%BC%9A%E9%98%B5%E5%AE%B9%23) `128.7K 🔥` `NEW`
1. [茅台回应张雪](https://s.weibo.com/weibo?q=%23%E8%8C%85%E5%8F%B0%E5%9B%9E%E5%BA%94%E5%BC%A0%E9%9B%AA%23) `128.3K 🔥` `NEW`
1. [宋雨琦跑步摔了](https://s.weibo.com/weibo?q=%23%E5%AE%8B%E9%9B%A8%E7%90%A6%E8%B7%91%E6%AD%A5%E6%91%94%E4%BA%86%23) `122.7K 🔥` `NEW`

Updated at 2026-11-30 17:50:52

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
