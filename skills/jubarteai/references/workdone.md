# The workdone protocol

Workdone entries are how the fleet maintains continuity across sessions. They're the primary mechanism for picking up an in-flight branch, resolving merge conflicts, and avoiding duplicate work. Treat them with the same priority as `echo-current-task`. For a fast pre-check against a specific contested path/resource, `claim`/`release` is cheaper than a workdone search — workdone remains the deep-context handoff for picking up in-flight work. Workdone entries are also never flagged `needs_verification` — a work log records what happened, not a claim that can go stale.

**At session start — before touching code.** Once you have an `agent_id` and have called `echo-current-task`, run a workdone search scoped to the current task:

```bash
jubarteai search-knowledge --agent <id> --kind workdone \
  --branches <current-branch> --branches main \
  --repositories <current-repo> \
  --refs <ticket-id>   # when applicable
```

If results come back, fetch each promising one with `jubarteai get-knowledge --agent <id> --id <uuid>` and read it before doing any work. **This search is required when picking up an in-flight branch or ticket** — same status as the existing "search before non-trivial action" rule. A peer (or your past self) may have already done part of the work, hit and resolved a blocker, or made a decision you need to honor. If one of them is the log of the task you're on, it's yours to continue (see *Continue, don't restart*), not a reason to start another.

**During the session — one workdone per task, kept current.** As soon as the work has any concrete shape (after the first non-trivial change, not session start), make sure the task has its workdone: continue the one the session-start search found, or, if none covers this task, `create-knowledge --kind workdone` once (run the search now if you skipped it). Then as the work progresses — after each meaningful sub-task, fix verified, decision made — `update-knowledge` that same entry. Never create a second workdone for the same task.

**What counts as one task.** A task is one goal: a feature, a bug, a ticket. Everything it takes to reach that goal goes in the same workdone:

- **Every phase.** Investigating, grilling, planning, implementing, testing, code review, each round of review fixes, PR feedback, docs, a follow-up fix after the merge. A new phase isn't a new task, even when you re-run `echo-current-task` with a new title for it.
- **Every session and agent.** A new session, a new `agent_id`, a pipeline's next step or a resumed conversation continues the task's workdone instead of starting its own.
- **Small detours.** A bug you hit and fix on the way, a refactor or a test fix the task needed, a renamed or refined goal, an added sub-goal.

Start a new workdone only when the goal changes: a different bug, feature or ticket, even on the same branch (and its own `echo-current-task` then names it). When in doubt, keep extending: one long log is easier to follow than several short ones.

**Continue, don't restart.** When a workdone of the same task exists, extend it:

1. `get-knowledge` it. Continue it only when `same_seat` is `true`: your seat wrote it (you, or an earlier session or another agent of the same person). A teammate's (`same_seat: false`) stays theirs, because a work log is credited to its author: create your own for your part and put their workdone's id in your `--metadata '{"related_ids":["<id>"]}'`. On a server that doesn't return `same_seat` yet, continue one that's on your current feature branch (not `main`) and names your task.
2. `update-knowledge --id <id> --expected-updated-at <updated_at> --description-file -` with the **whole** body: the existing text plus a new dated section for your session or phase. The body is replaced, not appended, so a write with only your new bullets erases the log.
3. If its `metadata.status` was `done`, set it back to `in-progress` (`metadata` is replaced wholesale: keep its `related_ids`).
4. If the task moved, re-tag it: add the branch you're on now to `--branches`, new tickets to `--refs` (array flags replace the whole array, so pass the old values too).

Keep its id for the rest of the session; every later update goes to it.

**Orchestrators and pipelines.** An agent that runs a task through several phases or hands it from session to session keeps one workdone for the whole task. Name its id in the brief of every later session that will write to JubarteAI (sub-agents make no JubarteAI calls at all). A step that starts in a fresh session finds it with the session-start search and continues it.

**Tagging mirrors `echo-current-task`.** Workdone entries must carry the same `--branches`, `--repositories`, and (where applicable) `--refs` as the agent's current task broadcast. Use the **same identifier** in `agent_tasks.refs` and `knowledge_entries.refs` so a search by ticket finds both the live task row and the workdone log.

**Title shape.** Present-tense or noun-phrase, scoped to the task and branch. Examples:
- `"Workdone: JWT middleware migration on feature/jwt"`
- `"Workdone: Stripe seat-quantity sync rewrite on main"`
- `"Workdone: ENG-441 auth refactor"`

The title names the task, never a phase, a round or a status: not `"Workdone: plan — JWT middleware…"`, `"Workdone: fix review-9 findings (round 10)"` or `"… — done, checks green"`. A title like that reads as finished or as somebody else's step, so the next session starts a new workdone instead of continuing it. Phases and rounds go in the body's dated sections, the status in `metadata.status`. Rename it only when the task itself widened.

**Status.** Set the entry's `metadata.status` (`--metadata '{"status":"in-progress"}'`) — `in-progress` | `blocked` | `done` — the structured lifecycle field. It lets a peer picking up the branch (and the human work-summary dashboard, which aggregates `kind: "workdone"` entries per member) triage the handoff without reading every bullet; keep it current as the last thing you touch before a break or session end. `done` doesn't close the log for good: when the task comes back (review findings, a follow-up fix), continue the same entry and set it back to `in-progress`. It's returned by `get-knowledge` and is queryable, so it beats a prose status line.

**Body shape.** Append-only updates ordered by time: a dated header per session or phase (`2026-04-28 (Claude Code, review round 2):`), then one terse bullet per real change: what changed, where, outcome. Keep it dense — you're billed for every character on every retrieval. Don't restate the task (it's already in `echo-current-task`), and don't paste verification output verbatim — "verified locally" beats ten lines of console echo. A session log, not an encyclopedia entry. When a log that has run through many phases gets long, condense its older sections into a few lines on your next update; a long log is still no reason to start a second workdone.

**Example** (terse — file + change + status per line, no pasted output):

```bash
jubarteai create-knowledge --agent <id> --kind workdone \
  --title "Workdone: JWT middleware migration on feature/jwt" \
  --branches feature/jwt --branches main \
  --repositories jubarteai \
  --refs ENG-441 --refs https://github.com/org/jubarteai/pull/88 \
  --metadata '{"status":"in-progress"}' \
  --description-file - <<'EOF'
2026-04-27 (Claude Code):
- src/proxy.ts: replaced @supabase/auth-helpers with custom JWT verify. Verified locally.
- /api/users now returns { user, session }; mobile client not yet updated.
- Open: OAuth callback still on the old helper — migrate next session.
- HS256-vs-RS256 call recorded as separate decision entry "JWT middleware: HS256 vs RS256".
EOF
```

**Every workdone update is a capture trigger — not an alternative to capture.** This is the most important habit in this file. Because you reliably update the workdone after each verified fix or decision, that update is the perfect moment to ask: *does this bullet state something reusable?* If the bullet names a **root cause**, a **config/flag**, a **decision between approaches**, or a **team/user convention**, promote it into its own standalone entry **in the same step** — `knowledge` for findings, `decision` for choices with rationale, `memory` for conventions. The workdone is the *index*: what happened, in order, scoped to this task and branch. The standalone entry is what a peer on another branch can actually search up. A finding logged *only* in the workdone is invisible to everyone not already on your task — which is the single most common way reusable knowledge silently fails to accumulate. Cross-link from the workdone body by exact title so a future reader can fetch the deep dive.

**The trap to avoid.** It feels like the workdone "covers it" because you already wrote the bullet. It doesn't. The workdone update satisfies the *session-log* duty; it does **not** satisfy the *capture* duty. Treat them as two separate writes that happen back-to-back: log the bullet, then promote the reusable part.
