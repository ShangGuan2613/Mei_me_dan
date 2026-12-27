# 03 · 媒介编译层 · Web & Product Interface

将 `Mei_me_dan` 元物理公理编译为可直接用于前端工程的 Design Tokens 与界面规范。

---

## 媒介重心配置

- **工具与复杂产品（`product`）**：`秩序 50% · 呼吸 35% · 锋芒 15%`
- **品牌官网与展示页（`web`）**：`秩序 35% · 呼吸 35% · 锋芒 30%`

## 本目录资产

- [`tokens.json`](./tokens.json) — 平台无关的结构化 Token 源文件（可供 Web、iOS/macOS、Figma、AI Agent 消费）
- [`tokens.css`](./tokens.css) — 可直接 `@import` 的原生 CSS Custom Properties（支持 Light/Dark 双主题与 4 档媒介 Register）

## 界面落地 5 条硬规则

1. **卡片去盒化优先**：在工具界面中，优先使用留白距离和 `--bg-surface` 与 `--bg-canvas` 的柔和色差区分区域，仅在边界不清晰时加 `1px solid var(--border-hairline)`。
2. **单屏单一主按钮**：每个可视区域只允许一个高对比主行动按钮（默认温润墨黑 `--ink-primary` 或品牌铜金 `--accent-gold`），避免到处都是彩色按钮造成视觉焦虑。
3. **微润黄金三角作为微交互语言**：选中态、导航高亮、下拉箭头、步骤进度均可使用统一的 **Soft Apex Mark**，配合 `--ease-fluid` 平滑过渡。
4. **自然焦点与按压反馈**：Hover 时以极柔和底色变化（`--bg-facet`）响应；Active 时轻微内收（`scale(0.985)`），传递 Apple 式的真实物理手感。
5. **宽屏不拉烂阅读行宽**：即便屏幕宽达 2560px，文本流依然锁定在 `max-width: 64ch` 以内，把富余空间留给黄金比例的呼吸感。
