# Reusable Prompt: Meta-Synthesis

**Use this prompt to extract cross-company patterns, laws, and archetypes after 5+ company memos are complete.**

---

## Prompt Template

You are extracting cross-company patterns and synthesis from a benchmark of [X] fast-growing companies in [INDUSTRY].

**Industry:** [INDUSTRY]

**Benchmark set:** [List company names]

**Company memos available:** `synthesis-phase/<company>/`

### Your Task

Based on the company memos, extract:

1. **Growth Laws** — Structural patterns in how companies scaled
2. **Sales Laws** — Patterns in commercial motion
3. **Archetypes** — Clusters of companies with similar logic
4. **Pattern Matrix** — Company × pattern comparison table
5. **Company Comparison Table** — Side-by-side metrics
6. **Cross-Insights** — Important patterns that may not be universal laws

### Rules

- **Laws must span multiple companies, not one.** If only one company exhibits a pattern, mark it as a boundary case or archetype, not a law.
- **Label prevalence honestly.** "Present in 5/8 companies" not "common" if it's actually 1/8.
- **Exceptions are data.** If a company violates a law and still grew, explain why.
- **Separate universal laws from conditional patterns.** Some laws apply everywhere; others apply only in specific markets/segments.
- **Don't force binary labels where evidence is mixed.** Use "confirmed," "partial," "absent," "unknown."

### Deliverables

Produce:

1. **`meta-synthesis-industry-benchmark.md`** (5–10 pages)
   - Overview of patterns across benchmark
   - Narrative summary of growth laws, sales laws, archetypes
   - Evidence quality and gaps
   - Implications for [industry]

2. **`growth-laws.md` or `growth-laws.yaml`** (One law per section)
   - Name, description, body
   - Prevalence, key examples
   - Anti-pattern, caveats
   - Implications for replication

3. **`sales-laws.md` or `sales-laws.yaml`** (Same structure)

4. **`archetypes.md` or `archetypes.yaml`** (One archetype per section)
   - Definition, member companies
   - Shared characteristics (wedge, buyer, sales, pricing, expansion, etc.)
   - Risks and what the archetype teaches

5. **`pattern-matrix.md`** (Table format)
   - Rows: Companies
   - Columns: Patterns/laws
   - Values: Confirmed / Partial / Absent / Unknown
   - Note evidence quality

6. **`company-comparison-table.md`** (Table format)
   - Metrics: Founding year, time to $1M, wedge, buyer, cycle, ACV, expansion, NRR, etc.
   - Label sources [E] / [I] / [UV]

7. **`cross-insights.md` or `cross-insights.yaml`** (One insight per section)
   - Title, summary, details
   - Evidence and examples
   - Confidence level
   - Implications, caveats

---

## Growth Laws Template

```markdown
## Law: [Name]

**Short description:** [One sentence]

**Body:**
[2–3 paragraphs explaining the law and why it works]

**Evidence:**

| Company | Manifestation | Source Quality |
|---------|---------------|----------------|
| [Company] | [How this company exhibits the law] | [E/I/UV] |
| [Company] | [How this company exhibits the law] | [E/I/UV] |

**Prevalence:**
- **Common:** Present in [X/Y] companies
- **Rare:** Present in [X/Y] companies
- **Universal:** Present in all [Y] companies

**Key examples:**
- [Company]: [Specific manifestation]
- [Company]: [Specific manifestation]

**Anti-pattern:**
If you do the opposite — [opposite] — the result is [failure mode].
Example: [Company or hypothetical failure]

**Caveats:**
- [Boundary condition 1]: Law applies less when [condition]
- [Boundary condition 2]: Law becomes irrelevant if [condition]

**Implications:**
For companies trying to replicate:
1. [Requirement 1]
2. [Requirement 2]
3. [Requirement 3]

**Related laws:**
- [Law name]: [How related]
```

---

## Sales Laws Template

Same structure as growth laws (see above).

---

## Archetype Template

```markdown
## Archetype: [Name]

**Definition:**
[What defines this cluster]

**Member companies:**
- [Company A]
- [Company B]
- [Company C]

**Why they cluster together:**
[Shared characteristics]

**Shared characteristics:**

### Wedge
[Type/Example]

### Target buyer
[Persona]

### Sales motion
[Type, cycle length]

### Pricing model
[Type, typical ACV]

### Implementation
[Model, time to value]

### Expansion mechanism
[Primary, secondary, typical NRR]

### Risks specific to this archetype
- [Risk 1]: [Example]
- [Risk 2]: [Example]

### What this archetype teaches
[Specific lessons]

### Boundary conditions
This archetype works when:
- [ ] [Condition 1]
- [ ] [Condition 2]

This archetype struggles when:
- [ ] [Condition 1]
```

---

## How to Use This Prompt

### Step 1: Prepare Company Memos

Ensure you have:
- At least 5 completed company memos
- Each memo addresses all 11 sections (see synthesis-prompt.md)
- Evidence is labeled consistently ([E], [I], [UV], [OQ])

### Step 2: Call the Agent

