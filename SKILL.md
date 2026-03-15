---
name: crypto-hot-topics
description: 币圈热门内容综合查询技能包。包含：(1) 币安广场热门话题 (2) 聪明钱流入排行 (3) Meme代币快讯 (4) 交易信号。触发词：币圈热度小结、热门代币、聪明钱、meme币、交易信号
---

# 币圈热度小结 - 技能套件

这是一个技能包，整合了以下技能：

## 包含技能

### 1. crypto-market-rank（加密货币市场排名）
- 聪明钱流入代币排行（Smart Money Inflow）
- 社交热度排行（Social Hype）
- 搜索热度排行
- Binance Alpha 代币
- Meme 代币排行
- 交易员盈亏排行

**触发词**：聪明钱、smart money、排行榜、热门代币

### 2. meme-rush（Meme 代币快讯）
- 新上线的 Meme 代币
- Pump.fun、Four.meme 等 Launchpad
- 热门话题

**触发词**：meme币、新币、launchpad

### 3. trading-signal（交易信号）
- 链上聪明钱信号
- 买入/卖出信号
- 触发价格、现价、最大收益

**触发词**：交易信号、买卖信号

## 使用方法

当用户说：
- "币圈热度小结" → 使用全部技能
- "聪明钱买入最多的代币" → 使用 crypto-market-rank
- "meme币" → 使用 meme-rush
- "交易信号" → 使用 trading-signal

## 备用信息获取渠道

如果以上技能无法使用，可以手动获取：

### Browser 工具（币安广场）
```
https://www.binance.com/zh-CN/square/trending
```

### Binance API（价格）
```bash
curl -s "https://api.binance.com/api/v3/ticker/price?symbol=BTCUSDT"
```
