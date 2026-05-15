# Company Launch Brief Template

**Use this template to launch a new company research brief and set up its folder structure.**

---

## File: `source-harvest-phase/<company>/README.md`

Copy this template when starting research on a new company:

```markdown
# Research Brief — [Company] Playbook

## Company
[Company] is a [what they do], founded in [year].

By [date], the company reached:
- [X] customers
- [ARR/MRR]
- [Key milestone]

## Why this company is in the benchmark

- **Growth velocity:** Scaled [X%] YoY from [year] to [year], outpacing category average by [Y%]
- **Relevance:** Operates in [market segment], demonstrating [specific mechanism] we want to understand
- **Distinctiveness:** Offers [unique approach] to [problem area] compared to other companies in the set
- **Evidence availability:** Multiple founder interviews, investor memos, customer stories available

## The Core Insight

[One sentence: the real mechanism or wedge that made this company win]

Example: "Anthropic demonstrated that you could build a $5B+ AI company not by racing to AGI, but by focusing on alignment and safety first, which became the core to their go-to-market positioning."

## Playbook Summary

### The Wedge
Started by solving [specific problem] for [specific buyer].
Why this was urgent: [specific pain point].

### Growth System
- **Acquisition:** [How customers found them: founder-led outbound, inbound, partnerships, etc.]
- **Sales cycle:** [Typical length]
- **Unit economics:** [Price, typical deal size]
- **Expansion:** [How NRR was created]
- **Implementation:** [Onboarding model]

### Why They Won
- [Specific advantage 1]
- [Specific advantage 2]
- [Specific advantage 3]

## What's Transferable

1. [Pattern 1]: [Why this works broadly]
2. [Pattern 2]: [Why this works broadly]
3. [Pattern 3]: [Why this works broadly]

## What's NOT Transferable

1. [Unique advantage 1]: Depended on [founder pedigree / market timing / capital access]
2. [Unique advantage 2]: Depended on [specific market condition]
3. [Unique advantage 3]: Requires [precondition we might not have]

## Research Status

- [ ] Source harvest complete (5+ sources, gaps listed)
- [ ] Company synthesis complete (full playbook memo)
- [ ] Included in meta-synthesis
- [ ] Application recommendations drafted

## Key Deliverables

See:
- `source-harvest-phase/<company>/` — Evidence archive
- `synthesis-phase/<company>/<company>-playbook-analysis.md` — Full memo
- `synthesis-phase/<company>/<company>-playbook-slides-outline.md` — Presentation outline

## Open Questions

[What remains uncertain and why it matters]

- [ ] [Question 1]: [Why it matters]
- [ ] [Question 2]: [Why it matters]
- [ ] [Question 3]: [Why it matters]
```

---

## Setup Checklist for New Company

When starting research on a company, create this structure:

```bash
# Create directories
mkdir -p source-harvest-phase/<company>/{people,sources}

# Create initial files
touch source-harvest-phase/<company>/company.md
touch source-harvest-phase/<company>/TODO-sources.md
touch source-harvest-phase/<company>/README.md
```

## File: `source-harvest-phase/<company>/company.md`

```markdown
# [Company] — Overview and Research Brief

## What the company does

[1–2 paragraphs: product, market, positioning]

## Why it matters for this benchmark

[2–3 sentences: why this company is in the set]

Key insight: [The core mechanism you're trying to reverse-engineer]

## Initial wedge

### Problem solved
[Specific problem, not generic]

### For whom
[Specific buyer persona]

### Why urgent
[Why they paid]

## Known milestones

| Date | Milestone | Source |
|------|-----------|--------|
| [Year] | Founded | [E] company website / [E] founder interview |
| [Year] | First [X] customers | [I] inferred from timeline |
| [Year] | [$X million funding round] | [E] press coverage |
| [Year] | [$X million ARR] | [E] investor memo / [UV] estimate |
| [Year] | [X customers] | [E] public announcement |

## Tier Recommendation

**Tier 1** — Core benchmark. Directly relevant, strong evidence, clear growth motion.

or

**Tier 2** — Boundary case. Teaches important mechanism, not perfect comparison.

or

**Tier 3** — Context only. Useful for contrast, not a core example.

## Major Open Questions for This Company

- [ ] [Question 1]: Why did they [decision]? (Relevant to understanding [mechanism])
- [ ] [Question 2]: What was their actual [metric]? (Not publicly stated)
- [ ] [Question 3]: How did [motion] work in practice? (Only briefly mentioned)

## Research Progress

**Phase: Source Harvest**
- [ ] Founder/CEO interview collected
- [ ] 2–3 company-written sources collected
- [ ] Operator posts or talks collected
- [ ] Customer case studies or testimonials collected
- [ ] Investor or analyst sources collected
- [ ] company.md completed
- [ ] TODO-sources.md completed
- [ ] Key people profiled
- [ ] Ready for synthesis

**Next:** Move to WORKFLOW-SYNTHESIS.md when harvest is complete
```

## File: `source-harvest-phase/<company>/TODO-sources.md`

