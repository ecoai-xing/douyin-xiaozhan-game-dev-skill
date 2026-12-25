# 抖音小站平台硬规范（Single Source of Truth）

本手册汇总《抖音小站创作手册》、官方运营会议纪要与 **DouBridge CLI v1.3.0+** 的全部工程与审核约束。**所有平台限制以本文为准，其他文档不再重复赘述。**

---

## 一、双模式架构与 `openplay.json` 规范

抖音小站作品直接嵌入抖音信息流运行，严禁与抖音原生上下滑切视频、双击点赞、侧滑返回冲突。

| 维度 | 模式 A：纯 Feed 模式（`feed_only`） | 模式 B：Feed 钩子 + 详情页双场景 |
| :--- | :--- | :--- |
| **适用玩法** | 纯独立单击类（敲木鱼、点爆浆、弹珠发射、拍打宣泄） | 一切需要滑动、拖拽、刮擦、捏揉、长按的解压玩法 |
| **目录拆分** | 单场景 Feed 实现 | **必须物理拆分** `scenes/feed.js` 与 `scenes/detail.js`，严禁单文件 `if (scene === 'feed')` |
| **`openplay.json`** | `customDetailEntryButton: true`，代码**不调用** `dy.enterDetail()` | 竖屏 Feed：`customDetailEntryButton: true` + 点击入口调用 `dy.enterDetail()`；大素材配 `detailEntry` 独立分包 |
| **允许手势** | **仅独立单击**；严禁双击、连击判定、滑动、拖拽、长按 | Feed 态**仅独立单击**（试玩一击 / 进详情）；详情页安全区内**全面放开全手势** |
| **UI 规范** | 严禁业务弹窗（Popup）、Toast、二级面板；结算/重玩全部画布内联 | Feed 态精简钩子；详情页自由交互，切页通过独立 `gameState` 同步并**清空残留触点** |
| **CLI 自检配置** | `actions.json` 顶层必须显式声明 `"feed_only": true` | 须跑通 Feed → Detail → 返回的 `round_trip` 校验 |

- **首帧信号**：Feed 首帧绘制完毕并可响应点击后，**必须立即调用 `dy.deferFeedReady()`** 通知宿主撤掉加载骨架屏。
- **横屏 Feed 特例**：若 Feed 为横屏，`customDetailEntryButton` 必须保持 `false`，严禁自绘入口按钮或调用 `dy.enterDetail()`（否则触发 `package.landscape-btn-visibility-forbidden`）。

---

## 二、抖音 9:16 安全区避让图

必须调用 `dy.watchSafeArea(cb)` 动态计算安全区边界，兜底按 `720 × 1560` 竖屏比例留边：

```text
┌────────────────────────────────────┐
│  [顶部避让区 ≥ 10%~12%]             │ ← 状态栏 / 灵动岛 / 抖音顶栏或详情关闭栏
│  (左上方可放极简 01/24 进度与静音)  │
├──────────────────────────────┬─────┤
│                              │     │
│                              │ 右  │
│      核心交互安全区           │ 侧  │ ← 头像 / 点赞 / 评论 / 收藏 / 转发列
│   • 解压主体占 50%~65% 面积   │ 避  │   (Feed 留 60~80px / 详情留 44pt)
│   • 所有可点热区 ≥ 88×88px   │ 让  │   严禁放核心按钮、进度条或滑手起点！
│   • 勿贴最左边缘(防侧滑返回)  │ 区  │
│                              │     │
├──────────────────────────────┴─────┤
│  [底部避让区 ≥ 16%~18%]             │ ← 作者昵称 / 标题 / "内容由AI生成" /
│  (高频按钮置中下部，避开最底栏)     │   抖音底部 Tab / Home Indicator
└────────────────────────────────────┘
```

---

## 三、容器阻断红线与 `check --json` 排错表

提交前必须使用最新版 `douyin-interact-bridge-cli`（安装指引：`https://creator.douyin.com/doubridge/interact_bridge_cli/install.md`）跑通校验，将以下阻断项全部清零：

