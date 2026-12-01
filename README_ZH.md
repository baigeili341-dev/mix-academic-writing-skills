<div align="center">

# Mix Academic Writing Skills（学术写作全流程整合技能包）

**一套覆盖论文起草、科研出图、叙事定型、英文去 AI 味、预审与审稿回复的无冲突技能合集，兼容 Antigravity、Codex 与 Claude Code。**

[![license](https://img.shields.io/badge/license-MIT%20%2F%20Apache--2.0-2f8f57?style=flat-square)](LICENSE)
&nbsp;![version](https://img.shields.io/badge/version-1.0.0-2f8f57?style=flat-square)
&nbsp;![skills](https://img.shields.io/badge/skills-9_skills_+_1_rule-1c1a15?style=flat-square)
&nbsp;[![English](https://img.shields.io/badge/README-English-1f6feb?style=flat-square)](README.md)

</div>

---

## 为什么整合这个仓库

市面上优秀的学术写作 Skill 各自解决论文流程中的某一段，直接堆在一起安装容易触发冲突或改写方向打架：

- **起草类**（`scientific-writing`、`research-paper-writer`）：搭 IMRAD / IEEE / ACM 框架、生成初稿。
- **叙事类**（`anti-defensive-writing`、`anti-defensive-writing-en`）：把论文当“学术发布会”，围绕最强证据重构故事，删掉自我削弱措辞。
- **终修类**（`academic-humanizer`）：在不改动结构、数字和引文的前提下，清除英文 AI 腔与虚夸动词（`prove` → `show empirically`），并对齐作者个人文风或 NSF/NIH 基金本子语体。
- **配图与审稿类**（`academic-figure-skill`、`paper-self-review`、`peer-review`、`review-response`）：顶刊级科研出图、投稿前自检、结构化审稿与逐条 rebuttal 回复。

本仓库将这 **9 个互补 Skill + 1 条常驻写作底线规则** 整合成一条分阶段流水线，并预先收窄了 `academic-humanizer` 的触发边界，实现各司其职、互不冲突。

---

## 分阶段协作流（防冲突设计）

```text
阶段 1：搭框架起草  ──▶  scientific-writing / research-paper-writer
阶段 2：科研出图    ──▶  academic-figure-skill
阶段 3：叙事定型    ──▶  anti-defensive-writing（中文） / anti-defensive-writing-en（英文）
阶段 4：英文终修    ──▶  academic-humanizer（仅限英文句段润色 & NSF/NIH 英文基金本子）
阶段 5：预审自检    ──▶  paper-self-review / peer-review
阶段 6：审稿回复    ──▶  review-response
常驻底线规则        ──▶  rules/academic-writing.md（证据边界、中文核心期刊文风、排版与 Word/OMML 保护）
```

### 关键防冲突约定

1. **`anti-defensive-writing(-en)` 与 `academic-humanizer` 严格分阶段串联：**
   - **先**用 `anti-defensive-writing(-en)` 定主线、删冗余实验、砍掉“过度心虚”表达（如 *unfortunately / merely / limited improvement*）；
   - **后**用 `academic-humanizer` 做英文句段终修，砍掉“过度吹嘘”与英文 AI 套话（如 *prove / revolutionize / delve / underscore*、破折号、超长从句），一拉一收刚好落在高水平英文期刊认可的克制自信区间。
   - 本仓库中的 `academic-humanizer` 已修改 `description`：不触发于中文稿，不参与宏观结构改写。
2. **中英文稿分流：**
   - **中文期刊论文**：`rules/academic-writing.md` + `anti-defensive-writing` + `academic-figure-skill` + `paper-self-review` / `review-response`（不启用 `academic-humanizer`）。
   - **英文期刊论文 / NSF & NIH 基金本子**：完整启用上述 6 阶段流水线。

---

## 收录清单

| 阶段 | 名称 | 路径 | 核心职责 |
| :--- | :--- | :--- | :--- |
| 底线规则 | **academic-writing** | [`rules/academic-writing.md`](rules/academic-writing.md) | 证据边界、中文核心期刊学术文风、中英零杂空格排版、Word/OMML 公式保护 |
| 1. 起草 | **scientific-writing** | [`skills/scientific-writing/SKILL.md`](skills/scientific-writing/SKILL.md) | IMRAD 完整段落式科研写作、引文格式与汇报规范（CONSORT/STROBE/PRISMA） |
| 1. 起草 | **research-paper-writer** | [`skills/research-paper-writer/SKILL.md`](skills/research-paper-writer/SKILL.md) | IEEE / ACM 标准会议与期刊论文起草 |
| 2. 出图 | **academic-figure-skill** | [`skills/academic-figure-skill/SKILL.md`](skills/academic-figure-skill/SKILL.md) | Nature/Cell/Science 级科研图表（29 类图型、4 轮质检、矢量 PDF 导出） |
| 3. 叙事 | **anti-defensive-writing** | [`skills/anti-defensive-writing/SKILL.md`](skills/anti-defensive-writing/SKILL.md) | 中文论文反防御性写作：围绕最强价值重构叙事，拒绝实验流水账 |
| 3. 叙事 | **anti-defensive-writing-en** | [`skills/anti-defensive-writing-en/SKILL.md`](skills/anti-defensive-writing-en/SKILL.md) | 英文论文反防御性写作：学术发布会式叙事与主张聚焦 |
| 4. 终修 | **academic-humanizer** | [`skills/academic-humanizer/SKILL.md`](skills/academic-humanizer/SKILL.md) | 英文学术定稿去 AI 味、动词-证据强度校准、作者文风对齐、NSF/NIH 基金本子模式 |
| 5. 预审 | **paper-self-review** | [`skills/paper-self-review/SKILL.md`](skills/paper-self-review/SKILL.md) | 投稿前完整性与质量自查清单 |
| 5. 预审 | **peer-review** | [`skills/peer-review/SKILL.md`](skills/peer-review/SKILL.md) | 结构化论文与基金评审 |
| 6. 回复 | **review-response** | [`skills/review-response/SKILL.md`](skills/review-response/SKILL.md) | 审稿意见归类与逐条专业 rebuttal 回复起草 |

完整的中英文串联示例见 [`examples/workflow-examples.md`](examples/workflow-examples.md)。

---

## 安装方式

### 方式一：作为 Antigravity 插件整包安装

```bash
git clone https://github.com/baigeili341-dev/mix-academic-writing-skills.git ~/.gemini/config/plugins/mix-academic-writing-skills
# 可选：同步全局底线写作规则
cp ~/.gemini/config/plugins/mix-academic-writing-skills/rules/academic-writing.md ~/.gemini/config/rules/academic-writing.md
```

### 方式二：按需复制到全局技能目录（Antigravity / Codex / Claude Code）

- **Antigravity**：`~/.gemini/config/skills/`
- **Codex**：`~/.codex/skills/`
- **Claude Code**：`~/.claude/skills/`

**Windows (PowerShell)：**

```powershell
git clone https://github.com/baigeili341-dev/mix-academic-writing-skills.git
Copy-Item .\mix-academic-writing-skills\skills\* -Destination "$HOME\.gemini\config\skills\" -Recurse -Force
Copy-Item .\mix-academic-writing-skills\skills\* -Destination "$HOME\.codex\skills\" -Recurse -Force
Copy-Item .\mix-academic-writing-skills\rules\academic-writing.md -Destination "$HOME\.gemini\config\rules\" -Force
```

**macOS / Linux：**

```bash
git clone https://github.com/baigeili341-dev/mix-academic-writing-skills.git
cp -r mix-academic-writing-skills/skills/* ~/.claude/skills/
```

---

## 典型用法

```text
# 1. 中文论文叙事重构
/anti-defensive-writing
围绕本文核心发现重写摘要和引言，去掉实验流水账与自我削弱表述。

# 2. 英文论文叙事定型后，做最终去 AI 味润色
/academic-humanizer
润色 Section 3 和 4；参考 prior_paper.pdf 的行文风格；目标期刊：Remote Sensing of Environment。

# 3. 期刊级多面板科研出图
/academic-figure-skill
按双栏期刊排版规范制作趋势对比与消融实验组合图。

# 4. 投稿前全篇体检
/paper-self-review
对照清单检查终稿中的逻辑漏洞与审稿人潜在攻击面。
```

---

## 学术规范声明

本技能包仅用于论文结构梳理、图表规范化与语言润色，严禁用于编造数据、篡改数值或引文、或规避期刊 AI 使用披露政策。投稿前请逐项核验原始结果、统计检验与文献出处，并遵守目标期刊的 AI 披露要求。

---

## 致谢与开源协议

本仓库整合并适配了多个开源学术技能与自定义写作规则，各子技能均保留其原始开源协议：

- **[AIScientists-Dev/academic-humanizer](https://github.com/AIScientists-Dev/academic-humanizer)**（MIT）— 英文学术去 AI 味与 NSF/NIH 基金本子润色
- **academic-figure-skill**（Apache-2.0）— 顶刊级科研图表流水线与多轮质检
- **scientific-writing**（MIT, K-Dense Inc.）— IMRAD 科研论文写作与汇报规范
- **anti-defensive-writing / anti-defensive-writing-en** — 中英文反防御性学术叙事原则
- **research-paper-writer, paper-self-review, peer-review, review-response** — 论文起草、预审、审稿与 rebuttal 流程

仓库整合文档、`plugin.json` 与 `rules/academic-writing.md` 采用 [MIT](LICENSE) 协议开源。
