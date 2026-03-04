# CLAUDE.md — Claude Code 项目上下文

> 每次session开始时，先阅读本文件，再阅读 docs/ 下相关文档。

## 项目简介

AI辅助ETH/USDT模拟交易系统，三个独立进程：
1. **Python后端** (FastAPI, port 8000): 数据采集、量化信号、AI决策、模拟交易、风控、Market Mind管理
2. **Next.js前端** (Dashboard, port 3000): K线图表、决策展示、Market Mind编辑、绩效统计、系统控制
3. **Overseer Agent** (Telegram Bot): 7×24在线，状态感知，与用户沟通，不做交易决策

**核心概念: Market Mind** — AI的认知状态文档(JSON)，包含市场信念、策略权重、历史教训、偏差意识。每次AI决策调用时注入，影响信号过滤和决策生成。详见 `docs/ARCHITECTURE.md` 的 3.1 节。

## 当前状态

- **Phase 1**: 全部完成（25个任务），进入部署阶段
- **测试**: 51个单元测试通过 (risk/decision/paper/mind模块)
- **待部署**: T025 VPS三进程部署 (systemd + nginx)
- 详见 `docs/CURRENT_STATUS.md`

## 文档索引

| 文档 | 内容 |
|------|------|
| `docs/ARCHITECTURE.md` | 系统架构（**必读**） |
| `docs/PRD_PHASE1.md` | Phase 1需求规格 |
| `docs/TASK_QUEUE.md` | 任务清单与进度 |
| `docs/DECISIONS.md` | 设计决策记录 (28条) |
| `docs/CURRENT_STATUS.md` | 当前进度与基础设施状态 |
| `docs/market_mind_init.json` | Market Mind初始模板 |

## 目录结构

```
backend/
├── src/
│   ├── api/main.py            # FastAPI应用 (23个端点 + WebSocket)
│   ├── data/
│   │   ├── binance_client.py  # Binance REST数据采集 (指数退避重试)
│   │   └── kline_service.py   # K线存储/查询/回填
│   ├── quant/library.py       # 量化策略库 (EMA+ADX, Supertrend, Donchian)
│   ├── ai/decision_engine.py  # AI决策引擎 (Agent Filter + 回退逻辑)
│   ├── mind/market_mind.py    # Market Mind加载/保存/注入/历史
│   ├── risk/engine.py         # 风控引擎 (硬性规则 + Market Mind动态规则)
│   ├── trading/paper_engine.py # 模拟交易 (手续费0.1% + 滑点0.05%)
│   ├── db/
│   │   ├── database.py        # SQLAlchemy (SQLite)
│   │   ├── models.py          # 6张表: klines, decisions, trades, performance, market_mind_history
│   │   └── init_db.py         # 建表初始化
│   ├── orchestrator/service.py # 调度器 (APScheduler, 4小时周期)
│   ├── agent/
│   │   ├── main.py            # Telegram Bot主程序
│   │   └── api_client.py      # 后端API客户端
│   └── config.py              # 全局配置 (dataclass + 环境变量)
├── tests/                     # pytest (conftest + 4个测试模块)
├── data/
│   ├── trading_system.db      # SQLite数据库 (运行时)
│   └── market_mind.json       # Market Mind状态 (运行时)
├── requirements.txt
└── scripts/setup_venv.sh

frontend/
├── src/
│   ├── app/
│   │   ├── page.tsx           # Dashboard: K线 + 持仓 + 策略面板
│   │   ├── mind/page.tsx      # Market Mind: 查看/编辑/历史
│   │   ├── decisions/page.tsx # 决策历史: 搜索 + 展开推理
│   │   ├── performance/page.tsx # 绩效: 资金曲线 + 指标
│   │   ├── system/page.tsx    # 系统控制: 健康/调度/手动触发
│   │   └── layout.tsx         # 根布局
│   ├── components/
│   │   ├── layout/app-shell.tsx           # 导航栏 (含移动端汉堡菜单)
│   │   ├── dashboard/
│   │   │   ├── price-chart.tsx            # Lightweight Charts K线图
│   │   │   ├── summary-cards.tsx          # 价格/权益/敞口/决策卡片
│   │   │   ├── strategy-lab.tsx           # 策略面板 (信号+Pine脚本)
│   │   │   └── timeframe-switcher.tsx     # 1h/4h/1d切换
│   │   └── performance/equity-chart.tsx   # 资金曲线图
│   ├── lib/
│   │   ├── api.ts             # API客户端 (全部fetch函数)
│   │   └── types.ts           # TypeScript接口定义
│   ├── stores/dashboard-store.ts  # Zustand (timeframe + autoRefresh)
│   └── hooks/
│       ├── use-dashboard-data.ts  # 数据获取 + 15秒自动刷新
│       └── use-live-feed.ts       # WebSocket实时价格 (指数退避重连)
├── package.json               # Next.js 14, React 18, TypeScript 5.7
├── tailwind.config.ts         # 暗色主题配色
└── next.config.js

deploy/
├── systemd/                   # trading-backend/frontend/agent.service
├── nginx/trading-system.conf  # 反向代理 (API + WebSocket + 前端)
├── scripts/                   # preflight/render/install/full_deploy/post_check
└── README.md                  # 部署指南

scripts/
├── dev_start.sh               # 本地三进程启动
├── dev_stop.sh                # 停止
└── dev_status.sh              # 状态检查
```