| 校验规则 / 风险点 | 触发原因 | 唯一正确解法 |
| :--- | :--- | :--- |
| **`h5.dom-content`** | 使用 `div`、`button` 等 HTML DOM 渲染游戏 UI/菜单/弹窗 | 100% 视觉、文字、按钮与结算卡统一在 `<canvas>` 内绘制 |
| **`h5.canvas-context-conflict`** | Three.js / WebGL 项目又对主画布调用 `getContext('2d')` | 主画布只持有一个上下文；3D 项目的 HUD 用精灵/纹理实现 |
| **`canvas2d.unsupported-advanced-blend-mode`** | 使用 15 种禁用高级混合模式（`overlay`、`color-dodge`、`color-burn`、`hard-light`、`soft-light` 等） | 改用基础模式（`source-over`、`lighter`）或离线烘焙透明 PNG 精灵表 + `drawImage` |
| **`container.offscreen-canvas-sustained-allocation`** | 连续 30 帧每帧 `new OffscreenCanvas()` 或 `createElement('canvas')` | 离屏缓存仅在初始化建一次并复用；单边尺寸**推荐 ≤ 2048px**（硬红线 ≤ 4096px） |
| **`common.runtime-audio`** | 运行时调用 Web Audio API `OscillatorNode` 动态合成音频，或包含 `.ogg` | 构建期离线生成或剪辑为静态 **44.1kHz `.mp3`** 打包进本地；禁 `.ogg`；禁在 `canplay` 前改 `currentTime` |
| **`common.zip-size`** | 单个 ZIP 超过 50 MiB（或解压 > 256 MiB / 文件数 > 10,000 / 单脚本 > 16 MiB） | 压缩图音、代码绘制优先；目标控制在 **3–15 MB**；重素材通过 `openplay.json` 的 `detailEntry` 拆到详情分包（Feed 主包建议 < 2 MB） |
| **字体 / 引擎黑屏** | 使用 `.woff2` 字体；Three.js 调用 `compileAsync()` 或不兼容 MSAA RenderTarget；引入 `WebGPU` / `Socket` / `document.write` / 外部 CDN | 本地打包裁剪后的 **`.ttf` 子集字体**（通过 `FontFace` / `dy.loadFont()` 加载）；Three.js 改同步编译并关闭不兼容 MSAA；核心资源 100% 离线打包 |

---

## 四、多端适配与 CLI v1.3.0 发布清单

### 1. 手机端 / PC 端双端规范
- CLI v1.3.0+ 支持在门户（`https://creator.douyin.com/doubridge`）选择「仅手机端 / 仅电脑端 / 电脑端 + 手机端」并**分开上传手机端 ZIP 与 PC 端 ZIP**。
- 若启用 PC 端包：必须适配宽屏居中视口、鼠标点击/拖拽及键盘快捷键，对震动/陀螺仪等移动端专属 API 做安全降级。
- 务必先运行 `douyin-interact-bridge-cli upgrade` 升级至最新版（已修复旧版画面偏左、本地音频误判与 Android 字号异常等 Bug）。

### 2. 内容安全与审核红线
- **受众画像校准**：抖音小站与短视频共池且享有独立 Boost 队列，**真实受众偏泛化、偏低龄（大量儿童使用家长设备）**。拔毛/修马蹄/刮鱼鳞/切肥皂等题材务必做**干净、Q 弹、明快治愈的风格化处理**，严禁血腥、恶心、密恐不适、恐怖惊悚、低俗擦边与高频强频闪。
- **反诱导红线**：**严禁任何粗暴诱导点赞、关注、转发的设计**（如“点赞解锁下一关”会直接触发平台治理）；严禁站外导流、微信号、外链、虚假现金符号、违规广告与无授权 IP/明星素材（参加官方 IP 活动素材需做合规二创包边）。
- **交互完整性**：所有可见按钮 100% 真实有效，严禁死按钮与按钮层叠误触。

### 3. 上线交付物料与真机实测注意事项
- **发布必填物料**：
  1. **9:16 高转化封面图**（直接取游戏最治愈/最具视觉冲击的高潮帧）；
  2. **作品标题**：清晰直白，严格 **≤ 30 字**（准备 3 组候选）；
  3. **话题标签**：必带 `#抖音小站`，总数 **≤ 5 个**；
  4. **自主声明**：务必勾选 **「内容由 AI 生成」**。
- **真机预览与审核提醒**：
  - 本地扫码预览前**必须关闭 VPN**（VPN 会导致预览白屏或加载失败）；
  - 手机端需 **抖音 App 41.6.0 及以上版本** 才能正常体验完整互动内容；
  - 提交后审核时长通常为 **10 分钟 ~ 3 小时**（高峰期可能排队），可在抖音创作者中心「内容管理」查看进度，切忌焦虑重复提交。
