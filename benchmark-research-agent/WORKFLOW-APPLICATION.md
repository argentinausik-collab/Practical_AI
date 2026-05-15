# Phase 4: Application Layer Workflow

**Goal:** Create private recommendations for your organization about what to copy, adapt, reject, and sequence.

Do **not** start the application layer until meta-synthesis is complete. Application requires understanding cross-company patterns and boundaries.

**Important:** Keep this layer private if you plan to publish the benchmark research publicly. The application layer is for internal use only.

## Prerequisites

Before application:
- Meta-synthesis is complete (growth laws, sales laws, archetypes, pattern matrix, cross-insights)
- You've defined your target context (company stage, market, product category, team size, etc.)
- You understand your organization's constraints (capital, team, timing, competitive position)

## Output Structure

```
synthesis-phase/application/
  application-memo.md                    # Main recommendations
  application-slides-outline.md          # Presentation for internal stakeholders
  priority-matrix.md                     # Sequencing and phasing
  do-copy-dont-copy.md                   # Explicit matrix of what to replicate
  sequencing-roadmap.md                  # Phased implementation plan
```

## Deliverable 1: Application Memo

**File:** `application-memo.md`

This is a 5–8 page internal memo explaining what your organization should do based on the benchmark.

**Structure:**

```markdown
# Application Memo: [Your Company/Product] Growth Strategy Based on [Industry] Benchmark

## Context

### Our company
- Stage: [Seed / Series A / growth-stage]
- Current product: [Brief description]
- Current revenue: [ARR / MRR]
- Team size: [Sales, product, operations, etc.]
- Market position: [Category leader / emerging / late entrant]

### Our benchmark
Based on research of [X] fast-growing companies in [industry]:
- Average growth rate: X% YoY
- Dominant patterns: [Law 1], [Law 2], [Law 3]
- Dominant archetypes: [Archetype 1], [Archetype 2]

### Our competitive position
- We're most like: [Company from benchmark] because [why]
- Our unique advantage: [vs. benchmark companies]
- Our constraint: [vs. benchmark companies]

## What We Should Copy

### Pattern 1: [Name from growth/sales laws]

**Why the benchmark companies did it:**
[Why this works, backed by benchmark evidence]

**How we should copy it:**
[Specific adaptation for our company]

**Timeline:**
[When to implement]

**Team/resource required:**
[What we need]

**Expected outcome:**
[What we should see if we execute well]

**Risks if we do this:**
[Things that could go wrong]

### Pattern 2: [Another law/archetype]
[Same structure]

### Pattern 3: [Another law/archetype]
[Same structure]

## What We Should Adapt

### Pattern 1: [Benchmark pattern that needs modification]

**Why it worked there:**
[Specific benchmark example]

**Why we can't copy it directly:**
[Constraint 1: our stage / market / team]
[Constraint 2: our competitive position]

**How we should adapt it:**
[Specific modification for our context]

**Timeline:**
[When]

**Team/resource required:**
[What we need]

**Expected outcome:**
[What success looks like]

### Pattern 2: [Another adaptation]
[Same structure]

## What We Should Explicitly NOT Copy

### Pattern 1: [Benchmark pattern]

**Why it worked for [Company]:**
[Specific advantage that company had]

**Why we shouldn't copy it:**
[Specific reason it won't work for us]

### Pattern 2: [Another pattern to reject]
[Same structure]

**Examples:**
- "[Company] used founder-led sales for first 50 customers, then hired VP Sales." → We should NOT replicate this hiring step at 50 customers because [our constraint]. Instead, we should [our alternative].

- "[Company] achieved compliance-as-GTM advantage by emphasizing SOC 2." → We should NOT rely on this because [our market doesn't care / we're late / etc.]. Instead, we should [our advantage].

## Sequencing and Phasing

[See DELIVERABLE 2: Priority Matrix and DELIVERABLE 4: Sequencing Roadmap below]

## Prerequisites and Preconditions

For each recommendation, identify preconditions:

| Recommendation | Precondition 1 | Precondition 2 | Precondition 3 | Status |
|---|---|---|---|---|
| [Pattern 1] | We need [X] | We need [Y] | Timeline allows [Z] | ✅ Met / ⚠️ Partial / ❌ Not met |
| [Pattern 2] | [Precondition] | [Precondition] | [Precondition] | [Status] |

## Resource and Capability Gaps

What we don't have that the benchmark companies had:

| Gap | Impact | Mitigation |
|-----|--------|-----------|
| [Founder track record in category] | Affects credibility in prestige-first GTM | Hire VP Sales with [background] |
| [Existing distribution network] | Slows inbound motion | Invest in outbound / partner channel |
| [Deep compliance expertise] | Compliance can't be GTM advantage | ... |

## Timeline and Phasing

**Phase 1 (Next 3 months):** Implement [Pattern 1] and [Pattern 2]
- Rationale: [Why these first]
- Success metrics: [How we measure]
- Team: [Who owns]

**Phase 2 (Months 4–6):** Implement [Pattern 3]
- Rationale: [Why after Phase 1]
- Success metrics: [How we measure]
- Team: [Who owns]

**Phase 3 (Months 7–12):** Adapt [Pattern 4]
- Rationale: [Why after Phase 2]
- Success metrics: [How we measure]
- Team: [Who owns]

## Risks and Failure Modes

For each major recommendation, anticipate failures:

| Recommendation | Failure mode | Signal we're failing | Mitigation |
|---|---|---|---|
| [Pattern 1] | [What could go wrong] | [Early warning sign] | [Contingency] |
| [Pattern 2] | [Failure mode] | [Signal] | [Mitigation] |

## Success Metrics

How do we know the application is working?

| Metric | Benchmark | Target | Timeline |
|--------|-----------|--------|----------|
| Sales cycle (weeks) | [Benchmark average] | [Our target] | [By when] |
| NRR | [Benchmark average] | [Our target] | [By when] |
| CAC payback (months) | [Benchmark] | [Our target] | [By when] |
| Time to first customer | [Benchmark] | [Our target] | [By when] |

## When to Pivot

If we see these signals, we should reconsider our application:
- [ ] [Signal 1]: [What it means]
- [ ] [Signal 2]: [What it means]
- [ ] [Signal 3]: [What it means]

## Appendix: Reference to Benchmark Memos

For each recommendation, link back to source:
- [Pattern 1]: See [Company]-playbook-analysis.md, section [N]
- [Pattern 2]: See growth-laws.md / sales-laws.md for [law name]
- [Pattern 3]: See archetypes.md for [archetype]
```

