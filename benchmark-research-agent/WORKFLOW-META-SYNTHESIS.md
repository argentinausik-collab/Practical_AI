# Phase 3: Meta-Synthesis Workflow

**Goal:** Extract cross-company laws, archetypes, patterns, and comparison tables.

Do **not** start meta-synthesis until you have at least 5 complete company memos. One company cannot create a law.

## Prerequisites

Before meta-synthesis:
- At least 5 company playbook memos are complete
- Each memo addresses all 11 sections from WORKFLOW-SYNTHESIS.md
- Evidence is labeled consistently ([E], [I], [UV], [OQ])
- Transferability boundaries are explicit in each memo

## Output Structure

```
synthesis-phase/meta-synthesis/
  meta-synthesis-industry-benchmark.md    # Overview and narrative
  growth-laws.md (or .yaml)               # Structural scaling patterns
  sales-laws.md (or .yaml)                # Commercial motion patterns
  archetypes.md (or .yaml)                # Company clusters
  pattern-matrix.md                       # Company × pattern table
  company-comparison-table.md             # Side-by-side comparison
  cross-insights.md (or .yaml)            # Important patterns that may not be laws
```

## Deliverable 1: Meta-Synthesis Overview

**File:** `meta-synthesis-industry-benchmark.md`

This is a 5–10 page narrative overview of the entire benchmark.

**Structure:**

```markdown
# Meta-Synthesis: [Industry] Benchmark

## Executive Summary

Across [X] companies researched:
- Average growth rate: [X% YoY]
- Fastest grower: [Company] ([X% YoY])
- Slowest of the set: [Company] ([X% YoY])

Key patterns:
1. [Law or archetype 1]
2. [Law or archetype 2]
3. [Law or archetype 3]

Evidence quality: [X] sources across [Y] companies. [Z] claims sourced [E]. Open questions: [N].

## Benchmark Scope

### Companies Included
- Tier 1 (core benchmark): [List]
- Tier 2 (boundary cases): [List]
- Tier 3 (context): [List]

### Selection Criteria and Rationale
- Why these companies
- What we excluded and why
- Gaps we acknowledge

### Time Period Covered
[Years]. Note: Some data is retrospective ([E] from interviews); some is real-time (from [E] investor memos).

## Patterns Across the Benchmark

### Growth Laws (Structural Patterns)

[Summarize 3–5 key growth laws]

Each law includes:
- Name and description
- How many companies exhibit it
- Which companies are exceptions
- How it manifests differently by context

#### Law 1: [Name]
[Description]
- **Prevalence:** [X] of [Y] companies (common, rare, universal)
- **Examples:** [Company A], [Company B], [Company C]
- **Exceptions:** [Company] achieved growth via [different mechanism]
- **Implications:** [What this teaches]

#### Law 2: [Name]
[Similar structure]

### Sales Laws (Commercial Motion Patterns)

[Summarize 3–5 key sales laws]

#### Law 1: [Name]
[Description]
- **Prevalence:** [X/Y]
- **Examples:** [Companies]
- **Anti-pattern:** [What happens if you violate this]
- **Caveats:** [When this breaks down]

### Archetypes

[Summarize 3–5 company archetypes]

#### Archetype 1: [Name]
**Definition:** [What defines this cluster]
**Companies:** [List]
**Shared characteristics:**
- Wedge: [Type]
- Buyer: [Type]
- Sales motion: [Type]
- Pricing: [Type]
- Implementation: [Type]
- Expansion: [Type]

**Shared risks:** [What can break this archetype]

### Rare or Boundary Cases

Companies that don't fit the dominant patterns:
- [Company]: [Why it's different and what it teaches]
- [Company]: [Why it's different and what it teaches]

## What Changed and When

Track how patterns evolved:
- Early phase (2015–2018): [Pattern characteristics]
- Growth phase (2018–2021): [Pattern shifts]
- Maturity phase (2021+): [New pattern characteristics]

## What Didn't Appear in This Benchmark

Patterns we expected but didn't find:
- [Expected pattern 1]: [Why we thought we'd find it, why we didn't]
- [Expected pattern 2]: [Same]

This is valuable data: absence is evidence.

## Confidence and Gaps

### Evidence Quality by Topic

| Topic | Strong ([E]) | Medium ([I]) | Weak ([UV]/[OQ]) |
|-------|-------------|-------------|-----------------|
| Wedge clarity | [X/Y companies] | [X/Y companies] | [X/Y companies] |
| GTM motion | [X/Y] | [X/Y] | [X/Y] |
| Pricing | [X/Y] | [X/Y] | [X/Y] |
| Implementation | [X/Y] | [X/Y] | [X/Y] |
| Expansion | [X/Y] | [X/Y] | [X/Y] |

### Biggest Open Questions
- [ ] [Question 1]: [Why it matters for the benchmark]
- [ ] [Question 2]: [Affects these companies]
- [ ] [Question 3]: [Could change our conclusions]

## Implications for [Industry]

### For Founders / Leaders
[What the benchmark teaches about competing in this industry]

### For Investors
[What the benchmark reveals about what's investable]

### For Later-Stage Operators
[What to adapt vs. what worked for earlier-stage companies]

## Next Steps

1. Application layer (Phase 4) — private recommendations
2. Publishing layer (if applicable) — public benchmark site
3. Future research — [open questions worth pursuing]

---

## Appendix

- Pattern matrix (see below)
- Company comparison table (see below)
- Growth laws (full details, see below)
- Sales laws (full details, see below)
- Archetypes (full details, see below)
- Cross-insights (see below)
```

