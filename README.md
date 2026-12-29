# Templates for building software with a coding agent

Requirements, design, and traceability templates, plus an agent charter and three commands, for teams that build software with a coding agent. The order is always the same: **the specification first, then the design, then the code**, and a person reviews each step.

They were written for COSC 40943, the software engineering and senior design course at TCU. Use them in any course or project. The [method](https://washingtonwei.github.io/cosc-40943/method/) explains the thinking behind them, and [our paper](#cite-this-work) reports on the course they come from. **If you are taking COSC 40943,** the [schedule](https://washingtonwei.github.io/cosc-40943/schedule/) says when each document is due.

## Set up

These files belong in your **project repository**, next to your code. Your agent reads your repository and nothing else, so a specification that lives in Google Drive is a specification your agent cannot use.

Clone this repository beside your project, then copy everything in once:

```bash
git clone https://github.com/tcu-cosc-40943/course-templates.git
cd your-project
mkdir -p docs .github .claude/commands
cp -rn ../course-templates/requirements ../course-templates/design ../course-templates/traceability.md docs/
cp -n ../course-templates/.github/PULL_REQUEST_TEMPLATE.md .github/
cp -n ../course-templates/.claude/commands/*.md .claude/commands/
cp -n ../course-templates/agent-charter/*.md .
```

The `-n` keeps any file you already have. On Windows, run this in Git Bash, or copy the files in File Explorer. Commit them on a branch and open a pull request, like any other change.

Do not fork this repository. You are copying files into your own project, not tracking this one. To pick up a later fix, pull your clone and copy the file you want.

## What to do, in order

| When | What you write | Start from |
|---|---|---|
| **Right after setup** | Your agent charter: what the product is, how to run it, what the agent must not do | `AGENTS.md` |
| **Before you meet your client** | Your questions, and later the record of the answers | `client-interview-guide.md` |
| **After the first meeting** | Why the project exists, its vocabulary, and what you still do not know | `vision-and-scope.md`, `project-glossary.md`, `OPEN-ISSUES.md` |
| **Once the scope is agreed** | What the system must do, and the links between the documents | `use-cases.md`, `business-rules.md`, `software-requirements-specification.md`, `traceability.md` |
| **Before any code** | The map of the whole system, broad and shallow | `architectural-design.md` |
| **Your first feature** (the *proving slice*) | Your riskiest use case, designed and built end to end, to prove the architecture | `/design`, then `/implement` |
| **Every feature after it** | Specification, design, code, each reviewed before the next | `use-cases.md`, `/design`, `/implement` |
| **Before any pull request that changes `docs/`** | Nothing new: check that the documents still agree | `/spec-build` |

## What is here

### `agent-charter/`

| File | What it holds |
|---|---|
| `AGENTS.md` | Your agent charter: what the product is, how to run and test it, the order your team builds in (specification, design, code), and what the agent must not do |
| `CLAUDE.md` | One line, `@AGENTS.md`, so Claude Code reads the same file as every other agent |

Both go in your repository's **root**, not in `docs/`. Your agent reads the charter at the start of every session. The templates and commands say how to do each step; the charter is what tells the agent that the steps are required, and in what order. Without it, "add a waitlist" can go straight to code.

**If you already have a charter,** paste the template's **How we build** section into it.

Fill in the blanks and delete the italic instructions. This is the one template whose instructions you delete right away, because the agent rereads the whole file every session. Keep it to about a page, and add a line when the agent gets something wrong because nobody told it. [Onboarding the AI teammate](https://washingtonwei.github.io/cosc-40943/modules/ai-augmented-team/#412-onboarding-the-ai-teammate) explains what belongs in it.

**The charter is a request, not a lock.** An agent can still skip a step. Your teammate's review is what stops the change, so require an approval before anything merges into `main`.

### `requirements/`

| File | What it holds |
|---|---|
| `client-interview-guide.md` | Your question script for a client meeting, and the record of what was said in it |
| `vision-and-scope.md` | Why the project exists, what success looks like, who the stakeholders are, and where the line falls between in scope and out |
| `project-glossary.md` | The project's vocabulary, one word per concept |
| `OPEN-ISSUES.md` | Every question you cannot answer yet, and who can answer it |
| `use-cases.md` | One goal per use case, written as the dialogue between actor and system, including the paths where it fails |
| `business-rules.md` | The policies, regulations, and formulas your client's business already has |
| `software-requirements-specification.md` | Quality attributes, interfaces, data, constraints, and links to everything above |

Work the interview guide with your agent before you walk in, take it into the meeting, and commit it the same day. Copy it once per meeting as `client-interview-YYYY-MM-DD.md`, so the template stays blank for the next one.

### `traceability.md`

The links between the documents: feature to use case area, business rule to what enforces it, and one row per use case and FR with its design, code, tests, and **Release**, your release plan. It goes in `docs/`, not `docs/requirements/`, because it also maps design, code, and tests.

### `design/`

| File | What it holds |
|---|---|
| `architectural-design.md` | Your architecture-of-record: every use case area, component, and external system named, the requirements that shape the system, and the decisions that are expensive to change. Each section says when to write it |
| `design-of-record.md` | How one use case area's use cases will be built: the sequence diagrams, the API contract, the key decisions and what they rejected, and the tests that will prove each flow. One per area, written before the code and approved by pull request |

`/design` writes one design from `design-of-record.md` for each use case area, named for the lowercase area code (`docs/design/eva.md` for `UC-EVA-*`). It ends with the questions test, which goes in your pull request. Filled-in examples: Project Pulse's [architecture-of-record](https://github.com/Washingtonwei/project-pulse/blob/main/docs/design/architectural-design.md) and its [`not.md`](https://github.com/Washingtonwei/project-pulse/blob/main/docs/design/not.md).

### `.github/`

| File | What it holds |
|---|---|
| `PULL_REQUEST_TEMPLATE.md` | The description every pull request starts from, whether it changes code, the specification, or a design: why, what changed, how it was verified and what was not, and where your reviewer should focus |

GitHub fills a new pull request's description from this file once it is on your default branch.

The comments in the template list what counts as evidence for code, for a specification change, and for a design (where the questions test goes under How it was verified, in a collapsed `<details>` block). They do not appear in the posted description, so the description stays four short sections. Fill in **Not verified** on every pull request: an honest answer tells your reviewer where the risk is, and it is not held against you.

**Keep it to one screen.** If the description will not fit, the pull request does more than one thing; split it. If your agent drafts the description, add this line to your charter (`AGENTS.md`): "Pull request descriptions follow `.github/PULL_REQUEST_TEMPLATE.md`: at most three lines per section (a design's questions-test list goes in a collapsed `<details>` block, outside the cap), and never restate the diff."

### `.claude/commands/`

| File | What it holds |
|---|---|
| `design.md` | `/design <UC-ID>`, or a non-use-case FR or subsystem in place of the use case: the agent reads the use case, its rules, your architecture-of-record, and the existing code, drafts the area's design-of-record from the template, lists what it had to assume, and stops before any code |
| `spec-build.md` | `/spec-build`, before any pull request that changes `docs/`, or `/spec-build all` before a milestone: the agent checks your documents against a written list of consistency rules, reports what disagrees, and stops; it edits only the fixes you choose |
| `implement.md` | `/implement <UC-ID>`, or the same FR or subsystem handle: the agent builds a merged design on a branch (any refactor first, then the trunk, then the leaves), writes a test for every row of the design's test list, checks the diff against your crosscutting concepts, and drafts the pull request |

Claude Code runs them as slash commands. Each stops for a person where judgment goes in: `/spec-build` after its report, `/design` when you accept the draft's shape, `/implement` before a refactor the design did not name and after the trunk commit. None of them approves its own work; a teammate reviews and merges the pull request. Run each in a fresh session. On Copilot CLI, follow the files' phases by hand, as a checklist. They work on code that is already built, too: [Five workflows, one matrix](#five-workflows-one-matrix) shows how.

**Customize them.** Once copied, they are your team's files: change them by pull request to fit your paths, stack, test commands, and the checks your reviews keep catching. Keep the stops for a person.

## How to work them

Each file opens with instructions in italic square brackets: what the section is for, how to produce it, a worked example, and a checklist. Fill in underneath the instruction and **leave the instructions in place** until the document is finished (the agent charter is the one exception). They are context for your teammates and for your agent on every later pass, not scaffolding for the first one.

Hand your agent the template, your one-page client brief, and your meeting notes, and give it a role: "You are an experienced business analyst. Using the instructions in this template, draft section X, and list every question you cannot answer from what I gave you." Its list of unanswered questions is the most useful thing it will produce. Those go in `OPEN-ISSUES.md` and become the agenda for your next client meeting.

What the agent cannot do is decide which of its questions are worth your client's limited time, or tell the difference between a client who is enthusiastic and a client who is committed. That is your job, and it is why you are in the room.

## Five workflows, one matrix

Building something new is the easy case. Most of software engineering is changing what is already built: a client changes their mind, a rule turns out to be wrong, or your team inherits code from last year's team that nobody ever designed. `/design` and `/implement` handle all of it, and section 3 of `traceability.md` remembers where each use case stands, so nobody has to.

### Two questions pick the workflow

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

### Three words in the Design column

The Design column of section 3 says where a row stands, so anyone (including your agent) can tell what happens next:

- **`legacy`**: the code exists but has no design-of-record. That is code you inherited, or code written before your team started designing.
- **`(spec ahead)`**, after the file name: the specification changed and the design has not caught up. The specification pull request writes it.
- **`(redesign pending)`**: a new design is approved and the code does not match it yet. `/design` writes it and `/implement` removes it.

Two rules keep the matrix honest. **Build follows the code and Verify follows the tests**, never the other way round. And **a redesign that changes behavior lowers both** until it is built, because the code no longer does what the approved design says.

### Example: a new feature

Project Pulse's [`UC-NOT-remind-non-submitters`](https://github.com/Washingtonwei/project-pulse/blob/main/docs/design/not.md) (email students who have not submitted their weekly report):

| After | Build | Verify | Design |
|---|---|---|---|
| specification pull request | ❌ Not started | | |
| `/design` pull request | 📐 Designed | | `design/not.md` |
| `/implement` pull request | ✅ Built | ✅ Verified | `design/not.md` |

### Example: a redesign

Project Pulse let a student create a missing actor without leaving the use case editor. That added extensions to `UC-DOC-create-use-case` and `UC-DOC-edit-use-case`, which were already designed in `design/doc.md` and built, so it changed built behavior. It took three pull requests: the specification ([#152](https://github.com/Washingtonwei/project-pulse/pull/152)), the design ([#153](https://github.com/Washingtonwei/project-pulse/pull/153)), and the code ([#154](https://github.com/Washingtonwei/project-pulse/pull/154)). For a row that starts built and verified, the rules move it like this:

| After | Build | Verify | Design |
|---|---|---|---|
| before the change | ✅ Built | ✅ Verified | `design/doc.md` |
| specification pull request | ✅ Built | ✅ Verified | `design/doc.md (spec ahead)` |
| `/design` pull request | 🟡 In progress | 🟡 Partial | `design/doc.md (redesign pending)` |
| `/implement` pull request | ✅ Built | ✅ Verified | `design/doc.md` |

The `/design` pull request revises the design in place and lists exactly what changes in a `## Pending redesign` section, including every existing test that asserts the old behavior. `/implement` builds only that list, changes each old test in the same commit as the code it tests, and deletes the section. A test is changed or deleted, never loosened to make it pass.

### Example: a refactor

Same as a redesign, minus the specification pull request: the code changes shape (a class split, logic moved to one owner) but does what it did before. The row gets `(redesign pending)` and then loses it, and Build and Verify never move, because the behavior never changed.

### Example: as-built

Project Pulse's `UC-RUB-create-rubric` (the course admin creates a rubric) was built and tested before Project Pulse designed anything, so its row reads `✅ Built`, `✅ Verified`, `legacy`. Suppose next semester's team needs a map of that code. `/design UC-RUB-create-rubric` reads the code and the specification side by side and writes `docs/design/rub.md`, describing **what the code does today**: the sequence from form to database, the decisions the code already reflects, and the test list.

If it finds a gap (say the code accepts two rubrics with the same name and the use case says names are unique; an invented example), it does not touch the code. The gap becomes a specification edit if the code is right, or an `OPEN-ISSUES.md` entry if the code is wrong. The pull request merges, the Design cell becomes `design/rub.md`, and **that is the end**: there is nothing for `/implement` to build. Fixing the open issue later is an ordinary redesign.

### Example: legacy + change

Project Pulse's `UC-EVA-submit-evaluation` (a student submits peer evaluations) also reads `legacy`. Suppose the client adds a rule (an invented one): **a score of 4 or lower must come with a public comment**.

1. **Specification pull request.** Add the rule to the use case, plus an extension for a low score with no comment. The row becomes `legacy (spec ahead)`.
2. **`/design` pull request**, with its commits in a fixed order:
   1. **A specification fix**, only if one is needed and not yet in `main`. Reading the code is when you find out what the specification forgot.
   2. **The as-built baseline**: a new `docs/design/eva.md` describing the code as it is today. The reviewer asks one question: is this what the code does now?
   3. **The change**: the same document revised for the new rule, plus its `## Pending redesign` entry. Because the baseline came first, this commit's diff shows only the change.

   The row becomes `🟡 In progress`, `🟡 Partial`, `design/eva.md (redesign pending)`.
3. **`/implement` pull request.** Build the change, and update the row to `✅ Built`, `✅ Verified`, `design/eva.md`.

Your area now has a design-of-record for the first time, and its next change is an ordinary redesign.

### Where a design comes from

| Workflow | The design is written from | and checked against |
|---|---|---|
| New feature, redesign, refactor | the specification | the code it will shape |
| As-built, and the legacy baseline | the code | the specification |

An as-built design describes the code, because a design-of-record must be true: a document describing the specification's ideal next to code that does something else would let the matrix claim a match that does not exist. The specification still has the authority. The code says what the design *is*, and the specification says whether it is *right*. Every place they disagree is a question for your team before the design is written:

- **The code does something the specification never mentions.** Often the code is right and the specification forgot it, so the specification catches up.
- **The code contradicts the specification, or skips part of it.** The specification wins. The design describes the code honestly and flags the gap, and your team decides whether to fix it now (legacy + change) or record it in `OPEN-ISSUES.md`. Never rewrite the specification to match buggy code: that hides the bug.

## Checking the documents against the code

`/spec-build` checks the documents against each other. It does not read your code, and code drifts from its documents too, especially when people edit it by hand. Before each milestone, ask your agent, in a fresh session:

> For each use case marked Built in `docs/traceability.md`, compare the use case, its business rules, its design, and the code. List every place where they disagree, with the file and line on both sides. Do not change anything, and do not decide which side is right.

Then your team decides, one item at a time: fix the code, fix the document, or record the question in `OPEN-ISSUES.md`.

## The standard these follow

Structure and identifier conventions come from [Project Pulse's own `docs/requirements/`](https://github.com/Washingtonwei/project-pulse/tree/main/docs/requirements), a deployed web application built this way. When you want to see what a filled-in version looks like, read that folder.

## Corrections

If an instruction is wrong or unclear, open an issue. These templates get fixed as people use them.

## Cite this work

If these templates help your course, project, or research, please cite the paper:

> B. Wei and H. Nguyen, "Redesigning a Software Engineering Course Around Coding Agents: An Experience Report," in *Proceedings of the IEEE/ACM 49th International Conference on Software Engineering: Software Engineering Education and Training ([ICSE-SEET '27](https://conf.researchr.org/track/icse-2027/icse-2027-software-engineering-education-and-training--seet-))*, Dublin, Ireland, 2027, to appear.

```bibtex
@inproceedings{wei2027redesigning,
  author    = {Wei, Bingyang and Nguyen, Hiep},
  title     = {Redesigning a Software Engineering Course Around Coding Agents: An Experience Report},
  booktitle = {Proceedings of the IEEE/ACM 49th International Conference on Software Engineering: Software Engineering Education and Training (ICSE-SEET '27)},
  address   = {Dublin, Ireland},
  year      = {2027},
  note      = {To appear}
}
```

## License

[Apache License 2.0](LICENSE). Copyright 2026 Bingyang Wei. Use them, change them, and teach with them.
