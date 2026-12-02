# Poster Studio Next — Visual Grammar v0.2.0
Source: iterative poster design review. Normative for production; A2 values are adjustable defaults.

## 1. Layout: consistent boundaries and semantic spacing
- Equivalent column boundaries must have equivalent gutters and rules. A2 trial used 10 mm gutters, one 0.35 mm rule centered in each (5 mm from either edge). If one boundary differs, document its semantic reason before rendering; otherwise use both or neither. Draw gutter rules at parent grid level, not as padding inside one column. Measure line x and y and corresponding content edges.
- Proximity: same-group elements separated by 1–3 mm; adjacent subgroups 3–6 mm with whitespace or a low-contrast rule, not both by default. Section boundaries need stronger separation than subgroup boundaries. These values are case defaults, not universal thresholds. Visually inspect the hierarchy at fit-to-page size.
- Maintain a spacing budget (header, body, footer, each subsection). Do not gain room by shrinking below the course type scale or allowing content to touch the footer. If an icon makes a block larger, remove redundant prose or reallocate physical space before retrying.
- Use symmetry of visual grammar, not identical column widths: results still receive the largest area. Don't force all columns to end with content at the same height or fill gaps with duplicated text.

## 2. Figures: choose graphics by semantic relationship
- Background: express a real concept or contrast with a purposeful schematic/pictogram and short text (e.g., therapeutic promise vs safety concern); explicitly label the gap. Avoid invented data, invented mechanisms, or merely decorative pictures.
- Methods: split distinct concepts into independent groups: study population/flow, instruments and outcome, measured domains, statistical analysis. A numeric scale illustration must label endpoints/direction; do not place a value marker without evidence. For categories use distinct, consistently styled symbols with text. For multiple statistical approaches, use neutral grouping rather than imply a mandatory sequence unless the source establishes it.
- Participant flow: select vertical, horizontal, or serpentine according to the shape of the allocated rectangle. For 4 steps in a wide block, try a 2x2 serpentine (top left → top right → bottom right → bottom left). Align arrow endpoints to the actual node centers and boundary. Use numbered transitions that uniquely correspond to exclusions in a side rail when direct side branches would cross or crowd the graph. Each node must contain its own label; final analyzed sample is highlighted. Validate N before − excluded = N after for each step; inspect arrowheads at actual print scale. Do not treat quota adjustment as ordinary nonresponse.
- Conclusion: convert long bullet lists into a directional association summary where applicable. Encode sign redundantly with +/−, labels, and color. For observational data use no causal connectors; clearly label that direction does not quantify strength or establish causality. Keep age/region variability separate if signs vary. Retain limitations and implications; do not suggest an intervention is proven when only associated factors were observed.
- Results: graphical translation of reported estimates is acceptable if units, reference groups, endpoints and CI remain exact. Group incompatible units in separate axes. Do not force graphics where text is clearer.

## 3. QA: blocking checks and regression
- Reject asymmetric equivalent rules, confusing methods grouping, unreadable figure labels, ambiguous flow order, detached exclusion reasons, missing directional legend, or causal encoding unsupported by study design.
- Programmatic gates: one page, declared mm canvas, measured DOM overflow/overlap, SVG bounds, accessible textual labels, figure evidence checks, physical font sizes with numerical rounding tolerance. Audit all figures and subsections, including nested labels; do not claim global collision coverage from marked-box detection.
- Visual gates: inspect full canvas plus edited section crops, check all arrowheads, alignment, small type, color and actual print size. Keep failed render results and fixes. An independent visual/author review remains separate.
- Regression example: verify gutter consistency, flow and exclusions, domain grouping, scale endpoints, preserved estimates, and no unsupported causal arrows.

## Sources and scope
- Erren & Bourne (2007), Ten Simple Rules for a Good Poster Presentation, https://doi.org/10.1371/journal.pcbi.0030102
- UC Berkeley, Poster Design, https://guides.lib.berkeley.edu/posters/design
- NIH, Creating a Scientific Poster, https://www.training.nih.gov/creating-a-scientific-poster/
- CDC Clear Communication Index, https://www.cdc.gov/ccindex/tool/page-4.html
- Nielsen Norman Group, Proximity and Similarity, https://www.nngroup.com/articles/gestalt-proximity/ ; https://www.nngroup.com/articles/gestalt-similarity/
- Illustrative layout defaults; physical values above are local design decisions rather than universally validated standards.
