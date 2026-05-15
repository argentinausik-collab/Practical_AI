# Phase 1: Source Harvest Workflow

**Goal:** Build a structured, labeled archive of primary and operator sources per company.

This is **not** a final analysis task. This is a **source collection and organization task**. Do not try to write synthesis or produce conclusions yet.

## Output for Each Company

```
source-harvest-phase/<company>/
  company.md                 # What the company does, why it matters, known milestones
  TODO-sources.md            # Explicit gaps: missing interviews, paywalled sources, unclear claims
  people/
    <person>.md              # Key people, roles, notable claims
  sources/
    <source>.md              # One file per source: facts, quotes, what it reveals
```

## company.md Structure

Answer these questions:

- **Company name and what it does**
- **Why it matters for this benchmark** (growth velocity? unique mechanism? category pioneer?)
- **Initial wedge** (what problem did it start by solving?)
- **Known growth milestones** (funding, user count, revenue, key hires)
- **Why it's in Tier 1/2/3**
- **Major open questions for this company**

Example:

```markdown
# Company Name

## What it does
[One paragraph: product, market, current scale]

## Why it's in the benchmark
- 10x growth in 3 years compared to category average
- Created the [category] GTM motion
- Offers insights for [our industry]

## Initial wedge
Started with [specific problem] for [specific buyer].
Key insight: [why this wedge mattered].

## Known milestones
- 2018: Founded, $2M seed funding
- 2020: $50M ARR, 100+ customers
- 2021: $200M ARR, expanded from [segment A] to [segment B]

## Tier
Tier 1 — Core benchmark. Directly comparable, strong evidence, clear growth motion.

## Major open questions
- How did pricing evolve? (currently marked [OQ])
- Who was the first customer and how did they close it? (not yet sourced)
- What was the actual CAC? (funding data exists; unit economics not yet verified)
```

## TODO-sources.md Structure

Explicitly list gaps. Don't say "need more info." Be specific:

```markdown
# TODO: Source Gaps for [Company]

## High-priority interviews (missing)
- [ ] [Founder Name], CEO — how wedge was chosen, early GTM
- [ ] [VP Sales], Head of Sales (2018–2021) — sales motion evolution
- [ ] [First 3 customers] — why they bought, what worked

## Gated/paywalled sources (revisit later)
- [ ] Gartner Magic Quadrant analysis (paywalled, but may extract useful comparisons)
- [ ] [Analyst report] on pricing trends (gated, worth requesting)

## Ambiguous claims (need verification)
- Claim: "10x NRR by 2020"
  - Source: [Vague blog post]
  - Status: Need actual customer data or investor memo
  
- Claim: "Started with [use case], pivoted to [new use case]"
  - Source: One interview mention, no corroboration
  - Status: Need founder or early employee confirmation

## Missing transcripts
- [ ] [Conference talk] from 2019 (only summary article available)
- [ ] [Podcast] episode with CEO (available but not yet transcribed)

## Missing specifics on (claim looks important but not yet sourced)
- Customer concentration (what % came from top 10 customers?)
- Implementation cost (how much did customers spend on services vs. software?)
- Churn/retention mechanics (evidence exists for revenue growth but not customer retention)
- International expansion strategy (unclear if opportunistic or strategic)

## Open questions (no obvious source path yet)
- How did they position against [competitor]?
- What was the actual payback period for customers?
- How did their channel strategy evolve?
```

## sources/<source>.md Structure

One file per source. Capture:

- **Title and source type** (podcast, blog post, interview, SEC filing, job description, etc.)
- **Date and URL**
- **Who is speaking** (founder, CEO, operator, analyst, etc.)
- **Why this source matters** (what growth phase does it illuminate?)
- **Key facts** (bulleted, sourced)
- **Direct quotes** (with context)
- **What it reveals about:**
  - Growth milestones and inflection points
  - Wedge and initial use case
  - Buyer persona
  - Sales motion
  - Founder-led sales clues
  - Pilot/POC structure
  - Design partner details
  - Pricing and packaging
  - Contract size hints
  - Implementation/deployment model
  - Trust/compliance/security/integration details
  - Customer success motion
  - Expansion/retention mechanics
  - Org buildout and key hires
  - Partner/channel motion
  - Moat and defensibility
  - Non-transferable advantages
