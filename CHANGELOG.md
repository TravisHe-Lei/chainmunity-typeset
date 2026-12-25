# 更新日志 · CHANGELOG

本文件记录**纸本版排版工具**（`chainmunity-typeset`）的对外变更，并在文末提供 **Agent 接手须知**，方便后续维护者快速定位代码、重建产物并安全更新。

- 工具版本：`1.7.0-paper`（工程 JSON 的 `appVersion`；`schemaVersion: 12`，`template: "chainmunity-paper-v1"`）
- 上传脚本版本：`2.0.0`（Tampermonkey 脚本独立版本号 `@version`）
- 变更格式参考 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/)；版本号沿用工具自身编号，不强制 SemVer。

## [未发布]

- 暂无。

## [1.7.0-paper] - 2026-12-26

首个纸本版整合发布：在原始 V1.7 编辑器上叠加纸本主题运行时、六套配色、正文页边距、可滚动参考文献、图版框与 Tampermonkey 图床上传组件，并完成文档与仓库整理。

### 新增

- **纸本版单文件工具** `index-chain.html`（约 9.4 MB，离线可用）：由 `work/build_tool.py` 将主题 CSS/JS、全部素材与样文状态注入 `index.html` 生成。
- **主题运行时** `work/theme/theme.js`（约 2,130 行）与 `work/theme/theme.css`：
  - 前言框 `prefaceD2`：封面 `d2_top.jpg` + 纵铺纸纹 `d2_tile.jpg` + 底带 `d2_band.jpg`，纸框随前言长度自适应，接缝按原封面像素对齐。
  - 小标题 `headingHtml`：雕塑 `qishou.png` + 标题两列 `inline-block` 底部对齐 + 独立红线块；h2 / h3 两种尺寸；纯文字「注释 / 参考文献 / 注释与参考文献」走居中纯标题。
  - 信息卡 `creditsBox`、关注票券 `followF1`、题字与花饰、引文 `quoteHtml`、设问 `questionHtml`、插图 / 图注 / 列表、落款 `closingBlock`。
  - **六套配色**（`work/palettes.py`）：`paper` 朱红·墨绿、`teal` 铜绿·墨（唯一带点阵 `dots`）、`noir` 墨黑·朱、`indigo` 靛紫·松石（深色 `dark`）、`mono` 黑白·灰、`cream` 奶黄·浅粉。
  - **正文页边距** `bodyMargin`：默认 **20px（收拢）**，范围 8–40px；左栏滑块 + 预设（8 舒展 / 14 适中 / 20 收拢（默认）/ 26 窄栏）+ 恢复默认 + 实时宽度说明；导入 docx/md 自动重置为 20px；工程 JSON 保存自定义值。
  - **注释与参考文献滚动阅览区** `referencesHtml`：`height:240px; overflow-y:auto`，顶部 ⌃⌃ +「向上滑动阅览」提示行、底部细分隔线、自动编号条目；纸色盒 + accent 细框。
  - **图版框（图片组件框）**：选中正文插图 → 工具栏「▣ 图版框」切换；编辑器以 `data-cm-frame="plate"` / `data-cm-frame-cap` 标记，主题 CSS 变量 `--cm-fr-*` 实时换色；导出走 `plateFrameHtml`，自动识别紧随的图注 / 来源并并入框内，无图注时留纸垫。
  - **编辑器增强**：撤销 / 重做（120 步）、拖拽导入、批量「首行缩进两格」「括号小字变灰」、导入后自动整理题头与去重复段落。
  - **图床链接面板**：右侧「图床链接（可选 · 纹理用）」；`work/hosted.json` 构建时写入 `window.__CM_HOSTED__`，浏览器运行时以 `localStorage` 键 `cm_hosted_v1` 覆盖；「应用链接」后逐张加载校验当前配色的链接并点名打不开的图；状态行显示当前配色缺失项；复制 / 下载时扫描未托管装饰图并红色提醒（`unhostedPics` / `warnUnhosted`）。
  - **工程 JSON**：导出 / 导入保留正文与主题字段 `theme.{tag, chapterTitle, bookLine, sectionLabel, palette, credits, bodyMargin}`。
