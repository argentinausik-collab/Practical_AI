# Phase 2: Company Synthesis Workflow

**Goal:** Turn the structured source archive into a strategy-grade reverse-engineering memo.

This is **not** a source dump. This is a deliberate extraction of the growth machine, commercial logic, sales motion, implementation logic, expansion pattern, and benchmark relevance.

## Prerequisites

Before running synthesis on a company:
- Source harvest is complete for that company
- `company.md` explains what it does and why it matters
- At least 5 strong sources exist
- `TODO-sources.md` lists remaining gaps (expected, not a blocker)

## Output Structure for Each Company

```
synthesis-phase/<company>/
  research-brief-<company>-playbook.md      # Launch brief (1–2 pages)
  <company>-playbook-analysis.md            # Full memo (8–15 pages)
  <company>-playbook-slides-outline.md      # Presentation structure
```

## Deliverable 1: Research Brief

**File:** `research-brief-<company>-playbook.md`

This is a 1–2 page launch brief. Use it as:
- An executive summary if you're sharing the analysis
- A template for briefing stakeholders
- A checkpoint before writing the full memo

**Structure:**

```markdown
# Research Brief — [Company] Playbook

## Company
[Company] is a [what they do], founded in [year], reaching [scale] by [date].

## Why this company is in the benchmark
[Growth velocity + mechanism + relevance to our benchmark questions]

## The core insight
[One sentence: the core mechanism or wedge that made them win]

## Playbook summary
[3–4 bullet points: key moves in sequence]

## What's transferable
[2–3 specific patterns other companies can learn]

## What's not transferable
[2–3 things that depended on unique circumstances]

## Deliverables
- [Company]-playbook-analysis.md — Full reverse-engineering memo
- [Company]-playbook-slides-outline.md — Presentation structure

## Confidence level
- Wedge and GTM: [HIGH / MEDIUM / LOW] — [reason]
- Pricing and expansion: [HIGH / MEDIUM / LOW] — [reason]
- Implementation model: [HIGH / MEDIUM / LOW] — [reason]
```

## Deliverable 2: Playbook Analysis (Full Memo)

**File:** `<company>-playbook-analysis.md`

This is the core deliverable. It's 8–15 pages of strategy-grade analysis.

### Memo Structure

#### 1. Executive Summary

Answer these questions:
- What is the company?
- Why is it in the benchmark?
- What is the core growth interpretation?
- What is sourced vs. inferred?
- What is this case good for teaching?

**Length:** 3–4 paragraphs

```markdown
## Executive Summary

[Company] is a [what they do] founded in [year]. By [date], it reached [scale: $X ARR, Y customers, Z users].

It's in the benchmark because [growth velocity / mechanism / relevance]. The company grew [X% YoY / 10x in Y years], outpacing category peers by [Z%].

The core motion was [one sentence: the real growth machine]. [Founder] and the team won by [specific advantage].

**Evidence quality:** Sourced from [X interviews, Y blog posts, Z analyst memos, etc.]. Major claims are labeled [E] / [I] / [UV]. Open questions marked [OQ].

**What this teaches:** This case demonstrates [specific lessons for the benchmark]. It's transferable to [category of companies]. It's not transferable to [boundary condition].

This memo answers:
- What was the wedge?
- Who bought?
- How did the sales motion work?
- Why did expansion work?
- What part of this can you copy?
```

#### 2. Core Motion

Explain what problem the company solved and why it mattered.

**Key sections:**

- **Initial wedge:** The specific problem the company started with. Not broad, not vague. Specific.
  - What problem? (be precise)
  - For whom? (buyer and user)
  - Why was this urgent? (why did they buy?)
  - Why this wedge vs. other possibilities? (if the company pivoted, why?)

- **Target buyer and user:** Who actually bought and who used the product?
  - Buyer persona (title, function, pain point, budget)
  - User persona (if different from buyer)
  - Who else in the organization touched the decision?
  - Who blocked and why?

- **Category framing:** How did they position the category?
  - Did they create a new category or enter existing one?
  - How did framing evolve?
  - Key positioning pillars

```markdown
## 2. Core Motion

### Wedge
[Company] started with [specific problem]. The target was [specific buyer], who [specific pain point].

Why this wedge worked:
- [Reason 1: sourced or inferred]
- [Reason 2: sourced or inferred]

[Evidence: quote or fact, labeled [E] or [I]]

### Target Buyer and User
**Economic buyer:** [Title, pain, budget]
**User:** [Title, pain, adoption blocker]
**Influencer/blockers:** [Title, incentive]

### Category Framing
Created / entered the [category] market. Positioned as [positioning pillar 1] and [positioning pillar 2].

Competitors positioned as [comparison]. [Company]'s differentiation: [specific claim], [sourced or [I]].
```