```markdown
# TODO: Source Gaps for [Company]

## High-Priority Interviews (Missing)

Find these if possible — they're most valuable:

- [ ] [Founder/CEO Name] — [What we want to learn from them]
- [ ] [VP Sales / Head of GTM Name] — [What about sales motion]
- [ ] [First 3–5 customers] — [What about buying decision]
- [ ] [Key hire from [year]] — [What about this phase]

## Gated / Paywalled Sources (Worth Revisiting Later)

Sources we found but can't access yet:

- [ ] [Analyst Report] (Gartner Magic Quadrant) — [Why it would help]
- [ ] [Podcast Episode] (SEC Filings) — [What would help verify]
- [ ] [Academic Paper] — [Relevant to [topic]]

## Ambiguous Claims (Need Verification)

Claims that are mentioned but not sourced or unclear:

### Claim 1
- Text: "[Company] achieved [metric] by [date]"
- Source: [Vague mention from blog post / one tweet / unconfirmed]
- Verification needed: [What would confirm this]
- Priority: [High / Medium / Low]

### Claim 2
[Same structure]

## Missing Transcripts

Sources we know about but don't have full text:

- [ ] [Conference Talk Name] (only summary available) — [Date, venue]
- [ ] [Podcast Name] (available but not transcribed) — [Date, episode]
- [ ] [YouTube Interview] (only notes exist) — [URL]

## Missing Specifics On (Claim Looks Important But Not Yet Sourced)

Areas where we have partial evidence but need more:

- **Customer Concentration:** What % came from top 10 customers? (Evidence: [partial source], but not fully detailed)
- **Implementation Cost:** How much did customers spend on services vs. software? (Evidence: [one mention], but not quantified)
- **International Strategy:** How did they approach markets outside [primary market]? (Evidence: [vague reference], not clear if strategic or opportunistic)
- **Churn/Retention:** What was actual retention rate by cohort? (Evidence: [NRR mentioned], but specific retention rates not published)

## Open Questions (No Obvious Source Path Yet)

Questions without a clear way to answer them (yet):

- [ ] **[Question 1]:** [Why it matters for reverse-engineering]
  - Potential sources: [brainstorm]
  
- [ ] **[Question 2]:** [Why it matters]
  - Potential sources: [brainstorm]

- [ ] **[Question 3]:** [Why it matters]
  - Potential sources: [brainstorm]

## Source Collection Strategy

### What we have solid evidence on
- [Topic 1]: [Number of sources], quality [E]
- [Topic 2]: [Number of sources], quality mostly [I]

### What we have partial evidence on
- [Topic 1]: [One or two sources], marked [UV]
- [Topic 2]: [Vague mention], marked [OQ]

### What we're still missing
- [Topic 1]: No sources yet, high priority
- [Topic 2]: One source, need 2–3 more to triangulate

## Next Steps for Source Harvest

1. **Priority 1:** Find [interview or source] to understand [key question]
2. **Priority 2:** Verify claim about [metric] from [current source]
3. **Priority 3:** Look for [type of source] on [topic] in [timeframe]

---

## Notes for Future Research

- [Note 1]: [Why this might be important]
- [Note 2]: [Why this might be important]

---

## Completed Sources

See `sources/` folder for detailed notes on:
- [Source 1]
- [Source 2]
- [Source 3]

See `people/` folder for profiles:
- [Person 1]
- [Person 2]
```

---

## File: `source-harvest-phase/<company>/people/<person-name>.md`

```markdown
# [Person Name] — Profile

## Role and Relevance

**Title:** [Current title]
**Timeline:** [When they were at the company and in what role]

**Relevance to [Company]'s growth story:**
[Why this person's perspective matters]

## Notable Claims and Quotes

### Claim 1: [Topic]
> "[Quote]"
— [Source: podcast name, timestamp / blog post / interview, date]

### Claim 2: [Topic]
> "[Quote]"
— [Source]

## Career Pattern (If Important for GTM or Category Credibility)

- Before [Company]: [Background]
- At [Company]: [Role, impact]
- After [Company]: [Where they went]

**Credibility angle:** [Why this person's background matters for [Company]'s story]

## Source References

- [Source 1]: [How this person was mentioned]
- [Source 2]: [How this person was mentioned]

## Key Contributions to Growth

[What this person did that mattered for scaling, if documented]

- [Contribution 1]: [Evidence]
- [Contribution 2]: [Evidence]
```

---

## Prompting the Agent to Launch a Company

```
I'm starting research on [Company] for the [Industry] benchmark.

Use this template to:
1. Create a research brief
2. Set up the folder structure
3. Suggest initial sources to find
4. Help me outline what we need to research

Company: [Company Name]
What they do: [Brief description]
Why in benchmark: [Reason for selection]

Your task:
1. Fill in the research brief template with what we know
2. List the 5 most important sources to find first
3. Suggest key people to interview
4. Outline the major open questions
5. Provide a folder structure and file names to use

Output format:
- research-brief (text)
- folder structure (with file names)
- source priority list
- key people list
- open questions list
```

---

## Tips for Effective Company Launch

1. **Be specific from day one.** Don't write "Company X helps teams." Write "Company X helps CFOs reduce manual reconciliation by automating [specific workflow]."

2. **Document your reasons.** Why is this company in the benchmark? You'll revisit this in synthesis and meta-synthesis.

3. **Identify open questions early.** These guide your source hunting.

4. **Prioritize sources strategically.** Founder interview > operator posts > investor memos > news articles.

5. **Start with what you know.** Fill in the template with public information first, then let source harvest fill the gaps.

---

## Timeline for Company Research

- **Week 1:** Create brief, identify key sources
- **Week 2:** Collect 3–5 sources
- **Week 3:** Extract source notes, profile people
- **Week 4:** Update TODO-sources.md, prepare for synthesis

Then move to synthesis (2–3 days per company once harvest is done).

---

## Next Steps

1. Create the folder structure
2. Fill in `company.md` with what you know
3. Use `PROMPTS/source-harvest-prompt.md` to collect sources
4. Once harvest is complete, use `PROMPTS/synthesis-prompt.md` to write the playbook analysis