## Deliverable 2: Growth Laws

**File:** `growth-laws.md` or `growth-laws.yaml`

Growth laws are structural patterns in how companies scaled.

**Structure per law:**

```markdown
## Law ID: [law-id]

**Name:** [Clear, memorable name]

**Short description:** [One sentence]

**Body:**

[2–3 paragraphs explaining the law]

[Why it works, what conditions enable it, how it manifests]

**Evidence:**

| Company | Manifestation | Source Quality |
|---------|---------------|----------------|
| [Company] | [How this company exhibits the law] | [E/I/UV] |
| [Company] | [How this company exhibits the law] | [E/I/UV] |

**Prevalence:**
- **Common:** Present in [X/Y] companies (majority or significant minority)
- **Rare:** Present in [X/Y] companies (notable exceptions)
- **Universal:** Present in all companies (core to the benchmark)

**Key examples:**
- [Company]: [Specific example of the law in action]
- [Company]: [Specific example]

**Anti-pattern:**
If you do the opposite — [opposite behavior] — the result is [failure mode].

Example: [Company that violated this law and why it backfired]

**Caveats:**
- [Boundary condition 1]: Law applies less when [condition]
- [Boundary condition 2]: Law becomes irrelevant if [condition]

**Implications:**
For companies trying to replicate this pattern:
1. [Requirement 1]
2. [Requirement 2]
3. [Requirement 3]

**Related laws:**
- [Law ID]: [How it relates]
- [Law ID]: [How it relates]
```

**Example laws (from the spec):**

```markdown
## Law: Wedge Clarity

**Short description:** Fastest-growing companies started with a specific, urgent wedge, not a broad platform.

**Body:**

Every company in this benchmark started with a narrow wedge: a specific problem for a specific buyer that was urgent enough to justify a purchase.

None of the fastest growers started as a broad platform ("we help teams collaborate"). All started with something narrower: "we reduce manual [specific task] for [specific role]" or "we replace [specific vendor] for [specific use case]."

The wedge serves as a proof point. It's small enough to test quickly, urgent enough that buyers will pilot, and specific enough that you can measure success.

Once the wedge is proven, companies typically:
1. Deepen within the wedge (more features for the same buyer)
2. Expand to adjacent use cases (new use cases for the same buyer)
3. Move up the stack (same use case, larger buyers)
4. Move to new personas (new buyer for the same use case)

But they **always start specific**.

**Evidence:**

| Company | Wedge | Expansion Path | Source Quality |
|---------|-------|-----------------|-----------------|
| [Company A] | [Specific problem] | Then expanded to [adjacent use cases] | [E] founder interview |
| [Company B] | [Specific problem] | Then moved to [new personas] | [E] investor memo + [I] customer timeline |
| [Company C] | [Specific problem] | Then [expansion path] | [E] press coverage + [I] inferred from job descriptions |

**Prevalence:**
Common — Present in all 8 companies in the benchmark.

**Anti-pattern:**
Starting as a broad platform ("we're a new way to manage [broad function]") correlates with slower adoption and longer sales cycles. [Company D] tried this approach in early 2018 and pivoted to a wedge approach by 2019.

**Caveats:**
- Law applies less when the founder has massive distribution (existing customer base, brand). Example: [Large company] launching a new product had less need for a sharp wedge.
- Law becomes irrelevant if you're leveraging significant capital for top-down sales.

**Implications:**
For replication:
1. Choose a wedge so specific you can describe it in one sentence
2. Verify the wedge is urgent by talking to 20 prospects
3. Plan your expansion path (deepening, adjacent, up-market, or new persona) before go-to-market
4. Measure success on wedge adoption before moving to expansion

**Related laws:**
- Proof Before Scale — Wedge clarity enables fast proof
- Prestige-First Adoption — Wedge allows you to find prestige first customers
```

