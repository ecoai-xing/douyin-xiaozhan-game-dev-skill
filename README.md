# Douyin Xiaozhan Viral Game Skill

> **把 AI 从“能写个网页玩具的码农”，变成“懂《上瘾》机制、通平台红线、能直出商业级成品的抖音小站爆款制作人”。**

[![Platform](https://img.shields.io/badge/Platform-抖音小站_DouBridge-111111?style=flat-square)](#)
[![CLI](https://img.shields.io/badge/CLI-v1.3.0+-FE2C55?style=flat-square)](#)
[![Framework](https://img.shields.io/badge/Design-Hooked_上瘾模型-25F4EE?style=flat-square)](#)
[![Architecture](https://img.shields.io/badge/Spec-Progressive_Disclosure-6366F1?style=flat-square)](#)

---

## 1. 这个 Skill 的作用是什么？

在抖音小站里，普通 AI 写出的 H5 小游戏通常死于两道关：

1. **留不住人**：缺乏行为钩子与物理手感，玩家刷到 3 秒直接划走，玩完 10 秒就腻。
2. **过不了审 / 真机黑屏**：用 HTML DOM 拼界面、用 Web Audio API 实时发声、在 Feed 态强行做拖拽和切视频打架、把核心按钮藏在抖音右侧点赞栏下面——直接被小站 CLI `check` 拦死。

**本 Skill 是一套面向 AI 编程 Agent 的工程化游戏制作协议。** 它把**爆款解压/魔性玩法设计**、尼尔·埃亚尔**《上瘾》（Hooked）行为闭环**与**《抖音小站创作手册》/ CLI v1.3.0 平台规范**整合为一条零冗余、可自动验收的 6 阶段流水线，让 AI 从创意发散到打包过审一次性交付完整成品。

---

## 2. 它能帮助你什么？

| 维度 | 你过去遇到的痛点 | 这个 Skill 如何解决 |
| :--- | :--- | :--- |
| **爆款创意** | 只会翻拍洗地毯、刮鱼鳞，同质化严重 | 内置 **12 个高传播原创/进化型创意蓝图**（如翡翠开窗博弈、流心盲盒、万物脆脆壳、职场 30 秒掀桌），并支持按《上瘾》模型自动发散新玩法 |
| **上瘾留存** | 玩一局就走，没有复玩与分享欲 | 把 **触发 → 行动 → 多变酬赏（猎物/自我/社交）→ 投入** 直接写进游戏循环：3 秒视觉痒点、95% 残余自洁防劝退、随机稀有反转、`01/24` 图鉴进度与原生评论区晒图卡 |
| **商业级手感** | 动画像 PPT、音效刺耳像蜂鸣器 | 规定灰盒先行、迪士尼十二原则弹性物理、七级 ASMR 视听触反馈，并用**构建期离线合成 44.1kHz MP3 音效池**替代违规的运行时振荡器 |
| **平台零踩坑** | 反复被小站 CLI 报错、真机黑屏或误触划走 | 自动路由「纯 Feed 单击模式」与「Feed 钩子 + 详情页双场景」，内建 `dy.watchSafeArea()` 避让图、全 Canvas 渲染与 7 项阻断规则清零清单 |
| **自检与提速** | AI 交初稿就停，低端机卡成幻灯片 | 强制执行 **4 倍 CPU 降速实测优化**（必须出前后数据），并触发**无上下文子代理独立挑刺**与专家四问再迭代一轮，最后附带封面/标题/话题物料交付 |

---

## 3. 怎么使用？

### 仓库结构（渐进式上下文架构）

本仓库采用顶级 GitHub Agent Skill 通用的**单一事实源（Single Source of Truth）+ 按需加载**结构，避免大段重复提示词消耗上下文：

```text
douyin-xiaozhan-game-dev-skill/
├── README.md                              # 本说明文档（作用 / 价值 / 使用方式）
├── SKILL.md                               # 核心执行中枢（路由决策 + 6 阶段流水线 + 验收门禁）
└── references/                            # 按阶段按需加载的专题手册（零重复）
    ├── hooked-viral-engine.md             # 《上瘾》Hook 模型工程化 + 12 个爆款创意蓝图库
    ├── douyin-xiaozhan-spec.md            # 抖音小站硬规范（双模式、安全区图、CLI 阻断表、发布清单）
    └── feel-and-qa-playbook.md            # ASMR 物理手感、离线音效配方、10x 压测与独立评审协议
```

### 快速上手（任选其一）

#### 方式一：安装到本地 Agent Skills 目录（推荐）

适用于 **Claude Code、Codex、Antigravity、TRAE、豆包工作** 等支持 Agent Skills 的工具：

```bash
git clone https://github.com/ecoai-xing/douyin-xiaozhan-game-dev-skill.git \
  ~/.agents/skills/douyin-xiaozhan-viral-game
```

安装完成后，直接向你的 AI 助手发指令即可自动激活：

```text
用 douyin-xiaozhan-viral-game 这个 skill 帮我做一款抖音小站爆款小游戏。
主题：翡翠原石开窗（或留空，让你从爆款库里自选一个最有潜力的）
投放端：手机端竖屏 9:16
```

#### 方式二：项目内直接引用 `SKILL.md`

将本仓库克隆到工作区，直接 `@SKILL.md` 并给出你的指令：

- **自己定主题**：`按 @SKILL.md 开发《万物脆脆壳》，主打敲碎焦糖布丁与薄冰的 ASMR 爽感，直接做到可打包状态。`
- **让 AI 自选题**：`按 @SKILL.md，结合《上瘾》模型帮我构思并选出 1 个最适合抖音小站传播的原创解压小游戏，直接开发完并自检。`
- **改造已有 H5**：`按 @SKILL.md 和 references/douyin-xiaozhan-spec.md，把当前目录的网页小游戏改造成符合抖音小站 CLI 校验规范的双场景竖屏版本。`

### 交付前记得做两件小事

1. 本地扫码真机预览前**先关闭 VPN**（VPN 会导致小站预览加载异常）。
2. 使用 **抖音 App 41.6.0 及以上版本** 实测单手手感、右侧点赞列避让与音效表现，投稿时勾选「内容由 AI 生成」并带上 `#抖音小站`。
