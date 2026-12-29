# Five workflows, one matrix

How to move a change from specification to code, whether you are building something new or changing something old. The short version is in the [README](README.md#five-workflows-one-matrix).

Building something new is the easy case. Most of software engineering is changing what is already built: a client changes their mind, a rule turns out to be wrong, or your team inherits code from last year's team that nobody ever designed. `/design` and `/implement` handle all of it, and section 3 of `traceability.md` remembers where each use case stands, so nobody has to.

## Two questions pick the workflow

Ask: **does a design-of-record cover this use case, and does its behavior change?**

| Workflow | When | Pull requests |
|---|---|---|
| New feature | no code yet | specification, `/design`, `/implement` |
| Redesign | designed and built, behavior changes | specification, `/design`, `/implement` |
| Refactor | designed and built, behavior stays the same | `/design`, `/implement` |
| As-built | built but never designed, and you only want the design written down | `/design`, and it ends there |
| Legacy + change | built but never designed, and you want to change it | specification, `/design` (today's design first, then the change), `/implement` |

The order never changes: **the specification first, then the design, then the code.** Each step is its own pull request, so each gets its own review, and "merged" means a teammate who did not write it reviewed it and merged it into `main`.

A **bug fix** needs no `/design`. If a use case or business rule already says what should happen, fix the code, add a test that would have caught it, and cite the identifier. If none does, fix the specification first.

## Three words in the Design column

The Design column of section 3 says where a row stands, so anyone (including your agent) can tell what happens next:

- **`legacy`**: the code exists but has no design-of-record. That is code you inherited, or code written before your team started designing.
- **`(spec ahead)`**, after the file name: the specification changed and the design has not caught up. The specification pull request writes it.
- **`(redesign pending)`**: a new design is approved and the code does not match it yet. `/design` writes it and `/implement` removes it.

Two rules keep the matrix honest. **Build follows the code and Verify follows the tests**, never the other way round. And **a redesign that changes behavior lowers both** until it is built, because the code no longer does what the approved design says.

## Example: a new feature

Project Pulse's [`UC-NOT-remind-non-submitters`](https://github.com/Washingtonwei/project-pulse/blob/main/docs/design/not.md) (email students who have not submitted their weekly report):

| After | Build | Verify | Design |
|---|---|---|---|
| specification pull request | ❌ Not started | | |
| `/design` pull request | 📐 Designed | | `design/not.md` |
| `/implement` pull request | ✅ Built | ✅ Verified | `design/not.md` |

## Example: a redesign

Project Pulse let a student create a missing actor without leaving the use case editor. That added extensions to `UC-DOC-create-use-case` and `UC-DOC-edit-use-case`, which were already designed in `design/doc.md` and built, so it changed built behavior. It took three pull requests: the specification ([#152](https://github.com/Washingtonwei/project-pulse/pull/152)), the design ([#153](https://github.com/Washingtonwei/project-pulse/pull/153)), and the code ([#154](https://github.com/Washingtonwei/project-pulse/pull/154)). For a row that starts built and verified, the rules move it like this:

| After | Build | Verify | Design |
|---|---|---|---|
| before the change | ✅ Built | ✅ Verified | `design/doc.md` |
| specification pull request | ✅ Built | ✅ Verified | `design/doc.md (spec ahead)` |
| `/design` pull request | 🟡 In progress | 🟡 Partial | `design/doc.md (redesign pending)` |
| `/implement` pull request | ✅ Built | ✅ Verified | `design/doc.md` |

The `/design` pull request revises the design in place and lists exactly what changes in a `## Pending redesign` section, including every existing test that asserts the old behavior. `/implement` builds only that list, changes each old test in the same commit as the code it tests, and deletes the section. A test is changed or deleted, never loosened to make it pass.

## Example: a refactor

Same as a redesign, minus the specification pull request: the code changes shape (a class split, logic moved to one owner) but does what it did before. The row gets `(redesign pending)` and then loses it, and Build and Verify never move, because the behavior never changed.

## Example: as-built

Project Pulse's `UC-RUB-create-rubric` (the course admin creates a rubric) was built and tested before Project Pulse designed anything, so its row reads `✅ Built`, `✅ Verified`, `legacy`. Suppose next semester's team needs a map of that code. `/design UC-RUB-create-rubric` reads the code and the specification side by side and writes `docs/design/rub.md`, describing **what the code does today**: the sequence from form to database, the decisions the code already reflects, and the test list.

If it finds a gap (say the code accepts two rubrics with the same name and the use case says names are unique; an invented example), it does not touch the code. The gap becomes a specification edit if the code is right, or an `OPEN-ISSUES.md` entry if the code is wrong. The pull request merges, the Design cell becomes `design/rub.md`, and **that is the end**: there is nothing for `/implement` to build. Fixing the open issue later is an ordinary redesign.

## Example: legacy + change

Project Pulse's `UC-EVA-submit-evaluation` (a student submits peer evaluations) also reads `legacy`. Suppose the client adds a rule (an invented one): **a score of 4 or lower must come with a public comment**.

1. **Specification pull request.** Add the rule to the use case, plus an extension for a low score with no comment. The row becomes `legacy (spec ahead)`.
2. **`/design` pull request**, with its commits in a fixed order:
   1. **A specification fix**, only if one is needed and not yet in `main`. Reading the code is when you find out what the specification forgot.
   2. **The as-built baseline**: a new `docs/design/eva.md` describing the code as it is today. The reviewer asks one question: is this what the code does now?
   3. **The change**: the same document revised for the new rule, plus its `## Pending redesign` entry. Because the baseline came first, this commit's diff shows only the change.

   The row becomes `🟡 In progress`, `🟡 Partial`, `design/eva.md (redesign pending)`.
3. **`/implement` pull request.** Build the change, and update the row to `✅ Built`, `✅ Verified`, `design/eva.md`.

Your area now has a design-of-record for the first time, and its next change is an ordinary redesign.

## Where a design comes from

| Workflow | The design is written from | and checked against |
|---|---|---|
| New feature, redesign, refactor | the specification | the code it will shape |
| As-built, and the legacy baseline | the code | the specification |

An as-built design describes the code, because a design-of-record must be true: a document describing the specification's ideal next to code that does something else would let the matrix claim a match that does not exist. The specification still has the authority. The code says what the design *is*, and the specification says whether it is *right*. Every place they disagree is a question for your team before the design is written:

- **The code does something the specification never mentions.** Often the code is right and the specification forgot it, so the specification catches up.
- **The code contradicts the specification, or skips part of it.** The specification wins. The design describes the code honestly and flags the gap, and your team decides whether to fix it now (legacy + change) or record it in `OPEN-ISSUES.md`. Never rewrite the specification to match buggy code: that hides the bug.
