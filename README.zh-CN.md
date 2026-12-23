# PPT Logic Architect 中文使用指南

**先把论证讲通，再开始做幻灯片。**

面向 Claude Code 与 OpenAI Codex 的开源 Agent Skill。将研究笔记、数据或已有大纲整理为可追溯的演示文稿逻辑架构，也可以只审查已有演示稿，不改动原文。适用于研究汇报、工业设计、交互设计、硬件研发、作品集和答辩。

[English README](README.md) · [安装](#安装与使用) · [案例](#演示案例) · [测试](#测试与边界) · [许可证](LICENSE)

`v0.3.0` · MIT · Markdown Skill · 三种模式 · 六个阶段

![从原始资料到最终逻辑文档的六阶段流程，阶段间需要人工批准](docs/media/workflow.svg)

它**不负责排版、渲染或生成 PPTX**，而是确定讲什么、凭什么这样讲、每一页为什么存在，以及读者如何沿着论证一步步理解。

## 三种工作模式

| 模式 | 适用情况 | 输出 |
| --- | --- | --- |
| CREATE | 零散素材、还没有演示稿 | 完整论证架构，阶段推进 |
| RESTRUCTURE | 已有大纲或 PPT，顺序不合理 | 新结构与全部原始页的映射 |
| AUDIT | 需要检查逻辑，不希望改写 | Critical / Major / Minor 问题、位置、影响与修正建议 |

如果没有明确要求改写，RESTRUCTURE 与 AUDIT 存疑时默认审查，不修改已有内容。

## 安装与使用

在 macOS、Linux、Git Bash 或 WSL 中运行：

```bash
git clone https://github.com/peiyigu97-ops/ppt-logic-architect.git
cd ppt-logic-architect
./install/install.sh --target all --dry-run
./install/install.sh --target claude
./install/install.sh --target codex
```

或将完整的 `skills/ppt-logic-architect/` 手动复制到 Claude Code 的 `~/.claude/skills/` 或 Codex 的 `$CODEX_HOME/skills/`（默认 `~/.codex/skills/`）。保留同名文件夹及全部子目录，安装后新建会话。

详细安装说明（包括 Windows PowerShell）：[Claude Code](install/install-claude-code.md)、[Codex](install/install-codex.md)。

```text
使用 ppt-logic-architect 将 research 文件夹里的研究素材整理成汇报架构。
使用 ppt-logic-architect 重构这份 PPT 大纲，保留有用内容。
使用 ppt-logic-architect 的 AUDIT 模式检查论文答辩逻辑，不要改写。
```

Codex 也可显式用 `$ppt-logic-architect` 调用。Claude Code 的斜杠命令随版本而异，本仓库未验证。读取 PPTX 取决于宿主能否提取文本及备注；否则先提供已导出的 PDF 或大纲。

## 六阶段流程

| 阶段 | 阶段输出 |
| --- | --- |
| 01 素材梳理 | 来源登记、事实分类、听众与目标 |
| 02 中心论点 | 有范围的论点、方法选择、论证树 |
| 03 章节结构 | 章节主张、明确的前后推进关系 |
| 04 逐页结构 | 十一项页卡片、完整路径链表 |
| 05 逻辑审查 | 按严重性分类的问题及修正 |
| 06 最终交付 | 经用户批准的五个 Markdown 文件 |

每阶段结束会报告已完成、待补证（BLOCKING / CAN PROCEED）、需用户决定的问题和下一步，等待批准；你也可以明确要求批量推进、跳过已有成果或返回之前阶段。

v0.3.0 的四级路标采用 `一、→ 1 → 1) → a.`。每页逻辑地址（如 `三·2`）、章节位置条和承接词都要可见。章节开场承接上一个答案和下一个问题，结尾回归论点；审查不仅检查编号，也检查听众是否能够复述完整论证。

事实、数据、推论、假设、观点分别标注；来源 `S#`、证据 `E#`、主张 `C#`、缺口 `G#` 逐级追溯。不能用貌似合理的数据、引文或引用代替真实证据。

设计研究与工程模块会检查调研发现、需求、方案、可行性、样机、测试、迭代和验证之间是否真的建立了因果或支持关系。[方法选择指南](skills/ppt-logic-architect/references/method-selection.md) · [设计研究模块](skills/ppt-logic-architect/references/design-research-reasoning.md)。

## 演示案例

![从虚构技术案例中的台架功耗与精度结果推导出范围受限的结论](docs/media/research-example.svg)

*图示来自仓库内明确标注为虚构的教学案例，仅为说明论证方式，不是真实实验数据或 Agent 性能实测。*

- [技术研究汇报](skills/ppt-logic-architect/examples/research-presentation.md)：单次台架测试、八人试验如何限制结论范围。
- [工业设计评审](skills/ppt-logic-architect/examples/design-project-presentation.md)：研究发现如何落实成设计需求，以及哪些条件尚未验证。
- [中文路标示例](skills/ppt-logic-architect/examples/signposting-example-zh.md)：四级编号、承接语、逐页路径和听众测试。

## 交付成果

默认目录为 `./ppt-architecture/`，不会未经许可覆盖已有文件：

| 文件 | 用途 |
| --- | --- |
| [master-outline.md](skills/ppt-logic-architect/templates/master-outline.md) | 总纲、论点、章节与决策记录 |
| [logic-tree.md](skills/ppt-logic-architect/templates/logic-tree.md) | 论证树、证据与反驳 |
| [slide-by-slide.md](skills/ppt-logic-architect/templates/slide-by-slide.md) | 每页完整卡片与逻辑路径、旧页映射 |
| [evidence-matrix.md](skills/ppt-logic-architect/templates/evidence-matrix.md) | 来源、证据匹配、假设、缺口 |
| [logic-audit-report.md](skills/ppt-logic-architect/templates/logic-audit-report.md) | 分级问题与修正记录 |

通过第六阶段、用户明确要求后，可用 [visual-brief.md](skills/ppt-logic-architect/templates/visual-brief.md) 将已批准架构交给 [visual-explainer](https://github.com/nicobailon/visual-explainer)（nicobailon，MIT）绘制 HTML 幻灯片/图示。若未安装则停在 brief。要求保留原主张、编号、承接、证据与缺口，不允许新编事实。注意其 PPTX 导出为尽力转换，图示、SVG 与图注可能丢失；两者都不原地编辑 PPTX。集成依据 visual-explainer v0.16.0 文档，未完成端到端实测。

## 测试与边界

```bash
python scripts/validate.py
```

本地 v0.3.0 静态校验为 **125 项通过，0 项失败**。检查 Frontmatter、引用、模板、页卡片及路标。仓库另列有 [10 个行为测试场景](evals/test-cases.md) 和 [预期行为](evals/expected-behavior.md)，但没有真实 Agent 全量运行数据。静态通过不代表所有模型都会遵循规则。

Skill 可以追踪证据、暴露逻辑和数据缺口，却不能独立证明来源真实、数字准确或实验有效；不会直接生成幻灯片、视觉排版或演讲稿，AUDIT 模式也不会改写原稿。

[技能入口](skills/ppt-logic-architect/SKILL.md) · [更新日志](CHANGELOG.md) · [贡献指南](CONTRIBUTING.md) · [MIT 许可证](LICENSE)