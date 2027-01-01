# evergreen-ai-collab

**一个二十多行的 AI 协作 Skill：不教模型怎么干活，只替你看住模型替不了的事。**

> 📖 **完整中文《伴读手册》（含高星 Skill 清单、实战案例与论文原链）→ https://my.feishu.cn/docx/TZCydisDhoEtS7xh8DUc8OcRn1f**
> 每期视频的完整文字稿、配套伴读与后续更新动态都在同名微信公众号：大巫 Wizard。

[English](#english)

它是文章《永不过时的 7 条 AI 协作心法》的可执行版，作者大巫。编程、写作、调研、做决定都能用。

## 7 条心法速览

| 阶段 | 心法 | 什么时候用 | 做到什么才算数 |
|---|---|---|---|
| 规划 | 1 目标对齐 | 需求含糊，或做错代价大 | 目标与边界落成书面文档（SPEC / PLAN） |
| 规划 | 2 极限目标 | 目标清楚，微调不够 | 报前后实测数字，考卷独立不许改 |
| 规划 | 3 快速发散 | 自己也说不清想要什么 | 3 版思路相反的草图供你挑 |
| 验证 | 4 分工制衡 | 复杂活拆分、重要定稿或前提站不住 | 大脑/工人窗口隔离，异源盲审戴黑帽找漏洞 |
| 验证 | 5 实证闭环 | 每次说「完成」之前 | 附刚产生的原始证据（含非代码读回核对） |
| 进化 | 6 奥卡姆剃刀 | 加规则、越补越乱、换新模型 | 目录极简+进度外置，删规则有原文依据 |
| 进化 | 7 系统复利 | 大活做完、踩了结构性坑 | 防错已生效，交互 HTML 或口述讲清因果 |

它不会每次把七条走一遍。目标清楚、又有测试或一条命令能验对错的活，它让模型直接干，自己不介入；大活才挑一两条用足。

## 为什么只写二十多行

- **注意力总和恒为 1。** 常驻的每一行都在和你的任务抢注意力，所以只留判断，不留步骤。
- **步骤会过时，停止条件不会。** 每条只写何时用、守什么、做到什么才算数，怎么做交给模型。
- **具体招式按需读。** 交付形状不对、说不清要什么、规则越加越乱时，才打开 [`references/playbook.md`](references/playbook.md) 里对应的那一条，平时不占上下文。
- **不和自带记忆打架。** 项目专属的教训写进仓库的 `CLAUDE.md` 或 `AGENTS.md`，跨项目通用的写进用户级记忆文件。只写一处，不另建一套。

## 30 秒安装

**方式一：装成 Skill（推荐，需要时才加载）**

```bash
npx skills add DaWuWizard/evergreen-ai-collab
```

安装器会识别 Claude Code、Codex、Cursor、Pi、Antigravity 等工具。想手动装，就把仓库克隆到对应目录：

```bash
# Claude Code
git clone https://github.com/DaWuWizard/evergreen-ai-collab ~/.claude/skills/evergreen-ai-collab
# Codex、Cursor、Pi 等读取 ~/.agents/skills 的工具
git clone https://github.com/DaWuWizard/evergreen-ai-collab ~/.agents/skills/evergreen-ai-collab
```

**方式二：贴进规则文件（每次对话都生效）**

复制 [`SKILL.md`](SKILL.md) 里第二个 `---` 之后的正文，贴进 `CLAUDE.md` 或 `AGENTS.md`。和方式一选一个就行，别重复装。

**方式三：普通聊天**

把同一段正文贴进 ChatGPT 的自定义指令，或直接发在对话开头。正文不到 1600 字符。没有文件可写时，它会给你三行复盘，自己存起来就行。

**方式四：下载压缩包（打不开 GitHub 时）**

在《伴读手册》里下载 `evergreen-ai-collab-skill.zip`，解压得到 `evergreen-ai-collab` 文件夹，整个放进 `~/.claude/skills/`（Claude Code）或 `~/.agents/skills/`（Codex、Cursor、Pi 等）。

## 怎么用

平时照常说话，遇到这四种关口它会自己出现：需求模糊或大活刚启动、要优化重构、重要产出要定稿、收尾复盘或换了新模型。写标语、起名字这类没给方向的短活也算第一种，它会先给几版让你挑；只想要一句现成的，直接说「给一版就行」。也可以点名叫它：

> 用 evergreen 帮我把这个想法对齐一下。
>
> 按 7 条心法，帮我给 CLAUDE.md 做一次减法。

## 它真的有用吗

有用，但不是处处有用。同一批任务对照「不装」和「装上」：清理规则文件提升最明显；写作会先给几个方向让你挑，强模型给出的方向多数真的互相冲突，弱模型还不稳；目标清楚的代码活质量没差别，弱模型还可能更慢。样本很小，过程和没做到的地方都写在 [`evals/sample-run.md`](evals/sample-run.md)。想在自己的模型上复测，看 [`evals/README.md`](evals/README.md)。

## 请把它改成你的

最值钱的那部分，是你自己踩过的坑和你在乎的取舍，这里没有，也不该有。每次换新模型，拿一个真实任务试试去掉某一条。没变差就删，包括这个 Skill 本身。

---

## English

**A twenty-something-line skill for working with AI. It doesn't teach the model how to work; it guards the parts a model can't do for you.**

It rests on two facts: attention always sums to 1, and a human always owns the consequences. The skill text is in Chinese. It also loaded in 37 of 38 runs on the seven English requests we tried.

| Phase | Principle | Done when |
|---|---|---|
| Plan | 1 Align the goal | Goal, non-goals and success test are written to a spec/plan doc and agreed |
| Plan | 2 Set an extreme target | Before/after numbers measured; tests/rubrics locked in a separate file |
| Plan | 3 Diverge fast | Picked from 3 contrasting sketches whose claims conflict |
| Verify | 4 Divide & balance | Brain/worker window split; blind cross-model devil's advocate names top 3 flaws |
| Verify | 5 Close the loop with evidence | Fresh raw proof attached (including reading back non-code deliverables) |
| Evolve | 6 Occam's razor | Minimal index + externalized progress file; every deleted rule has evidence |
| Evolve | 7 Compound the system | A working guard is in place, explained via interactive HTML or own words |

It picks one or two principles per task. When the goal is clear and a test or one command can check the result, it tells the model to just do the work. Project lessons go into the repository's rules file, general ones into your user-level memory file: one place, never both, never a new store.

**Install:**

```bash
npx skills add DaWuWizard/evergreen-ai-collab
```

Or paste the body of [`SKILL.md`](SKILL.md) into `CLAUDE.md`, `AGENTS.md`, or ChatGPT custom instructions.

**Does it help?** In some cases. In our small tests it helped most with pruning rule files. For open-ended writing it made the model offer directions to choose from, and a strong model's directions usually did conflict. It did not improve well-defined coding tasks and may slow a weaker model down. The full comparison is in [`evals/sample-run.md`](evals/sample-run.md) (Chinese). When you change models, test it again and delete whatever no longer earns its place.