#### 3. Growth System Decomposition

Break down how the company acquired, converted, and expanded customers.

**Key subsections:**

- **Acquisition channels:** Where did customers come from?
  - Inbound vs. outbound
  - Founder-led vs. sales-led
  - Channel evolution
  - Attribution (if available)

- **Conversion mechanics:** How did they move from awareness to closed deal?
  - Sales cycle length
  - Proof points (pilots, POCs, design partners)
  - How proof points evolved
  - Procurement and security path
  - Typical deal size (if available)

- **Trust mechanisms:** How did they build credibility?
  - First customer (if notable)
  - Prestige logos (if applicable)
  - Analyst validation, certifications, compliance (if relevant)
  - Company credibility (founder pedigree, team expertise)

- **Implementation and activation:** How did customers get value?
  - Onboarding motion
  - Services involvement (if any)
  - Time to value
  - Customer success model
  - Deployment model (cloud, on-prem, hybrid)

- **Expansion loop:** How did they grow within existing customers?
  - Expansion mechanisms (seats, usage, new use cases)
  - Expansion motion (land-and-expand, cross-sell, upsell)
  - NRR and retention (if sourced)

```markdown
## 3. Growth System Decomposition

### Acquisition Channels
Early (2018–2019): [Founder-led outbound to X personas]
[Evidence: [E] quote from founder interview at XX:XX]

Mid-market (2020–2021): Added [channel] and [channel]
[Evidence: [I] from job descriptions and [E] from customer timeline]

Current (2022+): [Distribution model]

### Conversion Mechanics
Sales cycle: [X weeks]
Typical deal size: [Range, if sourced; otherwise [UV]]

Proof structure:
- Pilot/POC: [Length, scope, success criteria]
- Design partners: [How many, what they proved]
- References: [When introduced, who]

### Trust Mechanisms
First logo: [Customer], [date], [why they mattered]
[Evidence: [E] if from founder, [I] if inferred]

### Implementation and Deployment
Onboarding: [Model]
Services: [Y%] of implementation
Time to value: [X weeks]
Customer success: [Motion]

### Expansion Loop
NRR: [X%] by [date] [Evidence: [E] investor memo / [I] customer growth / [UV] estimate]

Expansion mechanisms:
- [Mechanism 1]: [Example customer or quote]
- [Mechanism 2]: [Example]
```

#### 4. Unit Economics and Commercial Logic

Explain how the business model works.

**Key sections:**

- **Pricing model:** How do they charge?
  - Public pricing (if available)
  - Actual pricing (if different from public)
  - What changed when and why
  - Pricing power drivers

- **Budget captured:** What budget did they attack?
  - If replacing something: what was it? (spreadsheet, manual process, other vendor)
  - If new budget: what was it drawn from?
  - ROI story (if sourced)

- **ACV and contract size:** What's the unit economics?
  - Estimated or sourced ACV
  - Contract length
  - Volume vs. value (SMB vs. enterprise mix)

- **Gross margin and COGS logic:** Where do costs come from?
  - What drives COGS? (R&D, hosting, services, support)
  - Gross margin progression (if sourced)

- **Payback and expansion logic:** How do economics work over customer lifetime?
  - Estimated payback period
  - Expansion payback

```markdown
## 4. Unit Economics and Commercial Logic

### Pricing Model
Initial: [Model], [price range or tier structure]
[Evidence: [E] from website archive / [I] inferred]

By 2021: [Model change, why]

Pricing power came from: [specific value driver]

### Budget Captured
Replaces: [What they competed with]
Budget owner: [Function, title]
ROI story: [Quantified benefit, if sourced]

Example: [Quote or case study excerpt]

### Estimated Unit Economics
- **ACV:** [Estimate], based on [sourcing]
- **Contract length:** [X years]
- **Payback:** [X months], [evidence quality]
- **NRR:** [X%], [sourced or [UV]]

### Margin Structure
Cost drivers: [R&D / hosting / services / support]
[Evidence-based or estimate]

Gross margin by cohort (if sourced): [figures]
```

#### 5. Sales Cycle Reverse Engineering

Go deep on the sales motion.

**Key sections:**