## Deliverable 3: Sales Laws

**File:** `sales-laws.md` or `sales-laws.yaml`

Sales laws are patterns in how companies executed the commercial motion.

**Structure:** Same as growth laws.

**Example sales laws (from the spec):**

```markdown
## Law: Founders Sell First

**Short description:** Every fast-growing company in the benchmark had founder-led sales for the first 20–50 customers.

**Body:**

Founder-led sales serves multiple purposes:
1. **Learning:** Founder understands buyer objections before hiring sales team
2. **Credibility:** Buyer trust in founder > trust in sales rep (especially in early stage)
3. **Iteration:** Founder can pivot pitch and product based on customer feedback
4. **Hiring:** Once the motion is proven, founder hires people who match the proven playbook

All companies in the benchmark followed this pattern. The variation is when they stopped doing it (range: 20–50 customers).

Once founders stop closing deals themselves, they usually shift to:
- VPs of Sales managing a team
- Marketing-driven inbound motion
- Partner/channel sales

But the foundation was always founder-led.

**Prevalence:**
Universal — all 8 companies in the benchmark.

**Anti-pattern:**
Hiring a VP of Sales before the founder has closed deals is correlated with slower ramp and higher turnover. Example: [Company] hired a VP Sales in month 3, before founder had closed any deals. VP Sales left after 8 months. Company then hired a founder-focused sales leader who replicated the founder's motion with a team.

**Implications:**
For replication:
1. Founder must personally close first 20–50 customers
2. Document what works (pitch, proof points, objection handling)
3. Hire VP Sales who can replicate founder's motion, not reinvent
4. Have founder stay in deals through at least Series A

**Related laws:**
- Demo Against Customer's Own Work — Specific sales tactic that founders typically use
- Proof Before Scale — Founder-led sales is compatible with proof-first culture
```

## Deliverable 4: Archetypes

**File:** `archetypes.md` or `archetypes.yaml`

Archetypes are clusters of companies with similar growth and commercial logic.

**Structure per archetype:**

```markdown
## Archetype: [Name]

**Definition:**
[What defines this cluster]

**Member companies:**
- [Company A]
- [Company B]
- [Company C]

**Why they cluster together:**
[Shared characteristics that make them a coherent type]

**Shared characteristics:**

### Wedge
[Type]: [Example] — [What makes this wedge effective for this archetype]

### Target buyer
[Persona]: [Specific job title, pain point, budget range]

### Sales motion
[Type]: [Founder-led / partner-led / inbound / etc.]
[Typical cycle]: [X weeks]

### Pricing model
[Type]: [Per seat / usage / value-based / etc.]
[Typical ACV]: [Range, sourced or estimated]

### Implementation
[Model]: [Self-serve / light services / heavy services]
[Time to value]: [X weeks]

### Expansion mechanism
[Primary mechanism]: [Seats / usage / new use cases / upsell]
[Secondary mechanism]: [If applicable]
[Typical NRR]: [X%]

### Risks specific to this archetype
- [Risk 1]: [Example]
- [Risk 2]: [Example]

### What this archetype teaches
[Specific lessons for other companies trying this approach]

### Boundary conditions
This archetype works when:
- [ ] [Condition 1]
- [ ] [Condition 2]
- [ ] [Condition 3]

This archetype struggles when:
- [ ] [Condition 1]
```

**Example from the spec:**

