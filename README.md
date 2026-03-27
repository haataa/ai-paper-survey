# AI Paper Survey

Structured, multi-phase paper survey workflow for AI research in Claude Code / OpenClaw.

> Stop drowning in arxiv feeds. This skill reads your research interests, searches across multiple dimensions, classifies papers by innovation tier, runs impact analysis, and delivers a structured Markdown report.

## Features

- **Keyword-driven** — reads your research interests from a local keywords file, or asks interactively
- **Multi-angle search** — semantic, keyword, and contrast queries run in parallel via alphaXiv MCP
- **3-tier classification** — Essence (redefines the problem) > Engineering (optimizes) > Patch (fixes symptoms)
- **Deep reading + impact** — full-text analysis on top candidates, merged with impact scores
- **Structured report** — Markdown output with tiers, tables, recommendations, and trend observations

## Prerequisites

- **alphaXiv MCP server** connected (provides paper search and content tools)
- **paper-impact-analyzer** skill installed (`clawhub install paper-impact-analyzer`)
- **Python** available in PATH

## Usage

### As a Claude Code skill

```
Survey the last 3 months of papers in my research areas
```

```
Quick survey: what's new in LLM reasoning and agent tool-calling since January?
```

```
Thorough literature review on RL training methods for LLMs, classify by innovation tier
```

### Research Keywords File (optional)

Place a Markdown file in your working directory matching one of these patterns:

- `研究关键词*.md`
- `research-keywords*.md`
- `research-interests*.md`

The file should list your research themes, specific keywords, and models of interest. If no file is found, the skill will ask you interactively.

## Workflow

| Phase | What happens | Output |
|-------|-------------|--------|
| 0 — Context | Load keywords file or ask user | Search queries |
| 1 — Broad Search | 4-6 parallel searches via alphaXiv | 30-60 candidate papers |
| 2 — Screening | Classify by innovation tier (title + abstract only) | 8-12 selected papers |
| 3 — Deep Reading | Full-text analysis on top 4-6 papers | Extracted insights |
| 4 — Impact | Run paper-impact-analyzer on deep-read set | Impact ratings |
| 5 — Report | Synthesize structured Markdown report | Final output file |

## Search Depth

| Level | Searches | Deep reads | Best for |
|-------|----------|------------|----------|
| Quick | 4 | 2-3 | Weekly check-in |
| Standard | 6 | 4-6 | Monthly review |
| Thorough | 8-10 | 6-8 | Quarterly survey |

Default: Standard.

## Classification Framework

- **Tier 1 (Essence)**: "What IS X?" — Redefines the problem. Challenges fundamental assumptions.
- **Tier 2 (Engineering)**: "How to do X better?" — Optimizes within existing frameworks.
- **Tier 3 (Patch)**: "How to mitigate this symptom?" — Short-term fixes and incremental improvements.

Users can override this framework by specifying their own in the keywords file.

## Install from ClawHub

```bash
clawhub install ai-paper-survey
```

## License

MIT-0

## Author

[@haataa](https://github.com/haataa)
