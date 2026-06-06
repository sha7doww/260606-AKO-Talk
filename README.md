# AKO 内部分享 · Slides

介绍 **AKO (Agentic Kernel Optimization)** 的 HTML 幻灯片。图片为主、文字为辅，讲述重心是我们「为什么 agentic 的方式做 kernel 优化效果好」的思考。

## 放映

直接用浏览器打开 `slides/deck.html`（双击即可，无需服务器），按 `F11` 全屏。

| 操作 | 按键 |
|---|---|
| 下一页 / 上一页 | `→` `←`（或空格 / `PgUp` `PgDn`） |
| 跳到第 N 页 | 数字键 `1`–`9` |
| 回到首页 | `Home` / `R` |
| **显隐演讲备注** | `N`（每页口播要点，浮层在右下角；不会进入投影正文，也不会进 PDF） |

> 中文字体优先用 Google Fonts 的思源黑/宋体，断网时自动回退到系统 PingFang SC，照样好看。

## 导出 PDF（备用交付）

浏览器里 `Cmd/Ctrl + P` → 目标选「另存为 PDF」→ 纸张方向横向、边距「无」、勾选「背景图形」。框架已配 `@media print`，一页一屏，备注浮层不出现。

## 结构

```
slides/
├── deck.html         # 22 页主 deck + 演讲备注（#speaker-notes JSON）
├── styles.css        # 设计系统（深色满屏图 / 暖色 / 分栏 / 大字断言）
├── deck-stage.js     # 复用的 <deck-stage> 放映组件（缩放/导航/打印）
└── assets/
    ├── figures/      # sNN-*.png = GPT Pro 生成的机器人插图；reuse-* = 仓库现有图
    └── charts/       # 复用的结果柱状图
```

## 配图

14 张机器人场景图用 GPT Pro 生成（以 `AKO4ALL/assets/hero.png` 为参考保持吉祥物形象一致）；封面 / 工具 / 收尾页复用三个 AKO 仓库的现有 hero、logo、modes 与结果图。