## 架构核心概念

### 分析周期（每4小时或手动触发）

```
Binance API → fetch_and_store_klines → SQLite
                                         ↓
                    ┌─ daily_klines (120根) + hourly_klines (24根)
                    ├─ quant_signals (3策略加权)
Orchestrator 打包 → ├─ market_mind (JSON)
                    ├─ portfolio (当前持仓)
                    └─ recent_decisions (最近5条)
                                         ↓
                    AI Decision Engine (Agent Filter + 回退MA交叉)
                                         ↓
                    Risk Engine (硬性规则检查 + 动态调整)
                                         ↓
                    Paper Engine (模拟执行, 含手续费/滑点)
                                         ↓
                    Save to DB + WebSocket推送 + Telegram通知
```

### 量化策略库

| 策略 | 权重 | 类型 | 核心逻辑 |
|------|------|------|----------|
| EMA + ADX | 45% | 趋势跟踪 | EMA20>EMA50 且 ADX≥25 |
| Supertrend ATR | 35% | 趋势跟踪 | ATR动态带(周期10, 乘数3.0) |
| Donchian Breakout | 20% | 突破 | 20根K线高低通道突破 |

### Agent Filter（认知层）

Market Mind策略权重 × 市场体制乘数 → 调整原始量化信号强度 → 最低阈值0.18过滤弱信号

### 风控硬性规则

| 规则 | 默认值 | 说明 |
|------|--------|------|
| 单笔仓位上限 | 20% | `MAX_POSITION_PCT` |
| 总敞口上限 | 60% | `MAX_EXPOSURE_PCT` |
| 止损距离上限 | 8% | `MAX_STOP_LOSS_PCT` |
| 日亏损上限 | 5% | `MAX_DAILY_LOSS_PCT` |

动态规则从Market Mind的`bias_awareness.mitigation`文本提取。

## REST API 端点概览

| 端点 | 方法 | 用途 |
|------|------|------|
| `/api/system/health` | GET | 数据库 + 调度器健康检查 |
| `/api/system/status` | GET | 交易系统运行状态 |
| `/api/system/trigger-analysis` | POST | 手动触发分析周期 |
| `/api/system/pause` | POST | 暂停调度器 |
| `/api/system/resume` | POST | 恢复调度器 |
| `/api/klines` | GET | K线数据 (timeframe, limit, refresh) |
| `/api/portfolio` | GET | 当前持仓 + 权益 |
| `/api/decisions` | GET | 决策历史 (分页) |
| `/api/decisions/{id}` | GET | 单条决策详情 |
| `/api/trades` | GET | 交易记录 (分页) |
| `/api/performance` | GET | 资金曲线 + 指标 (sharpe, drawdown, win_rate) |
| `/api/signals` | GET | 量化信号 + 图表标记 + 策略元数据 |
| `/api/mind` | GET | Market Mind + prompt预览 |
| `/api/mind` | PUT | 更新Market Mind (replace或patch模式) |
| `/api/mind/history` | GET | Market Mind变更审计日志 |
| `/api/summary/daily` | GET | 每日摘要 |
| `/api/summary/weekly` | GET | 每周摘要 |
| `/ws/live` | WebSocket | 实时价格推送 (2秒间隔) |

## 数据库表

| 表名 | 说明 | 关键字段 |
|------|------|----------|
| `klines` | OHLCV蜡烛数据 | symbol, timeframe, open_time, OHLCV |
| `decisions` | AI交易决策 | decision, position_size_pct, entry/sl/tp, confidence, reasoning_json |
| `trades` | 模拟交易执行 | side, quantity, price, fee, slippage, pnl, decision_id(FK) |
| `performance` | 每日绩效快照 | date, equity, daily_pnl, total_return_pct, max_drawdown_pct, win_rate |
| `market_mind_history` | Mind变更审计 | changed_at, changed_by, previous_state, new_state, change_summary |

