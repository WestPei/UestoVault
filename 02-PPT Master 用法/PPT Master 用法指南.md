---
title: PPT Master 用法指南
tags:
  - 工具/PPT
  - AI/Agent
  - 安装记录
created: 2026-12-10
updated: 2026-12-10
source: https://github.com/hugohe3/ppt-master
version: 6.11.0
install_path: C:\Users\27667\ppt-master
obsidian-auto-headings: false
---
# PPT Master 用法指南

> [!info] 一句话
> PPT Master 是一套「AI 驱动的演示文稿工作流」：把 PDF / DOCX / Markdown / 图片 / 纯文字交给任意有 Agent 能力的 AI 工具，它产出**原生可编辑的 `.pptx`**——每一页都是 PowerPoint 里的 DrawingML 形状，能逐元素改字、改色、改位置，而不是一张张截图拼上去的。

---

## ⁠1. ⁠本机安装现状（2026-12-10 完成）

| 项目 | 值 |
|---|---|
| 仓库位置 | `C:\Users\27667\ppt-master` |
| 安装方式 | `git clone --depth 1`（可随时更新） |
| 版本 | skill `6.11.0`，commit `a085102`（2026-12-10 21:18） |
| Python | 3.12.10（`C:\Users\27667\AppData\Local\Programs\Python\Python312`） |
| pip | 25.0.1 |
| 依赖安装范围 | **全局**（装进 Python 3.12 的 `site-packages`，任意目录可用） |
| 技能入口 | `skills\ppt-master\SKILL.md` |

**验证结果（均通过 ✅）**

```powershell
python -c "import pptx; import fitz; print('All core dependencies OK')"
# → All core dependencies OK   (pptx 1.0.2 / PyMuPDF 2.2)

python C:\Users\27667\ppt-master\skills\ppt-master\scripts\attribution_guard.py
# → exit 0（完整性自检通过）
```

**出片冒烟测试（已跑通 ✅）**：手工做了 3 页 SVG（封面 / 内容 / 结尾）→ 质量检查 `svg_quality_checker.py` → 导出：

```powershell
cd C:\Users\27667\ppt-master
python skills\ppt-master\scripts\svg_to_pptx.py projects\smoke-test_ppt169_20261210
# → [POSTFLIGHT] status=passed-with-warnings quality_gate=passed slides=3
```

产物：[[冒烟测试_3页示例.pptx]]
（3 页 / 16:9 / 15.6 KB / 原生形状，中文正常）

已装上的关键库：`python-pptx 1.0.2`、`PyMuPDF 2.2`、`skia-pathops 0.9.2`、`uharfbuzz 0.57.0`、`lxml 6.2.1`、`Pillow 13.0.0`、`numpy 2.5.5`、`openpyxl 3.1.5`、`edge-tts 7.4.2`（旁白）、`onnxruntime 1.32.0`、`Flask 3.1.3` + `websockets`（实时预览）等。

> [!tip] 顺手做的网络配置
> 为了拉 GitHub，已把代理写进用户级环境变量，之后所有新开的终端都会生效：
> - `HTTP_PROXY` / `HTTPS_PROXY` / `ALL_PROXY` = `http://127.0.0.1:7890`
> - `NO_PROXY` = `localhost,127.0.0.1,::1`
> - `git config --global http.proxy` / `https.proxy` 同样指向 `127.0.0.1:7890`
>
> 如果以后代理端口变了（比如 Clash 换端口），记得同步改这几处；不想走代理就直接删掉。

---

## ⁠2. ⁠怎么用：三步进入正题

### ⁠2.1. ⁠第 1 步：在 Agent 里打开仓库目录

- **IDE 类**（Cursor / VS Code / Trae / Windsurf…）：菜单 **文件 → 打开文件夹**，选 `C:\Users\27667\ppt-master`
- **CLI 类**（Claude Code / Codex CLI…）：先 `cd C:\Users\27667\ppt-master` 再启动
- 打开的是**仓库根目录**，不是 `skills\ppt-master` 子目录

### ⁠2.2. ⁠第 2 步：把素材丢进去

