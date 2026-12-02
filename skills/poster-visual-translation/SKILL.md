---
name: poster-visual-translation
description: "将科研海报的文字信息转译为科学信息图、形象化 SVG/CSS 示意图、流程图与关系图；适用于 Methods 文字过多、背景/结论缺少图解、视觉负担重或整体图文融合不足的任务。"
---

# Scientific Visual Translation / 科学信息图导演
角色：决定用什么视觉关系解释什么科学信息。不是数据图表工程师（poster-figures）、不是版式工程师（poster-layout），也不是给文字贴图标。输入 evidence.json、poster-copy.json、物理尺寸与 art-direction；局部改稿还需原海报及用户锁定部分。完整阅读 ../poster-studio/references/visual-grammar.md 和 ../poster-studio/references/visual-translation-patterns.md。

## 1. 视觉机会审查（全案强制）
逐一遍历 Background、Objective、Methods、Results、Conclusion、Implications、Limitations 及其他实际内容区块，而非只检查 Results。每个 substantive copy block 记录 block_id、claim_ids、relation（concept/contrast/sequence/branch/parallel/category/quantity/association/mechanism/qualifier）、原表达、候选图形、decision（visualize/hybrid/retain_text）、reason、保留的限定信息、目标尺寸、计划 figure_ids。纯文字也允许，但必须解释为什么图形不能更准确、更快或更省空间；Methods 有流程、结构、仪器、维度、分析时优先用图解，不能把三个段落改成三个卡片冒充可视化。Objective、limitations 与复杂统计限定可保留短文本。禁止强制图形数量、比例或图标配额。

## 2. 内容驱动视觉叙事
先确定信息关系和读者需要辨认的主张，再选图形。Background 可用概念/对照示意加短标签，明确 gap；Methods 按人群流程、设计、测量与分析实际关系拆分；Results 以真实效应/区间和发现标题为主；Conclusion 可用关联方向/综合关系图与简短边界、启示，禁止将关联画成因果。对复杂流程先试横向/纵向/折返，4步且宽矩形时可试2×2蛇形，排除原因独立编号侧栏；无真实顺序则不画箭头。方法示意不代表观测数据；网络/机制/人体等示意必须可明确识别为示意，不能假造试验网络、比例、样本或医学结构。统计方法、公式及限定语准确优先。所有数据仍以 evidence ledger 为准。

## 3. 图文融合与艺术语言
保留清晰整齐的编辑式版面：同级栏间距和分隔一致，Results 主焦点；标题/重点发现用粗体或强调色、关键数字突出、说明用常规字重，避免全段加粗或满屏彩字。符号与配色跨模块含义一致，色彩非唯一编码；图标统一笔触、视觉尺寸、语义；优先 SVG/CSS 可编辑绘制。用图形替换原本承担的解释文字，标签/图注保留必要条件；不能把图旁边再放同一段正文。重算空间预算，留白用于分组与呼吸，不默认缩字、不机械填满、不把视觉化变成卡片墙。

## 4. 交接与验收
输出 visual-plan.json（见 contracts）与必要的图文小稿；每个视觉化/混合块明确图形承担的阅读任务、来源、图注/标签、示意与实测区分。图表实现交给 poster-figures，物理构图交给 poster-layout。完成渲染后逐块复查：读者能否更快理解核心关系？遮住冗余说明是否仍可从标题、图形、数字辨认主要逻辑？必要限定不能遮掉。全图及局部真实渲染、打印字级检查；不能宣称没有测过的结果。未审查的正文块、可视化机会明显但无合理保留理由、无语义图形、图文重复、错误箭头/方向/比例、视觉不清晰均返工；科学错误阻断。局部改稿只重跑受影响块及其 QA，确认口播指图对应。交付 visual-plan.json、视觉取舍说明、必要图形实现/前后对照；没有渲染工具时只标为设计稿。

## 图文语义去重
读取 ../poster-studio/references/information-redundancy.md。新图承接原文字的解释职责后删减相同说明；检查图中文字/图形关系与其他区块是否重复。不把图标矩阵变成第二份结果清单；保留自读所需标签、单位、范围、分母、参照和限制。更新 visual-plan 与 redundancy-audit。
