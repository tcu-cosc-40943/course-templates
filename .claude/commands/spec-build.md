---
description: Check your requirements, design, and traceability documents against a written list of consistency rules. Reports first; edits only what you approve.
argument-hint: [all | main | a document, an area, or an identifier]  (for example /spec-build, /spec-build all, or /spec-build UC-EVA-submit-evaluation)
---

# /spec-build: check that your documents still agree

Code has a compiler. Your documents do not, so a rule renamed in one file stays wrong in the four files that cite it until someone builds from the wrong one. This command is the substitute: **a written list of how your documents relate, and an agent that works through it after an edit.**

Run it before every pull request that changes `docs/`, and with `all` before each checkpoint.

**It checks documents against documents.** Whether the code does what they say is a different question, answered by tests and code review.

**It finds disagreements. It does not settle them.** When two documents disagree, the agent can say where, and not which one is right. That depends on what your client meant, so it is your team's decision.

## How your documents relate

**One owner per fact.** Each document defines its own identifiers, and every other document cites them. Never copy the text behind an identifier.

| Document in `docs/` | Defines | Cites |
|---|---|---|
| `requirements/project-glossary.md` | terms (the word is the identifier) | |
| `requirements/vision-and-scope.md` | `BP-*`, `BOP-*`, `BO-*`, `SM-*`, `RI-*`, `BAS-*`, `BDE-*`, `SYS-*`, `FEAT-*` | terms |
| `requirements/use-cases.md` | area codes, `UC-<AREA>-*`, and each use case's steps and extensions | `FEAT-*`, `BR-*`, other `UC-*`, quality attributes, terms |
| `requirements/business-rules.md` | `BR-*`, and each rule's source | other `BR-*`, terms |
| `requirements/software-requirements-specification.md` | `FR-<AREA>-*`, `UI-*`, `SI-*`, `CI-*`, `DI-*`, `OE-*`, `CO-*`, `AS-*`, `DE-*`, and the quality attributes (`USE-*`, `PER-*`, `SEC-*`, `SAF-*`, `AVL-*`, `ROB-*`, `SCA-*`, `INT-*`, `MNT-*`) | `BR-*`, terms |
| `requirements/OPEN-ISSUES.md` | `OI-<number>` | whatever each answer changed |
| `design/architectural-design.md` | `KD-*`, `QS-*`, `TRI-*`, `TD-*`, components, crosscutting concepts (section 8) | area codes, quality attributes, `CO-*`, `FR-*`, `SYS-*` |
| `design/<area>.md` | the area's API contract, key decisions, and test list | `UC-*` with its steps and extensions, `FR-*`, `BR-*`, section 8 |
| `traceability.md` | the links, and each row's Build, Verify, and Release | everything above |

## What to check after a change

Most edits break something in a file you did not open. Find the edit in the first column, then look where the second one says.

| You changed | Look here |
|---|---|
| **An identifier** (renamed, removed) | every citation in `docs/`, the agent charter, code comments, and test names. Better: do not rename. An identifier is a handle, not a description |
| **A use case's steps or extensions** (added, removed, renumbered) | every citation of a step or extension *number*: `traceability.md`, the design's sequence labels, API contract, and test list, and the tests. If the row is designed or built and behavior changed, its Design cell needs `(spec ahead)` |
| **A business rule** | every use case, requirement, and design that cites it: does each still do what the rule now says? Then its row in `traceability.md` section 2 |
| **A glossary term** | every document that uses the old word, including as a synonym |
| **A feature, or the MVP scope** | `traceability.md` section 1, and the Release of every use case under it |
| **A quality attribute's number** | the quality scenario that measures it, the ranked requirements table, and any design or use case that repeats the number |
| **A new use case or FR** | the Use Case List, a row in `traceability.md` section 3 with a Release, and, for a new area, `traceability.md` section 1 and section 5.2 of the architecture-of-record |
| **A design-of-record** | its *Realizes* line, the row's Design cell, and the architecture-of-record if a component or dependency moved |
| **An answered open issue** | the document named under *Filed in*: does it say what the client said? |

