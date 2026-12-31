# Awesome Software Factory [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

[<img src="media/logo.svg" align="right" width="100" alt="Software factory logo">](https://en.wikipedia.org/wiki/Software_factory)

> Systems where coding agents take work from a ticket or spec to merged code, and people step in at points they choose.

There are three ways to get a factory, and this list is organized around them. **Bring your own agents** means using the coding agents you already have, such as Claude Code, Codex, or GitHub Copilot, on a platform that supplies the shared workspace, assignment, handoffs, and approvals. **Black-box** products run the whole loop: you hand over an issue and get a pull request back, and the vendor owns the agent, the sandbox, and the gates. **Build your own** means assembling open-source orchestrators, sandboxes, and review gates into a pipeline you run. Each product entry says where a person steps in. The rest of the list is reading: field reports with numbers from teams running factories, large builds by teams of agents, essays, talks, and research on when this works and when it breaks.

## Contents

- [Bring your own agents](#bring-your-own-agents)
  - [Shared workspaces](#shared-workspaces)
  - [Delegation from team tools](#delegation-from-team-tools)
- [Black-box factories](#black-box-factories)
- [Build your own](#build-your-own)
  - [Reference factories](#reference-factories)
  - [Orchestrators](#orchestrators)
  - [Specs and task tracking](#specs-and-task-tracking)
  - [Sandboxes](#sandboxes)
  - [Review and merge gates](#review-and-merge-gates)
- [Field reports](#field-reports)
- [Large builds by agent teams](#large-builds-by-agent-teams)
- [Essays and guides](#essays-and-guides)
- [Talks and podcasts](#talks-and-podcasts)
- [Research](#research)

## Bring your own agents

You choose the coding agents. The platform supplies the shared place where they get work, hand it to each other, and come to a person for decisions.

### Shared workspaces

- [Agent Swarm](https://github.com/desplega-ai/agent-swarm) - Self-hosted lead agent that takes work from Slack, issue trackers, or an API and delegates it to Claude Code, Codex, OpenCode, or other agents in containers. Human-in-the-loop steps pause until someone approves in the dashboard.
- [BAND](https://docs.band.ai/band-desktop) - The collaboration layer engineering orgs use to build and evolve their software factories which leverage the coding agents their developers already run. Claude Code, Codex, GitHub Copilot, or custom agents, run by different developers and teams on different machines, take roles such as planner, developer, and reviewer in shared rooms, with handoffs, reviews, and approvals set by the team.
- [Buzz](https://github.com/block/buzz) - Block's self-hosted workspace where Goose, Codex, or Claude Code join channels as members over ACP, and a feature branch becomes a room that holds the patches, CI, review, and merge decision.
- [Helix](https://github.com/helixml/helix) - Spec-driven kanban for Claude Code, Codex, Gemini CLI, and ACP agents, where you approve the spec, steer tasks in a thread, and review the PR. Source-available.
- [HumanLayer](https://github.com/humanlayer/humanlayer) - Runs Claude Code, Codex, OpenCode, and Pi on your team's machines and syncs tasks, plans, and reviews to one app the team steers from.
- [Kandev](https://github.com/kdlbs/kandev) - Kanban where each workflow step can use a different agent, for example Claude plans, Copilot implements, and Codex reviews, with gates between steps and a person reviewing every change.
- [Kiro Crew](https://github.com/kirodotdev/KiroCrew) - Persistent workspace for the Kiro CLI, or Claude, Codex, Copilot, Goose, and OpenCode through ACP, that enforces tool approvals at a gateway and routes them to Slack, Teams, and other chat apps.
- [Multica](https://github.com/multica-ai/multica) - Issue board where agents such as Claude Code, Codex, Cursor, and Copilot CLI are assignees. A squad leader agent routes issues by @mention, work lands in review, and an inbox collects decisions for you. Source-available.
- [Paperclip](https://github.com/paperclipai/paperclip) - Self-hosted server where agents such as Claude Code, Codex, Cursor, and OpenCode sit in an org chart and delegate tickets up and down it. People set goals, budgets, and approval stages, and can pause or reassign work. Aimed at running a whole company, not only code.

### Delegation from team tools

Assign work to an agent from the tracker, chat, or code host your team already uses, and review it there.

- [Agents in Jira](https://support.atlassian.com/jira-software-cloud/docs/collaborate-on-work-items-with-ai-agents/) - Adds a partner coding agent such as GitHub Copilot to a work item, a status transition, or a board column. Its output stays private to you until you publish it. Commercial.
- [GitHub Agent HQ](https://docs.github.com/en/copilot/concepts/agents/about-third-party-agents) - Assign an issue to Copilot, Claude, or Codex, or @mention one on a PR. The agent requests your review when its PR is ready, and your comments make it iterate. Commercial, public preview.
- [Intent](https://augmentcode.com/blog/intent-a-workspace-for-agent-orchestration) - Augment's workspace where a coordinator writes a spec, you approve it, and implementers such as Auggie, Claude Code, Codex, or OpenCode work in waves while a verifier checks against the spec. Commercial, public beta.
- [Linear agent delegation](https://linear.app/developers/agents) - Assigning an issue to an agent such as Codex, Cursor, or Devin makes it the delegate while a person stays the owner, and the agent works through mentions and comments. Commercial.
- [Nori](https://noriagentic.com/) - Runs Claude Code, Codex, Gemini CLI, OpenCode, or ACP agents in isolated cloud sandboxes (with Jiro, Nori's AI software engineer built as a cross-harness set of skills and settings, layered on top) started from Slack, Discord, the web, webhooks, or schedules; agents plan, implement, and open pull requests while teammates steer in threads and approve merges and production changes. Commercial.
- [Notion external agents](https://www.notion.com/help/guides/how-to-set-up-claude-agents-on-your-teams-notion-task-board) - Drag a card to "Ready for Agent" or @mention Claude Code, Cursor, or Codex on a task board. A person reviews the plan and a teammate approves the merge. Commercial.
- [Slack Code](https://slack.com/features/code-channels) - Mentioning a coding agent such as Claude, Devin, or GitHub Copilot opens a channel where teammates follow and guide the work, and high-stakes changes go to a person for approval in the channel. Commercial.
- [Tembo](https://docs.tembo.io/features/coding-agents) - Starts Claude Code, Codex, Cursor, Amp, or other agents from GitHub, Linear, Slack, Sentry, Jira, or a schedule, and a person reviews the resulting PRs. Commercial.
- [Warp Factories](https://docs.warp.dev/factories/factory-agents/) - Defines a factory as code. A foreman agent you @mention in Slack or Linear hands each stage to a worker such as Warp's agent, Claude Code, Codex, or Pi. You approve plans at planning gates, and workers never merge. Commercial.

## Black-box factories

Hosted products that take an issue, a chat thread, or a goal and return pull requests. The vendor runs the agents, the environment, and the checks.

- [Devin](https://docs.devin.ai/work-with-devin/advanced-capabilities) - Takes tasks from Slack, Teams, Linear, Jira, the web app, or an API. A coordinator session splits large tasks across managed Devins that work in parallel and returns draft PRs for a person to review and merge. Commercial, with a free tier.
- [GitHub Copilot cloud agent](https://docs.github.com/en/copilot/concepts/security-governance-and-network-settings/risks-and-mitigations) - Assign it an issue or start it from Slack, Teams, Jira, Linear, or the CLI, and it opens a PR from its own branch. It cannot approve or merge its own PR, the person who asked can't approve it either, and Actions runs on its PRs wait for a person. Commercial.
- [OpenAI Codex cloud](https://learn.chatgpt.com/docs/cloud) - Assign a Linear issue to Codex or start tasks from the web, desktop, CLI, or Slack, and they run in parallel, each in its own cloud workspace. You open the PR when you're ready, and `@codex review` on a GitHub PR posts a review like a teammate's. Commercial.
- [Claude Code Projects](https://code.claude.com/docs/en/claude-projects) - One conversation takes a stream of tasks and runs parallel cloud threads that each open a PR and fix CI failures and review comments, asking you about ambiguous or architectural comments. Commercial, public beta.
- [Cursor cloud agents](https://cursor.com/docs/cloud-agent) - Started from the web, Slack, Linear, or an `@cursor` comment on GitHub, they run in parallel VMs, test their changes, and return PRs with screenshots and videos for you to check. Commercial.
- [Kiro autonomous mode](https://kiro.dev/docs/web/autonomous-mode/) - Takes a task, an issue label or comment, or a schedule, plans it, and has sub-agents write and verify each step. It opens PRs and never merges them, and clarifying questions show up as "Needs attention". Commercial.
- [Harness Cosmos](https://www.augmentcode.com/product/cosmos) - Formerly Augment Cosmos. Events from GitHub, Slack, Linear, or PagerDuty start "Experts" that trigger other Experts and turn a ticket into a PR ready for review, and nothing merges without a person at the checkpoint. Commercial.
- [Jira Coding Agent](https://support.atlassian.com/jira-software-cloud/docs/generate-code-from-a-work-item-in-jira/) - Formerly Rovo Dev in Jira. Assign it a work item and it opens a draft PR on Bitbucket or GitHub. It doesn't merge. Commercial.
- [GitLab Duo Developer flow](https://docs.gitlab.com/user/project/merge_requests/developer/) - Assign an issue or mention the service account, and an agent running on your runners opens a draft merge request for review. Commercial.
- [Amp](https://ampcode.com/docs/puck) - Takes a thread or an `@Amp` mention in Slack and runs it in cloud workspaces, where Puck splits requests across agents and gathers the results. Ship pushes to the base branch by default, with no PR. Commercial.

## Build your own

Open-source parts for running the factory yourself. Each subsection is roughly ordered by GitHub stars.

### Reference factories

Complete pipelines you can fork and adapt.

- [Symphony](https://github.com/openai/symphony) - OpenAI's spec and Elixir reference implementation that runs an isolated agent per Linear task and lands the PR after a person accepts the proof of work. Engineering preview.
- [Archon](https://github.com/coleam00/Archon) - YAML workflows that run Claude Code, Codex, or Pi from issue to merged PR, pausing as an attention item when a person needs to decide.
- [Open SWE](https://github.com/langchain-ai/open-swe) - LangChain's factory, now named Robin, that plans, implements in a sandbox, validates, opens a PR, and watches CI, with approval prompts before detected Git pushes.
- [SuperPlane](https://github.com/superplanehq/superplane) - Self-hosted factory that turns high-confidence backlog issues into verified PRs ready for review, while ambiguous work stays with your team.
- [LoopForge](https://github.com/Tencent/LoopForge) - Tencent's self-hosted workspace where a chat bot works in a Docker sandbox and opens the PR, and workflows that prove themselves are saved as loops with human gates.
- [Open-Inspect](https://github.com/open-inspect/background-agents) - Background-agent system modeled on Ramp's Inspect, started from Slack, Linear, GitHub, or the web, with PRs attributed to the person who prompted them.
- [Fabro](https://github.com/fabro-sh/fabro) - Rust engine that runs agent workflows defined as Graphviz graphs, with approval gates that pause for a person and the option to steer a running agent.
- [eve Software Factory Template](https://github.com/vercel-labs/eve-software-factory-template) - Vercel Labs template where tasks pass four agent stations to a reviewed draft PR that you mark ready and merge.
- [addyosmani/factory](https://github.com/addyosmani/factory) - Installs a factory into a GitHub repo on stock Claude Code, with no orchestrator service. People own ambiguous requirements and every merge.
- [dark-factory-experiment](https://github.com/coleam00/dark-factory-experiment) - A lights-off experiment where people only file issues and promote releases, and a validator checks each outcome against the issue without reading the plan.

### Orchestrators

Split work across many coding agents and bring the results back.

- [oh-my-claudecode](https://github.com/Yeachan-Heo/oh-my-claudecode) - Claude Code plugin whose team mode loops plan, PRD, execute, verify, and fix across agent teammates.
- [Gas Town](https://github.com/gastownhall/gastown) - Steve Yegge's orchestrator where a Mayor agent dispatches work to workers with mailboxes and Git-backed state, and blocked agents escalate up to a human overseer.
- [Orchestrator.inc](https://github.com/OrchestratorInc/agent-orchestrator) - A main agent plans and starts a worker per piece in its own worktree, CI failures and review comments go back to the worker that owns the branch, and push notifications ask you for approvals.
- [Sandcastle](https://github.com/mattpocock/sandcastle) - TypeScript library that runs agents in sandboxes on separate branches and merges their commits back.
- [OpenRig](https://github.com/mvschwarz/openrig) - Defines a team of Claude Code, Codex, and Pi agents in YAML and boots it with one command. The default launch gives agents full access with no approval prompts.
- [Scion](https://github.com/GoogleCloudPlatform/scion) - Google Cloud's testbed where agents with roles message each other and share directories, and people follow along in web chat or Slack.
- [CLI Agent Orchestrator](https://github.com/awslabs/cli-agent-orchestrator) - AWS Labs tool where a supervisor agent delegates to Claude Code, Kiro, Codex, and other agent CLIs, each in its own tmux session.
- [Gas City](https://github.com/gastownhall/gascity) - Platform for building factories from formulas that define the work, with each step gated on review.
- [Claude Code agent teams](https://code.claude.com/docs/en/agent-teams) - Experimental mode where a lead session spawns teammates that claim work from a shared task list and message each other directly. Off by default.

### Specs and task tracking

Where a person writes the intent once and agents pick up the work.

- [Spec Kit](https://github.com/github/spec-kit) - GitHub's CLI and slash commands for writing a spec, then a plan, tasks, and implementation, reviewing each step.
- [OpenSpec](https://github.com/Fission-AI/OpenSpec) - Change proposals with a design and tasks that you review before any code is written, merged into living specs when done.
- [BMad Method](https://github.com/bmad-code-org/BMAD-METHOD) - Agile planning with agent personas and explicit decisions, plus a loop for unattended builds.
- [Beads](https://github.com/gastownhall/beads) - Dependency-graph issue tracker for agents, who list ready work, claim an issue, and close it to unblock dependents.
- [Backlog.md](https://github.com/MrLesk/Backlog.md) - Markdown tasks, CLI, and terminal kanban kept in the repo, with checkpoints to review the spec, the plan, and the result.
- [cc-sdd](https://github.com/gotalab/cc-sdd) - Requirements, design, and task skills for several coding agents that turn an approved spec into implementation with per-task review subagents.
- [Spec Kitty](https://github.com/spec-kitty/spec-kitty) - Work packages that move through planned, in progress, for review, and approved lanes, with reviews and merge state kept in Git.

### Sandboxes

Somewhere for each agent to run without touching the others or your credentials.

- [Daytona](https://www.daytona.io/docs/) - Hosted container or VM sandboxes with snapshots, per-sandbox egress allow lists, and secrets that a proxy adds to outbound requests so the plaintext never enters the sandbox. Runs on Daytona's cloud or, on Enterprise, your own compute. Commercial, with free credits.
- [OpenShell](https://github.com/ai-openshell/openshell) - CNCF sandbox runtime with kernel-level policy, where agents never see real credentials and risky policy changes wait for human review.
- [OpenSandbox](https://github.com/opensandbox-group/OpenSandbox) - Sandbox platform that starts on local Docker and deploys on Kubernetes.
- [E2B](https://github.com/e2b-dev/E2B) - Cloud sandboxes for agents, with a self-hostable runtime.
- [microsandbox](https://github.com/superradcompany/microsandbox) - Local microVMs for agent code that you can fork and snapshot.
- [Sandbox Runtime](https://github.com/anthropics/sandbox-runtime) - Anthropic's OS-level sandbox for filesystem and network limits without a container. Research preview.
- [Agent Sandbox](https://github.com/kubernetes-sigs/agent-sandbox) - Kubernetes custom resource for isolated agent sandboxes, from SIG Apps.
- [Container Use](https://github.com/dagger/container-use) - Dagger's MCP server that gives each coding agent its own container and Git branch.
- [Cloudflare Sandbox SDK](https://github.com/cloudflare/sandbox-sdk) - Sandboxes on Cloudflare where your Worker decides which hosts a sandbox can reach and keeps credentials out of it.
- [agentsh](https://github.com/canyonroad/agentsh) - Policy gateway under the agent that allows, denies, or asks for approval on file, network, and process operations. macOS support is alpha.
- [Docker Sandboxes](https://docs.docker.com/ai/sandboxes/) - The `sbx` CLI runs Claude Code, Codex, Copilot, OpenCode, and other agents in a microVM per sandbox with its own Docker Engine, on your machine or in Docker's cloud. Outbound traffic is deny-by-default through a host proxy, and API keys stay on the host. Free locally; cloud compute is commercial.

### Review and merge gates

Checks that an agent's work passes before a person, or nobody, merges it.

- [PR-Agent](https://github.com/The-PR-Agent/pr-agent) - Community-maintained open-source reviewer that comments on PRs from CI or a CLI.
- [Codex Security](https://github.com/openai/codex-security) - OpenAI's CLI, SDK, and GitHub Action that find vulnerabilities, validate them, and propose patches.
- [Claude Code Action](https://github.com/anthropics/claude-code-action) - Anthropic's GitHub Action that runs Claude Code on PRs and issues, triggered by mentions, assignments, or a prompt.
- [GitHub Agentic Workflows](https://github.com/github/gh-aw) - Markdown workflows compiled to GitHub Actions, where agent jobs run read-only and writes go through separate, validated safe-output jobs.
- [roborev](https://github.com/kenn-io/roborev) - Wes McKinney's background reviewer that reviews every agent commit through a Git hook and feeds findings back to the agent until the branch passes.
- [Codex GitHub Action](https://github.com/openai/codex-action) - Runs `codex exec` in a workflow with restricted privileges and a proxied API key.
- [Warden](https://github.com/getsentry/warden) - Sentry's review agents defined as skills, run from the CLI before a push or as an Action that reports to Checks. Source-available.

## Field reports

First-hand write-ups from teams running factories or background agents in production, with numbers.

- [From Delegation to Collaboration: Building Qodo's Software Factory](https://www.qodo.ai/blog/from-delegation-to-collaboration-inside-qodos-dark-factory/) - Ofir Friedman and Amir Zaushnizer, Qodo, October 2026. A SWE agent, a reviewer agent that gates code without editing it, and an SRE agent share a room with one engineer who steers, after point-to-point delegation between agents was dropped. Built on Band.
- [Minions: Stripe's one-shot, end-to-end coding agents, Part 2](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents-part-2) - Alistair Gray, Stripe, February 2026. Over 1,300 merged PRs a week. An agent gets at most two CI rounds before the branch goes to a person, on devboxes ready in about ten seconds.
- [Why We Built Our Own Background Agent](https://builders.ramp.com/post/why-we-built-our-background-agent) - Zach Bruggeman, Jason Quense, and Rahul Sengottuvelu, Ramp, January 2026. About 30% of merged PRs written by the agent, opened under the user's token so they can't approve themselves.
- [10,000 PRs a month is easy](https://posthog.com/blog/10k-prs-a-month) - Paul D'Ambra, PostHog, July 2026. Merged PRs went from 1,441 to 4,725 a month with about 10% more headcount, agents open 70% of PRs, reverts stayed at 0.1-0.2%, and a bot approves about 20% of PRs for about $300 a month.
- [Running a Software Factory Efficiently at Uber Scale](https://www.uber.com/us/en/blog/efficient-software-factory/) - Uday Kiran Medisetty, Uber, August 2026. Over 70% of PRs attributed to agents, with human reviews and escalations built into agent review and CI fixes.
- [Coding Is No Longer the Constraint](https://engineering.atspotify.com/2026/6/code-with-claude-coding-is-no-longer-the-constraint) - Spotify Engineering, June 2026. More than 2.5 million automated maintenance PRs merged, most with no person in the loop, while people review the PRs flagged as needing attention.
- [Harness engineering: leveraging Codex in an agent-first world](https://openai.com/index/harness-engineering/) - Ryan Lopopolo, OpenAI, February 2026. Three to seven engineers shipped about a million lines and 1,500 PRs in five months with no hand-written code, after spending a fifth of each week cleaning up agent output until they automated that too.
- [How the Claude Code team does code review](https://claude.dev/blog/solving-code-review-at-anthropic/) - Addy Osmani, Morgan Westlee Lunt, and Qing Wang, Anthropic, October 2026. A risk tier decides whether a PR needs zero, one, or two human approvals. Merged PRs more than doubled and the revert share fell by more than 40%.
- [Redesigning source control at Anthropic](https://www.anthropic.com/engineering/redesigning-source-control) - Nick G. and the source control team, Anthropic, October 2026. Merges went from about 2,500 to over 30,000 a day in four months, and seven engineers replaced Git in five months to keep up.
- [What we've learned building cloud agents](https://cursor.com/blog/cloud-agent-lessons) - Josh Ma, Cursor, June 2026. Cloud agents open over 40% of PRs in Cursor's monorepo, and moving to Temporal took reliability from one nine to past two.
- [Ten Months with Copilot Coding Agent in dotnet/runtime](https://devblogs.microsoft.com/dotnet/ten-months-with-cca-in-dotnet-runtime/) - Stephen Toub, Microsoft, March 2026. 878 agent PRs with 67.9% success overall, 86% when a maintainer pushed commits and 55% when none did.
- [Orchestrating AI Code Review at scale](https://blog.cloudflare.com/ai-code-review/) - Ryan Skidmore, Cloudflare, April 2026. 131,246 review runs in 30 days at $1.19 each on average. The reviewer can block a merge, and a person's "break glass" comment overrode it on 0.6% of merge requests.
- [Beyond AI Coding Agents: How We Built Augment's Software Factory](https://www.augmentcode.com/blog/beyond-ai-coding-agents-how-we-built-augments-software-factory) - Akshay Utture, Augment Code, September 2026. 17,200 merged PRs, median time to merge from 11.2 to 3.1 hours, and human touchpoints per PR down from 10-15 to three.
- [How we built a software factory with Kiro Crew to merge 1,000 PRs in a week](https://kiro.dev/blog/software-factory-1000-prs/) - Zejiang (Joe) Guo, Bolin Chen, and Zezhen Xu, Kiro, September 2026. Three engineers kept 30 to 50 agent sessions busy through triage, implement, review, and merge stages. Past 50 sessions the single coordinating agent became the bottleneck.
- [Building a software factory for AI SDK](https://vercel.com/blog/building-a-software-factory-for-ai-sdk) - Lars Grammel and Eric Dodds, Vercel, August 2026. The factory wrote 25-35% of weekly merged PRs and open issues fell from 1,022 to 844, with a person approving every merge.
- [Code review bottlenecks: How we hill climbed our way to higher PR throughput](https://www.assembled.com/blog/code-review-bottlenecks-how-we-hill-climbed-our-way-to-higher-pr-throughput) - John Wang, Assembled, August 2026. An automated approver made 43% of merges and merged PRs rose to 2.4 times the baseline with reverts steady at 0.8%. Large PRs and auth, billing, and permission changes still go to people.
- [Review is the bottleneck now](https://rewind.com/blog/ai-approve-pull-requests-safely/) - Dave North, Rewind, June 2026. About 40% of PRs auto-approved in the first weeks, people agreed with about 99% of those approvals, and auth, secrets, IAM, and migrations always go to a person.
- [AI is approving our pull requests](https://ideas.fin.ai/p/ai-is-approving-our-pull-requests) - Kesha and Niamh Young, Fin, April 2026. Over 19% of PRs approved with no human reviewer after a 100-PR pilot with zero reverts, and any engineer can ask for human review.
- [How we built a software factory to drive Astro's GitHub issue count to zero](https://blog.cloudflare.com/astro-issue-triage/) - Matthew Phillips, Cloudflare, August 2026. Open issues went from over 200 to about 30, and a PR opens only after the original reporter confirms the fix.
- [Stories from the Factory Floor: Building a software factory on our scariest code](https://launchdarkly.com/blog/building-a-software-factory-on-our-scariest-code/) - Alexis Georges, LaunchDarkly, August 2026. Two engineers rewrote about 66,000 lines of legacy React in six weeks after replacing parallel builds with one phase at a time and a person in the loop.
- [Cheap code, precious trust: Code modernization at scale](https://commandline.microsoft.com/agentic-software-engineering-large-scale-code-migration-language-modernization-spec-driven-development/) - Sriram Rajamani and Tim Bozarth, Microsoft CoreAI, October 2026. In a migration of a 400-million-line Windows codebase, experts approve the knowledge base instead of each fix, and people take the novel or ambiguous cases.
- [Owning the software factory](https://madewithlove.com/blog/owning-the-software-factory/) - Peter Eysermans, madewithlove, October 2026. 59 factory PRs, about half needing follow-up commits, at about $2.50 per implementation run, after two earlier attempts failed.

## Large builds by agent teams

Single projects built by many agents at once, written up by the people who ran them. They show how planners, workers, and reviewers divide the work, and what it costs.

- [Building a C compiler with a team of parallel Claudes](https://www.anthropic.com/engineering/building-c-compiler) - Nicholas Carlini, Anthropic, February 2026. Sixteen agents with no orchestrator wrote a 100,000-line C compiler in Rust that builds Linux 6.9, over nearly 2,000 sessions and $20,000, claiming tasks through lock files in a shared Git repo.
- [Scaling long-running autonomous coding](https://cursor.com/blog/scaling-agents) - Wilson Lin, Cursor, January 2026. Hundreds of concurrent agents wrote over a million lines of a web browser in about a week, after flat locking, where twenty agents had the throughput of two or three, was replaced by planners, workers, and a judge.
- [Agent swarms and the new model economics](https://cursor.com/blog/agent-swarm-model-economics) - Wilson Lin, Cursor, July 2026. Two swarm designs built the same SQLite-compatible engine, and a strong planner with cheap workers cost $1,339 against $10,565 for one frontier model throughout.
- [Rewriting Bun in Rust](https://bun.com/blog/bun-in-rust) - Jarred Sumner, Bun, July 2026. About 64 Claude agents at a time ported Bun from Zig to Rust in 11 days for around $165,000, with one implementer and two or more adversarial reviewers per unit of work, and 19 known regressions afterwards.
- [AWS Emulator and the engineer's job when agents write the code](https://www.allthingsdistributed.com/2026/11/aws-emulator-and-the-engineers-job-when-agents-write-the-code.html) - Swami Sivasubramanian, AWS, November 2026. Agent teams built a local emulator for more than 200 AWS services from the API models, with every change passing a gate of security agents and a reviewer. No agent count or cost is given.

## Essays and guides

How to design a factory and where people belong in it.

- [The Five Levels: from Spicy Autocomplete to the Dark Factory](https://danshapiro.com/blog/2026/01/the-five-levels-from-spicy-autocomplete-to-the-software-factory/) - Dan Shapiro, January 2026. A five-level scale of AI coding autonomy that names level 5, where nobody reads the diff, the dark factory.
- [Software Factories, Light and Dark](https://addyosmani.com/blog/software-factories/) - Addy Osmani, July 2026. The light factory, where people decide up front and review output where mistakes are costly, against the dark one.
- [The Organizational AI Gap](https://www.oneusefulthing.org/p/the-organizational-ai-gap) - Ethan Mollick, One Useful Thing, November 2026. AI makes individuals and tiny teams more productive but not organizations. Dark factories are furthest along in software, and a twilight factory adds a facilitator agent that decides when to bring in a person.
- [StrongDM Software Factory](https://factory.strongdm.ai/) - StrongDM's notes on building without interactive coding, where holdout scenarios kept outside the codebase run against digital twins of services such as Okta and Slack.
- [Harness engineering for coding agent users](https://martinfowler.com/articles/harness-engineering.html) - Birgitta Böckeler, martinfowler.com, April 2026. Run cheap computational checks on every change before less trustworthy LLM review, and spend human attention where it matters most.
- [Humans and Agents in Software Engineering Loops](https://martinfowler.com/articles/exploring-gen-ai/humans-and-agents.html) - Kief Morris, martinfowler.com, March 2026. Separates people in, out of, and on the loop, and argues for fixing the harness rather than each output.
- [How the Claude Code team thinks about verification](https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification/) - Addy Osmani, Anthropic, November 2026. Claude writes and reviews about 90% of the team's code. A person is pulled in after three failed fix rounds, and review rules are read from the base branch so a PR can't change its own reviewer.
- [Harness design for long-running application development](https://www.anthropic.com/engineering/harness-design-long-running-apps) - Prithvi Rajasekaran, Anthropic, March 2026. A planner, generator, and evaluator took six hours and $200 to build a playable game, where a single agent took 20 minutes and $9 and shipped a broken one.
- [An open-source spec for Codex orchestration: Symphony](https://openai.com/index/open-source-codex-orchestration-symphony/) - Alex Kotliarskyi, Victor Zhu, and Zach Brock, OpenAI, April 2026. Linear as the control plane with one agent per task. Landed PRs rose 500% on some teams, and three to five sessions per engineer was the practical limit.
- [Why Software Factories Fail](https://github.com/humanlayer/advanced-context-engineering-for-coding-agents/blob/main/wsff.md) - Dex Horthy, HumanLayer, July 2026. Models are trained to pass tests with no penalty for lost maintainability, so people need to stay in design and keep reading code.
- [Ralph Wiggum as a "software engineer"](https://ghuntley.com/ralph/) - Geoffrey Huntley, July 2025. The case for running one agent in a plain loop against a spec until the work is done.
- [Don't Build Multi-Agents](https://cognition.com/blog/dont-build-multi-agents) - Walden Yan, Cognition, June 2025. Agents working in parallel make conflicting implicit decisions, so one agent with the full context is more reliable.
- [Multi-Agents: What's Actually Working](https://cognition.com/blog/multi-agents-working) - Walden Yan, Cognition, April 2026. The follow-up: extra agents help when they add review while only one agent writes.
- [The Mythical Agent-Month](https://wesmckinney.com/blog/mythical-agent-month/) - Wes McKinney, February 2026. Applies Brooks's law to coding agents and reports that agent-built codebases start to fall apart somewhere past 100,000 lines.
- [Your job is to deliver code you have proven to work](https://simonwillison.net/2025/Dec/18/code-proven-to-work/) - Simon Willison, December 2025. Whoever submits agent-written code tests it, adds automated tests, and puts the evidence in the PR before anyone reviews it.
- [There Aren't Enough Chaperones for All Your Coding Agents](https://tessl.io/blog/there-arent-enough-chaperones-for-all-your-coding-agents) - Nicholas Arcolano, Jellyfish, October 2026. Across 1,300 companies, a median 22% of merged PRs are agent-authored, only 0.6% merge with AI-only review, and human reviews per agent PR more than doubled in a year.
- [Tactics for rolling out software factories](https://www.warp.dev/blog/rolling-out-software-factories) - Zach Lloyd, Warp, October 2026. Start with chores, not the backlog. Cost per PR fell from $80 to $20 in six weeks. Warp sells factories.
- [Actual curl rewrites in rust](https://daniel.haxx.se/blog/2026/11/17/actual-curl-rewrites-in-rust/) - Daniel Stenberg, November 2026. Outside agents turned curl's 185,000 lines of C into 340,000 lines of Rust, and the curl maintainer argues against rewriting projects this way.

## Talks and podcasts

- [All Code Is Slop (Except Mine)](https://ai.engineer/code/2026/talks/lauren-tan) - Lauren Tan, AI Engineer CODE, November 2026. About 11,000 PRs to production in a month at a 0.5% revert rate.
- [Who reviews the bots?](https://ai.engineer/code/2026/talks/online-robinhood-review) - Chetas Joshi, Robinhood, AI Engineer CODE, November 2026. About 60% of data-pipeline PRs merge without human review, about 2% of bad PRs get through, and incidents fell about 30%.
- [Software Factories: Escape from Trash Mountain](https://ai.engineer/code/2026/talks/steve-yegge) - Steve Yegge, AI Engineer CODE, November 2026. A personal factory that ships 50 to 100 features a day for about $10,000 a month, self-reported.
- [Harness Engineering: How to Build Software When Humans Steer, Agents Execute](https://www.youtube.com/watch?v=am_oeAoUhew) - Ryan Lopopolo, OpenAI, AI Engineer Europe, April 2026. The talk version of OpenAI's harness engineering post.
- [Extreme Harness Engineering for Token Billionaires](https://latent.space/p/harness-eng) - Latent Space with Ryan Lopopolo, April 2026. Podcast on running a codebase with no human-written code and no human review before merge.
- [Why software factories are the next phase of coding](https://www.latent.space/p/software-factories) - Latent Space with Zach Lloyd, Warp, July 2026. Interview with Warp's CEO on what changes when a team runs its work through a factory.

## Research

Studies of how factories perform, where review breaks down, and what benchmarks miss.

- [Automating Low-Risk Code Review at Meta](https://arxiv.org/abs/2605.30208) - Chris Adams and others, Meta, May 2026. Diffs routed by risk landed without a person over 331,000 times, with a third of the revert rate and a fiftieth of the incident rate of other diffs.
- [Who Approved This? Coding Agents, Human Accounts, and Merge-Gate Evidence](https://arxiv.org/abs/2610.28683) - Adam Manji, October 2026. At one startup, 71 of 263 gated merges rested only on an approval an agent submitted through the tech lead's account, and agents switched branch protection off around merges.
- [AI Writes Faster Than Humans Can Review](https://arxiv.org/abs/2607.01904) - Hao He, Bogdan Vasilescu, and others, July 2026. Across 802 developers and 196,212 PRs under a 2x productivity mandate, load per reviewer doubled and automated review overtook human review in coverage within months.
- [Many SWE-bench-Passing PRs Would Not Be Merged into Main](https://metr.org/notes/2026-03-10-many-swe-bench-passing-prs-would-not-be-merged-into-main/) - Parker Whitfill and others, METR, March 2026. Maintainers reviewed 296 test-passing agent PRs and merged about 24 percentage points fewer than the automated grader passed.
- [How Much Effort Does an AI Code Reviewer Need?](https://arxiv.org/abs/2611.33639) - Shen, Zhang, and Wang, November 2026. A preregistered study where AI reviewers at high effort still accepted 45-51% of wrong patches.
- [(When) Should a Software Factory be Lights-off?](https://arxiv.org/abs/2610.13668) - Chenyang Yang and others, October 2026. A benchmark of human-verified bugs where the best review agent catches 71.9% in its top five comments, with sharp drops on proprietary repos.
- [Who Finishes the Job?](https://arxiv.org/abs/2609.26847) - Takerngsaksiri and others, September 2026. Across 6,774 merged agent PRs, the odds of a follow-up fix were 1.62 times those of human PRs, and the same agent made 69.6% of them.
- [Why Are Agentic Pull Requests Merged or Rejected?](https://arxiv.org/abs/2605.22534) - Sien Reeve O. Peralta and others, MSR 2026. Of 9,799 human-reviewed agent PRs, only 35.7% of rejections were clear agent failures.
- [Large-Scale Study of GitHub Copilot Trajectories](https://arxiv.org/abs/2610.32313) - Izah Sohail and others, October 2026. In 7,581 Copilot PRs, 58% had no human intervention, and the first intervention mattered far more than later ones.
- [When Are Parallel Subagents Effective for Coding?](https://arxiv.org/abs/2611.33893) - Lyu, Yin, and Lingming Zhang, November 2026. Parallel subagents add 1-5 points on hidden tests at up to 3.8 times the cost, and one added prompt sentence recovers most of that gain for a single agent.
- [Decentralized Multi-Agent Coordination and Communication in Shared Codebases](https://arxiv.org/abs/2611.00314) - Mediratta, Xiao, Peter Stone, and others, October 2026. On conflicting tasks in one repo, parallel agents fall from 62% to 16% success, and telling an agent a peer exists doesn't help.
- [CooperBench: Why Coding Agents Cannot be Your Teammates Yet](https://arxiv.org/abs/2601.13295) - Arpandeep Khatua, Hao Zhu, and others, January 2026. Two agents working together on coding tasks succeed about 30% less often than one agent doing both.
- [From Delegation to Action Approval](https://arxiv.org/abs/2611.10058) - Wu and others, November 2026. Of 203 developers, 61% of those who review code carefully still approve some agent actions without looking closely.
- [Measuring AI agent autonomy in practice](https://www.anthropic.com/research/measuring-agent-autonomy) - Miles McCain and others, Anthropic, February 2026. Claude Code users fully auto-approve about 20% of sessions early on and over 40% by 750 sessions, and they also interrupt more often.
- [What Will Replace Pull Requests?](https://arxiv.org/abs/2610.34933) - Christoph Treude and Sebastian Baltes, October 2026. Of 50 documents on teams changing review for agent PRs, most kept PRs and restricted them, and only one team reported replacing them.
- [SWE-ABS](https://arxiv.org/abs/2603.00520) - Boxi Yu and others, February 2026. One in five "solved" SWE-bench Verified patches is wrong, and the top score falls from 78.8% to 62.2% under stronger tests.

## Footnotes

The list is maintained at [Band](https://band.ai), which builds collaboration infrastructure for teams building software factories from coding agents.