- **Tampermonkey 上传脚本** `work/cm-texture-uploader.user.js` v2.0.0（由 `work/make_uploader.py` 生成，约 8.8 MB，独立内嵌素材）：
  - `@match https://mp.weixin.qq.com/*`、`@grant none`、`@run-at document-idle`；右下角红色浮动按钮 + 控制面板。
  - 读取当前已登录公众号的会话凭据，调用素材上传接口 `cgi-bin/filetransfer?action=upload_material`；只新增素材，不修改 / 不删除现有素材，无需 AppID / Secret。
  - 覆盖 6 套配色 × 9 类装饰图：`top`、`band`、`tile`、`cardPaper`、`qishou`、`wordmark`、`dots`、`cardStrip`、`flower`；同内容文件在一次运行内复用链接；间隔约 800ms；输出 `{"map": {配色: {键: cdn_url}}}` 并缓存至 `localStorage`（键 `cm_texture_upload_result_v1`）；素材名 `cm_<配色>_<类别>_<时间戳>.<ext>`。
- **导出校验页** `work/export-check.html`（约 1.5 MB），由 `work/make_export_check.py` 用无头 Chrome 重建，未配图床时用于核对粘贴效果。
- **素材管线**：`work/make_preface_assets.py`（从 `design/snippets/D2_木刻扉页.html` 裁出封面 / 纸纹 / 底带，2x + UnsharpMask）、`work/make_qishou.py`（`assets/qishou_figure.png` → 130×256 `assets/tool/qishou.png`）、`work/recolor_assets.py`（其余配色素材重上色）、`work/make_dots.py`（teal 点阵）、`work/palettes.py`（配色唯一来源）。
- **文档**：`README.md`（项目说明、重新构建、图床脚本）、`操作流程.md`（含 Tampermonkey 组件安装 / 上传 / 应用 / 排错）、`CHANGELOG.md`（本文件）。

### 变更

- **正文留白**：默认 8px → 14px → **20px**。375px 视口下正文宽 335px，小标题横线区域宽 351px（内容区 12..363），正文左右各比其内缩 8px；段落、引文、列表、图注、图表、图版框、注释区统一读取 `bodyMargin()`；前言、章标题、信息卡、落款仍用 8px 边距。
- **前言框**：tile 从原封面裁出（675px 宽、纯净无红带），外层左右百分比 2.1368% / 4.1311%，纸面 padding `14px 15px 12px`；底带作为普通 `<img>` 紧贴纸面底，长前言不脱节。
- **小标题**：放弃被微信清洗的 float 方案，改 `inline-block` 两列底部对齐 + 独立红线块；雕塑列宽 h2 32.5px / h3 28.4px，文字列自 42.5px / 38.4px 起。
- **清晰度**：雕塑 65×128 → 130×256（显示尺寸 32.5×64，4x 像素密度）；封面 2x 锐化（radius 1.6 / 80%）q88；底带 2x 锐化 q88；纸纹 tile q86。
- **上传脚本**：v1（仅 tile / cardPaper / dots）升级 v2（全部 9 类图、6 套配色）；`work/make_uploader.py` 素材来源同步为 `assets/tool/`。
- **仓库**：补 `.gitignore`（排除 `.workbuddy/`、`work/_*`、`work/shots/`、`work/cut/`、`work/*.png`、`work/assets_1x/`、`work/fonts/`、`*.miora`）；`assets/`、`design/`、`refs/`、`work/` 源码与产物入库；补 README、操作流程、本日志。

### 修复

- **公众号保存草稿 / 预览后小标题雕塑消失**：根因是导出正文中的 `data:` base64 图片被公众号服务端清除，且旧上传脚本没有 `qishou` 等键。处理：上传脚本补全全部装饰图；导出优先用图床链接；复制 / 下载时扫描并红色点名剩余内嵌图；应用链接后逐张校验可访问性。
- **底带 `band` 导出仍内嵌 base64**：`prefaceD2` 中 `picSrc("band", false)` 改为 `picSrc("band", exported)`，配置图床后底带同样走 hosted 链接（与封面、雕塑一致）。
- 纸纹 tile 每行重复出现红色横带：重裁干净 tile，`build_tool.py` 的 `assert_tile_clean()` 在构建时拦截带 accent 横带的 tile。
- 前言框 / 底带 / 侧条接缝错位：按原封面实测坐标重设 tile 与百分比边距，新增 `d2_band.jpg`。
- 小标题雕塑与红线底线错位：改用 `inline-block` 底部对齐 + 独立红线块，几何实测在 375 / 580 宽下对齐。
- 图版框按钮触发编辑器重绘导致状态丢失：按钮点击加 `stopPropagation()`，图版框使用 `data-cm-frame` 标记而非外部状态。
- 未配置图床时复制仍提示成功：改为红色警告并列出具体图名（10 秒）。