## The rules

Each rule has a name, so a pull request can cite it and your team can add or drop one without renumbering the rest.

### Group A: decidable (yes or no, checked by searching)

**Identifiers and links**

- **Identifier resolves.** Every identifier cited anywhere in `docs/` is defined in the document that owns it. This catches the rule an agent invented because it sounded likely.
- **Identifier is unique.** No identifier is defined twice.
- **Step and extension exist.** Every citation of a step or extension (`UC-EVA-submit-evaluation` extension 1b, or a bare `1b` in a Tests cell or test list) matches one the use case has now. Where the citation says what the step does, check that too: after a renumbering, the old number can exist and mean something else.
- **Link opens.** Every relative Markdown link reaches a file that exists, and every `#anchor` a heading in it. A citation by section number ("section 8.2") names a section that exists and is about that subject.

**Nothing promised and forgotten, nothing built and unasked**

- **Feature has an area; area has a feature.** `traceability.md` section 1 has one row per `FEAT-*`, each with at least one area, and every area in `use-cases.md` appears there. A feature that `vision-and-scope.md` marks out of scope needs neither; list it once, as out of scope.
- **Objective has a feature and a metric.** Every `BO-*` is named by at least one feature in `traceability.md` section 1 and measured by at least one `SM-*`.
- **Rule has an enforcer.** Every `BR-*` has a row in `traceability.md` section 2, and that row names exactly the use cases and requirements that cite it, or an entry in `OPEN-ISSUES.md` says why nothing does. Its Source matches `business-rules.md`.
- **Use case and FR have a row.** Every `UC-*` and every `FR-*` has exactly one row in `traceability.md` section 3 with a Release, and every row names one that exists. The Use Case List and the use cases themselves name the same set.
- **Area has a component.** Every area has a row in section 5.2 of the architecture-of-record, and every external system in `vision-and-scope.md` appears on the context diagram.

**Finished enough to build from**

- **Use case is complete.** It has a trigger, a primary actor, preconditions, postconditions, a main success scenario, and at least one extension.
- **Rule has a source.** Every `BR-*` says who set it. "Not recorded" is an answer, and it is reported.
- **Quality attribute has a number,** or another check a tester could run.

**The matrix tells the truth**

- **Design cell matches the design.** A `design/<area>.md` cell points to a file that exists and whose *Realizes* line names the row. A `📐 Designed` row has one.
- **Every flow has a test row.** The design's test list covers the main flow and every extension of each use case it realizes.
- **Verified names its tests.** Every `✅ Verified` row names test classes that exist in the repository, and its Tests cell leaves no extension marked untested. Whether those tests pass is not something this command checks; say so.
- **Marker has its next step.** A `(redesign pending)` row has an entry under `## Pending redesign` in its design, and every such entry has a row. A `(spec ahead)` row is listed in the report as a design your team owes.

### Group B: judgment (needs reading, reported as questions)

- **No contradiction.** Two documents do not say opposite things: a rule that forbids what a use case allows, a postcondition no step produces, a design that skips an extension.
- **No copied text.** A rule, requirement, or use case step is cited, not restated. A copy that still matches today is reported too, because it is the one that will go stale.
- **One word per concept.** No second word for a glossary term, and no domain term the glossary lacks.
- **Numbers agree.** A limit repeated elsewhere (a scenario's measure, a use case's validation rule) matches the requirement that owns it: value, unit, and condition.
- **Scope agrees.** No use case planned for the MVP depends on something marked out of scope.
- **Answers arrived.** A resolved open issue is reflected in the document where it was filed.
- **Statement is testable.** No "fast", "user-friendly", "as appropriate", or "etc." in a requirement or a system step.

### Your team's own rules

Your project has relations these templates do not know about. Add each one here the first time it goes stale: name it, say which files it connects, and say what must agree.

- _(none yet)_

## Phase 1: decide what to check (read only)

