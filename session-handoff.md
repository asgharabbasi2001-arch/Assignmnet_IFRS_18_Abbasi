# Session handoff summary: ICAP Agentic AI for Business, Graded Assignment 1 (IFRS 18 transition)

**Date:** 16 December 2026  
**Repository:** `D:\AI_ICAP\Github\Assignmnet_IFRS_18_Abbasi` (GitHub: asgharabbasi2001-arch/Assignmnet_IFRS_18_Abbasi)  
**Status:** all three outputs final.

## 1. What is required (the brief in full)

The assignment asks for three outputs, made in order, for Saher Distributors Limited (a fictional company listed on the Pakistan Stock Exchange, 30 June year end, quarterly reports under IAS 34):

1. a **paper** for the CFO (Markdown, then .docx);
2. a **manual** for the finance team (Markdown, then .docx);
3. a **deck** for the audit committee (.pptx, built from the final paper and manual).

The work is graded on how the AI was directed, as the chat history and repository show it:

| # | Rubric criterion | Points |
|---|---|---|
| 1 | Four-part briefs, given before Claude starts | 20 |
| 2 | Rounds of improvement toward 9.5 | 15 |
| 3 | Independent ChatGPT review (paper and manual), with Claude responding to each finding | 15 |
| 4 | Final grades by Claude: 9.5+ in every area, or gaps named and accepted | 10 |
| 5 | Directing Claude | 15 |
| 6 | Citations with paragraph or page | 15 |
| 7 | Version history: descriptive commits | 10 |

The three briefs, as saved in `brief/`, follow in full.

### 1.1 Paper brief (`brief/paper-brief.md`)

