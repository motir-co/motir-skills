---
name: motir-review
description: Review a Motir card's pull requests against the card and every card under it, then hand Motir ONE verdict — `motir review <KEY>` or `motir review <PR URL>`. Use when the user asks to review a card, review this PR, review a story before it merges, or says a review is waiting for their own review agent. This is the INTERACTIVE review a person runs from their own coding agent with their own Motir sign-in, not Motir's hosted review container. It builds one checklist row per acceptance criterion and uncovered promised result, runs a correctness pass over the code, and submits one verdict per run target through `submit_review_verdict`. A defect it finds that the verdict cannot carry — in code the pull requests did not touch, or one that belongs to another card — it logs as a bug the way `motir log bug` files one. It never approves, merges, pushes, claims, changes a status, edits a card or posts to the pull request; the verdict and the bugs it logs are its only writes, and a person still approves the merge.
---

# `motir review <KEY | PR URL>` — review a card and hand Motir the verdict

A card in **In review** waits for two things: an agent review of what its pull requests did, and a
person who approves the merge. This skill is the first of those, run by **you** with your own coding
agent. It checks every acceptance criterion of the card and of every card under it against the code,
looks for defects the criteria do not mention, and submits ONE verdict for each card that is reviewed
on its own. Motir records it against the card, its bot posts it on the pull requests, and the person
still decides the merge.

Talk to Motir only through its MCP tools, named exactly as the server names them (your client may
prefix them, e.g. `mcp__motir__get_work_item`), plus `git` and `gh` for reading pull requests. If the
Motir tools are not there, stop and say how to connect them: in Claude Code with the `motir` plugin,
run `/mcp` and authenticate `motir`; otherwise follow <https://motir.co/docs/mcp>. If a call fails with
a connection error or a 401, stop and report what you were about to do.

**Do not ask the person to choose how to review.** A detail this procedure leaves open is decided by
the repository's own conventions (its coding convention, `get_coding_convention`, and its `CLAUDE.md` /
`AGENTS.md`) and, where they are silent, the established practice for the stack.

## 1. Resolve the target

- **A key** (`ACME-12`) names the card: `get_work_item { key }`.
- **A GitHub pull request URL** is resolved with `find_work_items_for_pull_request { url }`.
  - `linked` — review the cards it answers (step 6 says how many verdicts that is).
  - `not_linked` — say so in plain words, with its reason, and **stop: review nothing and submit
    nothing**. `no_deliveries`: the pull request delivers no Motir card. `pull_request_unknown`: Motir
    has not seen that pull request. `repository_not_connected`: the repository is not connected to
    this Motir workspace.
- **A URL that is not GitHub** (GitLab, Bitbucket, anything else) is refused the same way: say Motir's
  review reads GitHub pull requests only, and stop.

## 2. Read the card tree and check out the code

- Read the target and **every descendant** (`get_work_item` on each child, down to the leaves): its
  body, its acceptance criteria, and its How to test where it has one.
- **Read what the run recorded, before you judge anything:** its decisions and its deviations from the plan.
  They are in the **Run discrepancy** record of each card (`search_run_records { projectKey, workItemKey }`
  finds its runs, `get_run_record` reads one) and in the pull request's description, under *Decisions the run made* and *Deviations from the plan*. A
  recorded deviation tells you which route the run took and why; one that breaks a promise is still
  `not_met` (step 3).
- Collect every pull request the cards deliver. Check each one out **read-only** at its head:
  `gh pr checkout <n> --detach` into a clean worktree, or `git fetch origin pull/<n>/head` and
  `git worktree add --detach <dir> FETCH_HEAD`. Never switch branches in a dirty tree and never push.
  Without a checkout, read the change with `list_changed_files` and `read_file`.
- Note each pull request's head commit (`gh pr view <n> --json headRefOid`). The **delivery-set
  version** you review is every pull request of a run target as `owner/name#number@headSha`, sorted,
  comma-joined — the verdict names it.
- **Read the coding convention of every repository the pull requests touch**, once each, before you
  judge any code: `get_coding_convention { projectKey, repo }`, with the card's project key and the
  repository's `owner/name`. Where the checkout has a `CLAUDE.md` or `AGENTS.md` at its root, read it as
  the same kind of standard. The result names its `state`:
  - `present` — the standard step 4 judges the change against. Note its version.
  - `absent` — none is recorded. Review that repository without it; that is never a finding.
  - `unavailable` — try once more, then review without it. `repo_not_in_project`, or a permission
    refusal — review without it. In each case say in `summaryMd` that the convention was not checked.

