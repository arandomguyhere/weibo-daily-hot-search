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

1. [女子被领导叫乖宝5年确诊抑郁](https://s.weibo.com/weibo?q=%23%E5%A5%B3%E5%AD%90%E8%A2%AB%E9%A2%86%E5%AF%BC%E5%8F%AB%E4%B9%96%E5%AE%9D5%E5%B9%B4%E7%A1%AE%E8%AF%8A%E6%8A%91%E9%83%81%23) `1.7M 🔥` `NEW`
1. [LGD老板白小纯](https://s.weibo.com/weibo?q=%23LGD%E8%80%81%E6%9D%BF%E7%99%BD%E5%B0%8F%E7%BA%AF%23) `929.8K 🔥` `NEW`
1. [统筹好近中远期发展](https://s.weibo.com/weibo?q=%23%E7%BB%9F%E7%AD%B9%E5%A5%BD%E8%BF%91%E4%B8%AD%E8%BF%9C%E6%9C%9F%E5%8F%91%E5%B1%95%23) `760.2K 🔥` `NEW`
1. [新一代奔驰S级轿车](https://s.weibo.com/weibo?q=%23%E6%96%B0%E4%B8%80%E4%BB%A3%E5%A5%94%E9%A9%B0S%E7%BA%A7%E8%BD%BF%E8%BD%A6%23) `716.2K 🔥` `NEW`
1. [羊年春晚主题不飙生僻字](https://s.weibo.com/weibo?q=%23%E7%BE%8A%E5%B9%B4%E6%98%A5%E6%99%9A%E4%B8%BB%E9%A2%98%E4%B8%8D%E9%A3%99%E7%94%9F%E5%83%BB%E5%AD%97%23) `705.9K 🔥` `NEW`
1. [上海女子买54元彩票中1717万大奖](https://s.weibo.com/weibo?q=%23%E4%B8%8A%E6%B5%B7%E5%A5%B3%E5%AD%90%E4%B9%B054%E5%85%83%E5%BD%A9%E7%A5%A8%E4%B8%AD1717%E4%B8%87%E5%A4%A7%E5%A5%96%23) `677.6K 🔥` `NEW`
1. [杨紫内娱唯一拥有四大平台顶级爆剧](https://s.weibo.com/weibo?q=%23%E6%9D%A8%E7%B4%AB%E5%86%85%E5%A8%B1%E5%94%AF%E4%B8%80%E6%8B%A5%E6%9C%89%E5%9B%9B%E5%A4%A7%E5%B9%B3%E5%8F%B0%E9%A1%B6%E7%BA%A7%E7%88%86%E5%89%A7%23) `605.1K 🔥` `NEW`
1. [LGD老板回应凌杀比赛争议](https://s.weibo.com/weibo?q=%23LGD%E8%80%81%E6%9D%BF%E5%9B%9E%E5%BA%94%E5%87%8C%E6%9D%80%E6%AF%94%E8%B5%9B%E4%BA%89%E8%AE%AE%23) `490.1K 🔥` `NEW`
1. [TikTok强烈反对欧委会罚款决定](https://s.weibo.com/weibo?q=%23TikTok%E5%BC%BA%E7%83%88%E5%8F%8D%E5%AF%B9%E6%AC%A7%E5%A7%94%E4%BC%9A%E7%BD%9A%E6%AC%BE%E5%86%B3%E5%AE%9A%23) `454.2K 🔥` `NEW`
1. [复联5退票率](https://s.weibo.com/weibo?q=%23%E5%A4%8D%E8%81%945%E9%80%80%E7%A5%A8%E7%8E%87%23) `454.0K 🔥` `NEW`
1. [白小纯凌杀被通知延期](https://s.weibo.com/weibo?q=%23%E7%99%BD%E5%B0%8F%E7%BA%AF%E5%87%8C%E6%9D%80%E8%A2%AB%E9%80%9A%E7%9F%A5%E5%BB%B6%E6%9C%9F%23) `452.2K 🔥` `NEW`
1. [字节TikTok被欧盟罚137亿](https://s.weibo.com/weibo?q=%23%E5%AD%97%E8%8A%82TikTok%E8%A2%AB%E6%AC%A7%E7%9B%9F%E7%BD%9A137%E4%BA%BF%23) `449.6K 🔥` `NEW`
1. [童家堡老王 把转会费退给我们](https://s.weibo.com/weibo?q=%23%E7%AB%A5%E5%AE%B6%E5%A0%A1%E8%80%81%E7%8E%8B%20%E6%8A%8A%E8%BD%AC%E4%BC%9A%E8%B4%B9%E9%80%80%E7%BB%99%E6%88%91%E4%BB%AC%23) `446.6K 🔥` `NEW`
1. [伦纳德被曝左膝关节镜手术](https://s.weibo.com/weibo?q=%23%E4%BC%A6%E7%BA%B3%E5%BE%B7%E8%A2%AB%E6%9B%9D%E5%B7%A6%E8%86%9D%E5%85%B3%E8%8A%82%E9%95%9C%E6%89%8B%E6%9C%AF%23) `441.7K 🔥` `NEW`
1. [美光科技业绩](https://s.weibo.com/weibo?q=%23%E7%BE%8E%E5%85%89%E7%A7%91%E6%8A%80%E4%B8%9A%E7%BB%A9%23) `440.2K 🔥` `NEW`
1. [美国四州起诉OpenAI等AI企业](https://s.weibo.com/weibo?q=%23%E7%BE%8E%E5%9B%BD%E5%9B%9B%E5%B7%9E%E8%B5%B7%E8%AF%89OpenAI%E7%AD%89AI%E4%BC%81%E4%B8%9A%23) `439.2K 🔥` `NEW`
1. [国乒女队主教练评价孙颖莎](https://s.weibo.com/weibo?q=%23%E5%9B%BD%E4%B9%92%E5%A5%B3%E9%98%9F%E4%B8%BB%E6%95%99%E7%BB%83%E8%AF%84%E4%BB%B7%E5%AD%99%E9%A2%96%E8%8E%8E%23) `436.7K 🔥` `NEW`
1. [曝许飞厉娜跨年没有双人舞台](https://s.weibo.com/weibo?q=%23%E6%9B%9D%E8%AE%B8%E9%A3%9E%E5%8E%89%E5%A8%9C%E8%B7%A8%E5%B9%B4%E6%B2%A1%E6%9C%89%E5%8F%8C%E4%BA%BA%E8%88%9E%E5%8F%B0%23) `433.0K 🔥` `NEW`
1. [王大陆说我在北京挺好的](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E5%A4%A7%E9%99%86%E8%AF%B4%E6%88%91%E5%9C%A8%E5%8C%97%E4%BA%AC%E6%8C%BA%E5%A5%BD%E7%9A%84%23) `431.4K 🔥` `NEW`
1. [网传西南交大女生向服务员泼咖啡](https://s.weibo.com/weibo?q=%23%E7%BD%91%E4%BC%A0%E8%A5%BF%E5%8D%97%E4%BA%A4%E5%A4%A7%E5%A5%B3%E7%94%9F%E5%90%91%E6%9C%8D%E5%8A%A1%E5%91%98%E6%B3%BC%E5%92%96%E5%95%A1%23) `430.1K 🔥` `NEW`
1. [PEL规则没写禁用S12K](https://s.weibo.com/weibo?q=%23PEL%E8%A7%84%E5%88%99%E6%B2%A1%E5%86%99%E7%A6%81%E7%94%A8S12K%23) `428.1K 🔥` `NEW`
1. [高迪晒账户余额](https://s.weibo.com/weibo?q=%23%E9%AB%98%E8%BF%AA%E6%99%92%E8%B4%A6%E6%88%B7%E4%BD%99%E9%A2%9D%23) `428.0K 🔥` `NEW`
1. [一名中国公民在智利遭枪击身亡](https://s.weibo.com/weibo?q=%23%E4%B8%80%E5%90%8D%E4%B8%AD%E5%9B%BD%E5%85%AC%E6%B0%91%E5%9C%A8%E6%99%BA%E5%88%A9%E9%81%AD%E6%9E%AA%E5%87%BB%E8%BA%AB%E4%BA%A1%23) `359.9K 🔥` `NEW`
1. [LGD置顶](https://s.weibo.com/weibo?q=%23LGD%E7%BD%AE%E9%A1%B6%23) `359.9K 🔥` `NEW`
1. [错抱孩子4年当事人最新发声](https://s.weibo.com/weibo?q=%23%E9%94%99%E6%8A%B1%E5%AD%A9%E5%AD%904%E5%B9%B4%E5%BD%93%E4%BA%8B%E4%BA%BA%E6%9C%80%E6%96%B0%E5%8F%91%E5%A3%B0%23) `315.3K 🔥` `NEW`
1. [皇家阿维拉1比3皇马](https://s.weibo.com/weibo?q=%23%E7%9A%87%E5%AE%B6%E9%98%BF%E7%BB%B4%E6%8B%891%E6%AF%943%E7%9A%87%E9%A9%AC%23) `298.2K 🔥` `NEW`
1. [伊能静回应恩利为什么不住家里](https://s.weibo.com/weibo?q=%23%E4%BC%8A%E8%83%BD%E9%9D%99%E5%9B%9E%E5%BA%94%E6%81%A9%E5%88%A9%E4%B8%BA%E4%BB%80%E4%B9%88%E4%B8%8D%E4%BD%8F%E5%AE%B6%E9%87%8C%23) `297.5K 🔥` `NEW`
1. [山姆店员回应消费者担忧哈尔滨红肠](https://s.weibo.com/weibo?q=%23%E5%B1%B1%E5%A7%86%E5%BA%97%E5%91%98%E5%9B%9E%E5%BA%94%E6%B6%88%E8%B4%B9%E8%80%85%E6%8B%85%E5%BF%A7%E5%93%88%E5%B0%94%E6%BB%A8%E7%BA%A2%E8%82%A0%23) `252.1K 🔥` `NEW`
1. [凌杀压力](https://s.weibo.com/weibo?q=%23%E5%87%8C%E6%9D%80%E5%8E%8B%E5%8A%9B%23) `243.4K 🔥` `NEW`
1. [当地回应博主举报货车被交警质问](https://s.weibo.com/weibo?q=%23%E5%BD%93%E5%9C%B0%E5%9B%9E%E5%BA%94%E5%8D%9A%E4%B8%BB%E4%B8%BE%E6%8A%A5%E8%B4%A7%E8%BD%A6%E8%A2%AB%E4%BA%A4%E8%AD%A6%E8%B4%A8%E9%97%AE%23) `210.3K 🔥` `NEW`
1. [关晓彤回应工作室请高人了](https://s.weibo.com/weibo?q=%23%E5%85%B3%E6%99%93%E5%BD%A4%E5%9B%9E%E5%BA%94%E5%B7%A5%E4%BD%9C%E5%AE%A4%E8%AF%B7%E9%AB%98%E4%BA%BA%E4%BA%86%23) `189.1K 🔥` `NEW`
1. [虞书欣粉丝口碑](https://s.weibo.com/weibo?q=%23%E8%99%9E%E4%B9%A6%E6%AC%A3%E7%B2%89%E4%B8%9D%E5%8F%A3%E7%A2%91%23) `164.5K 🔥` `NEW`
1. [厉娜问马天宇花少找过他吗](https://s.weibo.com/weibo?q=%23%E5%8E%89%E5%A8%9C%E9%97%AE%E9%A9%AC%E5%A4%A9%E5%AE%87%E8%8A%B1%E5%B0%91%E6%89%BE%E8%BF%87%E4%BB%96%E5%90%97%23) `163.9K 🔥` `NEW`
1. [中奖1717万女子坚持买彩票20多年](https://s.weibo.com/weibo?q=%23%E4%B8%AD%E5%A5%961717%E4%B8%87%E5%A5%B3%E5%AD%90%E5%9D%9A%E6%8C%81%E4%B9%B0%E5%BD%A9%E7%A5%A820%E5%A4%9A%E5%B9%B4%23) `162.7K 🔥` `NEW`
1. [狗狗很温柔但坚定拒绝被吹毛](https://s.weibo.com/weibo?q=%23%E7%8B%97%E7%8B%97%E5%BE%88%E6%B8%A9%E6%9F%94%E4%BD%86%E5%9D%9A%E5%AE%9A%E6%8B%92%E7%BB%9D%E8%A2%AB%E5%90%B9%E6%AF%9B%23) `157.2K 🔥` `NEW`
1. [粉丝呼吁PEL官方给LGD道歉](https://s.weibo.com/weibo?q=%23%E7%B2%89%E4%B8%9D%E5%91%BC%E5%90%81PEL%E5%AE%98%E6%96%B9%E7%BB%99LGD%E9%81%93%E6%AD%89%23) `157.2K 🔥` `NEW`
1. [杨洋手握5部以上爆剧](https://s.weibo.com/weibo?q=%23%E6%9D%A8%E6%B4%8B%E6%89%8B%E6%8F%A15%E9%83%A8%E4%BB%A5%E4%B8%8A%E7%88%86%E5%89%A7%23) `157.1K 🔥` `NEW`
1. [英伟达市值大增3520亿美元](https://s.weibo.com/weibo?q=%23%E8%8B%B1%E4%BC%9F%E8%BE%BE%E5%B8%82%E5%80%BC%E5%A4%A7%E5%A2%9E3520%E4%BA%BF%E7%BE%8E%E5%85%83%23) `157.0K 🔥` `NEW`
1. [DeepSeek投资一家新成立公司的原因](https://s.weibo.com/weibo?q=%23DeepSeek%E6%8A%95%E8%B5%84%E4%B8%80%E5%AE%B6%E6%96%B0%E6%88%90%E7%AB%8B%E5%85%AC%E5%8F%B8%E7%9A%84%E5%8E%9F%E5%9B%A0%23) `156.9K 🔥` `NEW`
1. [智驾免费将成历史](https://s.weibo.com/weibo?q=%23%E6%99%BA%E9%A9%BE%E5%85%8D%E8%B4%B9%E5%B0%86%E6%88%90%E5%8E%86%E5%8F%B2%23) `475.2K 🔥` `+339%`
1. [王大陆](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E5%A4%A7%E9%99%86%23) `448.9K 🔥` `+350%`
1. [苹果收紧Apple账户限制](https://s.weibo.com/weibo?q=%23%E8%8B%B9%E6%9E%9C%E6%94%B6%E7%B4%A7Apple%E8%B4%A6%E6%88%B7%E9%99%90%E5%88%B6%23) `443.4K 🔥` `+420%`
1. [后会友期正片删光文王线](https://s.weibo.com/weibo?q=%23%E5%90%8E%E4%BC%9A%E5%8F%8B%E6%9C%9F%E6%AD%A3%E7%89%87%E5%88%A0%E5%85%89%E6%96%87%E7%8E%8B%E7%BA%BF%23) `435.1K 🔥` `+38%`
1. [怪不得老一辈觉得考公简单](https://s.weibo.com/weibo?q=%23%E6%80%AA%E4%B8%8D%E5%BE%97%E8%80%81%E4%B8%80%E8%BE%88%E8%A7%89%E5%BE%97%E8%80%83%E5%85%AC%E7%AE%80%E5%8D%95%23) `363.0K 🔥` `+322%`
1. [中国人更瘦却更易得糖尿病](https://s.weibo.com/weibo?q=%23%E4%B8%AD%E5%9B%BD%E4%BA%BA%E6%9B%B4%E7%98%A6%E5%8D%B4%E6%9B%B4%E6%98%93%E5%BE%97%E7%B3%96%E5%B0%BF%E7%97%85%23) `359.9K 🔥` `+324%`
1. [死亡数月留学生曾向校方发性内容邮件](https://s.weibo.com/weibo?q=%23%E6%AD%BB%E4%BA%A1%E6%95%B0%E6%9C%88%E7%95%99%E5%AD%A6%E7%94%9F%E6%9B%BE%E5%90%91%E6%A0%A1%E6%96%B9%E5%8F%91%E6%80%A7%E5%86%85%E5%AE%B9%E9%82%AE%E4%BB%B6%23) `359.9K 🔥` `+319%`
1. [凌杀回应白小纯赢了](https://s.weibo.com/weibo?q=%23%E5%87%8C%E6%9D%80%E5%9B%9E%E5%BA%94%E7%99%BD%E5%B0%8F%E7%BA%AF%E8%B5%A2%E4%BA%86%23) `344.4K 🔥` `+304%`
1. [狗子去医院看病遇见狮子出尽洋相](https://s.weibo.com/weibo?q=%23%E7%8B%97%E5%AD%90%E5%8E%BB%E5%8C%BB%E9%99%A2%E7%9C%8B%E7%97%85%E9%81%87%E8%A7%81%E7%8B%AE%E5%AD%90%E5%87%BA%E5%B0%BD%E6%B4%8B%E7%9B%B8%23) `244.7K 🔥` `+189%`
1. [薛记炒货被韩国人包围了](https://s.weibo.com/weibo?q=%23%E8%96%9B%E8%AE%B0%E7%82%92%E8%B4%A7%E8%A2%AB%E9%9F%A9%E5%9B%BD%E4%BA%BA%E5%8C%85%E5%9B%B4%E4%BA%86%23) `243.1K 🔥` `+187%`
1. [云初令大结局口碑](https://s.weibo.com/weibo?q=%23%E4%BA%91%E5%88%9D%E4%BB%A4%E5%A4%A7%E7%BB%93%E5%B1%80%E5%8F%A3%E7%A2%91%23) `157.1K 🔥` `+85%`
1. [官方通报哈尔滨猪肉事件](https://s.weibo.com/weibo?q=%23%E5%AE%98%E6%96%B9%E9%80%9A%E6%8A%A5%E5%93%88%E5%B0%94%E6%BB%A8%E7%8C%AA%E8%82%89%E4%BA%8B%E4%BB%B6%23) `445.5K 🔥`

Updated at 2026-12-18 09:41:07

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
