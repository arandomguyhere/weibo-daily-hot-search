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

1. [你跟你老公也没血脉关系 (You and your husband are not related by blood either.)](https://s.weibo.com/weibo?q=%23%E4%BD%A0%E8%B7%9F%E4%BD%A0%E8%80%81%E5%85%AC%E4%B9%9F%E6%B2%A1%E8%A1%80%E8%84%89%E5%85%B3%E7%B3%BB%23) `1.6M 🔥` `NEW`
1. [七旬老人贷款买880万保险无力续保](https://s.weibo.com/weibo?q=%23%E4%B8%83%E6%97%AC%E8%80%81%E4%BA%BA%E8%B4%B7%E6%AC%BE%E4%B9%B0880%E4%B8%87%E4%BF%9D%E9%99%A9%E6%97%A0%E5%8A%9B%E7%BB%AD%E4%BF%9D%23) `1.1M 🔥` `NEW`
1. [2026年这些纪录被刷新](https://s.weibo.com/weibo?q=%232026%E5%B9%B4%E8%BF%99%E4%BA%9B%E7%BA%AA%E5%BD%95%E8%A2%AB%E5%88%B7%E6%96%B0%23) `909.6K 🔥` `NEW`
1. [王楚然星光大赏邀请函就是午餐肉](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E6%A5%9A%E7%84%B6%E6%98%9F%E5%85%89%E5%A4%A7%E8%B5%8F%E9%82%80%E8%AF%B7%E5%87%BD%E5%B0%B1%E6%98%AF%E5%8D%88%E9%A4%90%E8%82%89%23) `859.7K 🔥` `NEW`
1. [美国孕妇吸毒后身体歪曲似丧尸](https://s.weibo.com/weibo?q=%23%E7%BE%8E%E5%9B%BD%E5%AD%95%E5%A6%87%E5%90%B8%E6%AF%92%E5%90%8E%E8%BA%AB%E4%BD%93%E6%AD%AA%E6%9B%B2%E4%BC%BC%E4%B8%A7%E5%B0%B8%23) `517.5K 🔥` `NEW`
1. [大众这车包爽](https://s.weibo.com/weibo?q=%23%E5%A4%A7%E4%BC%97%E8%BF%99%E8%BD%A6%E5%8C%85%E7%88%BD%23) `480.7K 🔥` `NEW`
1. [酒局吃一半叫你去千万别去](https://s.weibo.com/weibo?q=%23%E9%85%92%E5%B1%80%E5%90%83%E4%B8%80%E5%8D%8A%E5%8F%AB%E4%BD%A0%E5%8E%BB%E5%8D%83%E4%B8%87%E5%88%AB%E5%8E%BB%23) `474.2K 🔥` `NEW`
1. [易立竞 青稚](https://s.weibo.com/weibo?q=%23%E6%98%93%E7%AB%8B%E7%AB%9E%20%E9%9D%92%E7%A8%9A%23) `435.9K 🔥` `NEW`
1. [华为供应商被虐到崩溃](https://s.weibo.com/weibo?q=%23%E5%8D%8E%E4%B8%BA%E4%BE%9B%E5%BA%94%E5%95%86%E8%A2%AB%E8%99%90%E5%88%B0%E5%B4%A9%E6%BA%83%23) `286.8K 🔥` `NEW`
1. [王楚然无妄之灾](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E6%A5%9A%E7%84%B6%E6%97%A0%E5%A6%84%E4%B9%8B%E7%81%BE%23) `275.1K 🔥` `NEW`
1. [李乃文方回应言论争议 (Li Naiwen responded to the controversy over his remarks)](https://s.weibo.com/weibo?q=%23%E6%9D%8E%E4%B9%83%E6%96%87%E6%96%B9%E5%9B%9E%E5%BA%94%E8%A8%80%E8%AE%BA%E4%BA%89%E8%AE%AE%23) `254.7K 🔥` `NEW`
1. [沈腾马丽听到热巴杨超越名字的反应](https://s.weibo.com/weibo?q=%23%E6%B2%88%E8%85%BE%E9%A9%AC%E4%B8%BD%E5%90%AC%E5%88%B0%E7%83%AD%E5%B7%B4%E6%9D%A8%E8%B6%85%E8%B6%8A%E5%90%8D%E5%AD%97%E7%9A%84%E5%8F%8D%E5%BA%94%23) `225.4K 🔥` `NEW`
1. [国家发改委等七部门发文](https://s.weibo.com/weibo?q=%23%E5%9B%BD%E5%AE%B6%E5%8F%91%E6%94%B9%E5%A7%94%E7%AD%89%E4%B8%83%E9%83%A8%E9%97%A8%E5%8F%91%E6%96%87%23) `202.7K 🔥` `NEW`
1. [张萌不认识王菲](https://s.weibo.com/weibo?q=%23%E5%BC%A0%E8%90%8C%E4%B8%8D%E8%AE%A4%E8%AF%86%E7%8E%8B%E8%8F%B2%23) `187.3K 🔥` `NEW`
1. [村支书被举报出轨生子当地连夜通报](https://s.weibo.com/weibo?q=%23%E6%9D%91%E6%94%AF%E4%B9%A6%E8%A2%AB%E4%B8%BE%E6%8A%A5%E5%87%BA%E8%BD%A8%E7%94%9F%E5%AD%90%E5%BD%93%E5%9C%B0%E8%BF%9E%E5%A4%9C%E9%80%9A%E6%8A%A5%23) `166.7K 🔥` `NEW`
1. [山姆取暖神器卖爆了](https://s.weibo.com/weibo?q=%23%E5%B1%B1%E5%A7%86%E5%8F%96%E6%9A%96%E7%A5%9E%E5%99%A8%E5%8D%96%E7%88%86%E4%BA%86%23) `165.3K 🔥` `NEW`
1. [ASML游说美国会保中国维修权](https://s.weibo.com/weibo?q=%23ASML%E6%B8%B8%E8%AF%B4%E7%BE%8E%E5%9B%BD%E4%BC%9A%E4%BF%9D%E4%B8%AD%E5%9B%BD%E7%BB%B4%E4%BF%AE%E6%9D%83%23) `164.7K 🔥` `NEW`
1. [南方同事嫌羽绒服太长非要穿棉服](https://s.weibo.com/weibo?q=%23%E5%8D%97%E6%96%B9%E5%90%8C%E4%BA%8B%E5%AB%8C%E7%BE%BD%E7%BB%92%E6%9C%8D%E5%A4%AA%E9%95%BF%E9%9D%9E%E8%A6%81%E7%A9%BF%E6%A3%89%E6%9C%8D%23) `164.2K 🔥` `NEW`
1. [我再也不羡慕熊能睡一整个冬天了](https://s.weibo.com/weibo?q=%23%E6%88%91%E5%86%8D%E4%B9%9F%E4%B8%8D%E7%BE%A1%E6%85%95%E7%86%8A%E8%83%BD%E7%9D%A1%E4%B8%80%E6%95%B4%E4%B8%AA%E5%86%AC%E5%A4%A9%E4%BA%86%23) `164.1K 🔥` `NEW`
1. [27岁未婚养姐姐孤女被说不好嫁](https://s.weibo.com/weibo?q=%2327%E5%B2%81%E6%9C%AA%E5%A9%9A%E5%85%BB%E5%A7%90%E5%A7%90%E5%AD%A4%E5%A5%B3%E8%A2%AB%E8%AF%B4%E4%B8%8D%E5%A5%BD%E5%AB%81%23) `163.7K 🔥` `NEW`
1. [金靖谈多位艺人 (Jin Jing talks about many artists)](https://s.weibo.com/weibo?q=%23%E9%87%91%E9%9D%96%E8%B0%88%E5%A4%9A%E4%BD%8D%E8%89%BA%E4%BA%BA%23) `163.1K 🔥` `NEW`
1. [后会友期](https://s.weibo.com/weibo?q=%23%E5%90%8E%E4%BC%9A%E5%8F%8B%E6%9C%9F%23) `162.8K 🔥` `NEW`
1. [白小纯在告别信演的角色叫钟伟](https://s.weibo.com/weibo?q=%23%E7%99%BD%E5%B0%8F%E7%BA%AF%E5%9C%A8%E5%91%8A%E5%88%AB%E4%BF%A1%E6%BC%94%E7%9A%84%E8%A7%92%E8%89%B2%E5%8F%AB%E9%92%9F%E4%BC%9F%23) `162.4K 🔥` `NEW`
1. [年终奖10万到账](https://s.weibo.com/weibo?q=%23%E5%B9%B4%E7%BB%88%E5%A5%9610%E4%B8%87%E5%88%B0%E8%B4%A6%23) `162.1K 🔥` `NEW`
1. [沈腾听到马丽喊他老头的反应](https://s.weibo.com/weibo?q=%23%E6%B2%88%E8%85%BE%E5%90%AC%E5%88%B0%E9%A9%AC%E4%B8%BD%E5%96%8A%E4%BB%96%E8%80%81%E5%A4%B4%E7%9A%84%E5%8F%8D%E5%BA%94%23) `161.8K 🔥` `NEW`
1. [俄罗斯宣布对日反制](https://s.weibo.com/weibo?q=%23%E4%BF%84%E7%BD%97%E6%96%AF%E5%AE%A3%E5%B8%83%E5%AF%B9%E6%97%A5%E5%8F%8D%E5%88%B6%23) `161.6K 🔥` `NEW`
1. [德罗赞将暂时离开掘金](https://s.weibo.com/weibo?q=%23%E5%BE%B7%E7%BD%97%E8%B5%9E%E5%B0%86%E6%9A%82%E6%97%B6%E7%A6%BB%E5%BC%80%E6%8E%98%E9%87%91%23) `161.0K 🔥` `NEW`
1. [张昊玥维权被指闹得难看](https://s.weibo.com/weibo?q=%23%E5%BC%A0%E6%98%8A%E7%8E%A5%E7%BB%B4%E6%9D%83%E8%A2%AB%E6%8C%87%E9%97%B9%E5%BE%97%E9%9A%BE%E7%9C%8B%23) `156.6K 🔥` `NEW`
1. [北京WB认证暖阳全能小队长](https://s.weibo.com/weibo?q=%23%E5%8C%97%E4%BA%ACWB%E8%AE%A4%E8%AF%81%E6%9A%96%E9%98%B3%E5%85%A8%E8%83%BD%E5%B0%8F%E9%98%9F%E9%95%BF%23) `134.6K 🔥` `NEW`
1. [小鹏副董事长套现6800万](https://s.weibo.com/weibo?q=%23%E5%B0%8F%E9%B9%8F%E5%89%AF%E8%91%A3%E4%BA%8B%E9%95%BF%E5%A5%97%E7%8E%B06800%E4%B8%87%23) `126.0K 🔥` `NEW`
1. [熊冬眠后第一次排便痛到低吼 (Bear's first defecation after hibernation was so painful that he growled)](https://s.weibo.com/weibo?q=%23%E7%86%8A%E5%86%AC%E7%9C%A0%E5%90%8E%E7%AC%AC%E4%B8%80%E6%AC%A1%E6%8E%92%E4%BE%BF%E7%97%9B%E5%88%B0%E4%BD%8E%E5%90%BC%23) `121.0K 🔥` `NEW`
1. [店家用出生4天婴儿宣传双眼皮贴](https://s.weibo.com/weibo?q=%23%E5%BA%97%E5%AE%B6%E7%94%A8%E5%87%BA%E7%94%9F4%E5%A4%A9%E5%A9%B4%E5%84%BF%E5%AE%A3%E4%BC%A0%E5%8F%8C%E7%9C%BC%E7%9A%AE%E8%B4%B4%23) `120.5K 🔥` `NEW`
1. [杰伦布朗安踏](https://s.weibo.com/weibo?q=%23%E6%9D%B0%E4%BC%A6%E5%B8%83%E6%9C%97%E5%AE%89%E8%B8%8F%23) `120.4K 🔥` `NEW`
1. [赵粤拿柚子叶猛抽自己](https://s.weibo.com/weibo?q=%23%E8%B5%B5%E7%B2%A4%E6%8B%BF%E6%9F%9A%E5%AD%90%E5%8F%B6%E7%8C%9B%E6%8A%BD%E8%87%AA%E5%B7%B1%23) `112.3K 🔥` `NEW`
1. [朋友借一万我出利息让他用借呗](https://s.weibo.com/weibo?q=%23%E6%9C%8B%E5%8F%8B%E5%80%9F%E4%B8%80%E4%B8%87%E6%88%91%E5%87%BA%E5%88%A9%E6%81%AF%E8%AE%A9%E4%BB%96%E7%94%A8%E5%80%9F%E5%91%97%23) `109.5K 🔥` `NEW`
1. [特朗普暗示否决芯片管制法案](https://s.weibo.com/weibo?q=%23%E7%89%B9%E6%9C%97%E6%99%AE%E6%9A%97%E7%A4%BA%E5%90%A6%E5%86%B3%E8%8A%AF%E7%89%87%E7%AE%A1%E5%88%B6%E6%B3%95%E6%A1%88%23) `102.3K 🔥` `NEW`
1. [卫健局介入15岁少年做CT摔落后身亡](https://s.weibo.com/weibo?q=%23%E5%8D%AB%E5%81%A5%E5%B1%80%E4%BB%8B%E5%85%A515%E5%B2%81%E5%B0%91%E5%B9%B4%E5%81%9ACT%E6%91%94%E8%90%BD%E5%90%8E%E8%BA%AB%E4%BA%A1%23) `763.9K 🔥` `+1321%`
1. [PEL补偿方案](https://s.weibo.com/weibo?q=%23PEL%E8%A1%A5%E5%81%BF%E6%96%B9%E6%A1%88%23) `470.5K 🔥` `+640%`
1. [村支书婚内出轨起诉抚养3非婚生子女](https://s.weibo.com/weibo?q=%23%E6%9D%91%E6%94%AF%E4%B9%A6%E5%A9%9A%E5%86%85%E5%87%BA%E8%BD%A8%E8%B5%B7%E8%AF%89%E6%8A%9A%E5%85%BB3%E9%9D%9E%E5%A9%9A%E7%94%9F%E5%AD%90%E5%A5%B3%23) `314.5K 🔥` `+788%`
1. [金晨团队让她不要再提节目了](https://s.weibo.com/weibo?q=%23%E9%87%91%E6%99%A8%E5%9B%A2%E9%98%9F%E8%AE%A9%E5%A5%B9%E4%B8%8D%E8%A6%81%E5%86%8D%E6%8F%90%E8%8A%82%E7%9B%AE%E4%BA%86%23) `303.3K 🔥` `+378%`
1. [吴永辉将离开字节跳动](https://s.weibo.com/weibo?q=%23%E5%90%B4%E6%B0%B8%E8%BE%89%E5%B0%86%E7%A6%BB%E5%BC%80%E5%AD%97%E8%8A%82%E8%B7%B3%E5%8A%A8%23) `165.7K 🔥` `+199%`
1. [22岁女生痛经连吃6年布洛芬肾坏了](https://s.weibo.com/weibo?q=%2322%E5%B2%81%E5%A5%B3%E7%94%9F%E7%97%9B%E7%BB%8F%E8%BF%9E%E5%90%836%E5%B9%B4%E5%B8%83%E6%B4%9B%E8%8A%AC%E8%82%BE%E5%9D%8F%E4%BA%86%23) `165.5K 🔥` `+371%`
1. [女员工转正怀孕个体户承担高额社保](https://s.weibo.com/weibo?q=%23%E5%A5%B3%E5%91%98%E5%B7%A5%E8%BD%AC%E6%AD%A3%E6%80%80%E5%AD%95%E4%B8%AA%E4%BD%93%E6%88%B7%E6%89%BF%E6%8B%85%E9%AB%98%E9%A2%9D%E7%A4%BE%E4%BF%9D%23) `165.0K 🔥` `+223%`
1. [难怪女明星无论多瘦脸都是饱满的](https://s.weibo.com/weibo?q=%23%E9%9A%BE%E6%80%AA%E5%A5%B3%E6%98%8E%E6%98%9F%E6%97%A0%E8%AE%BA%E5%A4%9A%E7%98%A6%E8%84%B8%E9%83%BD%E6%98%AF%E9%A5%B1%E6%BB%A1%E7%9A%84%23) `163.3K 🔥` `+198%`
1. [辛芷蕾认出自己车急喊别刮](https://s.weibo.com/weibo?q=%23%E8%BE%9B%E8%8A%B7%E8%95%BE%E8%AE%A4%E5%87%BA%E8%87%AA%E5%B7%B1%E8%BD%A6%E6%80%A5%E5%96%8A%E5%88%AB%E5%88%AE%23) `161.2K 🔥` `+164%`
1. [中国女子印尼遭快艇螺旋桨切断身亡](https://s.weibo.com/weibo?q=%23%E4%B8%AD%E5%9B%BD%E5%A5%B3%E5%AD%90%E5%8D%B0%E5%B0%BC%E9%81%AD%E5%BF%AB%E8%89%87%E8%9E%BA%E6%97%8B%E6%A1%A8%E5%88%87%E6%96%AD%E8%BA%AB%E4%BA%A1%23) `150.1K 🔥` `+224%`
1. [印度 歼10CE](https://s.weibo.com/weibo?q=%23%E5%8D%B0%E5%BA%A6%20%E6%AD%BC10CE%23) `136.2K 🔥` `+423%`
1. [后会友期 文吉儿](https://s.weibo.com/weibo?q=%23%E5%90%8E%E4%BC%9A%E5%8F%8B%E6%9C%9F%20%E6%96%87%E5%90%89%E5%84%BF%23) `119.6K 🔥` `+240%`
1. [后会友期大结局提前](https://s.weibo.com/weibo?q=%23%E5%90%8E%E4%BC%9A%E5%8F%8B%E6%9C%9F%E5%A4%A7%E7%BB%93%E5%B1%80%E6%8F%90%E5%89%8D%23) `104.4K 🔥` `+194%`
1. [金晨 午餐肉怎么这么像假的](https://s.weibo.com/weibo?q=%23%E9%87%91%E6%99%A8%20%E5%8D%88%E9%A4%90%E8%82%89%E6%80%8E%E4%B9%88%E8%BF%99%E4%B9%88%E5%83%8F%E5%81%87%E7%9A%84%23) `219.7K 🔥`

Updated at 2026-12-25 09:42:50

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
