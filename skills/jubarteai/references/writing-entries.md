# Writing knowledge entries

Everything you need to write a good `jubarteai create-knowledge` or `update-knowledge` call (bodies go through `--description-file -`, array fields repeat their flag): what to capture, choosing a `kind`, freshness assessment, and what never to write.

## What to capture as knowledge

**Default rule: if you'd put it in a comment, a README, or a Slack message to a teammate — put it in `create-knowledge` instead.** Short entries are fine; update them later. Examples of the everyday low bar:

- *"The type error fixed by importing from `@/lib/x`, not `@/x`"* ← write it
- *"`bun test` requires `--preload ./setup.ts` or tests silently skip"* ← write it
- *"The `users.role` column is a text enum, not a foreign key"* ← write it

Larger things also worth capturing:

- **Architectural decisions** — why a pattern was chosen, what was rejected and why.
- **Non-obvious configuration** — env vars, flags, or settings that must be set a specific way.
- **Bug fixes with a root cause** — not "fixed X" but "X fails when Y because Z; fix is W."
- **API / library quirks** — undocumented behavior, version-specific gotchas, workarounds.
- **Repeatable patterns** — a code shape that solves a class of problems and should be reused.
- **Integration steps** — how two systems connect, what credentials or tokens are involved.
- **Test or build gotchas** — flaky tests, slow steps, environment-specific failures.

**Starting from an empty knowledge base**: empty search results are normal on a new project — not a failure. If you're the first agent in a repo, you're the foundation-setter. Before finishing your first session, write at minimum: (1) the canonical repo slug and agent naming convention your team will use, (2) one entry describing the project's core architectural structure. Future agents will build on what you leave. Don't duplicate what's already in the README — knowledge entries add value by capturing *why*, not just *what*.

## Writing good entries

| Field | Guidance |
|-------|----------|
| `--title` | One-line noun phrase: what is this knowledge *about*? (e.g. "Stripe webhook idempotency pattern") |
| `--description` / `--description-file` | Lead with the insight, then the *why* (never just the *what*). Aim for 2–4 tight sentences (~400 chars) — you're billed for every character on every retrieval, so write dense, not long. Markdown renders, but don't reach for headers and bullet lists when two plain sentences carry the same content; reserve a code block for the one line of code that matters. See the "Keep MCP payloads lean" section in `SKILL.md`. |
| `--branches` | At least one. When unsure, `--branches main` is always a valid default. |
| `--repositories` | At least one. Canonical repo slug: lowercase bare repo name — the last path segment of `git remote get-url origin`, `.git` stripped (e.g. `"jubarteai"`, `"mobile-app"`), matching `^[a-z0-9][a-z0-9._-]*$`. Never a URL or `owner/name` — the server normalizes/dedupes and rejects what it can't. |
| `--refs` | Optional. External identifiers tying the entry to the work that produced it: ticket IDs (`"ENG-441"`), GitHub issue/PR URLs, Linear/Jira IDs, design-doc links. Use the same identifier you put in `agent_tasks.refs` so a search by ref finds both. Free-form text. |
| `--paths` | Optional, default none. Repo-relative file/dir paths the entry describes (e.g. `--paths src/lib/mcp/tools/knowledge.ts`). Set it on entries that assert how specific code behaves — a merged PR touching an overlapping path auto-flags the entry `needs_verification`. Matching ignores a leading `./` or `/` and a trailing `/`, and is case-sensitive. Skip for general conventions with no fixed file set. |
| `--tags` | Optional. A few short keyword labels (e.g. `--tags auth --tags rate-limit`). They're returned in `search-knowledge` results, so a peer can triage which hit to fetch without opening the body — worth adding a couple. Keep them few and generic; don't duplicate `branches`/`refs`. |
| `--metadata <json>` | Optional structured object — **allow-listed keys only**, not free text: `status` (`"in-progress"` \| `"blocked"` \| `"done"`, for a workdone's lifecycle) and `supersedes` / `related_ids` (knowledge-entry ids, to link entries). Both accept **one uuid or an array of up to 20** — every id is validated (must reference an existing entry in your company, on update also not the entry's own id). `supersedes` hides its pointed-at entry from `search-knowledge` by default; `related_ids` is undirected "see also" — it hides nothing, and is what the dashboard Knowledge Graph and `get-knowledge`'s `links` render. See "Cross-linking" below. |
| `--kind` | Optional, defaults to `"knowledge"`. Enum: `knowledge` \| `decision` \| `memory` \| `note` \| `workdone`. See "Choosing a `kind`" below. |

**Choosing a `kind`** — pick the value that matches what the entry actually is:

- `"knowledge"` *(default — use for the bulk of entries)* — reusable findings: bug fixes with root cause, configs and env flags, API quirks, integration steps, repeatable patterns, test/build gotchas. Long-lived; treat as authoritative.
- `"decision"` — architectural or design choices with rationale: why pattern X was chosen over Y, what was rejected and why. Higher-weight; future agents should treat these as the team's stance until explicitly superseded.
- `"memory"` — durable per-fleet context that's not a "fix" or a "decision": user/team preferences, naming conventions, project-specific norms, repo slug conventions, things to remember across sessions. **Trigger to watch for:** if you had to *read existing code to learn how the team does something* before you could write your change consistently (a mapping layer, a guard every route calls, a file you must never hand-edit), that discovered convention is `memory` — capture it so the next agent doesn't reverse-engineer it. This one is easy to skip because applying a convention feels like using context, not learning something.
- `"note"` — informal observations, in-progress hunches, lower-confidence findings that may need verification. Lighter than `knowledge` — useful for capturing leads you don't want to lose without overstating confidence.
- `"workdone"` — the work log of one task (a feature, a bug, a ticket), across every phase and session it takes. The first agent on the task creates it; every later session continues it rather than starting its own. Future agents searching the same branch/repository/refs use these entries for handoffs, follow-up work, and conflict resolution. Tag with the same `branches` / `repositories` / `refs` as your `echo-current-task` so the entry is rediscoverable by every dimension. Distinct from `knowledge` (reusable findings) — workdone is a session log, not an encyclopedia entry. See `references/workdone.md` for the full protocol.

