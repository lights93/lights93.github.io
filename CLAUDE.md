
## Skill routing

When the user's request matches an available skill, invoke it via the Skill tool. When in doubt, invoke the skill.

Key routing rules:
- Product ideas/brainstorming → invoke /office-hours
- Strategy/scope → invoke /plan-ceo-review
- Architecture → invoke /plan-eng-review
- Design system/plan review → invoke /design-consultation or /plan-design-review
- Full review pipeline → invoke /autoplan
- Bugs/errors → invoke /investigate
- QA/testing site behavior → invoke /qa or /qa-only
- Code review/diff check → invoke /review
- Visual polish → invoke /design-review
- Ship/deploy/PR → invoke /ship or /land-and-deploy
- Save progress → invoke /context-save
- Resume context → invoke /context-restore
- Author a backlog-ready spec/issue → invoke /spec

## GBrain Search Guidance (configured by /sync-gbrain)
<!-- gstack-gbrain-search-guidance:start -->

GBrain is set up and synced on this machine. The agent should prefer gbrain
over Grep when the question is semantic or when you don't know the exact
identifier yet.

**This worktree is pinned to a worktree-scoped code source** via the
`.gbrain-source` file in the repo root (kubectl-style context).
`gbrain code-def`, `code-refs`, `code-callers`, `code-callees`, `search`, and
`query` from anywhere under this worktree route to that source by default —
no `--source` flag needed (gbrain >= 0.41.38.0; on older gbrain the call-graph
commands need `--source "$(cat .gbrain-source)"`). Conductor sibling worktrees
of the same repo each have their own pin and their own indexed pages, so
semantic results match the code on disk here.

Call-graph queries (`code-callers`/`code-callees`) need the graph built AND a
code-aware schema pack. This source's active pack (`gbrain-base-v2`) does not
extract code symbols, so `--dream` completes but the graph stays empty —
`code-def`/`code-refs`/`code-callers`/`code-callees` will return little to
nothing here regardless of how many times `--dream` reruns. Given this repo is
a Jekyll blog (markdown/YAML/liquid, not a call-graph-heavy codebase), this is
low-priority to fix — `gbrain search`/`query` (content search) still work fine
without a code-aware pack.

One indexed corpus is actually populated for this project via the `gbrain`
CLI: this worktree's code (auto-pinned via `.gbrain-source`, source id
`gstack-code-io-6a75abca-ef6cee`, 118 pages) — `gbrain search`/`query` with no
`--source` flag hits this.

Two other registered sources exist but are NOT this project's content —
verified 2026-07-26, do not assume otherwise without re-checking:
- `default` (337 pages, federated, `local_path: null`) — turned out to be
  gbrain's own product/dev documentation, not user content. Searching it
  returns gbrain internals, not anything from this project or the user's
  Obsidian vault.
- `gstack-artifacts-macos` (2 pages, `~/.gstack-brain-worktree`) — the
  artifacts sync target, but office-hours design docs
  (`~/.gstack/projects/<slug>/*.md`) are plain files on disk, not yet
  imported into gbrain. Read them directly (Read tool / grep), don't expect
  `gbrain search` to find them.

The Obsidian vault (`../obsidian-wiki`) is a separate `llm-wiki`-pattern
knowledge base, not gbrain-indexed at all. Search it via `wiki/index.md`
(read first) or `scripts/wiki_search.py` from the `llm-wiki` skill, not via
`gbrain search`.

Prefer gbrain when:
- "Where is X handled?" / semantic intent, no exact string yet:
    `gbrain search "<terms>"` or `gbrain query "<question>"`
- "Where is symbol Y defined?" / symbol-based code questions:
    `gbrain code-def <symbol>` or `gbrain code-refs <symbol>` (limited value on
    this repo's non-code-aware schema pack — see note above)
- "What did we decide last time?" / past plans, retros, learnings: not in
    gbrain yet — read `~/.gstack/projects/lights93-lights93.github.io/*.md`
    directly instead

Grep is still right for known exact strings, regex, multiline patterns, and
file globs. Run `/sync-gbrain` after meaningful code changes; for ongoing
auto-sync across all worktrees, run `gbrain autopilot --install` once per
machine — gbrain's daemon handles incremental refresh on a schedule.

Safety: don't run `/sync-gbrain` while `gbrain autopilot` is active — the
orchestrator refuses destructive source ops when it detects a running autopilot
to avoid racing it. Prefer registering user repos with `gbrain sources add
--path <dir>` (no `--url`): URL-managed sources can auto-reclone, and the
sync code walk for them requires an explicit `--allow-reclone` opt-in.

<!-- gstack-gbrain-search-guidance:end -->
