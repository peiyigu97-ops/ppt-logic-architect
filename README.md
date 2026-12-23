# PPT Logic Architect

**Build the argument before building the presentation.**

An open-source Agent Skill for Claude Code and OpenAI Codex that turns source material into an evidence-traceable presentation architecture, or reviews the logic of a deck you already have. Designed for research, design projects, engineering reports, portfolios and thesis defenses.

[中文说明](README.zh-CN.md) · [Quick start](#quick-start) · [Worked examples](#worked-examples) · [Testing](#testing) · [License](LICENSE)

`v0.3.0` · MIT · Plain Markdown skill · 3 modes · 6-phase workflow

![Six-phase evidence-to-architecture workflow, with human approval between phases](docs/media/workflow.svg)

> **This is not a slide generator.** It specifies what the audience needs to understand, why each slide exists, and how the claims trace back to evidence. It does not render slides or edit PPTX files in place.

## A better starting point for slides

A beautiful layout cannot repair a topic masquerading as a thesis, an argument that skips a step, or a conclusion that goes beyond its data. This skill makes those failures visible **before** visual production.

| Design problem | What the skill produces |
| --- | --- |
| Notes, research and results lack a story | Central thesis, argument tree and ordered sections |
| A deck follows the author's notes instead of the audience's questions | Explicit section progression and a reason for each slide |
| Claims lack supporting evidence | Source IDs, claim–evidence mapping, confidence and recorded gaps |
| Slides repeat or disconnect | Logic audit, severity-rated findings and old-to-new mapping when restructuring |
| A complex argument is hard to follow aloud | Four-level hierarchy, slide addresses, trackers and named transitions |

## Choose a mode

| Mode | Input | Output |
| --- | --- | --- |
| **CREATE** | Raw material, no deck | Full architecture, built phase by phase |
| **RESTRUCTURE** | Existing deck or outline | Revised structure with a mapping of every original slide |
| **AUDIT** | Existing deck or outline | Findings with severity, location, impact and fix direction; no rewriting |

If the request is ambiguous between auditing and rewriting, the skill defaults to **AUDIT**, which changes nothing.

## Quick start

Clone the repository and install the single Markdown skill folder. On macOS, Linux, Git Bash or WSL:

```bash
git clone https://github.com/peiyigu97-ops/ppt-logic-architect.git
cd ppt-logic-architect
./install/install.sh --target all --dry-run
./install/install.sh --target claude    # Claude Code
./install/install.sh --target codex     # Codex
```

Or copy the `skills/ppt-logic-architect/` folder manually into your agent's skills directory; preserve its complete contents and exact folder name.

| Agent | User-level skill directory | Setup details |
| --- | --- | --- |
| Claude Code | `~/.claude/skills/` (or `$CLAUDE_CONFIG_DIR/skills/`) | [Installation guide](install/install-claude-code.md) |
| Codex | `$CODEX_HOME/skills/` (default `~/.codex/skills/`) | [Installation guide](install/install-codex.md) |

The guides include PowerShell copy commands for Windows, update/uninstall instructions, and which discovery paths and invocation methods have been verified. Start a fresh agent session after installing. The skill itself uses plain Markdown and has no package dependencies.

Example requests:

```text
Use ppt-logic-architect to build a presentation structure from my notes in ./research/.

Use ppt-logic-architect to restructure my existing deck outline.
Keep useful material and map every original slide.

Use ppt-logic-architect to AUDIT the logic of my thesis-defense outline.
Do not rewrite it.
```

In Codex you can also invoke `$ppt-logic-architect` explicitly. Claude Code slash-command discovery depends on version and has not been verified for this skill. Reading a PPTX directly requires the host agent to be able to extract its text/notes; otherwise export an outline or PDF first.

## How it works

Each phase produces an explicit result and an approval gate: what was achieved, what remains unresolved (BLOCKING / CAN PROCEED), up to three decisions with recommended defaults, and the next step. The skill waits for approval unless you explicitly ask to group phases. You can skip completed phases or revisit a previous decision.

| Phase | Deliverable |
| --- | --- |
| 01 · Intake & diagnosis | Source register, classified statements, audience and brief |
| 02 · Thesis & argument | Scoped thesis, method choice, argument tree |
| 03 · Section architecture | Ordered section claims, each connected to the next |
| 04 · Slide architecture | Eleven-field slide cards and a complete path chain |
| 05 · Logic audit | Critical / Major / Minor findings and their resolution |
| 06 · Delivery | Five Markdown documents, after approval |

### One visible argument

Every slide receives an assertion headline, an evidence reference and confidence, a reason for inclusion, a named relationship to its preceding slide, a transition to its successor, and suggested visual form. The full eleven-field specification also carries the hierarchy label and signposts.

The v0.3.0 signposting system defines four levels: `I. → 1 → 1) → a.` in English and `一、→ 1 → 1) → a.` in Chinese. Every slide has a logical address such as `III·2`, a section tracker and a connector label (because, therefore, however, answers…). Section openers relay the previous answer into the next question; the closing recap returns to the thesis. The audit checks the path, rather than treating numbering as evidence that the argument is valid.

### Evidence discipline

- Distinguishes facts, data, inferences, assumptions and opinions.
- Records sources as `S#`, evidence as `E#`, claims as `C#`, and unresolved gaps as `G#`.
- Labels evidence status and confidence according to the supported claim's actual scope.
- Never invents measurements, sources, quotes or citations. A gap stays a gap.
- For design and engineering, checks the chain from research findings and requirements through concepts, feasibility, prototypes, testing, iteration and validation.

Frameworks are selected by the presentation's purpose and audience: Pyramid Principle, SCQA, Assertion–Evidence, MECE (only for genuine partitions), Evidence-Based Reasoning and Logic Audit. See the [method-selection guide](skills/ppt-logic-architect/references/method-selection.md) and [design research module](skills/ppt-logic-architect/references/design-research-reasoning.md).

## Worked examples

![A worked research demonstration: fixed versus adaptive power, three accuracy conditions against the acceptance threshold, and a scoped conclusion](docs/media/research-example.svg)

*Illustrative visualization derived from the repository's fictional research example; these numbers are teaching data, not real experimental results or evidence of measured skill performance.*

| Example | What to explore |
| --- | --- |
| [Technical progress review](skills/ppt-logic-architect/examples/research-presentation.md) | A single energy trace and an eight-person pilot support a limited conclusion, not a universal claim. |
| [Industrial design jury review](skills/ppt-logic-architect/examples/design-project-presentation.md) | Trace a design requirement to evidence, separate student judgment from measurement, and keep untested conditions explicit. |
| [Chinese signposting walkthrough](skills/ppt-logic-architect/examples/signposting-example-zh.md) | Section numbers, slide addresses, trackers, connector labels, relay lines and a listener test. |

These are complete, manually authored fictional walkthroughs of the skill's intended output. No real study results or live-agent benchmark are asserted.

## What you receive

After Phase 6 approval, deliverables default to `./ppt-architecture/`. Existing files are not overwritten without asking.

| File | Role |
| --- | --- |
| [master-outline.md](skills/ppt-logic-architect/templates/master-outline.md) | Brief, thesis, selected methods, sections, signpost outline and decisions |
| [logic-tree.md](skills/ppt-logic-architect/templates/logic-tree.md) | Claims, evidence, warrants and objections |
| [slide-by-slide.md](skills/ppt-logic-architect/templates/slide-by-slide.md) | Complete slide cards, path chain and restructuring map |
| [evidence-matrix.md](skills/ppt-logic-architect/templates/evidence-matrix.md) | Source register, traceability, assumptions and gaps |
| [logic-audit-report.md](skills/ppt-logic-architect/templates/logic-audit-report.md) | Findings classified by severity and documented fixes |

### Pair it with visual-explainer (optional)

After Phase 6 is approved and you explicitly request visuals, the skill may write a [visual-brief.md](skills/ppt-logic-architect/templates/visual-brief.md) and hand it to [visual-explainer](https://github.com/nicobailon/visual-explainer) (MIT, by nicobailon). The brief preserves claims and headlines verbatim, visible signposts, confidence labels and evidence gaps. It requires a fidelity check against the architecture.

Without the companion installed, the workflow stops at the brief. The HTML deck is the intended visual output. Its best-effort PPTX export may omit SVG, figures and captions, and neither skill edits an existing PPTX in place. The hand-off was checked against visual-explainer v0.16.0 documentation, not run end to end. See [visual hand-off rules](skills/ppt-logic-architect/references/visual-handoff.md) and the installation guides.

## Testing

```bash
python scripts/validate.py
```

The local v0.3.0 checkout was statically validated: **125 checks passed, 0 failed**. The validator checks frontmatter, expected references, templates, example card fields and signposting structure.

Ten behavioral scenarios are specified in [evals/test-cases.md](evals/test-cases.md), with expected behavior in [evals/expected-behavior.md](evals/expected-behavior.md). They cover claim overreach, restructuring, design reasoning, gaps, approval discipline, visual hand-off and broken logic paths. These are authored scenarios, **not completed live-agent tests**. Static validation does not establish agent behavior or compatibility with every host version.

## Limitations

- An agent's ability to read files and follow a multi-phase instruction set affects the quality of its output.
- Evidence traceability is not independent fact verification. The skill cannot establish that a source is genuine or a measurement correct.
- It does not generate or design slides itself, write speaker scripts, or rewrite decks in AUDIT mode.
- The optional visual hand-off has not been tested end to end; see its integration limitations above.

## Repository

The [skill entry point](skills/ppt-logic-architect/SKILL.md) selects references on demand. Its adjacent folders contain [methodology references](skills/ppt-logic-architect/references), [output templates](skills/ppt-logic-architect/templates) and [worked examples](skills/ppt-logic-architect/examples). See [CHANGELOG.md](CHANGELOG.md) for version history and [CONTRIBUTING.md](CONTRIBUTING.md) to add a method or evaluation.

Created and maintained by [Peiyi Gu](https://github.com/peiyigu97-ops). Licensed under [MIT](LICENSE).