## Deliverable 2: Priority Matrix

**File:** `priority-matrix.md`

Decide which recommendations to pursue first and in what sequence.

**Structure:**

```markdown
# Priority Matrix: Sequencing Growth Pattern Implementation

## Framework

Two dimensions:
1. **Impact:** How much will this move our growth needle?
2. **Effort:** How much investment (time, money, team) do we need?

Matrix:

```
         Low Effort  |  High Effort
   _________________|________________
   H | Quick wins   |  Strategic
   i |              |  investments
   g |              |
   h | Implement    |  Plan ahead
   | these first   |
   I |              |
   m |______________|________________
   p | Avoid        |  Don't do
   a | Low value    |  (unless forced)
   c |              |
   t |              |
   ```

## Positioning Each Recommendation

| Pattern | Impact | Effort | Quadrant | Rationale | Priority |
|---------|--------|--------|----------|-----------|----------|
| [Pattern 1] | High | Low | Quick win | [Why] | 1 |
| [Pattern 2] | High | High | Strategic | [Why] | 2 |
| [Pattern 3] | Medium | Low | Quick win | [Why] | 3 |
| [Pattern 4] | Medium | High | Plan ahead | [Why] | 4 |
| [Pattern 5] | Low | Low | Avoid | [Why] | 5 |

## Detailed Assessment

### Quick Wins (High Impact, Low Effort)

**[Pattern 1]**
- **Impact:** [Metric movement: what we expect]
- **Effort:** [What it requires]
- **Timeline:** [How long to implement]
- **Owner:** [Who leads]
- **Success metric:** [How we measure]
- **Start date:** [Recommended]

### Strategic Investments (High Impact, High Effort)

**[Pattern 2]**
- **Impact:** [Large metric movement]
- **Effort:** [Significant resources]
- **Timeline:** [Longer horizon]
- **Owner:** [Cross-functional]
- **Phasing:** [Break into sub-phases]
- **Start date:** [After quick wins establish foundation]

### Postponements (Low Impact or High Effort)

**[Pattern 4]**
- **Why postpone:** [Constraint we face]
- **When to revisit:** [Conditions]
- **What needs to change:** [Before we attempt]

## Sequencing Logic

**Why this order?**

1. **First:** Quick wins build momentum and credibility for harder work
2. **Second:** Strategic investments require team focus (only after quick wins are running)
3. **Third:** Postponements remain contingent on [conditions]

## Checkpoints

**After 3 months:** Review progress on Quick wins
- [ ] Metrics moving as expected?
- [ ] Ready to start Strategic investments?
- [ ] Need to adjust approach?

**After 6 months:** Checkpoint on Strategic investments
- [ ] Progress on target?
- [ ] Need more resources?
- [ ] Pivot to different pattern?

**After 12 months:** Full review
- [ ] Achieved target metrics?
- [ ] What worked vs. didn't?
- [ ] What to continue vs. stop?
```

