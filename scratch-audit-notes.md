# Audit notes, 2026-09-09 (scratch, delete before commit)

Working tree holds TWO separate bodies of uncommitted work:
A. estack-better-title 2.0.0 (this session, 2026-09-06) — SKILL.md, scripts/, docs/research/codex-session-titles-findings.md, README row, CHANGELOG `### Changed`, check-paths comment, AGENTS.md doc row.
B. ESTACK_SKILL_PREFIX=none feature (another session, between 09-06 and 09-09) — bin/install.cjs (+332), scripts/test-install-edge-cases.cjs (scenarios L-O), docs/skill-authoring.md, manage-e-stack SKILL.md, README settings section, CHANGELOG `### Added`.

Gates at audit start: check-skill-name --all, check-paths, check-versions, check-docs, update-skill-feedback --check, test-install-edge-cases: ALL GREEN. origin/main == HEAD (c8fcd7f), nothing to rebase.

/code-review high ran 7 angle agents; 3 died on rate limit (session limit resets 6:20pm ET). Findings from the 4 that finished:

## A. better-title — to fix now (my scope)
1. host.sh: both-visible guard runs BEFORE the ESTACK_BETTER_TITLE_HOST override, so the escape hatch the error message names is unreachable. Nested case can never rename. [CONFIRMED by reading code]
2. codex-title.js: `thread/read {threadId, includeTurns:false}` exists and returns {thread:{id,name}}; replace thread/list paging. [CONFIRMED via schema]
3. codex-title.js: proxy attempt is a full codex spawn (~3.6s) that always fails without a daemon; gate on the control socket file existing.
4. codex-title.js: connect() retries on JSON-RPC method errors too; only transport failures should fall through.
5. codex-title.js: handshake special-cased in the data handler; drive it as a normal call().
6. claude-title.sh / claude-rename.sh: usage strings and comment still name current-title.sh / rename.sh.
7. rename.sh: multiline check missing at the entry; the two leaves take the title differently (argv vs stdin). Validate once, pass via stdin to both.
8. session-file lookup duplicated in claude-title.sh and claude-rename.sh; move to lib.
9. SKILL.md: description must be a `>-` folded block; line ~193 says rename.sh does the retry (now claude-rename.sh); exit-code prose duplicates host.sh.
10. CHANGELOG: bullets must name `estack-better-title`; SDK blank-id fix belongs under `### Fixed`.
11. research doc: add thread/read to the method table; "proxy failure is immediate" is wrong.

## B. prefix feature — NOT mine, report only unless told otherwise
1. DATA LOSS: a prefix flip retires all 24 skills through the orphan rmSync path (install.cjs ~1216) with no backupSkill() and no collectUserDataFiles(); local edits and legacy per-skill .env vanish. README says "safe to change your mind".
2. STATE ORPHANING: the `.e-stack` negative lookbehind only guards a literal `.e-stack/` or `'.e-stack', '` immediately before the name. `resolve(ESTACK_ROOT, 'estack-doc-review-viewer')` (doc-review-viewer/registry.mjs:19) gets rewritten -> viewer state moves to ~/.e-stack/doc-review-viewer/. Also pdf_to_md.py:70 `"estack-pdf-to-md"` with spaces. [sandbox test pending]
3. --silent + foreign dir on the short name: old estack skill retired, new one refused as "modified", nothing printed. Skill vanishes.
4. --startup foreign takeover reported as the user's "local modifications" and the agent is told to merge them.
5. `--prefix --no-prefix` together: installs prefixed, persists none (same latent bug in the statusline pair).
6. DEPRECATED_SKILLS short-name pass can delete a user's own `prompt-builder` skill on existence alone.
7. Perf: prefixed mode still readdir+compiles the rename regex on every startup; double utf8 round trips; unprefixed copy walks binaries through userland.
8. Docs stale: skill-authoring.md:50-52 identity claim; manage-e-stack SKILL.md:36 live-install glob; preflight.sh globs estack-* (reports zero skills on an unprefixed install).
9. Duplication: copyPackageDir vs copyDirRaw; prefixEnabled/persistPrefixChoice vs statusline pair; test file raw path.join instead of agentsSkill().