- **Caveats and uncertainty** (what did they get wrong? what's missing?)

Example:

```markdown
# Source: "How We Built [Company]" — [Founder] Interview on [Podcast]

## Metadata
- **Source type:** Podcast interview
- **Date:** 2021-05-14
- **URL:** [link]
- **Duration:** 47 minutes
- **Speaker:** Sarah Chen, Co-founder and CEO
- **Interviewer:** [Interviewer name]

## Why this source matters
Direct founder narrative on GTM motion (2018–2021). Covers wedge selection, pilot mechanics, pricing evolution. Rare insight into why they pivoted from [original segment] to [new segment].

## Key facts

**Wedge and initial use case:**
- Started with [specific problem] for [specific persona]
- First 10 customers were [how they found them: referrals, outbound, inbound]
- Chose this wedge because [market insight]

**Sales motion:**
- Founder-led sales for first 20 customers
- First hire was [role] in [date]
- Sales cycle: [X weeks/months]
- Typical deal size: [range, if mentioned]

**Pricing:**
- Started with [pricing model]
- By 2020, moved to [new model]
- Pricing power came from [specific value driver]

**Implementation and deployment:**
- Time to value: [X weeks]
- Services involvement: [Y%]
- Integration complexity: [level]
- Customer success motion: [model]

**Expansion logic:**
- NRR reached [X%] by [date]
- Expansion came from [specific mechanisms]

**Org and key hires:**
- Built sales team by hiring [types of people]
- Key hire in [date]: [name], [role]

## Direct quotes

> "We started with [problem] because..."
> — [Timestamp: XX:XX]

> "The insight was that [customer insight]..."
> — [Timestamp: XX:XX]

> "Our first customers were [type], and they..."
> — [Timestamp: XX:XX]

## What it reveals about the growth machine

This source is strong on:
- ✅ Wedge clarity
- ✅ Founder-led sales motion
- ✅ Early expansion mechanics
- ⚠️ Actual unit economics (vague on CAC, mentions payback but not hard numbers)
- ❌ International strategy (not discussed)

## Caveats and uncertainty

- Founder may not remember exact timelines (dates approximate)
- Pricing figures are public rates, not actual realized pricing or net expansion
- Reference to "1,000+ customers by 2021" not yet verified against external sources
- Doesn't address customer concentration or churn in depth

## Next steps

- [ ] Cross-check timeline against SEC filing or investor update
- [ ] Find sales operator or VP Sales interview to verify motion details
- [ ] Get customer concentration data from earnings call or investor memo
```

## Interaction with the Agent

**When to prompt the agent for source harvest:**

1. After you've read a few sources, ask:
   > "Here are [X] sources for [Company]. Help me identify gaps. What major claims need verification? What sources should I prioritize next?"

2. After you've collected sources, ask:
   > "Organize these sources into a structured archive. Label what each reveals about GTM, pricing, expansion, and implementation. What's missing?"

3. If you have interview transcripts or notes, ask:
   > "Extract key facts from this transcript. Label what it reveals about [Company]'s growth machine. Identify open questions and claims that need verification."

## Quality Gate: Source Harvest Complete

You can move to **Synthesis** when:

- [ ] `company.md` exists and answers all core questions
- [ ] At least 5 strong sources collected (more if available)
- [ ] `TODO-sources.md` exists and lists explicit gaps
- [ ] Major GTM/pricing/trust questions have at least partial evidence
- [ ] Key people documented in `people/` (if relevant)
- [ ] Each source note captures facts, quotes, and what it reveals
- [ ] Evidence labels ([E], [I], [UV], [OQ]) are used consistently
- [ ] Open questions are explicit, not hidden

## Mistakes to Avoid During Harvest

1. **Collapsing everything into narrative:** Keep sources separate. Don't try to synthesize yet.
2. **Overfitting to one source:** Collect multiple sources before drawing conclusions.
3. **Accepting vague claims:** If something isn't sourced, mark it `[OQ]` or `[UV]`, don't include it as fact.
4. **Ignoring paywalled/gated content:** Note what's behind paywalls. You might find a workaround later.
5. **Not labeling who's speaking:** Always note the source's role and potential bias.
6. **Mixing phases:** Don't try to write synthesis or draw laws yet. Just collect and organize.

## Tools and Tips

### Organizing Sources
- Use folder structure: `sources/YYYY-MM-DD-<type>-<name>.md`
- One file per source (not a giant spreadsheet)
- Hyperlink between files (people → sources, sources → claims)

### Finding Sources
- Start with founder interviews (podcasts, talks, LinkedIn video interviews)
- Find company-written material (launch posts, customer stories, job descriptions, pricing page)
- Look for operator posts (Medium, Twitter/X, internal posts republished)
- Check investor memos and analyst reports (labeled carefully as secondary)
- Use search: `[Company] podcast founder interview`, `[Company] customer case study`, etc.

### Avoiding Biased Sources
- Note if a source is promotional (company blog) vs. neutral (podcast)
- Don't overweight funding news; it's not a growth machine
- Be skeptical of unsourced listicles and market maps

### Managing Large Archives
- Create an index file: `source-harvest-phase/COORDINATOR-SUMMARY.md`
- List all companies, their tier, harvest progress, and major gaps
- Use this file to coordinate across multiple companies

## Timeline Estimates

For **one company**:
- Finding 5–8 sources: 2–4 hours
- Extracting source notes: 1–2 hours per source (2–4 sources per day)
- Writing company.md and TODO-sources.md: 1 hour
- **Total per company:** ~12–24 hours

For **8 companies**:
- ~96–192 hours or 2–4 weeks (part-time) or 1–2 weeks (full-time)

## Next: Company Synthesis

When source harvest is complete, move to **WORKFLOW-SYNTHESIS.md**.

You'll use these source notes to build strategy-grade reverse-engineering memos. The quality of synthesis depends directly on the quality and structure of your source harvest.
