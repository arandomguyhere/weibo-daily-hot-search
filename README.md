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

1. [王牌对王牌10官宣海报](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E7%89%8C%E5%AF%B9%E7%8E%8B%E7%89%8C10%E5%AE%98%E5%AE%A3%E6%B5%B7%E6%8A%A5%23) `1.3M 🔥` `NEW`
1. [120秒听见中国向上的力量](https://s.weibo.com/weibo?q=%23120%E7%A7%92%E5%90%AC%E8%A7%81%E4%B8%AD%E5%9B%BD%E5%90%91%E4%B8%8A%E7%9A%84%E5%8A%9B%E9%87%8F%23) `1.1M 🔥` `NEW`
1. [张雪峰女儿开文具公司](https://s.weibo.com/weibo?q=%23%E5%BC%A0%E9%9B%AA%E5%B3%B0%E5%A5%B3%E5%84%BF%E5%BC%80%E6%96%87%E5%85%B7%E5%85%AC%E5%8F%B8%23) `983.8K 🔥` `NEW`
1. [婆婆指责产后抑郁儿媳抢孙子](https://s.weibo.com/weibo?q=%23%E5%A9%86%E5%A9%86%E6%8C%87%E8%B4%A3%E4%BA%A7%E5%90%8E%E6%8A%91%E9%83%81%E5%84%BF%E5%AA%B3%E6%8A%A2%E5%AD%99%E5%AD%90%23) `723.6K 🔥` `NEW`
1. [官方通报网传疑似学生欺负教师](https://s.weibo.com/weibo?q=%23%E5%AE%98%E6%96%B9%E9%80%9A%E6%8A%A5%E7%BD%91%E4%BC%A0%E7%96%91%E4%BC%BC%E5%AD%A6%E7%94%9F%E6%AC%BA%E8%B4%9F%E6%95%99%E5%B8%88%23) `702.0K 🔥` `NEW`
1. [王力宏见证腾势Z中国超跑时刻](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E5%8A%9B%E5%AE%8F%E8%A7%81%E8%AF%81%E8%85%BE%E5%8A%BFZ%E4%B8%AD%E5%9B%BD%E8%B6%85%E8%B7%91%E6%97%B6%E5%88%BB%23) `684.3K 🔥` `NEW`
1. [飞马事变](https://s.weibo.com/weibo?q=%23%E9%A3%9E%E9%A9%AC%E4%BA%8B%E5%8F%98%23) `661.7K 🔥` `NEW`
1. [现发节目组疑似内涵金晨](https://s.weibo.com/weibo?q=%23%E7%8E%B0%E5%8F%91%E8%8A%82%E7%9B%AE%E7%BB%84%E7%96%91%E4%BC%BC%E5%86%85%E6%B6%B5%E9%87%91%E6%99%A8%23) `570.2K 🔥` `NEW`
1. [普京确认俄导弹飞入芬兰](https://s.weibo.com/weibo?q=%23%E6%99%AE%E4%BA%AC%E7%A1%AE%E8%AE%A4%E4%BF%84%E5%AF%BC%E5%BC%B9%E9%A3%9E%E5%85%A5%E8%8A%AC%E5%85%B0%23) `462.9K 🔥` `NEW`
1. [PEL运动会](https://s.weibo.com/weibo?q=%23PEL%E8%BF%90%E5%8A%A8%E4%BC%9A%23) `439.6K 🔥` `NEW`
1. [高鑫家庭条件真的尔豪本豪](https://s.weibo.com/weibo?q=%23%E9%AB%98%E9%91%AB%E5%AE%B6%E5%BA%AD%E6%9D%A1%E4%BB%B6%E7%9C%9F%E7%9A%84%E5%B0%94%E8%B1%AA%E6%9C%AC%E8%B1%AA%23) `439.5K 🔥` `NEW`
1. [特朗普回怼马克龙少管古巴](https://s.weibo.com/weibo?q=%23%E7%89%B9%E6%9C%97%E6%99%AE%E5%9B%9E%E6%80%BC%E9%A9%AC%E5%85%8B%E9%BE%99%E5%B0%91%E7%AE%A1%E5%8F%A4%E5%B7%B4%23) `439.4K 🔥` `NEW`
1. [小罗伯特唐尼没抱人事件澄清](https://s.weibo.com/weibo?q=%23%E5%B0%8F%E7%BD%97%E4%BC%AF%E7%89%B9%E5%94%90%E5%B0%BC%E6%B2%A1%E6%8A%B1%E4%BA%BA%E4%BA%8B%E4%BB%B6%E6%BE%84%E6%B8%85%23) `439.1K 🔥` `NEW`
1. [张姩菡完全遗传了张雪峰的表达水平](https://s.weibo.com/weibo?q=%23%E5%BC%A0%E5%A7%A9%E8%8F%A1%E5%AE%8C%E5%85%A8%E9%81%97%E4%BC%A0%E4%BA%86%E5%BC%A0%E9%9B%AA%E5%B3%B0%E7%9A%84%E8%A1%A8%E8%BE%BE%E6%B0%B4%E5%B9%B3%23) `439.0K 🔥` `NEW`
1. [人民日报评某些演员不对词不走戏](https://s.weibo.com/weibo?q=%23%E4%BA%BA%E6%B0%91%E6%97%A5%E6%8A%A5%E8%AF%84%E6%9F%90%E4%BA%9B%E6%BC%94%E5%91%98%E4%B8%8D%E5%AF%B9%E8%AF%8D%E4%B8%8D%E8%B5%B0%E6%88%8F%23) `438.7K 🔥` `NEW`
1. [易梦玲胖到86斤了](https://s.weibo.com/weibo?q=%23%E6%98%93%E6%A2%A6%E7%8E%B2%E8%83%96%E5%88%B086%E6%96%A4%E4%BA%86%23) `325.2K 🔥` `NEW`
1. [立陶宛博主钻过境免签空子被遣返](https://s.weibo.com/weibo?q=%23%E7%AB%8B%E9%99%B6%E5%AE%9B%E5%8D%9A%E4%B8%BB%E9%92%BB%E8%BF%87%E5%A2%83%E5%85%8D%E7%AD%BE%E7%A9%BA%E5%AD%90%E8%A2%AB%E9%81%A3%E8%BF%94%23) `300.8K 🔥` `NEW`
1. [后会友期 调解之后变成仇人](https://s.weibo.com/weibo?q=%23%E5%90%8E%E4%BC%9A%E5%8F%8B%E6%9C%9F%20%E8%B0%83%E8%A7%A3%E4%B9%8B%E5%90%8E%E5%8F%98%E6%88%90%E4%BB%87%E4%BA%BA%23) `291.5K 🔥` `NEW`
1. [油车降多少你才会弃电选油](https://s.weibo.com/weibo?q=%23%E6%B2%B9%E8%BD%A6%E9%99%8D%E5%A4%9A%E5%B0%91%E4%BD%A0%E6%89%8D%E4%BC%9A%E5%BC%83%E7%94%B5%E9%80%89%E6%B2%B9%23) `290.4K 🔥` `NEW`
1. [入职一周被辞退因午休画画](https://s.weibo.com/weibo?q=%23%E5%85%A5%E8%81%8C%E4%B8%80%E5%91%A8%E8%A2%AB%E8%BE%9E%E9%80%80%E5%9B%A0%E5%8D%88%E4%BC%91%E7%94%BB%E7%94%BB%23) `290.1K 🔥` `NEW`
1. [郑合惠子用可爱和狡猾控制了他的一切](https://s.weibo.com/weibo?q=%23%E9%83%91%E5%90%88%E6%83%A0%E5%AD%90%E7%94%A8%E5%8F%AF%E7%88%B1%E5%92%8C%E7%8B%A1%E7%8C%BE%E6%8E%A7%E5%88%B6%E4%BA%86%E4%BB%96%E7%9A%84%E4%B8%80%E5%88%87%23) `290.0K 🔥` `NEW`
1. [内娱明星没工作真相](https://s.weibo.com/weibo?q=%23%E5%86%85%E5%A8%B1%E6%98%8E%E6%98%9F%E6%B2%A1%E5%B7%A5%E4%BD%9C%E7%9C%9F%E7%9B%B8%23) `289.7K 🔥` `NEW`
1. [C罗坦承焦虑](https://s.weibo.com/weibo?q=%23C%E7%BD%97%E5%9D%A6%E6%89%BF%E7%84%A6%E8%99%91%23) `263.5K 🔥` `NEW`
1. [华为nova17新配色好春天](https://s.weibo.com/weibo?q=%23%E5%8D%8E%E4%B8%BAnova17%E6%96%B0%E9%85%8D%E8%89%B2%E5%A5%BD%E6%98%A5%E5%A4%A9%23) `260.9K 🔥` `NEW`
1. [婚礼上新娘的爸爸给她剥虾](https://s.weibo.com/weibo?q=%23%E5%A9%9A%E7%A4%BC%E4%B8%8A%E6%96%B0%E5%A8%98%E7%9A%84%E7%88%B8%E7%88%B8%E7%BB%99%E5%A5%B9%E5%89%A5%E8%99%BE%23) `260.0K 🔥` `NEW`
1. [厦门把点滴美好写进日常](https://s.weibo.com/weibo?q=%23%E5%8E%A6%E9%97%A8%E6%8A%8A%E7%82%B9%E6%BB%B4%E7%BE%8E%E5%A5%BD%E5%86%99%E8%BF%9B%E6%97%A5%E5%B8%B8%23) `258.8K 🔥` `NEW`
1. [实测NWM3.0开起来有多安心](https://s.weibo.com/weibo?q=%23%E5%AE%9E%E6%B5%8BNWM3.0%E5%BC%80%E8%B5%B7%E6%9D%A5%E6%9C%89%E5%A4%9A%E5%AE%89%E5%BF%83%23) `257.8K 🔥` `NEW`
1. [商家称电蚯蚓半小时赚千元](https://s.weibo.com/weibo?q=%23%E5%95%86%E5%AE%B6%E7%A7%B0%E7%94%B5%E8%9A%AF%E8%9A%93%E5%8D%8A%E5%B0%8F%E6%97%B6%E8%B5%9A%E5%8D%83%E5%85%83%23) `252.7K 🔥` `NEW`
1. [享界V8纯电实测续航达成率81.7%](https://s.weibo.com/weibo?q=%23%E4%BA%AB%E7%95%8CV8%E7%BA%AF%E7%94%B5%E5%AE%9E%E6%B5%8B%E7%BB%AD%E8%88%AA%E8%BE%BE%E6%88%90%E7%8E%8781.7%25%23) `251.7K 🔥` `NEW`
1. [海飞丝 青稚](https://s.weibo.com/weibo?q=%23%E6%B5%B7%E9%A3%9E%E4%B8%9D%20%E9%9D%92%E7%A8%9A%23) `249.1K 🔥` `NEW`
1. [土耳其冰淇淋终于遇到了对手](https://s.weibo.com/weibo?q=%23%E5%9C%9F%E8%80%B3%E5%85%B6%E5%86%B0%E6%B7%87%E6%B7%8B%E7%BB%88%E4%BA%8E%E9%81%87%E5%88%B0%E4%BA%86%E5%AF%B9%E6%89%8B%23) `248.6K 🔥` `NEW`
1. [坚持一个习惯三年后变化有多大](https://s.weibo.com/weibo?q=%23%E5%9D%9A%E6%8C%81%E4%B8%80%E4%B8%AA%E4%B9%A0%E6%83%AF%E4%B8%89%E5%B9%B4%E5%90%8E%E5%8F%98%E5%8C%96%E6%9C%89%E5%A4%9A%E5%A4%A7%23) `247.3K 🔥` `NEW`
1. [爸爸收儿子二手奥迪边哭边递烟](https://s.weibo.com/weibo?q=%23%E7%88%B8%E7%88%B8%E6%94%B6%E5%84%BF%E5%AD%90%E4%BA%8C%E6%89%8B%E5%A5%A5%E8%BF%AA%E8%BE%B9%E5%93%AD%E8%BE%B9%E9%80%92%E7%83%9F%23) `234.8K 🔥` `NEW`
1. [青稚有是好男孩的风险吗](https://s.weibo.com/weibo?q=%23%E9%9D%92%E7%A8%9A%E6%9C%89%E6%98%AF%E5%A5%BD%E7%94%B7%E5%AD%A9%E7%9A%84%E9%A3%8E%E9%99%A9%E5%90%97%23) `228.6K 🔥` `NEW`
1. [沿黄经济里的齐鲁坐标](https://s.weibo.com/weibo?q=%23%E6%B2%BF%E9%BB%84%E7%BB%8F%E6%B5%8E%E9%87%8C%E7%9A%84%E9%BD%90%E9%B2%81%E5%9D%90%E6%A0%87%23) `216.8K 🔥` `NEW`
1. [杨超越董思成跨年彩排好甜](https://s.weibo.com/weibo?q=%23%E6%9D%A8%E8%B6%85%E8%B6%8A%E8%91%A3%E6%80%9D%E6%88%90%E8%B7%A8%E5%B9%B4%E5%BD%A9%E6%8E%92%E5%A5%BD%E7%94%9C%23) `211.0K 🔥` `NEW`
1. [纯稚这读的不挺好听的吗](https://s.weibo.com/weibo?q=%23%E7%BA%AF%E7%A8%9A%E8%BF%99%E8%AF%BB%E7%9A%84%E4%B8%8D%E6%8C%BA%E5%A5%BD%E5%90%AC%E7%9A%84%E5%90%97%23) `203.2K 🔥` `NEW`
1. [优酷年度热爱角色TOP6](https://s.weibo.com/weibo?q=%23%E4%BC%98%E9%85%B7%E5%B9%B4%E5%BA%A6%E7%83%AD%E7%88%B1%E8%A7%92%E8%89%B2TOP6%23) `199.6K 🔥` `NEW`
1. [小孩赶客我要吃饭了你回去吧](https://s.weibo.com/weibo?q=%23%E5%B0%8F%E5%AD%A9%E8%B5%B6%E5%AE%A2%E6%88%91%E8%A6%81%E5%90%83%E9%A5%AD%E4%BA%86%E4%BD%A0%E5%9B%9E%E5%8E%BB%E5%90%A7%23) `194.5K 🔥` `NEW`
1. [伞兵 网传罚款](https://s.weibo.com/weibo?q=%23%E4%BC%9E%E5%85%B5%20%E7%BD%91%E4%BC%A0%E7%BD%9A%E6%AC%BE%23) `186.3K 🔥` `NEW`
1. [特朗普一条短信让反华分子破防](https://s.weibo.com/weibo?q=%23%E7%89%B9%E6%9C%97%E6%99%AE%E4%B8%80%E6%9D%A1%E7%9F%AD%E4%BF%A1%E8%AE%A9%E5%8F%8D%E5%8D%8E%E5%88%86%E5%AD%90%E7%A0%B4%E9%98%B2%23) `181.0K 🔥` `NEW`
1. [张馨予自曝患松子口综合症](https://s.weibo.com/weibo?q=%23%E5%BC%A0%E9%A6%A8%E4%BA%88%E8%87%AA%E6%9B%9D%E6%82%A3%E6%9D%BE%E5%AD%90%E5%8F%A3%E7%BB%BC%E5%90%88%E7%97%87%23) `175.4K 🔥` `NEW`
1. [特朗普自曝袭击古巴的理由](https://s.weibo.com/weibo?q=%23%E7%89%B9%E6%9C%97%E6%99%AE%E8%87%AA%E6%9B%9D%E8%A2%AD%E5%87%BB%E5%8F%A4%E5%B7%B4%E7%9A%84%E7%90%86%E7%94%B1%23) `173.2K 🔥` `NEW`
1. [后会友期南迦巴瓦峰雪崩了](https://s.weibo.com/weibo?q=%23%E5%90%8E%E4%BC%9A%E5%8F%8B%E6%9C%9F%E5%8D%97%E8%BF%A6%E5%B7%B4%E7%93%A6%E5%B3%B0%E9%9B%AA%E5%B4%A9%E4%BA%86%23) `154.3K 🔥` `NEW`
1. [A股地量见地价](https://s.weibo.com/weibo?q=%23A%E8%82%A1%E5%9C%B0%E9%87%8F%E8%A7%81%E5%9C%B0%E4%BB%B7%23) `147.8K 🔥` `NEW`
1. [黄仁勋捐赠93.3万股英伟达股票](https://s.weibo.com/weibo?q=%23%E9%BB%84%E4%BB%81%E5%8B%8B%E6%8D%90%E8%B5%A093.3%E4%B8%87%E8%82%A1%E8%8B%B1%E4%BC%9F%E8%BE%BE%E8%82%A1%E7%A5%A8%23) `147.0K 🔥` `NEW`
1. [睡眠是下一个科技风口吗](https://s.weibo.com/weibo?q=%23%E7%9D%A1%E7%9C%A0%E6%98%AF%E4%B8%8B%E4%B8%80%E4%B8%AA%E7%A7%91%E6%8A%80%E9%A3%8E%E5%8F%A3%E5%90%97%23) `144.8K 🔥` `NEW`
1. [多地宣布结婚发钱了](https://s.weibo.com/weibo?q=%23%E5%A4%9A%E5%9C%B0%E5%AE%A3%E5%B8%83%E7%BB%93%E5%A9%9A%E5%8F%91%E9%92%B1%E4%BA%86%23) `1.2M 🔥` `+3468%`
1. [高燃智界RX冰雪漂移大片](https://s.weibo.com/weibo?q=%23%E9%AB%98%E7%87%83%E6%99%BA%E7%95%8CRX%E5%86%B0%E9%9B%AA%E6%BC%82%E7%A7%BB%E5%A4%A7%E7%89%87%23) `1.0M 🔥` `+997%`
1. [日本一女议员穿内衣拍照引争议](https://s.weibo.com/weibo?q=%23%E6%97%A5%E6%9C%AC%E4%B8%80%E5%A5%B3%E8%AE%AE%E5%91%98%E7%A9%BF%E5%86%85%E8%A1%A3%E6%8B%8D%E7%85%A7%E5%BC%95%E4%BA%89%E8%AE%AE%23) `438.9K 🔥` `+886%`
1. [山姆499元羊毛大衣被抢断货](https://s.weibo.com/weibo?q=%23%E5%B1%B1%E5%A7%86499%E5%85%83%E7%BE%8A%E6%AF%9B%E5%A4%A7%E8%A1%A3%E8%A2%AB%E6%8A%A2%E6%96%AD%E8%B4%A7%23) `255.8K 🔥` `+60%`
1. [李飞 马东](https://s.weibo.com/weibo?q=%23%E6%9D%8E%E9%A3%9E%20%E9%A9%AC%E4%B8%9C%23) `242.3K 🔥` `+346%`

Updated at 2026-12-29 11:57:42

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
