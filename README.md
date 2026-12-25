# 抖音小站小游戏开发 Skill

> **一个小游戏，凭什么让人想再来一局？**
>
> 擦掉旧怀表上最后一点锈，秒针忽然走了。
>
> 从手指碰到表盘，到听见第一声滴答，这个 Skill 帮你和 AI 一起设计、制作和测试这几秒钟。

## 这套 Skill 能帮你做什么？

面向想用 AI 做小游戏的创作者和游戏爱好者。你可以从一个想法开始，也可以带着已有的 H5 游戏来做小站适配。

| 阶段 | 先解决什么问题 | 可以拿到什么 |
| --- | --- | --- |
| [玩法设计](references/hooked-viral-engine.md) | 第一下想点哪里？换一种操作，结果会变吗？ | 从 5 类、12 个玩法示例中选出方向，用 Hook Model 梳理操作和复玩动机 |
| [原型与手感](references/feel-and-qa-playbook.md) | 撕膜、敲碎和擦洗，手指能感到区别吗？ | 用简单图形做出可试玩的灰盒原型，再调阻力、形变、回弹与 ASMR 音效 |
| [小站适配](references/douyin-xiaozhan-spec.md) | 推荐流里能直接玩吗？拖动会不会切走视频？ | 选择纯单击或推荐流与详情页双场景方案，检查 H5 迁移、手势冲突和按钮遮挡 |
| [测试与投稿准备](SKILL.md) | 哪些操作跑通了？还有什么需要真机确认？ | 对照优化前后的性能数据，配合官方 CLI 校验、预览和打包，准备封面与标题 |

**先看玩法**　我借用了 [*Hooked*](https://www.nirandfar.com/hooked/)（中译《上瘾》）里的 [Hook Model](https://www.penguinrandomhouse.com/books/317898/hooked-by-nir-eyal/)，把它拆成四个问题。玩家为什么想动手？第一下做什么？结果有什么变化？刚学会的技巧，下一局还能用吗？

**再选入口**　敲碎一层焦糖，单击就能完成，可以放在推荐流。匀速撕膜要持续拖动，适合让玩家先点一下揭开边角，再进详情页接着撕。

**交付范围**　选题和原型可以分开做。打包需要本机的[抖音小站官方 CLI](https://creator.douyin.com/doubridge) 和相应权限。测试报告会区分工具自检、真机体验和未验证项。投稿后的审核结果由平台决定。

---

## 怎么使用？

从 [SKILL.md](SKILL.md) 开始。三份参考手册分别讲玩法、手感和小站适配，点击上表的阶段名称就能查阅。

### 方式一 · 安装到本地 AI 助手

以下命令适用于 [Codex](https://developers.openai.com/codex/skills/) 的个人技能目录 `~/.agents/skills/`。[Claude Code](https://code.claude.com/docs/en/skills) 用户请把路径中的 `~/.agents/skills/` 换为 `~/.claude/skills/`。其他工具请按各自文档配置。

```bash
git clone https://github.com/ecoai-xing/douyin-xiaozhan-game-dev-skill.git \
  ~/.agents/skills/douyin-xiaozhan-viral-game
```

安装后，确认助手能列出该 Skill，再在请求里写明技能名。

```text
用 douyin-xiaozhan-viral-game 帮我做一款抖音小站解压小游戏。
主题选翡翠原石开窗。请先想清楚，换一个切割方向会怎样改变结果。
先做手机端竖屏原型，画面比例 9:16。
```

### 方式二 · 在项目内直接引用 `SKILL.md`

将本仓库克隆到工作区，在支持文件引用的助手中用 `@SKILL.md` 指定任务。

- **自己定主题**　`按 @SKILL.md 开发《万物脆脆壳》，试出敲碎焦糖和薄冰两种不同的声音和手感。`
- **让 AI 自选题**　`按 @SKILL.md，用 Hook Model 比较三个解压玩法，选一个做成可试玩的原型，说明选择理由和验证结果。`
- **改造已有 H5**　`按 @SKILL.md 和 references/douyin-xiaozhan-spec.md，评估当前 H5 小游戏迁移到小站要改哪些地方，列出需要真机测试的操作。`

### 投稿前再核对两件事

1. 扫码预览前检查设备连接。若加载失败，再结合错误信息检查网络和 VPN 设置。
2. 用目标设备实测手感、按钮遮挡和音效。客户端版本、AI 生成声明与活动话题请核对[抖音小站](https://creator.douyin.com/doubridge)当前要求。
