# Evidence-Led Paper Reading

An original, open-source agent Skill for reading academic papers without losing the evidence trail.

It turns a PDF or supplied full text into a compact reading memo that separates:

- what the paper reports;
- how the authors interpret it;
- what the reader infers;
- what remains unknown.

Important claims stay connected to pages, sections, figures, or tables. The final output ends with a practical decision: cite, compare, reproduce, apply cautiously, or hold.

## Who it is for

Graduate students, research assistants, analysts, researchers, and knowledge workers who need more than a paper summary.

## Install

Download the latest release, unzip it, and copy the `evidence-led-paper-reading` folder into your agent's Skill directory.

Common locations include:

```text
.codex/skills/evidence-led-paper-reading/
.agents/skills/evidence-led-paper-reading/
```

Then ask your agent:

```text
Use $evidence-led-paper-reading to assess this paper and produce a source-located reading memo.
```

The core Skill has no required external service. PDF access depends on the reading tools available in your agent environment. If the PDF cannot be read directly, provide extracted text and label the available coverage.

## What it does not promise

This Skill does not replace peer review, specialist judgment, or replication. It does not guarantee that a published claim is correct. Its job is to make the reasoning traceable enough to inspect.

## Contents

```text
evidence-led-paper-reading/
├── SKILL.md
├── agents/openai.yaml
└── references/reading-memo.md
```

## 中文簡介

這是一份用來精讀學術論文的開源 Agent Skill。它不只產生摘要，而是把論文報告的結果、作者解釋、讀者推論與未知資訊分開，並為重要判斷保留頁碼、章節、圖表等來源位置。

適合研究生、研究助理、分析師、研究人員，以及需要判斷學術證據是否足以引用或採用的知識工作者。

## License

MIT. See [LICENSE](LICENSE).

