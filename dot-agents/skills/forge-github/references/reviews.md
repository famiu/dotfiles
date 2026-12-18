# Review API examples

Use the verified host, target repository owner and name, and PR number for these commands. The calling workflow determines which writes are authorized.

## Find review threads

```bash
gh api --hostname "$host" graphql --paginate \
  -F owner="$owner" -F name="$repository" -F number="$pr" \
  -f query='query($owner: String!, $name: String!, $number: Int!, $endCursor: String) {
    repository(owner: $owner, name: $name) {
      pullRequest(number: $number) {
        reviewThreads(first: 100, after: $endCursor) {
          nodes { id isResolved comments(first: 1) { nodes { id } } }
          pageInfo { hasNextPage endCursor }
        }
      }
    }
  }'
```

Match the root REST comment's `node_id` to the first comment ID in a thread.

## Resolve a thread

Use the thread's GraphQL ID and verify the returned ID and resolution state.

```bash
gh api --hostname "$host" graphql \
  -F thread="$thread_id" \
  -f query='mutation($thread: ID!) {
    resolveReviewThread(input: {threadId: $thread}) {
      thread { id isResolved }
    }
  }'
```

## Submit a review

Build the JSON file at `$review_request` with the pinned head SHA, selected verdict and attributed text. Replace the sample location with a verified diff location. Omit `comments` for a body-only review.

```json
{
  "commit_id": "<head-sha>",
  "body": "<attributed-review-body>",
  "event": "COMMENT",
  "comments": [
    {
      "path": "<path>",
      "line": 42,
      "side": "RIGHT",
      "body": "<attributed-inline-body>"
    }
  ]
}
```

```bash
gh api --hostname "$host" --method POST \
  "repos/$owner/$repository/pulls/$pr/reviews" \
  --input "$review_request"
```

Read back the review and its inline comments using the returned review ID.

```text
repos/<owner>/<repository>/pulls/<pr>/reviews/<review-id>
repos/<owner>/<repository>/pulls/<pr>/reviews/<review-id>/comments
```