- 文件型素材（PDF / DOCX / 图片 / 表格）放进 `projects\` 下的任意子目录，或直接用你自己的工作目录
- 纯文字直接粘贴进聊天框也行，不需要先存文件
- 取路径最快的方式：右键文件 → **复制路径**，粘进聊天框

### ⁠2.3. ⁠第 3 步：对话

```
你：用 projects\q3-report\sources\report.pdf 做一份 PPT
你：把这份内容做成 PPT：<粘贴文字>
```

AI 会在 `projects\<项目名>\` 下初始化活动项目，最终交付：

```
projects\<项目名>\exports\<项目名>_<时间戳>.pptx
```

> [!warning] 别去仓库根目录找 `exports\`
> 导出物永远在**活动项目**目录里；没有项目上下文的根目录 `exports\` 不存在。以 AI 报告的确切路径为准。

---

## ⁠3. ⁠两种流程：默认 vs 快速

| | 默认流程（Default） | 快速模式（Quick） |
|---|---|---|
| 交互 | Stage 1 确认沟通契约（用途/受众/场景/画布/是否用模板）→ Stage 2 确认页数/视觉/生产选项 | 一次问都不问，直接产出 |
| 适用 | 正式交付、要反复打磨的 deck | 试水、赶时间、环境自检 |
| 代价 | 多两轮对话 | 不生成 `design_spec.md` 等规划文件；上下文丢了就得重跑 |

**触发快速模式的关键词**：`快速生成`、`跳过确认`、`不用跟我确认`。

```
你：用 sources\report.pdf 快速生成一份 PPT，不用跟我确认
你：这份内容直接做成 PPT，跳过确认，8 页左右，深色商务风
```

> [!tip] 快速模式不等于「随便做」
> 你明确提的页数、风格、受众照样生效——省掉的只是来回确认，不是你的话语权。什么都不提才全部交给 AI 决定。

**画布 / 格式**可选：`ppt169`（16:9）、`ppt43`（4:3）、`wechat`、`xiaohongshu`、`moments`、`story`、`banner`、`a4`。

---

## ⁠4. ⁠常用提示词速查

| 想做什么 | 直接说 |
|---|---|
| 从文档生成 | `用 <文件路径.pdf> 做一份 PPT` |
| 从文字生成 | `把这份内容做成 PPT：<文字>` |
| 快速生成（免确认） | `用 <文件路径> 快速生成一份 PPT，不用跟我确认` |
| 套现成模板 | `用 sources\report.pdf 做 deck，模板用 skills\ppt-master\templates\layouts\presentation_core\` |
| 把旧 PPT 变成可复用模板 | `用 /create-template 从 projects\brand\our_deck.pptx 创建一个可复用 Deck 模板` |
| 用模板的原生页壳换内容 | 把 `.pptx` 给 AI，说「套模板」（走 Edit Native PPTX） |
| 给成品加旁白 | `给这个 PPT 生成音频，并把音频嵌回重新导出` |
| 加转场/动画 | 说明要 `-a auto` 或指定 `entrance_*` / `emphasis_*` 等预设 |
| 应用我在预览里写的标注 | `应用标注`（或 `apply my annotations`） |
| 美化已有 PPT | 说「美化这份 PPT」并给文件（走 Beautify 路线） |

---

## ⁠5. ⁠实时预览与可视化修改

生成过程中会自动起一个本地预览服务，优先 `http://localhost:5050`（被占用则顺延到下一个空闲端口）。启动器会把实际地址报给你。