### 已知限制

- 封面底图原始宽度 702px，清晰度上限受原稿限制（已做 2x 锐化）。
- 公众号编辑器会清洗 `table`、`flex`、`position:absolute`、`transform`、负 `margin`，`float` 也不可靠；导出代码必须避开这些写法。
- `teal` 是唯一带 `dots` 的配色；`indigo` 为深色方案（纸底 `#11111B`）。新增配色需同步素材、构建与上传脚本。
- 图床链接绑定账号素材库，不能跨账号共享；他人导入工程 JSON 后需在自己公众号重新上传并应用自己的 JSON。
- 未配图床时，预览仍用内嵌图（离线可用），但公众号存草稿时内嵌图会被清或纹理退纯色。

### 之前的版本

- `index.html`：原始 V1.7 工具（上游提交 `5f2f13b`，2026-11-22，`Restore default editor note in V1.7`）。作为构建底板保留，本项目不直接修改它。

---

# Agent 接手须知

> 目标：读完本节即可定位入口、修改、重建并验证，不破坏公众号兼容性约束。

## 0. 一分钟速览

- **技术栈**：Python 3 构建 / 素材脚本（Pillow、numpy、Chrome headless 用于校验）；运行时为纯原生 JS（ES5 风格）+ 内联 CSS，**没有 npm / 打包步骤**。
- **主产物**：`index-chain.html`（由 `work/build_tool.py` 生成，含全部内嵌素材）。
- **主代码**：`work/theme/theme.js`（渲染 / 导出 / 编辑器交互 / 面板 / 图床）、`work/theme/theme.css`、`work/palettes.py`、`work/make_uploader.py`。
- **当前默认值**：`DEF_MARGIN = 20`（min 8 / max 40）；上传脚本 v2.0.0；工程 `schemaVersion: 12`、`appVersion: "1.7.0-paper"`；分支 `main`，远程 `origin` = `TravisHe-Lei/chainmunity-typeset`。
- **只读约束**：`design/` 是设计参考不得改动；`index.html` 是上游底板不得改写（要改主题请改 `work/theme/`）。`design/sample/`、`design/preview.html` 由 `work/build.py` / `work/build_sample.py` 生成，非必要不动。
- **`.workbuddy/memory/`** 是本地开发笔记（已被 `.gitignore` 忽略），不入库。

## 1. 目录与职责

| 路径 | 职责 | 是否入库 |
| --- | --- | --- |
| `index.html` | 原始 V1.7 工具（编辑器 / 导入 / QA，全局 `ChainmunityApp`）；构建底板 | 是（只读） |
| `index-chain.html` | 构建产物：纸本版单文件工具 | 是 |
| `work/theme/theme.js` | 纸本主题全部运行时逻辑 | 是（源码） |
| `work/theme/theme.css` | 编辑器 / 面板补充样式 | 是（源码） |
| `work/build_tool.py` | 生成 `index-chain.html`：替换示例状态、注入 CSS / JS / 素材 / `hosted.json`、校验 tile | 是 |
| `work/build.py`、`work/build_sample.py` | 设计稿 HTML 与样文生成（`build_tool` 从中取样文语义与默认字段） | 是 |
| `work/palettes.py` | 六套配色定义（色值唯一来源） | 是 |
| `work/make_preface_assets.py` | 生成 `d2_top.jpg` / `d2_tile.jpg` / `d2_band.jpg` | 是 |
| `work/make_qishou.py` | 生成 `assets/tool/qishou.png`（130×256） | 是 |
| `work/recolor_assets.py` | 生成 `assets/tool/pal/*` 各配色素材 | 是 |
| `work/make_dots.py` | 生成 `assets/tool/pal/teal_dots.png` | 是 |
| `work/make_uploader.py` | 生成 `work/cm-texture-uploader.user.js`（素材变化后必须重跑） | 是 |
| `work/make_export_check.py` | 生成 `work/export-check.html`（需本机 Chrome，路径见脚本顶部 `CHROME`） | 是 |
| `work/cm-texture-uploader.user.js` | Tampermonkey 上传脚本（构建产物） | 是 |
| `work/export-check.html` | 未配图床的导出校验页（构建产物） | 是 |
| `assets/tool/` | 构建输入素材（`pal/` 为各配色重上色版本） | 是 |
| `assets/`、`design/`、`refs/` | 原始素材、设计稿、参考图 | 是 |
| `assets/tool/pal/` 等 | 素材生成结果 | 是 |
| `work/shots/`、`work/cut/`、`work/assets_1x/`、`work/fonts/`、`work/*.png`、`work/_*` | 过程截图 / 中间裁切 / 旧备份 / 本机字体 / 临时文件 | 否（`.gitignore`） |