- **Who bought and why:** Specific personas and pain points
- **Who used and who blocked:** Day 1 user vs. champion vs. blocker
- **Founder-led vs. sales-led evolution:** When did they hire sales?
- **Pilot and POC structure:** What did they ask customers to prove?
- **Proof points and references:** How did they build credibility in the cycle?
- **Procurement and security:** What gates had to be passed?

```markdown
## 5. Sales Cycle Reverse Engineering

### Buyer Persona
Title: [Function, level]
Pain: [Specific problem]
Budget: [Range, owned by buyer or finance]
Procurement: [Self-serve / procurement dept / CEO approval / etc]

Example: [Quote from founder or customer]

### Sales Cycle Motion
**Founder-led phase (2018–2019, ~X customers):**
- Outbound to [persona] at [target companies]
- Pitch: [Key message]
- Cycle length: [X weeks]
- Close rate: [estimate]

**Sales-team phase (2020+):**
- Hired [role] with [background] in [date]
- Changed pitch to [new angle]
- Cycle length: [Y weeks]

### Proof and Pilots
Standard pilot structure:
- Scope: [Use case]
- Length: [X weeks]
- Success metrics: [What they measured]
- Progression to contract: [If closed, terms; if didn't close, why]

Example: [First customer or design partner case]

### Objection-to-Champion Conversion
Common objection: [What they heard]
Response: [How they addressed it]

[Evidence from founder interview or sales methodology if documented]

### Procurement and Security Path
Security requirements: [Typical requests]
Compliance needed: [SOC 2, HIPAA, GDPR, etc. if mentioned]
Approval process: [Typical gates]

Timeline for new enterprise customer: [X weeks from first conversation to signature]
```

#### 6. Implementation and Deployment Model

This is often underestimated as a moat.

**Key sections:**

- **Onboarding sequence:** How do customers get live?
  - First milestone (usually integration)
  - Typical sequence
  - Timeline

- **Integration requirements:** How much glue?
  - Pre-built integrations
  - Custom work required
  - API flexibility

- **Services and forward-deployed teams:** How much does the company do for the customer?
  - % of deals requiring services
  - Cost of services relative to ACV
  - How this changes by segment (SMB vs. enterprise)

- **Customer success model:** How do they keep customers healthy?
  - QBRs, NPS, health monitoring
  - Expansion motion
  - How this scales

- **Time to value:** When does the customer see ROI?
  - Day 1: Initial setup
  - Week 4: First results
  - Quarter 1: Full value

```markdown
## 6. Implementation and Deployment Model

### Onboarding Sequence
**Day 1:** [Key milestone]
**Week 1:** [Milestone]
**Week 4:** [Milestone]
**Go-live:** [Typical timeline, X weeks]

[Evidence from customer case study or job description]

### Services Involvement
[X%] of deals require professional services
[Y%] of implementation cost vs ACV

By customer segment:
- SMB: [Low-touch, self-serve]
- Mid-market: [Moderate services]
- Enterprise: [Heavy services]

### Customer Success Motion
- QBR cadence: [Frequency]
- Health monitoring: [Metrics]
- Expansion motion: [Proactive outreach, triggers]
- Support model: [Tiers, response time]

### Time to Value
- First value: [X weeks] (e.g., "reduced manual work in week 3")
- ROI payback: [Y weeks]
- Full platform value: [Z weeks]
```

#### 7. Why the Company Won

This is the synthesis section. Tie it together.

**Key factors:**

- **Wedge strength:** Did they pick a problem that was urgent and underserved?
- **Timing:** Market maturity, competitive landscape, regulatory changes
- **Product advantage:** What made the product better?
- **Distribution advantage:** Founder credibility, network, channel access
- **Trust advantage:** Brand, compliance, security, certifications
- **Ecosystem advantage:** Partnerships, integrations, community
- **Capital environment:** Timing relative to funding availability

```markdown
## 7. Why the Company Won

### Wedge Strength
The wedge was strong because:
- [Market pain was acute: sourced pain frequency]
- [Competitors were weak: specific gap in competitor offering]
- [Timing: [Market condition] made this urgent now]

### Founder and Team Credibility
[Founder] came from [background], giving credibility in [domain].
This was critical because [why this specific background mattered].

[Evidence: [E] bio / [I] inferred from early customer types]

### Product Advantage
Started with [feature/design] that competitors lacked because [why].

[Evidence or analysis]

### Distribution Advantage
- Network: [Founder had relationships with X]
- Channel: [Built partnership with Y in year Z]
- Community: [Developer traction, if relevant]

### Trust Advantage
Built via [how]: [prestige customers, compliance, analyst validation, etc.]

Timeline: [When they achieved each milestone]

### Capital Timing
Raised in [year] at [valuation/stage] when [market condition].
This timing was critical because [why it mattered: hiring, pricing, acquisition].
```

