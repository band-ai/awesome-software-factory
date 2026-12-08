# Contribution Guidelines

Add an entry with a pull request that changes `readme.md`. One entry per pull request.

## What belongs here

- Products and open-source parts used to run a software factory: coding agents that take work from a ticket or spec to a merge, with people stepping in at defined points.
- Product entries say what you hand the agents, how the work is split or checked, and where a person steps in.
- Black-box entries are hosted products where the vendor runs the agents. Bring-your-own-agents entries let you use the coding agents you already have. Build-your-own entries are open source or source-available, except Sandboxes, which also lists commercial sandbox services.
- Tools are maintained: a commit in the last six months, not archived, and documented well enough to try.
- Field reports are first-hand and include numbers, such as PR counts, merge or revert rates, cost, or time. Reports of attempts that failed are welcome.
- Research measures something about agent-written code in practice: review, merge outcomes, coordination, or benchmark validity.

## What does not

- A coding agent used one session at a time, an IDE, or a model on its own.
- Tools that only open parallel sessions or worktrees, with no assignment, handoff, or gate between them.
- Prompt collections and general LLM frameworks.
- Second-hand coverage of someone else's factory, and claims with no write-up.
- Products that have shut down or stopped taking new users.
- Pull requests that add many entries at once from generated research.

## Format

```md
- [Name](https://link) - What you hand it, how the agents work, and where a person steps in.
- [Title](https://link) - Author, Organization, Month Year. What was run and the numbers.
```

- Build-your-own subsections roughly follow GitHub stars. Bring-your-own-agents subsections are alphabetical. Other sections are ordered by the maintainer's judgment of adoption and importance. Add yours where you think it fits, and the maintainer may move it.
- The description starts with a capital letter and ends with a period.
- Write what it does. Skip marketing adjectives and words like "best".
- Use the project's own spelling of its name, for example `GitHub Copilot`, not `Github copilot`.
- Mark tools that are commercial, source-available, or in preview.
- If you work on the project you are adding, say so in the pull request.

## Review

Pull requests are reviewed once a week. Entries are removed when a project is archived, goes six months without a commit, shuts down, or its link stops working.

## Updating your pull request

If a maintainer asks for changes, push new commits to the same branch and the pull request updates.
