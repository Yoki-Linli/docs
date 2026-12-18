# wanyan-site · 官网 + 论坛 + 实时聊天

官网首页、论坛、实时聊天、管理台，一个服务进程，零第三方依赖。

## 技术栈

- Node.js 原生 `http` + `node:sqlite`，零依赖

## 页面

- `/` 官网、`/forum` 论坛、`/live` 实时聊天、`/admin` 管理台、`/healthz` 健康检查

## API

- 注册、登录、发帖、回复、点赞
- SSE 实时流：`/live/stream`
- 管理 API：概览、用户、帖子、消息、举报、审核、配置

## 安全规则

- 未登录 401，非 admin 403
- 管理员不能取消自己的 admin，不能封禁 / 禁言自己
- 被封禁 / 禁言的用户会被清掉 session
- 首个注册用户自动成为 admin；官方账号 `wanyan` 为种子账号，不可登录

## 部署

- Nginx 反代；SSE 必须 `proxy_buffering off` + `gzip off` + `Connection ''` + `chunked_transfer_encoding off` + 3600s
- 每日 3 点 `sqlite3 .backup` 备份，保留 14 天

## 内容

`content/` 下放 Markdown 发帖，`YYYY-MM-DD/*.md`，`scripts/publish-content.mjs` 发布。

## 已知边界

- 无邮件找回密码
- 无 FTS5 全文搜索
- 单机 SSE 内存广播
- 无文件上传
- 词表审核
- 无操作日志
- 禁言是全局的

## 状态

- 版本 0.3.0
- 已上线
