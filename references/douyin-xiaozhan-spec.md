# 抖音小站开发与投稿检查清单

本清单整理创作手册和运营答疑。技术细节对照了[抖音小站官方开发包 1.3.1](https://lf-douyin-game-fe.douyinstatic.com/obj/venus/douyin_interact_bridge_cli/release/skill/releases/1.3.1/douyin-interact-bridge-skill.tar.gz) 中的容器、校验、预览与 PC 文档。使用其他版本时核对随包手册和 CLI 输出。活动要求以当期说明为准。

---

## 一、双模式架构与 `openplay.json` 规范

抖音小站作品直接嵌入抖音信息流运行，严禁与抖音原生上下滑切视频、双击点赞、侧滑返回冲突。

| 维度 | 模式 A：纯 Feed 模式（`feed_only`） | 模式 B：Feed 钩子 + 详情页双场景 |
| :--- | :--- | :--- |
| **适用玩法** | 纯独立单击类（敲木鱼、点爆浆、弹珠发射、拍打宣泄） | 一切需要滑动、拖拽、刮擦、捏揉、长按的解压玩法 |
| **目录拆分** | 单场景 Feed 实现 | **必须物理拆分** `scenes/feed.js` 与 `scenes/detail.js`，严禁单文件 `if (scene === 'feed')` |
| **`openplay.json`** | `customDetailEntryButton: true`，代码**不调用** `dy.enterDetail()` | 竖屏 Feed：`customDetailEntryButton: true` + 点击入口调用 `dy.enterDetail()`；大素材配 `detailEntry` 独立分包 |
| **允许手势** | 仅独立单击，不识别双击、快速连击、滑动、拖拽或长按 | Feed 仅响应独立单击，详情页按需支持拖拽、滑动和长按，避开宿主手势区 |
| **UI 规范** | 严禁业务弹窗（Popup）、Toast、二级面板；结算/重玩全部画布内联 | Feed 态精简钩子；详情页自由交互，切页通过独立 `gameState` 同步并**清空残留触点** |
| **CLI 自检配置** | `actions.json` 顶层必须显式声明 `"feed_only": true` | 须跑通 Feed → Detail → 返回的 `round_trip` 校验 |

- **首屏就绪**　同步初始化时获取 `const ready = dy.deferFeedReady()`。绑定输入、画好可玩首帧后调用一次 `ready()`。核对模拟器报告中每次启动的 `scene_7001_count` 是否为 1。
- **横屏 Feed 特例**：若 Feed 为横屏，`customDetailEntryButton` 必须保持 `false`，严禁自绘入口按钮或调用 `dy.enterDetail()`（否则触发 `package.landscape-btn-visibility-forbidden`）。

---

## 二、手机端安全区与触摸位置

先用 `dy.watchSafeArea(cb)` 获取当前场景的布局范围 `safeArea` 和需要额外避开的矩形 `avoidAreas`。切页或窗口尺寸变化时刷新快照，同时更新绘制位置和触摸命中区。检查顶栏、右侧互动按钮、底部文案与返回手势区。

只有在竖屏预览或旧宿主缺少快照时，才参考下表给居中布局留边。横向按屏宽、纵向按屏高计算。这些值仅供兜底，使用时标记为待真机确认。

| 场景 | 顶部 | 左右各 | 底部 |
| --- | --- | --- | --- |
| 推荐流 | 15% | 20% | 25% |
| 详情页 | 15% | 12% | 10% |

以 720 宽设计稿为例，点击热区至少 88×88。横屏按实际视口重新排布。

---

## 三、容器兼容性与 CLI 排查

提交前参考[官方安装指南](https://creator.douyin.com/doubridge/interact_bridge_cli/install.md)，运行相应校验。按实测报告区分阻断项、提醒和需要人工检查的体验问题。

| 校验规则或风险点 | 触发情况 | 建议处理方式 |
| :--- | :--- | :--- |
| `h5.dom-content` | CLI 提醒，画布外的业务元素可能无法显示或点击 | 把按钮、文字和结算界面移到 Canvas，逐个测试触摸响应 |
| **`h5.canvas-context-conflict`** | Three.js / WebGL 项目又对主画布调用 `getContext('2d')` | 主画布只持有一个上下文；3D 项目的 HUD 用精灵/纹理实现 |
| **`canvas2d.unsupported-advanced-blend-mode`** | 使用 15 种禁用高级混合模式（`overlay`、`color-dodge`、`color-burn`、`hard-light`、`soft-light` 等） | 改用基础模式（`source-over`、`lighter`）或离线烘焙透明 PNG 精灵表 + `drawImage` |
| **`container.offscreen-canvas-sustained-allocation`** | 连续 30 帧每帧 `new OffscreenCanvas()` 或 `createElement('canvas')` | 离屏缓存仅在初始化建一次并复用；单边尺寸**推荐 ≤ 2048px**（硬红线 ≤ 4096px） |
| `common.runtime-audio` | 源码阶段提醒，产物中仍有运行时合成等调用时阻断 | 在构建期生成音效，替换并复查实际产物 |
| `common.ogg-audio` | 包含 OGG 文件时有兼容性提醒 | 转为本地 44.1 kHz MP3，更新引用 |
| `common.zip-size` | 手机端最终 ZIP 须小于 50 MiB | 按包体占用压缩素材，重资源按官方分包规则处理 |
| **字体 / 引擎黑屏** | 使用 `.woff2` 字体；Three.js 调用 `compileAsync()` 或不兼容 MSAA RenderTarget；引入 `WebGPU` / `Socket` / `document.write` / 外部 CDN | 本地打包裁剪后的 **`.ttf` 子集字体**（通过 `FontFace` / `dy.loadFont()` 加载）；Three.js 改同步编译并关闭不兼容 MSAA；核心资源 100% 离线打包 |

---

## 四、校验与投稿准备

需要本地 CLI 时，先运行 `douyin-interact-bridge-cli auth status --require-access --json`。记录工具版本与资格结果。若未授权或不具备资格，说明受影响的步骤。仅讨论选题时无需登录。

### 1. 按端分别验收

- **手机 H5**　依次使用 `check --json` 和 `pack --json`。按实际交互编写 `actions.json`，对最终 ZIP 执行以下命令。把示例文件名换成自己的产物和用例路径。

```bash
douyin-interact-bridge-cli preview candidate.zip --json --no-open --port 0 \
  --selftest-browser auto --scene feed --actions actions.json \
  --dpr both --evidence evidence/feed
```

纯 Feed 的用例顶层写 `"feed_only": true`，只放 Feed 操作。确认真实触摸和操作通过，往返项显示 `not_covered` 属正常情况。双场景用例应点击实际入口、操作并返回，再单独检查详情冷启动。

```bash
douyin-interact-bridge-cli preview candidate.zip --json --no-open --port 0 \
  --selftest-browser auto --scene detail --evidence evidence/detail
```

- **电脑端**　使用 `pack-pc` 校验打包，用 `preview-pc` 预览，检查宽屏布局和鼠标操作。按 1.3.1 手册，PC 最终 ZIP 上限为 200 MiB，超过 4 MiB 时须在根 `game.json` 声明平台分包。
- **双端**　分别保留手机和电脑 ZIP、对应封面和测试结果。报告区分通过、失败与未覆盖。

### 2. 内容安全与审核红线
- **内容风格**　面向广泛年龄段的玩家，清洁、切割等题材可用明快的风格化画面。避开血腥、惊悚、低俗和高频闪烁等不适内容。
- **反诱导红线**：**严禁任何粗暴诱导点赞、关注、转发的设计**（如“点赞解锁下一关”会直接触发平台治理）；严禁站外导流、微信号、外链、虚假现金符号、违规广告与无授权 IP/明星素材（参加官方 IP 活动素材需做合规二创包边）。
- **交互完整性**：所有可见按钮 100% 真实有效，严禁死按钮与按钮层叠误触。

### 3. 上线交付物料与真机实测注意事项
- **投稿前核对**
  1. **封面**　手机端准备 9:16 竖图，PC 端准备横图，选能看清玩法的一帧。
  2. **作品标题**：清晰直白，严格 **≤ 30 字**（准备 3 组候选）；
  3. **话题标签**按当期活动说明和投稿页面填写。
  4. **内容声明**按实际创作方式和平台要求填写。
- **真机预览与审核提醒**：
  - 预览异常时检查网络、宿主环境和错误提示，按实际原因排查。
  - 客户端最低版本请查看当期官方说明，并记录实际测试的版本。
  - 审核进度以投稿后台显示为准，CLI 校验通过和平台审核通过分别记录。