```text
BRIEF: PAPER (Output 1 of 3)

1. OUTCOME
Write a paper for Saher Distributors Limited's CFO explaining what IFRS 18
Presentation and Disclosure in Financial Statements changes compared with IAS 1,
and what it means for Saher. The paper should be clear to a CFO who knows IFRS
but has not yet studied IFRS 18, and should end with practical recommendations.
"Done well" means that every rule is correctly sourced, Saher's numbers are
restated correctly, and the CFO can see the effect on EBITDA, the loan covenant
and investor briefings.
Done when: (a) every topic in the Format section is covered, (b) every
statement about IFRS 18, IAS 7, SECP or ICAP has a citation with a paragraph or
page, (c) the restated profit or loss adds up to the original profit before
taxation of Rs 1,510 million, and (d) the paper is 2,000 to 3,000 words, excluding tables, appendices
and the reference list.

2. CONTEXT
Reader: the CFO of Saher Distributors Limited, a fictional company listed on the
Pakistan Stock Exchange, head office in Karachi, financial year ending 30 June,
quarterly reports under IAS 34.
Why it matters: IFRS 18 replaces IAS 1 and changes how Saher presents its
statement of profit or loss, its cash flow statement and its investor measures.
It may also affect a loan covenant.
Sources that win, in this order: (1) the text of IFRS 18 and IAS 7 as issued by
the IASB, (2) the SECP S.R.O. adopting IFRS 18 in Pakistan, (3) ICAP
publications, (4) audit-firm guidance. Blogs and AI answers are never enough
alone. If these sources are silent or conflict, say so clearly and do not guess.
Known starting points (to verify, not to trust): the IASB effective date is
annual periods beginning on or after 1 January 2027; ICAP's Council approved
adoption from 1 January 2027 (ICAP, Reports of the Boards 2025, pp. 162-163).
Primary source for Pakistan status: SECP S.R.O. 2444(I)/2025 dated 12
December 2025 (one page; copy held, and published on SECP's website at
https://www.secp.gov.pk/document/sro-2444-of-2025-adoption-of-ifrs-18-and-ifrs-19/).
Cite it as (SECP S.R.O. 2444(I)/2025, p. 1) for every statement about
Pakistan's adoption, effective date and IFRS 19 eligibility. It replaces
"IAS-1" in S.R.O. 633(I)/2014 with IFRS 18 and IFRS 19 for annual reporting
periods beginning on or after 1 January 2027, and is silent on early
application. Use ICAP and audit-firm sources (such as the KPMG Pakistan
newsletter, Q4 2025) only as supporting context, never in place of the
S.R.O. The Gazette of Pakistan copy has not been found; say so in the paper.
Company facts: use only the facts and the statement of profit or loss I give
you in my assignment brief (I will paste them below).

3. FORMAT
File: paper/ifrs18-paper.md (Markdown), in my connected repository folder.
Length: about 2,000 to 3,000 words, excluding tables, appendices and the
reference list. Detailed tables (such as the IFRS 18 para C3 line-by-line
reconciliation) may go in an appendix.
Cover, in any sensible structure: (a) why the IASB issued IFRS 18, when it
applies, how transition works, and its status in Pakistan; (b) when it first
applies to Saher given the 30 June year end, and which year is restated as the
comparative; (c) the main changes: the categories in the statement of profit or
loss, the new required subtotals, management-defined performance measures,
grouping and splitting of information, and the related changes to IAS 7;
(d) Saher's statement of profit or loss restated under IFRS 18, and the effect
on its EBITDA, its loan covenant and its investor briefings; (e) recommendations
to the CFO.
Citations: use one citation style consistently, giving the paragraph of the
standard or the page of the document, for example (IFRS 18 para X). End the
paper with a reference list: title, author or body, date, URL.
At the very end, add a section "Could not verify" listing every fact, number or
citation you could not confirm in a source you opened.

4. CONSTRAINTS
- Cite a source I can open, with a paragraph or page, for every statement about
  IFRS 18, IAS 7, SECP or ICAP. Never invent a source, a quote, an S.R.O.
  number or a paragraph number. If you cannot find a source, say so.
- Saher Distributors Limited is fictional. Use only the figures I give you.
- Show your calculations for the restatement so I can check them. If you need
  an assumption (for example, how to classify an item), state it as an
  assumption and flag it.
- You may decide on structure, headings and wording yourself. You must ask me
  before adding any figure that I did not give you, or any illustrative number.
- Do not give an S.R.O. number or date that you have not seen in a source.
- Write in Markdown only. Do not create a Word file until I tell you the
  Markdown is final.

PASS-OR-FAIL CHECKS
1. Every statement about IFRS 18, IAS 7, SECP or ICAP has a citation with a
   paragraph or page.
2. Pakistan's adoption status is cited from S.R.O. 2444(I)/2025 itself, with
   its page, and not from a secondary source.
3. The restated figures add up to profit before taxation of Rs 1,510 million
   and profit for the year of Rs 1,060 million.
4. The first-application year and the restated comparative year are stated
   correctly for a 30 June year end, with the reasoning shown.
5. EBITDA, the covenant (EBITDA at least 4 times finance costs) and the
   investor measures are each addressed with figures.
6. The paper is 2,000 to 3,000 words, excluding tables, appendices and the
   reference list, and has a reference list and a
   "Could not verify" section.
7. No figures are used other than those I supplied or labelled illustrative.

GRADED AREAS (grade each out of 10, with evidence)
1. Accuracy and sourcing: 10 means every fact can be found at the paragraph or
   page cited, sources are mainly primary, and nothing is invented.
2. Saher analysis and numbers: 10 means the restatement is complete, every
   line is mapped to a category with reasoning, the totals reconcile, and the
   effect on EBITDA, the covenant and investor briefings is shown with figures.
3. Clarity for the CFO: 10 means a CFO could read it once, understand the
   changes and act on them, with no unexplained jargon.
4. Completeness: 10 means every point in the Format section is covered with
   no gaps, within the word limit.
5. Honesty about limits: 10 means the "Could not verify" list is complete and
   every assumption is stated and flagged.
```

### 1.2 Manual brief (`brief/manual-brief.md`)

