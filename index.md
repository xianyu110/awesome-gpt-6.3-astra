---
layout: default
title: Awesome GPT-6.3 Astra
---

# Awesome GPT-6.3 Astra

> **GPT-6.3 Astra 玩法大全** —— GitHub × X 双源整理
>
> GPT-6.3 Astra 是 OpenAI 于 2026 年 12 月中旬发布的旗舰模型，主打**原生音视频理解**、**Persistent 持续模式**与**代码驱动创作**。本仓库汇总其最佳玩法模板、可直接复制的 prompt 原文、热门开源项目与 X 上刷屏的实测案例。

整理时间：2026-12-17 · 数据来源见文末 [来源](#来源与免责)

---

## 目录

- [一、能力基础：先搞懂为什么能这么玩](#一能力基础先搞懂为什么能这么玩)
- [二、六套玩法模板（Playbooks）](#二六套玩法模板playbooks)
- [三、贯穿所有玩法的 5 条心法](#三贯穿所有玩法的-5-条心法)
- [四、实战 Prompt 原文（可直接复制）](#四实战-prompt-原文可直接复制)
- [五、GitHub 玩法仓库精选](#五github-玩法仓库精选)
- [六、X 上的玩法流派与代表案例](#六x-上的玩法流派与代表案例)
- [七、关键数据与洞察](#七关键数据与洞察)
- [八、如何开始复刻](#八如何开始复刻)
- [来源与免责](#来源与免责)

---

## 一、能力基础：先搞懂为什么能这么玩

官方来源：[OpenAI Developers — What's new in GPT-6.3 Astra](https://developers.openai.com/codex/whats-new/gpt-63-astra)

| 新能力 | 带来的玩法 |
|---|---|
| **原生音视频理解** | 主动"看 / 听"——从击球声还原网球 3D 轨迹、凭书写动作+笔尖声推断隐藏笔迹、检查配音是否对口型 |
| **Persistent 持续模式**（Codex 点 ∞ / API 最长 24h） | 一个需求连续干数小时到一天，自己试玩关卡、反复渲染调光照；数学难题得分 67.3% → 78.5% |
| **代码驱动创作**（非抽卡式生视频） | 用 Codex 写代码 + Blender / Three.js 渲染，工程资产可复用、可迭代修改 |
| **工程能力** | Terminal-Bench 4.1 得分 **67.3%**，单任务成本约 **$4.4**（不到 Claude Fable 5.2 的 1/10） |

> **关键认知**：它**不是**视频生成模型，而是**通过写代码来制作 / 剪辑视频**。所以玩法核心是「如何组织 prompt 让它自己写工程」。Plus / Pro / Business 同档位额度提升为原来的 **3 倍**。

在 ChatGPT 桌面端输入框下方选择 `GPT-6.3 Astra`（有 Power 滑块则开 Advanced）；Codex 用应用内模型选择器或 CLI `/model`；Responses API 设 `model=gpt-6.3-astra`。

---

## 二、六套玩法模板（Playbooks）

来源：[yangzhou-chaofan/awesome-gpt6-astra-game-prompts](https://github.com/yangzhou-chaofan/awesome-gpt6-astra-game-prompts)

这套模板不按游戏类型（FPS / RPG）分，而是按**提示词组织方式**分：

| 模板 | 难度 | 核心思想 | 适合场景 |
|---|:---:|---|---|
| **P1 One-Shot Arcade** | ★ | 一条 prompt → 一个自包含 `index.html` 小游戏 | 快速原型、街机 / 跑酷 / 射击 |
| **P6 Co-Creative Design Partner** | ★ | 先让模型当游戏设计师出方案，再写代码 | 只有模糊点子、需要一起发散 |
| **P2 Spec-First Big Build** | ★★ | 先让它写 `SPEC.md`，再严格按规格构建 | 多系统、复杂 3D、怕跑偏 |
| **P3 Remaster Classic** | ★★ | 列出原作"记忆点"→ 用现代手感重制 | 复刻童年游戏、经典关卡 |
| **P5 Playable World Diorama** | ★★ | 把任意地点变成可探索 3D 微缩景观 | 城市 / 房间 / 幻想世界 / 作品集 |
| **P4 Computer-Use Player** | ★★★ | 给它"手"，看屏幕自己玩、自己测、自己录 | 自动化测试、无 API 游戏、自玩自录 |

**P4 代表案例**：零游戏 API、纯读屏 18 小时 12 分通关《宝可梦 火红》；「Build → self-play → self-record → self-edit」全自动内容流水线。

---

## 三、贯穿所有玩法的 5 条心法

仓库总结的「能复现的社区 prompt 共享契约」：

1. **明确授权** —— "我不回答澄清问题，你自己判断结果"，减少停下来追问。
2. **精确交付物** —— "一个 `index.html`，双击可开，无构建步骤"，写清楚产物形态和路径。
3. **设定验收标准** —— "完成度 > 规模，游戏手感 > 功能清单"，避免粗糙大杂烩。
4. **限定权限边界** —— "只写项目目录、禁 sudo、装依赖前先列清单"，安全且可控。
5. **对不确定性诚实** —— "无法核实的细节标注 estimated，不要编造"。

---

## 四、实战 Prompt 原文（可直接复制）

### 4.1 游戏 · 三体 IP 3D 互动场景（中文）

> 来源：[momozi1996/awesome-gpt-6.3-astra-games](https://github.com/momozi1996/awesome-gpt-6.3-astra-games) · id `p1-027`

```
请帮我做一个浏览器里可直接运行的 3D 互动场景「三体·水滴与大爆炸」（致敬三体风格，通过程序化 3D 建模与材质光效实现精致观感，同时保证流畅帧率），串联以下三段完整体验：开场演出（水滴撞向地球）：深空中悬浮一颗带大气层辉光的地球……
```

### 4.2 游戏 · 凡人修仙传 · 虚天鼎战斗（中文）

> 来源：同上 · id `p1-037`

```
请你使用 Three JS 帮我做一个《凡人修仙传》的游戏。我不要求你的速度，只要你能帮我完美的复现《凡人修仙传》动画的细微性、操作性、特效性就够了。可以先以一个场景举例，就是韩立虚天鼎的大战。
```

### 4.3 游戏 · Computer-Use 玩家（英文模板）

> 来源：[yangzhou-chaofan/.../playbooks/p4-computer-use-player.md](https://github.com/yangzhou-chaofan/awesome-gpt6-astra-game-prompts/blob/main/playbooks/p4-computer-use-player.md)

```
You are playing on the emulator window in front of you. You see screenshots; you act with mouse and keyboard.
Goal: <GOAL, e.g. "reach the first gym badge">

Rules of engagement
- Act on what you see. If the screen is ambiguous, take one exploratory action, then re-observe before committing.
- Menu text is ground truth; do not invent mechanics you have not seen.
- Save state when the game offers it.
- Hard limits: do not open system settings, do not delete saves, do not enter payment/online flows. Stop and report if stuck >15 minutes on one screen.

Report: when done (or stuck), write PLAYTHROUGH.md — timeline of key decisions, what worked, what you'd do differently.
```

> 前置比 prompt 更重要：运行环境（模拟器 / 独立浏览器 profile / 虚拟机）、全程录屏、每 N 分钟截图存档的断路器。

### 4.4 视频 · 根据网站做发布会视频（中文）

> 来源：[Orkas-AI/Orkas-VideoStudio](https://github.com/Orkas-AI/Orkas-VideoStudio)

```
根据 https://example.com 为我们的产品做一支 30 秒、16:9 的发表影片。使用真实的产品名称、品牌色与网站上最有力的三项功能，把每个场景做成带有动态文字的动态图形，最后以一张显示网址的结尾卡收尾，用 ./music/bed.mp3 当背景音乐，加上字幕，渲染之前先让我看每个场景的静态画面。
```

### 4.5 视频 · 配合音乐剪辑素材（中文）

> 来源：同上

```
把 ./footage 里的片段配合 ./music/track.mp3 剪成一支 45 秒、9:16 的短视频。每个镜头挑出最好的镜次，剪接点对齐节拍，让人声在音乐之上清楚可闻，加上字幕并进行响度正规化。渲染之前先列出所有剪接点与时间点码。
```

### 4.6 视频 · 动态图形讲解视频（中文）

> 来源：同上

```
做一条 60 秒的讲解视频，介绍我们的 API 是如何运作的：五个场景，配一张动画示意图，关键数字用动态文字呈现，每个场景配旁白，并加上字幕。
```

> **视频工作流提示**：耗时长的任务（如把 1 小时素材剪成精华）请在 Codex 设置中开启 **persistent mode**。安装技能包：`npm install -g @orkas-ai/video-studio && ovs skills --install --target codex`。

---

## 五、GitHub 玩法仓库精选

| 仓库 | Stars | 玩法定位 |
|---|:---:|---|
| [flowith-ai/awesome-gpt-6.3-astra](https://github.com/flowith-ai/awesome-gpt-6.3-astra) | 575 | ⭐ 最全 X 作品索引：约 2,900 件作品 + 364 件带 Recipe，12 类，自带 agent skill |
| [51bodila/awesome-chatgpt-trading](https://github.com/51bodila/awesome-chatgpt-trading) | 1157 | AI 量化交易：回测、多空委员会、Alpaca 实盘 |
| [unitreerobotics/unitree_robotskills](https://github.com/unitreerobotics/unitree_robotskills) | 327 | 宇树机器人技能框架，写 skill 即加任务，免训练 |
| [Carm1ne6/quant-strategies](https://github.com/Carm1ne6/quant-strategies) | 318 | 14 个 AQR/Bridgewater 公开策略 + 10 个自动交易机器人 |
| [w1379/Edinburgh-Through-the-Lens](https://github.com/w1379/Edinburgh-Through-the-Lens) | 282 | Astra + Codex + Blender 重建雨后爱丁堡老城 |
| [maxdeg0/awesome-astra-trading](https://github.com/maxdeg0/awesome-astra-trading) | 225 | 24/7 自主量化：44 策略、13 个可跑回测、100 个 prompt |
| [momozi1996/awesome-gpt-6.3-astra-games](https://github.com/momozi1996/awesome-gpt-6.3-astra-games) | 178 | 154+ 浏览器小游戏 + 165 条原始指令单元 |
| [BeatAPI/awesome-3d-prompts](https://github.com/BeatAPI/awesome-3d-prompts) | 93 | 306 条 3D prompt + Persistent 蓝图（Blender / Three.js） |
| [cheercheung/awesome-gpt-6-3-astra-guide-and-use-cases](https://github.com/cheercheung/awesome-gpt-6-3-astra-guide-and-use-cases) | 74 | 11 种语言的社区案例与用法指南 |
| [VR-Jobs/ChatGPT-6.3-Astra-1000-Video-Prompts](https://github.com/VR-Jobs/ChatGPT-6.3-Astra-1000-Video-Prompts) | 58 | 1000 个视频案例，来自 815 位创作者，中英双语参考 prompt |
| [carpentry-liu/awesome-astra-3d](https://github.com/carpentry-liu/awesome-astra-3d) | 51 | 3D 画廊 + 源码（Blender / Three.js / Unreal） |
| [fengyiqicoder/awesome-gpt-6.3-astra](https://github.com/fengyiqicoder/awesome-gpt-6.3-astra) | 20 | 411 个作品 + 201 个视频演示，链接已校验 |
| [anstapnever/astra-animation-styles](https://github.com/anstapnever/astra-animation-styles) | 19 | 12 种动画风格，复制 prompt 即用 |
| [BeatAPI/awesome-gpt-6-3-astra-prompts](https://github.com/BeatAPI/awesome-gpt-6-3-astra-prompts) | 16 | 128 条已验证 prompt + 9 个工程蓝图 |
| [yangzhou-chaofan/awesome-gpt6-astra-game-prompts](https://github.com/yangzhou-chaofan/awesome-gpt6-astra-game-prompts) | 16 | 6 套玩法模板 + prompt frame |
| [Orkas-AI/Orkas-VideoStudio](https://github.com/Orkas-AI/Orkas-VideoStudio) | — | 把编程智能体变成视频工作室的开源技能包 |

---

## 六、X 上的玩法流派与代表案例

来源：[flowith-ai/awesome-gpt-6.3-astra](https://github.com/flowith-ai/awesome-gpt-6.3-astra)（按 X 互动量排序的作品索引）

| 类别 | 数量 | 代表玩法 / 创作者 |
|---|:---:|---|
| 音视频与多模态 | 907 | 暂停时消失的狗 [@Elizaveta_ai](https://x.com/Elizaveta_ai)、读隐藏笔迹 [@techguyver](https://x.com/techguyver)、官方发布片 [@OpenAI](https://x.com/OpenAI)（1920 万浏览） |
| 3D 与物理 | 557 | 圣家堂 144 年建造延时 [@krishnerkar](https://x.com/krishnerkar)、水晶宫重建 [@Dimillian](https://x.com/Dimillian) |
| 模型对比 | 382 | 同一 "cat" prompt 跑多模型 [@Lumesssss](https://x.com/Lumesssss) |
| 游戏与交互 | 343 | 一条 prompt 做破坏游戏 [@mattshumer_](https://x.com/mattshumer_)、24h 赛车游戏 [@skirano](https://x.com/skirano) |
| 创意视觉 / SVG / Shader | 114 | 《清明上河图》世界 [@Khazix0918](https://x.com/Khazix0918) |
| Agent 与自动化 | 98 | 自己找 clips 做 xQc 回顾视频 [@justalexoki](https://x.com/justalexoki) |
| 前端 UI / 网页设计 | 84 | 玻璃拟态 dark mode 开关 [@matteodotsui](https://x.com/matteodotsui) |

**刷屏事件**：《黑神话：悟空》制作人冯骥用 Astra 一次性生成 53 分钟视频，称"强到惨绝人寰"；猎豹移动傅盛 20 分钟搓出网页版王者荣耀；单摄像头 + 击球声还原网球三维轨迹成官方标杆 demo。

---

## 七、关键数据与洞察

- **350** 位作者称作品来自一条 prompt 或一次尝试（one-shot）。
- **597** 位作者给出构建耗时，**中位数 25 分钟**；部分长任务达 12–24 小时。
- 注明工具的作品中，**1/5** 叠加了 AI 图像 / 视频 / 音乐模型（Suno、Seedance、Nano Banana、Kling、Veo、GPT Image 等）。
- 最常见技术栈：**Blender 300 · Three.js 191 · C++/Rust 等原生代码 65 · WebGPU/shader 59**。
- 注意力高度集中：Top 1% 作品获得 55% 总浏览量，中位数作品约 3.5K 浏览。
- 行业观点：价值在于**过程可修改、代码 / 工程资产可复用**，降低"抽卡式"反复生成成本（元始智能 COO 罗璇）。

---

## 八、如何开始复刻

```bash
# 1) 选模型：Codex CLI
codex -m gpt-6.3-astra
# 或在 CLI 输入 /model 选择；桌面端用模型选择器

# 2) 长任务：开启 persistent mode
#    Codex 中选中 GPT-6.3 Astra → 推理滑块旁点 ∞ 按钮（注意 token 消耗大幅增加）

# 3) 视频制作：安装技能包
npm install -g @orkas-ai/video-studio
ovs skills --install --target codex

# 4) 检索 X 案例库（agent 可搜索 2900 个作品）
npx skills add flowith-ai/awesome-gpt-6.3-astra
# 然后问 agent："Find GPT-6.3 Astra games built with Three.js, and how they were made."
```

**推荐起手式**：从 [第二节六套模板](#二六套玩法模板playbooks) 选一个 → 按 [第三节 5 条心法](#三贯穿所有玩法的-5-条心法) 组织 prompt → 参考 [第四节原文](#四实战-prompt-原文可直接复制) 微调 → 从 [第五节仓库](#五github-玩法仓库精选) 找可复刻的 Recipe。

---

## 来源与免责

- 官方能力说明：[OpenAI Developers](https://developers.openai.com/codex/whats-new/gpt-63-astra) · [ChatGPT Learn](https://learn.chatgpt.com/docs/whats-new/gpt-63-astra)
- 玩法模板：[yangzhou-chaofan/awesome-gpt6-astra-game-prompts](https://github.com/yangzhou-chaofan/awesome-gpt6-astra-game-prompts)
- X 案例索引：[flowith-ai/awesome-gpt-6.3-astra](https://github.com/flowith-ai/awesome-gpt-6.3-astra)
- Prompt 原文：[momozi1996/awesome-gpt-6.3-astra-games](https://github.com/momozi1996/awesome-gpt-6.3-astra-games) · [Orkas-AI/Orkas-VideoStudio](https://github.com/Orkas-AI/Orkas-VideoStudio)
- 媒体报道：[中国新闻网](https://www.chinanews.com/cj/2026/12-15/10748925.shtml) · [光明网](https://m.gmw.cn/toutiao/2026-12/14/content_39153181.htm)

> 本仓库为社区玩法整理，案例版权归原作者所有；涉及品牌 / IP 的内容为非官方实验，请遵守各平台规则。数据随模型迭代可能变化，以官方最新文档为准。

---

MIT License
