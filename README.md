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

1. [人类简史作者预言AI两种结局](https://s.weibo.com/weibo?q=%23%E4%BA%BA%E7%B1%BB%E7%AE%80%E5%8F%B2%E4%BD%9C%E8%80%85%E9%A2%84%E8%A8%80AI%E4%B8%A4%E7%A7%8D%E7%BB%93%E5%B1%80%23) `845.9K 🔥` `NEW`
1. [我是家乡代言人](https://s.weibo.com/weibo?q=%23%E6%88%91%E6%98%AF%E5%AE%B6%E4%B9%A1%E4%BB%A3%E8%A8%80%E4%BA%BA%23) `689.9K 🔥` `NEW`
1. [紫色大丽花](https://s.weibo.com/weibo?q=%23%E7%B4%AB%E8%89%B2%E5%A4%A7%E4%B8%BD%E8%8A%B1%23) `494.6K 🔥` `NEW`
1. [唐斯垫脚文班亚马](https://s.weibo.com/weibo?q=%23%E5%94%90%E6%96%AF%E5%9E%AB%E8%84%9A%E6%96%87%E7%8F%AD%E4%BA%9A%E9%A9%AC%23) `300.6K 🔥` `NEW`
1. [詹姆斯罚球时遭湖人主场球迷狂嘘](https://s.weibo.com/weibo?q=%23%E8%A9%B9%E5%A7%86%E6%96%AF%E7%BD%9A%E7%90%83%E6%97%B6%E9%81%AD%E6%B9%96%E4%BA%BA%E4%B8%BB%E5%9C%BA%E7%90%83%E8%BF%B7%E7%8B%82%E5%98%98%23) `278.8K 🔥` `NEW`
1. [詹姆斯布朗尼首次父子对决](https://s.weibo.com/weibo?q=%23%E8%A9%B9%E5%A7%86%E6%96%AF%E5%B8%83%E6%9C%97%E5%B0%BC%E9%A6%96%E6%AC%A1%E7%88%B6%E5%AD%90%E5%AF%B9%E5%86%B3%23) `278.7K 🔥` `NEW`
1. [罗文姬女士85岁仍是韩剧一线](https://s.weibo.com/weibo?q=%23%E7%BD%97%E6%96%87%E5%A7%AC%E5%A5%B3%E5%A3%AB85%E5%B2%81%E4%BB%8D%E6%98%AF%E9%9F%A9%E5%89%A7%E4%B8%80%E7%BA%BF%23) `260.1K 🔥` `NEW`
1. [误扔女友陪了20年的兔子](https://s.weibo.com/weibo?q=%23%E8%AF%AF%E6%89%94%E5%A5%B3%E5%8F%8B%E9%99%AA%E4%BA%8620%E5%B9%B4%E7%9A%84%E5%85%94%E5%AD%90%23) `232.2K 🔥` `NEW`
1. [纯稚](https://s.weibo.com/weibo?q=%23%E7%BA%AF%E7%A8%9A%23) `231.3K 🔥` `NEW`
1. [李勒优的拼豆店比晋妈的面馆生意好](https://s.weibo.com/weibo?q=%23%E6%9D%8E%E5%8B%92%E4%BC%98%E7%9A%84%E6%8B%BC%E8%B1%86%E5%BA%97%E6%AF%94%E6%99%8B%E5%A6%88%E7%9A%84%E9%9D%A2%E9%A6%86%E7%94%9F%E6%84%8F%E5%A5%BD%23) `209.4K 🔥` `NEW`
1. [年入24万表妹攒50万借500](https://s.weibo.com/weibo?q=%23%E5%B9%B4%E5%85%A524%E4%B8%87%E8%A1%A8%E5%A6%B9%E6%94%9250%E4%B8%87%E5%80%9F500%23) `190.8K 🔥` `NEW`
1. [湖人发视频致敬詹姆斯](https://s.weibo.com/weibo?q=%23%E6%B9%96%E4%BA%BA%E5%8F%91%E8%A7%86%E9%A2%91%E8%87%B4%E6%95%AC%E8%A9%B9%E5%A7%86%E6%96%AF%23) `177.8K 🔥` `NEW`
1. [关晓彤穿着平底鞋都美得那么有冲击力](https://s.weibo.com/weibo?q=%23%E5%85%B3%E6%99%93%E5%BD%A4%E7%A9%BF%E7%9D%80%E5%B9%B3%E5%BA%95%E9%9E%8B%E9%83%BD%E7%BE%8E%E5%BE%97%E9%82%A3%E4%B9%88%E6%9C%89%E5%86%B2%E5%87%BB%E5%8A%9B%23) `163.1K 🔥` `NEW`
1. [马斯克大骂民主党众议员是美国叛徒](https://s.weibo.com/weibo?q=%23%E9%A9%AC%E6%96%AF%E5%85%8B%E5%A4%A7%E9%AA%82%E6%B0%91%E4%B8%BB%E5%85%9A%E4%BC%97%E8%AE%AE%E5%91%98%E6%98%AF%E7%BE%8E%E5%9B%BD%E5%8F%9B%E5%BE%92%23) `123.8K 🔥` `NEW`
1. [夫妻减肥背刺起来有多狠](https://s.weibo.com/weibo?q=%23%E5%A4%AB%E5%A6%BB%E5%87%8F%E8%82%A5%E8%83%8C%E5%88%BA%E8%B5%B7%E6%9D%A5%E6%9C%89%E5%A4%9A%E7%8B%A0%23) `113.9K 🔥` `NEW`
1. [就算是烂泥为娘也要用胶粘墙上](https://s.weibo.com/weibo?q=%23%E5%B0%B1%E7%AE%97%E6%98%AF%E7%83%82%E6%B3%A5%E4%B8%BA%E5%A8%98%E4%B9%9F%E8%A6%81%E7%94%A8%E8%83%B6%E7%B2%98%E5%A2%99%E4%B8%8A%23) `110.3K 🔥` `NEW`
1. [中国AI公司拒绝向Anthropic授权](https://s.weibo.com/weibo?q=%23%E4%B8%AD%E5%9B%BDAI%E5%85%AC%E5%8F%B8%E6%8B%92%E7%BB%9D%E5%90%91Anthropic%E6%8E%88%E6%9D%83%23) `101.8K 🔥` `NEW`
1. [北京河北要通地铁了](https://s.weibo.com/weibo?q=%23%E5%8C%97%E4%BA%AC%E6%B2%B3%E5%8C%97%E8%A6%81%E9%80%9A%E5%9C%B0%E9%93%81%E4%BA%86%23) `95.9K 🔥` `NEW`
1. [黄多多在妈妈的镜头下更漂亮了](https://s.weibo.com/weibo?q=%23%E9%BB%84%E5%A4%9A%E5%A4%9A%E5%9C%A8%E5%A6%88%E5%A6%88%E7%9A%84%E9%95%9C%E5%A4%B4%E4%B8%8B%E6%9B%B4%E6%BC%82%E4%BA%AE%E4%BA%86%23) `92.7K 🔥` `NEW`
1. [一部部剧带火一座座城](https://s.weibo.com/weibo?q=%23%E4%B8%80%E9%83%A8%E9%83%A8%E5%89%A7%E5%B8%A6%E7%81%AB%E4%B8%80%E5%BA%A7%E5%BA%A7%E5%9F%8E%23) `88.5K 🔥` `NEW`
1. [后会友期许飞收官独白](https://s.weibo.com/weibo?q=%23%E5%90%8E%E4%BC%9A%E5%8F%8B%E6%9C%9F%E8%AE%B8%E9%A3%9E%E6%94%B6%E5%AE%98%E7%8B%AC%E7%99%BD%23) `86.4K 🔥` `NEW`
1. [89岁院士直言不喜欢中国最帅院士称号](https://s.weibo.com/weibo?q=%2389%E5%B2%81%E9%99%A2%E5%A3%AB%E7%9B%B4%E8%A8%80%E4%B8%8D%E5%96%9C%E6%AC%A2%E4%B8%AD%E5%9B%BD%E6%9C%80%E5%B8%85%E9%99%A2%E5%A3%AB%E7%A7%B0%E5%8F%B7%23) `84.0K 🔥` `NEW`
1. [小狗被寄养多日主人来接时满眼委屈](https://s.weibo.com/weibo?q=%23%E5%B0%8F%E7%8B%97%E8%A2%AB%E5%AF%84%E5%85%BB%E5%A4%9A%E6%97%A5%E4%B8%BB%E4%BA%BA%E6%9D%A5%E6%8E%A5%E6%97%B6%E6%BB%A1%E7%9C%BC%E5%A7%94%E5%B1%88%23) `75.0K 🔥` `NEW`
1. [松岛辉空说从没怕过同辈国乒选手](https://s.weibo.com/weibo?q=%23%E6%9D%BE%E5%B2%9B%E8%BE%89%E7%A9%BA%E8%AF%B4%E4%BB%8E%E6%B2%A1%E6%80%95%E8%BF%87%E5%90%8C%E8%BE%88%E5%9B%BD%E4%B9%92%E9%80%89%E6%89%8B%23) `74.4K 🔥` `NEW`
1. [郭晓婷快来救救王天辰吧](https://s.weibo.com/weibo?q=%23%E9%83%AD%E6%99%93%E5%A9%B7%E5%BF%AB%E6%9D%A5%E6%95%91%E6%95%91%E7%8E%8B%E5%A4%A9%E8%BE%B0%E5%90%A7%23) `72.9K 🔥` `NEW`
1. [德国女子巴黎独行1小时遭多次搭讪](https://s.weibo.com/weibo?q=%23%E5%BE%B7%E5%9B%BD%E5%A5%B3%E5%AD%90%E5%B7%B4%E9%BB%8E%E7%8B%AC%E8%A1%8C1%E5%B0%8F%E6%97%B6%E9%81%AD%E5%A4%9A%E6%AC%A1%E6%90%AD%E8%AE%AA%23) `62.4K 🔥` `NEW`
1. [后会友期节目组太傲慢了](https://s.weibo.com/weibo?q=%23%E5%90%8E%E4%BC%9A%E5%8F%8B%E6%9C%9F%E8%8A%82%E7%9B%AE%E7%BB%84%E5%A4%AA%E5%82%B2%E6%85%A2%E4%BA%86%23) `1.2M 🔥` `+447%`
1. [来余额宝抽向野周边新年暴富](https://s.weibo.com/weibo?q=%23%E6%9D%A5%E4%BD%99%E9%A2%9D%E5%AE%9D%E6%8A%BD%E5%90%91%E9%87%8E%E5%91%A8%E8%BE%B9%E6%96%B0%E5%B9%B4%E6%9A%B4%E5%AF%8C%23) `553.2K 🔥` `+1010%`
1. [厉娜 想和好](https://s.weibo.com/weibo?q=%23%E5%8E%89%E5%A8%9C%20%E6%83%B3%E5%92%8C%E5%A5%BD%23) `332.5K 🔥` `+587%`
1. [人民日报评上海打车新规](https://s.weibo.com/weibo?q=%23%E4%BA%BA%E6%B0%91%E6%97%A5%E6%8A%A5%E8%AF%84%E4%B8%8A%E6%B5%B7%E6%89%93%E8%BD%A6%E6%96%B0%E8%A7%84%23) `241.6K 🔥` `+464%`
1. [月薪5000未来年收入100万](https://s.weibo.com/weibo?q=%23%E6%9C%88%E8%96%AA5000%E6%9C%AA%E6%9D%A5%E5%B9%B4%E6%94%B6%E5%85%A5100%E4%B8%87%23) `241.0K 🔥` `+469%`
1. [王楚然直播氛围和金晨完全不一样](https://s.weibo.com/weibo?q=%23%E7%8E%8B%E6%A5%9A%E7%84%B6%E7%9B%B4%E6%92%AD%E6%B0%9B%E5%9B%B4%E5%92%8C%E9%87%91%E6%99%A8%E5%AE%8C%E5%85%A8%E4%B8%8D%E4%B8%80%E6%A0%B7%23) `238.1K 🔥` `+461%`
1. [医生一百多斤踩孩子做康复](https://s.weibo.com/weibo?q=%23%E5%8C%BB%E7%94%9F%E4%B8%80%E7%99%BE%E5%A4%9A%E6%96%A4%E8%B8%A9%E5%AD%A9%E5%AD%90%E5%81%9A%E5%BA%B7%E5%A4%8D%23) `235.9K 🔥` `+460%`
1. [认不出张佳宁了](https://s.weibo.com/weibo?q=%23%E8%AE%A4%E4%B8%8D%E5%87%BA%E5%BC%A0%E4%BD%B3%E5%AE%81%E4%BA%86%23) `228.0K 🔥` `+401%`
1. [许飞给厉娜写信 赛级文青的文采](https://s.weibo.com/weibo?q=%23%E8%AE%B8%E9%A3%9E%E7%BB%99%E5%8E%89%E5%A8%9C%E5%86%99%E4%BF%A1%20%E8%B5%9B%E7%BA%A7%E6%96%87%E9%9D%92%E7%9A%84%E6%96%87%E9%87%87%23) `225.2K 🔥` `+433%`
1. [麦当劳回应河南餐厅暂停营业](https://s.weibo.com/weibo?q=%23%E9%BA%A6%E5%BD%93%E5%8A%B3%E5%9B%9E%E5%BA%94%E6%B2%B3%E5%8D%97%E9%A4%90%E5%8E%85%E6%9A%82%E5%81%9C%E8%90%A5%E4%B8%9A%23) `223.7K 🔥` `+233%`
1. [中际旭创A股股价创年内新低](https://s.weibo.com/weibo?q=%23%E4%B8%AD%E9%99%85%E6%97%AD%E5%88%9BA%E8%82%A1%E8%82%A1%E4%BB%B7%E5%88%9B%E5%B9%B4%E5%86%85%E6%96%B0%E4%BD%8E%23) `191.6K 🔥` `+493%`
1. [妈妈被孩子当众说丑崩溃流泪](https://s.weibo.com/weibo?q=%23%E5%A6%88%E5%A6%88%E8%A2%AB%E5%AD%A9%E5%AD%90%E5%BD%93%E4%BC%97%E8%AF%B4%E4%B8%91%E5%B4%A9%E6%BA%83%E6%B5%81%E6%B3%AA%23) `190.5K 🔥` `+490%`
1. [金晨曾回应庆余年2叶灵儿换角事件](https://s.weibo.com/weibo?q=%23%E9%87%91%E6%99%A8%E6%9B%BE%E5%9B%9E%E5%BA%94%E5%BA%86%E4%BD%99%E5%B9%B42%E5%8F%B6%E7%81%B5%E5%84%BF%E6%8D%A2%E8%A7%92%E4%BA%8B%E4%BB%B6%23) `188.9K 🔥` `+310%`
1. [上班后理解微信名用真名了](https://s.weibo.com/weibo?q=%23%E4%B8%8A%E7%8F%AD%E5%90%8E%E7%90%86%E8%A7%A3%E5%BE%AE%E4%BF%A1%E5%90%8D%E7%94%A8%E7%9C%9F%E5%90%8D%E4%BA%86%23) `167.5K 🔥` `+419%`
1. [马尔福从书里掉下来了](https://s.weibo.com/weibo?q=%23%E9%A9%AC%E5%B0%94%E7%A6%8F%E4%BB%8E%E4%B9%A6%E9%87%8C%E6%8E%89%E4%B8%8B%E6%9D%A5%E4%BA%86%23) `154.6K 🔥` `+268%`
1. [马思纯李沁吃瓜王天辰郭晓婷](https://s.weibo.com/weibo?q=%23%E9%A9%AC%E6%80%9D%E7%BA%AF%E6%9D%8E%E6%B2%81%E5%90%83%E7%93%9C%E7%8E%8B%E5%A4%A9%E8%BE%B0%E9%83%AD%E6%99%93%E5%A9%B7%23) `150.7K 🔥` `+329%`
1. [千万不要相信任何一双很久没穿的鞋](https://s.weibo.com/weibo?q=%23%E5%8D%83%E4%B8%87%E4%B8%8D%E8%A6%81%E7%9B%B8%E4%BF%A1%E4%BB%BB%E4%BD%95%E4%B8%80%E5%8F%8C%E5%BE%88%E4%B9%85%E6%B2%A1%E7%A9%BF%E7%9A%84%E9%9E%8B%23) `124.5K 🔥` `+248%`
1. [黄多多 小孩装大人](https://s.weibo.com/weibo?q=%23%E9%BB%84%E5%A4%9A%E5%A4%9A%20%E5%B0%8F%E5%AD%A9%E8%A3%85%E5%A4%A7%E4%BA%BA%23) `123.7K 🔥` `+192%`
1. [保洁大叔直播包饺子赞助超一年工资](https://s.weibo.com/weibo?q=%23%E4%BF%9D%E6%B4%81%E5%A4%A7%E5%8F%94%E7%9B%B4%E6%92%AD%E5%8C%85%E9%A5%BA%E5%AD%90%E8%B5%9E%E5%8A%A9%E8%B6%85%E4%B8%80%E5%B9%B4%E5%B7%A5%E8%B5%84%23) `112.0K 🔥` `+228%`
1. [200斤女子备孕吃白粥泡饭血糖失控](https://s.weibo.com/weibo?q=%23200%E6%96%A4%E5%A5%B3%E5%AD%90%E5%A4%87%E5%AD%95%E5%90%83%E7%99%BD%E7%B2%A5%E6%B3%A1%E9%A5%AD%E8%A1%80%E7%B3%96%E5%A4%B1%E6%8E%A7%23) `105.1K 🔥` `+199%`
1. [都吃不起一份饺子了还在那嘚瑟](https://s.weibo.com/weibo?q=%23%E9%83%BD%E5%90%83%E4%B8%8D%E8%B5%B7%E4%B8%80%E4%BB%BD%E9%A5%BA%E5%AD%90%E4%BA%86%E8%BF%98%E5%9C%A8%E9%82%A3%E5%98%9A%E7%91%9F%23) `96.4K 🔥` `+138%`
1. [广东人在零下36度漠河扎帐篷露营](https://s.weibo.com/weibo?q=%23%E5%B9%BF%E4%B8%9C%E4%BA%BA%E5%9C%A8%E9%9B%B6%E4%B8%8B36%E5%BA%A6%E6%BC%A0%E6%B2%B3%E6%89%8E%E5%B8%90%E7%AF%B7%E9%9C%B2%E8%90%A5%23) `82.0K 🔥` `+154%`
1. [李宇春辛芷蕾到底发生了啥](https://s.weibo.com/weibo?q=%23%E6%9D%8E%E5%AE%87%E6%98%A5%E8%BE%9B%E8%8A%B7%E8%95%BE%E5%88%B0%E5%BA%95%E5%8F%91%E7%94%9F%E4%BA%86%E5%95%A5%23) `81.0K 🔥` `+151%`
1. [许某某坠亡案正在调查中](https://s.weibo.com/weibo?q=%23%E8%AE%B8%E6%9F%90%E6%9F%90%E5%9D%A0%E4%BA%A1%E6%A1%88%E6%AD%A3%E5%9C%A8%E8%B0%83%E6%9F%A5%E4%B8%AD%23) `78.8K 🔥` `+116%`
1. [赵晓卉又辞职了](https://s.weibo.com/weibo?q=%23%E8%B5%B5%E6%99%93%E5%8D%89%E5%8F%88%E8%BE%9E%E8%81%8C%E4%BA%86%23) `72.9K 🔥` `+73%`

Updated at 2026-12-26 08:55:17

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
