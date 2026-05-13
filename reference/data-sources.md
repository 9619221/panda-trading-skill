# 数据获取参考（OKX 优先）

> 加密货币首选 **OKX** 公开 API（无需 Key、无频率限制对个人使用够、数据维度最全）。
> 美股 / A 股 / 外汇等仍用其他数据源——见后文。

---

## 一、OKX API 概览

**Base URL**：`https://www.okx.com`（如果在国内访问慢，可以试 `https://aws.okx.com`）

OKX 比 Binance/CoinGecko 多出来的关键数据（**对庄家思维 / 威科夫 / VSA 分析极有价值**）：
- **资金费率**（funding rate）— 反映杠杆资金多空持仓代价
- **未平仓合约**（open interest）— 反映市场参与度，威科夫"努力与结果"法则的关键输入
- **多空比**（long/short ratio）— 直接照妖镜，看散户/大户在哪边

---

## 二、OKX 关键端点

### 1. 现货 / 合约价格快照

```
WebFetch URL: https://www.okx.com/api/v5/market/ticker?instId=BTC-USDT
```

返回字段（关注）：
- `last` — 最新成交价
- `lastSz` — 最新成交量
- `askPx` / `bidPx` — 卖一/买一
- `open24h` / `high24h` / `low24h` — 24h 开高低
- `volCcy24h` — 24h 成交额（USDT）
- `vol24h` — 24h 成交量（币）
- `ts` — 时间戳

### 2. K 线（最常用）

```
WebFetch URL: https://www.okx.com/api/v5/market/candles?instId=BTC-USDT&bar=4H&limit=100
```

`bar` 取值（**注意大小写**）：
- 分钟：`1m` / `3m` / `5m` / `15m` / `30m`（小写 m）
- 小时：`1H` / `2H` / `4H` / `6H` / `12H`（**大写 H**）
- 天/周/月：`1D` / `1W` / `1M` / `3M`（**大写**）

返回每条 K：`[ts, open, high, low, close, vol, volCcy, volCcyQuote, confirm]`
（confirm = 0 表示这根 K 还在生成中，1 = 已完结）

### 3. 历史 K 线（更长时间）

```
WebFetch URL: https://www.okx.com/api/v5/market/history-candles?instId=BTC-USDT&bar=1D&after=1700000000000&limit=300
```

`after` 是毫秒时间戳，倒序往前取。

### 4. 永续合约：资金费率（**讲师威科夫派会爱**）

```
WebFetch URL: https://www.okx.com/api/v5/public/funding-rate?instId=BTC-USDT-SWAP
```

返回：
- `fundingRate` — 当前资金费率（如 0.0001 = 0.01%）
- `nextFundingRate` — 预测的下次资金费率
- `fundingTime` / `nextFundingTime` — 时间

**解读**（讲师立场）：
- 资金费率 > 0.05% 持续多日 → 多头杠杆过热，**容易被收割**（庄家洗盘高发期）
- 资金费率 < -0.05% 持续多日 → 空头杠杆过热，**容易被逼空**
- 接近 0 → 市场中性

### 5. 资金费率历史（看持续性）

```
WebFetch URL: https://www.okx.com/api/v5/public/funding-rate-history?instId=BTC-USDT-SWAP&limit=20
```

### 6. 未平仓合约（持仓量）

```
WebFetch URL: https://www.okx.com/api/v5/public/open-interest?instType=SWAP&instId=BTC-USDT-SWAP
```

返回：
- `oi` — 持仓张数
- `oiCcy` — 持仓量（币）
- `oiUsd` — 持仓量（USD）

**解读**：
- OI 上升 + 价格上涨 = 真多头进场（看多）
- OI 上升 + 价格下跌 = 真空头进场（看空）
- OI 下降 + 价格上涨 = 空头平仓（**反弹而非反转**）
- OI 下降 + 价格下跌 = 多头平仓（**回调而非反转**）

### 7. 多空持仓比（散户调查器）

```
WebFetch URL: https://www.okx.com/api/v5/rubik/stat/contracts/long-short-account-ratio?ccy=BTC&period=4H
```

返回时间序列：`[ts, longShortRatio]`

**解读**（讲师立场，这是反指）：
- 多空比 > 2.0 → 散户极度看多 → **常见反向信号**
- 多空比 < 0.5 → 散户极度看空 → **常见反向信号**
- 接近 1.0 → 平衡

### 8. 大单成交（大资金动向）

```
WebFetch URL: https://www.okx.com/api/v5/rubik/stat/taker-volume?ccy=BTC&instType=SPOT&period=4H
```

返回：主动买/卖盘成交量。**主动买 > 主动卖 持续** = 真有人在吃单。

---

## 三、OKX 品种代码格式

| 类型 | 格式 | 示例 |
|---|---|---|
| 现货 | `{币种}-USDT` | `BTC-USDT` / `ETH-USDT` / `SOL-USDT` |
| 永续合约 | `{币种}-USDT-SWAP` | `BTC-USDT-SWAP` |
| 交割合约 | `{币种}-USDT-{日期}` | `BTC-USDT-241227` |
| 币本位永续 | `{币种}-USD-SWAP` | `BTC-USD-SWAP` |

