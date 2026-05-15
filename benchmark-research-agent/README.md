# Industry Benchmark Research Agent

A structured methodology for reverse-engineering how the strongest companies in an industry actually scaled.

The goal is **not** to produce generic company summaries. The goal is to extract the growth mechanics, sales motions, pricing strategies, implementation models, and defensibility patterns that enabled specific companies to win — then identify what's transferable to your industry.

## Project Structure

```
benchmark-research-agent/
  README.md                          # This file
  AGENT-GUIDE.md                     # How to use the agent
  WORKFLOW-SOURCE-HARVEST.md         # Phase 1: Build the evidence archive
  WORKFLOW-SYNTHESIS.md              # Phase 2: Reverse-engineer each company
  WORKFLOW-META-SYNTHESIS.md         # Phase 3: Extract cross-company patterns
  WORKFLOW-APPLICATION.md            # Phase 4: Private recommendations
  
  PROMPTS/
    source-harvest-prompt.md         # Agent prompt for evidence collection
    synthesis-prompt.md              # Agent prompt for company analysis
    meta-synthesis-prompt.md         # Agent prompt for pattern extraction
    application-prompt.md            # Agent prompt for recommendations
    company-launch-template.md       # Brief template for new companies
  
  source-harvest-phase/              # Structured primary-source archive
    COORDINATOR-SUMMARY.md           # Overview of harvest progress
    TODO-GAPS-BY-TYPE.md             # Missing sources and questions
    <company>/
      company.md                     # Company overview and milestones
      TODO-sources.md                # Gaps to fill
      people/
        <person>.md                  # Key people involved
      sources/
        <source>.md                  # Individual source notes
  
  synthesis-phase/                   # Company analysis layer
    <company>/
      research-brief-<company>-playbook.md
      <company>-playbook-analysis.md
      <company>-playbook-slides-outline.md
    meta-synthesis/
      meta-synthesis-industry-benchmark.md
      growth-laws.md
      sales-laws.md
      archetypes.md
      pattern-matrix.md
      company-comparison-table.md
      cross-insights.md
    application/
      application-memo.md
      application-slides-outline.md
      priority-matrix.md
      do-copy-dont-copy.md
      sequencing-roadmap.md
  
  publishing-layer/                  # Optional: Publishing assets
```

## Four-Layer Architecture

### 1. Source Harvest
Build a structured, labeled archive of primary and operator sources. Don't collapse everything into one report.

**Deliverables:** Structured source notes, people profiles, company overview

**Key principle:** Prefer founder/operator sources first. Label evidence quality.

### 2. Company Synthesis
Turn the source archive into a strategy-grade reverse-engineering memo per company.

**Deliverables:** Playbook analysis, slides outline, factor analysis table

**Key principle:** Explain the growth machine, not just the company. Separate evidence from inference.

### 3. Meta-Synthesis
Extract cross-company laws, archetypes, and patterns once multiple company memos exist.

**Deliverables:** Growth laws, sales laws, archetypes, pattern matrix, comparison tables, cross-insights

**Key principle:** Laws must span multiple companies. Mark exceptions explicitly.

### 4. Application
Map what to copy, adapt, reject, and sequence for your own organization.

**Deliverables:** Application memo, priority matrix, do-copy/don't-copy matrix, sequencing roadmap

**Key principle:** Keep private recommendations separate from public benchmark.

## Evidence Discipline

Always label evidence quality:

- **[E]** = directly sourced evidence
- **[I]** = inference from sourced facts
- **[UV]** = unverified estimate
- **[OQ]** = open question
- **[H]** = hypothesis to test

## Quick Start

1. **Define scope:** Which industry and what counts as "fast growth"?
2. **Create company pages:** See `PROMPTS/company-launch-template.md`
3. **Run source harvest:** Use `PROMPTS/source-harvest-prompt.md`
4. **Run company synthesis:** Use `PROMPTS/synthesis-prompt.md` after harvest is complete
5. **Extract meta-patterns:** Use `PROMPTS/meta-synthesis-prompt.md` after 5+ company memos
6. **Create application layer:** Use `PROMPTS/application-prompt.md` for private recommendations

## Core Principles

- **Separate evidence from inference.** Don't blur the distinction.
- **Prefer primary sources.** Founders, operators, transcripts, company materials first.
- **Avoid generic summaries.** Explain *how* and *why* the company won, not just what it does.
- **Maintain structure.** The folder layout enforces discipline and enables agent reuse.
- **Update meta-synthesis after each company.** Each new memo should trigger a review of laws and patterns.

## Company Selection Scoring

When picking companies to research:

| Factor | Weight | Scoring |
|--------|--------|---------|
| Growth velocity | High | Did it scale 3x+ faster than average? |
| Relevance | High | Directly in or near your industry? |
| Evidence availability | High | Can you find 5+ strong sources? |
| Distinctiveness | Medium | Does it teach a unique mechanism? |
| Transferability | Medium | Can others learn from it? |

**Tiers:**
- **Tier 1:** Core benchmark (highly relevant, strong evidence, clear motion)
- **Tier 2:** Boundary case (teaches an important mechanism, not perfect fit)
- **Tier 3:** Context only (useful for contrast, not a core example)

## Common Failure Modes to Avoid

1. Generic summaries ("Company X helps teams...")
2. Overweighting funding news (funding ≠ growth machine)
3. Unlabeled inference
4. One company = one law (need multiple examples)
5. Confusing public pricing with actual economics
6. Mixing product adoption with revenue mechanism
7. Treating implementation as "boring" (often it's the moat)
8. Cargo-culting prestige customers
9. Publishing private recommendations in public benchmark
10. Not updating meta-synthesis after new company research

## Recommended Sequence

- **Phase 0:** Define scope and select companies
- **Phase 1:** Source harvest (one company at a time)
- **Phase 2:** Company synthesis (full memo per company)
- **Phase 3:** Meta-synthesis (after 5+ companies)
- **Phase 4:** Application (private recommendations)
- **Phase 5:** Publishing (optional)

## Minimum Viable Version

If speed matters:

1. Pick 8 companies
2. Collect 5–10 strong sources per company
3. Write one memo per company
4. Build one pattern matrix
5. Extract 5 growth laws + 5 sales laws
6. Write a 5-page application memo

This takes 3–4 weeks and produces actionable insight.

The full version (15–25 companies + publishable site) takes 3–4 months.

## Next Steps

1. See `AGENT-GUIDE.md` for how to interact with the agent
2. See `WORKFLOW-SOURCE-HARVEST.md` to begin evidence collection
3. See `PROMPTS/` for reusable agent prompts
