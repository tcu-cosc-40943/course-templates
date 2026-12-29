---
description: Design one use case, non-use-case FR, or subsystem into its area's design-of-record, drafted from the template. Stops before any code.
argument-hint: <UC-ID, FR-ID, or subsystem>  (for example /design UC-EVA-submit-evaluation or /design FR-NOT-weekly-reminder)
---

# /design: turn a use case, a non-use-case FR, or a subsystem into a design-of-record

Take the target named in `$ARGUMENTS` (a use case such as `UC-EVA-submit-evaluation`, or a non-use-case FR or subsystem, see below) and produce its **design-of-record**: its area's document at `docs/design/<area>.md`, written from the team's template. This is the first of two build stages, and **it stops before any code**. `/implement` with the same handle builds only from a design this command leaves behind after a teammate has merged it.

The use case is the contract, its business rules and cited `FR-*` are the acceptance criteria, and the glossary fixes the vocabulary. The design says only *how*: it **cites** `UC-*`, `FR-*`, and `BR-*` by identifier and never restates them.

**The specification is authoritative, not infallible. Challenge it.** When a step is ambiguous, rules contradict each other, the code does not support an assumption, or a constraint is out of date or not good practice, **ask the developer or push back. Do not silently comply, do not invent the missing detail, and do not inherit a constraint just because it is written down.** Name the gap, say what you would do and why, and propose the specification edit. A step no requirement backs, or a cited identifier that does not exist, is a question to raise.

## Designing a non-use-case FR or a subsystem

The handle can also name machinery no single use case owns: a **non-use-case FR** (`/design FR-NOT-weekly-reminder`) or a **subsystem** (`/design AI proxy`). The developer names the thing; gathering its requirements is your job. The phases apply with these substitutions:

| | For a use case | For an FR or a subsystem |
|---|---|---|
| **Handle** | the `UC-*` | the FR, or a subsystem name matching a cross-cutting row in section 5.2 of the architecture-of-record. If it fits several rows, ask which; if it fits none, it is a change to the architecture-of-record, not scope to invent |
| **Contract** | the steps and extensions | the FR, or the FRs the subsystem serves, plus every `SI-*`, `CO-*`, `DI-*`, quality attribute, and `BR-*` that cites one of them or that they cite. List the callers too, since machinery no caller needs is speculative. **Show the set at the top of the Phase 2 draft**, one line each on why it is in |
| **Home** | `<area>.md` | the FR's area document (`FR-NOT-*` in `not.md`), under a heading named after the FR or subsystem. A subsystem serving FRs from several areas gets its own document, named after its section 5.2 row. An `SI-*`, `CO-*`, `DI-*`, or quality attribute is designed with what it serves |
| **Sequence labels** | the use case step | the "shall" clause or stated condition it realizes |
| **Tests** | the main flow and every extension | one row per "shall" clause and stated condition. For `FR-NOT-weekly-reminder`: a student who owes an item due that day gets exactly one email, and one who has submitted, or owes nothing, gets none |
| **Missing requirements** | a step no requirement backs | anything no gathered requirement states (a retry, a rate limit, what data may leave the system): propose it as a requirement in Phase 2, never design it unasked |
| **Record** | the use case's row | each realized FR's row, by the same rules. An `SI-*` has no row; name it in *Realizes* with its FRs, which is also how `/implement` finds the design |

## The five modes

Every run is one of five modes, decided by two questions: does a design-of-record cover the target, and does behavior change? Phase 1 names the mode from the row's Design cell and Build state, the Phase 2 draft opens with it, and Phase 4 moves the row exactly as the table in section 3 of `docs/traceability.md` says.

| Mode | The row | What the run does |
|---|---|---|
| **New** | Design blank, nothing built | designs from the specification |
| **Redesign** | Design `design/<area>.md`, built, behavior changes (usually `(spec ahead)`) | revises the design in place and writes the change as a Pending redesign entry |
| **Refactor** | Design `design/<area>.md`, built, behavior stays | as a redesign, with nothing in the specification changed |
| **As-built** | Design `legacy`, and no change is wanted | captures the design the code already embodies; ends at the merge |
| **Legacy + change** | Design `legacy`, and a change is wanted (usually `legacy (spec ahead)`) | an as-built baseline, then the change on top, in one pull request |