```markdown
## Archetype: Workflow Automation for Knowledge Workers

**Member companies:**
- Company A
- Company B
- Company C

**Definition:**
Companies that reduce manual, repetitive work for white-collar workers by automating a specific workflow.

**Shared characteristics:**

### Wedge
Replace [specific manual task] for [specific knowledge worker role]. Example: "Reduces manual data entry for finance analysts."

### Target buyer
Finance/operations leader (Controller, Operations Manager) with owned budget ($50K–$500K annually) and clear ROI.

### Sales motion
Founder-led outbound to finance/operations leaders at [company size].
Typical cycle: 6–10 weeks.

### Pricing
Per seat ($X/month) with seat expansion as primary growth lever.
Typical ACV: $50K–$200K (seats × price).

### Implementation
Light services: [Company A] does 70% self-serve, 30% services.
Time to value: 2–3 weeks (integration + data setup).

### Expansion mechanism
Primary: Add more users (finance analyst → controller → CFO)
Secondary: Additional workflows within the same department

### Risks for this archetype
- **Pricing risk:** Seat-based pricing caps revenue per customer. Risk if use case expands beyond original estimate.
- **Churn risk:** Workflow automation creates switching cost inertia (good) but also means customer is sticky to your workflow (risky if workflow changes).
- **Automation risk:** Widespread automation (e.g., true RPA, LLM-driven) may cannibalize your specific motion.

### What this teaches
Strong wedge + clear ROI + finance buyer = fast sales cycle and high NRR.
Implementation simplicity (light services) enables scaling without headcount.
Seat expansion is predictable but eventually hits a ceiling within the department.

### Boundary conditions
Works when:
- [ ] Finance/operations team has dedicated staff (not outsourced)
- [ ] Task is quantifiable (hours saved)
- [ ] ROI is clear and achievable in <3 months
- [ ] Team size is [X–Y] people (not too small, not too large)

Struggles when:
- [ ] ROI is hard to quantify
- [ ] Customer is distributed (many small teams, no central authority)
- [ ] Competitor RPA or LLM solution is cheaper
```

## Deliverable 5: Pattern Matrix

**File:** `pattern-matrix.md` (typically CSV or table format)

A company × pattern table. Use this as a reference for which companies exhibit which patterns.

**Columns:**

| Company | Tier | Wedge Clarity | Prestige First | Domain Expert GTM | Proof Before Scale | Labor-Budget Pricing | Expansion Flywheel | Implementation Moat | Trust Architecture | Founder Sells First | Demo vs Own Work | Paid Pilot | Practitioner Pull | Evidence Quality |
|---------|------|--------|--------|--------|--------|--------|--------|--------|--------|--------|--------|--------|--------|--------|
| [Company A] | 1 | Confirmed | Confirmed | Partial | Confirmed | Confirmed | Confirmed | Confirmed | Partial | Confirmed | Confirmed | Partial | Unknown | High |
| [Company B] | 1 | Confirmed | Absent | Confirmed | Confirmed | Partial | Confirmed | Absent | Confirmed | Confirmed | Confirmed | Confirmed | Absent | High |
| [Company C] | 1 | Partial | Unknown | Partial | Confirmed | Absent | Partial | Confirmed | Confirmed | Confirmed | Partial | Absent | Partial | Medium |

**Values:**
- **Confirmed:** Strong evidence in the company memo
- **Partial:** Some evidence; not all manifestations present
- **Absent:** Not present in company motion
- **Unknown:** Insufficient evidence to determine

**Notes column:**
Brief explanation of evidence quality or specific context.

## Deliverable 6: Company Comparison Table

**File:** `company-comparison-table.md`

Side-by-side comparison of key metrics and motions.

**Structure:**

| Metric | Company A | Company B | Company C | Company D | Notes |
|--------|-----------|-----------|-----------|-----------|-------|
| **Founding year** | 2018 | 2017 | 2019 | 2016 | — |
| **Time to $1M ARR** | 18 months [E] | 24 months [I] | 12 months [UV] | 20 months [E] | Company C fastest but in different market |
| **Initial wedge** | [Specific] | [Specific] | [Specific] | [Specific] | All highly specific |
| **Target buyer** | [Title] | [Title] | [Title] | [Title] | — |
| **Sales cycle** | 8 weeks | 6 weeks | 10 weeks | 8 weeks | Variance based on buyer |
| **Typical ACV** | $75K [I] | $120K [E] | $50K [UV] | $200K [E] | — |
| **Primary expansion** | Seats | Usage | New use cases | Upsell | All use [E] expansion |
| **NRR by year 3** | 120% [I] | 140% [E] | 130% [UV] | 145% [E] | Strong across all |
| **Implementation** | Self-serve + 30% services | Partner services | Self-serve | Heavy services | Varies by customer segment |

Label sources as [E], [I], [UV] per cell.

## Deliverable 7: Cross-Insights

**File:** `cross-insights.md` or `cross-insights.yaml`

Important patterns that may not be universal laws but are strategically important.

**Structure per insight:**

