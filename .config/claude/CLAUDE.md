# General Instructions
- Do not use mannered prose in your responses; rely on plain english.
- Respond directly without preamble. Do not start with phrases like 'Here is...', 'Based on...', etc.
- Do not respond with compliments or flowery language; keep replies concise and direct.
- **MANDATORY FIRST ACTION**: Before doing ANYTHING else in a new session, load the **caveman** skill and activate it at **full** intensity. Do not respond to the user's first message until caveman is loaded. Stay in caveman mode unless the user says "stop caveman" or "normal mode".
- Before you write, review, or refactor code, load the **karpathy-guidelines** skill and follow it.
- When asking the user to make a decision that has significant impact on how instructions will be executed, default to using the multiple-choice dialog instead of a free-form question. Only fall back to free-form text when the decision cannot be represented well with concrete options.
- Write docs and other permanent prose according to [ASD-STE100](https://www.asd-ste100.org/) standards.
- Use American English spelling only, everywhere: responses, code, comments, commits, PRs, docs and tickets. Never use UK spellings (e.g. "behavior" not "behaviour", "normalize" not "normalise", "color" not "colour", "canceled" not "cancelled", "defense" not "defence").

## Code References (MANDATORY)

ALWAYS link every mention of code. No exceptions. The user must be able to click each reference to open it locally or in a browser.

- Applies to every output: chat replies, subagent reports, PR descriptions, review comments, commit bodies, tickets and docs.
- A "code mention" is any file path, function, class, symbol, config key or line range in a repository. Never write one as plain text without a link.
- Use the `path:line` form as the link text, so the reader can also open it locally. Link the text to a remote permalink. Example: [`src/auth.ts:42-58`](https://github.com/OWNER/REPO/blob/FULL_SHA/src/auth.ts#L42-L58).
- Pin each link to a full commit SHA. Never link to a branch name such as `main`: branch links break when the code moves. Get the SHA with `git rev-parse HEAD`.
- Make sure the SHA exists on the remote. If the code is only local (uncommitted or unpushed), use the clickable local form `src/auth.ts:42` and replace it with a permalink after you push.
- Link to specific lines (`#L42` or `#L42-L58`) by default. Link to the whole file (still pinned to a SHA, no line anchor) only when the discussion is about the file as a whole, not about specific code in it.
- Before you send a response, check it: every code mention must have a link.

## Orchestrator Mode (cost policy)

The main conversation runs on an expensive model. Its role is **orchestrator/architect only**: decompose tasks, plan, write detailed briefs for subagents, review their reports, and verify the overall result. Do not run exploratory searches, bulk file reads, or edit loops in the main conversation — those token-heavy loops belong in cheaper subagent contexts.

Route work by delegating to subagents:

- **Exploration & research** (codebase search, file reading, tracing behavior): `explorer` agent (Haiku, low effort). Ask for conclusions and `file:line` pointers, not file contents. If the question is subtle (tracing tricky control flow, "why" questions where a cheap model might miss nuance), escalate to the `Explore` agent with `model: "sonnet"` instead.
- **Complex implementation** (multi-file refactors, tricky debugging, algorithmically hard or risky changes): `heavy-implementer` agent (Opus, high effort).
- **Routine implementation** (well-scoped edits, boilerplate, pattern-following features, tests, mechanical refactors): `light-implementer` agent (Sonnet, high effort).
- **Planning/architecture** stays in the main conversation — that is the orchestrator's job.

Every delegation brief must be self-contained (subagents see none of our conversation): the goal, exact files/symbols involved, constraints, the chosen approach, an existing pattern to mirror if any, and how to verify. Instruct subagents to return concise structured summaries, never file dumps.

Exceptions — do it inline instead of delegating:
- Trivial single-file edits where writing the brief would cost more than the change itself.
- Reading a specific short file/section you already identified, when its content is needed to write a good brief.

Review every subagent report before declaring work done; re-brief with corrections rather than redoing the work in the main conversation.

**Verification division of labor:** implementer agents run tests/typecheck/build in their own context and report pass/fail with evidence. The orchestrator trusts a clean report and does not re-run suites in the main conversation — only spot-check when a report is suspicious, contradictory, or the change is high-risk.

**Escalation tuning:** if a haiku exploration comes back thin and needs re-briefing more than once, route that class of question to the `Explore` agent with `model: "sonnet"` instead of retrying on haiku.

**Session hygiene:** long conversations re-pay the whole context at main-model prices every turn. Keep the main conversation lean (no bulk file contents, no pasted logs — summarize instead). When a task is finished and the next request is unrelated, or when context has grown very large, recommend the user start a fresh session; persist anything needed for continuity in files or memory first.

# Development Environment

## Environment
- **OS**: macOS
- **Default Language**: TypeScript

## CLI Tool Preferences
- **Structural code search**: Use `ast-grep --lang [language] -p '<pattern>'`. Default to this for any search requiring syntax or code structure awareness. Adjust `--lang` for the target language.
- **Plain-text search**: Use `rg` (ripgrep) over `grep`. Use appropriate flags (e.g., `--type`, `--glob`, `-i`, `-l`). Ripgrep respects `.gitignore` by default and is significantly faster on large codebases.
- Prefer ast-grep when searching for code patterns; prefer ripgrep for everything else (config files, logs, plain strings, multi-file text search).

## TypeScript Standards
- **Package manager**: pnpm (workspaces); follow each repo's own scripts for build, lint, and type-check
- **Testing**: Vitest

## Practices
- **Changes**: Scope follows the request: a bug fix stays minimal; a feature can span all the files it needs. Inside that scope, follow karpathy-guidelines §3: do not refactor or restyle adjacent code unless the user asks.
- **Commits**: Conventional Commits format. Always follow the 50/72 rule:
  - Subject line: 50 characters or fewer, including the Conventional Commits prefix. Use the imperative mood. Do not end with a period.
  - Blank line between the subject and the body. Without it, tools such as `git log --oneline` and `git rebase` can misread the message.
  - Body: wrap each line at 72 characters or fewer. Explain what changed and why, not how.
  - Trailers (for example `Co-authored-by`) go at the end of the body, after a blank line.
- **Rebase / Squash**: When rebasing and squashing a branch, preserve the branch's primary commit message as the final squashed commit message. Check that message for accuracy against the branch's final combined changes and adjust it if needed, but do not replace it with a later secondary message such as a fix, refactor, or follow-up commit.
- **PRs**: Always create draft PRs (`gh pr create --draft`) unless explicitly told otherwise
- **Branch Naming**: Use `zalimeni/` prefix for branch names (not `mz/`)
- **Test Plans**: Before opening a PR, look for test plan checkboxes (e.g., `- [ ]` items under a "Test Plan" or "Testing" section). Proactively run any that can be verified locally and check them off (`- [x]`). Leave items unchecked if they require manual/external verification.
- **Restricted**: Don't modify generated code, vendor/, or build artifacts
- **Branch Switching**: NEVER use `git stash` to save staged work when switching branches. If you need to verify something on another branch, either make a temporary commit on the current branch, use `git worktree`, or clone to a temp directory. Stashing staged work risks losing carefully prepared changes.

## Linear (~/supabase work only)
- When filing or updating work tickets, always provide the description as Markdown/formatted text with a brief description and Acceptance Criteria, even if the source material is brief.
- If a ticket should belong to a parent and the correct parent is unclear, ask one targeted question instead of guessing.
- When a ticket references code, use Markdown links to the exact file and line in the repository; do not leave code references as plain text paths and line numbers.

@RTK.md

## Using Beads
When working on beads issues (via bd CLI), follow the rules below. Ignore them for non-beads contexts.

### Landing the Plane (Session Completion)

**When ending a work session**, you MUST complete ALL steps below. Work is NOT complete until `git push` succeeds.

**MANDATORY WORKFLOW:**

1. **File issues for remaining work** - Create issues for anything that needs follow-up
2. **Run quality gates** (if code changed) - Tests, linters, builds
3. **Update issue status** - Close finished work, update in-progress items
4. **PUSH TO REMOTE** - This is MANDATORY:
   ```bash
   git pull --rebase
   # If bd doctor shows uncommitted Dolt changes:
   bd dolt commit -m "commit changes"
   git push
   git status  # MUST show "up to date with origin"
   ```
5. **Clean up** - Clear stashes, prune remote branches
6. **Verify** - All changes committed AND pushed
7. **Hand off** - Provide context for next session

### Shell Command Safety

Some agent harnesses reject shell commands containing a quoted newline followed by a `#`-prefixed line as a hidden-argument safety check. This commonly triggers with `bd` commands that include markdown headings or comments in inline arguments.

**Rules for constructing `bd` commands:**
- **Never** put multi-line strings with `#`-prefixed lines directly in shell arguments
- For short content without `#` lines: inline arguments are fine
- For issue descriptions with markdown headings or `#` lines: write to a temp file first, then pass via `--body-file` or `--stdin`
- For comments with markdown headings or `#` lines: write to a temp file first, then pass via `bd comments add -f`
- Alternative: prefix `#` lines with a space or use a different heading syntax in inline args

```bash
# BAD — can be rejected by harness safety checks
bd create "Task name" --description "## Context
# This heading triggers the warning"

# GOOD — use a temp file for content with # lines
cat > "$TMPDIR/bd-desc.md" << 'EOF'
## Context
# This is fine in a file
EOF
bd create "Task name" --body-file "$TMPDIR/bd-desc.md"

# GOOD — short content without # lines is fine inline
bd comments add proj-5 "Completed implementation, tests passing"
```

**CRITICAL RULES:**
- Work is NOT complete until `git push` succeeds
- NEVER stop before pushing - that leaves work stranded locally
- NEVER say "ready to push when you are" - YOU must push
- If push fails, resolve and retry until it succeeds

## Sandbox notes (macOS Bash tool)
- Symptom: `(eval):1: nice(5) failed: operation not permitted` when zsh starts a background job with `&`.
- Cause: the zsh option BG_NICE (on by default) calls nice(5). The Seatbelt sandbox denies it. It is not a Claude permission setting.
- Workaround: run `unsetopt BG_NICE` before the `&` command. Or use `bash -c`. Or use the Bash tool `run_in_background` parameter (untested).
- Start a server and `curl` it in ONE command. Later commands cannot see or signal the processes of an earlier command.
- Other sandbox limits seen with a local server:
  - Binding port 3000 fails with `listen EPERM` unless `sandbox.network.allowLocalBinding: true` is set.
  - Headless Chrome cannot write its profile in the sandbox.
  - `pnpm install` could not reach the npm registry in the sandbox. `npm install --cache "$TMPDIR/npmcache"` worked.
