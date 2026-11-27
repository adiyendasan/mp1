# MP1 · Prompt Lab — Writeup

**Task:** extract `company`, `role` and `years_experience_required` from 10 job-posting snippets.
**Held constant:** model `gpt-4o-mini`, temperature 0.0. Only the prompt changes.
**Scoring:** deterministic accuracy (0-3 fields correct per snippet), parse rate, a 1-4 `gpt-4o` judge score, total cost and median latency.

## Results

| Strategy | Accuracy (mean of 3) | Parse rate | Judge score (1-4) | Total cost ($) | Latency p50 (s) |
| --- | --- | --- | --- | --- | --- |
| Zero-shot | 3.0 | 100% | 4.0 | ~0.000 | 1.455 |
| Few-shot | 3.0 | 100% | 3.9 | ~0.001 | 1.133 |
| Structured | 2.6 | 100% | 3.6 | ~0.001 | 1.204 |
| CoT | 2.9 | 100% | 3.8 | ~0.001 | 2.858 |

Over 10 snippets (30 fields each), zero-shot and few-shot got 30/30 fields right, CoT got 29/30 and structured got 26/30.

---

## 1. Which strategy won, and on what dimension?

**Zero-shot won overall, with few-shot tied on accuracy.**

- **Accuracy:** zero-shot and few-shot tied at a perfect 3.0. CoT was close at 2.9, and structured trailed at 2.6.
- **Parse rate:** a four-way tie at 100%. Output format was never a differentiator, so no strategy can win on this dimension.
- **Judge score:** zero-shot was highest at 4.0, followed by few-shot (3.9), CoT (3.8) and structured (3.6).
- **Cost:** zero-shot was cheapest. It rounds to $0.000 because it uses the shortest prompt and a short answer. The others were about $0.001, so the absolute gap is tiny at this scale.
- **Latency:** few-shot was fastest at p50 (1.13 s). CoT was clearly slowest (2.86 s), roughly double the others.

Zero-shot is the best overall pick: it tied for the best accuracy, topped the judge, and was the cheapest and simplest prompt. Few-shot is a close second and the fastest. With only 10 snippets, the 0.0-0.1 differences between zero-shot, few-shot and CoT are within noise. Only structured's 0.4 gap is large enough to take seriously.

---

## 2. What surprised you?

**The most elaborate prompt did the worst.** I expected the structured prompt (persona, explicit JSON schema, rules for ranges, zero and null) to do best, especially on the fuzzy snippets (j04 "around 6 years", j06 "7+ ... but exceptional candidates with less", j09 range 3-5) and the traps (j05, j10). Instead it lost about 4 fields out of 30 against zero-shot. More instruction did not mean better output.

*Likely cause, to verify against the "Every miss" cell:* the schema comment describes `role` as "the job title only (no seniority-neutral filler, no team name)". That wording is confusing and may have led the model to trim titles, for example dropping "Senior". The scorer needs an exact string match on `role`, so a small trim costs a full point.
`[fill in: which snippet ids structured missed, which field, and what it returned versus gold]`



---

## 3. For your capstone domain, which strategy would you reach for first?

My capstone is an internal HR assistant: it collects internal HR documents and offers a search-style interface where anyone can ask a question in plain language and get an answer.

I would reach for the **structured (system-prompt) strategy first**, with a couple of worked examples added as few-shot where needed. The main risk in an HR assistant is not formatting but *fabrication*: confidently stating a leave policy or benefit rule that the documents do not contain. The j10 trap in this lab (a model inventing a number when none is stated) is the same failure, and a system prompt is the right place to set rules such as "answer only from the provided documents, cite the source, and say you don't know and point to HR if the answer is not there". I would keep CoT out of the user-facing path because it roughly doubled latency here, which hurts an interactive search box.



---

## 4. If you had another day, what would you try next?

1. **More snippets and harder ones.** Ten snippets is too few to separate three strategies that scored 2.9-3.0. I would add 20-30 harder examples (ambiguous titles, several companies in one snippet, conflicting years) so a ceiling effect does not hide differences.


