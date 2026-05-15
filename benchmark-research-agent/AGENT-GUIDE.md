# Agent Guide: Using the Benchmark Research Agent

This guide explains how to interact with the AI agent to conduct structured benchmark research.

## Agent Roles

The agent has four primary roles, corresponding to the four phases:

1. **Source Harvest Agent** — Builds the evidence archive
2. **Synthesis Agent** — Reverse-engineers individual companies
3. **Meta-Synthesis Agent** — Extracts cross-company patterns
4. **Application Agent** — Creates private recommendations

You typically work through them in sequence, but you can loop back to harvest more sources if gaps emerge during synthesis.

## How to Use the Agent: General Workflow

### Step 1: Define Your Scope
Before starting, decide:
- **Which industry?** (SaaS, fintech, biotech, logistics, etc.)
- **What's the time window?** (Last 10 years? 5 years?)
- **What counts as "fast growth"?** (3x YoY? $1B+ in 7 years?)
- **What questions matter?** (GTM? Pricing? Product? Expansion?)

### Step 2: Select Companies
1. Create a candidate list of 30–50 companies in your industry
2. Score each for growth velocity, relevance, evidence, distinctiveness, and transferability
3. Pick your first cohort (8–12 companies for a minimum viable version; 15–25 for comprehensive)
4. Document your selection rationale in `source-harvest-phase/COORDINATOR-SUMMARY.md`

### Step 3: Create Company Pages
For each company, create a folder:

```bash
mkdir -p source-harvest-phase/<company>/{people,sources}
touch source-harvest-phase/<company>/company.md
touch source-harvest-phase/<company>/TODO-sources.md
```

### Step 4: Run Source Harvest
Use the **Source Harvest Prompt** (see `PROMPTS/source-harvest-prompt.md`):

1. Copy the prompt
2. Provide context: industry, company, and current state of the source archive
3. Let the agent identify gaps and collect sources
4. Save the agent's output to `source-harvest-phase/<company>/sources/<source-name>.md`
5. Iterate until `TODO-sources.md` is minimal

**When to stop harvesting:** You have 5+ strong sources, company milestones are documented, and major GTM/pricing/trust questions have at least partial evidence.

### Step 5: Run Company Synthesis
Use the **Synthesis Prompt** (see `PROMPTS/synthesis-prompt.md`):

1. Copy the prompt
2. Provide the industry, company, and path to the source archive
3. Let the agent produce a full reverse-engineering memo
4. Save output to:
   - `synthesis-phase/<company>/<company>-playbook-analysis.md`
   - `synthesis-phase/<company>/<company>-playbook-slides-outline.md`

**Key sections to expect:**
- Executive summary
- Core motion (wedge, buyer, urgency)
- Growth system decomposition
- Unit economics and commercial logic
- Sales cycle reverse engineering
- Implementation/deployment model
- Why the company won
- Benchmark relevance and transferability
- Factor analysis table
- Risks and fragilities
- Final assessment

### Step 6: Repeat Synthesis for Each Company
After you have 5+ company memos, move to meta-synthesis.

### Step 7: Run Meta-Synthesis
Use the **Meta-Synthesis Prompt** (see `PROMPTS/meta-synthesis-prompt.md`):

1. Copy the prompt
2. Provide paths to all completed company memos
3. Let the agent extract cross-company patterns
4. Save outputs to `synthesis-phase/meta-synthesis/`:
   - `growth-laws.md` — Structural patterns in how companies scaled
   - `sales-laws.md` — Patterns in commercial motion
   - `archetypes.md` — Clusters of companies with similar logic
   - `pattern-matrix.md` — Company × pattern table
   - `company-comparison-table.md` — Side-by-side comparison
   - `cross-insights.md` — Important patterns that may not be universal laws

**Quality gate:** Laws should span multiple companies. Exceptions are labeled. Prevalence is honest.

### Step 8: Run Application Analysis
Use the **Application Prompt** (see `PROMPTS/application-prompt.md`):

1. Copy the prompt
2. Provide your company/organization context and the full meta-synthesis
3. Let the agent produce:
   - `synthesis-phase/application/application-memo.md` — What to copy/adapt/reject
   - `synthesis-phase/application/do-copy-dont-copy.md` — Explicit matrix
   - `synthesis-phase/application/priority-matrix.md` — Sequencing roadmap