1. **Find what changed.** With no argument, list the files under `docs/` that differ from `main`, including uncommitted and new ones (`git diff --name-only main`, plus `git status --short`). With `main`, or on a branch with no changes, there is nothing to compare: say so and run Group A alone. With a document, an area, or an identifier, that is the scope. With `all`, everything is.
2. **Group A runs over every document, every time.** It is cheap, and a change in one file breaks another.
3. **Group B runs over the scope:** the changed parts, whatever they cite, and whatever cites them. Use *What to check after a change* to find those. With `all`, go one area at a time.
4. **Skip what your team has not written yet.** A missing document, a matrix section you have not reached, or a template section still holding only its instructions is *not started*, not broken. List it once.

**Do not mistake the template for your specification.** These files keep their instructions and worked examples in place, and the examples cite Project Pulse's identifiers. Ignore text in italic square brackets, the italic examples beneath it, comments, and fenced code other than Mermaid diagrams. An example that is *not* marked that way (`BR-active-weeks` in your rules when your project has no weeks) is reported once as a **leftover example**, not as a broken identifier.

## Phase 2: run the rules (read only)

- **Search, do not remember.** For each identifier space, list every definition and every citation with `git grep` or your search tool, then compare the two lists. Do not answer a Group A rule from having read the file earlier.
- **Match the whole identifier.** `SEC-` also appears inside `UC-SEC-create-section`, and an area code can match a requirement type. Take the longest identifier at that position.
- **Labels inside a use case are local.** `PRE-1`, `POST-1`, step 4, and extension 1b belong to one use case, so many use cases have a `PRE-1`.
- **Open both ends of every finding** before reporting it, and quote the two lines that disagree.
- **Go past the list.** If something looks wrong and no rule names it, report it as a question.

**Edit nothing in this phase.**

## Phase 3: report, then stop

Start with coverage, because "no problems" means nothing without it: which documents Group A covered, the exact scope Group B covered, and what was not started. Then:

1. **Broken** (Group A): one line each, with the rule's name, the `file:line` at both ends, and what disagrees.
2. **Questions** (Group B): one line each, with both `file:line` references and the question your team has to answer. If only your client can answer it, say so.
3. **Owed:** `(spec ahead)` and `(redesign pending)` rows, and rules with no recorded source.
4. **Proposed fixes,** numbered, in two lists:
   - **One possible fix:** a mistyped identifier, a dead link, a citation of a renumbered extension, a row in `traceability.md` section 2 that no longer matches the citations.
   - **Your decision:** everything else. Give the options and what each one changes. Recommend one if you have a reason from the documents, and never pick one silently.

Give the count for each rule that ran ("Identifier resolves: 143 citations, 2 broken"), so a teammate can repeat a check. **Never report a rule as passing if you did not run it.**

**Then stop and ask which fixes to make.**

## Phase 4: make the approved fixes

Work on a branch, never on `main`. Make only the fixes the developer chose, and then:

- **Never invent a link to make a check pass.** A blank cell is information. A wrong link hides the problem it was meant to show.
- **Never rename an identifier,** and never change Build, Verify, or Release here. Those follow the code, the tests, and your release plan.
- **Mark `(spec ahead)`** on a designed or built row when an approved fix changes its behavior, as section 3 of `docs/traceability.md` says.
- **Send a client question to `OPEN-ISSUES.md`,** with the next `OI-` number. Do not answer it.

Run Group A again, since a fix can break something else, and report what is left. Then draft the lines for the pull request: under Verified, the rules that ran and the scope Group B covered; under Not verified, what was skipped and every question left open.

**A teammate still reviews the pull request.** Open two or three of the reported findings, and one rule reported as clean, and check them yourself: a check that passed because the agent that wrote the documents says so is not evidence.

---

On an agent without slash commands, follow the four phases by hand, as a checklist. This file is your team's once you copy it: change it by pull request, and change the rules when your documents change shape. The course's [method](https://washingtonwei.github.io/cosc-40943/method/) explains why the documents are connected this way. Project Pulse's [`/spec-build`](https://github.com/Washingtonwei/project-pulse/blob/main/.claude/commands/spec-build.md) is the version this one was adapted from; its rules fit its own documents, so read it for ideas and do not copy it.
