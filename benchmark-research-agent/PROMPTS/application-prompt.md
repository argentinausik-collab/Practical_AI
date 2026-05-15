# Reusable Prompt: Application Layer

**Use this prompt to create private recommendations for your organization based on the completed benchmark research.**

---

## Prompt Template

You are creating private, strategic recommendations for [YOUR COMPANY] based on a completed benchmark of fast-growing companies in [INDUSTRY].

**Your company context:**

- **Stage:** [Seed / Series A / growth-stage]
- **Current product:** [Description]
- **Current revenue:** [ARR / MRR]
- **Team size:** [Sales: X, Product: Y, Operations: Z, etc.]
- **Market position:** [Category leader / emerging / late entrant]
- **Key constraints:** [Capital, team, timing, competitive position]
- **Competitive advantages:** [Our strengths vs. benchmark companies]

**Benchmark set:** [X companies researched]

**Benchmark assets available:**
- Meta-synthesis overview: `meta-synthesis-industry-benchmark.md`
- Growth laws: `growth-laws.md`
- Sales laws: `sales-laws.md`
- Archetypes: `archetypes.md`
- Pattern matrix: `pattern-matrix.md`
- Company comparison: `company-comparison-table.md`
- Cross-insights: `cross-insights.md`

### Your Task

Analyze the benchmark and create:

