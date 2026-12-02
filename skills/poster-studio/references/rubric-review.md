# Rubric-driven review / 评分标准驱动验收

## 1. Lock the actual requirements
当用户提供评分表、课程说明、会议规则或评审标准，先读取原文及表格/页图（必要时识别合并表头、分项权重、附注、时间与提交要求）。以原文术语、编号、权重、适用范围、来源定位建立 rubric-audit；不能用通用模板覆盖实际规则，也不能将缺失的评分尺度自行补成正式标准。存在冲突时记录并保留原文；无明确权重则不编造。硬性要求与建议/偏好分开。涉及个人或内部资料时仅在私有任务 sidecar 中保存，通用 Skill 不打包原件、个人名单或真实试讲记录。

## 2. Map criteria to evidence and responsible artifact
逐项把 rubric 映射到 poster visual / poster written content / talk spoken content / live delivery / Q&A / submission compliance（可多选）；不同媒介职责分别判断，不能因逐字稿已写而宣称海报项通过，也不能因脚本流畅而宣称眼神或答辩通过。权重仅决定在科学与硬限制满足后的修改优先级，不以综合分掩盖科学错误。审稿同时核对最新实际成品、原始证据、用户认可部分及实际时限。每项记录 present evidence、gap、severity、repair、retest、status；现场表现没有录像、真实观察或用户报告时 NOT_TESTED，只有自评可标 ESTIMATED，不能编造评委分数。权重/换算只在给定评分体系允许时计算；绝不把同一 criterion 跨媒介重复累计。

## 3. Evidence-first scoring improvements
- Background/literature: 如要求有效文献综述，提取一项或多项真实、与研究问题直接相连的前人工作（人群/问题/发现→尚存缺口→目标），核查原始来源和必要引用，不能凭空宣称“此前从未研究”。口播新增的文献证据要有独立非口读来源说明；如果海报需要该引用而尚未修改海报，明确列为待同步，不把口播修复视为海报已通过。
- Methods: 按设计核对最能解释结果可信度的要素，例如研究类型、对象与抽样/招募、结局定义或测量工具、核心变量与统计分析。利用已存在图形和短句压缩；术语不代替理解，不机械补齐无关细节，不声称超出抽样支持的代表性。
- Results: 发现→可核验数值及参照/单位/必要不确定性→研究特有的含义与认知增量。复杂图首次出现时，仅在有助于受众正确阅读的情况下用一句说明图点/区间/零线/参照，不重复后续同型图，不讲常识。讨论作者提出的解释时明确其为可能解释而非已检验机制；结论与结果对应、必要限制保留，不把关联说成因果。
- Academic written versus spoken: 分别验收两种语体；保留用户认可的互动开头及口语节奏，不为了评分机械改成论文腔。逐字稿与读者海报分工，所有新增内容做全局去重与真实证据核查。

## 4. Time and live performance
读清 talk duration、Q&A duration、question count、提交物及格式，分开预算；按最近可信实测语速反算口读词数，新增证据优先等量替换；保留必要停顿和安全余量。用 clean-script 和 delivery map 分离口读与舞台提示，真实试讲才可 MEASURED_PASS；评分项需要眼神/肢体/指图/语法流畅时给可观察训练动作，而非在正文塞入表演说明。按问答时段建立独立 Q&A：设计原因、统计解释、结果局限/意义等，答案简洁、准确、有礼；不计入口播字数，未实际问答不得给现场通过。按用户任务范围输出；不擅自重渲染已锁定海报或覆盖既有稿件，未改的对应问题列待办。根据实际提交要求提示引用格式、题名引用、作者机构、AI 声明及文件清单；不要凭空声明合规。

## 5. Required handoff
rubric-audit.json or equivalent table: source locator, scale, total/weight units, requirements, criteria[{id,original_label,weight,artifact_scope,hard_requirement,observed_evidence,gap,priority,repair,retest,status}], timing{talk_limit_s,qa_limit_s,target_s,planned_s,rehearsal_status}, artifact_versions, unverified[], submission_checks[]. Status PASS/FAIL/NOT_TESTED/NOT_APPLICABLE (reason required). If revision addresses only talk, preserve other artifact issues explicitly; do not declare full rubric compliance. Missing source or unobserved live criteria remain NOT_TESTED. Route unresolved material defects to REVISE_RUBRIC and responsible module; format-only omissions do not automatically become scientific P0.
