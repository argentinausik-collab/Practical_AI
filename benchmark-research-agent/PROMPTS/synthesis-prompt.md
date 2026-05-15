# Reusable Prompt: Company Synthesis

**Use this prompt to produce a strategy-grade reverse-engineering memo for one benchmark company using the structured source archive.**

---

## Prompt Template

You are producing a strategy-grade reverse-engineering memo for one benchmark company using the structured source archive already collected.

**Industry:** [INDUSTRY]

**Company:** [COMPANY]

**Source archive location:** `source-harvest-phase/<company>/`

### Your Task

Explain:
- The company's growth machine (not just what it does)
- Why it worked (timing, wedge, team, market)
- How the commercial logic worked (pricing, unit economics, expansion)
- What the case demonstrates for the benchmark
- What is broadly transferable to similar companies
- What should not be copied blindly

### Deliverables

Produce two documents:

1. **`<company>-playbook-analysis.md`** — Full reverse-engineering memo (8–15 pages)
2. **`<company>-playbook-slides-outline.md`** — Presentation structure

### Standard Memo Sections

Your memo should follow this structure:

#### 1. Executive Summary (3–4 paragraphs)
- What is the company?
- Why is it in the benchmark?
- What is the core growth interpretation?
- What is sourced vs. inferred vs. uncertain?
- What is this case good for teaching?

#### 2. Core Motion
- **Wedge:** The specific problem they started with, for whom, why it was urgent
- **Target buyer and user:** Who actually bought and who used the product
- **Category framing:** How they positioned the category

#### 3. Growth System Decomposition
- **Acquisition channels:** Where did customers come from?
- **Conversion mechanics:** How did they move from awareness to closed deal?
- **Trust mechanisms:** How did they build credibility?
- **Implementation and activation:** How did customers get value?
- **Expansion loop:** How did they grow within existing customers?

#### 4. Unit Economics and Commercial Logic
- **Pricing model:** How do they charge? Did it change?
- **Budget captured:** What budget did they attack? What was the ROI story?
- **ACV and contract size:** What's the unit economics?
- **Gross margin and COGS logic:** Where do costs come from?
- **Payback and expansion logic:** Customer lifetime value

#### 5. Sales Cycle Reverse Engineering
- **Who bought and why:** Specific personas and pain points
- **Who used and who blocked:** Day 1 user vs. champion vs. blocker
- **Founder-led vs. sales-led evolution:** When did they hire sales?
- **Pilot and POC structure:** What did they ask customers to prove?
- **Proof points and references:** How did they build credibility in the cycle?
- **Procurement and security:** What gates had to be passed?

#### 6. Implementation and Deployment Model
- **Onboarding sequence:** How do customers get live?
- **Integration requirements:** How much glue?
- **Services and forward-deployed teams:** How much does the company do?
- **Customer success model:** How do they keep customers healthy?
- **Time to value:** When does the customer see ROI?

#### 7. Why the Company Won
- **Wedge strength:** Was the problem urgent and underserved?
- **Timing:** Market maturity, competitive landscape, regulatory changes
- **Product advantage:** What made the product better?
- **Distribution advantage:** Founder credibility, network, channels
- **Trust advantage:** Brand, compliance, security, certifications
- **Ecosystem advantage:** Partnerships, integrations, community
- **Capital environment:** Timing relative to funding

#### 8. Benchmark Relevance and Transferability Boundaries
- **What this case demonstrates:** Specific growth mechanic or insight
- **What is broadly transferable:** Conditions where this works in other companies
- **What should not be copied blindly:** Unique circumstances
- **What depends on unique market structure:** Timing, competitors, regulation
- **Boundary conditions:** What type of company can replicate this?

#### 9. Factor Analysis (McKinsey-style table)

Create a table of key success factors:

| Factor | Evidence | Strength | Transferability | Caveats |
|--------|----------|----------|-----------------|---------|
| [Factor 1] | [E/I/UV] | [High/Medium/Low] | [High/Medium/Low] | [Caveat] |
| [Factor 2] | [E/I/UV] | [High/Medium/Low] | [High/Medium/Low] | [Caveat] |

#### 10. Risks and Fragilities
- **Competitive threats:** What could break this model?
- **Margin risks:** What happens if CAC rises or pricing power diminishes?
- **Channel risks:** Over-reliance on partnerships, founder-led sales
- **Customer concentration:** Is success dependent on few large customers?
- **Regulatory or trust risks:** Compliance, privacy, security

#### 11. Final Benchmark Assessment
- **Tier recommendation:** Tier 1 / 2 / 3 with rationale
- **Why included:** Specific mechanism it demonstrates
- **What remains uncertain:** [OQ] or [UV] items
- **Future research:** What to verify

### Evidence Discipline

**Every substantive claim must be one of:**
- **[E]** = sourced (direct quote or explicit fact from source)
- **[I]** = inference from sourced facts
- **[UV]** = unverified estimate
- **[OQ]** = placeholder / open question
- **[H]** = hypothesis to test

Do not blur this distinction.