```
[Copy this template]

Industry: [Your industry]
Benchmark set: [Company A, Company B, Company C, Company D, Company E, ...]

I have completed company memos for these [X] companies.
Key characteristics:
- Average growth rate: [X%]
- Time period covered: [Years]
- Market segments: [Segments]

Here are the memos:
[Paste full text or provide paths]

Your task:
1. Extract growth laws (each law must span 3+ companies)
2. Extract sales laws (same rule)
3. Identify archetypes (clusters with shared mechanisms)
4. Build a pattern matrix
5. Create a company comparison table
6. Extract cross-insights (important patterns, even if not universal)
7. Write an overview narrative

Rules:
- Don't create a law from one company's experience
- Mark exceptions explicitly
- Label prevalence honestly (if present in 2/8 companies, say "25%")
- Use Confirmed / Partial / Absent / Unknown for pattern matrix
- Every claim must reference which companies exhibit it
```

### Step 3: Review and Integrate

Check:
- [ ] Each law/pattern references 3+ companies
- [ ] Prevalence is labeled honestly
- [ ] Exceptions are called out
- [ ] Pattern matrix is complete
- [ ] Company comparison table has sources
- [ ] Archetypes are meaningful clusters (not forced)
- [ ] Cross-insights are labeled with confidence

Save outputs:
- `synthesis-phase/meta-synthesis/meta-synthesis-industry-benchmark.md`
- `synthesis-phase/meta-synthesis/growth-laws.md`
- `synthesis-phase/meta-synthesis/sales-laws.md`
- `synthesis-phase/meta-synthesis/archetypes.md`
- `synthesis-phase/meta-synthesis/pattern-matrix.md`
- `synthesis-phase/meta-synthesis/company-comparison-table.md`
- `synthesis-phase/meta-synthesis/cross-insights.md`

### Step 4: Iterate

If agent output is weak, re-prompt:

```
The [Law/Archetype name] needs revision:
- You said it applies to [Company A] and [Company B], but [Company A]'s memo says [contradicting fact]
- Consider whether this should be a "law" or a "boundary case"
- What company violates this pattern and why?

Can you revise?
```

---

## Quality Checklist

Before moving to application:

- [ ] Laws are based on multiple companies (3+ minimum)
- [ ] Prevalence estimates are honest
- [ ] Exceptions are labeled and explained
- [ ] Boundary cases are separated from universal patterns
- [ ] Archetypes group meaningful mechanisms, not vibes
- [ ] Pattern matrix is complete with evidence quality notes
- [ ] Company comparison table has consistent sources
- [ ] No overfitting to individual companies
- [ ] Open questions are listed (what you couldn't confirm)

---

## Common Meta-Synthesis Mistakes

1. **Creating a "law" from one company's experience.** A pattern needs 3+ companies minimum.

2. **Overstating prevalence.** If a pattern is in 2/8 companies, don't call it "common." Call it "present in 25%."

3. **Forcing archetypes.** Don't cluster companies just to have an archetype. Only cluster if they share real mechanisms.

4. **Ignoring exceptions.** If one company violates a law and still grew, that's important data. Don't hide it.

5. **Not updating after new company research.** Each new memo should trigger a review of laws, matrix, and archetypes.

6. **Confusing product features with growth mechanisms.** "Uses cloud infrastructure" is not a growth law. "Requires zero deployment overhead, enabling faster GTM" is.

7. **Treating correlation as causation.** "All 5 companies have great founders" is not a law. "Having founder credibility in category enabled [specific motion]" is closer to a law.

---

## Tips for Better Meta-Synthesis

**Before prompting:**
- Highlight specific quotes from company memos that illustrate each pattern
- Note which companies violate patterns
- List what you expected to find but didn't

**During prompting:**
- Ask agent to cluster companies for archetypes
- Ask agent to identify exceptions to each law
- Ask agent to suggest confidence levels per pattern

**After getting results:**
- Check that every law has 3+ company examples
- Verify pattern matrix against actual memos
- Compare archetypes to your intuition (do they make sense?)
- Read cross-insights and ask "what does this mean for the industry?"

---

## Example Laws and Archetypes to Look For

**Possible growth laws:**
- Wedge clarity (start specific, not broad)
- Proof before scale (pilot/POC before enterprise motion)
- Prestige-first adoption (land big names early)
- Domain-expert GTM (founder or early hires from category)
- High-touch implementation as moat (services create switching cost)
- Platform expansion after wedge (land with narrow use case, expand to full platform)
- Labor-budget pricing (charge against payroll savings)
- Expansion flywheel (expansion drives retention, retention drives expansion)

**Possible sales laws:**
- Founders sell first (founder personally closes first 20–50)
- Demo against customer's own work (show ROI on their data)
- Willingness-to-pay as qualification (pilot size signals intent)
- Paid pilot structure (customers pay to pilot, applies to contract)
- Objector-to-champion conversion (turn blockers into champions)
- Practitioner pull (end users pull it into organization, not top-down)
- Reference hierarchy (use prestige customers as references for other prestige customers)

---

## Next Step

Once meta-synthesis is complete, use **PROMPTS/application-prompt.md** to create private recommendations for your organization.

---

## Integration Sequence

1. Complete source harvest for [Company A]
2. Complete synthesis for [Company A]
3. Repeat 1–2 for Companies B, C, D, E
4. **Run meta-synthesis** (you are here)
5. Run application synthesis for your organization
6. Optional: Publish public benchmark (Phases 1–3 only)