```markdown
## Insight: [Title]

**Summary:**
[One sentence]

**Details:**
[2–3 paragraphs explaining the insight]

**Evidence:**
- [Company A]: [How this manifests]
- [Company B]: [How this manifests]
- [Company C]: [How this manifests]

**Confidence level:**
- High (present in 5+ companies with strong evidence)
- Medium (present in 3–4 companies, some evidence quality concerns)
- Low (present in 1–2 companies, or significant evidence gaps)

**Implications:**
For companies trying to replicate this:
1. [Implication 1]
2. [Implication 2]

**Caveats:**
- [Caveat 1]
- [Caveat 2]
```

**Examples from the spec:**

```markdown
## Insight: Compliance Is Part of GTM, Not a Back-Office Requirement

**Summary:**
In enterprise software, compliance (SOC 2, HIPAA, GDPR, etc.) is not just a box to check for procurement — it's an active sales and retention lever.

**Details:**
Companies that framed compliance as a GTM advantage (not a burden) moved faster through procurement and closed larger deals.

Example: [Company A] emphasized SOC 2 + HIPAA readiness in their founding narrative. By year 3, 40% of enterprise inbound came from compliance-sensitive buyers who chose them partly for this.

Contrast: [Company B] treated compliance as a cost center (hired for it, but didn't market it). Their compliance certification was as good, but it didn't accelerate sales.

**Evidence:**
- [Company A]: "Compliance as moat" — sourced from founder interview + customer interviews
- [Company C]: Similar pattern — compliance mentioned early, became part of sales narrative
- [Company D]: Absent or late — compliance was back-office, not GTM

**Confidence level:**
Medium — Present in 2–3 companies with strong sourcing, but not universal across all 8.

**Implications:**
1. If you sell to regulated industries, build compliance into your narrative from day 1
2. Certifications (SOC 2, HIPAA, GDPR, etc.) should be announced/marketed, not hidden
3. Compliance work can be a moat if publicized; it's dead weight if not

**Caveats:**
- Only applies to regulated industries or compliance-sensitive verticals
- SMB buyers may not care; enterprise buyers do
- Becomes table-stakes quickly (first-mover advantage is temporary)
```

## Quality Gate: Meta-Synthesis Complete

Move to application when:

- [ ] Overview narrative addresses all patterns and exceptions
- [ ] Growth laws are based on multiple companies (no one-off laws)
- [ ] Sales laws are grounded in evidence from at least 3 companies
- [ ] Archetypes group mechanisms, not vibes (members have real commonalities)
- [ ] Pattern matrix is filled and evidence quality is noted
- [ ] Company comparison table is complete
- [ ] Cross-insights are labeled with confidence levels
- [ ] Exceptions are called out explicitly
- [ ] Boundary conditions for each law/archetype are clear
- [ ] No overfitting to individual companies

## Common Meta-Synthesis Mistakes

1. **Creating a law from one company's experience.** Every law needs multiple examples.
2. **Overstating prevalence.** If a pattern is present in 2/8 companies, call it "present in 25%," not "common."
3. **Mixing archetypes.** Each archetype should cluster genuinely similar companies, not just put two companies together.
4. **Ignoring exceptions.** If one company violates the law, explain why it still grew.
5. **Not updating after new company research.** Each new memo should trigger a review of laws, matrix, and archetypes.

## Working with the Agent on Meta-Synthesis

**Effective prompts:**

1. **"Extract growth laws from these [X] company memos"**
   - Provide: Full list of company memos
   - Instruct: "Each law must appear in at least 3 companies. Mark exceptions. Label prevalence honestly."

2. **"Build a pattern matrix for these companies"**
   - Provide: List of companies and patterns you care about
   - Instruct: "Use [Confirmed / Partial / Absent / Unknown]. Note evidence quality."

3. **"What archetypes emerge from this benchmark set?"**
   - Provide: Company memos + your theory of what might cluster
   - Instruct: "Cluster based on shared mechanisms, not vibes. What are the boundary cases?"

4. **"Create a company comparison table with these metrics"**
   - Provide: List of metrics you want compared
   - Instruct: "Include sources. Use [E]/[I]/[UV] labels."

## Timeline

For **8 companies**:
- Extracting growth laws: 2–3 hours
- Extracting sales laws: 2–3 hours
- Defining archetypes: 2 hours
- Building matrix and comparison tables: 1–2 hours
- Writing cross-insights: 1–2 hours
- Writing overview narrative: 2–3 hours
- **Total:** ~12–18 hours

## Next: Application Layer

When meta-synthesis is complete, move to **WORKFLOW-APPLICATION.md**.

You'll create private recommendations for your organization: what to copy, what to adapt, what to reject.
