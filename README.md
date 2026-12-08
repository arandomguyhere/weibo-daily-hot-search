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

1. [梁杰财遇害案震动中美舆论](https://s.weibo.com/weibo?q=%23%E6%A2%81%E6%9D%B0%E8%B4%A2%E9%81%87%E5%AE%B3%E6%A1%88%E9%9C%87%E5%8A%A8%E4%B8%AD%E7%BE%8E%E8%88%86%E8%AE%BA%23) `1.7M 🔥` `NEW`
1. [原来眼睛生病了世界是这个样子](https://s.weibo.com/weibo?q=%23%E5%8E%9F%E6%9D%A5%E7%9C%BC%E7%9D%9B%E7%94%9F%E7%97%85%E4%BA%86%E4%B8%96%E7%95%8C%E6%98%AF%E8%BF%99%E4%B8%AA%E6%A0%B7%E5%AD%90%23) `1.0M 🔥` `NEW`
1. [2026中国经济高频词](https://s.weibo.com/weibo?q=%232026%E4%B8%AD%E5%9B%BD%E7%BB%8F%E6%B5%8E%E9%AB%98%E9%A2%91%E8%AF%8D%23) `948.7K 🔥` `NEW`
1. [智界汽车累计交付突破20万辆](https://s.weibo.com/weibo?q=%23%E6%99%BA%E7%95%8C%E6%B1%BD%E8%BD%A6%E7%B4%AF%E8%AE%A1%E4%BA%A4%E4%BB%98%E7%AA%81%E7%A0%B420%E4%B8%87%E8%BE%86%23) `942.3K 🔥` `NEW`
1. [曝湖南卫视跨年演唱会嘉宾](https://s.weibo.com/weibo?q=%23%E6%9B%9D%E6%B9%96%E5%8D%97%E5%8D%AB%E8%A7%86%E8%B7%A8%E5%B9%B4%E6%BC%94%E5%94%B1%E4%BC%9A%E5%98%89%E5%AE%BE%23) `928.1K 🔥` `NEW`
1. [多位韩裔演员为梁杰财发声捐款](https://s.weibo.com/weibo?q=%23%E5%A4%9A%E4%BD%8D%E9%9F%A9%E8%A3%94%E6%BC%94%E5%91%98%E4%B8%BA%E6%A2%81%E6%9D%B0%E8%B4%A2%E5%8F%91%E5%A3%B0%E6%8D%90%E6%AC%BE%23) `882.5K 🔥` `NEW`
1. [吴彦祖再为梁杰财发声](https://s.weibo.com/weibo?q=%23%E5%90%B4%E5%BD%A6%E7%A5%96%E5%86%8D%E4%B8%BA%E6%A2%81%E6%9D%B0%E8%B4%A2%E5%8F%91%E5%A3%B0%23) `822.3K 🔥` `NEW`
1. [水溶性维生素多补没事系谣言](https://s.weibo.com/weibo?q=%23%E6%B0%B4%E6%BA%B6%E6%80%A7%E7%BB%B4%E7%94%9F%E7%B4%A0%E5%A4%9A%E8%A1%A5%E6%B2%A1%E4%BA%8B%E7%B3%BB%E8%B0%A3%E8%A8%80%23) `743.3K 🔥` `NEW`
1. [孩子被喂布洛芬2年确诊肾病综合征](https://s.weibo.com/weibo?q=%23%E5%AD%A9%E5%AD%90%E8%A2%AB%E5%96%82%E5%B8%83%E6%B4%9B%E8%8A%AC2%E5%B9%B4%E7%A1%AE%E8%AF%8A%E8%82%BE%E7%97%85%E7%BB%BC%E5%90%88%E5%BE%81%23) `728.3K 🔥` `NEW`
1. [小罗伯特唐尼后天将来华宣传复联5](https://s.weibo.com/weibo?q=%23%E5%B0%8F%E7%BD%97%E4%BC%AF%E7%89%B9%E5%94%90%E5%B0%BC%E5%90%8E%E5%A4%A9%E5%B0%86%E6%9D%A5%E5%8D%8E%E5%AE%A3%E4%BC%A0%E5%A4%8D%E8%81%945%23) `654.4K 🔥` `NEW`
1. [TheShy没有拉扯iG](https://s.weibo.com/weibo?q=%23TheShy%E6%B2%A1%E6%9C%89%E6%8B%89%E6%89%AFiG%23) `465.3K 🔥` `NEW`
1. [现在吊水扎针都发展到这个程度了](https://s.weibo.com/weibo?q=%23%E7%8E%B0%E5%9C%A8%E5%90%8A%E6%B0%B4%E6%89%8E%E9%92%88%E9%83%BD%E5%8F%91%E5%B1%95%E5%88%B0%E8%BF%99%E4%B8%AA%E7%A8%8B%E5%BA%A6%E4%BA%86%23) `461.0K 🔥` `NEW`
1. [梁杰财](https://s.weibo.com/weibo?q=%23%E6%A2%81%E6%9D%B0%E8%B4%A2%23) `456.4K 🔥` `NEW`
1. [人民日报谈赵丽颖等人担任体制内职务](https://s.weibo.com/weibo?q=%23%E4%BA%BA%E6%B0%91%E6%97%A5%E6%8A%A5%E8%B0%88%E8%B5%B5%E4%B8%BD%E9%A2%96%E7%AD%89%E4%BA%BA%E6%8B%85%E4%BB%BB%E4%BD%93%E5%88%B6%E5%86%85%E8%81%8C%E5%8A%A1%23) `446.0K 🔥` `NEW`
1. [小罗伯特唐尼 无视刘思慕](https://s.weibo.com/weibo?q=%23%E5%B0%8F%E7%BD%97%E4%BC%AF%E7%89%B9%E5%94%90%E5%B0%BC%20%E6%97%A0%E8%A7%86%E5%88%98%E6%80%9D%E6%85%95%23) `441.5K 🔥` `NEW`
1. [麻枝准去世](https://s.weibo.com/weibo?q=%23%E9%BA%BB%E6%9E%9D%E5%87%86%E5%8E%BB%E4%B8%96%23) `432.5K 🔥` `NEW`
1. [纽约地铁亚裔男子遭围殴无人相助](https://s.weibo.com/weibo?q=%23%E7%BA%BD%E7%BA%A6%E5%9C%B0%E9%93%81%E4%BA%9A%E8%A3%94%E7%94%B7%E5%AD%90%E9%81%AD%E5%9B%B4%E6%AE%B4%E6%97%A0%E4%BA%BA%E7%9B%B8%E5%8A%A9%23) `429.7K 🔥` `NEW`
1. [杨紫琼为梁杰财捐款](https://s.weibo.com/weibo?q=%23%E6%9D%A8%E7%B4%AB%E7%90%BC%E4%B8%BA%E6%A2%81%E6%9D%B0%E8%B4%A2%E6%8D%90%E6%AC%BE%23) `418.5K 🔥` `NEW`
1. [张佳宁产后首条动态](https://s.weibo.com/weibo?q=%23%E5%BC%A0%E4%BD%B3%E5%AE%81%E4%BA%A7%E5%90%8E%E9%A6%96%E6%9D%A1%E5%8A%A8%E6%80%81%23) `417.8K 🔥` `NEW`
1. [王楚然逗黄景瑜](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E6%A5%9A%E7%84%B6%E9%80%97%E9%BB%84%E6%99%AF%E7%91%9C%23) `286.7K 🔥` `NEW`
1. [卢伟冰称小米18定价4999做不到](https://s.weibo.com/weibo?q=%23%E5%8D%A2%E4%BC%9F%E5%86%B0%E7%A7%B0%E5%B0%8F%E7%B1%B318%E5%AE%9A%E4%BB%B74999%E5%81%9A%E4%B8%8D%E5%88%B0%23) `263.7K 🔥` `NEW`
1. [成都警方通报持刀伤人案致2死4伤](https://s.weibo.com/weibo?q=%23%E6%88%90%E9%83%BD%E8%AD%A6%E6%96%B9%E9%80%9A%E6%8A%A5%E6%8C%81%E5%88%80%E4%BC%A4%E4%BA%BA%E6%A1%88%E8%87%B42%E6%AD%BB4%E4%BC%A4%23) `263.0K 🔥` `NEW`
1. [谷爱凌ins转发了自己的时尚帖](https://s.weibo.com/weibo?q=%23%E8%B0%B7%E7%88%B1%E5%87%8Cins%E8%BD%AC%E5%8F%91%E4%BA%86%E8%87%AA%E5%B7%B1%E7%9A%84%E6%97%B6%E5%B0%9A%E5%B8%96%23) `261.6K 🔥` `NEW`
1. [任时完晒与薛仁雅合照](https://s.weibo.com/weibo?q=%23%E4%BB%BB%E6%97%B6%E5%AE%8C%E6%99%92%E4%B8%8E%E8%96%9B%E4%BB%81%E9%9B%85%E5%90%88%E7%85%A7%23) `260.2K 🔥` `NEW`
1. [3个硬汉的5天4夜](https://s.weibo.com/weibo?q=%233%E4%B8%AA%E7%A1%AC%E6%B1%89%E7%9A%845%E5%A4%A94%E5%A4%9C%23) `259.3K 🔥` `NEW`
1. [纽约地铁又一名亚裔遇袭](https://s.weibo.com/weibo?q=%23%E7%BA%BD%E7%BA%A6%E5%9C%B0%E9%93%81%E5%8F%88%E4%B8%80%E5%90%8D%E4%BA%9A%E8%A3%94%E9%81%87%E8%A2%AD%23) `257.1K 🔥` `NEW`
1. [尖叫之夜神图有了](https://s.weibo.com/weibo?q=%23%E5%B0%96%E5%8F%AB%E4%B9%8B%E5%A4%9C%E7%A5%9E%E5%9B%BE%E6%9C%89%E4%BA%86%23) `256.3K 🔥` `NEW`
1. [纽约黑人男子谈华人被视作软弱](https://s.weibo.com/weibo?q=%23%E7%BA%BD%E7%BA%A6%E9%BB%91%E4%BA%BA%E7%94%B7%E5%AD%90%E8%B0%88%E5%8D%8E%E4%BA%BA%E8%A2%AB%E8%A7%86%E4%BD%9C%E8%BD%AF%E5%BC%B1%23) `255.6K 🔥` `NEW`
1. [12月12日全美游行](https://s.weibo.com/weibo?q=%2312%E6%9C%8812%E6%97%A5%E5%85%A8%E7%BE%8E%E6%B8%B8%E8%A1%8C%23) `250.8K 🔥` `NEW`
1. [NewJeans分开活动](https://s.weibo.com/weibo?q=%23NewJeans%E5%88%86%E5%BC%80%E6%B4%BB%E5%8A%A8%23) `241.5K 🔥` `NEW`
1. [发现AI有点像00年的互联网](https://s.weibo.com/weibo?q=%23%E5%8F%91%E7%8E%B0AI%E6%9C%89%E7%82%B9%E5%83%8F00%E5%B9%B4%E7%9A%84%E4%BA%92%E8%81%94%E7%BD%91%23) `240.9K 🔥` `NEW`
1. [田曦薇沈佳润贴贴](https://s.weibo.com/weibo?q=%23%E7%94%B0%E6%9B%A6%E8%96%87%E6%B2%88%E4%BD%B3%E6%B6%A6%E8%B4%B4%E8%B4%B4%23) `239.5K 🔥` `NEW`
1. [华裔美甲店老板遭袭退伍军人相救](https://s.weibo.com/weibo?q=%23%E5%8D%8E%E8%A3%94%E7%BE%8E%E7%94%B2%E5%BA%97%E8%80%81%E6%9D%BF%E9%81%AD%E8%A2%AD%E9%80%80%E4%BC%8D%E5%86%9B%E4%BA%BA%E7%9B%B8%E6%95%91%23) `238.7K 🔥` `NEW`
1. [140斤宝妈半年减47斤美回孕前](https://s.weibo.com/weibo?q=%23140%E6%96%A4%E5%AE%9D%E5%A6%88%E5%8D%8A%E5%B9%B4%E5%87%8F47%E6%96%A4%E7%BE%8E%E5%9B%9E%E5%AD%95%E5%89%8D%23) `220.1K 🔥` `NEW`
1. [想花我的钱就必须尊重我](https://s.weibo.com/weibo?q=%23%E6%83%B3%E8%8A%B1%E6%88%91%E7%9A%84%E9%92%B1%E5%B0%B1%E5%BF%85%E9%A1%BB%E5%B0%8A%E9%87%8D%E6%88%91%23) `219.4K 🔥` `NEW`
1. [美国治安怎么了](https://s.weibo.com/weibo?q=%23%E7%BE%8E%E5%9B%BD%E6%B2%BB%E5%AE%89%E6%80%8E%E4%B9%88%E4%BA%86%23) `206.4K 🔥` `NEW`
1. [沈佳润个人综艺首秀](https://s.weibo.com/weibo?q=%23%E6%B2%88%E4%BD%B3%E6%B6%A6%E4%B8%AA%E4%BA%BA%E7%BB%BC%E8%89%BA%E9%A6%96%E7%A7%80%23) `203.3K 🔥` `NEW`
1. [赵默笙十年了我还是吃这一套](https://s.weibo.com/weibo?q=%23%E8%B5%B5%E9%BB%98%E7%AC%99%E5%8D%81%E5%B9%B4%E4%BA%86%E6%88%91%E8%BF%98%E6%98%AF%E5%90%83%E8%BF%99%E4%B8%80%E5%A5%97%23) `194.5K 🔥` `NEW`
1. [屋顶上的韩国人 空包弹警告驱散](https://s.weibo.com/weibo?q=%23%E5%B1%8B%E9%A1%B6%E4%B8%8A%E7%9A%84%E9%9F%A9%E5%9B%BD%E4%BA%BA%20%E7%A9%BA%E5%8C%85%E5%BC%B9%E8%AD%A6%E5%91%8A%E9%A9%B1%E6%95%A3%23) `193.2K 🔥` `NEW`
1. [空姐提醒上洗手间反遭老人一巴掌](https://s.weibo.com/weibo?q=%23%E7%A9%BA%E5%A7%90%E6%8F%90%E9%86%92%E4%B8%8A%E6%B4%97%E6%89%8B%E9%97%B4%E5%8F%8D%E9%81%AD%E8%80%81%E4%BA%BA%E4%B8%80%E5%B7%B4%E6%8E%8C%23) `186.9K 🔥` `NEW`
1. [黄旭熙](https://s.weibo.com/weibo?q=%23%E9%BB%84%E6%97%AD%E7%86%99%23) `186.3K 🔥` `NEW`
1. [WTT香港总决赛9日赛程](https://s.weibo.com/weibo?q=%23WTT%E9%A6%99%E6%B8%AF%E6%80%BB%E5%86%B3%E8%B5%9B9%E6%97%A5%E8%B5%9B%E7%A8%8B%23) `183.4K 🔥` `NEW`
1. [纽约华裔女老板遭袭面部鲜血直流](https://s.weibo.com/weibo?q=%23%E7%BA%BD%E7%BA%A6%E5%8D%8E%E8%A3%94%E5%A5%B3%E8%80%81%E6%9D%BF%E9%81%AD%E8%A2%AD%E9%9D%A2%E9%83%A8%E9%B2%9C%E8%A1%80%E7%9B%B4%E6%B5%81%23) `156.5K 🔥` `NEW`
1. [陈昊宇看戚薇的眼神](https://s.weibo.com/weibo?q=%23%E9%99%88%E6%98%8A%E5%AE%87%E7%9C%8B%E6%88%9A%E8%96%87%E7%9A%84%E7%9C%BC%E7%A5%9E%23) `150.8K 🔥` `NEW`
1. [甲亢哥不知许昕是世界冠军](https://s.weibo.com/weibo?q=%23%E7%94%B2%E4%BA%A2%E5%93%A5%E4%B8%8D%E7%9F%A5%E8%AE%B8%E6%98%95%E6%98%AF%E4%B8%96%E7%95%8C%E5%86%A0%E5%86%9B%23) `150.7K 🔥` `NEW`
1. [男子掌掴空姐后因高龄不适暂未问询](https://s.weibo.com/weibo?q=%23%E7%94%B7%E5%AD%90%E6%8E%8C%E6%8E%B4%E7%A9%BA%E5%A7%90%E5%90%8E%E5%9B%A0%E9%AB%98%E9%BE%84%E4%B8%8D%E9%80%82%E6%9A%82%E6%9C%AA%E9%97%AE%E8%AF%A2%23) `150.1K 🔥` `NEW`
1. [杀害男友女子认罪称没钱赔](https://s.weibo.com/weibo?q=%23%E6%9D%80%E5%AE%B3%E7%94%B7%E5%8F%8B%E5%A5%B3%E5%AD%90%E8%AE%A4%E7%BD%AA%E7%A7%B0%E6%B2%A1%E9%92%B1%E8%B5%94%23) `149.9K 🔥` `NEW`
1. [当年智商税淋浴房拆掉倒贴300](https://s.weibo.com/weibo?q=%23%E5%BD%93%E5%B9%B4%E6%99%BA%E5%95%86%E7%A8%8E%E6%B7%8B%E6%B5%B4%E6%88%BF%E6%8B%86%E6%8E%89%E5%80%92%E8%B4%B4300%23) `144.5K 🔥` `NEW`
1. [费大厨快给Red大厨加工资](https://s.weibo.com/weibo?q=%23%E8%B4%B9%E5%A4%A7%E5%8E%A8%E5%BF%AB%E7%BB%99Red%E5%A4%A7%E5%8E%A8%E5%8A%A0%E5%B7%A5%E8%B5%84%23) `130.8K 🔥` `NEW`
1. [美军航母打击群14名水兵自杀身亡](https://s.weibo.com/weibo?q=%23%E7%BE%8E%E5%86%9B%E8%88%AA%E6%AF%8D%E6%89%93%E5%87%BB%E7%BE%A414%E5%90%8D%E6%B0%B4%E5%85%B5%E8%87%AA%E6%9D%80%E8%BA%AB%E4%BA%A1%23) `129.5K 🔥` `NEW`
1. [人类对闲鱼的开发根本没有瓶颈期](https://s.weibo.com/weibo?q=%23%E4%BA%BA%E7%B1%BB%E5%AF%B9%E9%97%B2%E9%B1%BC%E7%9A%84%E5%BC%80%E5%8F%91%E6%A0%B9%E6%9C%AC%E6%B2%A1%E6%9C%89%E7%93%B6%E9%A2%88%E6%9C%9F%23) `128.9K 🔥` `NEW`
1. [家长呼吁取消家委会和护校岗](https://s.weibo.com/weibo?q=%23%E5%AE%B6%E9%95%BF%E5%91%BC%E5%90%81%E5%8F%96%E6%B6%88%E5%AE%B6%E5%A7%94%E4%BC%9A%E5%92%8C%E6%8A%A4%E6%A0%A1%E5%B2%97%23) `128.1K 🔥` `NEW`

Updated at 2026-12-08 16:27:57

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