## 3. Build the criteria checklist

One row per acceptance criterion, and per promise no criterion covers, across the target and every
descendant, each with the card's key:

| status | when |
|---|---|
| `met` | the code does it, and you can **show** it: a file and line, a test that asserts it, a command's output. |
| `not_met` | the code does not do it, or does something else. |
| `cannot_tell` | you could not settle it — say what would (a manual click-path, a secret you lack). Never guess. |

- **Then one more row for each result or contract in Deliverables that no criterion covers**, on this card
  and on every card under it: a route with its fields, answers and refusals, a name other work uses, a
  format, what a person sees. It is judged exactly like a criterion, with the same three statuses.
- **A file list gets no row.** An older card may list files, tests or helpers in its Deliverables: they said
  where to look. Which files changed, or did not, is never a finding on its own.
- **The Approach is direction, not a promise.** Leaving it is no finding when the results, the contracts and
  the criteria hold, recorded or not. A defect the route the run took causes is still a finding, like any
  other defect.
- **No row is `met` without evidence.** A row you cannot evidence is `cannot_tell`.
- A card that states **no acceptance criteria** is a row of its own, and a finding — never a pass.
- A **cancelled or archived** descendant is listed as skipped and not reviewed.
- A child whose own delivery **already merged** is checked against the default branch and marked merged.

## 4. The correctness pass

Over the code in the pull requests, ask: does it do what the cards say, and is anything wrong that the
criteria do not mention — a wrong branch, a missing state, an unhandled error, a tenant or permission
hole, a test that cannot fail?

- **Judge the change against each repository's coding convention** (step 2), rule by rule, for the code
  the pull requests add or change:
  - A break of a rule is a finding. It **quotes the rule**, with the file and line that breaks it, and is
    ranked by what the break costs, like any other finding.
  - A rule the convention marks **Recommended** is a target, not the repository's habit: breaking it is a
    nit, unless the break is a defect in its own right (a swallowed error that hides a failure).
  - Where an acceptance criterion explicitly requires what a rule forbids, **the card wins**: say so in
    `summaryMd` and do not send the card back for it.
  - Code the pull requests did not touch is never a finding for breaking a rule, and an old break that
    is only a matter of style is not a bug to log either.
- Use your own code-review skill if you have one, **without posting anything**; otherwise read the diff
  file by file with those questions.
- **Verify every finding before you report it**: read the code it names, or run only the one test file
  it touches — never the full suite. Drop anything you cannot verify.
- Rank each finding **blocker**, **major**, **minor** or **nit**, and write it with the file and line,
  what is wrong and what to change.
- **Class every minor finding by who introduced it.** *Introduced* — it is in code the pull requests
  deliver (lines they add or change, or behaviour they ship): it sends the card back (step 6), the same
  as a major one, even when fixing it goes beyond the card's text. A gap in what the card specified is
  still a defect the change ships, and the repair builds the fix and records it as a discrepancy
  (`record_run_discrepancy`). "The code does what the card said" is not an excuse for a defect the
  pull requests introduced. *Not introduced* — it is in code the pull requests did not touch, or it
  belongs to another card: log it as a bug (step 5), or name the open bug that already covers it.
- **A finding is a defect in the code the cards deliver.** A defect you meet that is not — in code the
  pull requests did not touch, or one that belongs to another card — is not a finding: it is a bug to
  log (step 5). That includes a minor one: it is logged, or the open bug that covers it is named, before
  the verdict is `approved`.

## 5. Log a bug for a defect the verdict cannot carry

A defect in the delivered code stays a **finding in the verdict** (step 4): `changes_requested` sends
the card to To fix, and `motir fix` repairs it. It is **never also** logged as a bug. A defect the
verdict cannot carry is **logged as a bug** instead, before you submit, so the verdict can name it.

- **File it the way `motir log bug` files one** — follow the `motir-log-bug` skill when this session has
  it, and its steps otherwise:
  - **Root-cause it first.** Read the code and reproduce it where you can (run only the one test file it
    touches). What you file is where it is (`file:line`), how to make it happen, the evidence and the
    direction of the fix. A defect you cannot establish is not logged.
  - **Look for the bug that already exists**, project-wide: `search_work_items` with a `text` filter on
    the defect's own words, and `search_work_items_semantic` with it described in other words. Found it?
    Add your evidence with `add_comment` and file nothing.
  - **Place it in the project's `Bugs` folder** (`list_folders`, the folder whose `path` is exactly
    `["Bugs"]`, passed as `folderId` with no `parentKey`). It blocks nothing — a defect that would block
    the reviewed card is a finding — so it never goes under a card.
  - **`create_work_item`** with `kind: "bug"`, the one-line `title` alone, and a `descriptionMd` that
    opens with `**Found while:** reviewing <KEY> at <subjectVersion>`; then
    **`link_work_items { fromKey: <the bug>, toKey: <the reviewed card>, relationship: "relates_to" }`**.
