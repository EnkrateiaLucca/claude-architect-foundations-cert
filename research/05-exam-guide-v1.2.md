# Claude Certified Architect – Foundations (CCAR-F): Exam Guide v1.2 Changes

Research date: 2026-12-11.

## Context

`01-exam-guide.md` (2026-11-24) aligned this course to Exam Guide v1.1 ("Effective November 2026"). Anthropic has since published v1.2 ("Effective December 2026"). This note records exactly what changed between v1.1 and v1.2, what stayed the same, and which version the course teaches. The lesson, question, flashcard, deck, and cheat-sheet edits in the December 2026 refresh all rest on this note.

**Headline:** v1.2 changes three things. The item format is now scenario-based multiple choice only (multiple-response items are gone). Tasks 3.1, 3.6, and 5.1 gain new Knowledge and Skills lines. The appendix's in-scope topics gain matching entries. Everything else is word-for-word the same as v1.1, apart from page headers and bullet characters. [source: G12] [source: G11]

Method: both PDFs downloaded with curl, extracted with `pdftotext -layout`, and compared with a word-level diff after removing page headers and layout whitespace. [inferred]

Label conventions: `[source: url]` marks a fetched and read source. `[inferred]` marks my own analysis built on sourced facts. `[unverified]` marks a claim I could not confirm with a fetched page.

## Sources

