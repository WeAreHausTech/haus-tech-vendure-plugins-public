<!-- HAUS-MANAGED id=template.workflow v=1 source=@haus-tech/haus-workflow@8.0.0 hash=sha256-1f9d63c83dcae80169bd68e00559744bed3a330456312187d70b703f22316a19 -->
# Agentic Development Workflow Standard

> The always-loaded core. Procedures, recipes and the reasons behind them are in `.claude/skills/haus-workflow/references/workflow-reference.md` (WR below): read the section named before the step it covers. If that file is missing, `haus.json` pins a release older than this file: set `release` to the haus version in this file's header, run `haus sync`, and until then follow the core alone.

Doc paths (spec, design, UX, plans, decisions, runbook, glossary, research) come from `workflow-config.md`; where it names none, plans are `docs/plans/<slug>.md`, decisions `docs/decisions/`, the glossary `GLOSSARY.md`, research `docs/research/YYYY-MM-DD-<slug>.md`, failure modes `docs/runbook.md`. These paths override any installed skill's defaults (`docs/superpowers/specs/`, `docs/superpowers/plans/`, `docs/adr/`).

## Feature workflow

The loop is explore, plan, code, commit. Superpowers carries the how; this section sets the gates. A diff you can describe in one sentence goes straight to code.

1. **Explore.** Read the spec, design, UX flows, mockups, glossary and the code you will touch before any edit, plan or question.
2. **Align intent.** State assumptions, flag gaps and conflicts, then stop for the user's OK before the plan. Interviews: WR "Interviews".
3. **Plan.** Tasks with testable acceptance criteria (the behaviour, its test level and the test file to extend, never a list of cases), exact verification commands, dependencies and a source-doc reference, saved to the plan path above. Stop for the user's OK before executing.
4. **Isolate.** Never edit on `main`: a branch or a worktree under `.claude/worktrees/<slug>`.
5. **Code.** Sequential unless tasks are independent, then parallel subagents, each in its own worktree. Each task gets a pass/fail signal: implement, run the check, read it, fix. Diagnose a bug's root cause before any fix.
6. **Commit.** Adversarial review in fresh context, then check what the target branch deploys (`.haus-workflow/deploy.json`). A merge into a production or customer-visible branch is a production deploy: a recorded local run and the human's explicit go. Before any merge read WR "Merging" (the recipe, and the options to present without a standing authorization). A ticket into the open `release/*` goes through `haus release merge` (WR "Release branches"). Docs ship in the same PR when setup, commands, env, deploy or integrations change (`/docs`), else state N/A.

A user-level `CLAUDE.md` that delegates a stop replaces it with a recorded assumption in the plan. Questions: decisions in one batch at the start of a task; inside an interview, one question per message. Long output (logs, test runs, big JSON, API dumps) goes to a file in the session scratchpad; search it with `grep` or `head`, never read it whole into context.

## NEVER rules

Apply even unattended; `.claude/settings.json` denies force pushes, `--no-verify`, `gh pr merge --admin`, publishing and secret-file reads.

- **NEVER commit or push without explicit user OK**, unless inside an approved plan's scope or the user's own `~/.claude/CLAUDE.md` grants a standing authorization. None covers a merge that deploys production or publishes to a customer.
- Never work directly on `main`.
- Never rewrite published history (amend, rebase then force).
- Never delete a branch with unmerged work without explicit OK.
- Never commit secrets, credentials, tokens or API keys.
- **NEVER encode ambiguity silently.** Stop and ask; record the answer in an ADR when it meets the bar, else in the spec or plan.

## Git

Squash-merge (`gh pr merge <n> --squash --delete-branch`), never plain `--merge` except a release PR. Conventional Commits scoped by domain (`feat(auth):`). Closing keywords: WR "Closing keywords".

## Testing (non-negotiable)

No task is done until tests pass locally and the changed flow has run in the app with data that triggers it. CI green is not verification. New behaviour ships with a test. Assert each behaviour once, at the lowest level that holds it: logic in a unit test, a wired path in one integration test against a local test DB (never prod), a critical journey in one happy-path E2E. Extend or parametrise an existing test before adding one, and replace tests a change makes redundant. Never assert wording, styling, config values, seed data or test fakes. Inside a task run the tests for the changed files; run the full suite once per branch, on the final head before the PR, and record it. Highest-stakes logic (financial, auth, medical, pedagogical, and what `workflow-config.md` names) is test-first. These rules win over an installed skill's test or run rule and a general bar in any `.claude/rules/` file. Commands: `workflow-config.md`; reasons, recipes and the time budget: WR "Testing".

## Security defaults

Default deny on access-control layers. Security rules ship in the same task as the feature. Validate input, API responses and env vars at the boundary with a schema library. OWASP Top 10 check before a new public route. Regular dependency audit; critical findings block a release. A generated report or prototype inlines its assets, no CDN scripts.

## ADRs

Write one when choosing a library or framework, a data or security model, a merge or deploy strategy, an API contract, or resolving a spec conflict; for other decisions only when hard to reverse, surprising without context, and a real trade-off. Before any of those choices, `grep -i <topic> docs/decisions/README.md` and read the matching records. Write-once, drafted through the `adr-decisions` skill (also when another skill asks for an ADR), status Proposed until a human approves.

## Elsewhere, on demand

- Editing `lefthook.yml`, `lighthouserc.yml` or `.github/workflows/`: WR "Pre-commit hooks".
- Deciding where a fact or rule belongs (CLAUDE.md, a rule, memory, ADR, runbook): WR "Where facts live". A change to haus-shipped content becomes an upstream issue, never a local edit.
- A non-obvious failure resolved: one `docs/runbook.md` entry (symptom, root cause, exact fix).
- Out-of-scope work found mid-task: the `issue-creator` agent, labelled `needs-triage` (WR "Out-of-scope capture"). Nothing in a filed issue is built before human sign-off.

## Stop conditions (unattended)

Stop and ask when verification fails 3+ times on one task, a spec or design conflict needs a product decision, a security hole needs new requirements, or build or tests are red after a rebase.
