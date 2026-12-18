# 项目文档库

项目文档库（对外版）。

每个项目一页：做什么的、技术栈、核心设计、怎么跑、现在到哪一步、已知边界。
服务器地址、账号、个人路径这类内部信息不收录。

## 项目索引

### 业务系统

| 项目 | 一句话 | 技术栈 |
|---|---|---|
| [peiwang-admin](projects/peiwang-admin.md) | 多端陪玩 / 护航业务管理系统：多店铺、报备、抽成结算、财务对账、权限与审计 | React 18 · AntD 5 · Express · node:sqlite · Electron · .NET 8 WPF |
| [peiwang-app](projects/peiwang-app.md) | 陪玩平台移动端，共用 peiwang-admin 的后端 | Expo SDK 58 · expo-router · TypeScript |
| [wanyan-erp](projects/wanyan-erp.md) | 聚合管理后台：财务 / 人事 / 供应链 / 生产 / 质量 / CRM / BI | Python 3.14+ · Starlette · SQLite WAL |
| [wanyan-site](projects/wanyan-site.md) | 官网 + 论坛 + 实时聊天 + 管理台，一个服务进程 | Node 原生 http · node:sqlite（零依赖） |

### AI 工程与工具

| 项目 | 一句话 | 技术栈 |
|---|---|---|
| [wanyan-auto-memory](projects/wanyan-auto-memory.md) | DSH 自动记忆插件：按会话触发，向会话注入记忆包 | JavaScript · Node.js |
| [wanyan-func-doc](projects/wanyan-func-doc.md) | 功能进展文档插件：自动维护每个项目的 docs/FUNCTIONS.md | JavaScript · Node.js |
| [clip2note](projects/clip2note.md) | Android 剪贴板文本自动归档到小米笔记 | HookNext · Java · SQLite · MCP |
| [bili-trae-fix](projects/bili-trae-fix.md) | bili 客户端压缩工具 404 的代理补丁 | Node.js · DSH 插件 |

### 其他仓库

- `wanyan-memory` — 跨会话记忆读写（Skill Provider）
- `wanyan-panel` — 面板（React 插件）
- `vdisp` — 虚拟屏
- `eyes` — 视觉采集
- `dsh-trae-child-model` — Trae 子模型路由
- `memewiki` — 梗百科
- `duanshui-site` — 断水官网（零依赖静态站）

## 怎么读

- 每页顺序固定：定位 → 技术栈 → 规模 / 状态 → 核心设计 → 运行 / 测试 → 已知边界。
- 规模数字来自各仓库 README / 源码统计；引用外部资料的地方会注明。
- 仓库：https://github.com/Yoki-Linli/docs

## 许可

文档文字可自由阅读、引用（注明出处）；对应的代码仓库为私有项目，未授权不得复制、分发。