## 2. 架构与数据流

- **注入方式**：`build_tool.py` 在 `index.html` 的 `</body>` 前插入 `window.__CM_HOSTED__`、`__CM_ASSETS__`、`__CM_PALETTES__`、`__CM_PAL_ASSETS__`、`__CM_PREFACE_FIXED__`、`__CM_THEME_SAMPLE__`，随后注入 `theme.js`；`</head>` 前注入 `theme.css`。
- **职责划分**：`ChainmunityApp` 继续负责导入、编辑、QA；`theme.js` 接管 `#preview` 渲染与全部导出路径。`renderPreview()` 监听 `#preview` 变化并重绘；`app.getRichHtml` 被替换为 `buildArticle(freshState(), {export:true})`。
- **主题状态 `TS`**：独立于 app state，字段 `chapterTitle / bookLine / sectionLabel / credits / palette / bodyMargin`；经 `syncInputs()` 同步面板；随工程 JSON 的 `theme` 字段导出 / 恢复；`applyProject()` 负责导入。
- **构建导出**：`buildArticle(state, {export:true})` → `prefaceD2`、`titleBlock`、`creditsBox`、`bodyHtml`（`walk` 遍历段落：h2/h3 → `headingHtml`，`blockquote` → `quoteHtml`，设问 → `questionHtml`，图片 → `figureHtml` / `plateFrameHtml`，列表 / 图注 / 引文等）、`referencesHtml`、`closingBlock`。
- **图片解析**：`assets()` 合并默认素材与当前配色素材；`picSrc(key, exported)` / `bgUrl(key, exported)` / `dotsCss(exported)`。预览始终读内嵌 base64；导出时 `exported=true` 优先 `hostedUrl(pal, key)`，否则退回内嵌（纹理变纯色或图被清）。
- **图床配置**：`work/hosted.json` → `__CM_HOSTED__`（构建默认）；浏览器 `localStorage["cm_hosted_v1"]` 覆盖；格式 `{base, map: {paletteId: {key: url}}}`。`HOSTED` 在初始化时加载，`setHosted()` 写入本地存储。
- **图版框标记**：编辑器段落属性 `data-cm-frame="plate"`、图注 / 来源段 `data-cm-frame-cap="1"` 随正文 HTML 保存；`toggleImageFrame()` 切换；`buildArticle` 的图片分支调用 `plateFrameHtml()` 合并紧随的 caption / source 段。编辑器实时换色靠 `applyEditorPalette()` 写 CSS 变量 `--cm-fr-*`（样式在 `theme.css` 末尾）。
- **微信公众号兼容约束（硬性）**：
  - 导出不得出现 `table`、`display:flex`、`position:absolute`、`transform`、负 `margin`、`float` 依赖；多列只用 `inline-block` / `vertical-align`。
  - 微信强制 `img{height:auto!important}`：图片按 `width` 定尺寸；裸块级图会被加 1em 段底距，须用 `font-size:0;line-height:0;overflow:hidden` 包裹。
  - 空的装饰元素会被清洗：使用 `nbspBox()` 塞 `&nbsp;`；百分比 padding 按父宽计算且仅横向可靠，纵向用 px。
  - 保存草稿 / 预览会清 `data:` 图片：所有会被公众号保存的装饰图必须走图床；复制时的 `warnUnhosted()` 会兜底提示。
- **上传脚本**：`work/make_uploader.py` 的 `textures()` 按配色收集 9 类素材 dataURL，替换 `TEMPLATE` 中的 `__TEXTURES__` 输出 `work/cm-texture-uploader.user.js`；运行时从 `mp.weixin.qq.com` 页面提取 `token / ticket / user_name` 等，POST 到 `cgi-bin/filetransfer?action=upload_material`。

