# Blog Structure — for the scanner, the reader and the answer engine

A blog is read three ways at once:
1. **The scanner** skims headings and bold text in 10 seconds and decides whether to stay.
2. **The reader** reads every word if the scanner was convinced.
3. **The answer engine** (Google, AI Overviews, ChatGPT, Perplexity, Gemini) lifts self-contained chunks to quote.

Every structural choice must serve all three.

## Pick the post type first

| Type | Search intent | Spine | Length |
|---|---|---|---|
| **Answer post** | "why / how / what is" query | One question, answered surprisingly well | 1,800–2,400 |
| **Playbook** | "how to" with steps | A method with named steps | 1,800–2,800 |
| **Point of view** | No query; shareable | A contrarian belief, proven | 1,200–1,800 |
| **Story post** | Trust / brand | One real journey, with the lesson | 1,500–2,200 |
| **Comparison** | "X vs Y", "best X for" | An honest verdict, with criteria | 1,800–2,800 |
| **Data post** | Citations, links | Original numbers, interpreted | 1,200–2,200 |

Lengths are for the article, without the FAQ. The length comes from depth (see `depth.md`): a mechanism, a worked
example and an edge case in each section. Never padding.

## The default anatomy

```markdown
---
title: <= 60 chars, primary keyword near the front, specific promise
meta_description: 120–160 chars; answer + reason to click
slug: short-keyword-slug
primary_keyword: ...
secondary_keywords: [...]
author: <real person from brand pack>
updated: YYYY-MM-DD
---

# Title (one H1 only)

*Dek: one line that sharpens the promise.*

Introduction (110–160 words, about 6–9 lines): the hook line, then the reader's situation as a real moment from the
story bank or a clearly framed "Say you…" scenario. Name the belief the reader holds, show what it costs them, and
say what the piece will show. A one- or two-line intro is too thin to earn the scroll.

**Answer block:** 40–60 words that answer the title's question directly and completely, in plain language. This is the chunk answer engines quote.

## Key takeaways
- 3–5 bullets, each a complete claim (not a teaser)

## <Question the reader actually asks>?
First 1–2 sentences: the direct answer. **Key sentence in bold.**
Then depth: why, an example, a detail, data with source.
End on a forward pull (see bridges-and-loops.md).

## <Next question>?
...

## <The original section>
Something only this brand can say: its own data, story bank pattern, named framework. This is the information gain. Without it, the post doesn't ship.

## What to do next / The method
Concrete steps. Numbered if order matters.

## FAQ
5–7 real questions, phrased the way people ask them in forums like Reddit: first person, specific, a little anxious
or blunt ("Is it normal to hear nothing two weeks after a final interview?"), not keyword stubs ("Interview follow-up
timing?"). Find them in forums, People Also Ask and sales or support calls, then write them in your own words. Never
copy a post, quote a user or link the thread. Answer each in 60–100 words (3–5 sentences) that stand alone: the
honest answer, why, and what to do.

## <Closing question, e.g. "What should you do before your next X?">
Callback to the opening story + one action + soft CTA from the brand pack. Give the close its own H2: without one, it reads as part of the last FAQ answer.
```

## Section rules

1. **H2s as real questions** where the post type allows. Use the words searchers and customers actually use (mine them from calls, People Also Ask, Reddit), not clever labels. Clever goes in the body.
2. **Answer first, then earn it.** Each H2 opens with the direct answer, so the section works if lifted alone.
3. **Each section is self-contained:** name the subject again instead of "this" or "it" at the start of a section. An answer engine may quote section 4 without sections 1–3.
4. **Paragraphs:** 1–4 sentences. One idea each.
5. **Bold one key sentence per section**, the one a scanner should read if nothing else.
6. **Lists when the content is list-shaped; tables for comparisons.** Never turn an argument into bullets.
   **Visuals that explain: 2–3 per post.**
   - At least one table: a comparison, a decision table ("if this, do that"), a timeline, or a checklist with a "why
     it matters" column. Keep it to 3–6 rows and 2–4 columns, with short cells.
   - Charts (pie, bar, line) only with real, sourced numbers. Give the designer the type, the data and the source.
     Never chart invented or estimated numbers.
   - Diagrams for processes and choices: a decision tree, a flow, a stage map. A short decision tree can sit in the
     text as a fenced code block with `├──` / `└──` lines.
   - Every visual makes a point the paragraph makes. Decoration doesn't count.
7. **Every claim with a number has a source and a date**, or it comes from the brand's own data and says so.
8. **The brand appears in the body at most twice before the closing CTA**, and only where it's genuinely the answer.

## What separates great blogs from SEO filler

- **Information gain:** at least one thing the top 10 results don't say. If everything in the post exists on page one already, it has no reason to rank and no reason to be cited.
- **A real human in it:** a story, a quote, a named author with real experience.
- **A point of view:** answer posts still take a position. "It depends" is never the whole answer: say what it depends on and what you'd do.
- **Expert depth:** every main section goes problem → why it really happens → the expert fix, from the lens of a top
  practitioner, with at least one "most people do X; experts do Y, because Z". See `depth.md`.