- **实时看每页渲染**：改一页瞄一眼
- **直接拖拽改，不用 AI**：选中元素改文字/颜色/字体/字号；拖动或方向键微调（`Shift` = 10px）；`Ctrl+Z` 撤销；点 **Apply changes** 写回 `svg_output\`
- **写标注交给 AI**：选中元素写一句「这里要改成什么」→ **Add annotation** → **Apply changes** → 回对话说「应用标注」

> [!warning] 一定要点 Apply changes
> 预览里的修改只有在点 **Apply changes** 之后才会落到 `svg_output\`；不点就等于没改。

---

## ⁠6. ⁠模板体系（进阶）

默认是**自由设计**，不选模板也能做。需要复用品牌/版式时才建模板。

| 你要什么 | 走哪条路 |
|---|---|
| 用这份 deck 的原生页面壳承载新内容 | **Edit Native PPTX**：未改页面逐字节恢复，可指定只改哪几页 |
| 先沉淀一套可复用设计系统，再生成新 deck | **Create Template → Generate PPTX**：产出 Brand / Style / Layout / Deck 工作区 |

模板的两种落点：

- 注册进技能库：`skills\ppt-master\templates\local\<kind>\<id>\`（会被列进「有哪些模板」）
- 放在项目里：`projects\<name>\`（不注册，共享给别的项目用）

现成模板目录：`skills\ppt-master\templates\` 下 `brands` / `styles` / `layouts` / `decks` / `charts` / `tables` / `icons` / `sounds` / `scaffolds`。

---

## ⁠7. ⁠可选：配图片生成 / 搜索（不配也能用）

不配任何 API key 也能跑——Agent host 自带生图能力就直接用，否则还有零配置的网络图片搜索兜底。

要配的话，`.env` 的查找顺序（**只读第一个存在的文件，不合并**）：

1. 当前工作目录 `./.env`
2. `skills\ppt-master\.env`
3. 仓库根 `C:\Users\27667\ppt-master\.env`
4. 用户级 `C:\Users\27667\.ppt-master\.env` ← **最推荐，全局只配一次**

核心后端：`openai` / `gemini` / `qwen` / `zhipu` / `volcengine`。模板见仓库 `.env.example`（注意：`IMAGE_API_KEY` / `IMAGE_MODEL` / `IMAGE_BASE_URL` 已废弃，要写各提供商自己的变量）。

---

## ⁠8. ⁠更新

```powershell
cd C:\Users\27667\ppt-master
python skills\ppt-master\scripts\update_repo.py
```

脚本会自动 `git pull`，并在 `requirements.txt` 有变化时同步 Python 依赖。

手动兜底：

```powershell
cd C:\Users\27667\ppt-master
git pull
python -m pip install -r requirements.txt
```

---

## ⁠9. ⁠排错速查

| 症状 | 处理 |
|---|---|
| `python` 找不到 / 弹出应用商店 | PATH 没配好：`where python` 找到真实路径，把其目录和 `Scripts` 子目录加进 `Path`；或改用 `py` |
| `python3` 报错（exit 49） | Windows 版 Python 没有 `python3.exe`，**把命令里的 `python3` 换成 `python`** |
| `pip install` 权限错误 | `pip install --user -r requirements.txt`，或用管理员开 PowerShell |
| `pip install` 网络超时 | `pip install -r requirements.txt -i https://pypi.tuna.tsinghua.edu.cn/simple`，或加 `--proxy http://127.0.0.1:7890` |
| `pip install` 在源码编译处失败 | 先查版本/架构：`python -c "import sys, sysconfig; print(sys.version); print(sysconfig.get_platform())"`。必须是 3.10–3.14 且 `win-amd64` |
| `ModuleNotFoundError` | pip 装到了别的 Python：统一用 `python -m pip install ...` |
| `import fitz` 失败 | `python -m pip install --upgrade pip` → `pip install PyMuPDF --only-binary :all:` |
| PowerShell「禁止运行脚本」 | `Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser` |
| AI 跑偏 / 漏步骤 | 让它重新读 `skills\ppt-master\SKILL.md` 与 `skills\ppt-master\workflows\routing.md` |
| 文字溢出 / 元素重叠 | 重跑那一页，或在实时预览里直接修 |
| 动画在 WPS/Keynote 里不对 | 动效以 **Microsoft PowerPoint** 为验证目标，其他软件可能重映射或省略 |

---

## ⁠10. ⁠官方文档索引（本地）

仓库里已带全套中文文档，直接打开即可：

| 文档 | 本地路径 |
|---|---|
| 快速入门（主推荐） | `docs\zh\getting-started.md` |
| Windows 安装指南 | `docs\zh\windows-installation.md` |
| FAQ（排查真值） | `docs\zh\faq.md` |
| 模板指南 | `docs\zh\templates-guide.md` |
| 转场与动画 | `docs\zh\animations.md` |
| 音频旁白与视频 | `docs\zh\audio-narration.md` |
| 图片生成 | `docs\zh\image-generation.md` |
| SVG ↔ PowerPoint 映射 | `docs\zh\powerpoint-svg-mapping.md` |
| 技术设计 | `docs\zh\technical-design.md` |

在线：

- 仓库：<https://github.com/hugohe3/ppt-master>