## 3. 常见修改入口

| 要改什么 | 主要位置 | 之后要做 |
| --- | --- | --- |
| 默认正文页边距 / 预设 | `theme.js`：`DEF_MARGIN`、`#cmMarginRange` 预设按钮文案、面板说明 | `build_tool.py` → `make_export_check.py` |
| 配色 / 色值 | `work/palettes.py`；新增配色需跑重上色生成素材 | `recolor_assets.py`（及 `make_dots.py`）→ `build_tool.py` → `make_uploader.py` |
| 前言框 / 小标题 / 信息卡 / 引文等组件 | `theme.js` 对应函数（`prefaceD2` / `headingHtml` / `creditsBox` / `quoteHtml` / `closingBlock`） | `build_tool.py` → 截图与几何核对 |
| 图版框 | `theme.js`：`plateFrameHtml`、`toggleImageFrame`、`refreshFrameState`；`theme.css` 末尾图版框样式 | `build_tool.py` → 端到端交互验证（缺图注 / 有图注 / 撤销重做） |
| 图床键 / 校验 / 提醒 | `theme.js`：`KEY_FILE`、`PIC_KEYS`、`PIC_LABEL`、`NEED`、`unhostedPics`、`missingForCurrent` | 同步 `make_uploader.py` 的 `KEYS` / `KEY_LABEL` / `textures()`；`build_tool.py` → `make_uploader.py` |
| 上传脚本行为 / 版本 | `work/make_uploader.py` | 更新 `@version`、`node --check` 生成文件、`make_uploader.py` |
| 构建用示例文章 / 默认主题字段 | `work/build_tool.py`（`st` 与 `theme`） | `build_tool.py` |
| 样文与设计稿预览 | `work/build.py`、`work/build_sample.py` | 重跑对应脚本并提交生成物 |

## 4. 重建顺序

```bash
# 只改 theme.js / theme.css / 文档：直接重建产物
python work/build_tool.py             # -> index-chain.html（内部会跑 assert_tile_clean）
python work/make_export_check.py      # -> work/export-check.html（需本机 Chrome）
python work/make_uploader.py          # 仅当改了 theme 中的图床约定或素材时需要

# 改了任何贴图素材：按顺序
python work/make_preface_assets.py    # 从 design/snippets/D2_木刻扉页.html 裁封面 / 纸纹 / 底带
python work/make_qishou.py            # qishou.png（130×256）
python work/make_dots.py              # teal 点阵
python work/recolor_assets.py         # 其余配色全部素材（读取上面的基础素材）
python work/build_tool.py
python work/make_uploader.py          # 必须：上传脚本内嵌了全部素材

# 仅改样文时
python work/build_sample.py
```

- 依赖：Python 3、Pillow、numpy；`build_sample.py` 还用到 `python-docx`；`make_export_check.py` 用到 Chrome（脚本内 `CHROME` 为 Windows 路径，换机器需修改）。
- `build_tool.py` 依赖 `work/build.py`、`work/build_sample.py` 的示例正文与默认字段，改动它们后要重建。
- 素材 / 脚本输出关系：`d2_top/tile/band` + `card_paper.jpg` + `qishou.png` + `wordmark.png` → `pal/{id}_{top,band,tile,cardpaper,qishou,wordmark}.jpg|png`。

## 5. 改完必须验证

1. **语法**：`node --check work/theme/theme.js`；若改了生成脚本，`node --check work/cm-texture-uploader.user.js`。
2. **构建**：`python work/build_tool.py` 成功且打印 `wrote index-chain.html ... palettes: 6`；tile 断言不报错。
3. **导出回归**（用无头 Chrome 注入临时脚本，参考 `work/_chk.html` 做法，结束后删除）：
   - 调用 `window.CMTheme.build(JSON.parse(JSON.stringify(window.__CHAINMUNITY_SAMPLE__)), {export:true})`。
   - 禁用词扫描应为空：`<table`、`display:flex`、`position:absolute`、`transform:`（`position:fixed` 也不应在正文）。
   - 默认页边距：段落为 `margin:0 20px 17px`；引文 `2px 40px 16px`；注释盒 `0 20px 24px`；不应再出现默认 `0 14px 17px` / `0 8px 17px`。
   - 参考文献：开启 `showReferences` 后应含 `向上滑动阅览`、`height:240px`、`overflow-y:auto`。
   - 图床：`CMTheme.setHosted({map:{paper:{...}}})` 后，导出中的 `top` / `band` / `qishou` 等 `src` 应变成 hosted URL；未配置时 `unhostedPics` 能点名。
