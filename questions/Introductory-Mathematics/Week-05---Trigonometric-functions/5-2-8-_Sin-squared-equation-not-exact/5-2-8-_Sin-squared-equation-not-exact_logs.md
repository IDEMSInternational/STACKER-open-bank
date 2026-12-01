# Metadata — Introductory-Mathematics/Week-05---Trigonometric-functions/5-2-8-_Sin-squared-equation-not-exact/5-2-8-_Sin-squared-equation-not-exact.xml

## Entry 1 — open bank seed

- **Source:** STACK question library, `samplequestions/stacklibrary/Introductory-Mathematics/Week-05---Trigonometric-functions/5-2-8-(Sin-squared-equation-not-exact).xml`, STACK commit f0a8aa51 2026-10-14.
- **Title:** 5.2.8 (Sin squared equation not exact)
- **Licence:** CC BY-SA 4.0, by STACK's authors.
- **Changed:** written out import-safe; plan written by code, with the plan reader's words.

## Entry 2 — quality pass (STACKER issue #74, 2026-11-26)

- **Changed:** aa is drawn after ang, as `ang+1+rand(20-ang)`, always above it; the plan says so.
- **Why:** the equation aa·sin²x = ang has no solution when ang > aa (10 of the 100 draws: prt2 could not run, the model answer had no value) and two, not the four the model answer counts, when ang = aa (5 more).
- **Checked:** tools/check_open_bank.py before: grading problem (prt2 did not run on some variants); after: clean.
