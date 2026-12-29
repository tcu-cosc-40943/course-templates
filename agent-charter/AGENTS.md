# AGENTS.md: how to work in this repository

_[This is your agent charter: the instructions your coding agent reads at the start of every session. Fill in the blanks, then delete every italic instruction, including this one, because the agent rereads the whole file each time. Keep it to about a page. Add a line when the agent gets something wrong because nobody told it, and remove a line your project no longer follows. Change it by pull request.]_

## The product

_[Three sentences: what it does, who uses it, and who the client is.]_

## Run it and test it

_[The exact commands, in order, that take a clean machine to a running app. Then the command that runs the tests, and what passing looks like.]_

## Where things are

| What | Where |
|---|---|
| Specification: glossary, vision and scope, use cases, business rules, requirements, open issues | `docs/requirements/` |
| Architecture-of-record | `docs/design/architectural-design.md` |
| Designs, one per use case area | `docs/design/<area>.md` |
| What is specified, designed, built, and tested | `docs/traceability.md` |
| Workflow commands | `.claude/commands/` |

_[Add a row for each part of your code: back end, front end, tests.]_

## How we build

The specification comes first, then the design, then the code. **Before you change anything, decide what kind of change it is, and check its row in `docs/traceability.md`.**

| Change | What to do |
|---|---|
| **New feature, or changed behavior** | 1. Add or change the use case and its business rules in `docs/requirements/`. 2. `/design <UC-ID>`. 3. `/implement <UC-ID>`. |
| **Refactor** (same behavior, different structure) | `/design <UC-ID>`, then `/implement <UC-ID>`. |
| **Bug fix** | If a use case or business rule already says what should happen, fix the code, add a test that would have caught it, and cite the identifier. If none does, fix the specification first. |
| **Anything that changes no behavior** (a typo, a comment, formatting) | Make the change. No specification or design is needed. |

- **Each step is its own pull request,** reviewed and merged by a teammate who did not write it before the next step begins. A small feature may use one pull request with a commit for each step, if each is reviewed before the next begins.
- **If an earlier step is missing, do not write the code.** Say which step is missing and offer to start there. For a new feature, that means asking what the client wants and drafting the use case.
- **Run `/spec-build` before any pull request that changes `docs/`.**
- **Pull request descriptions follow `.github/PULL_REQUEST_TEMPLATE.md`:** at most three lines per section, and never restate the diff. A design's questions-test list goes in a collapsed `<details>` block, outside that limit.
- **If you cannot run these commands,** read the file with that name in `.claude/commands/` and follow its steps.

## How we work with you

- **The specification is authoritative, not infallible.** When it is unclear, contradicts itself, or does not match the code, say so and ask. Do not invent the missing detail, and do not decide on your own which side is right.
- **Use the glossary's words** in code, tests, and on screen. Do not introduce synonyms.
- **Cite identifiers** (`UC-*`, `BR-*`, `FR-*`). Do not copy the text behind them, and never rename one.
- **Read the code before you say what it does.**
- **When behavior changes, update the comments and documents that describe the old behavior,** in the same pull request.

## Conventions

_[One line each, only for what your team has agreed on, citing the subsection of section 8.2 in your architecture-of-record that explains it. For example: "Errors use the shape in section 8.2, Error handling."]_

## Do not

- Do not push to `main`. Work on a branch and open a pull request.
- Do not add a dependency until a person confirms that it exists and is the one we meant. Do not update one as part of another change.
- Do not remove the `Co-Authored-By` trailer from a commit.
- Do not read or commit secrets, such as `.env` files.
- Do not weaken or delete a test to make it pass.

_[Add your own. Each line should name a mistake it prevents.]_