```text
BRIEF: MANUAL (Output 2 of 3)

1. OUTCOME
Write a step-by-step transition manual that Saher Distributors Limited's
finance team can follow to move from IAS 1 to IFRS 18 Presentation and
Disclosure in Financial Statements, including the related IAS 7 changes. A
team member who knows IFRS but has not studied IFRS 18 should be able to
pick up any section and carry out the task without asking anyone.
"Done well" means every step is practical, every rule is correctly sourced,
and every figure and term is the same as in the final paper.
Done when: (a) every topic in the Format section is covered, (b) every
statement about IFRS 18, IAS 7, SECP or ICAP has a citation with a paragraph
or page, (c) the mapping table and worked restatement add up to profit before
taxation of Rs 1,510 million and profit for the year of Rs 1,060 million,
(d) no figure or term contradicts paper/ifrs18-paper.md, and (e) the manual is
3,000 to 4,500 words, excluding tables, appendices and the reference list.

2. CONTEXT
Reader: Saher's finance team (financial controller, financial reporting,
treasury, tax, investor relations). Saher Distributors Limited is a fictional
company listed on the Pakistan Stock Exchange, head office in Karachi,
financial year ending 30 June, quarterly reports under IAS 34.
Why it matters: the first IFRS 18 year is FY2028 (1 July 2027 to 30 June
2028), and FY2027, already under way, is the restated comparative. The team
must capture the new categories now.
Must agree with: paper/ifrs18-paper.md (final, Round 6). Use the same figures,
the same terms (for example OPDAI, MPM, Adjusted profit after tax), the same
assumptions A1 to A13 and the same 29.8% illustrative tax rate. If the manual
needs to differ from the paper, stop and ask me.
Sources that win, in this order: (1) the text of IFRS 18 (April 2024 PDF I
supplied) and IAS 7 as amended by IFRS 18, (2) SECP S.R.O. 2444(I)/2025,
(3) ICAP publications, (4) IASB, IFRS Interpretations Committee and ESMA
documents, (5) audit-firm guidance. Blogs and AI answers are never enough
alone. If these sources are silent or conflict, say so clearly and do not
guess.
Company facts: use only the facts and figures in the ICAP assignment brief,
pages 5 to 7, as already used in the paper.

3. FORMAT
File: manual/ifrs18-transition-manual.md (Markdown), in my connected
repository folder.
Length: about 3,000 to 4,500 words, excluding tables, appendices and the
reference list.
Cover, in any sensible structure (ICAP brief, page 8):
(a) a transition timetable with dates, owners and deliverables, from now to
    the first IFRS 18 annual report;
(b) a table mapping each Saher line item to its IFRS 18 category, with the
    paragraph that supports it;
(c) worked steps for restating the comparative year, with calculations shown;
(d) worked steps for the new notes: the MPM note, the note on expenses by
    nature (IFRS 18 para 83), and the comparative reconciliation (para C3);
(e) the cash flow statement changes, step by step;
(f) what changes in the quarterly reports under IAS 34;
(g) a checklist the team can tick off;
(h) a glossary of terms used.
Citations: one style used consistently, the same as the paper, for example
(IFRS 18 para X). End with a reference list: title, author or body, date, URL.
At the very end, add a section "Could not verify" listing every fact, number
or citation you could not confirm in a source you opened.

4. CONSTRAINTS
- Cite a source I can open, with a paragraph or page, for every statement
  about IFRS 18, IAS 7, SECP or ICAP. Never invent a source, a quote, an
  S.R.O. number or a paragraph number. If you cannot find a source, say so.
- Saher Distributors Limited is fictional. Use only the figures I give you.
- Show every calculation so I can check it. State and flag any assumption;
  reuse the paper's assumptions A1 to A13 rather than inventing new ones.
- You may decide on structure, headings, wording, and the order of steps.
  You must ask me before adding any figure I did not give you, any
  illustrative number, or any owner or date that is not already in the paper.
- Write in Markdown only. Do not create a Word file until I tell you the
  Markdown is final.

PASS-OR-FAIL CHECKS
1. Every statement about IFRS 18, IAS 7, SECP or ICAP has a citation with a
   paragraph or page.
2. Every figure and term matches paper/ifrs18-paper.md.
3. The mapping table and worked restatement add up to profit before taxation
   of Rs 1,510 million and profit for the year of Rs 1,060 million.
4. All eight Format topics (a) to (h) are present.
5. The timetable dates are consistent with FY2028 as the first IFRS 18 year
   and FY2027 as the comparative, with the reasoning shown.
6. The manual is 3,000 to 4,500 words, excluding tables, appendices and the
   reference list, and has a reference list and a "Could not verify" section.
7. No figures are used other than those I supplied or labelled illustrative.

GRADED AREAS (grade each out of 10, with evidence)
1. Usability for the finance team: 10 means a team member can follow each
   step in order without help, with clear owners, inputs and outputs.
2. Accuracy and sourcing: 10 means every fact can be found at the paragraph
   or page cited, sources are mainly primary, and nothing is invented.
3. Agreement with the paper: 10 means no figure, term or assumption differs
   from the final paper.
4. Completeness: 10 means every Format topic is covered with no gaps,
   within the word limit.
5. Honesty about limits: 10 means the "Could not verify" list is complete and
   every assumption is stated and flagged.

```

