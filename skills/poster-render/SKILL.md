---
name: poster-render
description: "将海报构图、图表和文案制作成可编辑HTML/SVG及印刷PDF、PNG并运行可复核技术预检。"
---

# Render and technical production
执行环境有浏览器/代码时，创建新工作目录，使用离线 self-contained HTML/CSS/SVG，@page size 明确 mm margin:0，print-color-adjust:exact；不依赖外部字体网络，等待字体加载。使用可用浏览器导出 PDF（prefer_css_page_size=True, print_background=True）；PNG 从最终 PDF 导出指定 PPI，核查物理尺寸与 DPI 元数据。无浏览器/库时先探测，不自动安装；输出可编辑草稿，说明不能实测。可用同目录 scripts/preflight.py（Python playwright + PyMuPDF，需已有依赖；只运行在已授权文件和新目录）。
必须真实运行 DOM 检查及 PDF 页数、尺寸、文本层、缺字符、最低字号、重要文字存在、视觉整图与100%局部检查。脚本只检测可测的子集，不替代科学或视觉审查；PDF 位图中文字需另审。避免输出多页、超页、裁切、脚注丢失。任何红灯修复后重新导出，不发布失败版本为最终成品。交付 HTML、PDF、PNG（按用户指定），source/QA sidecar 与 render receipt。不要覆盖用户源文件，不把内部哈希、claim id、draft、许可待审等泄漏进读者画布；正式参考文献、必要归因、AI披露不属于编辑痕迹。

## v0.2.0 可视化预检
按 visual-plan 给真实图形、子组、图注、标签稳定 ID 和 data-check 标记；给同级区块容器 data-siblings。检查分隔线居中、重复边界一致、箭头端点、文本与线交叉、图形实际印刷尺度、阅读动线；现有 preflight.py 仍仅覆盖已标记 DOM、未变换 SVG 文字边界等技术子集，这些新增视觉项目须单独实测或标 NOT_TESTED。保存整图及 Methods/Background/Conclusion 局部渲染；更新指图提示。
