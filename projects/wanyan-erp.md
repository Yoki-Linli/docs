# wanyan-erp · 聚合管理后台

「妄言内部管理系统」——聚合管理后台，分业务侧与平台侧。

## 技术栈

- Python 3.14+、Starlette、uvicorn、SQLite（WAL）
- 业务核心零第三方依赖，仅 web 层使用 uvicorn / starlette / openpyxl / multipart

## 规模

- 27 个模块、139 条路由
- 9 套 331 项测试 + 31 项端到端实例协议测试

## 业务侧

- 报销 → 凭证 → 账簿 → 报表 → 结账 → 报税
- 人事：考勤、工资、社保
- 采购、销售、库存、成本、生产、质量
- CRM 看板
- 资产、税务

## 平台侧：集成管理终端

- 发布更新包（SHA-256）、发布单、推送任务、回滚
- 账号三档处置：封禁 / 禁言 / 断水
- 超管密钥：PBKDF2 只存哈希，明文仅在签发时显示一次，可吊销

## 四条设计决定

1. 中枢辐射，不并仓库——各业务系统经由集成终端协同。
2. 核心零第三方依赖，只有 web 层引入 uvicorn / starlette / openpyxl / multipart。
3. 金额一律整数分（`money.py`），杜绝浮点误差。
4. 期间结账后锁死，只能红冲，不能改旧账。

## 关键模块

`app/ledger.py`、`close.py`、`report.py`、`bus.py`、`hr.py`、`inventory.py`、`assets.py`、`taxmod.py`、`modules.py`、`console.py`、`iam.py`、`tokenlib.py`（HS256）、`module_registry.py`、`web/`

## 集成端点

`GET /api/instance/manifest`、`POST /beat`、`GET/POST /pull`、`POST /ack`、`POST /retry`、`GET /accounts`

## 测试

9 套 331 项 + e2e 31 项全部通过。

## 已知边界

- 单主体单套账
- 导出只有 Excel
- 部分外部模型接口待接

## 状态

内部使用中。
