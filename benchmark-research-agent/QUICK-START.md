# Quick Start: Industry Benchmark Research Agent

**Get started in 5 minutes. Detailed guides are in the README and other files.**

## What This Is

A structured methodology for reverse-engineering how the strongest companies in your industry actually scaled. Not generic company profiles — real growth mechanics.

## The Four Phases

```
Phase 1: Source Harvest      → Structured evidence archive (per company)
Phase 2: Company Synthesis   → Reverse-engineering memo (per company)
Phase 3: Meta-Synthesis      → Cross-company laws, archetypes, patterns
Phase 4: Application         → Private recommendations for your org
```

## Getting Started

### Step 1: Define Your Industry and Pick Companies (30 min)

1. Choose your industry: [SaaS / fintech / biotech / logistics / etc.]
2. List 30–50 companies that scaled fast
3. Score them on: growth velocity, relevance, evidence, distinctiveness
4. Pick your first cohort (8–12 companies minimum)

### Step 2: Launch Your First Company (30 min)

```bash
mkdir -p source-harvest-phase/<company>/{people,sources}
touch source-harvest-phase/<company>/company.md
touch source-harvest-phase/<company>/TODO-sources.md
```

Use the template: `PROMPTS/company-launch-template.md`

### Step 3: Run Source Harvest for One Company (2–3 hours)

1. Find 5–8 strong sources (founder interview, blog posts, case studies, operator posts)
2. Use prompt: `PROMPTS/source-harvest-prompt.md`
3. Save each source as `source-harvest-phase/<company>/sources/<source-name>.md`
4. Update `TODO-sources.md` with gaps

### Step 4: Run Company Synthesis (3–4 hours)

1. Use prompt: `PROMPTS/synthesis-prompt.md`
2. Agent produces full playbook analysis
3. Save to `synthesis-phase/<company>/<company>-playbook-analysis.md`
4. Save slides outline to `synthesis-phase/<company>/<company>-playbook-slides-outline.md`

### Step 5: Repeat Steps 3–4 for 4–7 More Companies (1–2 weeks)

Once you have 5+ company memos, proceed to meta-synthesis.

### Step 6: Run Meta-Synthesis (1 day)

1. Use prompt: `PROMPTS/meta-synthesis-prompt.md`
2. Agent extracts: growth laws, sales laws, archetypes, pattern matrix, comparison tables
3. Save to `synthesis-phase/meta-synthesis/`

### Step 7: Run Application (1 day)

1. Use prompt: `PROMPTS/application-prompt.md`
2. Agent creates recommendations for your org: what to copy, adapt, reject, sequence
3. Save to `synthesis-phase/application/`

## Project Structure

```
benchmark-research-agent/
  README.md                              ← Start here for overview
  QUICK-START.md                         ← This file
  AGENT-GUIDE.md                         ← How to interact with agent
  
  WORKFLOW-SOURCE-HARVEST.md             ← Phase 1 detailed guide
  WORKFLOW-SYNTHESIS.md                  ← Phase 2 detailed guide
  WORKFLOW-META-SYNTHESIS.md             ← Phase 3 detailed guide
  WORKFLOW-APPLICATION.md                ← Phase 4 detailed guide
  
  PROMPTS/
    source-harvest-prompt.md             ← Copy for Phase 1
    synthesis-prompt.md                  ← Copy for Phase 2
    meta-synthesis-prompt.md             ← Copy for Phase 3
    application-prompt.md                ← Copy for Phase 4
    company-launch-template.md           ← Use to start new company
  
  source-harvest-phase/                  ← Evidence archives (one per company)
    <company>/
      company.md
      TODO-sources.md
      people/
      sources/
  
  synthesis-phase/                       ← Analysis memos
    <company>/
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
      priority-matrix.md
      do-copy-dont-copy.md
      sequencing-roadmap.md
```

## Key Concepts

### Evidence Labels
Always use these labels:
- **[E]** = sourced fact (quote or explicit data)
- **[I]** = inference from sourced facts
- **[UV]** = unverified estimate
- **[OQ]** = open question
- **[H]** = hypothesis to test

### Growth Machine
The real mechanics of how a company scaled, not just what it does.