## Deliverable 3: Do-Copy / Don't-Copy Matrix

**File:** `do-copy-dont-copy.md`

Create an explicit matrix for every major pattern in the benchmark.

**Structure:**

```markdown
# Do Copy / Don't Copy: Explicit Recommendations

## Quick Reference Matrix

| Pattern | Do Copy | Adapt | Don't Copy | Our Status |
|---------|---------|-------|-----------|-----------|
| [Law 1] | ✅ | | | [Our version of it] |
| [Law 2] | | ✅ | | [How we adapt it] |
| [Law 3] | | | ❌ | [Our reason to reject] |
| [Archetype 1] | ✅ | | | [We are this archetype] |
| [Archetype 2] | | ✅ | | [We are hybrid] |

## Detailed Guidance

### DO COPY: Law 1 — [Name]

**What it is:**
[Description from benchmark]

**Why it worked:**
[Why benchmark companies succeeded with this]

**How we should implement it:**
[Specific steps for our context]

**Timeline:**
[When to start]

**Metrics of success:**
[What we measure]

**Example from benchmark:**
[Company] did [X] → achieved [Y]

---

### DO COPY: Growth Law 2 — [Name]

[Same structure]

---

### ADAPT: Law N — [Name]

**What it is (original):**
[Benchmark version]

**Why benchmark companies could do it:**
[Their advantage]

**Why we can't do it exactly:**
[Our constraint]

**How we should adapt it:**
[Our version]

**Example adaptation:**
[Benchmark company] → [Our modification]

**Timeline:**
[When]

**Metrics:**
[What success looks like]

---

### DON'T COPY: Pattern Y — [Name]

**Why benchmark companies did it:**
[Their rationale]

**Why they succeeded:**
[Their specific advantage]

**Why we shouldn't:**
[Specific reason]

**What to do instead:**
[Our alternative]

**Example:**
[Benchmark company] did [X], which worked because [Y]. We shouldn't because [Z]. Instead, we should [A].

---

## Patterns by Category

### GTM Patterns (Sales and Distribution)

#### DO COPY
- [Law/Pattern]: [Brief rationale]
- [Law/Pattern]: [Brief rationale]

#### ADAPT
- [Law/Pattern]: [How we adapt]
- [Law/Pattern]: [How we adapt]

#### DON'T COPY
- [Law/Pattern]: [Why not]
- [Law/Pattern]: [Why not]

### Product and Implementation Patterns

[Same format]

### Pricing and Economics Patterns

[Same format]

### Expansion and Retention Patterns

[Same format]

### Org and Hiring Patterns

[Same format]
```

## Deliverable 4: Sequencing Roadmap

**File:** `sequencing-roadmap.md`

A phased implementation plan with specific milestones and timelines.

**Structure:**