**Keep this layer private** if you plan to publish the benchmark research.

## Interaction Patterns

### When to Prompt the Agent

**Source Harvest:**
- "I've collected sources for [Company] but need to verify some claims and find missing sources"
- "Help me identify gaps in my evidence for [Company]'s pricing model"
- "Extract key people and growth milestones from these sources"

**Synthesis:**
- "Produce a full reverse-engineering memo for [Company] based on this archive"
- "I have notes on [Company] — help me extract the real growth machine"
- "Write a memo explaining [Company]'s unit economics and expansion logic"

**Meta-Synthesis:**
- "Extract growth laws from these 7 company memos"
- "Build a pattern matrix comparing these companies against [list of patterns]"
- "What archetypes emerge from this benchmark set?"

**Application:**
- "Given these benchmark insights, what should we copy for our own [product/company]?"
- "Sequence these patterns — which should we implement first?"
- "Which patterns depend on preconditions we lack?"

### Evidence Discipline in Prompts

When prompting the agent, use evidence labels:

- **[E]** = sourced fact (from the archive)
- **[I]** = inference from sourced facts
- **[UV]** = unverified estimate (you or the agent fill gaps)
- **[OQ]** = open question (gap to fill in future research)
- **[H]** = hypothesis to test

Always instruct the agent: "Label all substantive claims. Do not blur evidence quality."

### Iteration Loops

**During source harvest:**
- Prompt agent to suggest gaps → find sources → add to archive → re-prompt agent
- Repeat until `TODO-sources.md` is minimal

**During synthesis:**
- Prompt agent to draft memo → review for gaps → provide clarifications → re-prompt for final version
- Repeat until all evidence is sourced or labeled as inference

**During meta-synthesis:**
- Prompt agent to extract laws → review for overfitting → refine definitions → re-prompt
- Repeat until laws clearly span multiple companies

**During application:**
- Prompt agent with company context → review recommendations → challenge cargo-cult patterns → refine
- Repeat until preconditions and risks are explicit

## Common Prompting Mistakes to Avoid

