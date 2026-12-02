---
name: poster-layout
description: "将锁定文案及视觉方案转为具有物理尺寸、统一网格、边距、间距和安全边界的海报构图，修复错位与留白。"
---

# Spatial composition / 排版导演
读取 poster copy、figure plan、art direction 和实际物理规格。先确定 margin、gutter、标题、页脚，给内容总高宽预算，再确定分栏。A2 横版参考 margin 10–14mm、gutter 8–12mm，正文20–24pt、标题36–40pt、区标题28–32pt、图字14–16pt（本课程推荐，其他场景按规定）。间距用基准 2mm 或 4mm 倍数，区块之间通常6–10mm、标题与正文2–4mm。按内容选择不同宽度/横竖结构；结果给最大视觉权重。不均分所有卡片；卡片高度由内容决定，空间分配优先图表可读性，再字号，再有意义留白。留白不是待填缺陷。只允许一个有真实作用的结论区域吸收余量，不得添废话。
排版以 mm/pt 为真实单位，用 CSS grid/flex auto/minmax/内在内容流；避免绝对定位正文；SVG图内部允许精确坐标。正文行距1.15–1.35，左对齐，统一基线；长标签预留单独列，图的绘图区与数值列隔开，不把文字强压进图。页眉、页脚不得遮挡。拥挤修复顺序：删冗余→重分配区域→简化图形/分组→变布局→用户允许时改变尺寸；不默认缩字号。要保留主证据。
输出 layout.json（mm canvas、safe margins、每个 block id/role/box、min font、fit、reading order、图表 bbox）。DOM 实测 getBoundingClientRect、scrollWidth/Height、SVG getBBox与viewBox、text rect/邻接元素碰撞、图注与图边界、页面尺寸和边距。注意正常父子包含不是重叠，背景/装饰可声明 intentional；检测同级重叠和文字与图线不合理交叉。测量后修复并重渲染。印刷 100% 检视图内字，整图缩略预览看视觉主次。失败保留 QA 证据，禁止宣称成品。

## v0.2.0 物理视觉语法
读取 visual-plan 和 ../poster-studio/references/visual-grammar.md。等价栏边界使用同样的 gutter、居中规则线/无线规则；A2 默认10mm gutter、0.35mm 线，仅作可调案例默认；不同边界必须记录语义理由。分隔线放在父网格栏隙，不吞掉某一栏的内容宽度。组内间距小于组间、组间小于章节间隔；A2 组内1–3mm、组间3–6mm是起点，按字体与内容校准。核对线中心、两边距离、上下端点、标题对齐与页脚间距。新增图必须重新核算空间，优先删掉其替代的文字，不得压缩字号或靠重叠填补。Results 仍占主视觉权重；不追求机械等高。

## 全版信息与空间联审
按 ../poster-studio/references/information-redundancy.md 检查跨栏重复、标题/图注/结论重复与新图解造成的重复；删减后重算空间，优先可读性和有目的留白，不填充无用内容。科学语境缺失则返回文案或图表修正。
