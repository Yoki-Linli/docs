# wanyan-func-doc · 功能进展文档插件

DSH（DeepSeek Harness）插件，自动维护每个项目的 `docs/FUNCTIONS.md`。

- 仓库：[Yoki-Linli/wanyan-func-doc](https://github.com/Yoki-Linli/wanyan-func-doc)

## 两条轨道

- **语义轨**：模型在每轮收尾调用 `update_func_doc`，写「完成了哪些功能 / 完成了哪些内容 / 完善了什么」
- **机械轨**：`agent/turn-stopping` 自动记本轮工具调用次数、改了哪些文件、耗时
- 两条轨靠 `<!-- turn:N -->` 对齐成同一条目

## 行为

- 同轮合并、跨轮追加
- 只补某一栏时继承旧值
- 新项目首次自动建骨架

## 配置

`docPath`、`ensureOnCreate`、`recordEveryTurn`、`skipSubagents`、`promptRule`

## 边界

- 子代理不写
- 文档 > 512 KiB 后只追加
- shell 写文件抓不到

## 验证

`node selftest.mjs`：9 项断言。
