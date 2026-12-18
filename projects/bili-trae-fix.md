# bili-trae-fix · 压缩工具 404 的代理补丁

给 bili 客户端打的 3 处补丁，修「压缩工具 404」。

## 根因

Trae 端点 `/api/agent/v3/llm_utils_chat` 不在 `MODEL_API_SUFFIX` 正则里 → 请求直发、不经代理 → 没有会话状态。

## 三处改动

1. 正则追加 Trae 端点（`dist/agent/dsh-native.js`，改前备份 `.bak-0.1.212-20261108`）
2. `billion-context.json` 声明该 provider：`protocol: openai`、`window: 200k`
3. 装回 `dsh-compaction-fallback`

## 验证

11 项断言 + 真机请求冒烟（上游返回 401 code:1001，说明请求已由代理转发、进入业务层认证）。

## 注意

升级会覆盖改动，升级后需重跑 `apply.mjs`。

## 状态

临时补丁，等上游修复。
