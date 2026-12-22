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

1. [白小纯芭莎男士开售](https://s.weibo.com/weibo?q=%23%E7%99%BD%E5%B0%8F%E7%BA%AF%E8%8A%AD%E8%8E%8E%E7%94%B7%E5%A3%AB%E5%BC%80%E5%94%AE%23) `1.5M 🔥` `NEW`
1. [公司让41名员工替公司贷款5000万](https://s.weibo.com/weibo?q=%23%E5%85%AC%E5%8F%B8%E8%AE%A941%E5%90%8D%E5%91%98%E5%B7%A5%E6%9B%BF%E5%85%AC%E5%8F%B8%E8%B4%B7%E6%AC%BE5000%E4%B8%87%23) `901.5K 🔥` `NEW`
1. [中央农村工作会议释放多重信号](https://s.weibo.com/weibo?q=%23%E4%B8%AD%E5%A4%AE%E5%86%9C%E6%9D%91%E5%B7%A5%E4%BD%9C%E4%BC%9A%E8%AE%AE%E9%87%8A%E6%94%BE%E5%A4%9A%E9%87%8D%E4%BF%A1%E5%8F%B7%23) `735.9K 🔥` `NEW`
1. [用支付宝神券解锁吃饭的神理由](https://s.weibo.com/weibo?q=%23%E7%94%A8%E6%94%AF%E4%BB%98%E5%AE%9D%E7%A5%9E%E5%88%B8%E8%A7%A3%E9%94%81%E5%90%83%E9%A5%AD%E7%9A%84%E7%A5%9E%E7%90%86%E7%94%B1%23) `688.0K 🔥` `NEW`
1. [曝杜兰特粗口回复耐克](https://s.weibo.com/weibo?q=%23%E6%9B%9D%E6%9D%9C%E5%85%B0%E7%89%B9%E7%B2%97%E5%8F%A3%E5%9B%9E%E5%A4%8D%E8%80%90%E5%85%8B%23) `581.5K 🔥` `NEW`
1. [朋友圈把所有人塞进一个观众席](https://s.weibo.com/weibo?q=%23%E6%9C%8B%E5%8F%8B%E5%9C%88%E6%8A%8A%E6%89%80%E6%9C%89%E4%BA%BA%E5%A1%9E%E8%BF%9B%E4%B8%80%E4%B8%AA%E8%A7%82%E4%BC%97%E5%B8%AD%23) `532.2K 🔥` `NEW`
1. [PEL处罚该公开依据](https://s.weibo.com/weibo?q=%23PEL%E5%A4%84%E7%BD%9A%E8%AF%A5%E5%85%AC%E5%BC%80%E4%BE%9D%E6%8D%AE%23) `473.9K 🔥` `NEW`
1. [暖手暖心康师傅](https://s.weibo.com/weibo?q=%23%E6%9A%96%E6%89%8B%E6%9A%96%E5%BF%83%E5%BA%B7%E5%B8%88%E5%82%85%23) `432.5K 🔥` `NEW`
1. [iPhone18工艺开倒车换来不涨价](https://s.weibo.com/weibo?q=%23iPhone18%E5%B7%A5%E8%89%BA%E5%BC%80%E5%80%92%E8%BD%A6%E6%8D%A2%E6%9D%A5%E4%B8%8D%E6%B6%A8%E4%BB%B7%23) `296.9K 🔥` `NEW`
1. [咸鱼飞升](https://s.weibo.com/weibo?q=%23%E5%92%B8%E9%B1%BC%E9%A3%9E%E5%8D%87%23) `264.4K 🔥` `NEW`
1. [赵今麦窦骁看了宋威龙的包都在笑](https://s.weibo.com/weibo?q=%23%E8%B5%B5%E4%BB%8A%E9%BA%A6%E7%AA%A6%E9%AA%81%E7%9C%8B%E4%BA%86%E5%AE%8B%E5%A8%81%E9%BE%99%E7%9A%84%E5%8C%85%E9%83%BD%E5%9C%A8%E7%AC%91%23) `264.2K 🔥` `NEW`
1. [胡先煦唯一官宣女友刁卓](https://s.weibo.com/weibo?q=%23%E8%83%A1%E5%85%88%E7%85%A6%E5%94%AF%E4%B8%80%E5%AE%98%E5%AE%A3%E5%A5%B3%E5%8F%8B%E5%88%81%E5%8D%93%23) `263.8K 🔥` `NEW`
1. [刁卓 刁海明女儿](https://s.weibo.com/weibo?q=%23%E5%88%81%E5%8D%93%20%E5%88%81%E6%B5%B7%E6%98%8E%E5%A5%B3%E5%84%BF%23) `263.0K 🔥` `NEW`
1. [宫百万主人被曝放弃认领连夜回国](https://s.weibo.com/weibo?q=%23%E5%AE%AB%E7%99%BE%E4%B8%87%E4%B8%BB%E4%BA%BA%E8%A2%AB%E6%9B%9D%E6%94%BE%E5%BC%83%E8%AE%A4%E9%A2%86%E8%BF%9E%E5%A4%9C%E5%9B%9E%E5%9B%BD%23) `262.7K 🔥` `NEW`
1. [宫百万现状](https://s.weibo.com/weibo?q=%23%E5%AE%AB%E7%99%BE%E4%B8%87%E7%8E%B0%E7%8A%B6%23) `262.3K 🔥` `NEW`
1. [粉丝破亿只有四人谢娜第一](https://s.weibo.com/weibo?q=%23%E7%B2%89%E4%B8%9D%E7%A0%B4%E4%BA%BF%E5%8F%AA%E6%9C%89%E5%9B%9B%E4%BA%BA%E8%B0%A2%E5%A8%9C%E7%AC%AC%E4%B8%80%23) `261.8K 🔥` `NEW`
1. [胡先煦的喜欢真的偷偷藏不住了](https://s.weibo.com/weibo?q=%23%E8%83%A1%E5%85%88%E7%85%A6%E7%9A%84%E5%96%9C%E6%AC%A2%E7%9C%9F%E7%9A%84%E5%81%B7%E5%81%B7%E8%97%8F%E4%B8%8D%E4%BD%8F%E4%BA%86%23) `261.1K 🔥` `NEW`
1. [蝶证官宣开机](https://s.weibo.com/weibo?q=%23%E8%9D%B6%E8%AF%81%E5%AE%98%E5%AE%A3%E5%BC%80%E6%9C%BA%23) `260.4K 🔥` `NEW`
1. [张雪峰妈妈送别儿子说来生还做母子](https://s.weibo.com/weibo?q=%23%E5%BC%A0%E9%9B%AA%E5%B3%B0%E5%A6%88%E5%A6%88%E9%80%81%E5%88%AB%E5%84%BF%E5%AD%90%E8%AF%B4%E6%9D%A5%E7%94%9F%E8%BF%98%E5%81%9A%E6%AF%8D%E5%AD%90%23) `259.7K 🔥` `NEW`
1. [A股](https://s.weibo.com/weibo?q=%23A%E8%82%A1%23) `258.9K 🔥` `NEW`
1. [警方介入女子喂一年猪做腊肠被偷光](https://s.weibo.com/weibo?q=%23%E8%AD%A6%E6%96%B9%E4%BB%8B%E5%85%A5%E5%A5%B3%E5%AD%90%E5%96%82%E4%B8%80%E5%B9%B4%E7%8C%AA%E5%81%9A%E8%85%8A%E8%82%A0%E8%A2%AB%E5%81%B7%E5%85%89%23) `258.6K 🔥` `NEW`
1. [厉娜曾说和许飞见面一笑泯恩仇](https://s.weibo.com/weibo?q=%23%E5%8E%89%E5%A8%9C%E6%9B%BE%E8%AF%B4%E5%92%8C%E8%AE%B8%E9%A3%9E%E8%A7%81%E9%9D%A2%E4%B8%80%E7%AC%91%E6%B3%AF%E6%81%A9%E4%BB%87%23) `257.8K 🔥` `NEW`
1. [冬至后建议改掉这4个习惯](https://s.weibo.com/weibo?q=%23%E5%86%AC%E8%87%B3%E5%90%8E%E5%BB%BA%E8%AE%AE%E6%94%B9%E6%8E%89%E8%BF%994%E4%B8%AA%E4%B9%A0%E6%83%AF%23) `257.2K 🔥` `NEW`
1. [杨瀚森4分2篮板](https://s.weibo.com/weibo?q=%23%E6%9D%A8%E7%80%9A%E6%A3%AE4%E5%88%862%E7%AF%AE%E6%9D%BF%23) `257.1K 🔥` `NEW`
1. [东方跨年第一波阵容](https://s.weibo.com/weibo?q=%23%E4%B8%9C%E6%96%B9%E8%B7%A8%E5%B9%B4%E7%AC%AC%E4%B8%80%E6%B3%A2%E9%98%B5%E5%AE%B9%23) `256.1K 🔥` `NEW`
1. [联通eSIM选择更随心](https://s.weibo.com/weibo?q=%23%E8%81%94%E9%80%9AeSIM%E9%80%89%E6%8B%A9%E6%9B%B4%E9%9A%8F%E5%BF%83%23) `255.6K 🔥` `NEW`
1. [李宛妲爸爸1997年获菲律宾政府总统奖](https://s.weibo.com/weibo?q=%23%E6%9D%8E%E5%AE%9B%E5%A6%B2%E7%88%B8%E7%88%B81997%E5%B9%B4%E8%8E%B7%E8%8F%B2%E5%BE%8B%E5%AE%BE%E6%94%BF%E5%BA%9C%E6%80%BB%E7%BB%9F%E5%A5%96%23) `255.6K 🔥` `NEW`
1. [为什么近几年贾玲口碑转变了](https://s.weibo.com/weibo?q=%23%E4%B8%BA%E4%BB%80%E4%B9%88%E8%BF%91%E5%87%A0%E5%B9%B4%E8%B4%BE%E7%8E%B2%E5%8F%A3%E7%A2%91%E8%BD%AC%E5%8F%98%E4%BA%86%23) `250.3K 🔥` `NEW`
1. [饺子](https://s.weibo.com/weibo?q=%23%E9%A5%BA%E5%AD%90%23) `246.5K 🔥` `NEW`
1. [外网夸赞田曦薇孙千王楚然颜值](https://s.weibo.com/weibo?q=%23%E5%A4%96%E7%BD%91%E5%A4%B8%E8%B5%9E%E7%94%B0%E6%9B%A6%E8%96%87%E5%AD%99%E5%8D%83%E7%8E%8B%E6%A5%9A%E7%84%B6%E9%A2%9C%E5%80%BC%23) `242.4K 🔥` `NEW`
1. [白小纯芭莎男士开售6分钟破2000万](https://s.weibo.com/weibo?q=%23%E7%99%BD%E5%B0%8F%E7%BA%AF%E8%8A%AD%E8%8E%8E%E7%94%B7%E5%A3%AB%E5%BC%80%E5%94%AE6%E5%88%86%E9%92%9F%E7%A0%B42000%E4%B8%87%23) `241.2K 🔥` `NEW`
1. [骄阳似我](https://s.weibo.com/weibo?q=%23%E9%AA%84%E9%98%B3%E4%BC%BC%E6%88%91%23) `239.4K 🔥` `NEW`
1. [北京大哥无症状确诊癌症后发声](https://s.weibo.com/weibo?q=%23%E5%8C%97%E4%BA%AC%E5%A4%A7%E5%93%A5%E6%97%A0%E7%97%87%E7%8A%B6%E7%A1%AE%E8%AF%8A%E7%99%8C%E7%97%87%E5%90%8E%E5%8F%91%E5%A3%B0%23) `229.7K 🔥` `NEW`
1. [心脏病专家57岁跑步机上猝死](https://s.weibo.com/weibo?q=%23%E5%BF%83%E8%84%8F%E7%97%85%E4%B8%93%E5%AE%B657%E5%B2%81%E8%B7%91%E6%AD%A5%E6%9C%BA%E4%B8%8A%E7%8C%9D%E6%AD%BB%23) `229.7K 🔥` `NEW`
1. [王鹤棣徐若晗新剧雪落海报](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E9%B9%A4%E6%A3%A3%E5%BE%90%E8%8B%A5%E6%99%97%E6%96%B0%E5%89%A7%E9%9B%AA%E8%90%BD%E6%B5%B7%E6%8A%A5%23) `229.7K 🔥` `NEW`
1. [官方呼吁市民主动上交古钱币](https://s.weibo.com/weibo?q=%23%E5%AE%98%E6%96%B9%E5%91%BC%E5%90%81%E5%B8%82%E6%B0%91%E4%B8%BB%E5%8A%A8%E4%B8%8A%E4%BA%A4%E5%8F%A4%E9%92%B1%E5%B8%81%23) `229.6K 🔥` `NEW`
1. [上海网约车新规落地](https://s.weibo.com/weibo?q=%23%E4%B8%8A%E6%B5%B7%E7%BD%91%E7%BA%A6%E8%BD%A6%E6%96%B0%E8%A7%84%E8%90%BD%E5%9C%B0%23) `229.6K 🔥` `NEW`
1. [青稚杂志](https://s.weibo.com/weibo?q=%23%E9%9D%92%E7%A8%9A%E6%9D%82%E5%BF%97%23) `229.6K 🔥` `NEW`
1. [上海网约司机称努努力能日赚1300元](https://s.weibo.com/weibo?q=%23%E4%B8%8A%E6%B5%B7%E7%BD%91%E7%BA%A6%E5%8F%B8%E6%9C%BA%E7%A7%B0%E5%8A%AA%E5%8A%AA%E5%8A%9B%E8%83%BD%E6%97%A5%E8%B5%9A1300%E5%85%83%23) `229.6K 🔥` `NEW`
1. [女生展示自己10万买的29平米小家](https://s.weibo.com/weibo?q=%23%E5%A5%B3%E7%94%9F%E5%B1%95%E7%A4%BA%E8%87%AA%E5%B7%B110%E4%B8%87%E4%B9%B0%E7%9A%8429%E5%B9%B3%E7%B1%B3%E5%B0%8F%E5%AE%B6%23) `229.6K 🔥` `NEW`
1. [武亮回应张雪峰安葬地选址](https://s.weibo.com/weibo?q=%23%E6%AD%A6%E4%BA%AE%E5%9B%9E%E5%BA%94%E5%BC%A0%E9%9B%AA%E5%B3%B0%E5%AE%89%E8%91%AC%E5%9C%B0%E9%80%89%E5%9D%80%23) `229.6K 🔥` `NEW`
1. [OpenAI发布GPTAda](https://s.weibo.com/weibo?q=%23OpenAI%E5%8F%91%E5%B8%83GPTAda%23) `229.6K 🔥` `NEW`
1. [金饰价格年内暴跌](https://s.weibo.com/weibo?q=%23%E9%87%91%E9%A5%B0%E4%BB%B7%E6%A0%BC%E5%B9%B4%E5%86%85%E6%9A%B4%E8%B7%8C%23) `229.6K 🔥` `NEW`
1. [全国老公的统一副业](https://s.weibo.com/weibo?q=%23%E5%85%A8%E5%9B%BD%E8%80%81%E5%85%AC%E7%9A%84%E7%BB%9F%E4%B8%80%E5%89%AF%E4%B8%9A%23) `255.6K 🔥` `+322%`
1. [李宛妲就是那个秋千上的小女孩](https://s.weibo.com/weibo?q=%23%E6%9D%8E%E5%AE%9B%E5%A6%B2%E5%B0%B1%E6%98%AF%E9%82%A3%E4%B8%AA%E7%A7%8B%E5%8D%83%E4%B8%8A%E7%9A%84%E5%B0%8F%E5%A5%B3%E5%AD%A9%23) `229.7K 🔥` `+129%`
1. [大胃王吃播网红集体塌房](https://s.weibo.com/weibo?q=%23%E5%A4%A7%E8%83%83%E7%8E%8B%E5%90%83%E6%92%AD%E7%BD%91%E7%BA%A2%E9%9B%86%E4%BD%93%E5%A1%8C%E6%88%BF%23) `229.6K 🔥` `+258%`
1. [东京楼市崩了](https://s.weibo.com/weibo?q=%23%E4%B8%9C%E4%BA%AC%E6%A5%BC%E5%B8%82%E5%B4%A9%E4%BA%86%23) `249.5K 🔥`
1. [女童误饮液体身亡父亲承认过错](https://s.weibo.com/weibo?q=%23%E5%A5%B3%E7%AB%A5%E8%AF%AF%E9%A5%AE%E6%B6%B2%E4%BD%93%E8%BA%AB%E4%BA%A1%E7%88%B6%E4%BA%B2%E6%89%BF%E8%AE%A4%E8%BF%87%E9%94%99%23) `229.6K 🔥`
1. [冬至](https://s.weibo.com/weibo?q=%23%E5%86%AC%E8%87%B3%23) `402.4K 🔥` `-31%`
1. [DeepSeek将向普通用户收费](https://s.weibo.com/weibo?q=%23DeepSeek%E5%B0%86%E5%90%91%E6%99%AE%E9%80%9A%E7%94%A8%E6%88%B7%E6%94%B6%E8%B4%B9%23) `260.2K 🔥` `-66%`
1. [贾玲回归录制王牌对王牌](https://s.weibo.com/weibo?q=%23%E8%B4%BE%E7%8E%B2%E5%9B%9E%E5%BD%92%E5%BD%95%E5%88%B6%E7%8E%8B%E7%89%8C%E5%AF%B9%E7%8E%8B%E7%89%8C%23) `229.7K 🔥` `-34%`

Updated at 2026-12-22 11:58:54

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
