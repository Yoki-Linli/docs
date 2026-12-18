# peiwang-app · 陪玩平台移动端

陪玩平台移动端，复用 [peiwang-admin](peiwang-admin.md) 的后端接口。

## 技术栈

- Expo SDK 58 + expo-router + TypeScript

## 设计文档

`docs/CONTRACT.md`（接口契约）、`发布手册.md`、`功能清单.md`、`验收清单.md`

## 构建

```bash
node scripts/build-android.mjs        # 环境自检 → 预检 → 构建
```

- 构建时必须带 `--no-bytecode`
- 依赖按锁文件安装，不要直接 `npm install`

## 已知边界

- Android SDK / JDK 环境在本机尚未就绪
- Expo 项目 ID 与 Expo 账号待登录补齐

## 状态

开发中。
