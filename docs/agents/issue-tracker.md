# Issue tracker: GitHub

Issues and specs for this repo live as GitHub issues. Use the `gh` CLI for all operations.

## Conventions

- **Create an issue**: `gh issue create --title "..." --body "..."`. Use a heredoc for multi-line bodies.
- **Read an issue**: `gh issue view <number> --json number,title,body,labels,comments`.
- **List issues**: `gh issue list --state open --json number,title,body,labels,comments --jq '[.[] | {number, title, body, labels: [.labels[].name], comments: [.comments[].body]}]'` with appropriate `--label` and `--state` filters.
- **Make an issue a sub-issue of a parent**: `gh issue create --parent <parent> ...`, or `gh issue edit <parent> --add-sub-issue <child>` afterwards (`gh` 2.94+). Older `gh`: `gh api --method POST repos/<owner>/<repo>/issues/<parent>/sub_issues -F sub_issue_id=<child-db-id>` (database id, as in **Blocking** below). Without sub-issues, put `Part of #<parent>` at the top of the child body.
- **Blocking**: GitHub's **native issue dependencies**, the canonical, UI-visible representation. Add an edge with `gh issue create --blocked-by <n>,<n> ...` or `gh issue edit <child> --add-blocked-by <blocker>` (`gh` 2.94+). Older `gh`: `gh api --method POST repos/<owner>/<repo>/issues/<child>/dependencies/blocked_by -F issue_id=<blocker-db-id>`, where `<blocker-db-id>` is the blocker's numeric **database id** (`gh api repos/<owner>/<repo>/issues/<n> --jq .id`, _not_ the `#number` or `node_id`). Where dependencies aren't available, fall back to a `Blocked by: #<n>, #<n>` line at the top of the child body. A ticket is unblocked when every blocker is closed.
- **Count open blockers**: `gh api repos/<owner>/<repo>/issues/<n> --jq .issue_dependencies_summary.blocked_by` (open blockers only; 0 means startable). `gh issue view <n> --json blockedBy` also lists closed blockers, so filter it: `--jq '[.blockedBy.nodes[] | select(.state == "OPEN")] | length'`.
- **Comment on an issue**: `gh issue comment <number> --body "..."`
- **Apply / remove labels**: `gh issue edit <number> --add-label "..."` / `--remove-label "..."`
- **Close**: post the explanation with `gh issue comment <number> --body "..."`, then `gh issue close <number>`. On an already-closed issue, `gh issue close --comment` drops the comment and still exits 0.

Infer the repo from `git remote -v`; `gh` does this automatically when run inside a clone.

File issues only into the user's own repo. Never file into `mattpocock/skills` (the repo these skills come from) unless the user owns it. In a fork, `gh` can default to the upstream parent, so before the first `gh issue create` of a session, check the target with `gh repo view --json nameWithOwner` and confirm it with the user if it is not their repo.

## GitHub MCP server equivalents

Agents without a shell can use the [GitHub MCP server](https://github.com/github/github-mcp-server) instead of `gh`. Every tool takes `owner: "zoldt"`, `repo: "bucket"`.

| `gh` operation | MCP tool |
| --- | --- |
| Create an issue | `issue_write` with `method: "create"`, `title`, `body` (plus `labels`, `parent_issue_number` as needed) |
| Read an issue | `issue_read` with `method: "get"`; `method: "get_comments"` for comments, `"get_labels"` for labels |
| List issues | `list_issues` (filter with `state`, `labels`); `search_issues` for free-text search |
| Make an issue a sub-issue | at create time, `issue_write` with `parent_issue_number`; afterwards, `sub_issue_write` with `method: "add"`, the parent's `issue_number`, and `sub_issue_id` (the child's database `id` from `issue_read`, _not_ its number) |
| List sub-issues / parent | `issue_read` with `method: "get_sub_issues"` / `"get_parent"` |
| Blocking: add or remove an edge | `issue_dependency_write` with `method: "add"` or `"remove"`, `type: "blocked_by"`, `issue_number: <child>`, `related_issue_number: <blocker>` |
| Blocking: read edges | `issue_dependency_read` with `method: "get_blocked_by"` (or `"get_blocking"`); a ticket is startable when every listed blocker is closed |
| Comment on an issue | `add_issue_comment` with `issue_number`, `body` |
| Apply / remove labels | `issue_write` with `method: "update"` and `labels`. This **replaces** the whole set, so read the current labels first (`issue_read` `get_labels`) and pass the full new list |
| Close | `add_issue_comment` with the explanation, then `issue_write` with `method: "update"`, `state: "closed"`, `state_reason: "completed"` (or `"not_planned"`, or `"duplicate"` with `duplicate_of`) |
| Create a missing label | `label_write` with `method: "create"`, `name`, `color` (hex without `#`) |