## 环境变量

参考 `.env.example` 和 `backend/.env.example`:

```bash
# Binance (公开数据不需要)
BINANCE_API_KEY=
BINANCE_API_SECRET=
BINANCE_BASE_URL=https://api.binance.com

# AI
ANTHROPIC_API_KEY=         # Claude SDK
OPENAI_API_KEY=            # OpenAI备选
AI_MODEL=claude-sonnet-4-5-20250929

# Telegram
TELEGRAM_BOT_TOKEN=
TELEGRAM_CHAT_ID=
BACKEND_API_BASE_URL=http://127.0.0.1:8000

# 交易参数
TRADING_PAIR=ETHUSDT
ANALYSIS_INTERVAL_HOURS=4
INITIAL_BALANCE=10000
MAX_POSITION_PCT=0.20
MAX_EXPOSURE_PCT=0.60
MAX_DAILY_LOSS_PCT=0.05
MAX_STOP_LOSS_PCT=0.08
TRADING_FEE_PCT=0.001
SLIPPAGE_PCT=0.0005
SCHEDULER_ENABLED=true

# 前端
NEXT_PUBLIC_API_BASE_URL=http://localhost:8000
```

## 开发规范

### 后端 Python
- **docstring**: 中文，每个函数和类必须有
- **type hints**: 所有函数参数和返回值
- **错误处理**: try/except，不静默吞错误
- **API keys**: 仅通过环境变量，禁止硬编码
- **模块路径**: `PYTHONPATH=<repo-root>` + `backend.src.*` 或直接 `src.*`

### 前端 TypeScript
- **JSDoc**: 组件和复杂函数加注释
- **Props**: 用interface定义，避免any
- **样式**: Tailwind CSS，暗色主题 (bg: #070b11, panel: #0f1723, accent: #0ea5e9)
- **状态**: Zustand管理全局状态，hooks管理数据获取

### 业务规则（不可违反）
- **Market Mind变更必须记录到history表**
- **AI决策输出必须包含 `mind_alignment` 和 `bias_check` 字段**
- **风控规则是硬性的**: AI决策必须过风控，风控不可被AI绕过
- **Agent不做交易决策**: 只查询、通知、接收用户输入

### Git
- 每个小功能独立commit
- 格式: `[模块] 描述` (例: `[quant] 添加Supertrend策略`)

## 常用命令

```bash
# 后端开发
cd backend && uvicorn src.api.main:app --reload --port 8000

# 前端开发
cd frontend && npm run dev

# Telegram Agent
cd backend && python -m src.agent.main

# 测试
cd backend && python -m pytest tests/

# 前端构建
cd frontend && npm run build

# 本地三进程管理
./scripts/dev_start.sh      # 启动 (可选 START_AGENT=true)
./scripts/dev_status.sh     # 状态
./scripts/dev_stop.sh       # 停止

# 部署 (VPS)
DRY_RUN=true PUBLIC_DOMAIN=trade.example.com ./deploy/scripts/full_deploy.sh
```

## 测试

```bash
cd backend && python -m pytest tests/ -v
```

测试覆盖4个核心模块:
- `test_decision_engine.py` — DecisionContext构建、Agent Filter、体制乘数、回退逻辑
- `test_market_mind.py` — 加载/保存/更新、校验、深度合并、历史追踪
- `test_paper_engine.py` — 账户状态重建、买卖执行、手续费/滑点、组合快照
- `test_risk_engine.py` — 仓位上限、敞口上限、止损、日亏损、动态调整

所有测试使用内存SQLite (conftest.py fixture)。

## 部署架构

```
nginx (port 80/443)
├── /api/* → backend (127.0.0.1:8000)   # FastAPI
├── /ws/*  → backend (WebSocket升级)
└── /*     → frontend (127.0.0.1:3000)  # Next.js

systemd services:
├── trading-backend.service   # uvicorn
├── trading-frontend.service  # npm start
└── trading-agent.service     # python -m (依赖backend)
```

配置模板在 `deploy/systemd/` 和 `deploy/nginx/`，通过 `deploy/scripts/render_configs.sh` 渲染变量。

## Session结束前

1. `git commit` 所有改动
2. 更新 `docs/CURRENT_STATUS.md`
3. 设计决策记录到 `docs/DECISIONS.md`