### 1.3 Deck brief (`brief/deck-brief.md`)

```text
BRIEF: DECK (Output 3 of 3)

1. OUTCOME
Build a briefing deck for the audit committee of Saher Distributors Limited
on the move from IAS 1 to IFRS 18 Presentation and Disclosure in Financial
Statements. A committee member who is not an accountant should understand,
in about 20 minutes, what is changing and when, what it does to Saher's
numbers, what the committee must decide, what the risks are and what happens
next.
"Done well" means every slide makes one clear point, every fact carries a
source line, every figure and term is the same as in the final paper and
manual, and the decisions are framed so the committee can take them.
Done when: (a) every topic in the Format section is covered, (b) every slide
that states a fact about IFRS 18, IAS 7, SECP or ICAP has a source line with
a paragraph or page, (c) no figure or term contradicts paper/ifrs18-paper.md
or manual/ifrs18-transition-manual.md, (d) the deck has 12 to 18 slides, and
(e) the deck ends with a sources slide and a "Could not verify" slide.

2. CONTEXT
Reader: members of Saher's audit committee, in a meeting of about 20 minutes.
Saher Distributors Limited is a fictional company listed on the Pakistan Stock
Exchange, head office in Karachi, financial year ending 30 June, quarterly
reports under IAS 34.
Why it matters: the first IFRS 18 year is FY2028 (1 July 2027 to 30 June
2028), FY2027 is the restated comparative and is already under way, and the
change affects EBITDA, the loan covenant and investor briefings.
Must agree with: paper/ifrs18-paper.md and manual/ifrs18-transition-manual.md
(both final). Use the same figures, the same terms (for example OPDAI, MPM,
Adjusted profit after tax), the same assumptions A1 to A13, the same
illustrative 29.8% tax rate, and the same owners and dates. If the deck needs
to differ from either, stop and ask me.
Sources that win, in this order: (1) the text of IFRS 18 (April 2024 PDF I
supplied) and IAS 7 as amended by IFRS 18, (2) SECP S.R.O. 2444(I)/2025,
(3) ICAP publications, (4) IASB, IFRS Interpretations Committee and ESMA
documents, (5) audit-firm guidance. Blogs and AI answers are never enough
alone. Take sources from the paper and manual; do not add new ones without
asking me.

3. FORMAT
File: deck/ifrs18-audit-committee-deck.pptx (PowerPoint), in my connected
repository folder, built directly from the final paper and manual.
Length: 12 to 18 slides, for about 20 minutes.
Cover, in any sensible order (ICAP brief, page 8):
(a) what is changing and when, including Pakistan status and the first
    application year for Saher;
(b) the effect on Saher's numbers: restated profit or loss, operating profit,
    OPDAI and EBITDA, covenant cover and headroom, Adjusted profit after tax,
    and cash flows;
(c) the decisions the committee must take, each with a recommendation;
(d) the risks, each with its mitigation and owner;
(e) the next steps and timetable.
Style: one message per slide, a headline that states the point, few words,
numbers in tables or simple charts. Speaker notes on each slide with what the
presenter should say.
Citations: a short source line on every slide that states a fact, using the
same style as the paper, for example (IFRS 18 para 69). End with a sources
slide (title, author or body, date, URL) and a "Could not verify" slide.

4. CONSTRAINTS
- Cite a source I can open, with a paragraph or page, for every statement
  about IFRS 18, IAS 7, SECP or ICAP. Never invent a source, a quote, an
  S.R.O. number or a paragraph number. If you cannot find a source, say so.
- Saher Distributors Limited is fictional. Use only the figures I give you.
- Use only figures that appear in the final paper or manual, or that are
  simple arithmetic on them; show any new arithmetic in the speaker notes.
- You may decide on slide order, headlines, layout, charts and wording.
  You must ask me before adding any figure, decision, risk, owner or date
  that is not in the paper or manual.
- Build the .pptx directly; there is no Markdown stage for the deck.

PASS-OR-FAIL CHECKS
1. Every slide that states a fact about IFRS 18, IAS 7, SECP or ICAP has a
   source line with a paragraph or page.
2. Every figure and term matches the final paper and manual.
3. The restated figures shown add up to profit before taxation of
   Rs 1,510 million and profit for the year of Rs 1,060 million.
4. All five Format topics (a) to (e) are present.
5. The deck has 12 to 18 slides, a sources slide and a "Could not verify"
   slide.
6. Every decision slide states the decision, the options and a
   recommendation.
7. No figures are used other than those in the paper and manual, simple
   arithmetic on them, or figures labelled illustrative.

GRADED AREAS (grade each out of 10, with evidence)
1. Clarity for the audit committee: 10 means a non-accountant member can
   follow every slide in one pass, each headline states its point, and
   there is no unexplained jargon.
2. Decision-readiness: 10 means every decision is stated with options, a
   recommendation and its consequence, so the committee can decide in the
   meeting.
3. Accuracy and sourcing: 10 means every fact can be found at the source
   cited, sources are mainly primary, and nothing is invented.
4. Agreement with the paper and manual: 10 means no figure, term, owner,
   date or assumption differs from the final paper and manual.
5. Honesty about limits: 10 means the "Could not verify" slide is complete
   and every assumption relied on is named.
```