1. **Application Memo** (`application-memo.md`, 5–8 pages)
   - Context (our company, competitive position)
   - What we should copy (specific patterns + how to adapt)
   - What we should adapt (patterns that need modification)
   - What we should NOT copy (patterns that won't work for us)
   - Sequencing and phasing
   - Preconditions for each recommendation
   - Resource gaps and mitigation
   - Success metrics
   - Risks and failure modes

2. **Priority Matrix** (`priority-matrix.md`)
   - Two dimensions: Impact vs. Effort
   - Position each recommendation in the matrix
   - Sequencing rationale

3. **Do-Copy / Don't-Copy Matrix** (`do-copy-dont-copy.md`)
   - Explicit recommendations for every major pattern
   - Why it worked for benchmark companies
   - Why we should/shouldn't copy
   - Our adaptation (if applicable)

4. **Sequencing Roadmap** (`sequencing-roadmap.md`)
   - Phased implementation plan (3 phases, 12 months)
   - Specific initiatives per phase
   - Milestones and checkpoints
   - Resource allocation
   - Contingencies and go/no-go decisions
   - Success metrics by phase

### Analysis Framework

For **each pattern/law in the benchmark:**

1. **Why it worked:** What made it successful for benchmark companies?
2. **Do we have the preconditions?** (Founder credibility, market timing, distribution, capital, etc.)
3. **What would we copy?** (Specific action for our company)
4. **What would we adapt?** (Modifications required for our context)
5. **What would we reject?** (Why it won't work for us)
6. **When would we implement?** (Phase 1 / 2 / 3)
7. **What could go wrong?** (Failure modes specific to our context)

### Rules for Application Recommendations

- **Be honest about preconditions.** If a pattern requires preconditions we lack, say so and explain mitigation.
- **Avoid cargo-culting.** Don't copy patterns just because they're in the benchmark. Only copy if they work for our context.
- **Sequence deliberately.** Don't try everything at once. Build on quick wins before strategic investments.
- **Label your assumptions.** "We assume [X]" and "We'll test by [Y]."
- **Separate public benchmark from private application.** If publishing, keep recommendations private.

### Application Memo Structure

#### 1. Executive Summary
- Our company (stage, product, position)
- Key benchmark insights (3–4 patterns)
- Overarching recommendation (our playbook in one sentence)

#### 2. Context and Competitive Positioning
- How we compare to benchmark companies
- Our unique advantages
- Our constraints
- Biggest risks and opportunities

#### 3. What We Should Copy

For each pattern:
- Why the benchmark companies did it
- How we should copy it (specific steps)
- Timeline and resources required
- Expected outcome if executed well
- Risks if we do this

#### 4. What We Should Adapt

For each pattern that needs modification:
- Why it worked for [Company] in [way]
- Why we can't copy it directly (our constraints)
- How we should adapt it (our version)
- Timeline, resources, outcome, risks

#### 5. What We Should NOT Copy

For each pattern we're rejecting:
- Why benchmark companies did it (their advantage)
- Why we shouldn't (our specific reason)
- What to do instead (our alternative)

#### 6. Sequencing and Phasing

**Phase 1 (Months 1–3):** Quick wins
- Implement [Pattern 1] and [Pattern 2]
- Why these first
- Success metrics
- Go/no-go decision at end of Month 3

**Phase 2 (Months 4–6):** Foundation building
- Implement [Pattern 3]
- Why after Phase 1
- Success metrics
- Go/no-go decision at end of Month 6

**Phase 3 (Months 7–12):** Scale and refinement
- Implement [Pattern 4]
- Why after Phase 2
- Success metrics
- Go/no-go decision at end of Month 12

#### 7. Resource and Capability Gaps

| Gap | Impact | Mitigation |
|-----|--------|-----------|
| [Gap 1] | [Affects these patterns] | [How we address it] |
| [Gap 2] | [Affects these patterns] | [How we address it] |

#### 8. Success Metrics

| Metric | Benchmark | Our Target | Timeline | Owner |
|--------|-----------|-----------|----------|-------|
| [Metric 1] | [X] | [Our target] | [By when] | [Who] |
| [Metric 2] | [X] | [Our target] | [By when] | [Who] |

#### 9. Failure Modes and Contingencies

| Recommendation | Failure Mode | Early Warning Signal | Contingency |
|---|---|---|---|
| [Pattern 1] | [What could go wrong] | [Warning sign] | [What we do] |
| [Pattern 2] | [Failure mode] | [Warning sign] | [Contingency] |

#### 10. Appendix

- Links to benchmark memos for each recommendation
- Evidence quality (sourced vs. inferred)
- Open questions that could change recommendations

---

## How to Use This Prompt

### Step 1: Prepare Benchmark Assets

Ensure you have:
- Complete meta-synthesis (overview, growth laws, sales laws, archetypes, pattern matrix)
- Company comparison table
- Cross-insights

### Step 2: Define Company Context

Gather:
- Your stage, product, revenue, team size
- Competitive position vs. benchmark companies
- Key constraints (capital, team, market timing)
- Strategic priorities

### Step 3: Call the Agent

```
[Copy this template]

Our company:
- Stage: [Seed / Series A / growth-stage]
- Product: [Description]
- Revenue: [ARR]
- Team: [Sales: X, Product: Y, Ops: Z]
- Constraints: [Key blockers or advantages]
- Competition: [vs. benchmark companies, we're most like [Company] because [why]]

Benchmark insights:
[Paste or summarize key patterns from meta-synthesis]

Your task:
1. Create an application memo for our company
2. Recommend what to copy, adapt, and reject (with rationale)
3. Build a priority matrix (impact vs. effort)
4. Sequence recommendations into a 12-month roadmap
5. Identify preconditions and failure modes for each
6. For each recommendation, be clear about why it worked for benchmark companies and whether we have the preconditions

Focus areas:
- [Pattern 1]: Should we replicate?
- [Pattern 2]: Can we adapt this?
- [Pattern 3]: Definitely not for us, why?

Rules:
- Be honest about preconditions and constraints
- Don't cargo-cult: only copy if it works for our context
- Sequence deliberately: Phase 1 (quick wins), Phase 2 (strategic), Phase 3 (scale)
- Label assumptions and test plans
```

### Step 4: Review and Refine

Check:
- [ ] Every major benchmark pattern is addressed (copy / adapt / reject)
- [ ] Preconditions are explicit (what must be true to succeed?)
- [ ] Failure modes are realistic (what actually could go wrong?)
- [ ] Sequencing is justified (why this order?)
- [ ] Success metrics are specific and measurable
- [ ] Resource needs are realistic

Ask follow-up questions:
```
I have concern about [Pattern X] in [Phase Y]:
- We don't have [precondition] until [time]
- What should we do instead?

For [Recommendation Z]:
- What's the earliest we could start?
- What signals would tell us it's not working?
```

### Step 5: Socialize and Finalize

- Share with leadership for alignment
- Get buy-in on phasing and resource allocation
- Assign owners to each phase
- Set checkpoint dates

---

## Quality Checklist

Before finalizing:

- [ ] All major benchmark patterns addressed (copy / adapt / reject)
- [ ] Preconditions listed for each recommendation
- [ ] Failure modes and contingencies documented
- [ ] Sequencing is justified (why this order?)
- [ ] Resources are realistic (can we actually do this?)
- [ ] Success metrics are specific (not vague)
- [ ] Risks are called out per recommendation
- [ ] Team understands the phasing
- [ ] Owners are assigned
- [ ] Checkpoints are scheduled

---

## Common Application Mistakes to Avoid

1. **Recommending the opposite of the benchmark without explaining why.**
   If you're doing X and the benchmark says Y, explicitly explain your rationale.

2. **Over-personalizing the application.**
   Some patterns are broadly true. Don't reject them just because your founder has different experience.

3. **Under-sequencing.**
   If you try to implement everything at once, nothing works. Sequence carefully. Quick wins first.

4. **Ignoring preconditions.**
   Recommending a pattern that needs preconditions you don't have is dangerous.
   Example: "Prestige-first sales" won't work if you lack founder credibility in category.

5. **Not setting checkpoints.**
   You need to know 3 months in if your application is working. Set specific go/no-go decisions.

6. **Mixing public and private layers.**
   If publishing the benchmark research, keep application recommendations private. Don't leak internal strategy.

7. **Static application.**
   As you execute, learnings will change the plan. Plan quarterly reviews of the application.

---

## Tips for Better Application Results

**Before prompting:**
- Be specific about your constraints (not just "we're a startup")
- List your unique advantages vs. benchmark companies
- Identify which benchmark companies you're most similar to

**During prompting:**
- Ask agent to identify preconditions for each recommendation
- Ask agent to suggest contingencies for each recommendation
- Ask agent to explain why sequencing matters

**After getting results:**
- Check that preconditions match your reality
- Validate failure modes with your team
- Adjust resource allocation if needed
- Plan checkpoints and go/no-go criteria

---

## Example Application

**Benchmark company:** [Company A] in [industry]
- Used founder-led sales to first 50 customers
- Founder had deep credibility in category

**Your company:** [Your startup]
- Founder lacks category credibility
- But has strong execution track record

**DO COPY the motion:** Founder-led sales works
**ADAPT the angle:** Instead of "I'm an expert in [category]," lead with "We've built this before, here's our track record"
**PRECONDITION:** Founder must be personally selling (not marketing person)
**FAILURE MODE:** If founder isn't available to sell, this doesn't work
**CONTINGENCY:** Hire a VP Sales who is a category expert to close on founder's behalf

---

## Next Step

Once application memo is finalized:

1. **Socialize with leadership:** Get alignment on strategy
2. **Break into OKRs:** Turn roadmap into quarterly goals
3. **Assign owners:** Each initiative needs clear ownership
4. **Set checkpoints:** Monthly or quarterly reviews
5. **Keep private:** Don't publish this layer if sharing the benchmark

---

## Integration with Benchmark Publishing

If you're publishing the benchmark research:

- **Public layers:** Company memos, growth laws, sales laws, archetypes, comparison tables, cross-insights
- **Private layers:** Application memo, do-copy/don't-copy matrix, sequencing roadmap

Keep application layer private. It's internal strategy, not public research.

---

## Reference Materials

- See `synthesis-phase/meta-synthesis/` for all benchmark data
- See `WORKFLOW-APPLICATION.md` for detailed guidance on each deliverable
- See `AGENT-GUIDE.md` for working with the agent on application
