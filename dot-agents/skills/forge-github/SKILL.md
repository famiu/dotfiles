---
name: forge-github
description: Forge provider for github.com and GitHub Enterprise hosts. Use for GitHub operations in create-prs, review-prs and shepherd-prs via native tools or gh.
slash: false
---

# GitHub forge provider

Execute GitHub operations for `create-prs`, `review-prs`, and `shepherd-prs`. Return authoritative state and operation results. The calling workflow owns content, judgment, readiness, lifecycle, and merge decisions.

Use the harness's native GitHub tools or `gh` for remote operations and `git` for local state. Do not use the website when these tools suffice.

## Resolve the target

Resolve the host, owner, repository, URL, default branch, viewer permission, and PR templates. For an existing PR, resolve its number, URL, base branch and SHA, head repository, head branch, and head SHA.

Target the resolved host and repository explicitly on every operation. With `gh`, pass `-R <repo>` to every `pr` and `run` command and `--hostname <host>` to every `api` call. Use `<host>/<owner>/<repository>` for `<repo>`.

Resolve the authenticated login on that host through the tool performing the operation (`GET /user` for REST). Never infer it from the PR author. Use the raw login for filtering, return `@<login>` as the forge identity, and supply unescaped maintainer mentions as `@<login>` or `@<organization>/<team-slug>`.

## Read authoritative state

Read the PR's title, body, author, state, draft flag, merge and update timestamps, labels, assignees, milestone, projects, maintainer edit permission, review decision and requests, mergeability, merge state, and diff. Use the REST compare result for `<base-sha>...<head-sha>` to determine status, commits ahead and behind, and merge base.

Paginate each collection separately. Use REST for PR commits, issue comments, reviews, inline review comments, and the head SHA's check runs and commit statuses. Treat `statusCheckRollup` as a summary. Use REST for discussion bodies, timestamps, review state, and reply linkage.

Read GraphQL `reviewThreads` for each thread's ID, `isResolved`, and first comment ID. Follow a REST inline comment's `in_reply_to_id` to the root and match its `node_id` to the first comment ID.

## Create and update PRs

Return `pullRequestTemplates` and the ten most recent merged PRs' numbers, titles, bodies, labels, review requests, and merge dates to the caller.

Before creation, query open PRs on the target with `head=<source-owner>:<source-branch>` and the selected base. Verify `head.repo.full_name` and `head.ref` against the selected source before treating a result as a match.

For a fork, verify the source owner, repository name, parent, viewer permission, and local remote URL before publishing the branch. Reuse only the selected fork of the target with a remote pointing to it. Otherwise create that fork or correct the remote and verify again. Use `--org` only for a caller-selected organization fork.

Specify the target, base, head, title, and body explicitly. Mark the PR as a draft only when requested. Pass multiline Markdown to `gh` through a temporary file.

- With `gh pr create`, use `--head <source-branch>` for the same repository or `--head <source-owner>:<source-branch>` for a user fork.
- For an organization-owned fork, use REST `POST /repos/<target-owner>/<target-repository>/pulls` with `head=<source-owner>:<source-branch>`. The CLI's `--head` cannot select that fork. Include `head_repo=<source-repository>` when the same organization owns both distinct repositories.

Read current metadata before editing. Change only the title, body, labels, assignees, reviewers, milestone, or projects selected by the caller. Set `maintainer_can_modify` via REST PATCH when requested.

## Discussion and review operations

For `gh api` examples of thread lookup, resolution, and review submission, see [Review API examples](references/reviews.md).

Reply inline using the root comment's REST ID at `pulls/<pr>/comments/<root-comment-id>/replies`. Use a top-level PR comment for discussion outside inline threads. Resolve threads by GraphQL node ID with `resolveReviewThread` and verify the returned ID and `isResolved`.

Submit one review to `pulls/<pr>/reviews` with the pinned head SHA as `commit_id`, the attributed body, and any attributed inline comments. Always supply an `event` to avoid a pending review. Use `COMMENT` unless the caller directs `REQUEST_CHANGES` or `APPROVE`. GitHub forbids approving or requesting changes on the authenticated user's own PR. Use a comment review or top-level comment in that case.

Before submission, verify each inline comment's `path`, `line`, and `side` against a fresh diff at the pinned SHA. Use `RIGHT` for added or context lines and `LEFT` for deletions. For multiline findings, add `start_line` and `start_side`, require `start_line < line`, and check both sides against the diff. Put unmappable findings in the review body.

Read back the submitted review and its comments by review ID. Verify the review's `commit_id`, state, body, and URL and every inline comment's body, target, attribution, ID, and URL.

Request or re-request review from users or teams and mark PRs ready or draft as directed by the caller.

Before rerunning failed jobs, match the run's `headSha` and workflow or check name, then inspect the failed logs. Rerun only failed jobs.

After every write, read back the changed object and return its durable ID or resulting state. For PR creation or update, return the verified URL and changed metadata. If the outcome is uncertain, fetch before retrying.

## Blocking watcher

Use this watcher only when the environment provides no tool that monitors PRs. Resolve this skill's absolute directory as `<skill-dir>`, then invoke its watcher.

```bash
<skill-dir>/scripts/watch-pr.sh checkpoint \
  --repo <repo> --pr <number> --checkpoint <watcher-checkpoint>

<skill-dir>/scripts/watch-pr.sh watch \
  --repo <repo> --pr <number> --checkpoint <watcher-checkpoint> --interval 12
```

The watcher checkpoint is a compact GitHub projection, separate from the workflow's activity checkpoint. `watch` requires an existing readable checkpoint. Run `checkpoint` before the authoritative refresh.

The watcher requires Bash, `gh`, `jq`, and the standard commands it validates at startup, including a `timeout` implementation supporting `--signal` and `--kill-after`.

Run `watch` as one foreground blocking tool call with no tool timeout. Do not detach it. Empty polls produce no output and do not return control to the agent.

By default, polls run every 12 seconds, each GraphQL request receives `TERM` after 30 seconds and `KILL` five seconds later, and temporary failures retry with exponential backoff for up to ten minutes. Override these with `--interval`, `SHEPHERD_PR_REQUEST_TIMEOUT`, and `SHEPHERD_PR_MAX_FAILURE_SECONDS`.

The watcher emits one JSON event with reason `changed`, `terminal`, or `attention`. Treat each event as a wakeup hint and refresh authoritative state before acting. The bounded detector samples recent reviews, threads, and checks, uses PR `updatedAt` as fallback coverage, and suppresses successful individual check transitions while aggregate checks remain pending. Interrupting the tool call terminates the watcher and its child `gh` process.

## Provider boundary

This provider does not judge feedback, choose code changes or review verdicts, decide when review is useful, or determine substantive thread resolution or readiness. It does not merge, close, or delete branches unless the calling workflow has explicit user authorization consistent with its policy.
