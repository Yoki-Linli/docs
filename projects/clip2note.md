# clip2note · 剪贴板自动归档到小米笔记

Android 剪贴板文本自动归档到小米笔记「剪贴归档」。

## 链路

复制 → 百度输入法读剪贴板 → HookNext 钩 `ClipData.Item.getText()` → daemon 每 1.5 秒调 MCP `refresh_records` → `records.db` → 去重查前台 App → 追加 `note.db`

## 关键决定

- 钩输入法而不是系统框架（LSPosed 不允许 hook 系统框架）
- 钩 `getText()` 拿复制时刻的内容
- 来源 App = 复制时刻前台 App（近似）
- 5 秒去重
- daemon 自己用 HTTP 调 MCP（`initialize` → `notifications/initialized` → `tools/call`），复用 session id

## 组件

- `/data/adb/modules/clip2note`
- `/data/local/tmp/clip2note.cursor`
- `note.db`
- HookNext 配置 id=2（百度输入法）

## 已知边界

- 只捕获文本
- 来源是近似值
- 需要 MCP 服务在跑
- 无周期刷新

## 状态

自用。