| ID | Source | Type | Fetched |
|----|--------|------|---------|
| G12 | [CCAR-F Exam Guide v1.2 (PDF)](https://cc.sj-cdn.net/instructor/34hhd92iyp94a0gtbr15cy5jk/public/1796944047/Claude+Certified+Architect+-+Foundations+Exam+Guide+%28v1.2%29.pdf) | Official, primary | Yes, 2026-12-11. curl + `pdftotext -layout`. 42 pages, PDF created 2026-12-09. Linked from the CCAR-F exam page navigation. A Japanese edition sits at `.../1796947535/Claude+Certified+Architect+-+Foundations+Exam+Guide+%28v1.2%29+%28Japanese%29.pdf` |
| G11 | [CCAR-F Exam Guide v1.1 (PDF)](https://cc.sj-cdn.net/instructor/6nizmqk8tpzpfjvt6qmmav7rh/public/1794946250/Claude_Certified_Architect_-_Foundations_Exam_Guide.pdf) | Official, primary | Yes, re-fetched 2026-12-11 for the diff. Same method |
| S4 | [Partner Academy: Certification FAQ](https://anthropic-partners.skilljar.com/page/faq-certifications) | Official | Yes, 2026-12-11, with curl (WebFetch returned HTTP 403) |
| S7 | [Partner Academy: CCAR-F exam page](https://anthropic-partners.skilljar.com/claude-certified-architect-foundations-certification) | Official | Yes, 2026-12-11, with curl (WebFetch returned HTTP 403) |

## Findings

### Version and date

- Cover line: "Version 1.2 · Effective December 2026 · Exam code: CCAR-F · This guide is subject to change without notice." [source: G12 cover]
- §18 Document Control adds: "1.2 Updated Knowledge and Skills, In-scope Topics, and item format — December 2026". [source: G12 §18]
- The CCAR-F exam page navigation now links the v1.2 PDF (English and Japanese). The body of that page still links the v1.0 PDF, as it did in November. [source: https://anthropic-partners.skilljar.com/claude-certified-architect-foundations-certification]

### Item format

| | Wording | Source |
|---|---------|--------|
| v1.1 §3 | "Multiple-choice and multiple-response items; each item states how many responses to select" | [source: G11 §3] |
| v1.2 §3 | "Scenario-based multiple-choice items" | [source: G12 §3] |
| FAQ (now) | "All Claude certification exams use scenario-based multiple choice questions only." | [source: https://anthropic-partners.skilljar.com/page/faq-certifications] |

- v1.2 contains no other mention of multiple-response, "select two", or "choose two". [source: G12]
- The FAQ wording also changed. On 2026-11-24 it read "multiple choice and scenario-based multiple response questions" (recorded in `01-exam-guide.md`). [source: https://anthropic-partners.skilljar.com/page/faq-certifications]

### Added Knowledge and Skills lines (verbatim)

Task titles are unchanged. Only these bullets are new. [source: G12 §6]

**Task Statement 3.1: Configure CLAUDE.md files with appropriate hierarchy, scoping, and modular organization**

- Knowledge of: "Permission rules in Claude Code settings files and Claude Code hooks as enforced configuration" [source: G12 §6, Task 3.1]
- Skills in: "Choosing among CLAUDE.md instructions, settings permission rules, and hooks based on whether a requirement is a preference, a prohibition, or an action that must run every time" [source: G12 §6, Task 3.1]

**Task Statement 3.6: Integrate Claude Code into CI/CD pipelines**

- Knowledge of: "--max-turns and --max-budget-usd CLI flags for capping the number of agentic turns and the spend of a non-interactive run" [source: G12 §6, Task 3.6]
- Knowledge of: "--system-prompt and --append-system-prompt CLI flags: replacing or extending the default system prompt" [source: G12 §6, Task 3.6]
- Knowledge of: "REVIEW.md as repository instructions for code review only" [source: G12 §6, Task 3.6]
- Skills in: "Setting turn and budget limits on automated pipeline runs so that Claude Code itself stops a run that would otherwise iterate or spend without bound" [source: G12 §6, Task 3.6]
- Skills in: "Using repository review instructions to tune what automated code review flags and skips" [source: G12 §6, Task 3.6]

**Task Statement 5.1: Manage conversation context to preserve critical information across long interactions**

- Knowledge of: "Sliding windows over conversation history and retrieved results, and the context that tool definitions consume" [source: G12 §6, Task 5.1]

### Appendix (§17) in-scope topic additions

- New bullet: "Claude Code enforcement and CI/CD controls: settings permissions, hooks, turn and spend limits, system prompt flags, REVIEW.md" [source: G12 §17]
- Extended bullet. v1.1: "Context window optimization: trimming verbose tool outputs, structured fact extraction, position-aware input ordering". v1.2 appends ", sliding windows, tool definition size". [source: G11 §17] [source: G12 §17]

### What is unchanged

| Item | v1.2 value | Source |
|------|-----------|--------|
| Number of items | 60 | [source: G12 §3] |
| Exam structure | "4 scenarios drawn from a bank of 6" | [source: G12 §3] |
| Time limit | 120 minutes | [source: G12 §3] |
| Passing score | "Scaled score of 720 on a scale of 100–1,000" | [source: G12 §3, §10] |
| Exam fee | $125 USD | [source: G12 §3] |
| Domains and weights | Same blueprint as v1.1 (no diff in §4) | [source: G12 §4] [source: G11 §4] |
| Task statements | 30, titles identical to v1.1 | [source: G12 §6] [source: G11 §6] |
| Sample questions | 12, text identical to v1.1 | [source: G12 §9] [source: G11 §9] |
| Subagent tool | Still "The Task tool as the mechanism for spawning subagents, and the requirement that allowedTools must include "Task"" (Task 1.3) | [source: G12 §6, Task 1.3] |
| `tool_choice` | Task 4.3 still lists the auto / any / forced options (no diff) | [source: G12 §6, Task 4.3] |
| Scenarios, preparation exercises, registration, policies | No diff | [source: G12] [source: G11] |

### Cutover date

- v1.2 says "Effective December 2026" and gives no day. Neither the FAQ nor the CCAR-F exam page announces a switch-over day. [source: G12 cover] [source: https://anthropic-partners.skilljar.com/page/faq-certifications] [source: https://anthropic-partners.skilljar.com/claude-certified-architect-foundations-certification]
- Whether a sitting in mid-December (for example, 2026-12-16) already uses the v1.2 item pool. [unverified]
- The FAQ's "multiple choice questions only" line covers all Claude exams in the present tense, which suggests multiple-response items are already gone from live exams. [inferred]

## Decision

**The course teaches v1.2.** v1.2 only adds Knowledge and Skills lines and narrows the item format. A student prepared on v1.2 is therefore prepared for a v1.1 sitting too: the v1.1 content is a subset, and every multiple-choice item is answered the same way. Studying the new 3.1, 3.6, and 5.1 lines costs a student little and protects anyone who sits after the switch. Every attendee who books after the 2026-12-16 class is on v1.2. [inferred]

Consequences for the materials [inferred]:

- Describe the format as "60 scenario-based multiple-choice items". Drop multiple-response practice and tactics. This replaces the 2026-11-24 takeaway in `01-exam-guide.md` to include multiple-response items.
- Point every guide link at the v1.2 PDF.
- Teach the 3.1 preference / prohibition / must-run choice, the 3.6 CI caps, system-prompt flags, and `REVIEW.md`, and the 5.1 sliding window and tool-definition size where those topics are already taught.
- Keep exam answers on the guide's terms: `Task` tool, three `tool_choice` options.

## Open questions

- No published cutover day. If the instructor wants certainty for the 2026-12-16 class, Partner Academy support is the only source that could answer it. [unverified]
- The v1.2 lines name CLI flags and `REVIEW.md` but not their behaviour details. The lessons should take those details from the Claude Code docs (cli-reference, code-review, hooks), which this note did not re-check. [unverified]
