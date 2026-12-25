# chainmunity-typeset · 纸本版排版工具

Chainmunity 链合体「纸本版」排版工具：把文章排成纸本刊物风格的微信推文，复制粘贴进微信公众号编辑器后尽量保持版式。

- **`index-chain.html`**：可直接使用的单文件工具（离线可用，样式与图片素材已内嵌，约 9.4 MB）。
- **`index.html`**：原始 V1.7 排版工具（构建时作为底板）。
- **`work/`**：纸本主题运行时代码、构建脚本、素材生成脚本与图床上传脚本。
- **`design/`、`assets/`、`refs/`**：设计稿、原始素材与参考图（只读参考，`design/` 不改动）。

> 新手从这里开始：**[操作流程.md](操作流程.md)** —— 从配置图床到粘贴公众号的一页流程说明。
> 版本变更与维护接手：**[CHANGELOG.md](CHANGELOG.md)**。

## 快速使用

1. 用 Chrome / Edge 打开 `index-chain.html`。
2. 左侧导入 Word / Markdown 稿件或直接编辑正文，右侧实时预览（375px 手机宽度）。
3. 在左侧调整主题：配色方案、前言、正文页边距、注释与参考文献等。
4. 点击「复制正文」粘贴到公众号编辑器；或「下载 HTML」保存导出稿。

### 主要功能

- 纸本主题组件：前言框（封面 + 纸纹框 + 底带）、小标题（雕塑 + 红线）、信息卡、引文、图版框、票券落款。
- 六套配色方案，切换后组件、纹理、雕塑、题字同步换色。
- **正文页边距**：默认 20px（收拢），可 8–40px 调节，正文收在小标题横线以内；导入新稿自动回到默认。
- **注释与参考文献**：纸色滚动阅览区（240px 高、上下滑动、顶部「向上滑动阅览」提示），条目自动编号。
- **图片组件框（图版框）**：选中已插入正文的插图后点工具栏「▣ 图版框」按钮加框，图注/来源自动并入。
- 工程导出 / 导入 JSON，保留主题设置与正文。

## Tampermonkey 上传组件（`work/cm-texture-uploader.user.js`）

配套的 Tampermonkey 用户脚本（v2.0.0，约 8.8 MB，已随仓库提交），用于把排版工具用到的全部装饰图批量上传到当前公众号的素材库，换回可长期使用的 `mmbiz.qpic.cn` 链接。脚本源文件由 `work/make_uploader.py` 生成：素材内嵌在其中，不依赖任何外部服务。

### 它做什么

- 只在公众号后台 `https://mp.weixin.qq.com/*` 生效（`@match` 限定），`@grant none`、`@run-at document-idle`，不申请额外权限、不额外联网取图。
- 从当前已登录的公众号页面读取会话凭据（`token / ticket / user_name` 等），调用公众号编辑器同款的素材上传接口 `cgi-bin/filetransfer?action=upload_material`。**只新增素材，不修改、不删除任何现有素材**；不需要填写 AppID / Secret。
- 覆盖 6 套配色 × 9 类装饰图：`top` 封面、`band` 底带、`tile` 纸纹、`cardPaper` 纸面、`qishou` 小标题雕塑、`wordmark` 题字、`dots` 点阵、`cardStrip` 飘带、`flower` 花饰。
- 内容完全相同的文件（如各配色共用的飘带、花饰）在同一次运行内只上传一次、复用链接；每张之间间隔约 0.8 秒。
- 完成后在面板里生成如下结构的 JSON，可一键复制：
  ```json
  { "map": { "paper": { "top": "https://mmbiz.qpic.cn/...", "qishou": "https://mmbiz.qpic.cn/..." }, "teal": { ... } } }
  ```
  结果同时缓存于浏览器 `localStorage`（键 `cm_texture_upload_result_v1`），刷新或重开页面后再打开面板仍能看到上次结果。
- 素材在素材库中命名为 `cm_<配色>_<类别>_<时间戳>.<扩展名>`（如 `cm_paper_qishou_1766....png`）；重复运行会新增一批素材，旧链接不受影响。

### 安装

1. 在 Chrome / Edge 安装 **Tampermonkey** 扩展。
2. 安装脚本，任选一种：
   - 在 GitHub 仓库打开 `work/cm-texture-uploader.user.js` 点 **Raw**（或访问 `https://raw.githubusercontent.com/TravisHe-Lei/chainmunity-typeset/main/work/cm-texture-uploader.user.js`），Tampermonkey 会自动弹出安装页 → 点「安装」；也可以直接把项目里的该文件拖进浏览器窗口。
   - 如果本地打开只显示源码：在扩展管理页给 Tampermonkey 打开「允许访问文件网址」后重试；或在项目根目录运行 `python -m http.server 8000`，再访问 `http://localhost:8000/work/cm-texture-uploader.user.js`。
   - 也可以在 Tampermonkey 管理面板新建脚本后粘贴该文件全部内容并保存（文件较大，建议用前两种）。