#### 8. Benchmark Relevance and Transferability Boundaries

Be honest about what this case teaches and what it doesn't.

**Key sections:**

- **What this case demonstrates:** Specific growth mechanic or insight
- **What is broadly transferable:** Conditions where this works in other companies
- **What should not be copied blindly:** Circumstances that are unique to this company
- **What depends on unique market structure:** Timing, competitor behavior, regulatory environment
- **Boundary conditions:** What type of company can replicate this?

```markdown
## 8. Benchmark Relevance and Transferability Boundaries

### What This Case Demonstrates
This company shows that [specific mechanism] can drive [growth outcome] when conditions are [specific conditions].

Example: founder-led sales to [buyer] can achieve [metric] because [why].

### Broadly Transferable
Other companies can replicate [mechanism] if they:
- [ ] Have [similar product advantage]
- [ ] Target [similar buyer profile]
- [ ] Achieve [similar proof point]
- [ ] Deploy [similar sales motion]

### NOT Transferable (Don't Copy Blindly)
- [Unique advantage 1]: This company had [advantage], which required [precondition]
- [Unique advantage 2]: [Advantage] depends on [founder pedigree / market timing / capital access]
- [Risk if copied]: If you try [motion] without [precondition], you'll face [failure mode]

### Boundary Conditions
This motion works for:
- ✅ [Company type]
- ✅ [Buyer profile]
- ⚠️ [Might work, conditions uncertain]
- ❌ [Won't work for this type]
```

#### 9. Factor Analysis (McKinsey-style table)

Create a table of key success factors.

```markdown
## 9. Factor Analysis

| Factor | Evidence | Strength | Transferability | Caveats |
|--------|----------|----------|-----------------|---------|
| Founder expertise in [domain] | [E] founder bio + early customer profile | High | Medium | Depends on domain credibility being valued by buyers |
| [Wedge clarity] | [E] founder interviews + first customer timeline | High | High | Works when problem is acute and underserved |
| [Proof before scale] | [I] customer testimony + contract velocity | Medium | High | Requires small pilot budget from buyer; doesn't work in all categories |
| [Sales motion type] | [E] job descriptions + customer timeline | High | Medium | Founder-led works best for [buyer], harder for [other buyer] |
| [Trust architecture] | [E] prestige logos + [I] contract requirements | Medium | Low | Dependent on analyst coverage and regulatory environment |
| [Pricing model] | [E] public pricing + [UV] actual pricing | Medium | Medium | Works because [margin driver]; risky if unit economics shift |
| [Implementation model] | [I] from customer success motion + [E] case studies | High | High | Services-heavy but scaled via [method]; scalability depends on team growth |
```

#### 10. Risks and Fragilities

What could break this model?

**Key sections:**

- **Competitive threats:** Larger competitor with distribution or cheaper alternative
- **Margin and pricing risks:** What happens if CAC rises or pricing power diminishes?
- **Channel risks:** Over-reliance on partnerships, founder-led sales
- **Customer concentration:** Is success dependent on few large customers?
- **Regulatory or trust risks:** Compliance, privacy, or security requirements

```markdown
## 10. Risks and Fragilities

### Competitive Threat
If [larger competitor] enters with [distribution], the wedge becomes vulnerable because [why].

Mitigation observed: [Company] is moving to [defensibility strategy].

### Margin Risks
ACV growth depends on [expansion mechanism]. If [change], margins compress.

Timeline risk: [When this becomes acute]

### Channel Risk
Early growth (2018–2020) depended heavily on [founder credibility / specific partnership].
Mitigation: [How they diversified]

### Customer Concentration
Top 10 customers: [X%] of revenue? [Data quality: [E] if sourced, [UV] if estimate]

### Regulatory/Trust Risk
Upcoming [regulation / standard] may require [compliance change].
This company is [well-positioned / vulnerable] because [why].
```

#### 11. Final Benchmark Assessment

Conclude with tier recommendation and next steps.

