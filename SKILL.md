---
name: crypto-hot-topics
description: 币圈内容综合技能包。包含：(1) 币安广场热门话题 (2) BSC链聪明钱流入调研 (3) 每日速递/行情播报。触发词：币圈热度小结、bsc聪明钱、每日速递、热门代币
---

# 币圈内容综合技能包

这是一个整合了多个币圈资讯技能的套件。

## 包含技能

### 1. bsc-smart-money（BSC链聪明钱流入调研）
- 查询BSC链上聪明钱买入最多的代币
- 深度分析市值最高的3个代币
- 按市值排序并计算等值美元

**触发词**：聪明钱、bsc聪明钱、bsc链聪明钱流入

### 2. crypto-market-rank（加密货币市场排名）
- 聪明钱流入代币排行（Smart Money Inflow）
- 社交热度排行（Social Hype）
- 搜索热度排行
- Binance Alpha 代币
- Meme 代币排行
- 交易员盈亏排行

**触发词**：热门代币、排行榜、meme币

### 3. 每日速递（手动获取）
- 获取主流币实时价格（Binance API）
- 整理行情分析
- 发布到社交平台

**触发词**：每日速递、今日行情

## 使用方法

当用户说：
- "bsc聪明钱" → 使用 bsc-smart-money 技能
- "币圈热度小结" → 使用 crypto-market-rank + 手动获取热门话题
- "每日速递" → 获取价格并发布行情

## 技能详细说明

### bsc-smart-money

**API端点**:
```
POST https://web3.binance.com/bapi/defi/v1/public/wallet-direct/tracker/wallet/token/inflow/rank/query
```

**参数**:
```json
{
  "chainId": "56",
  "period": "24h",
  "tagType": 2
}
```

**BNB价格**:
```
GET https://api.binance.com/api/v3/ticker/price?symbol=BNBUSDT
```

### 每日速递

**价格获取**:
```bash
curl -s "https://api.binance.com/api/v3/ticker/price?symbol=BTCUSDT"
curl -s "https://api.binance.com/api/v3/ticker/price?symbol=ETHUSDT"
curl -s "https://api.binance.com/api/v3/ticker/price?symbol=BNBUSDT"
curl -s "https://api.binance.com/api/v3/ticker/price?symbol=SOLUSDT"
curl -s "https://api.binance.com/api/v3/ticker/price?symbol=DOGEUSDT"
```

## 输出风格

- 加入 emoji 增加趣味性
- 使用口语化表达
- 适当玩梗
- 先给用户预览，确认后再发送

## 示例

```
📰 今日速递 - 2026年3月15日

🔥 今日行情
• BTC：$71,586 📈
• ETH：$2,108
...

📊 行情分析
...
```

或

```
📰 BSC链 聪明钱动向 - 2026年3月15日

🏆 聪明钱买入最多的10个代币
...
```
