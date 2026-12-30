# 0093 — Solve the Yellow-Corner T Case

**Date:** 2026-12-30

**Lesson:** `0093-solve-the-yellow-corner-t-case.html`

## What was taught

- With both lower layers solved and the yellow cross up, put the two adjacent yellow-up corners on the right. The T hold has front-facing yellow at front-left and back-facing yellow at back-left.
- From that hold, apply J Perm’s `r U R′ U′ r′ F R F′` once. Lowercase `r` turns the two rightmost layers together in the `R` direction; uppercase `R` turns just the outer layer.
- Practise from solved using Sune → `U` → Anti-Sune. A sticker-permutation simulation verified the T hold and that the sequence leaves nine yellow stickers up and both lower layers solved. This record documents the lesson, not learner completion.

## Key non-obvious insights

- The adjacent pair alone does not select the algorithm. Both left yellow stickers facing left is a different case despite the same top view.
- The reproducible drill finishes orientation but doesn’t solve the entire cube. Verify the top and lower layers before checking last-layer positions.

## Zone of proximal development — next

Contrast the T case with the other adjacent pattern using a verified setup. Practise reading the two side-facing yellow stickers before introducing a second sequence.