**用户没指定时默认**：USDT 现货（`BTC-USDT`）。如果用户提到"合约"、"杠杆"、"开多/空"、"爆仓"，切到永续合约（`BTC-USDT-SWAP`）。

---

## 四、推荐的"标准抓取流程"（4H 主图为例）

每次 Skill 触发时，Claude 应该**至少**抓这 3 个端点：

```
# 1. 100 根 4H K 线 — 主图结构
WebFetch: https://www.okx.com/api/v5/market/candles?instId=BTC-USDT&bar=4H&limit=100

# 2. 24h 当前快照
WebFetch: https://www.okx.com/api/v5/market/ticker?instId=BTC-USDT

# 3. 永续资金费率 + 持仓量（庄家思维必看）
WebFetch: https://www.okx.com/api/v5/public/funding-rate?instId=BTC-USDT-SWAP
WebFetch: https://www.okx.com/api/v5/public/open-interest?instType=SWAP&instId=BTC-USDT-SWAP
```

**升级抓取**（用户问"为什么涨" / "杠杆数据怎样" / 涉及反转判断时再加）：

```
# 4. 多空比（散户情绪反指）
WebFetch: https://www.okx.com/api/v5/rubik/stat/contracts/long-short-account-ratio?ccy=BTC&period=4H

# 5. 大单成交（主力动向）
WebFetch: https://www.okx.com/api/v5/rubik/stat/taker-volume?ccy=BTC&instType=SPOT&period=4H

# 6. 触发图（小周期入场）
WebFetch: https://www.okx.com/api/v5/market/candles?instId=BTC-USDT&bar=15m&limit=100
```

---

## 五、把 OKX 数据怎么喂给六段式

### 第一段「原始事实」要包含：
- 现价 + 24h 高低 + 24h 量
- 最近 7-10 根 4H K 的形态描述（比如"连续 3 根带长上影"、"末尾一根十字星"等）
- **资金费率**（现+预测）和 **OI 趋势**（最近 24h 上升/下降）— 这是 OKX 独有

### 第二段「趋势判定」要补充：
- "OI 与价格同步上行 → 真多头"、"价涨 OI 跌 → 反弹假动作"

### 第四段「五派交叉」威科夫一行要写：
- "资金费率 +0.04% 中性 / 多空比 1.8 偏多过热 / OI 持续上升 → 努力与结果同步，多头未到衰竭"

### 第六段「共振打分」加一项：
| 维度 | 得分 |
|---|---|
| 杠杆面（资金费率+OI+多空比 不过热）| ✓/⚠/✗ |

---

## 六、其他市场（非加密货币）

### 美股 / ETF — Yahoo Finance

```
WebFetch URL: https://query1.finance.yahoo.com/v8/finance/chart/AAPL?interval=1d&range=3mo
```

参数：
- `ticker`：`AAPL` / `TSLA` / `SPY` / `QQQ`
- `interval`：`1m`/`5m`/`15m`/`60m`/`1d`/`1wk`/`1mo`
- `range`：`5d`/`1mo`/`3mo`/`6mo`/`1y`/`5y`

### A 股 / 港股 — 搜索兜底

```
WebSearch: "{品种} 走势 技术分析 [当前月份]"
```

雪球、东方财富、新浪财经的报价页都能抓。
代码格式：`sh600519`（上交所）/ `sz000001`（深交所）/ `hk00700`（港股）

### 外汇 — Yahoo Finance

```
WebFetch URL: https://query1.finance.yahoo.com/v8/finance/chart/EURUSD=X?interval=1d&range=3mo
```

主要对：`EURUSD=X` / `GBPUSD=X` / `USDJPY=X` / `USDCNY=X`

---

## 七、OKX 抓不到时的兜底顺序

1. CoinGecko：`https://api.coingecko.com/api/v3/coins/bitcoin?sparkline=true`
2. Binance：`https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=4h&limit=100`
3. WebSearch：`{品种} {周期} technical analysis {当前月份}`
4. **以上都失败** → 直接告诉用户："OKX/CoinGecko 都连不上，能告诉我现价 + 最近 3 天的高低点吗？或截图发我。"

**绝不编数字**。

---

## 八、Claude 自己算的指标

WebFetch 拿到 OHLC 数组后，Claude 自己计算（不要花太多 token 跑全套）：
- **最近一根的 MACD 值**（DIF / DEA / 柱）— 用 EMA12-EMA26、DEA = EMA(DIF, 9)
- **最近一根的布林带位置**（中轨 = 20 周期 SMA、上下 ±2σ）
- **EMA60 当前值** — 判断价在均线上下
- **关键支撑/阻力**：从近 100 根 K 中找触碰 ≥ 3 次的水平价

只标当前值 + 最近 3-5 根的趋势变化，不逐根列。