A Design cell citing `design/architectural-design.md#…` counts as a design-of-record, so a change to it is a redesign or a refactor, but every area inherits section 8: say so in Phase 2 and get the developer's agreement before editing it. If the Design cell and the developer's request disagree (a `legacy` row the developer calls a redesign), ask.

If no target is given, ask what to design, or list the rows in `docs/traceability.md` (use cases and non-use-case FRs) whose **Build** is `❌ Not started` or whose Design cell contains `(spec ahead)`, earliest **Release** first.

Work in phases. **Draft the design yourself; do not ask the developer to sketch or draft anything first.** Phase 2 stops for approval before the document is written.

## Phase 1: understand the specification (read only)

Read skeptically. Raise anything that looks wrong in Phase 2, or sooner if it blocks you.

1. **The use case** in `docs/requirements/use-cases.md`, found by its identifier rather than read whole: actors, trigger, pre- and postconditions, main success scenario, every extension, the Business Rules field, and Associated Information.
2. **Its rules and requirements:** each `BR-*` it cites in `docs/requirements/business-rules.md`, and any `FR-*` or quality attribute in `docs/requirements/software-requirements-specification.md` it depends on. Confirm every cited identifier exists.
3. **The vocabulary** in `docs/requirements/project-glossary.md`. Use its terms; introduce no synonyms.
4. **Open questions** in `docs/requirements/OPEN-ISSUES.md` that touch it.
5. **The architecture-of-record**, `docs/design/architectural-design.md`: the area's component, the containers, the ranked architecturally significant requirements, and **section 8 (Crosscutting Concepts) in full**. Its 8.2 rules bind this design; cite them, do not restate them.
6. **What exists, and the mode:** the row in `docs/traceability.md`, and `docs/design/<area>.md` if the area has one. If it exists, you revise it in place (a design not yet built is simply revised; that is not a redesign). **Name the mode** (*The five modes*):
   - **As-built and legacy + change:** the code came first and has no design. Read the code (step 8) and capture the design it already embodies (its real classes, flow, and schema), not a fresh design the code would contradict. The code says what the design *is*; the specification says whether it is *right*. Each place the code departs from the specification is a question for Phase 2.
   - **Redesign, refactor, and legacy + change:** read the current design (or the as-built baseline) and its code; Phase 2 leads with what changes. A specification change comes first: if it has not merged into `main`, make it on this branch as the first commit.
