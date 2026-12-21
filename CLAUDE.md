@AGENTS.md

@~/dev/context/tylermartins.md

@~/dev/context/style.md

@~/dev/context/writing-style.md

@~/dev/context/tylermartins-progress.md

## Task documentation

Every task done in this repo gets a task doc in `docs/task-history/`,
following `docs/task-history/TEMPLATE.md` — written as part of finishing
the task, not as an afterthought. If Tyler provides a written spec for the
task, it goes in `docs/specs/` first; not every task starts with one, but
every task ends with a `docs/task-history/` entry regardless. See
`docs/README.md` for the full split.

## HQ check-in
At the start of a session, read hq's org.yaml (gh api repos/tmartins14/hq/contents/org.yaml --jq .content | base64 -d). If the ask belongs in a different repo or line of business, say so and offer a handoff: where to go, why, and a ready prompt. If the work drifts into another line later, flag it once. End by offering "file it": the outcome goes back to hq (decisions to office-of-ceo/decisions/, pain and ideas to the Notion Inbox). /hq does all of this. If a repo is tagged personal, it is outside HQ: skip this rule.
