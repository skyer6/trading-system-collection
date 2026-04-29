# 🚀 交易系统源码收集库

> 收集自 GitHub 最优秀的开源交易系统，用于学习 AI 驱动的量化交易
> 
> 收集时间: 2026-04-29
> 
> 账号: skyer6

---

## 📋 分类总览

### 🥇 Tier 1：行业标杆 (49.5k⭐)

| # | 项目 | Stars | 大小 | 说明 |
|---|------|-------|------|------|
| 1 | **[freqtrade](https://github.com/skyer6/freqtrade)** | 49.5k⭐ | 770MB | **行业标准**加密货币交易机器人，支持30+交易所、回测、策略编写、Telegram控制、Docker部署 |

### 🥈 Tier 2：强化学习/深度学习驱动

| # | 项目 | Stars | 大小 | 说明 |
|---|------|-------|------|------|
| 2 | **[RL-Bitcoin-trading-bot](https://github.com/skyer6/RL-Bitcoin-trading-bot)** | 410⭐ | 511MB | **PPO强化学习** BTC交易机器人，TensorFlow实现 |
| 3 | **[tradingbot](https://github.com/skyer6/tradingbot)** | 84⭐ | 1.1MB | **DRL黄金交易** XAUUSD，PPO+Dreamer算法 |
| 4 | **[TradeAI](https://github.com/skyer6/TradeAI-Advancing-Algorithmic-Trading-Systems-with-Time-Series-Transformer-for-Cryptocurrency-Data)** | - | 99MB | **Time-Series Transformer** 深度学习加密货币量化交易 |
| 5 | **[open-ai-trading-bot](https://github.com/skyer6/open-ai-trading-bot)** | 15⭐ | 216KB | **OpenAI Gym** 强化学习交易框架 |
| 6 | **[Keras-Neuro-Evolution-Trading-Bot-Skeleton](https://github.com/skyer6/Keras-Neuro-Evolution-Trading-Bot-Skeleton)** | 98⭐ | 8.5MB | **神经进化** Keras神经网络进化交易 |

### 🥉 Tier 3：AI驱动/智能交易

| # | 项目 | Stars | 大小 | 说明 |
|---|------|-------|------|------|
| 7 | **[ai-crypto-trading-bot](https://github.com/skyer6/ai-crypto-trading-bot)** | 8⭐ | 712KB | **OpenAI+提示工程** 分析OHLC数据执行交易 |
| 8 | **[Crypto_pulse_AI](https://github.com/skyer6/Crypto_pulse_AI)** | - | 67MB | AI加密货币仪表盘+风险管理+多平台控制 |

### 📚 Tier 4：策略库

| # | 项目 | Stars | 大小 | 说明 |
|---|------|-------|------|------|
| 9 | **[freqtrade-strategies](https://github.com/skyer6/freqtrade-strategies)** | 5.1k⭐ | 28MB | Freqtrade官方策略集 |
| 10 | **[NostalgiaForInfinity](https://github.com/skyer6/NostalgiaForInfinity)** | 热门 | 274MB | **最强开源交易策略**，实战验证 |

---

## 🗂️ 项目详情

### 1. freqtrade (49.5k⭐)
**路径**: `~/trading-projects/freqtrade/`
**学习重点**:
- 策略系统架构 (Strategy/Agent)
- 回测引擎 (Backtesting)
- 风险管理 (Risk Management)
- 交易所集成 (Exchange Integration)
- 部署架构 (Docker/Systemd)
- Web 仪表盘

### 2. RL-Bitcoin-trading-bot (410⭐)
**路径**: `~/trading-projects/RL-Bitcoin-trading-bot/`
**学习重点**:
- PPO 算法实盘应用
- 强化学习环境构建 (Gym)
- BTC 交易特征工程
- 模型训练与评估

### 3. tradingbot (84⭐)
**路径**: `~/trading-projects/tradingbot/`
**学习重点**:
- PPO + Dreamer 双算法
- XAUUSD 黄金交易
- DRL 部署框架

### 4. TradeAI
**路径**: `~/trading-projects/TradeAI/`
**学习重点**:
- Time-Series Transformer 架构
- 深度学习量化策略
- 加密货币数据处理

### 5. NostalgiaForInfinity
**路径**: `~/trading-projects/NostalgiaForInfinity/`
**学习重点**:
- 实盘验证的高频策略
- 多指标组合
- 风险控制机制

---

## 📊 技术栈分布

| 技术栈 | 项目数 | 项目 |
|--------|--------|------|
| Python | 10/10 | 全部 |
| TensorFlow/PyTorch | 4 | RL-Bitcoin, tradingbot, TradeAI, Keras-Neuro |
| ChatGPT/LLM | 2 | ai-crypto-trading-bot, Crypto_pulse_AI |
| Docker | 1 | freqtrade |
| React/Vue | 2 | Crypto_pulse_AI, freqtrade |
| Telegram Bot | 1 | freqtrade |

---

## 🎯 学习路线

```
Phase 1: 基础架构 (freqtrade)
  → 理解交易机器人基本架构
  → 策略编写和回测
  
Phase 2: AI/ML集成
  → 强化学习 (RL-Bitcoin-trading-bot)
  → 深度学习 (TradeAI)
  
Phase 3: 实盘策略
  → 参考 NostalgiaForInfinity 策略逻辑
  → 融合 AI 信号

Phase 4: 构建自己的系统
  → 整合到已有的 05_高级交易系统
  → 融合所有学到的设计模式
```

---

*所有项目均为公开开源项目，Fork 用于学习研究*
