---
name: theainews-cover-image
description: 为 The AI News 文章直接生成整张封面图：优先用 mmx 命令行工具（MiniMax-H3-Image）出图，背景与标题文字全部由模型渲染。风格与版式各自按文章栏目、最近历史轮换，避免封面千篇一律。Use when the user asks to create/generate/make a cover image for a The AI News article, regenerate or batch article covers, or design cover backgrounds.
---

# The AI News Cover Image

一次出图的封面流水线：优先利用 mmx 的 MiniMax-H3-Image 模型渲染完整封面——
背景、标题、副标题与可选统计卡片全部由模型直接生成。

1. 读取文章。
2. 写出完整生成提示词（风格规范 + 逐字文本 + 版式 + 约束）, 提示词避免出现跟生成图片无关的内容。
3. 用 `mmx image generate`（默认 `MiniMax-H3-Image`）出图。
4. 校验文字：模型有 vision 能力时直接目视检查；无 vision 才用 RapidOCR。出错就改提示词重新生成。
5. 输出到 `public/covers/<slug>.jpg` 并接入文章 frontmatter。

## 前置依赖

- mmx CLI（`npm install -g mmx-cli`），并已完成认证：
  `mmx auth status` 应显示可用的 API key。
- 图像生成使用 `MiniMax-H3-Image`，支持直接输出 16:9 中文封面与 2560×1440 JPEG。
- 文字校验按模型能力二选一：
  - 模型有 vision 能力：直接目视检查即可，无需任何 OCR 依赖。
  - 模型无 vision 能力：用 RapidOCR（`rapidocr-onnxruntime`）配合
    `opencv-python-headless`（`cv2`）做图片读取与文字识别（补充手段）。

若 `mmx` 未安装或 `mmx auth status` 不可用，先停下并请用户完成安装/认证，
不要擅自改用其他绘图后端。

## 工作流

### 1. 读取文章

- 解析 `src/content/news/<slug>.md` 的 frontmatter：title、description、
  category、tags、现有 `image`。
- 摘出 2–3 个关键事实（数字、模型名、亮点）用于副标题/统计卡片。
- 默认输出 `public/covers/<slug>.jpg/png/webp`。

### 2. 选择风格与版式（关键：两者都不要固定）

- **严禁**连续两张封面使用同一风格，也严禁无脑回落到深海军蓝。
- 风格确定后，再按 `references/style-system.md`「版式池」选择一套构图骨架。
- **严禁连续两张封面使用同一版式**；不要默认回落到「底部三张统计卡片」。
- 最近 3 张封面中，风格与版式都要各自错开（连同强调色一起轮换）。
- 以上选型过程只在内部完成，**不要写进发给 mmx 的提示词**（见「提示词纯净性」）。

### 3. 设计图内文字

- 封面标题：简洁中文（建议 ≤14 字），用户要求英文时用英文；保留可搜索的
  模型/工具名。
- 副标题：一行，2–3 个关键事实（数字、配置、定位）。
- 数据/要点按所选版式组织（2–3 个短句），只有选 `L-bottom-cards` 才做成
  底部等距卡片；其余版式把数据融入大数字、分栏或要点竖排。
- 封面**不强制携带** `THEAINEWS` 品牌字标/logo，可省略；多张封面风格
  不必统一，按版式与栏目各自由组合。
- 提示词中不写十六进制色码或带编码的颜色，配色一律用文字描述（如「深海军蓝」「亮青」），防止编码被当成图内文字渲染泄露。
- 图内文字总量要小；所有字符串在生成前必须定稿。
- 对易错的品牌/模型名在提示词中逐字母拼写（如 F-I-R-E-C-R-A-W-L），但提示词
  本身保持精简。

### 4. 写生成提示词

- 调用后端前，先把完整、自包含的提示词存到 `prompts/cover-<slug>.md`。
- 提示词第一句固定以 `生成图片：` 开头，直接要求生成 16:9 封面。
- 提示词必须包含：所选风格的完整规范（背景/排版/配色/视觉元素）、**所选版式**、
  逐字文本、安全边距、以及相关的约束。
- 结构参考 `references/prompt-template.md`。

#### 提示词纯净性（必须遵守）

发给 mmx 的提示词只能描述**画面本身**，并且**必须以「生成图片：」
开头**，第一句就明确要求生成一张 16:9 文章封面图，而不是先写风格标题或说明。
以下内容属于「选型/编辑过程」，
一律留在你的思考或工作笔记里，**不得出现在提示词中**：

- 风格与版式的挑选、排除理由；最近若干张封面的清单、日期或文件名
  （如 `public/covers/*.jpg`、`2026-10-17-xxx`）；
- 「为什么选这套风格/版式」「本次与上次错开强调色」之类的说明；
- 栏目名、slug、frontmatter 信息、OCR 校验说明、生成/重试/保存流程；
- 任何关于「这是一张封面」「用于某媒体的一篇文章」的元描述，最多保留
  「16:9 文章封面图」一句用途说明。

自检：提示词里的每一句都应能回答「模型要画/写什么？」。若一句只是在解释
「我为什么这样选」或「我之前画过什么」，删掉它。风格与版式的**名字**本身
也尽量省略，直接写规范内容即可。

错误的开头示例（不要出现）：

```text
# 风格 + 版式：editorial-infographic（变体 A：编辑蓝为主）+ L-left-text-right-visual

## 选型说明（防重复）
- 最近 3 张封面……
- 本文栏目为 tools，首选……→ 采用
```

正确的开头示例：

```text
生成图片：一张 16:9 的文章封面。浅色杂志编辑风：纯白底、浅灰面板……
```

### 5. 生成整张封面（mmx，优先）

- 默认使用 `MiniMax-H3-Image`，直接用生成参数输出站点需要的尺寸和格式：

  ```bash
  mmx image generate \
    --model MiniMax-H3-Image \
    --prompt "$(cat prompts/cover-<slug>.md)" \
    --size 2560x1440 \
    --output-format jpg \
    --output-compression 90 \
    --out public/covers/<slug>.jpg \
    --non-interactive --quiet
  ```

- 失败或超时先重试一次；不要因一次失败擅自改用其他绘图后端。
- 若目视或 OCR 发现文字错误：写新的提示词文件（如 `cover-<slug>-v2.md`）、
  输出到新路径重新生成；**禁止**在位图上叠字或覆盖修正。

### 6. 校验

- 校验方式取决于模型自身能力：**有 vision 就目视，OCR 只是无视觉模型的补充**。
  - **有 vision 能力（默认）**：直接目视检查生成的图片，逐条核对图内文字——
    每个引号内的字符串必须逐字正确，图形（图标、装饰、卡片）上不能有
    多余文字。
  - **无 vision 能力**：用 RapidOCR（`rapidocr-onnxruntime` +
    `opencv-python-headless`/`cv2`）编写脚本逐条核对图内文字。
- RapidOCR 识别部分大字会有问题，大字一般不会出错。

### 7. 接入站点

- 确认 `public/covers/<slug>.jpg` 为 2560×1440、JPEG quality 90；只有尺寸或
  格式不符时才做裁切/缩放/转格式。
- 在文章 frontmatter 增加/更新 `image` 与 `imageAlt`。
- 在站点仓库内跑 `pnpm build` 验证，按 AGENTS.md 提交推送。

## 风格池（绝不固定）

## References

- `references/style-system.md` — 风格预设与选择规则（步骤 2 前必读）。
- `references/prompt-template.md` — 一次出图的完整提示词结构。
