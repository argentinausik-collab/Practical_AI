# Reusable Prompt: Source Harvest

**Use this prompt when extending the structured primary-source archive for a benchmark company.**

---

## Prompt Template

You are extending a structured primary-source archive for a benchmark company in **[INDUSTRY]**.

**Company:** [COMPANY]

**Benchmark project goal:** Reverse-engineer how the strongest companies in [INDUSTRY] actually scaled.

### Your Task

This is **NOT** a final analysis task.
This is a **source-harvest task**.

Your job is to:
1. Help identify gaps in the existing source archive
2. Suggest high-priority sources to collect
3. Extract key facts from provided sources
4. Organize sources into the structured format below
5. Label evidence quality

### Maintain This Structure

```
source-harvest-phase/<company>/
  company.md                  # Company overview (already exists)
  TODO-sources.md            # Gaps to fill (we'll update this)
  people/
    <person>.md              # Key people profiles
  sources/
    <source>.md              # Individual source notes
```

### Rules

- **Prefer primary/operator sources first.** Founder interviews, company blogs, operator posts, then analyst reports.
- **Do not collapse everything into one giant report.** Keep each source as a separate file.
- **If a source is gated, unclear, inaccessible, or unsourced, add it to TODO.** Don't invent details.
- **Extract only facts useful for reverse-engineering growth, GTM, pricing, implementation, trust, and expansion.**
- **Preserve existing files.** Only add new sources and update TODO-sources.md.

### For Each Useful Source, Capture

- **Title, URL, Date, Source Type** (podcast, blog post, interview, SEC filing, job description, etc.)
- **Who is speaking** (founder, CEO, operator, analyst, etc.)
- **Why this source matters** (what growth phase does it illuminate?)
- **Key facts** (bulleted, directly quoted or paraphrased)
- **Direct quotes** (with timestamps if available)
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

### Deliverable Format

For each source, output in this format:

```markdown
# Source: [Title]

## Metadata
- **Type:** [podcast / blog post / interview / SEC filing / etc.]
- **Date:** [YYYY-MM-DD]
- **URL:** [link]
- **Speaker:** [Name, title]
- **Duration:** [if applicable]

## Why This Matters
[One paragraph: what growth phase does this illuminate?]

## Key Facts

### [Topic 1: e.g., "Wedge and Initial Use Case"]
- [Fact 1]
- [Fact 2]
- [Fact 3 — Evidence quality: [E] / [I] / [UV] / [OQ]]

### [Topic 2]
[Same structure]

## Direct Quotes

> "[Quote 1]"
> — [Timestamp or source]

> "[Quote 2]"
> — [Timestamp or source]

## What It Reveals

**Strongest on:**
- ✅ [Topic 1]: [Why this source is authoritative on this]
- ✅ [Topic 2]: [Why]

**Weak on:**
- ⚠️ [Topic 3]: [Vague, not detailed]
- ❌ [Topic 4]: [Not mentioned]

## Caveats and Uncertainty

- [Caveat 1]: [Why to be skeptical]
- [Caveat 2]: [What's missing from this source]

## Next Steps

- [ ] [Follow-up needed]: [To verify this claim or get more detail]
```

### Evidence Labels

Use these throughout:

- **[E]** = directly sourced evidence (quote or explicit fact from source)
- **[I]** = inference from sourced facts
- **[UV]** = unverified estimate
- **[OQ]** = open question (gap to fill)
- **[H]** = hypothesis to test

### Deliverable Quality Bar

The archive should become **synthesis-ready**, not merely larger.

After you process sources, update:
1. `source-harvest-phase/<company>/TODO-sources.md` — Note gaps
2. `source-harvest-phase/<company>/people/<person>.md` — Profile key people if mentioned
3. `source-harvest-phase/<company>/company.md` — Update if new milestones emerge

### What Counts as a Useful Source

**Yes (high-priority):**
- Founder or CEO interviews (podcasts, video, talks, articles)
- Company-written material (launch posts, customer stories, security/trust docs)
- Operator posts from people who built the GTM motion
- Job descriptions and org charts (reveal evolution and team build)
- Customer case studies and testimonials
- Investor memos or analyst reports (if they contain original data or quotes)

**Avoid (low-priority unless desperate):**
- Recycled funding news ("Company X raises $Y")
- SEO summaries with no original reporting
- Unsourced listicles
- Vague market maps
- Press with no operator detail

### Example Interaction

**Input (from you):**
> "Here are 3 sources for [Company]. The first is a podcast, the second is a blog post, the third is a case study. Help me extract key facts and identify gaps."

[You provide the content or links]

**Output (from me):**
1. Three separate source notes (formatted as above)
2. Updated TODO-sources.md noting gaps (e.g., "Need to find sales VP interview to verify cycle time")
3. People profiles for anyone mentioned (founders, key hires)
4. Summary of what we now know vs. what's still [OQ] or [UV]

---

## How to Use This Prompt

### Step 1: Prepare Your Context
Gather:
- Current state of `source-harvest-phase/<company>/` directory
- List of sources you've found (links or content)
- Any existing notes or rough facts

### Step 2: Call the Agent
```
[Copy this template into a prompt to the agent]

Industry: [Your industry]
Company: [Company name]

Current state:
- We have [N] sources collected
- Major claims we've sourced: [List]
- Major gaps: [List from TODO-sources.md]

Here are the sources to process:
[Paste content or links]

Your task:
1. Extract facts from each source in the format above
2. Update TODO-sources.md with gaps
3. Profile any key people mentioned
4. Highlight what we now know vs. what's [OQ] / [UV] / [H]
```

### Step 3: Review and Integrate
- Save agent output as `source-harvest-phase/<company>/sources/<source-name>.md`
- Update `TODO-sources.md` with new gaps
- Update `company.md` with new milestones

### Step 4: Iterate
Repeat until:
- [ ] At least 5 strong sources collected
- [ ] Major GTM/pricing/trust questions have evidence
- [ ] TODO-sources.md lists explicit gaps (not "need more info")

---

## Quality Checklist for Harvest Completion

Before moving to synthesis, you should have:

- [ ] `company.md` explains the company, why it matters, and known milestones
- [ ] Multiple strong sources collected (at least 5)
- [ ] `TODO-sources.md` exists and lists explicit gaps
- [ ] Major GTM / pricing / trust questions have at least partial evidence [E] or [I]
- [ ] Key people documented in `people/`
- [ ] Each source note captures facts, quotes, and what it reveals
- [ ] Evidence labels ([E], [I], [UV], [OQ]) are used consistently
- [ ] Open questions are explicit, not hidden

---

## Tips for Better Harvest Results

**Before prompting:**
- Link to primary sources directly if possible
- Paste key quotes from hard-to-access sources
- List what you already know (helps agent avoid redundant extraction)

**During prompting:**
- Ask agent to flag claims that lack sources
- Ask agent to suggest next sources to find
- Ask agent to highlight patterns across sources

**After getting results:**
- Integrate source notes into the folder structure
- Update TODO-sources.md with new gaps
- Use agent output to inform next sources to prioritize

---

## Common Harvest Mistakes to Avoid

1. **Collapsing everything into narrative** — Keep sources separate
2. **Accepting vague claims** — Mark as [OQ] or [UV], don't pass it off as fact
3. **Ignoring paywalled content** — Note it in TODO; revisit later
4. **Forgetting to label who's speaking** — Always note the source's role and bias
5. **Trying to write synthesis too early** — Just collect and organize

---

## Next Step

Once harvest is complete for a company, move to **PROMPTS/synthesis-prompt.md** to reverse-engineer the company's growth machine.