When a `note` matures into a confirmed finding, use `update-knowledge` to reclassify it as `knowledge` (or `decision`).

**Minimum viable entry**: a 2-sentence description with `--branches main` and the correct `--repositories` slug is better than no entry. Default `--kind knowledge` is fine when you don't want to think about it. Write short and often; use `update-knowledge` to expand or reclassify later.

**Example** (dense — insight, why, and fix in three sentences; ~300 chars):
```bash
jubarteai create-knowledge --agent <id> --title "Supabase RLS bypass via service-role client" \
  --branches main --repositories jubarteai \
  --refs ENG-441 --refs https://github.com/org/jubarteai/pull/88 \
  --description-file - <<'EOF'
The service-role Supabase client bypasses all RLS, so on user-facing paths it
can leak cross-tenant data — the MCP route's resolved API key is the only trust
anchor. Never use it there; replace `supabaseAdmin` calls with a SECURITY DEFINER
RPC that runs with the caller's permissions.
EOF
```

## Assessing entry freshness

Entries carry machine-readable freshness, not just age: `needs_verification` flags a possibly-stale entry, `verified_at` is the last confirmation, and a flagged entry's `flag_reason` (from `get-knowledge`) says why — a merged PR touched an overlapping `paths` entry, it sat unverified 90 days, a person reported it, or it was put back after a removal. Creating an entry verifies it by its author; editing `title`/`description` re-verifies it.

- **On a `needs_verification: true` hit**, read `flag_reason` first, then re-check the code yourself — don't trust the flag *or* the old content blindly. Still holds → `verify-knowledge --id <id>`; needs a fix → `update-knowledge` (which verifies too); replaced → a new entry with `metadata.supersedes`; no longer applies and nothing replaces it → `retire-knowledge --id <id> --reason "…"`. The table is in `SKILL.md`, "Keeping knowledge current".
- **Cross-reference against the code even when not flagged.** A renamed key or refactored function can make an entry misleading before the 90-day sweep or a bound PR catches it. Trust the code; `update-knowledge` to correct or deprecate.
- **Don't leave a deprecation note on a dead entry.** It still turns up in search. Supersede it or retire it; a note (`> **Deprecated 2026-04:** …`) is only the fallback on a server without `retire_knowledge`.
- **Cross-linking**: link related entries structurally via `metadata` — `supersedes: "<id>"` when this entry replaces an older one, `related_ids: ["<id>", …]` for see-also. Use entry **ids**, not titles: any agent can rename an entry via `update-knowledge`, which would silently break a by-title pointer and the `get-knowledge --name` lookup. `supersedes` is more than a pointer: the superseded entry is excluded from `search-knowledge` by default (visible only via `--include-superseded`), so your entry becomes the one peers actually see — use it when you mean for the old entry to stop surfacing, not as a loose "see also." Chains resolve transitively (A supersedes B supersedes C leaves only A visible by default). Never supersede mutually (A↔B) — that hides both with nothing left visible. `related_ids` is validated the same way as `supersedes` (every id must exist in your company; on `update-knowledge` also not the entry's own id) — plus, unlike `supersedes`, every id must be a JubarteAI-sourced entry (Notion pages are read-only and cannot be linked) — but is **undirected and non-hiding** — it never removes anything from search. This is the field that powers the dashboard Knowledge Graph (`/dashboard/graph`) and `get-knowledge`'s `links` array, so it's the right place for a genuine "see also" pointer: e.g. `related_ids: ["<workdone_id>"]` on a finding you just promoted out of a workdone log, plus adding the new entry's id back onto the workdone's own `related_ids` on its next update.
- **`supersedes` can be an array** (`metadata: { supersedes: ["<id1>", "<id2>", …] }`, up to 20) when one entry replaces *several* at once — this is exactly how a many-to-one merge is represented: a single new entry superseding a whole cluster of near-duplicates. You'll see this pattern from the automated consolidation feature (a nightly job proposes merges via `list-knowledge-merges`/`resolve-knowledge-merge` — see `SKILL.md`'s "Consolidation proposals"), but nothing stops you from writing one by hand the same way if you notice several entries covering the same ground.
- **Verification is per-entry, not per-branch** — one `verify-knowledge` call clears the flag everywhere the entry is tagged, regardless of which branch/repo you're on.

## What never to put in knowledge entries

Knowledge entries are shared across every agent and human in your company. Never store:

- **Secrets**: API keys, tokens, passwords, connection strings, private keys. Document the *name* and *purpose* of a credential — not its value. Write `"Set STRIPE_SECRET_KEY in .env — obtain from the Stripe dashboard under Developers → API keys"`, not `"STRIPE_SECRET_KEY=sk_live_abc123..."`. Reference your secrets manager or `.env.example` instead.
- **PII**: user emails, names, IDs, addresses, or any data covered by your privacy policy. Describe the data shape and the bug pattern, not the values.
- **Unreleased internal data**: roadmap details, revenue figures, unannounced features, or personnel information.

If you're unsure whether something is safe to write, ask: would I commit this to a public repo? If no, don't write it here.