The `issue_dependency_*` tools are behind the server's `issue_dependencies` feature flag. Turn it on by starting a local server with `--features=issue_dependencies` (or `GITHUB_FEATURES=issue_dependencies`), or by using insiders mode. Without the flag, fall back to the `Blocked by: #<n>` body line described under **Blocking**.

For pull requests: `pull_request_read` (`method: "get"`, `"get_diff"` or `"get_comments"`), `list_pull_requests`, `add_issue_comment` for comments, `issue_write` (`method: "update"`, `labels`) for labels, and `update_pull_request` with `state: "closed"` to close.

For the **Frontier query** under Wayfinding operations: call `issue_read` with `method: "get_sub_issues"` on the map, keep open sub-issues with no assignees, and drop any whose `issue_dependency_read` `get_blocked_by` result lists an open issue. **Claim** is `issue_write` with `method: "update"` and `assignees`.

## Pull requests as a triage surface

**PRs as a request surface: no.** _(Set to `yes` if this repo treats external PRs as feature requests; `/triage` reads this flag.)_

When set to `yes`, PRs run through the same labels and states as issues, using the `gh pr` equivalents:

- **Read a PR**: `gh pr view <number>`, then `gh pr view <number> --comments` (off a TTY, `--comments` prints only the comments, not the body), and `gh pr diff <number>` for the diff.
- **List external PRs for triage**: `gh api --paginate 'repos/{owner}/{repo}/pulls?state=open' --jq '.[] | select(.author_association | IN("OWNER","MEMBER","COLLABORATOR") | not) | {number, title, author: .user.login, author_association, labels: [.labels[].name]}'`.
- **Comment / label / close**: `gh pr comment`, `gh pr edit --add-label`/`--remove-label`, `gh pr close`.

GitHub shares one number space across issues and PRs, so a bare `#42` may be either: resolve with `gh pr view 42` and fall back to `gh issue view 42`.

## When a skill says "publish to the issue tracker"

Create a GitHub issue.

## When a skill says "fetch the relevant ticket"

Read it as in **Read an issue** above.

## Wayfinding operations

Used by `/wayfinder`. The **map** is a single issue with **child** issues as tickets.

- **Map**: a single issue labelled `wayfinder:map`, holding the Notes / Decisions-so-far / Fog body. `gh issue create --label wayfinder:map`.
- **Child ticket**: an issue linked to the map as a GitHub sub-issue (see **Make an issue a sub-issue of a parent**). Where sub-issues aren't enabled, add the child to a task list in the map body and put `Part of #<map>` at the top of the child body. Labels: `wayfinder:<type>` (`research`/`prototype`/`grilling`/`task`). Once claimed, the ticket is assigned to the driving dev.
- **Blocking**: see **Blocking** under Conventions.
- **Frontier query**: list the map's open sub-issues with no assignee and no open blocker, in map order; the first wins. `gh api --paginate repos/{owner}/{repo}/issues/<map>/sub_issues --jq '.[] | select(.state == "open" and (.assignees | length) == 0 and .issue_dependencies_summary.blocked_by == 0) | "#\(.number) \(.title)"'`. Without sub-issues, read the children from the map's task list instead, and drop any with an assignee or an open issue in its `Blocked by` line.
- **Claim**: `gh issue edit <n> --add-assignee @me`, the session's first write.
- **Resolve**: `gh issue comment <n> --body "<answer>"`, then `gh issue close <n>`, then append a context pointer (gist + link) to the map's Decisions-so-far.