## 2. What has been done

**Paper** (`paper/ifrs18-paper.md` and `.docx`, 2,987 words, Status: Final)
- Drafted to the brief, then improved over six rounds: paragraph citations checked against the IFRS 18 April 2024 PDF, the C3 reconciliation moved to Appendix A, and clarity fixes.
- Reader decisions recorded in the chat:
  - the S.R.O. became the primary source for Pakistan;
  - the 29.8% effective rate (450 ÷ 1,510) is used as an illustrative MPM tax rate (A11);
  - the word limit excludes tables, appendices and references.
- ChatGPT review (7.8/10). Claude answered every finding:
  - **Accepted:** the OPDAI label (ESMA, p. 8); the reconciliation starting from OPDAI; the full MPM note; all five categories; the "other" lines split; the cash flow adjustments (IAS 7 para 20).
  - **Partly accepted:** WPPF/WWF.
  - **Rejected, with reasons:** T-bills.
- Converted to .docx after the Markdown was confirmed final.

**Manual** (`manual/ifrs18-transition-manual.md` and `.docx`, 4,446 words, Status: Final)
- Brief drafted by Claude and approved by the user.
- First draft, then grading rounds.
- ChatGPT review (8.7/10). Claude answered every finding:
  - **Accepted:** interim MPM scope; IAS 8, IAS 28 and IAS 34 cited; the IFRIC/IASB tax papers cited directly (which corrected A5 in both documents); the paper's date.
  - **Partly accepted:** written tax conclusions for each fund; the para 83 note.
  - **Rejected:** two findings, because ChatGPT had reviewed an older paper.
- Completeness round F1–F8:
  - F1 (High): the IAS 8 note in the FY2027 accounts.
  - F2–F8: the para 82 and 83 tables, a worked cash flow section, timetable rows, two checklist items, the quarterly template and glossary terms.
- Converted to .docx after final.

**Deck** (`deck/ifrs18-audit-committee-deck.pptx`, 18 slides with speaker notes, final)
- Brief drafted by Claude, approved by the user and saved.
- **Round 1:** 17 slides; all 7 checks passed.
- **Round 2:**
  - OPDAI and WPPF/WWF spelled out on the slides;
  - one slide for each of the four decisions, with unconditional recommendations;
  - sources split over two slides at 10 pt.
- The user accepted two judgement calls: the six risks (restated from the paper and manual) and the "do nothing" option on each decision slide.