**Example:**
- "Founded in 2018" [E] (from company.md, sourced from founder interview)
- "This timing was critical because [market change] created [urgency]" [I] (inferred from founder's description of the problem + market knowledge)
- "Initial ACV was likely $50K–$100K" [UV] (estimated from early customer size + pricing signals, not confirmed)
- "Why did they pivot from [use case 1] to [use case 2]?" [OQ] (mentioned in one source, not fully explained)

### Slides Outline

Produce a simple outline for presenting this analysis:

```markdown
# [Company] Playbook — Slides Outline

## Slide 1: Title
[Company] Growth Playbook: [Core mechanic]

## Slide 2–3: Company Overview and Wedge
- What it does
- The problem solved
- Why it was urgent

## Slide 4–5: GTM and Sales Motion
- Acquisition channels
- Sales cycle
- Typical buyer

## Slide 6: Unit Economics
- Pricing model
- Typical ACV
- Budget captured

## Slide 7: Implementation
- Onboarding
- Time to value
- Services model

## Slide 8: Expansion
- NRR mechanism
- Expansion motion
- Retention

## Slide 9: Why They Won
- Key competitive advantages
- Team/founder credibility
- Market timing

## Slide 10: Transferability
- What to copy
- What to adapt
- What to avoid

## Slide 11: Benchmark Lessons
- Specific pattern demonstrated
- Preconditions for replication
- Risks if copied blindly

## Slide 12: Questions
```

---

## How to Use This Prompt

### Step 1: Prepare the Source Archive

Ensure you have:
- `source-harvest-phase/<company>/company.md`
- `source-harvest-phase/<company>/TODO-sources.md`
- At least 5 sources in `source-harvest-phase/<company>/sources/`
- Key people documented in `source-harvest-phase/<company>/people/`

### Step 2: Call the Agent

```
[Copy this template]

Industry: [Your industry]
Company: [Company name]

Source archive:
- Company overview: [Brief summary from company.md]
- Number of sources: [X]
- Major claims sourced: [List]
- Key gaps: [List from TODO-sources.md]

Here is the source archive:
[Paste relevant source notes or provide paths to files]

Your task:
1. Produce <company>-playbook-analysis.md following the 11-section structure
2. Label all claims with [E] / [I] / [UV] / [OQ] / [H]
3. Produce <company>-playbook-slides-outline.md
4. Focus on the GROWTH MACHINE, not generic description
5. Be specific about mechanisms, not vague about "helping teams"
```

### Step 3: Review and Integrate

- Read the agent output for clarity and evidence quality
- Check that all 11 sections are addressed
- Verify evidence labels are used consistently
- Ask agent to clarify weak sections or fill gaps
- Save as `synthesis-phase/<company>/<company>-playbook-analysis.md`

### Step 4: Iterate (If Needed)

If sections are weak, re-prompt:

```
The [Section N] needs more depth. Here's what's missing:
- [Specific claim] is marked [UV] but we have a source for it
- [Specific claim] lacks explanation
- [Specific claim] isn't sourced

Can you revise that section using [additional evidence or clarification]?
```

---

## Quality Checklist

Before considering synthesis complete:

- [ ] Memo addresses all 11 sections
- [ ] Evidence and inference are clearly labeled
- [ ] Major claims have sources ([E] or [I])
- [ ] Growth machine is explained, not just described
- [ ] Pricing and economics are addressed
- [ ] Sales cycle is reverse-engineered
- [ ] Implementation/deployment model is explicit
- [ ] Expansion logic is clear
- [ ] Non-transferable advantages are identified
- [ ] Transferability boundaries are explicit
- [ ] Open questions ([OQ]) are listed, not hidden
- [ ] Slides outline is structured
- [ ] No generic language ("Company X helps teams...")
- [ ] Factor analysis table is complete

---

## Common Synthesis Mistakes to Avoid

1. **Generic summary language:** "Company X helps teams collaborate" ❌ → "Company X reduced manual [specific task] for [specific role] by automating [specific workflow]" ✅

2. **Unlabeled inference:** "They grew because of strong product" ❌ → "They grew because [specific feature they built first] solved [specific problem] better than [competitor]" [I] ✅

3. **Treating public pricing as reality:** Don't assume list price = revenue. Mark actual pricing as [UV] if not sourced.

4. **Overfitting to one source:** Balance multiple sources. If only one source says something, mark it [UV].

5. **Not explaining "why":** "They hired a VP Sales in 2020" ❌ → "They hired a VP Sales in 2020 because founder-led sales was reaching capacity at 30 customers" [E] ✅

6. **Forgetting non-transferable advantages:** "They won because of great product" ❌ → "They won because they had [founder credibility in category / existing distribution network / timing advantage]" ✅

---

## Tips for Better Synthesis Results

**Before prompting:**
- Link to specific source notes
- Highlight quotes you want the agent to use
- Note what's already well-sourced vs. what's [OQ] or [UV]

**During prompting:**
- Ask agent to fill specific gaps
- Ask agent to check evidence quality
- Ask agent to make vague claims more specific

**After getting results:**
- Review each section for clarity
- Check that evidence labels match what you know
- Flag weak spots for re-prompting
- Compare to company's own marketing (are we being realistic?)

---

## Integration Sequence

**Month 1:** Harvest sources for [Company A] → Synthesize → Harvest sources for [Company B] → Synthesize

Repeat until you have 5+ company memos.

**Then:** Move to PROMPTS/meta-synthesis-prompt.md to extract cross-company patterns.

---

## Next Step

After synthesis is complete for 5+ companies, use **PROMPTS/meta-synthesis-prompt.md** to extract growth laws, archetypes, and cross-company insights.