7. **The template**, `docs/design/design-of-record.md` if the team keeps it there, or the [course copy](https://github.com/tcu-cosc-40943/course-templates/blob/main/design/design-of-record.md). Its italic instructions are part of the brief, except the practice sketch, which is for the developer: you draft directly.
8. **The existing code** the area touches, if any; the design extends it. Record the commit of `main` you read for the template's *Designed against* line.
9. **The team's charter** (`CLAUDE.md` or `AGENTS.md`) for project-wide constraints and the things the agent must not do.

## Phase 2: draft the design and wait

Draft every section of the template **in the proposal itself**, so the shape is reviewed while it is cheap to change. The template says what each section holds; these points are the ones most often missed:

- **The as-built baseline** (legacy + change only, first): the design the code embodies today, in the same sections as any design, with each departure from the specification flagged. It is reviewed as the starting point, so the change below reads against it.
- **What changes** (redesign, refactor, and legacy + change, at the top, after any baseline): the trigger (the specification change, or the reason for a design-only change); the interactions, components, contract rows, and data that change; each key decision it replaces, which stays in the document marked **Superseded**; and the test rows that change, naming every existing test that asserts the old behavior. **Say whether behavior changes at all**, because that decides the row in Phase 4. In Phase 3 the list becomes this target's `###` entry in the `## Pending redesign` section the template describes.
- **The sequence diagram** labels each interaction with the use case step it implements.
- **The API contract**, one row per endpoint or scheduled job, gives the error each extension returns in the shape section 8.2 fixes. **Never drop this section.**
- **Key decisions** are only the ones a reader could not recover from the code, each naming the alternative it rejected and why. If you cannot name a rival, it probably is not a decision.
- **Tests:** one row per flow, the main success scenario and **every** extension. `/implement` writes exactly these.

**Then list what you had to assume:** every point the specification, the architecture, and the code did not settle. That list is context the specification is missing. For each item, propose where it belongs (the specification, the charter, or this design) and ask the developer.

**Watch your own scope.** Every interaction in the sequence diagram must name a use case step. One with no step is a missing requirement (it goes to the specification and the client) or scope creep (it comes out). Do not add an admin override, a retry queue, a status field, or a notification the use case does not ask for.

**Present the draft and the list of assumptions in plan mode, and wait for the developer to accept the shape.** Accepting the shape lets you write the document; it is not the approval, which is a teammate's review of the pull request in Phase 4. **Edit nothing in Phase 2.**

## Phase 3: write the design-of-record (after the shape is accepted)

Work on a branch, never on `main`. Write or revise `docs/design/<area>.md` from the template, named for the lowercase area code (`eva.md` for `UC-EVA-*`), and follow its rules: one document per area, revised in place; cite, do not restate; pin down what a wrong guess would break and leave the rest to the build.

- **Legacy + change takes its commits in one order:** any specification fix not yet merged into `main`, then the as-built baseline, then the change (the document revised in place plus its `## Pending redesign` entry). The reviewer then reads the change as a diff against what the code does today.
- **A change to the architecture-of-record** the developer accepted in Phase 2 goes into `docs/design/architectural-design.md` on the same branch, listed under "Changes to the architecture-of-record". Never make one the developer has not seen.
- **A specification defect** the developer agreed to fix is edited in `docs/requirements/` on the same branch, and a question only the client can answer goes into `OPEN-ISSUES.md`.

## Phase 4: record the design and open the gate

1. In `docs/traceability.md`, on the branch, update the row (or each realized FR's row) by its mode's line in section 3's table, and nothing more. A new design sets Build to `📐 Designed` and Design to `design/<area>.md`, and leaves Code, Tests, and Verify empty for `/implement`. An as-built run changes only the Design cell, from `legacy` to `design/<area>.md`. A redesign, refactor, or legacy + change writes `design/<area>.md (redesign pending)`, replacing any `(spec ahead)`; when behavior changes it also sets Build to `🟡 In progress`, lowers `✅ Verified` to `🟡 Partial`, and names in the Tests cell the tests that assert the old behavior. The row becomes true when the pull request merges.
2. **Run the questions test** in a fresh session: tell the developer to open a new agent session in plan mode and give it only the use case, its business rules, section 8 of the architecture-of-record, and the design, with the prompt in the template's last section. For each guess on the list, fix the design or keep it with a one-line reason a wrong guess breaks no requirement.
3. **Commit** the design, the traceability row, and any specification fix, and draft the pull request description from `.github/PULL_REQUEST_TEMPLATE.md`: the use case under Traces to; under What changed, the assumptions, what the challenge found, and the specification edits they caused, plus, for a redesign, whether behavior changes and a pointer to its Pending redesign entry; the questions test in a collapsed `<details><summary>Questions test</summary> … </details>` block under How it was verified; and under Reviewer focus, the decisions most likely to be wrong and any change to the architecture-of-record.
4. **Hand off.** Tell the developer the design is on a branch with a pull request ready. **It is approved when a teammate who did not write it reviews and merges it.** After it merges, run `/clear` and then `/implement` with the same handle, in a fresh session that reads the merged design rather than this conversation. **An as-built run ends at the merge**, since there is nothing to build: each departure from the specification it flagged becomes a specification edit (if the code is right) or an `OPEN-ISSUES.md` entry (if the code is wrong), and a code fix is then a redesign. A legacy + change run hands off to `/implement` like a redesign.

The method behind these steps is Phase C of the course's [method](https://washingtonwei.github.io/cosc-40943/method/), and the worked example is Project Pulse's [`not.md`](https://github.com/Washingtonwei/project-pulse/blob/main/docs/design/not.md).
