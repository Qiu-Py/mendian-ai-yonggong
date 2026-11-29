# 门店 AI 用工手册 · 判断与研讨 Skill

Agent skill generated from 《门店 AI 用工手册》 with [book-to-skill](https://github.com/virgiliojr94/book-to-skill).

两个用途：用书中四条主张判断真实业务问题（先做哪个 AI 用例、何时该标准化、卖给谁、能承诺什么），以及把同一套材料用于管理层读书与讨论。

## Install

```bash
npx skills add https://github.com/Qiu-Py/mendian-ai-yonggong --skill mendian-ai-yonggong
```

## 使用示例

```text
我们只有两家店、准备开第三家，先上排班还是先上评价回复？
用这个 skill 给管理层做五分钟导读。
设计一个四十五分钟的门店 AI 读书会。
我们只有一家店，想内部试用评价回复 AI，值不值得做？
这个合作方案承诺客流提升 20%，帮我们检查风险。
```

## 信息边界

源文只有 55 个英文词、四条主张。Skill 中全程区分三类信息：

- **原文** — 可直接追溯到四条主张。
- **解释** — 帮助理解原文含义的说明。
- **管理建议** — 用于具体企业的模板、动作与判断规则。

所有会议方案、决策模板、排序三问、门店数门槛都属于管理建议，不冒充原书观点。

## 引用政策

本仓库不保存原书段落。`references/source-map.md` 只保留每条主张的关键短语，用途是核对转述是否忠实，不构成摘录或复制。完整原文请查阅你自己的书籍文件。

## 文件

| 文件 | 用途 |
|---|---|
| `SKILL.md` | 入口：定位、输出路由、判断流程、四条主张的应用边界 |
| `references/source-map.md` | 关键短语、解释、管理建议逐条对照，含"不能推出的判断" |
| `references/reading-session.md` | 15、30、45 分钟读书会方案与讨论题 |
| `references/decision-templates.md` | 决策记录、试点评审、承诺检查 |
| `chapters/` | 三章阅读卡：讨论题 + 可用动作 |
| `patterns.md` | 五个可复用做法（管理建议层） |
| `glossary.md` | 原文词语与解释性术语 |
| `cheatsheet.md` | 一页速查：误读、决策树、承诺检验、失灵信号 |
