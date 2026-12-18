# wanyan-auto-memory · 自动记忆插件

DSH（DeepSeek Harness）的自动记忆插件：在会话开始时按需注入一段记忆包。

- 仓库：[Yoki-Linli/wanyan-auto-memory](https://github.com/Yoki-Linli/wanyan-auto-memory)

## 技术

- JavaScript / Node.js 插件，挂在 `agent/pre-step` 钩子上

## 四条触发线

1. 新会话首次
2. 会话空闲 ≥ 5 小时（可配置）
3. 记忆库 mtime 签名变化
4. 手动 `/wanyan-memory`

## 节流

同一会话通过 `injectedOnce` 去重，避免重复注入。

## 记忆包内容

- `10-状态/会话/*.md` 最新 3 片
- `20-会话/` 最新 2 篇
- `50-教训/` 最新 3 条
- 一段「你现在该做的」

默认上限 2600 字符（可配置）。

## 原子性与容错

- 状态文件按会话 id 存
- 临时文件 + rename 原子写
- 异常吞掉并返回原 decision，不阻塞主流程

## 日志

按会话增量写 `60-原料/对话日志/YYYY-MM-DD_<sid8>.md`，跳过 plugin 来源。

## 验证

`node verify.mjs`：7 组 19 项断言。
