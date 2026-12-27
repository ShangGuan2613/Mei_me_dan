# 03 · 媒介编译层 · Web & UI 工程落地（v1.0）

本目录提供前端可直接消费的 Design Tokens 与网页落地规则，衔接 [`product-elements/`](../product-elements/README.md) 与最高宪法 [`constitution.md`](../../00-manifesto/constitution.md)。

---

## 本目录资产

- [`tokens.css`](./tokens.css) — 原生 CSS Custom Properties（OKLCH 宣纸/夜墨双境、汇文正楷字栈、黄金角度与阻尼曲线、单光源光晕、书口安全区、语义辅助色）
- [`tokens.json`](./tokens.json) — 平台无关结构化 Token 源文件（供 Web、iOS/macOS、Figma 与 AI Agent 消费）

---

## 网页设计 6 条落地铁律（`web` 模式：骨 35% · 韵 35% · 势 30%）

1. **一页一道单源天光**：全页仅使用一套柔焦羽化的 `36°` 天顶日光锥（可随光标缓慢偏转），严禁在页面中部叠加第二套互不相干的多边形背景造成几何打架。
2. **引入汇文正楷分包 WebFont**：在 `<head>` 中引入 `https://cdn.jsdelivr.net/gh/eterfinal/ReiFonts@master/HuiwenZhengkai/result.css`，并预置本地仿宋/楷体/文楷兜底栈。
3. **无框流式长卷**：废弃传统“Hero 框 + 三栏特性卡片框 + 价格方框”的 SaaS 模板；以**主峰（大三角）→ 黄金鱼尾分隔 → 裸落于纸面的内容与交互原子**贯穿全页。
4. **顶部渐隐与右侧书口安全区**：固定页眉必须自带垂直宣纸渐隐背景；右侧竖排书口题签保留独立外缘通道（正文安全边距 `--margin-folio`），零穿刺、零压字。
5. **诗词对偶主标题**：核心大标题主动按语义双行对偶断句，钳制最大字号防止窄屏孤字换行。
6. **轻盈探索感**：在不干扰阅读与转化的前提下，把品牌徽标、分隔与演示模块做成可轻触、可旋转 `36°` 或可触发黄金递归的活体细节。
