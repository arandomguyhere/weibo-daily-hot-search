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

1. [羊年春晚官宣](https://s.weibo.com/weibo?q=%23%E7%BE%8A%E5%B9%B4%E6%98%A5%E6%99%9A%E5%AE%98%E5%AE%A3%23) `1.6M 🔥` `NEW`
1. [高市早苗直呼意大利总理名字引群嘲](https://s.weibo.com/weibo?q=%23%E9%AB%98%E5%B8%82%E6%97%A9%E8%8B%97%E7%9B%B4%E5%91%BC%E6%84%8F%E5%A4%A7%E5%88%A9%E6%80%BB%E7%90%86%E5%90%8D%E5%AD%97%E5%BC%95%E7%BE%A4%E5%98%B2%23) `925.0K 🔥` `NEW`
1. [全国统一大市场破壁垒畅循环](https://s.weibo.com/weibo?q=%23%E5%85%A8%E5%9B%BD%E7%BB%9F%E4%B8%80%E5%A4%A7%E5%B8%82%E5%9C%BA%E7%A0%B4%E5%A3%81%E5%9E%92%E7%95%85%E5%BE%AA%E7%8E%AF%23) `735.1K 🔥` `NEW`
1. [13万华系超级纯电轿车埃安Ray7](https://s.weibo.com/weibo?q=%2313%E4%B8%87%E5%8D%8E%E7%B3%BB%E8%B6%85%E7%BA%A7%E7%BA%AF%E7%94%B5%E8%BD%BF%E8%BD%A6%E5%9F%83%E5%AE%89Ray7%23) `628.9K 🔥` `NEW`
1. [NBA交易](https://s.weibo.com/weibo?q=%23NBA%E4%BA%A4%E6%98%93%23) `578.9K 🔥` `NEW`
1. [印度女演员感叹凌晨1点中国这么安全](https://s.weibo.com/weibo?q=%23%E5%8D%B0%E5%BA%A6%E5%A5%B3%E6%BC%94%E5%91%98%E6%84%9F%E5%8F%B9%E5%87%8C%E6%99%A81%E7%82%B9%E4%B8%AD%E5%9B%BD%E8%BF%99%E4%B9%88%E5%AE%89%E5%85%A8%23) `564.0K 🔥` `NEW`
1. [青稚比白小纯还在乎白小纯](https://s.weibo.com/weibo?q=%23%E9%9D%92%E7%A8%9A%E6%AF%94%E7%99%BD%E5%B0%8F%E7%BA%AF%E8%BF%98%E5%9C%A8%E4%B9%8E%E7%99%BD%E5%B0%8F%E7%BA%AF%23) `551.7K 🔥` `NEW`
1. [来星光大赏聊点同频的](https://s.weibo.com/weibo?q=%23%E6%9D%A5%E6%98%9F%E5%85%89%E5%A4%A7%E8%B5%8F%E8%81%8A%E7%82%B9%E5%90%8C%E9%A2%91%E7%9A%84%23) `526.8K 🔥` `NEW`
1. [特朗普说美国不卖中国也能造好芯片](https://s.weibo.com/weibo?q=%23%E7%89%B9%E6%9C%97%E6%99%AE%E8%AF%B4%E7%BE%8E%E5%9B%BD%E4%B8%8D%E5%8D%96%E4%B8%AD%E5%9B%BD%E4%B9%9F%E8%83%BD%E9%80%A0%E5%A5%BD%E8%8A%AF%E7%89%87%23) `526.3K 🔥` `NEW`
1. [心肌炎前期易被误认为感冒](https://s.weibo.com/weibo?q=%23%E5%BF%83%E8%82%8C%E7%82%8E%E5%89%8D%E6%9C%9F%E6%98%93%E8%A2%AB%E8%AF%AF%E8%AE%A4%E4%B8%BA%E6%84%9F%E5%86%92%23) `401.1K 🔥` `NEW`
1. [羊年春晚主题3个字含声旁羊](https://s.weibo.com/weibo?q=%23%E7%BE%8A%E5%B9%B4%E6%98%A5%E6%99%9A%E4%B8%BB%E9%A2%983%E4%B8%AA%E5%AD%97%E5%90%AB%E5%A3%B0%E6%97%81%E7%BE%8A%23) `333.1K 🔥` `NEW`
1. [现在就出发](https://s.weibo.com/weibo?q=%23%E7%8E%B0%E5%9C%A8%E5%B0%B1%E5%87%BA%E5%8F%91%23) `333.1K 🔥` `NEW`
1. [青稚觉得白小纯应该跟自己道歉](https://s.weibo.com/weibo?q=%23%E9%9D%92%E7%A8%9A%E8%A7%89%E5%BE%97%E7%99%BD%E5%B0%8F%E7%BA%AF%E5%BA%94%E8%AF%A5%E8%B7%9F%E8%87%AA%E5%B7%B1%E9%81%93%E6%AD%89%23) `333.1K 🔥` `NEW`
1. [性商教母被罚后改名继续授课](https://s.weibo.com/weibo?q=%23%E6%80%A7%E5%95%86%E6%95%99%E6%AF%8D%E8%A2%AB%E7%BD%9A%E5%90%8E%E6%94%B9%E5%90%8D%E7%BB%A7%E7%BB%AD%E6%8E%88%E8%AF%BE%23) `333.1K 🔥` `NEW`
1. [后会友期](https://s.weibo.com/weibo?q=%23%E5%90%8E%E4%BC%9A%E5%8F%8B%E6%9C%9F%23) `333.1K 🔥` `NEW`
1. [刘恺威女友说不会见小糯米](https://s.weibo.com/weibo?q=%23%E5%88%98%E6%81%BA%E5%A8%81%E5%A5%B3%E5%8F%8B%E8%AF%B4%E4%B8%8D%E4%BC%9A%E8%A7%81%E5%B0%8F%E7%B3%AF%E7%B1%B3%23) `333.1K 🔥` `NEW`
1. [伞稚](https://s.weibo.com/weibo?q=%23%E4%BC%9E%E7%A8%9A%23) `333.1K 🔥` `NEW`
1. [C罗嘲笑球场安保又矮又胖](https://s.weibo.com/weibo?q=%23C%E7%BD%97%E5%98%B2%E7%AC%91%E7%90%83%E5%9C%BA%E5%AE%89%E4%BF%9D%E5%8F%88%E7%9F%AE%E5%8F%88%E8%83%96%23) `333.0K 🔥` `NEW`
1. [掘金甩掉戈登的7530万合同](https://s.weibo.com/weibo?q=%23%E6%8E%98%E9%87%91%E7%94%A9%E6%8E%89%E6%88%88%E7%99%BB%E7%9A%847530%E4%B8%87%E5%90%88%E5%90%8C%23) `333.0K 🔥` `NEW`
1. [后会友期下期易立竞来了](https://s.weibo.com/weibo?q=%23%E5%90%8E%E4%BC%9A%E5%8F%8B%E6%9C%9F%E4%B8%8B%E6%9C%9F%E6%98%93%E7%AB%8B%E7%AB%9E%E6%9D%A5%E4%BA%86%23) `333.0K 🔥` `NEW`
1. [新国标充电宝成本最高涨25%](https://s.weibo.com/weibo?q=%23%E6%96%B0%E5%9B%BD%E6%A0%87%E5%85%85%E7%94%B5%E5%AE%9D%E6%88%90%E6%9C%AC%E6%9C%80%E9%AB%98%E6%B6%A825%25%23) `333.0K 🔥` `NEW`
1. [王鹤棣疑似在宇闪回应谣言](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E9%B9%A4%E6%A3%A3%E7%96%91%E4%BC%BC%E5%9C%A8%E5%AE%87%E9%97%AA%E5%9B%9E%E5%BA%94%E8%B0%A3%E8%A8%80%23) `333.0K 🔥` `NEW`
1. [工资到账先还一堆月付](https://s.weibo.com/weibo?q=%23%E5%B7%A5%E8%B5%84%E5%88%B0%E8%B4%A6%E5%85%88%E8%BF%98%E4%B8%80%E5%A0%86%E6%9C%88%E4%BB%98%23) `333.0K 🔥` `NEW`
1. [刺死辱母者于欢十年后现状](https://s.weibo.com/weibo?q=%23%E5%88%BA%E6%AD%BB%E8%BE%B1%E6%AF%8D%E8%80%85%E4%BA%8E%E6%AC%A2%E5%8D%81%E5%B9%B4%E5%90%8E%E7%8E%B0%E7%8A%B6%23) `310.9K 🔥` `NEW`
1. [养了近4年发现孩子非亲生](https://s.weibo.com/weibo?q=%23%E5%85%BB%E4%BA%86%E8%BF%914%E5%B9%B4%E5%8F%91%E7%8E%B0%E5%AD%A9%E5%AD%90%E9%9D%9E%E4%BA%B2%E7%94%9F%23) `281.2K 🔥` `NEW`
1. [云初令结局不会是一场梦吧](https://s.weibo.com/weibo?q=%23%E4%BA%91%E5%88%9D%E4%BB%A4%E7%BB%93%E5%B1%80%E4%B8%8D%E4%BC%9A%E6%98%AF%E4%B8%80%E5%9C%BA%E6%A2%A6%E5%90%A7%23) `281.0K 🔥` `NEW`
1. [广东的湿冷是直钻骨子里的](https://s.weibo.com/weibo?q=%23%E5%B9%BF%E4%B8%9C%E7%9A%84%E6%B9%BF%E5%86%B7%E6%98%AF%E7%9B%B4%E9%92%BB%E9%AA%A8%E5%AD%90%E9%87%8C%E7%9A%84%23) `280.5K 🔥` `NEW`
1. [李在明辟谣夫人戴1亿韩元手链](https://s.weibo.com/weibo?q=%23%E6%9D%8E%E5%9C%A8%E6%98%8E%E8%BE%9F%E8%B0%A3%E5%A4%AB%E4%BA%BA%E6%88%B41%E4%BA%BF%E9%9F%A9%E5%85%83%E6%89%8B%E9%93%BE%23) `280.3K 🔥` `NEW`
1. [敷尔佳新TVC水光感溢出屏幕](https://s.weibo.com/weibo?q=%23%E6%95%B7%E5%B0%94%E4%BD%B3%E6%96%B0TVC%E6%B0%B4%E5%85%89%E6%84%9F%E6%BA%A2%E5%87%BA%E5%B1%8F%E5%B9%95%23) `279.8K 🔥` `NEW`
1. [火箭雄鹿爆发冲突](https://s.weibo.com/weibo?q=%23%E7%81%AB%E7%AE%AD%E9%9B%84%E9%B9%BF%E7%88%86%E5%8F%91%E5%86%B2%E7%AA%81%23) `279.6K 🔥` `NEW`
1. [小米18冰雪大世界开园实拍](https://s.weibo.com/weibo?q=%23%E5%B0%8F%E7%B1%B318%E5%86%B0%E9%9B%AA%E5%A4%A7%E4%B8%96%E7%95%8C%E5%BC%80%E5%9B%AD%E5%AE%9E%E6%8B%8D%23) `279.0K 🔥` `NEW`
1. [东契奇单节31分](https://s.weibo.com/weibo?q=%23%E4%B8%9C%E5%A5%91%E5%A5%87%E5%8D%95%E8%8A%8231%E5%88%86%23) `278.7K 🔥` `NEW`
1. [许飞问厉娜破镜是否可以重圆](https://s.weibo.com/weibo?q=%23%E8%AE%B8%E9%A3%9E%E9%97%AE%E5%8E%89%E5%A8%9C%E7%A0%B4%E9%95%9C%E6%98%AF%E5%90%A6%E5%8F%AF%E4%BB%A5%E9%87%8D%E5%9C%86%23) `278.6K 🔥` `NEW`
1. [孩子越养才越有感情](https://s.weibo.com/weibo?q=%23%E5%AD%A9%E5%AD%90%E8%B6%8A%E5%85%BB%E6%89%8D%E8%B6%8A%E6%9C%89%E6%84%9F%E6%83%85%23) `246.3K 🔥` `NEW`
1. [后会友期海报消失的王子璇文吉儿](https://s.weibo.com/weibo?q=%23%E5%90%8E%E4%BC%9A%E5%8F%8B%E6%9C%9F%E6%B5%B7%E6%8A%A5%E6%B6%88%E5%A4%B1%E7%9A%84%E7%8E%8B%E5%AD%90%E7%92%87%E6%96%87%E5%90%89%E5%84%BF%23) `246.2K 🔥` `NEW`
1. [TES官宣Creme离队](https://s.weibo.com/weibo?q=%23TES%E5%AE%98%E5%AE%A3Creme%E7%A6%BB%E9%98%9F%23) `245.7K 🔥` `NEW`
1. [日食记 AI陷阱](https://s.weibo.com/weibo?q=%23%E6%97%A5%E9%A3%9F%E8%AE%B0%20AI%E9%99%B7%E9%98%B1%23) `233.1K 🔥` `NEW`
1. [各行各业今年有自己的大结果了](https://s.weibo.com/weibo?q=%23%E5%90%84%E8%A1%8C%E5%90%84%E4%B8%9A%E4%BB%8A%E5%B9%B4%E6%9C%89%E8%87%AA%E5%B7%B1%E7%9A%84%E5%A4%A7%E7%BB%93%E6%9E%9C%E4%BA%86%23) `232.5K 🔥` `NEW`
1. [PEL春季赛转会期开放公告](https://s.weibo.com/weibo?q=%23PEL%E6%98%A5%E5%AD%A3%E8%B5%9B%E8%BD%AC%E4%BC%9A%E6%9C%9F%E5%BC%80%E6%94%BE%E5%85%AC%E5%91%8A%23) `230.3K 🔥` `NEW`
1. [食品行内人爆料惊天内幕](https://s.weibo.com/weibo?q=%23%E9%A3%9F%E5%93%81%E8%A1%8C%E5%86%85%E4%BA%BA%E7%88%86%E6%96%99%E6%83%8A%E5%A4%A9%E5%86%85%E5%B9%95%23) `226.8K 🔥` `NEW`
1. [王鹤棣徐若晗都不是艺名](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E9%B9%A4%E6%A3%A3%E5%BE%90%E8%8B%A5%E6%99%97%E9%83%BD%E4%B8%8D%E6%98%AF%E8%89%BA%E5%90%8D%23) `220.7K 🔥` `NEW`
1. [张昊玥自曝9岁至高一几乎每天被家暴](https://s.weibo.com/weibo?q=%23%E5%BC%A0%E6%98%8A%E7%8E%A5%E8%87%AA%E6%9B%9D9%E5%B2%81%E8%87%B3%E9%AB%98%E4%B8%80%E5%87%A0%E4%B9%8E%E6%AF%8F%E5%A4%A9%E8%A2%AB%E5%AE%B6%E6%9A%B4%23) `202.8K 🔥` `NEW`
1. [特朗普支持放松对华芯片管制](https://s.weibo.com/weibo?q=%23%E7%89%B9%E6%9C%97%E6%99%AE%E6%94%AF%E6%8C%81%E6%94%BE%E6%9D%BE%E5%AF%B9%E5%8D%8E%E8%8A%AF%E7%89%87%E7%AE%A1%E5%88%B6%23) `197.1K 🔥` `NEW`
1. [赵昭仪颜安开机](https://s.weibo.com/weibo?q=%23%E8%B5%B5%E6%98%AD%E4%BB%AA%E9%A2%9C%E5%AE%89%E5%BC%80%E6%9C%BA%23) `180.6K 🔥` `NEW`
1. [孙千和金世佳吻戏](https://s.weibo.com/weibo?q=%23%E5%AD%99%E5%8D%83%E5%92%8C%E9%87%91%E4%B8%96%E4%BD%B3%E5%90%BB%E6%88%8F%23) `175.7K 🔥` `NEW`
1. [王楚钦17个世界冠军都是哪些](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E6%A5%9A%E9%92%A617%E4%B8%AA%E4%B8%96%E7%95%8C%E5%86%A0%E5%86%9B%E9%83%BD%E6%98%AF%E5%93%AA%E4%BA%9B%23) `173.8K 🔥` `NEW`
1. [病猪下水去哪了](https://s.weibo.com/weibo?q=%23%E7%97%85%E7%8C%AA%E4%B8%8B%E6%B0%B4%E5%8E%BB%E5%93%AA%E4%BA%86%23) `172.4K 🔥` `NEW`
1. [邓凯不小心撞破了你的少男心事](https://s.weibo.com/weibo?q=%23%E9%82%93%E5%87%AF%E4%B8%8D%E5%B0%8F%E5%BF%83%E6%92%9E%E7%A0%B4%E4%BA%86%E4%BD%A0%E7%9A%84%E5%B0%91%E7%94%B7%E5%BF%83%E4%BA%8B%23) `171.9K 🔥` `NEW`
1. [虞书欣吃外卖用黑色塑料盒](https://s.weibo.com/weibo?q=%23%E8%99%9E%E4%B9%A6%E6%AC%A3%E5%90%83%E5%A4%96%E5%8D%96%E7%94%A8%E9%BB%91%E8%89%B2%E5%A1%91%E6%96%99%E7%9B%92%23) `170.0K 🔥` `NEW`
1. [BurberryCEO谈中国市场](https://s.weibo.com/weibo?q=%23BurberryCEO%E8%B0%88%E4%B8%AD%E5%9B%BD%E5%B8%82%E5%9C%BA%23) `169.3K 🔥` `NEW`
1. [AI省时间不是让你多干活](https://s.weibo.com/weibo?q=%23AI%E7%9C%81%E6%97%B6%E9%97%B4%E4%B8%8D%E6%98%AF%E8%AE%A9%E4%BD%A0%E5%A4%9A%E5%B9%B2%E6%B4%BB%23) `168.4K 🔥` `NEW`
1. [娜然现在的黑头发都是染的](https://s.weibo.com/weibo?q=%23%E5%A8%9C%E7%84%B6%E7%8E%B0%E5%9C%A8%E7%9A%84%E9%BB%91%E5%A4%B4%E5%8F%91%E9%83%BD%E6%98%AF%E6%9F%93%E7%9A%84%23) `333.1K 🔥` `+258%`

Updated at 2026-12-17 14:18:03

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
