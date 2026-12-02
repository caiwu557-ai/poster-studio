---
name: poster-studio
description: "学术海报和口头汇报总入口；从论文、既有海报、课件或逐字稿制作、重构、审查或调整成品时使用。"
---

# Poster Studio Next / 总导演
目标：一张独立可阅读的科学论证 + 一份可自然讲述的配套逐字稿。海报不是缩小的论文，也不是 UI 卡片墙。口播不是朗读海报。
## 路由
读取用户资料及已有反馈，不问已知信息。识别任务：新论文转海报、既有海报审稿、口播专修、局部构图、全案。确定作品所有权（自己的研究/解读他人论文/研究提案）、场景、时长、语言、物理尺寸/方向、课程或会议要求、输出格式。若缺少非关键项，使用可见假设（默认 A2 横版、英文、5分钟仅适用于一般任务）；正式会议规格缺失只出 REVIEW。课程明确要求2分钟优先。
- 全案：主流程本 skill；按阶段读取 poster-evidence → poster-draft → poster-direction → poster-visual-translation → poster-layout + poster-figures → poster-render → poster-qa。口播走 poster-talk，可与布局并行但使用同一事实账本。只读取当前阶段所需 skill；不可跳过阻断关。
- 单项：证据核查/文案/口播/艺术指导/科学视觉转译/排版/图表/渲染/验收，直接调用对应 skill；只重跑受改动影响的下游，不重做全部。
- 入口自动执行用户已明确授权的制作任务，非必要不要求再发送提示词。未授权的发布、覆盖、安装依赖不执行。仅私有新文件，不将私人材料打进插件。
## 状态机与交接
BRIEF → EVIDENCE_LOCK → NARRATIVE_LOCK → DIRECTION → VISUAL_PLAN → LAYOUT → RENDER → QA → REVIEW_READY → AUTHOR_APPROVED（只在真实作者/用户明确批准后）。科学缺失 BLOCKED_SCIENCE，渲染不可用 BLOCKED_RENDER，视觉不合格 REVISE_LAYOUT；不得用一个综合分掩盖 P0。每阶段交付 machine-readable JSON 或 markdown；参见 references/contracts.md。
全案输出：原文索引及证据账本、科学故事、poster copy、至少两个有真实结构区别的构图候选（按需求）、选定方案、visual-plan.json、可编辑 HTML/SVG、指定的 PDF/PNG、逐字稿（带时间及指图）、QA 报告。文案必须与读者海报分离，内部 claim IDs/QA 注释只在 sidecar。先完成一份可交付主结果再结束；不强制调用无关模块。技术无法执行时仍交付可核查草案而不是假称成品。
权威要求优先级：研究伦理及来源事实 > 用户指定会议/课程规范 > 用户审美反馈 > 通用设计默认值。冲突明确说明。参照 references/course-profile.md、references/theory.md、references/legacy-migration.md、references/regression.md。

## v0.2.0 视觉转译关
全案和涉及正文构图的改稿必须完成 `/poster-visual-translation` 的逐块机会审查，在 LAYOUT 前锁定 visual-plan.json；仅口播任务不强制制图。视觉方案与空间冲突时返回视觉转译/文案进行删减，不把流程退化为缩字。完整海报交付必须检查 visual-plan 与最终渲染是否对应；无机会审查不得标视觉 PASS。适用规则见 references/visual-grammar.md 与 references/visual-translation-patterns.md。

## v0.2.1 全局信息冗余关
全案、既有海报审查、口播专修均按适用媒介读取 references/information-redundancy.md。NARRATIVE_LOCK 前确定信息所有权，VISUAL_PLAN/LAYOUT 后检查图文重复，最终 QA 核对实际成品；强制交付 redundancy-audit.json 或等价表。无理由重复 REVISE_REDUNDANCY，回到文案/视觉/图表或口播责任模块；必要语境与科学限定不得删除。

## 口播交付门禁
口播专修或全案有演讲需求时必须走 poster-talk 的口读预算、身份与开场设计、跨媒介去重、指图复核及 rehearsal status。读取 references/oral-performance.md；开场不匹配场景、估计超时或用户反馈超时未修复时 REVISE_TALK。未试讲只可标 ESTIMATED，不可称时长验收通过。

## v0.2.2 口播质量门禁
凡涉及演讲文案，读取 references/audience-opening.md；落实 first-substantive-sentence、audience knowledge、interpretive increment、caveat triage、opening/closing contract、实测校准。单纯改口播不强制重新渲染海报；锁定当前海报图号与原文事实。缺失/违反门禁回到 poster-talk / REVISE_TALK；必要科学边界优先。

## v0.2.3 评分表优先关
用户提供课程/会议 rubric 时读取 references/rubric-review.md，BRIEF 锁定实际要求、权重及独立汇报/问答时限；NARRATIVE_LOCK 前映射每个 criterion 到责任媒介，QA 回读实际文件并产出 rubric-audit.json 或等价矩阵。未解决的实质问题 REVISE_RUBRIC，转责任模块；部分修订不宣称全案达标。严格区分书面、口语、现场、问答和提交规范；不将未观察的现场表现判 PASS。