4. **几何检查**（375px 手机预览）：面板说明以 375px 内容宽计算为正文 335px / 小标题横线内容区 351px；实际预览列（含外框内边距）中正文宽 315px、小标题内容宽 331px，正文左右边缘各位于小标题内容盒内侧 **8px**（正文距左 20px、小标题内容距左 12px，右侧同为 8px）。
5. **交互**：页边距滑块 / 预设 / 重置联动预览与说明文字；图版框按钮加框 / 取消、撤销重做、导出合并图注；导入 docx/md 后 `bodyMargin` 回到 20；工程 JSON 导出 → 导入后 `palette` 与 `bodyMargin` 保持。
6. **上传脚本**：`python work/make_uploader.py` 应打印 `| textures: 49`（6 配色：`paper` 8 项、`teal` 含点阵 9 项、其余各 8 项；共享的 `cardStrip` / `flower` 每套计入）；`node --check work/cm-texture-uploader.user.js` 通过；脚本按钮为「上传全部装饰图」。UI 流程需真实登录公众号测：上传 → 复制 JSON → 工具应用 → 状态「当前配色已齐全」。

## 6. 常见坑与注意

- **Chrome 无头截图**：`--screenshot` 输出必须用**绝对 Windows 路径**（相对路径会失败）；本机 125% DPI 时窗口尺寸要乘以 1.25 才等于目标 CSS 宽度；用 `--force-device-scale-factor=2` 取 2x 细节。
- **临时测试文件**：统一命名 `work/_chk.html` / `work/_chk_out.html`（已被 `.gitignore` 的 `work/_*` 覆盖），用完删除。
- **`work/hosted.json`**：当前为空 `{"base":"","map":{}}`；写入后会被构建进 `index-chain.html`。不要把个人账号的图床链接提交进仓库（除非刻意作为默认）。
- **新增装饰图 key**：需同步 `theme.js` 的 `KEY_FILE` / `PIC_KEYS` / `PIC_LABEL` / `NEED`、`make_uploader.py` 的 `KEYS` / `KEY_LABEL` / `textures()`、`build_tool.py` 的 `assets` / `pal_assets`，并重新生成上传脚本，否则会出现「预览有、导出无」或「上传漏项」。
- **配色差异**：`palettes.py` 中 `dots: True` 仅 `teal`，`dark: True` 仅 `indigo`；新增配色必须提供 `pal/<id>_top.jpg` 等 6 件素材，`cardpaper` 文件名全小写。
- **工程 JSON 兼容**：改动 `theme` 字段时保持旧文件可导入：`applyProject` 对缺失字段要回退默认（当前 `bodyMargin` 缺失回退 `DEF_MARGIN`）。改结构时同步递增 `schemaVersion` 并在此记录。
- **不要做的事**：不要改 `design/`；不要把 `index.html` 的编辑器逻辑替换成新实现；不要在导出里使用 `display:flex`、`position:absolute`、`table`、负 margin；不要直接编辑 `index-chain.html`（会被下次构建覆盖）。
- **大文件**：`index-chain.html` ~9.4 MB、`cm-texture-uploader.user.js` ~8.8 MB，均低于 GitHub 100 MB 单文件上限；无 LFS。提交前用 `git status` 确认未误加 `work/shots/`、`work/fonts/`。
- **推送**：若在受限环境里 `git push` 被拦截，请在用户本机执行 `git push origin main`；不要改写或强推远程历史。

## 7. 交接检查清单

- [ ] `git status` 干净；`index-chain.html` 与 `work/theme/*` 同步（改源码后已重建）。
- [ ] 素材有变时已重跑 `make_uploader.py` 并更新 `@version`。
- [ ] `node --check` 通过；导出扫描无禁用标签 / 样式；默认页边距与几何断言符合第 5 节。
- [ ] 文档同步：`操作流程.md`（用户操作）、`README.md`（项目 / 脚本 / 构建）、本 `CHANGELOG.md`（新增条目标日期与变更）。
- [ ] 临时文件 `work/_*` 已清理；`design/` 无改动。
