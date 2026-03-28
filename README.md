# Product Researcher

A Claude Code plugin for end-to-end product research — from codebase analysis to competitive intelligence, feature ideation, roadmap planning, and Linear integration.

## What it does

Product Researcher is a 5-phase research pipeline:

1. **Codebase Analysis** — Understand what your product does by reading the code
2. **Competitive Research** — Deep-dive into competitors with feature matrices, SWOT analysis, and landscape mapping
3. **Feature Ideation** — Generate ideas across Quick Wins, Strategic Bets, and Moonshots
4. **Prioritization & Roadmap** — RICE scoring with competitive urgency, organized into Now/Next/Later
5. **Specs & Linear** — Turn top items into specs and push structured work to Linear

You can run the full pipeline or enter at any phase.

## Install

```bash
claude plugin add WhiskeyHouse/product-researcher
```

## Usage

Once installed, the skill triggers when you ask things like:

- "What are our competitors doing?"
- "What features should we add?"
- "Research the market for this project"
- "Turn this research into a roadmap"
- "Spec out the top ideas"

Or run the full pipeline:

- "Run an end-to-end product research cycle for this repo"

## Plugin Structure

```
.claude-plugin/
  plugin.json            # Plugin manifest
skills/
  product-researcher/
    SKILL.md             # Main skill definition
    references/
      codebase-analysis.md    # Phase 1 methodology
      competitor-research.md  # Phase 2 framework
      ideation-framework.md   # Phase 3 approach
      linear-integration.md   # Phase 5 Linear patterns
```

## License

MIT