**Key Saher results** (Rs million, FY2026 figures standing in for FY2027):

| Measure | IAS 1 today | IFRS 18 |
|---|---|---|
| Operating profit | 1,845 | 1,665 |
| Profit before financing and income taxes | – | 1,920 |
| Profit before tax / profit for the year | 1,510 / 1,060 | 1,510 / 1,060 |
| EBITDA / OPDAI | 2,145 | 1,965 |
| Covenant cover (minimum 4×) | 5.23× | 4.79× |
| Headroom | 505 | 325 |
| Adjusted profit after tax (MPM, illustrative) | – | 1,038.9 |
| Operating cash flow change | – | +220 |

- First IFRS 18 year: FY2028 (1 July 2027 – 30 June 2028).
- Comparative year: FY2027.
- First IFRS 18 quarter: the quarter to 30 September 2027.
- Assumptions A1–A13 are shared by all three outputs.

## 3. Latest grades (by Claude, strict, with evidence in the chat)

| Output | Area 1 | Area 2 | Area 3 | Area 4 | Area 5 | Checks |
|---|---|---|---|---|---|---|
| Paper | Accuracy 9.5 | Saher analysis 9.5 | Clarity 9.5 | Completeness 9.5 | Honesty 9.5 | 7/7 |
| Manual | Usability 9.5 | Accuracy 9.5 | Agreement 9.5 | Completeness 9.5 | Honesty 9.5 | 7/7 |
| Deck | Clarity 9.5 | Decision-readiness 9.5 | Accuracy 9.5 | Agreement 9.5 | Honesty 9.5 | 7/7 |

**Grade history**
- Paper (total out of 50): 33 → 37 → 44 → 45.5 → 47 → 47.5.
- Manual, Usability / Accuracy / Agreement / Completeness / Honesty:

| Manual round | Usability | Accuracy | Agreement | Completeness | Honesty |
|---|---|---|---|---|---|
| R1 | 8.5 | 9 | 9.5 | 9 | 9 |
| R2 | 9.5 | 9 | 9.5 | 9 | 9.5 |
| After ChatGPT review | 9.5 | 9.5 | 9.5 | 9 | 9.5 |
| After F1–F8 | 9.5 | 9.5 | 9.5 | 9.5 | 9.5 |

- Deck: Clarity 9 → 9.5 and Decision-readiness 9 → 9.5; the other areas were 9.5 throughout.

**Gaps named and accepted** (the reasons no area reaches 10):
- Some sources were read only as web extracts (listed in "Could not verify").
- The Gazette copy of the S.R.O. was not found.
- Facts not supplied: the loan agreement (A12), the tax adviser's conclusion on WPPF/WWF (A5), actual tax rates (A11) and the FY2027 figures (A10).

## 4. What is left

1. Commit and push this handoff file in GitHub Desktop (suggested message: *"Add session handoff summary: briefs, work done, final grades, remaining steps"*).
2. Before submitting, review the Git history. Early commits named only "Commit", "commit" or "commit changes" are weak for rubric criterion 7. Later commits ("Final_Manual Markdown", "Manual marked Final", "Deck final") are clearer. Do not rewrite already-pushed history unless the course allows it.
3. Submit the repository link and the chat history as the assignment instructs.

No document work remains.

## 5. Where the documents are

| Item | Path in the repository |
|---|---|
| Paper brief | `brief/paper-brief.md` |
| Manual brief | `brief/manual-brief.md` |
| Deck brief | `brief/deck-brief.md` |
| Paper (final) | `paper/ifrs18-paper.md`, `paper/ifrs18-paper.docx` |
| Manual (final) | `manual/ifrs18-transition-manual.md`, `manual/ifrs18-transition-manual.docx` |
| Deck (final) | `deck/ifrs18-audit-committee-deck.pptx` |
| This handoff | `session-handoff.md` |

Main external sources:
- IFRS 18 (IASB, April 2024 PDF, supplied by the user);
- SECP S.R.O. 2444(I)/2025 (12 December 2025);
- ICAP Reports of the Boards 2025, pp. 162–163;
- ESMA32-193237008-9180 (17 February 2026);
- IASB ED/2026/2 and staff paper AP12 (2026).

Full references are in each document.