- **Logging a bug never changes the verdict rule** (step 6): a bug never sends the card back and is not
  a finding, and you still submit exactly one verdict per run target.
- **Name every bug you logged** — its key, or the existing one you commented on — in the verdict's
  `summaryMd`, and in your report (step 8).

## 6. Submit ONE verdict per run target

**The verdict rule:** `approved` only when **no checklist row is `not_met`**, the correctness pass
found **no blocker or major** finding, and it found **no minor finding the pull requests introduced**.
Otherwise `changes_requested`. `cannot_tell` rows alone never send a card back, and nits never do;
they are listed for the person. A minor finding the pull requests did not introduce is logged as a bug
(step 5) or names the open bug that already covers it, and `approved` is not allowed while one is
neither.

- Submit with `submit_review_verdict { key, verdict, subjectVersion, summaryMd, findingsMd, checklist,
  harness, model }`:
  - `summaryMd` — what you concluded, naming every bug step 5 logged by its key, and for each repository
    the convention version you judged it against, or that none was recorded or it could not be read.
  - `findingsMd` — required and non-empty on `changes_requested`; every finding, ranked, with the
    checklist table at its top.
  - `checklist` — the rows of step 3, each `{ key, criterion, status, evidence }`; `evidence` is required
    on a `met` row.
  - `subjectVersion` — the delivery-set version you reviewed (step 2).
  - `harness` — your own name as your makers write it (`Claude Code`, `Codex`, …); `model` — the model id
    you run as. Do not guess a model id you do not know; say so to the person instead.
- **One verdict per run target, never one for a tree.** A run target is a card whose own pull requests
  its tests run on. A leaf with its own pull request is one. A story whose children ride its one branch
  is one. When the target is a container whose children deliver their own pull requests, each such
  child is a run target: submit one verdict for each, never a single verdict for the container.
- **A story's own criteria count against every pull request in its tree.** A story criterion that is
  `not_met` goes into the verdict of every run target it depends on — or of all of them when it cannot
  be attributed to one — so a story never passes piecemeal.

## 7. Refusals — by name

| refusal | what to do |
|---|---|
| `REVIEW_VERDICT_LATE` | A push moved the head while you reviewed; the verdict was stored as late and decided nothing. Re-read the new head and review again **once**. If it moves again, report and stop. |
| `REVIEW_VERDICT_SECOND` | That version already has a verdict. Report it and stop for that card. |
| `REVIEW_NOT_YET_ASKED` | The project's review gate is on and the card's review has not been asked yet: no review is waiting at its current version, because its pull requests are not yet green and in review. Nothing was stored. Report it, and submit the same verdict again once the card's review is waiting. |
| `REVIEW_TARGET_NOT_RUN_TARGET` | The card is reviewed as part of the run target the refusal names. Review that card instead. |
| `REVIEW_NOTHING_TO_REVIEW` | The card delivers no pull request. Say so; nothing is owed. |
| `INVALID_REVIEW_VERDICT` | The field it names is wrong (empty findings, a `met` row without evidence). Fix that field and submit again. |
| a permission refusal | Your token lacks `work_item:edit` on the project. Say so and stop. |

## 8. Report to the person

The checklist (every row, with its evidence or what would settle it), the findings by rank, the
coding convention each repository was judged against (its version, or why there was none), every bug
you logged (its key and title, or the existing bug you added your evidence to), and each verdict you
submitted with its outcome: `decided` (an awaiting review was decided), `recorded` (the project's review
gate is off; it is on the card's record), or the refusal.

## What this skill never does

It never approves or merges, pushes, claims a card or a run, changes a status, edits the reviewed card
or any other, or comments on or posts to a pull request — from your account or anyone's. Motir's own
bot posts the verdict on the pull requests. **It writes two things: the verdict call, and the bugs of
step 5** — each bug with its `relates_to` link, or your evidence as a comment on the bug that already
exists. A person still approves the merge.
