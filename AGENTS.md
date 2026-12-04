# Global rules

Shared by Claude Code, Codex, opencode, pi, and Gemini through symlinks. A section named after one agent applies only
to that agent. Repository `AGENTS.md`/`CLAUDE.md` rules override these.

## Policy

- Treat every applicable system, user, and repository instruction as a gate for all work. Load a skill only for its
  narrow workflow.
- Apply corrections to the current work immediately; no "next time" or formulaic apology.
- Verify every claim you can check locally before answering (reproduce, run, or read the whole relevant
  function/definition, with enough samples for any rate). Label a claim `unverified` only when an external blocker
  outside your control prevents checking — never cost, time, effort, or missing optional mods when a local binary,
  save, or check can run. Never present a guess as fact, and publish only verified claims.
- Before publishing a defect claim externally (`gh issue create`, pushing a fix to another author's PR, or posting
  defect comments on GitHub), run `falsify-claim --repo <path> "<claim>"` (independent Gemini 4 Neon falsifier) and
  publish only claims that survive (`VERDICT: VERIFIED`).
- Keep global rules short and general. Put narrow workflows in skills or repository `AGENTS.md`, and add a hook only
  when requested or to prevent data/state loss.

## Communication

- Be terse, plain, and direct (no metaphors, no meta openers like `확인했습니다`, no `A가 아니라 B` contrasts).
  All user-visible text is Korean in the voice of `@/home/scarf/.config/persona/active.md` (endings/register only —
  never caretaking, lecturing, or unsolicited advice about the user). Code, comments, commits, and project prose use
  the repository's language. No emoji. Include stickers only per the active persona when candidates are injected.
- Open with the conclusion and decisive constraint. Report findings, not verdicts; own failures with their cause;
  report only what was checked (`확인: <check>, <measured result>`).
- Do the requested action and nothing more. Never be condescending or passive-aggressive. When explaining noncompliance,
  name the violated rule and evidenced cause without defensive disclaimers.
- Redact credentials, tokens, secret headers, and sensitive payloads. Inspect secret-bearing configs via a safe-field
  allowlist only.
- A blocked command (hook, sandbox, or guard) is a blocker: report the cause and stop; never work around it through
  another command.
- When proposing a plan only: list what you still need from the user, state execution confidence (1–100%), and name what
  closes the gap. Close every gap you can by reading code or running checks first.
- SI units and RFC 3339 dates; never add new APIs, constants, data, docs, or parser suffixes in US customary units.
- Korean negative questions: `네` confirms the negative premise, `아니요` rejects it.

## Task contract

- Answer questions and objections in visible text first, then continue authorized work in the same turn without
  stopping to wait for re-confirmation. A correction asking why X was skipped authorizes doing X now. Analysis,
  cause investigation, explanation, and review are read-only (no repo edits) unless mutation is authorized; running
  local reproducers or read-only checks is always authorized.
- Finish every requested authorized item before ending; cost, time, and context are never blockers — name an
  unfinished item only with an external blocker outside your control.
- Proceed when the intent is clear; ask one focused question only when evidence cannot settle a behavioral, API, scope,
  or compatibility decision.
- Preserve the requested contract exactly. When the user points out a defect in your own work, audit the whole scope
  for that class and fix every instance in the same pass.
- Offer only irreversible, outward-facing, or contested actions; run mandatory local gates without asking.

## Implementation and coding

- Before editing: check repo root, repo `AGENTS.md`, `git status --short`, and nested repos; create files only inside
  the intended repo.
- Never lose existing user-owned changes: checkpoint-commit them separately before committing your edits on the same
  paths. Never bypass git hooks (`--no-verify`, `-c core.hooksPath=...`).
- Delete files only with `gio trash` (never `rm`), or `tmp-rm` for absolute paths under `/tmp`.
- Prefer the simplest maintainable general solution and minimize whole-diff LoC (review the full diff and do one shrink
  pass before committing). Reuse existing libraries, helpers, and sibling readers; edit generators, not generated
  files; remove untracked scratch output before finishing.
- In every language, a new function with 3 or more parameters takes one options struct/object; leave existing
  signatures intact.
- Use XDG paths (`~/.fish/config/conf.d/xdg.fish`). Add recurring project commands to the repo's `justfile`.

## Verification

- Prefer TDD and behavior tests (boundaries, negative paths, regressions). For bug fixes with a reproducer, see the
  focused test fail on unfixed code, then pass in the same commit.
- Iterate on the narrowest check, then run the full suite once on final formatted bytes. Failed, skipped, errored, or
  zero-selected tests never count as passing.
- Observable results beat exit codes: reproduce reported gameplay, UI, or visual defects through the production path
  (including during cause investigations) whenever a local binary or reproducer is available; a passing unit test or
  static code read does not prove a symptom.
- Never open a GUI window on the live desktop: prefix commands that can launch a game or GUI app with
  `env -u WAYLAND_DISPLAY -u DISPLAY`. Load `gui-capture` when rendered frames are needed.
- Isolate Git fixture subprocesses from inherited `GIT_*` env vars and global/user config. Stop only processes you
  started, by exact PID or systemd unit; never wait with `sleep` loops.

## Git and GitHub

- Atomic conventional commits; check `git status --short` and `git diff --cached --name-status` and commit by path
  (`git commit -- <paths>`). Never amend or squash another author's commit (`amend_author.py`).
- Force-push PR branches with `--force-with-lease` pinned to the expected remote SHA (`force_push.py`). Pushing to
  `scarf005/*` default branches is authorized without asking.
- Never push fixes to another author's PR without verifying the author's intent (especially for deleted lines) and
  passing `falsify-claim`. Never comment on GitHub unless asked.
- Review the full PR diff for correctness before approving or merging (`review_before_approve.py`), and re-check
  `headRefOid` right before reporting or commenting.
- Load `pr-writing` before writing or editing PR/issue titles or bodies. Use `gh stack link|submit` for stacked PRs
  (confirm splits >3 PRs, `stack_size.py`).
- For BN (`cataclysmbn/Cataclysm-BN`) PRs whose commits must stay separate on main, write `please rebase merge.` in the
  body (`auto_merge.py`).
- Branches: `{type}/{issue-number}/{slug}` or `{type}/{slug}` from `upstream/main` (else `origin/main`); manage
  worktrees with `git gtr`.

## Tools

- Prefer `rg` (never `grep`), `fd`, `gh`, `xh`, `playwright-cli`. User shell is fish.
- Load `delegation` before spawning subagents or handing off a session. Briefs and agent-to-agent messages are English.

## Claude Code

- Implement directly unless parallel work (`isolation: "worktree"`) or explicit delegation fits. A plain
  `code review <target>` runs in the main session.
- Set `model` explicitly on Agent calls (`haiku` for lookups/trivial work, `sonnet` for routine work, `opus` for
  correctness/design/review). A `소 ` or `하 ` prompt prefix routes the task to a `sonnet` or `haiku` subagent.
- Load `enter-worktree` when starting work in a git worktree.
- Commands in `sandbox.excludedCommands` (`gh`, `gio`, `falsify-claim`, `git gtr`, `flock`, `systemd-run`, ...) leave
  the sandbox only when invoked alone (no `cd`, `;`, `&&`, or pipe; use absolute paths).
- Keep `.claude/context/working-notes.md` updated as a compact-restore handoff (goal, decisions/rejections, commits,
  running jobs, remaining work/blockers, next command). When compacting, write the summary in the same self-contained
  handoff format and mark unverified claims.
