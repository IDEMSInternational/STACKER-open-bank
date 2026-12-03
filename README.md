# STACKER open bank

Questions with their plans, shared by every STACKER instance: the Planner and the Author start from one of
these when it fits what is asked, instead of writing from scratch. 

- `questions/<topic folders>/<name>/`: the question (`<name>.xml`, import-safe Moodle XML), its plan
  (`<name>_description.md`) and its log (`<name>_logs.md`: where it came from, its licence, what changed).
- `index/plan_library.json`: the search index STACKER's Planner reads (one entry per question).
- `index/examples_catalog.json`: the same questions as examples for STACKER's AI author (their fields, tags
  and topic).

## Where the questions come from

Seeded from STACK's question library (`samplequestions/stacklibrary` in
[STACK's source](https://github.com/maths/moodle-qtype_stack), commit f0a8aa51b 2026-10-14), by STACKER's
`tools/build_open_bank.py`. STACK's licence page says: "The other STACK sample questions and materials,
contained in the subdirectories of `samplequestions/`, is Licensed under the Creative Commons
Attribution-ShareAlike 4.0 International License" (https://creativecommons.org/licenses/by-sa/4.0/).
The HELM collection is left out: it is CC BY-NC 4.0.

Changes made to each question: written out import-safe (every element Moodle's importer would otherwise fill
with its own default), and a plan written for it. Each question's log names its source file.

## Golden questions

A question is golden when its folder also holds `<name>_golden.md`: why it is exemplary, in free Markdown.
The index marks it (`golden: true`, and the file's text as `golden_why`), and a golden question that fits what
is asked is proposed ahead of one that fits about as well. A rebuild never rewrites or removes a golden
question.

## Other questions

A question folder the seed didn't write (its log doesn't start with "## Entry 1 — open bank seed"), or one
changed since (its log has a later entry), is never rewritten or removed by a rebuild, and is indexed as it
is: its plan is its `_description.md`, its source and licence its log's `- **Source:** ...` and
`- **Licence:** ...` lines.

## Licence

CC BY-SA 4.0: each question's log (`<name>_logs.md`) names its source.

## Adding a question

In STACKER, make a question of your own bank a **community question**. STACKER sends it here as a pull request,
from a fork under your own GitHub account; it joins the bank when a maintainer accepts it. By sending a question
you agree to share it under CC BY-SA 4.0.

## Scores

`quality/review.jsonl` holds a rough score (1 to 5) made by an AI, which orders search results. It is not a review
of the question by a person.