Bad: "Company X is a platform that helps teams..."
Good: "Company X won by starting with [wedge], proving [metric] in [proof model], then expanding via [specific mechanism]"

### Transferability
What's broadly applicable vs. what depends on unique circumstances.

Bad: "Copy everything Company X did"
Good: "Copy this pattern IF you have [preconditions]. Adapt this because [constraint]. Don't copy this because [they had unique advantage]"

## Working with the Agent

Each phase uses a different prompt:

1. **Source Harvest:** `PROMPTS/source-harvest-prompt.md`
   - Feed it: sources you've found
   - Get back: structured source notes, gaps identified

2. **Synthesis:** `PROMPTS/synthesis-prompt.md`
   - Feed it: completed source archive
   - Get back: full reverse-engineering memo

3. **Meta-Synthesis:** `PROMPTS/meta-synthesis-prompt.md`
   - Feed it: 5+ completed company memos
   - Get back: growth laws, archetypes, pattern matrix

4. **Application:** `PROMPTS/application-prompt.md`
   - Feed it: your company context + benchmark findings
   - Get back: what to copy, adapt, reject, sequence

## Typical Timeline

**Minimum Viable (8 companies):**
- Source harvest: 2–3 weeks
- Synthesis: 1–2 weeks
- Meta-synthesis: 3–4 days
- Application: 3–4 days
- **Total: 3–4 weeks**

**Comprehensive (15–25 companies):**
- Source harvest: 3–4 weeks
- Synthesis: 2–3 weeks
- Meta-synthesis: 1 week
- Application: 3–4 days
- **Total: 6–8 weeks**

## Quality Gates

### Source Harvest Complete When:
- [ ] 5+ sources per company
- [ ] company.md answered
- [ ] TODO-sources.md lists explicit gaps
- [ ] Major GTM/pricing/trust questions have evidence

### Synthesis Complete When:
- [ ] All 11 sections addressed
- [ ] Evidence clearly labeled
- [ ] Growth machine explained (not just described)
- [ ] Transferability boundaries clear

### Meta-Synthesis Complete When:
- [ ] Laws span 3+ companies (no one-offs)
- [ ] Prevalence honestly labeled
- [ ] Archetypes are meaningful clusters
- [ ] No overfitting to individual companies

### Application Complete When:
- [ ] Copy/adapt/reject recommendations explicit
- [ ] Preconditions identified for each
- [ ] Sequencing justified
- [ ] Success metrics specific

## Common Mistakes

1. **Generic language:** "Company X helps teams..." ❌
2. **Unlabeled inference:** No [I], [UV], [OQ] labels ❌
3. **Mixing phases:** Trying synthesis before harvest is done ❌
4. **Overfitting to one company:** Creating a "law" from one example ❌
5. **Ignoring preconditions:** Recommending patterns without noting preconditions ❌
6. **Mixing public and private:** Publishing application recommendations ❌

## Next Steps

1. Read `README.md` for full overview
2. Read `AGENT-GUIDE.md` for how to interact with the agent
3. Pick your first company and follow `WORKFLOW-SOURCE-HARVEST.md`
4. Use `PROMPTS/source-harvest-prompt.md` to get started

## Questions?

- See `README.md` for detailed methodology
- See `AGENT-GUIDE.md` for how to prompt the agent
- See `WORKFLOW-<PHASE>.md` for each phase
- See `PROMPTS/<phase>-prompt.md` for exact prompts to use

---

## One-Page Cheat Sheet

| Phase | Timeline | Key Input | Key Output | Prompt |
|-------|----------|-----------|-----------|--------|
| **1. Source Harvest** | 2–3 weeks | Industry, company list | 5+ sourced evidence per company | `source-harvest-prompt.md` |
| **2. Synthesis** | 2–3 weeks | Source archive | 11-section playbook memo per company | `synthesis-prompt.md` |
| **3. Meta-Synthesis** | 3–4 days | 5+ company memos | Growth laws, archetypes, pattern matrix | `meta-synthesis-prompt.md` |
| **4. Application** | 3–4 days | Benchmark + your company context | Copy/adapt/reject recommendations | `application-prompt.md` |

Start with Phase 1. That's it.
