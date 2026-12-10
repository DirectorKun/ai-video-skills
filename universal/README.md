# 通用版 · 在 Antigravity、ChatGPT 使用

这里是 AI 视频制作 SOP 的**通用版**，内容和 Claude Code 版完全一样，只是去掉了 Claude 专用的路径和工具名，并把人物三视图模板合并进来，变成**一个独立的 skill**，不依赖别的 skill。

> **平台推荐：** 本 skill 对长文本理解、影视分镜逻辑和物理细节约束要求很高，**仅推荐在 Claude（Claude Code）、ChatGPT、Antigravity 三个平台安装使用**，需要文字能力强大的大语言模型（LLM）作为支撑。

| 文件 | 给谁用 |
|---|---|
| `ai-video-sop/` | **Antigravity**：用 `npx skills add` 或命令行复制到技能目录，也可直接让 AI 帮你装 |
| `ai-video-sop.zip` | **ChatGPT Skills**：直接上传，或发给 ChatGPT 让它安装 |
| `gpt/` | **ChatGPT 自定义 GPT**：`instructions.md` 粘贴到"指令"，`knowledge/` 里 11 个文件上传到"知识" |
| `single-file/ai-video-sop-完整版.md` | 需要单文件知识库导入时的备份版本 |

---

## 三种安装方式，任选一种

| 方式 | 适合 | 怎么做 |
|---|---|---|
| **一、命令行** | 会用终端 | 复制下面的命令运行 |
| **二、让平台的 AI 帮你装** | 不想碰命令行 | 把下面的一段话发给平台里的 AI |
| **三、界面上传** | 平台有 Skills 页面 | 下载 `ai-video-sop.zip` 后在页面上传 |

仓库地址：`https://github.com/DirectorKun/ai-video-skills`，通用版 skill 在 `universal/ai-video-sop/`。

---

## Antigravity

**方式一：通用命令行（推荐）**

```bash
npx skills add DirectorKun/ai-video-skills
```

或手动克隆到 Antigravity 技能目录（macOS / Linux）：

```bash
git clone https://github.com/DirectorKun/ai-video-skills.git && mkdir -p ~/.gemini/config/skills && cp -R ai-video-skills/universal/ai-video-sop ~/.gemini/config/skills/
```

**方式二：让 Antigravity 帮你装**

在 Antigravity 对话里发这段话：

> 帮我安装一个技能：从 https://github.com/DirectorKun/ai-video-skills 下载 `universal/ai-video-sop` 整个文件夹（包括 SKILL.md 和 references 文件夹里的全部文件），放到你的技能目录（`~/.gemini/config/skills/ai-video-sop/`）。装好后列出文件夹里的文件，确认 SKILL.md 在最外层。

装完新开一个对话即可自动识别并触发 `ai-video-sop`。

---

## ChatGPT

ChatGPT 网页版支持"让 AI 帮你装"、"界面上传"以及"自定义 GPT"三种方式（前两种需要套餐已开通 Skills 功能）。

**方式二：让 ChatGPT 帮你装**
1. 下载 `universal/ai-video-sop.zip`。
2. 新开一个对话，把压缩包拖进去，发这段话：

> 用这个压缩包帮我创建并安装一个技能：保持 SKILL.md 和 references 文件夹里的所有内容原样，不要改写、删减或合并，技能名用 ai-video-sop。装好后告诉我怎么调用。

ChatGPT 会用它自带的建技能工具处理，按提示确认安装即可。

**方式三：界面上传**
1. 打开 chatgpt.com/skills → 创建 → 从电脑上传。
2. 选 `universal/ai-video-sop.zip`。
3. 上传后会做安全扫描，通过后就能在对话里用了。

**用自定义 GPT（所有付费套餐都能用，不需要 Skills 功能）**
1. ChatGPT → 探索 GPT → 创建 → 配置。
2. 名称：`AI 视频制作 SOP`；描述：`把任何故事变成 Seedance 2.5 + Nano Banana 可直接执行的制作包`。
3. 指令：把 `gpt/instructions.md` 的全部内容粘贴进去（约 2300 字，没超过 8000 字符的上限）。
4. 知识：上传 `gpt/knowledge/` 里的 11 个文件。
5. 功能：打开"网页搜索"（用来核实故事的真实依据）；需要导出文件时打开"代码解释器"。
6. 对话开场白（可选）：
   - 做一条 15 秒的竖版广告：一个外卖骑手雨夜送餐，导航带他绕开积水路段。
   - 做一条 30 秒的保温杯 TVC，产品照片我等下发你。
   - 帮我把这个故事做成 5 分钟短片：……
   - 把这段脚本改成 Seedance 2.5 全能参考的视频提示词。

> 自定义 GPT 只能在网页上手动建，ChatGPT 不能替你创建 GPT。

---

## 和 Claude Code 版的区别

| | Claude Code 版（`skills/`） | 通用版（`universal/`） |
|---|---|---|
| 结构 | 两个 skill：`ai-video-sop` + `character-sheet` | 一个 skill，人物三视图模板在 `references/character-sheet.md` |
| 提问方式 | 用 Claude Code 的选项卡片提问 | 一次列出全部问题 |
| 文件交付 | 直接写到本地文件夹 | 能写文件就写，不能就把完整制作包分段输出在对话里 |
| 规则和样板 | 一样 | 一样 |
