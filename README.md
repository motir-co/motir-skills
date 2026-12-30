# Motir skills

Skills that let the coding agent you already use work a [Motir](https://motir.co) project: take the
next card from To Do to a linked pull request, log a verified bug where it belongs, clear the `Bugs`
folder one pull request per bug, be walked through a human card one checked step at a time,
close a manual card with a record of who confirmed it, and review a card's pull requests with your own
agent — all through Motir's MCP server.

They are plain [Agent Skills](https://agentskills.io) — one folder per skill with a `SKILL.md` — so
any agent that reads that format can use them, and the repository is also a Claude Code plugin
marketplace.

## Install in Claude Code

```text
/plugin marketplace add motir-co/motir-skills
/plugin install motir@motir-skills
```

From a local clone, use the path instead: `git clone https://github.com/motir-co/motir-skills.git`,
then `/plugin marketplace add ./motir-skills` and the same `/plugin install`.

One install brings two things:

- **The eight skills** in the table below.
- **The `motir` MCP server** at `https://app.motir.co/api/mcp`. Claude Code signs into it in the
  browser the first time it is used — run `/mcp`, pick `motir`, choose **Authenticate** — and on
  Motir's consent screen you pick the workspace and approve. There is no token to create or paste.

The `motir` CLI is not bundled — Claude's plugin directory accepts no script from us — so run the
version the skills are written for with `npx @motir/cli@0.8.0 <command>`, or install it with
`npm install -g @motir/cli@0.8.0`. It needs **Node.js 22 or newer** and signs in on its own
(`motir login`); it does not share the MCP's sign-in.

Claude Code lists the skills once the plugin is installed, and `/mcp` shows `motir`. An organisation
on claude.ai can also add the same plugin for all its members from its plugin settings — see
Anthropic's [plugin admin guide](https://claude.com/docs/plugins/admin).

## What the `motir` MCP server's tools can do

The server's tools act in your Motir workspace as you, within the permissions you approve on the
consent screen. Besides reading, they can:

- **Send.** Post and edit comments on cards and pages, which notify anyone they mention.
- **Publish.** Create and edit cards, pages, folders and sprints; publish a card's How to test,
  acceptance video, design and decision pages; and submit a review verdict, which Motir's GitHub app
  then posts on the card's pull requests. Creating a project repository creates and seeds that
  repository on GitHub.
- **Delete.** Permanently delete cards with everything under them, comments, to-dos, sprints and
  folders; archive cards and pages; remove links between cards and between a card and a pull request;
  withdraw a plan proposal; and dismiss a review's send-back.
- **Pay.** Starting a planning job (expanding a card, or sending a planning conversation to the
  planner) spends your workspace's Motir credits. No tool takes a payment or card details.
- **Change access.** No tool grants or removes anyone's access to a workspace, project or repository.
  Claiming a card assigns it to you; the server cannot change members, roles or tokens.

Deleting a card is off for a token by default. The full list of tools and the permission each one
needs is at <https://app.motir.co/docs/mcp/tools>.

## What you need first

- A Motir account and a project.
- **In Claude Code, nothing else** — the plugin connects Motir (above).
- **For any other agent, for CI, or for a client without OAuth**, connect the MCP by hand with a
  personal access token: create one in Motir under **Settings → Account → Tokens**, and point the
  client at `https://app.motir.co/api/mcp` with the token as a bearer header. In Claude Code that
  would be:

  ```sh
  claude mcp add --transport http motir https://app.motir.co/api/mcp \
    --header "Authorization: Bearer <your-token>"
  ```

  The setup for each agent is at <https://motir.co/docs/mcp>. A token created with the default
  permissions holds everything these skills call; the full list of tools and the permission each one
  needs is at <https://app.motir.co/docs/mcp/tools>.
- `git`, and the GitHub CLI (`gh`) where a skill reads pull requests.
- **Node.js 22 or newer**, only for the `motir` CLI.

Nothing else: no other credential, and no access to anything but your own project.

## The skills

| Skill | Say | What it does |
|---|---|---|
| [`motir-run`](plugins/motir/skills/motir-run/SKILL.md) | `motir run` · `motir run <key>` · `motir next` | Closes out merged work, claims the card, builds it on its own branch, opens ONE pull request linked to the card, moves it to Implemented and publishes How to test. A card that cannot be built as written is handed to Motir's planner with the correction, not built. |
| [`motir-log-bug`](plugins/motir/skills/motir-log-bug/SKILL.md) | `motir log bug <what is wrong>` | Root-causes the defect first, looks for the card someone already filed, then files ONE bug — under the story it blocks, or in the project's `Bugs` folder — linked to the card it was found on. |
| [`motir-fix`](plugins/motir/skills/motir-fix/SKILL.md) | `motir fix <KEY>` | Repairs ONE card's red pull requests after the run that opened them has ended — failing checks, a merge-queue ejection, or an acceptance video sent back with Re-run. Claims the repair so nobody pushes over it, fixes on each pull request's OWN branch (never a new one), up to five attempts, re-records the acceptance video once CI is green and gets it re-published — by CI where the repository's lane publishes, over MCP otherwise — and closes the repair with how it ended. Never moves the card's status or merges. Not `motir fix bugs` — that is `motir-fix-bugs`, the row below. |
| [`motir-continue`](plugins/motir/skills/motir-continue/SKILL.md) | `motir continue <KEY>` | Carries on ONE card whose run DIED — a laptop closed, a sandbox lost, a process killed — on the branch that run left. Claims the continue so nobody else works the same branch, checks out the dead run's OWN branch in every repository the card spans (never a new one, never resetting a worktree), reads the CONTINUE prompt, keeps the continue alive, and delivers exactly as `motir-run` does: one pull request per repository, Implemented, How to test, and the acceptance receipt published by CI where the repository's lane does it, over MCP otherwise. Not a card whose pull request is open — that is `motir-fix`. |
| [`motir-fix-bugs`](plugins/motir/skills/motir-fix-bugs/SKILL.md) | `motir fix bugs` · `motir fix bugs <limit>` | Works through the project's `Bugs` folder one bug at a time, oldest first. Each bug gets exactly one outcome: ONE pull request fixing only that bug, a `blocked_by` edge to the card it genuinely waits on, or a comment with the evidence when it is already fixed, cannot be reproduced or needs a person. Ends by itself and reports every bug. |
| [`motir-guide`](plugins/motir/skills/motir-guide/SKILL.md) | `motir guide <key>` · `motir guide` | Walks you through a human card — `executor: human`, whatever its type — one step at a time: claims it, gives ONE step with its notes and the command to copy, checks what it can with read-only means (`dig`, a URL, a CLI `status`) before ticking the step on the card, resumes where an interrupted walk stopped, and closes the card to Done (or leaves it to its pull request's merge) with a summary of what was done and checked. A card with no steps gets proposed steps, written to the card only with your OK. It corrects a wrong or misplaced unticked step, or the card's text, on your yes, and re-plans only when the card's target is wrong. |
| [`motir-mark`](plugins/motir/skills/motir-mark/SKILL.md) | `motir mark <key> done` | Closes a card no pull request can close (a manual card: an account, a secret, a setting), walking its status to Done with a comment. A card that has a pull request is closed by its merge, and the skill says so instead. |
| [`motir-review`](plugins/motir/skills/motir-review/SKILL.md) | `motir review <KEY>` · `motir review <PR URL>` | The interactive review you run with your own agent. Records itself as a run in Motir, so the card reads *Reviewing* on the Workbench until its verdict is in. Checks every acceptance criterion of the card and of every card under it, and every promised result or contract no criterion covers, against the code (met, not met or cannot tell, each with evidence), runs a verified correctness pass that also judges the change against each repository's coding convention, and submits ONE verdict per run target to Motir. A defect the verdict cannot carry — in code the pull requests did not touch, or one that belongs to another card — is logged as a bug the way `motir log bug` files one, and named in the verdict. A pull request URL is resolved to its cards first; one that delivers no card is reported and nothing is reviewed. It never approves, merges, pushes or posts — Motir's bot posts the verdict, and a person still approves the merge. |

## Install in any other agent

The guide with every agent's steps will live at <https://motir.co/docs/skills>. Until then, copy the
skill folders you want (`plugins/motir/skills/<name>/`) into the directory your agent loads skills from (for example
a project's `.claude/skills/` or `.agents/skills/`), each folder keeping its `SKILL.md` and
`SYNC.json` together (a public-only skill such as `motir-review` has no `SYNC.json`; its folder is just
its `SKILL.md`), and connect the MCP with a token as described under *What you need first*.

## Contributing

Each skill is ONE copy with TWO modes, and every new skill follows the same shape — unless it is
declared public-only (below).

### Layout — the plugin is a folder of its own

```text
.claude-plugin/marketplace.json   the marketplace: offers `motir` from ./plugins/motir
plugins/motir/                    THE PLUGIN — exactly what Claude Code installs
  .claude-plugin/plugin.json        its manifest (version, skills, the `motir` MCP server, listing fields)
  .claude-plugin/icon.png           the listing icon
  skills/<name>/SKILL.md, SYNC.json the eight skills (a public-only one has no SYNC.json)
  README.md, LICENSE
scripts/                          this repository's tooling: the validator, its tests, the install transcript
```

Claude's plugin directory scans everything inside the plugin folder as code a user may run, and holds
a plugin for review over what it finds there, tests included. So nothing goes into `plugins/motir/`
except what a user runs: `scripts/validate.py` fails on any other file there.

From an organization that is not Verified, the directory also refuses any file that is not Markdown,
text, JSON, YAML or a PNG, JPEG, GIF, WebP or ICO image, any file starting with `#!`, any package
manager configuration file, and any `SKILL.md` frontmatter key but `name` and `description`
(MOTIR-11095 — it refused 0.10.0 for a shell runner and a frontmatter key of our own). The validator
holds the plugin to the same rules, so a script or a new frontmatter key fails here first.

### The two-mode `SKILL.md`

1. **Frontmatter** — `name` equal to the folder name, and a `description` carrying the phrases a user
   says to trigger it (at most 1024 characters). Nothing else: the directory refuses any other key.
2. **`## Runbook mode`** — Motir's own team keeps the full procedures in a private runbook
   (`motir-meta`). The section opens with the lookup block every skill shares: `$MOTIR_META`, else a
   `motir-meta` checkout at or above the working directory. When it finds one, the skill routes into
   the runbook's files — freshen `origin/main`, read the named `prompts/…` files in order — and
   **ignores everything below**, so the runbook stays the only home of the rules for that team.
3. **`## Standalone mode`** — for everyone else: a short procedure that talks to Motir **only through
   MCP tools** a default project token holds (plus `git` / `gh`), named exactly as the server names
   them. It opens by naming the runbook sections it condenses.

A standalone procedure is a **condensation, not a port**: it keeps every rule whose absence breaks the
workflow and leaves the team-specific history behind. Repository-specific rules (architecture, test
commands) belong to the target repository's own `CLAUDE.md` / `AGENTS.md`, not here.

### `SYNC.json` — what each procedure was written against

Every skill carries `plugins/motir/skills/<name>/SYNC.json`, one entry per runbook section its standalone procedure
condenses:

```json
[{ "corpusPath": "prompts/log-bug.md", "heading": "Procedure", "sha256": "<64 hex>" }]
```

The hash is of that section's text on the runbook's `origin/main` when the procedure was last brought
up to date. **`scripts/section-hash.py` is the single definition of "a section's text"** — a heading
and everything up to the next heading of the same or a higher level, fenced code excluded, trailing
whitespace ignored — and both this repository and the runbook use it:

```sh
python3 scripts/section-hash.py --verify <runbook-checkout> plugins/motir/skills/*/SYNC.json   # does each still match?
python3 scripts/section-hash.py --update <runbook-checkout> plugins/motir/skills/<name>/SYNC.json
```

Run `--update` only after re-reading the drifted sections and bringing the procedure up to date: the
hash says what the procedure was written against, not merely what exists today. The runbook side
checks these hashes against its own `origin/main` and fails when a condensed section moves.

### A public-only skill

A skill with **no runbook counterpart** in `motir-meta` is declared by adding its folder name to
`PUBLIC_ONLY_SKILLS` in `scripts/validate.py` — in the repository, not in the skill's frontmatter, which
the directory holds to `name` and `description`. It is then ONE
standalone procedure: it has no `## Runbook mode` and no `## Standalone mode` heading, and no
`SYNC.json`, because there is no runbook section it condenses. Those two requirements are the only ones
it skips — the frontmatter, the `name` equal to the folder, the description limit, the manifest entry,
the bundle and every other check still apply.

`motir-review` is the first: Motir keeps no runbook protocol for reviewing, so the public procedure is
the only copy of the rules, and the hosted review states the same checklist, verdict rule and bug rule.

### Checks

```sh
python3 scripts/validate.py          # skills, SYNC.json, secrets, manifests, the MCP entry,
                                     # the directory's shape and policy, the README's CLI npm pin,
                                     # the listing's icon, privacy and terms URLs, no credential-named
                                     # variables or functions, and nothing in the plugin but what ships
python3 scripts/test_validate.py     # validate.py's checks, each against a planted defect
python3 scripts/test_integration.py  # the seams between them, against npm and Claude Code
python3 scripts/test_section_hash.py # the section definition
claude plugin validate . --strict              # Claude Code accepts the marketplace, warnings included
claude plugin validate plugins/motir --strict  # ... and the plugin
sh scripts/install-e2e.sh            # a clean Claude Code installs the plugin (writes install-transcript.txt)
```

The `validate` workflow runs all of them on every push and pull request, the tests under `coverage`
with a 90% line-and-branch floor on `scripts/validate.py`. A new skill is added to
`plugins/motir/.claude-plugin/plugin.json`'s `skills` list in the same pull request — the validator refuses a
folder the manifest does not list.

### Releasing

`main` is protected: every change is a reviewed pull request. A release is cut from what has merged:

1. A pull request bumps `version` in `plugins/motir/.claude-plugin/plugin.json` (semantic versioning — a new skill
   is a minor bump, a procedure fix a patch) and merges.
2. Tag that merge commit `v<version>` and push the tag.
3. Publish a GitHub release from the tag, listing the skills it carries and what changed.
4. Install from the tag as a consumer would, and check the skills load.

## Licence

[MIT](LICENSE) — © moooon B.V.
