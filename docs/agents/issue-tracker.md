# Issue tracker: GitHub

Issues and specs for this repo live as GitHub issues on `EnricoVergolinoGnani/gradys-sim-nextgen-zenoh`. Use the `gh` CLI for all operations.

## Conventions

- **Create an issue**: `gh issue create --repo EnricoVergolinoGnani/gradys-sim-nextgen-zenoh --title "..." --body "..."`. Use a heredoc for multi-line bodies.
- **Read an issue**: `gh issue view --repo EnricoVergolinoGnani/gradys-sim-nextgen-zenoh <number> --json number,title,body,labels,comments`.
- **List issues**: `gh issue list --repo EnricoVergolinoGnani/gradys-sim-nextgen-zenoh --state open --json number,title,body,labels,comments --jq '[.[] | {number, title, body, labels: [.labels[].name], comments: [.comments[].body]}]'` with appropriate `--label` and `--state` filters.
- **Make an issue a sub-issue of a parent**: `gh issue create --repo EnricoVergolinoGnani/gradys-sim-nextgen-zenoh --parent <parent> ...`, or `gh issue edit --repo EnricoVergolinoGnani/gradys-sim-nextgen-zenoh <parent> --add-sub-issue <child>` afterwards (`gh` 2.94+). Older `gh`: `gh api --method POST repos/EnricoVergolinoGnani/gradys-sim-nextgen-zenoh/issues/<parent>/sub_issues -F sub_issue_id=<child-db-id>` (database id, as in **Blocking** below). Without sub-issues, put `Part of #<parent>` at the top of the child body.
- **Comment on an issue**: `gh issue comment --repo EnricoVergolinoGnani/gradys-sim-nextgen-zenoh <number> --body "..."`
- **Apply / remove labels**: `gh issue edit --repo EnricoVergolinoGnani/gradys-sim-nextgen-zenoh <number> --add-label "..."` / `--remove-label "..."`
- **Close**: `gh issue close --repo EnricoVergolinoGnani/gradys-sim-nextgen-zenoh <number> --comment "..."`

**Always target `EnricoVergolinoGnani/gradys-sim-nextgen-zenoh`** (the `origin` fork). This clone also has an `upstream` remote (`Project-GrADyS/gradys-sim-nextgen`) and no `gh` default repo, so pass `--repo EnricoVergolinoGnani/gradys-sim-nextgen-zenoh` to every `gh issue` / `gh pr` / `gh label` command. Never file issues upstream.

## Pull requests as a triage surface

**PRs as a request surface: no.** _(Set to `yes` if this repo treats external PRs as feature requests; `/triage` reads this flag.)_

When set to `yes`, PRs run through the same labels and states as issues, using the `gh pr` equivalents:

- **Read a PR**: `gh pr view <number> --comments` and `gh pr diff <number>` for the diff.
- **List external PRs for triage**: `gh api --paginate 'repos/EnricoVergolinoGnani/gradys-sim-nextgen-zenoh/pulls?state=open' --jq '.[] | select(.author_association | IN("OWNER","MEMBER","COLLABORATOR") | not) | {number, title, author: .user.login, author_association, labels: [.labels[].name]}'`.
- **Comment / label / close**: `gh pr comment`, `gh pr edit --add-label`/`--remove-label`, `gh pr close`.

GitHub shares one number space across issues and PRs, so a bare `#42` may be either: resolve with `gh pr view 42` and fall back to `gh issue view --repo EnricoVergolinoGnani/gradys-sim-nextgen-zenoh 42`.

## When a skill says "publish to the issue tracker"

Create a GitHub issue.

## When a skill says "fetch the relevant ticket"

Read it as in **Read an issue** above.

## Wayfinding operations

Used by `/wayfinder`. The **map** is a single issue with **child** issues as tickets.

- **Map**: a single issue labelled `wayfinder:map`, holding the Notes / Decisions-so-far / Fog body. `gh issue create --repo EnricoVergolinoGnani/gradys-sim-nextgen-zenoh --label wayfinder:map`.
- **Child ticket**: an issue linked to the map as a GitHub sub-issue (see **Make an issue a sub-issue of a parent**). Where sub-issues aren't enabled, add the child to a task list in the map body and put `Part of #<map>` at the top of the child body. Labels: `wayfinder:<type>` (`research`/`prototype`/`grilling`/`task`). Once claimed, the ticket is assigned to the driving dev.
- **Blocking**: GitHub's **native issue dependencies**, the canonical, UI-visible representation. Add an edge with `gh api --method POST repos/EnricoVergolinoGnani/gradys-sim-nextgen-zenoh/issues/<child>/dependencies/blocked_by -F issue_id=<blocker-db-id>`, where `<blocker-db-id>` is the blocker's numeric **database id** (`gh api repos/EnricoVergolinoGnani/gradys-sim-nextgen-zenoh/issues/<n> --jq .id`, _not_ the `#number` or `node_id`). GitHub reports `issue_dependencies_summary.blocked_by` (open blockers only, the live gate). Where dependencies aren't available, fall back to a `Blocked by: #<n>, #<n>` line at the top of the child body. A ticket is unblocked when every blocker is closed.
- **Frontier query**: list the map's open children (`gh issue list --repo EnricoVergolinoGnani/gradys-sim-nextgen-zenoh --state open`, scoped to the map's sub-issues / task list), drop any with an open blocker (`issue_dependencies_summary.blocked_by > 0`, or an open issue in the `Blocked by` line) or an assignee; first in map order wins.
- **Claim**: `gh issue edit --repo EnricoVergolinoGnani/gradys-sim-nextgen-zenoh <n> --add-assignee @me`, the session's first write.
- **Resolve**: `gh issue comment --repo EnricoVergolinoGnani/gradys-sim-nextgen-zenoh <n> --body "<answer>"`, then `gh issue close --repo EnricoVergolinoGnani/gradys-sim-nextgen-zenoh <n>`, then append a context pointer (gist + link) to the map's Decisions-so-far.