3. 打开已登录的 `https://mp.weixin.qq.com/` 后台并刷新页面，右下角会出现红色浮动按钮「Chainmunity 纹理上传」。

### 使用

1. 点右下角浮动按钮打开面板 → 点「上传全部装饰图」，等待状态变为「完成：N 成功」（全流程约 1–2 分钟；日志会逐条显示 `✓ 配色/类别 → 链接`，失败项会点名原因）。
2. 点「复制 JSON」（或直接复制文本框内容）。
3. 回到 `index-chain.html`，在右侧「图床链接」粘贴并点「应用链接」。状态栏显示「当前配色已齐全」，并且工具会实际加载校验当前配色的每个链接，打不开的会点名。
4. 重新点「复制正文」粘贴到公众号，保存草稿 / 预览核对。素材不删除时链接可长期复用，之后无需每次重传。

### 常见问题

- **提示「没拿到登录凭据」**：公众号后台登录状态已过期，重新登录并刷新 `mp.weixin.qq.com` 后再试。
- **有失败项**：看日志里的具体原因，稍后重新点「上传全部装饰图」即可；已成功生成的 JSON 仍可照常粘贴使用。
- **不确定是不是新版**：面板按钮文案应为「上传全部装饰图」，元信息 `@version 2.0.0`；旧版只传纸纹 / 纸面 / 点阵，不含小标题雕塑，会导致存草稿后雕塑消失。
- **素材更新后**：先运行 `python work/make_qishou.py`、`make_preface_assets.py`、`recolor_assets.py` 等生成新素材，再运行 `python work/make_uploader.py` 重新生成该脚本，在 Tampermonkey 中重新导入后上传。

## 公众号粘贴注意（重要）

- 公众号保存草稿 / 预览时会**清掉内嵌 base64 图片**（编辑器里看着正常，存草稿后就没了）。装饰图（封面、底带、纸纹、纸面、小标题雕塑、题字、飘带、花饰）必须走公众号素材库或 https 图床。
- 用 `work/cm-texture-uploader.user.js`（Tampermonkey 用户脚本）在 `mp.weixin.qq.com` 后台一键上传全部装饰图，得到 `mmbiz.qpic.cn` 链接 JSON，粘贴到工具右侧「图床链接」并应用。脚本会按文件内容去重，相同文件只传一次。
- 工具在复制 / 下载时会检查还有哪些内嵌装饰图，并在状态栏点名提醒；应用链接后会逐张加载验证当前配色的每个链接。
- 导出正文只使用微信能保留的写法：`section` / `p` / `img` / `span`、`inline-block`、`vertical-align`、边框、纯色与普通 `<img>`；不使用 `table`、`flex`、`position:absolute`、`transform`、负 `margin`。

## 重新构建

依赖：Python 3、Pillow、numpy、Chrome（仅校验脚本需要）。

```bash
python work/build_tool.py          # 重新生成 index-chain.html（内嵌 theme.js / theme.css / 素材 / 样文）
python work/make_uploader.py       # 重新生成 work/cm-texture-uploader.user.js
python work/make_export_check.py   # 重新生成 work/export-check.html（未配图床时的导出校验页）
```

素材生成脚本：

- `work/make_preface_assets.py`：从 `design/snippets/D2_木刻扉页.html` 裁出封面 `top`、纸纹 `tile`、底带 `band`，并做 2x 锐化。
- `work/make_qishou.py`：由 `assets/qishou_figure.png` 生成小标题雕塑 `qishou.png`（130×256）及各配色版本。
- `work/recolor_assets.py`：生成其余配色的 `top / tile / band / cardpaper / qishou / wordmark` 素材。
- `work/palettes.py`：六套配色的色值定义（构建与重上色共用）。

## 目录说明

```
index.html              原始 V1.7 工具（构建底板）
index-chain.html        构建产物：纸本版单文件工具
work/theme/theme.js     纸本主题运行时（组件生成、导出、编辑区、面板、图床）
work/theme/theme.css    主题编辑器补充样式
work/make_uploader.py   生成 Tampermonkey 上传脚本的构建脚本
work/cm-texture-uploader.user.js  Tampermonkey 上传脚本（构建产物，随仓库提交）
assets/tool/            构建用素材（各配色纹理、雕塑、题字等）
design/                 设计稿与样文（只读）
work/                   构建 / 素材 / 上传脚本
```

`work/shots`、`work/fonts`、`work/assets_1x`、`work/*.png` 等制作过程文件不入库（见 `.gitignore`）。
