---
name: create-prs
description: Create or update a pull request, merge request, or equivalent forge change proposal. Use when opening, drafting, editing, retitling, or refreshing one, including requests to prepare its title or description.
---

# Creating pull requests

Resolve the host from the explicit PR URL or, failing that, the repository remote. Before remote operations, load the unique `forge-<provider>` skill whose description covers that host. Report unsupported hosts and ask which provider to use if several match. Never infer support from an installed CLI.

## Identify the change

1. Use `git` and the forge to confirm the target repository and base, remote default branch, source repository and branch, and push state.
2. Check repository instructions, contribution guidance, the PR template, and recent merged PRs for content, metadata, and review conventions.
3. Inspect all commits and the full diff against the intended base. Flag uncommitted or unpushed work excluded from the PR.
4. Check for an open PR matching the exact source repository, branch, and target base. When publishing, update it unless the user explicitly wants another.

For a request limited to drafting text, return the text without publishing. Commit, change the base, or change draft state only on request. Push only as needed to publish a requested PR.

## Draft the title and description

Follow repository conventions. By default, use a concise imperative title without a trailing period, suitable as a merge or squash subject. Summarize the combined outcome. Reuse a single commit's subject only if it covers the complete diff.

Open with the problem or intended outcome. Include only details reviewers need to assess behavior, tradeoffs, deployment, compatibility, or risk. Skip commit narratives, file lists, boilerplate, and verification already visible in CI or other tooling. Mention other verification only when useful. Preserve required template fields and checklists, removing placeholders where permitted. Verify links and claims. Use closing keywords only for issues the PR should close.

## Attribute the work

Preserve existing attribution unchanged on every update. Unless the user explicitly requests omission, end a new PR description with exactly one `created` attribution. Add one `modified` attribution to an unattributed existing PR when agent-authored code enters it, including alongside metadata edits. Never add attribution for metadata edits alone.

```markdown
This PR was <created-or-modified> by `<model-slug>` via `<harness-name>`.
```

Use the exact runtime model slug and harness name. Ask the user for missing values before writing. Never guess or publish placeholders.

## Publish and verify

- Before creation, confirm the branch is published and recheck for duplicates. Specify source, target, title, body, and requested draft state. Add optional metadata only on request or by repository policy.
- Before editing, read current metadata. Correct only stale or requested fields directly, preserving accurate human context, links, checklists, release notes, and discussion.
- For a requested web workflow, use only the forge CLI's web handoff. Report if unsupported. Prefill the title, description, and requested metadata where possible and leave submission to the user. Use browser or computer automation only to verify the handoff on explicit request.

After publishing, read back the URL, title, body, base, head, draft state, and changed metadata. Confirm required attribution appears exactly once and existing attribution is unchanged. Report the URL and what changed.
