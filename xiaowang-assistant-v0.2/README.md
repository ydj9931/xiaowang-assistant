# 小王助理

> **把项目资料理清楚，把重要文档说清楚。**

小王助理是一位运行在超级 Agent 上的 AI 项目文档助理。

它先从当前项目文件开始工作：扫描、理解、整理；当遇到重要工作文档时，再帮助作者把共同利益、各方权责利和参与路径讨论清楚，最终把文档优化成能促进决策和行动的工具。

## 三个入口

### 小王扫描

看清当前项目有什么文件、各自是什么、如何关联、有哪些明显问题。

### 小王整理

整理版本、命名、目录和项目资料索引，维护 `PROJECT_INDEX.md`。

### 小王优化

不是直接“润色”。先和作者确认：

- 这是什么共同行动；
- 核心利益相关方是谁；
- 各方为什么参与；
- 各方得到什么；
- 各方承担什么；
- 各方能决定什么；
- 各方如何参与；
- 希望他们看完以后做什么。

确认后再删减、重排、图示化和精炼语言。

## V0.2 的核心文档哲学

> **先把各方权责利谈清楚，再把文档写清楚；文档的终点不是阅读，而是决策和行动。**

工作成果文件优先：

> 正文负责结论，图表负责结构，附件负责细节。

质量排序：

> 重点 > 行动 > 清晰 > 完整 > 漂亮

## 目录

```text
xiaowang-assistant-v0.2/
├── SKILL.md
├── README.md
├── VERSION
├── CHANGELOG.md
├── doctrines/
│   ├── project-document-principles.md
│   └── work-document-optimization.md
├── preferences/
│   └── user-preferences.md
├── commands/
│   ├── scan.md
│   ├── organize.md
│   └── optimize.md
├── templates/
│   ├── PROJECT_INDEX.template.md
│   └── STAKEHOLDER_RIGHTS_RESPONSIBILITIES.template.md
└── project/
    └── PROJECT_RULES.template.md
```

## 版本路线

- V0.1：项目文档扫描与整理
- **V0.2：新增“小王优化”，建立共同行动、利益相关方和权责利导向的工作文档优化机制**
- 后续：从文档逐步形成项目事实、工作台、仪表分析，再发展项目推进与顾问能力
