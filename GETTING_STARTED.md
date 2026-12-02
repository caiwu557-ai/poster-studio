# Getting started / 使用指南

## 1. Obtain the source

```sh
git clone https://github.com/caiwu557-ai/poster-studio.git
```

Use the package in an agent environment that supports Agent Skills and can read the repository. Start with `skills/poster-studio/SKILL.md`. If your environment supports loading local plugins, follow its own installation procedure and select the repository root. Alternatively, make the **whole skills directory** available to the agent through its supported local-skill mechanism. Keep all sibling skill directories and relative references together. Do not copy just the entry-point file. Exact installation steps depend on the host; no universal install command is assumed.

## 2. Provide a brief

- Full source paper, including supplements when necessary.
- Presenter role (original author, reviewer, or proposal author).
- Audience, venue rubric, poster dimensions, language, and talk duration.
- Requested artifacts and any approved visual reference.

Example prompt:

> Read the Poster Studio Next entry skill. Produce an English A2 landscape academic poster and a five-minute presentation from the attached paper. I am presenting someone else's research. Use evidence-locked figures and an audience-centered opening. Deliver editable HTML, single-page PDF, PNG, the spoken script, and QA. Mark any unverified facts or render checks explicitly.

For talk-only work, read `skills/poster-talk/SKILL.md`. For an existing poster, specify the exact source and changes; preserve approved content and design outside the affected areas.

## 3. Review the deliverables

Check the evidence ledger, visual plan, redundancy audit, actual rendered page, figure references, and oral timing. Do not confuse estimated timing with a live rehearsal. Treat essential scientific discrepancies as blockers.

## 4. Optional technical preflight

Use an environment with Python, Playwright, a compatible Chromium installation, and PyMuPDF already available. See [poster-render](skills/poster-render/SKILL.md) and its [script](skills/poster-render/scripts/preflight.py). Do not install dependencies or overwrite user files without authorization. This technical check does not validate scientific claims, graphic aesthetics, or actual delivery time.

## 5. Privacy

Keep source papers, course documents, personal details, rehearsal transcripts, and generated deliverables out of public commits unless their disclosure and licensing are explicitly authorized.
