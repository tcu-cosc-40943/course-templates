# Templates for building software with a coding agent

Requirements, design, and traceability templates, an agent charter, and three commands. The order is always the same: **the specification first, then the design, then the code**, and a person reviews each step.

They come from COSC 40943, the software engineering course at TCU, but you can use them in any course or project. The [method](https://washingtonwei.github.io/cosc-40943/method/) explains the thinking, and [our paper](#cite-this-work) reports on the course. **Taking COSC 40943?** Due dates are on the [schedule](https://washingtonwei.github.io/cosc-40943/schedule/).

![How the files and commands fit together. AGENTS.md tells the agent the order. The specification templates lead to a design through /design, and the design leads to code and tests through /implement. Each step is a pull request that a person reviews, and then the next feature starts. traceability.md links every use case to its design, code, and tests, and /spec-build checks that the documents agree.](images/overview.svg)

## Set up

Your agent reads your repository and nothing else, so these files belong there, next to your code. Clone this repository beside your project and copy everything in once:

```bash
git clone https://github.com/tcu-cosc-40943/course-templates.git
cd your-project
mkdir -p docs .github .claude/commands
cp -rn ../course-templates/requirements ../course-templates/design ../course-templates/traceability.md docs/
cp -n ../course-templates/.github/PULL_REQUEST_TEMPLATE.md .github/
cp -n ../course-templates/.claude/commands/*.md .claude/commands/
cp -n ../course-templates/agent-charter/*.md .
```

The `-n` keeps any file you already have. On Windows, use Git Bash. Then commit the files on a branch and open a pull request.

## What to do, in order

| When | What to do | File |
|---|---|---|
| **Right after setup** | Tell your agent what the product is, how to run it, and what it must not do | `AGENTS.md` |
| **Before you meet your client** | Prepare your questions, then record the answers | `client-interview-guide.md` |
| **After the first meeting** | Write down why the project exists, its vocabulary, and what you still do not know | `vision-and-scope.md`, `project-glossary.md`, `OPEN-ISSUES.md` |
| **Once the scope is agreed** | Say what the system must do, and link the documents | `use-cases.md`, `business-rules.md`, `software-requirements-specification.md`, `traceability.md` |
| **Before any code** | Map the whole system, broad and shallow | `architectural-design.md` |
| **Your first feature** | Design and build your riskiest use case end to end, to prove the architecture | `/design`, then `/implement` |
| **Every feature after it** | Specification, design, code, each reviewed before the next | `use-cases.md`, `/design`, `/implement` |

**How to fill in a template.** Each one has instructions and examples in italic square brackets. Give your agent the template and your notes, and ask it to draft a section and list every question it cannot answer. Those questions go in `OPEN-ISSUES.md` and become the agenda for your next client meeting. Leave the instructions in place until the document is finished, because your agent reads them too.

To see finished documents, read Project Pulse's [requirements](https://github.com/Washingtonwei/project-pulse/tree/main/docs/requirements), [architecture](https://github.com/Washingtonwei/project-pulse/blob/main/docs/design/architectural-design.md), and [one design](https://github.com/Washingtonwei/project-pulse/blob/main/docs/design/not.md).

## The agent charter

`AGENTS.md` is what tells your agent that the steps are required, and in what order. Without it, "add a waitlist" can go straight to code. `CLAUDE.md` is one line that points Claude Code to the same file.

- **Fill in the blanks, then delete its italic instructions.** This is the one exception to the rule above: the agent rereads the whole file every session, so keep it to about a page.
- **Already have a charter?** Paste the **How we build** section into it.
- **It is a request, not a lock.** Require a teammate's approval before anything merges into `main`.

## The three commands

| Command | What the agent does | Where it stops for you |
|---|---|---|
| `/design <UC-ID>` | Reads the use case, its rules, the architecture, and the code; drafts the design and lists what it had to assume | Before it writes the design document. No code until a teammate merges the design |
| `/implement <UC-ID>` | Builds the merged design in small commits, with a test for every row of the design's test list | Before a refactor the design did not name, and after the first commit of shared code |
| `/spec-build` | Checks that your documents agree with each other. Run it before any pull request that changes `docs/` | After its report. It edits only the fixes you choose |

Run each in a fresh session. They are written for Claude Code; with another agent, follow the files in `.claude/commands/` as a checklist. They are yours to change, but keep the stops.

## Five workflows, one matrix

Two questions pick the workflow: does the use case have a design, and does its behavior change?

| Workflow | When | Pull requests |
|---|---|---|
| New feature | no code yet | specification, design, code |
| Redesign | designed and built, behavior changes | specification, design, code |
| Refactor | designed and built, behavior stays the same | design, code |
| As-built | built but never designed, and you only want the design written down | design |
| Legacy + change | built but never designed, and you want to change it | specification, design, code |

A **bug fix** needs no design. If a use case or business rule already says what should happen, fix the code and add a test that would have caught it. If none does, fix the specification first.

[`workflows.md`](workflows.md) walks through each one with an example, and shows how `traceability.md` keeps track.

## Checking the documents against the code

`/spec-build` does not read your code, and code drifts from its documents too. Before each milestone, ask your agent, in a fresh session:

> For each use case marked Built in `docs/traceability.md`, compare the use case, its business rules, its design, and the code. List every place where they disagree, with the file and line on both sides. Do not change anything, and do not decide which side is right.

Then your team decides, one item at a time: fix the code, fix the document, or record the question in `OPEN-ISSUES.md`.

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

## Corrections

If something is wrong or unclear, please open an issue.

## License

[Apache License 2.0](LICENSE). Copyright 2026 Bingyang Wei. Use them, change them, and teach with them.