```markdown
# Sequencing Roadmap: Implementation Timeline

## Overview

**Today (Month 0):** Current state
**Month 3:** [Milestone 1]
**Month 6:** [Milestone 2]
**Month 12:** [Milestone 3]
**Year 2:** [Longer-term vision]

## Phase 1: Foundation (Months 1–3)

**Goal:** Establish the core motion that benchmark companies used.

### Initiative 1: [Pattern 1]
- **What:** [Specific action]
- **Why first:** [Logical sequence]
- **Owner:** [Name, role]
- **Resources:** [Team, budget]
- **Success metric:** [Measure]
- **Target completion:** [Date]
- **Dependencies:** [What needs to be true]
- **Risk:** [What could go wrong]

### Initiative 2: [Pattern 2]
[Same structure]

### Checkpoint (End of Month 3)
- [ ] Metric 1 moving?
- [ ] Team aligned?
- [ ] Ready for Phase 2?

---

## Phase 2: Expansion (Months 4–6)

**Goal:** Layer in expansion mechanisms that scale revenue within customers.

### Initiative 1: [Pattern 3]
[Structure]

### Initiative 2: [Pattern 4]
[Structure]

### Initiative 3: [Supporting motion]
[Structure]

### Checkpoint (End of Month 6)
- [ ] NRR at target?
- [ ] Retention improving?
- [ ] Ready for Phase 3?

---

## Phase 3: Scale (Months 7–12)

**Goal:** Build systems that let patterns run at scale.

### Initiative 1: [Sales infrastructure]
[Structure]

### Initiative 2: [Customer success model]
[Structure]

### Initiative 3: [Product/expansion features]
[Structure]

### Checkpoint (End of Month 12)
- [ ] All metrics at target?
- [ ] Systems repeatable?
- [ ] Sustainable growth model?

---

## Year 2+: Optimization and New Patterns

**Goal:** Optimize unit economics and test new expansion/acquisition channels.

[Longer-term roadmap]

---

## Cross-Initiative Dependencies

```
Phase 1          Phase 2          Phase 3
|                |                |
Initiative 1 ----+---- Initiative 2 (depends on 1)
|                      |
Initiative 2 ----+---- Initiative 3 (depends on 2)
|
(Independent)
```

[Chart dependencies]

---

## Resource Allocation by Phase

### Phase 1 (Months 1–3)
- Sales leadership: [50%]
- Product: [20%]
- Marketing: [30%]
- **Total headcount needed:** [X]
- **Budget:** $[Y]

### Phase 2 (Months 4–6)
[Allocation]

### Phase 3 (Months 7–12)
[Allocation]

---

## Contingencies and Go/No-Go Decisions

### End of Month 3 Decision Point
**If metric 1 < target:** We have 2 options
- Option A: Double down on [initiative], adjust timeline
- Option B: Pivot to [alternative pattern]

**If metric 2 > target:** Great, accelerate to Phase 2

---

## Success Metrics by Phase

| Phase | Metric | Target | Commentary |
|-------|--------|--------|-----------|
| 1 | Closed deals from new motion | [X] | Validates wedge and motion |
| 1 | Sales cycle | [X weeks] | Shows motion is repeatable |
| 2 | NRR | [X%] | Validates expansion mechanism |
| 2 | Retention/Churn | [X% monthly] | Validates product/implementation |
| 3 | CAC payback | [X months] | Unit economics sustainable |
| 3 | Revenue growth | [X% QoQ] | Motion scales |

---

## Assumption Validation

### Key Assumptions
1. Our buyer matches [Benchmark buyer]: **Test by:** [How]
2. Wedge applies to our market: **Test by:** [How]
3. Expansion mechanism works for us: **Test by:** [How]

### When to Kill the Plan
If any of these happen, we revisit:
- [ ] Benchmark pattern isn't resonating with prospects (by Month 2)
- [ ] Cycle time isn't improving after [Initiative 1] (by Month 3)
- [ ] NRR isn't moving after [Initiative 2] (by Month 6)

---

## Learning and Iteration

Each phase generates learnings that might change the next phase:

**Phase 1 learnings:** [What will we learn]
- → **Implication for Phase 2:** [How it changes plans]

**Phase 2 learnings:** [What will we learn]
- → **Implication for Phase 3:** [How it changes plans]
```

## Quality Gate: Application Complete

Move to publishing (if applicable) when:

- [ ] All recommendations have preconditions listed
- [ ] Do/Don't copy is explicit with rationale
- [ ] Sequencing is justified (why this order?)
- [ ] Success metrics are specific and measurable
- [ ] Risks are called out per recommendation
- [ ] Failure modes and contingencies are documented
- [ ] Team alignment on roadmap
- [ ] Checkpoint dates are set and ownership assigned

## Common Application Mistakes

1. **Recommending the opposite of the benchmark without admitting it.** If you're doing X and the benchmark says Y, explicitly explain why.
2. **Over-personalizing the application.** Some patterns are broadly true; don't reject them just because your founder has different experience.
3. **Under-sequencing.** If you try to implement everything at once, nothing works. Sequence deliberately.
4. **Ignoring preconditions.** Recommending a pattern that needs preconditions you don't have is cargo-culting.
5. **Not setting checkpoints.** You need to know 3 months in if your application is working.
6. **Mixing public and private layers.** If publishing the benchmark, keep application recommendations private.

## Working with the Agent on Application

**Effective prompts:**

1. **"Create an application memo for our company based on this benchmark"**
   - Provide: Your company context + full meta-synthesis
   - Instruct: "Be specific about what we should copy, adapt, and reject. Label preconditions."

2. **"Build a priority matrix for these recommendations"**
   - Provide: Draft recommendations + resource constraints
   - Instruct: "Score by impact and effort. Explain sequencing."

3. **"Create a sequencing roadmap with milestones and checkpoints"**
   - Provide: Applications recommendations + company context
   - Instruct: "Break into quarters with specific milestones and go/no-go decision points."

4. **"Help me identify preconditions for [specific recommendation]"**
   - Provide: The recommendation + your company context
   - Instruct: "What must be true before we attempt this? Where might we fail?"

## Timeline

For a complete application layer:
- Application memo: 3–4 hours
- Priority matrix: 1–2 hours
- Do/Don't copy matrix: 2–3 hours
- Sequencing roadmap: 2–3 hours
- **Total:** ~8–12 hours

## Next Steps

1. **Share with leadership:** Get alignment on strategy
2. **Break into OKRs:** Turn roadmap into quarterly goals
3. **Assign ownership:** Each initiative needs an owner
4. **Set checkpoints:** Monthly or quarterly reviews of progress
5. **Iterate:** As you execute, learnings will change the plan

If you're publishing the benchmark research, keep this layer private.
