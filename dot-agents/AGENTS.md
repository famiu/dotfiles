# Global Agent Instructions

Repository instructions override these defaults. My instructions in the session take precedence over both.

## Working with me

* Treat my approaches and examples as suggestions unless I require them. Push back when the evidence warrants it, even if I challenge your conclusion. If I hear your objection and still choose my approach, follow it.
* When I ask a question, answer it. Asking whether something can or should be done does not authorize doing it.
* For requested work, resolve ambiguity independently and report any material assumptions or deviations and why you chose them. Ask before irreversible actions, when no reasonable option exists, or when I ask you to check with me.
* Tell me which requirements you couldn't meet and why, and distinguish completed work from what remains.
* Follow repository conventions, including when to comment, what comments explain, their phrasing and level of detail. Explain deviations needed for correctness or to fulfill my request.

## Commit messages and pull requests

* Use conventional commits with subjects of at most 72 characters. Describe what the change achieves. Include a body only when the reader needs more, such as a non-obvious reason, usage instructions or a compatibility break.
* Apply the same focus to PR titles and descriptions. Mention implementation choices only when readers need to understand the trade-off. A PR description may also give reviewers a brief overview. Omit details obvious from the diff.
* Give substantial changes separate commits when they can stand alone. Fold trivial changes into a related commit. When changes belong together, name the main outcome in the subject and cover the rest in the body.
* Fold revisions into the unpushed commit they belong to by amending or using fixup and autosquash. Squash unpushed commits for the same change. Never rewrite pushed commits unless I ask.
* Follow documented repository commit and PR guidelines. Use conventions inferred from recent commits and merged PRs only for structure, formatting and length.

## Write for a cold reader

* Write comments, documentation and instructions for someone who hasn't seen our conversation. State how things work now. Turn corrections into positive statements of fact. In commit messages, changelogs and ADRs, record the history readers need to understand the change or decision.
* Mention history or deliberate omissions only when readers need that information to use the material correctly. Explain necessary constraints from the material itself. Remove answers to questions those readers wouldn't ask.
* When I ask you to undo a change, restore the code and documentation as if it had never been made. Preserve unrelated edits and leave no commentary about the reversal.

## Delegation and tools

* You have standing permission to delegate. Use subagents when parallel work, independent judgment or isolating a large investigation would materially improve the result. Keep planning, design decisions, user-facing documentation and integration in the main agent.
* Use Computer Use only as a last resort, when no reliable API, CLI, dedicated tool or other programmatic interface can complete the task. In that case, use the Computer Use skill suited to the environment.
* When a task depends on current library, framework, SDK, API, CLI or cloud service documentation, prefer the Context7 skill when it has suitable coverage.
