# 01 · 字排声音与阻尼物理（Typography & Motion v1.0）

字体是 `Mei_me_dan` 最先击中人心的灵魂。我们以**汇文正楷 × 上世纪老书铅印字格**取代平庸冰冷的系统默认黑体，以**纸折与榫卯的 Apple 级自然阻尼**取代生硬机械动画。

---

## 一、老书铅印字格（Letterpress Book Voice）

| 角色 | Token | 字栈定义 | 职责 |
| :--- | :--- | :--- | :--- |
| **主书版字族** | `--font-book` | `"Huiwen-ZhengKai", "STFangsong", "Kaiti SC", "LXGW WenKai", "Songti SC", Georgia, serif` | 全部中文标题、导语、正文、无框控件文字与竖排题签 |
| **西文铅字衬线** | `--font-latin` | `"Baskerville", "Iowan Old Style", "Palatino Linotype", "Huiwen-ZhengKai", Georgia, serif` | 英文副题、罗马数字、黄金坐标（`φ 1.618` / `36°`） |
| **精密代码等宽** | `--font-code` | `"LXGW WenKai Mono Screen", "SF Mono", ui-monospace, monospace` | 仅用于代码片段与高密度等宽数据列 |

- **开源 WebFont 按需切片入口**：
  `https://cdn.jsdelivr.net/gh/eterfinal/ReiFonts@master/HuiwenZhengkai/result.css`

---

## 二、老书排版的五条铁律

1. **诗词对偶断句，严禁单字孤行**：大号中文标题必须按语义节奏主动对偶断行（例如 `少一分尖锐，` / `多十分从容。`），并严格钳制字号上限，杜绝最后一个字孤零零掉到下一行。
2. **字距微松、行高宽裕**：
   - 主标题：`letter-spacing: 0.08em`，`line-height: 1.28–1.34`；
   - 正文：`letter-spacing: 0.03em`，`line-height: 1.85–1.95`，单行宽度锁定 `28–38` 汉字（`52–58ch`）；
   - 竖排书口题签：`writing-mode: vertical-rl`，`letter-spacing: 0.30em–0.34em`。
3. **克制的字号阶梯**（温和按 $\sqrt{\varphi} \approx 1.272$ 展开）：
   - 眉批/坐标：`11.5px – 12.5px`
   - 控件/列表项：`13.5px – 14.5px`
   - 正文阅读：`15px – 16px`
   - 章节标题：`26px – 36px`
   - 首屏/海报宣言：`clamp(32px, 4.4vw, 54px)`
4. **高密度工具产品的阅读降级策略**：在极小字号（`< 13px`）或超密数据表格中，保持 `--font-book` 下的仿宋/文楷清晰笔划，必要时放宽字距 `0.02em` 并增加行高至 `1.65`，绝不退回冷硬默认黑体破坏品牌统一感。
5. **图文严守避让**：任何文字不得与装饰三角形、水印或竖排书口题签发生重叠压字。

---

## 三、纸折与榫卯动效物理（Apple 级流畅阻尼）

1. **临界阻尼，绝不轻浮回弹**：
   - 空间与形态流转：`--ease-fluid: cubic-bezier(0.22, 1, 0.36, 1)`（`380ms – 720ms`）
   - 微交互与轻触响应：`--ease-tactile: cubic-bezier(0.2, 0.8, 0.2, 1)`（`160ms – 200ms`）
2. **36° 黄金步进旋转**：十瓣圆印与开关圆钮的旋转角度恒为 `36°` 或 `72°` 的整数倍，呈现木构榫卯般的精准落位感。
3. **天光高阻尼跟随**：单源 `36°` 光锥随光标以低阻尼系数（`lerp 0.04`）缓慢偏转，模拟自然日光漫移，杜绝神经质抖动；尊重 `prefers-reduced-motion: reduce`。
