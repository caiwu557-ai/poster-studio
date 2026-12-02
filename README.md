# Poster Studio Next

Evidence-first scientific poster and presentation agent skills. / 面向科学海报和学术汇报的模块化 Agent Skills。

Version **0.2.3** · MIT · skills-only package, not a standalone rendering application.

## Workflow

Evidence → Narrative → Art direction → Visual translation → Layout and figures → Render → QA. Oral presentations use the same evidence ledger and final figure references.

## Modules

- [poster-direction](skills/poster-direction/SKILL.md) — 学术海报美术指导、参考图研究、视觉定位与分镜构图候选；解决难看、模板化、阅读动线不清的问题。
- [poster-draft](skills/poster-draft/SKILL.md) — 撰写或优化学术海报的英文正文、研究叙事、标题及图注；不等同于逐字稿。
- [poster-evidence](skills/poster-evidence/SKILL.md) — 从原论文核查、抽取研究证据、校验图表或厘清科学主张；任何正式海报或逐字稿制作的证据关。
- [poster-figures](skills/poster-figures/SKILL.md) — 把可核验研究数据转为科学图表、研究流程、示意图及标注；适合森林图、RCT、诊断、综述等。
- [poster-layout](skills/poster-layout/SKILL.md) — 将锁定文案及视觉方案转为具有物理尺寸、统一网格、边距、间距和安全边界的海报构图，修复错位与留白。
- [poster-qa](skills/poster-qa/SKILL.md) — 对学术海报、逐字稿和生成流程进行科学、文案、构图、图表及工程对抗性审查；发现错误并返回必要环节。
- [poster-render](skills/poster-render/SKILL.md) — 将海报构图、图表和文案制作成可编辑HTML/SVG及印刷PDF、PNG并运行可复核技术预检。
- [poster-studio](skills/poster-studio/SKILL.md) — 学术海报和口头汇报总入口；从论文、既有海报、课件或逐字稿制作、重构、审查或调整成品时使用。
- [poster-talk](skills/poster-talk/SKILL.md) — 根据论文或海报写作、修改2分钟、5分钟等学术英文poster presentation逐字稿，检查节奏、开头、过渡、指图与答辩。
- [poster-visual-translation](skills/poster-visual-translation/SKILL.md) — 将科研海报的文字信息转译为科学信息图、形象化 SVG/CSS 示意图、流程图与关系图；适用于 Methods 文字过多、背景/结论缺少图解、视觉负担重或整体图文融合不足的任务。

## Usage / 使用

Use [poster-studio](skills/poster-studio/SKILL.md) as the entry point in a compatible agent environment. Supply the full paper, venue, poster size, audience, duration and presenter role. For talk-only work use [poster-talk](skills/poster-talk/SKILL.md).

Example: “Create an English A2 poster and a five-minute presentation from this paper. I am presenting the authors’ work. Deliver editable HTML, PDF and QA.”

Optional rendering preflight requires Python, Playwright, Chromium and PyMuPDF. It checks a limited technical subset, not scientific validity or independent visual approval. See the [render skill](skills/poster-render/SKILL.md) for requirements.

## Getting started and version history

- [Getting started / 使用指南](GETTING_STARTED.md)
- [Changelog](CHANGELOG.md)
- [v0.2.3 release notes](docs/releases/v0.2.3.md)
- [v0.2.2 release notes](docs/releases/v0.2.2.md)

## Validation and limitations

The [regression specification](skills/poster-studio/references/regression.md) contains 62 criteria, not 62 independently passed tests. Actual source review, rendered visual inspection and rehearsal remain necessary. No private papers, submissions or original poster assets are included. Third-party references remain attributed.

## License

[MIT](LICENSE).