```markdown
## 11. Final Benchmark Assessment

### Tier Recommendation
**Tier 1 — Core benchmark**

**Why included:**
- Demonstrates [specific mechanism] that applies to [broader category]
- Strong evidence quality: [X primary sources, Y sourced facts]
- Clear growth machine: [Mechanism in one sentence]

**Why not higher/lower:**
- Not Tier 0 because [boundary condition]
- Not Tier 2 because [why it's core, not boundary case]

### What This Memo Proves
- [Specific growth law or pattern demonstrated]
- [Question answered in the benchmark]
- [Insight not obvious before]

### What Remains Uncertain
- [ ] [Open question 1]: [Why it matters]
- [ ] [Open question 2]: [Evidence quality is [UV] / [OQ]]

[These should have been listed in TODO-sources.md and are expected]

### Future Research
To increase confidence:
- [ ] [Specific verification step]
- [ ] [Source to find]
- [ ] [Claim to test]

### Synthesis Status
✅ Growth machine explained
✅ Evidence labeled
✅ Open questions explicit
✅ Transferability boundaries clear
✅ Ready for meta-synthesis layer
```

---

## Deliverable 3: Slides Outline

**File:** `<company>-playbook-slides-outline.md`

If you want to present this research, structure it as a presentation.

**Suggested structure:**

```markdown
# [Company] Playbook — Slides Outline

## Slide 1: Title Slide
[Company] Growth Playbook: Reverse-Engineering [Mechanism]
Benchmark Research
[Date]

## Slide 2: Company Overview
- What it does
- Scale by year X
- Why it's in the benchmark

## Slide 3: The Wedge
- Problem solved
- Target buyer
- Why this was urgent

## Slide 4–5: Growth Mechanics (split by phase)
- Acquisition channels
- Conversion motion
- Trust mechanisms

## Slide 6: Unit Economics
- Pricing model
- ACV / contract size
- Budget captured

## Slide 7: Sales Cycle
- Buyer journey
- Proof mechanics
- Typical cycle

## Slide 8: Implementation
- Onboarding
- Time to value
- Services model

## Slide 9: Expansion Logic
- NRR mechanism
- Expansion motion
- Retention

## Slide 10: Why They Won
- Key competitive advantages
- Market timing
- Team/founder credibility

## Slide 11: Transferability
- What to copy
- What to adapt
- What to avoid

## Slide 12: Benchmark Lessons
- Specific pattern this demonstrates
- Prevalence in other companies
- Preconditions for replication

## Slide 13: Questions
```

## Quality Gate: Company Synthesis Complete

Move to meta-synthesis when:

- [ ] Research brief exists and is clear
- [ ] Playbook analysis addresses all 11 sections
- [ ] Evidence and inference clearly labeled
- [ ] Major claims sourced (with [E], [I], [UV], [OQ] labels)
- [ ] Open questions explicit
- [ ] Transferability boundaries explicit
- [ ] Slides outline is structured
- [ ] No generic summary language ("Company X helps teams...")
- [ ] Growth machine is explained, not just described

## Common Synthesis Mistakes

1. **Mixing phases:** Starting to compare with other companies or extract laws (that's meta-synthesis)
2. **Generic language:** "Leading platform," "helping teams" — be specific about mechanism
3. **Unlabeled inference:** If you infer something, mark it [I]
4. **Treating public pricing as reality:** Often actual pricing differs; note the difference
5. **Overfitting to one source:** Balance multiple sources; if only one source says something, mark it [UV]
6. **Not explaining "why":** "They grew" is not as valuable as "They grew because [mechanism]"
7. **Forgetting non-transferable advantages:** What depends on founder credibility, timing, or market structure?

## Working with the Agent on Synthesis

**Effective prompts:**

1. **"Produce a full reverse-engineering memo using this source archive"**
   - Provide: paths to source notes, company.md, TODO-sources.md
   - Instruct: "Label all claims. Focus on growth machine, not generic description."

2. **"I have a draft memo. Help me fill gaps and check evidence quality"**
   - Provide: draft memo + source archive
   - Instruct: "Mark claims that lack sources. Suggest what to verify."

3. **"Extract a factor analysis table for this company"**
   - Provide: company memo + specific factors you care about
   - Instruct: "Use the source archive to score each factor."

4. **"Help me rewrite this section to be more specific"**
   - Provide: weak section + source references
   - Instruct: "Use these sources to replace vague language with specific mechanisms."

## Timeline

For **one company** (source harvest already done):
- Drafting full memo: 3–4 hours
- Revising for evidence quality: 1–2 hours
- Writing slides outline: 1 hour
- **Total:** ~5–7 hours per company

For **8 companies:** ~40–56 hours or 1–2 weeks (focused work)

## Next: Meta-Synthesis

When you have 5+ company memos complete, move to **WORKFLOW-META-SYNTHESIS.md**.

You'll extract cross-company patterns, growth laws, and archetypes that appear across the benchmark set.
