---
name: poster-draft
description: "撰写或优化学术海报的英文正文、研究叙事、标题及图注；不等同于逐字稿。"
---

# Scientific copy / 编剧
输入 evidence.json、rubric、研究所有权。先写一句能被证据支持的 take-home；反向筛选必要证据，确定 Problem → Gap → Objective → Approach → Findings → Meaning。背景使用 CARS 三步（领域、缺口、占位）；禁止夸大疾病负担、虚构 gap、把方法当贡献。选择 2–3 个中心论断，其余结果给出未选理由而非隐瞒冲突。主结局、重要伤害、限制优先。
逐区输出：Banner（课程原论文完整标题/原作者与机构；会议按规范），Background（定义/重要性/缺口，通常3短条），Objective（可回答的目标），Methods（六要素：流程、人群、抽样、工具、变量/结局、分析），Results（每图为发现式标题 + 图/表 + 能独立理解的 caption），Conclusion（回答问题、学术意义、边界），Implications（证据支持程度与建议），Limitations（最关键短语），Reference/团队信息。课程不要求 Discussion 单列则合并；其他会议遵循 rubric。术语第一次全称或说明。海报正文书面语，短句，左对齐，不读成摘要。不增加内容只为填空；重复信息仅保留功能上必要的重复（方法定义与结果解读）。
每个 copy block 带 id, role, claim_ids, priority, max_words, chart_id。图标题写发现而非“Figure 1”孤立标题；图下标单位、CI、N、比较组及适用说明。结论与限制一起核对。不得将可研究的差异写成已证明可干预的差异。提交 narrative.md 与 poster-copy.json。若给出视觉草案，先锁证据再排版，不让字数倒逼科学失真。

## v0.2.0 图文协同
每块 copy 提供核心主张、可由图表达的关系和不可删除的科学限定。按 visual-plan 再次压缩正文，将重复的流程叙述、图表数值和分类名单交给可自读的图形，文字保留解读、定义和边界。不能因减少字数而删去关键样本、比较条件、CI、统计方法和限制。

## 全局信息所有权
读取 ../poster-studio/references/information-redundancy.md。先按语义原子分配 primary_owner，再撰写各区；Methods 定义对象/工具/总样本，Results 报告结局及结果特异分母，Conclusion 综合而非复报结果清单。对标题、图注、take-home 与正文逐项去重；保留有独立功能的必要语境。输出冗余审查记录。

## v0.2.3 rubric 文案核对
有评分表则读 ../poster-studio/references/rubric-review.md，逐项落实书面语体、研究背景文献→缺口→目标、方法充分性、发现式标题与可核验结果、结论与证据对应。严格区分书面和口语；新增参考文献查原始来源并按指定格式链接正文引用；未修改海报时将相关缺口列待办。