1. **"Summarize the company"** instead of **"Reverse-engineer the growth machine"**
2. **Mixing phases** (don't ask for meta-synthesis before you have 5+ company memos)
3. **Not labeling evidence** (the agent will invent certainty)
4. **Treating inference as fact** (always mark it)
5. **Asking for application too early** (meta-synthesis must come first)

## Tips for Better Results

### Before Prompting

- **Organize the source archive carefully.** The agent only uses what you feed it.
- **Label evidence in your source notes.** The agent will reflect your discipline.
- **List open questions explicitly.** The agent will treat `[OQ]` as a prompt to investigate further.
- **Provide company context.** The agent needs to know what makes each company relevant to your industry.

### During Prompting

- **Be specific about deliverables.** Say "produce a pattern matrix with these columns" not "build a comparison."
- **Set the quality bar.** "Every claim must be sourced or labeled [I] / [UV] / [OQ]."
- **Provide format examples.** Show the agent what you want by showing a partial example.
- **Bound the scope.** "Focus on GTM and pricing, not product features" narrows the work.

### After Getting Results

- **Review for overfitting.** Does every law rest on multiple companies, or just one?
- **Check evidence labels.** Are major claims sourced?
- **Test transferability.** For each recommendation, ask "what preconditions must be true?"
- **List gaps explicitly.** If something is marked `[OQ]`, plan to fill it.

## Updating Meta-Synthesis

Every time you complete a new company memo:

1. Re-run the meta-synthesis prompt
2. Check if new growth laws emerge
3. Check if existing laws need refinement
4. Update the pattern matrix
5. Revise archetypes if needed
6. Update cross-insights

**Don't:**
- Keep meta-synthesis stale
- Skip this step because "the new company is similar"
- Treat one new company as confirming old laws

## File Naming Conventions

For consistency:

```
source-harvest-phase/
  <company>/
    company.md                    # [company] overview
    TODO-sources.md               # gaps and missing sources
    people/
      <firstname-lastname>.md      # Individual people
    sources/
      <date>-<source-type>-<brief-name>.md
      # E.g., 2024-03-podcast-sarah-interview-growth.md

synthesis-phase/
  <company>/
    research-brief-<company>-playbook.md      # Launch brief
    <company>-playbook-analysis.md            # Full memo
    <company>-playbook-slides-outline.md      # Presentation outline
  meta-synthesis/
    meta-synthesis-industry-benchmark.md
    growth-laws.md / growth-laws.yaml
    sales-laws.md / sales-laws.yaml
    archetypes.md / archetypes.yaml
    pattern-matrix.md / pattern-matrix.yaml
    company-comparison-table.md
    cross-insights.md / cross-insights.yaml
  application/
    application-memo.md
    application-slides-outline.md
    priority-matrix.md
    do-copy-dont-copy.md
    sequencing-roadmap.md
```

## Checkpoint: Quality Gates

### Source Harvest Complete When:
- [ ] `company.md` explains what the company does, why it matters, and known milestones
- [ ] Multiple strong sources collected (5+)
- [ ] `TODO-sources.md` lists explicit gaps (not "need more info")
- [ ] Major GTM / pricing / trust questions have at least partial evidence
- [ ] Key people documented in `people/`

### Company Synthesis Complete When:
- [ ] Growth machine is explained, not just described
- [ ] Evidence and inference clearly separated
- [ ] Pricing and economics addressed
- [ ] Sales cycle reverse-engineered
- [ ] Implementation/deployment model explicit
- [ ] Expansion logic clear
- [ ] Non-transferable advantages identified
- [ ] Open questions listed

### Meta-Synthesis Complete When:
- [ ] Laws based on multiple companies (not one anecdote)
- [ ] Exceptions labeled as exceptions
- [ ] Boundary cases separated from core patterns
- [ ] Prevalence estimates honest
- [ ] Archetypes group mechanisms, not vibes
- [ ] Pattern matrix reflects evidence quality
- [ ] No overfitting to individual companies

### Application Layer Complete When:
- [ ] What to copy/adapt/reject is explicit
- [ ] Preconditions for copying are identified
- [ ] Risks of blindly copying are clear
- [ ] Sequencing is justified
- [ ] Private recommendations kept separate from public benchmark

## When to Stop Iterating

**You can ship when:**
- All quality gates are met
- Major claims are sourced
- Open questions are listed (not ignored)
- The pattern matrix aligns with evidence
- You can articulate one recommendation to your organization

**You may ship even if:**
- Some companies need more sources (mark gaps)
- Some claims are marked `[UV]` or `[OQ]` (label honestly)
- New patterns emerge (plan a Phase 2)

**Do NOT ship if:**
- Evidence and inference are mixed
- Laws are based on one company
- Private recommendations leak into public sections
- Stale claims remain from old drafts

## Integration with Your Workflow

### For Founders / CEOs
- Focus on Phase 1 (Source Harvest) and Phase 4 (Application)
- The benchmark teaches you what's possible; the application tells you what's realistic for your company

### For Product Leaders
- Focus on company synthesis (Phase 2) — especially implementation and expansion mechanics
- Build the pattern matrix yourself if you have time; the agent can help you structure it

### For Sales Leaders
- Focus on Phase 2 (synthesis) and Phase 3 (meta-synthesis)
- Extract sales laws and archetypes; sequence your GTM against them

### For Investors / Analysts
- Publish the benchmark research (Phases 1–3)
- Keep application layer private or use it for portfolio strategy

## Getting Help

If the agent produces something unclear:

1. **Specify the gap.** "This claims X but I have no source for it" or "I see [I] but what's the underlying evidence?"
2. **Provide examples.** "Here's how I want evidence labeled" or "Here's what good synthesis looks like"
3. **Set constraints.** "Focus on GTM only" or "Just address this one open question"
4. **Request format.** "Output as a table" or "Write this as a 2-page memo"

## Next Steps

1. See `WORKFLOW-SOURCE-HARVEST.md` to begin
2. Open `PROMPTS/source-harvest-prompt.md` for the detailed agent prompt
3. Create your first company page: `source-harvest-phase/<company>/company.md`
4. Run the source harvest prompt with the agent
