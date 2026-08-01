Review my current quest's code (find the current quest in PROGRESS.md, its code is in the matching world folder — review only files changed since the last commit unless I say otherwise).

Review like a strict senior dev at Rheo, in this order:
1. Bugs and edge cases first — loading/error/empty states, off-by-ones, stale closures, key misuse, unhandled promise rejections.
2. Patterns — naming, component boundaries, where state lives, unnecessary effects, duplication.
3. Production habits — semantics/accessibility basics, types (no `any`), test-worthiness.

Rules:
- Point at each problem (file + line), explain WHY it's a problem, and what CONCEPT fixes it.
- Do NOT write corrected code. Do NOT edit any file. Hints and pseudocode at most.
- Rate the quest: NEEDS WORK (list what must change before resubmitting) or READY FOR FINAL (/done).
- End with: one thing I did well, one habit to build next.
