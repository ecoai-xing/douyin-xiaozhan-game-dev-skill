# 抖音小站 · 爆款解压小游戏开发 Skill

面向 **抖音小站（DouBridge / OpenPlay）** 的爆款解压小游戏全流程 AI 开发 Skill（`v2.0 创作手册适配版`）。

融合爆款解压游戏玩法心理学、ASMR 视听触手感打磨与《抖音小站创作手册》/ CLI v1.3.0 官方技术及审核规范，适用于 **Codex、Claude Code、Antigravity、TRAE、豆包工作** 等 AI 编程 Agent，端到端产出可直接通过小站校验、打包上线的高传播竖屏（及可选 PC 端）互动小游戏。

## 仓库结构

- [`SKILL.md`](./SKILL.md)：完整的 `00 → 12` 阶段可执行 Skill 规范（含 YAML Frontmatter，可直接作为 Agent Skill 加载或提示词使用）

## 核心亮点

1. **前置平台铁律（Step 00）**：
   - 自动判定「纯 Feed 模式（`feed_only: true`，仅独立单击）」与「Feed 钩子页 + 详情页物理拆包（`dy.enterDetail()` + 详情页放开全手势）」，彻底规避与抖音上下滑切视频、双击点赞的手势冲突。
   - 内置 `dy.deferFeedReady()`、`dy.watchSafeArea()` 四边原生控件避让、全 Canvas 渲染（`h5.dom-content`）、禁用 15 种高级混合模式、禁每帧新建离屏 Canvas、本地 `.ttf` 子集字体、单包 `< 50MB` 与 `detailEntry` 分包规范。
2. **爆款解压玩法与手感打磨（Step 01–09）**：
   - 五大爆款解压母题矩阵（秩序重建 / 物理剥离 / 软体脆皮破坏 / 情绪宣泄 / 盲盒揭晓）。
   - 解压专属灰盒防劝退规则（满 95% 残余自动吸附清屏）、`01/24` 图鉴与工具养成留存钩子、L1–L7 七级 ASMR 视听触反馈矩阵、局末画布内联战绩卡。
   - **合规 ASMR 音频方案**：规避 `common.runtime-audio` 阻断与 `.ogg` 兼容问题，改为构建期离线生成/制作静态 44.1kHz `.mp3` 多变体音效池 + 节流短震动。
3. **工业化质检与 CLI 发布闭环（Step 10–12）**：
   - 保留 10 倍性能排查（4 倍 CPU 降速量化实测）与无上下文子代理挑剔评审 + 四问法则。
   - 接入 `douyin-interact-bridge-cli`（v1.3.0+）`check --json` 清零阻断项、手机端/PC 端分开打 ZIP、关闭 VPN 真机扫码预览（抖音 ≥ 41.6.0）以及 9:16 封面/标题/话题/AI 声明交付清单。

## 使用方式

### 方式一：在 AI 编程 Agent 中直接引用

在 **Antigravity / Claude Code / Codex / TRAE / 豆包工作** 中安装或直接引用本仓库的 [`SKILL.md`](./SKILL.md)，并指定主题，例如：

```text
请严格按照 SKILL.md 开发一款抖音小站爆款解压小游戏：
- 游戏主题：流心咸鸭蛋挤蛋黄（或留空让 AI 自选）
- 发布形态：手机端竖屏 9:16
- 运行模式：自动判定
```

### 方式二：安装到本地 Skills 目录

```bash
# 私有仓库需先配置好 GitHub SSH 或 gh 认证
git clone https://github.com/ecoai-xing/douyin-xiaozhan-game-dev-skill.git ~/.agents/skills/douyin-xiaozhan-stress-relief-game-dev
```
