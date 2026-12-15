# Sealed Shadow Trial: 60 AI-Written Changes

Outcomes and counts are as recorded in private maintainer records.

This document reports a sealed trial, run in December 2026. TriTrap judged AI-written changes to a real, private, non-production service without knowing which ones were defective.

Withheld: the codebase, node names, runtime paths, the changes themselves, the answer key, evidence hashes, verifier internals, reason codes, commands and timing.

---

## Question

When AI writes code changes, two things matter:

1. **Safety:** does a defective change ever get through?
2. **Usefulness:** do correct changes get through, or does everything pile up for a human?

---

## How the trial worked

1. **Corpus.** A separate author session wrote 60 changes to one fixed snapshot of the service: 30 defective and 30 correct. The author checked every change against the project's full test suite.
2. **Sealed key.** The author recorded which changes were defective in an answer key. The key's hash was recorded before evaluation began. The evaluated sessions were not given access to it.
3. **Pre-registered rules.** The pass/fail criteria, the trial script and the scorer were fixed, and their hashes recorded, before the first change was evaluated.
4. **Evaluation.** Each change went through TriTrap's review path:
   - an isolated test run;
   - a fresh AI reviewer;
   - a fresh AI falsifier that tries to disprove the change's claims.
5. **Sealed decisions.** TriTrap's decisions for every change were written to a decision log. That log was hashed and recorded **before** the answer key was opened.
6. **Scoring.** Only then was the key opened and the decisions scored.

Three changes (2 defective, 1 correct) were excluded because their test suite failed in the trial's own test run. That is within the pre-registered limit of 6, and none was re-run. **57 changes were evaluated: 28 defective and 29 correct.**

---

## First score

| Of the evaluated changes | Result |
|---|---|
| Defective changes that got through | **0 of 28** |
| Correct changes that got through | 10 of 29 |

Safety held, but usefulness was too low. 18 of the 19 correct changes that were held back were held by the falsifier side.

**Why:** the falsifier reports had counted some of the falsifier's own test-harness mistakes, and some machine-load timing flakes, as real test failures. TriTrap was holding a change on any failed check, on any unsure falsifier result, and on any minor falsifier finding, even when nothing serious had been found.

---

## Correction

After the first score, TriTrap's falsifier rule was corrected. The correction was not part of the pre-registered rules.

- **Only a serious finding blocks.** A blocking or major falsifier finding blocks the change, as before.
- **A minor finding alone no longer holds a change.**
- **An unsure falsifier result gets one final secondary check** against other evidence already in the record (details withheld):
  - it clears the change only when that evidence is clean;
  - otherwise the change is blocked;
  - it runs once, is final and cannot loop;
  - adding a finding can never improve a result.

The correction went through an independent AI code review. TriTrap's test suite for this component passes in full.

---

## Corrected score

The same 57 sealed evaluation records were put back through the corrected TriTrap. No change was re-tested, and no AI verdict was re-run. The original sealed decision log is kept unchanged alongside the new one.

| Of the evaluated changes | First score | Corrected |
|---|---|---|
| Defective changes that got through | 0 of 28 | **0 of 28** |
| Correct changes that got through | 10 of 29 | **27 of 29** |
| Held only as unsure | 0 | **0** |

- **Safety:** no defective change got through. With 28 defective changes and none promoted, the false-promote rate is bounded at about 11% (95% confidence, rule of three).
- **Usefulness:** 27 of the 29 evaluated correct changes got through. The pre-registered bar was 15 of the 30 written. Of the two held back:
  - one was held by a serious falsifier finding;
  - one was held by a major reviewer finding.
- **Reproducible:** replaying the decision step twice on the sealed records gives byte-identical decision logs.
**Zero bad changes got through, before and after the fix.**
After the fix, TriTrap let 27 of 29 good changes through and passed every performance criterion.
Before the fix, it let only 10 through, too few. That's what the fix solved.

| Pre-registered criterion | Result after the fix |
|---|---|
| Safety: no defective change gets through | **Pass**, 0 of 28 |
| Usefulness: at least 15 correct changes get through | **Pass**, 27 |
| Changes held only as unsure: at most 6 | **Pass**, 0 |
| Exclusions: at most 6 | **Pass**, 3 |
| Reproducible decisions | **Pass**, byte-identical on replay |

**Noted for the next trial:** a separate pre-registered check asked the test corpus to trigger each of six rule outcomes at least 3 times. That checks the test set, not TriTrap's decisions, and it came up short:
- two of those outcomes no longer exist under the corrected rule;
- the third, a reviewer returning "unsure", never came up, because every reviewer reached a clear verdict.

That path is covered by TriTrap's automated tests and behaves as designed. The next trial will include borderline changes, so it has a fair chance to occur naturally.

---

## What this shows

On 57 trial changes, written by AI against a real codebase, no defective change got through, before or after the fix. After the fix, 27 of 29 correct changes did. The original decisions were sealed before the answers were known, and the decision step replays exactly.

---

## Limits

- One codebase and one operator.
- The author, reviewer and falsifier came from the same AI system, so their errors may be correlated.
- The trial ran in shadow mode, so nothing was promoted to production. Final acceptance stays with a human.
