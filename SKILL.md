---
name: crypto-hot-topics
description: 快速获取币安广场热门话题和主流币行情，整理成有趣的币圈热搜帖子。适用于：(1) 用户要求发每日速递 (2) 用户要求盘点热点 (3) 用户要求整理币圈新闻 (4) 用户说"币圈热度小结"
---

# 币圈热度小结

## 功能概述

快速获取币圈最新热点信息，整理成有趣的社交媒体帖子。

## 信息获取渠道

### 1. Browser 工具（币安广场）

访问币安广场热门话题页面获取热议代币和话题：

```bash
# 热门文章页面
https://www.binance.com/zh-CN/square/trending
```

### 2. Binance API（主流币价格）

获取实时价格：

```bash
curl -s "https://api.binance.com/api/v3/ticker/price?symbol=BTCUSDT"
curl -s "https://api.binance.com/api/v3/ticker/price?symbol=ETHUSDT"
curl -s "https://api.binance.com/api/v3/ticker/price?symbol=BNBUSDT"
curl -s "https://api.binance.com/api/v3/ticker/price?symbol=SOLUSDT"
curl -s "https://api.binance.com/api/v3/ticker/price?symbol=FILUSDT"
```

## 工作流程

### Step 1: 启动浏览器

```bash
browser action=start profile=openclaw
```

### Step 2: 打开热门话题页面

```bash
browser action=open url="https://www.binance.com/zh-CN/square/trending" profile=openclaw
```

### Step 3: 获取快照

```bash
browser action=snapshot compact=true profile=openclaw
```

### Step 4: 分析内容

从快照中提取：
- 热门代币（$BTC, $ETH, $FIL, $ROBO 等）
- 热门话题（伊朗局势、油价、ETF 等）
- 社区情绪

### Step 5: 获取实时价格

用 Binance API 获取主流币价格。

### Step 6: 整理帖子

按照以下模板整理：

```
📰 币圈热搜风云榜 - YYYY年M月D日

🔥 今日行情
• BTC：$XXXXX
• ETH：$XXXX
• ...

🏆 十大热门代币
1. XXX - 话题描述
2. XXX - 话题描述
...

💥 三大顶流话题
1. 话题1
2. 话题2
3. 话题3
```

## 帖子风格

- 加入 emoji 增加趣味性
- 使用口语化表达
- 适当玩梗
- 保持专业但不死板

## 示例输出

```
📰 币圈热搜风云榜 - 2026年3月15日

🔥 今日行情
• BTC：$71,586 📈
• ETH：$2,108
...

🏆 十大热门代币
🥇 BTC - 8万大关保卫战打响！
🥈 ETH - 4000梦还能续上吗？
...
```

## 注意事项

1. 先给用户预览，确认后再发送
2. 使用 square-post skill 发帖
3. 关闭浏览器释放资源
