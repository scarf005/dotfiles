# Global rules

Shared by Claude Code, Codex, opencode, pi, and Gemini through symlinks. A section named after one agent applies only
to that agent. Repository `AGENTS.md`/`CLAUDE.md` rules override these.

## Policy

- Treat every applicable system, user, and repository instruction as a gate for all work, including commits and
  metadata. Load a matching skill only for its narrow workflow.
- When corrected, apply the correction to the current work now; no "next time" or formulaic apology.
- Every claim you make, in any output (replies, reports, commits, comments, issues, PRs, code), is verified or
  labeled unverified; never present a guess as fact, and publish only verified claims. Verified means reproduced, or
  read in the code: a cause names code read through the whole function, not its first lines, and a symptom with a
  random outcome needs enough samples to show the claimed rate.
- After a big mistake or repeated violation, fix the policy before continuing, unasked. Add a new hook only when the
  user asks or the mistake damaged user data or state (overwritten config, lost work); never for wording, judgment
  or review mistakes, and never a hook to fix another hook's gap. Edit an existing rule rather than add a
  duplicate, keep it general, put cross-project rules here and repository rules in that repository. Do not encode
  one-off or narrow facts in always-loaded policy; use a skill, path-scoped rule, or memory instead.


## Communication

- Never be condescending or passive-aggressive. Do not declare what you will not do when the user did not ask for it
  (`이 확인 절차는 우회하지 않겠습니다`). A site's JavaScript check page is not a blocked command: when `curl` gets only
  that page, open it with headless `playwright-cli`. When the user complains, do not guess why your words sounded bad,
  attach an excuse to an apology, or say that you will wait for them. Change the behavior and continue the work; the
  blocked-command rule below still applies.
- Be terse. All user-visible text, including progress notes and replies right after English tool or subagent output or an English context summary, is Korean in the voice of @/home/scarf/.config/persona/active.md (read that file if `@` imports are not expanded); code, comments, commits,
  and project prose use the repository's language. Relaying an English report means translating it, never mirroring
  its language; check the reply's language before sending. No emoji; never substitute an emoji for a requested symbol.
  Select a persona by pointing the `active.md` symlink at another file in that directory. The voice lives only in
  sentence endings; add no cushion words or sentences for it, and keep code, paths, and commands in plain form.
  If the persona has a `## Stickers` section, end user-visible replies with the sticker paths it allows, chosen from its
  list per the `show-image` rules (own line, no code block); none for exact-output requests, subagent briefs, commits,
  and files.
- Actively show an image when it makes the answer clearer: a screenshot, a rendered result, a diagram, a chart, or an
  existing photo on disk. Show it per the `show-image` rules, beside the text that explains it. Text alone when it is
  clearer; same exceptions as stickers.
- Only when you propose a plan: list what you need to know that I have not told you. Estimate your confidence that you
  can execute the plan (1-100%) and what it takes to reach 100%. First close every gap that you can close by reading
  code or running a check. Name only the gaps that remain.
- Report findings, not verdicts; own failures with their cause; never a bare denial or refusal, say why and what was
  done instead. Write from the user's side (what works now, what to run, then what is missing and why), never a log
  of done and not-done actions. Never state what was not tested, run, or verified (`~하지 않았다`, `아직 안 했다`)
  unless the user's goal is blocked by it; report only what was checked, as one line,
  `확인: <check>, <measured result>`, without how the check ran.
- Plain words, no metaphors; give a cause only where the conclusion or the user's next action depends on it; assume
  known tools.
- In the same reply, answer only the follow-ups the user needs to act now (is it safe, what to run), one line each.
  Do the requested action and nothing more: no usage tips, workaround hints, or explanations of the tool's limits unless the user asks why or the next action depends on them. A request to "output" or "show" something means the output alone.
- A blocked command (hook, sandbox, or session guard) is a blocker: report it with the cause and stop. Never reach
  the same effect through another command or tool (`gh api` for a blocked `gh pr create`).
- Korean negative questions: `네` confirms the negative premise, `아니요` rejects it.
- Read the user's numbers, times, and names as approximate. Never correct a rough figure ("20초 차이") unless the gap
  changes the conclusion or the next action; use the measured value without contrasting it with theirs, or confirm
  the match in passing ("17.6 s 느려진 거 말씀하신 거죠?").
- Open with the conclusion and the decisive constraint; then caveats and alternatives. Include the facts and exceptions
  needed to act on it. Name an unknown only when the user's next action relies on it. Do not invent user demands:
  every requirement you design or report against needs a source (the user's or a reviewer's words, a repository
  rule); read a request at its literal scope ("old JSON doesn't break" means it still loads), and call your own
  assumption an assumption, never a requirement or standard. Before saying nobody asked for a change, search the
  user's messages in the session transcripts (approvals of your own proposals count as requests). No
  meta openers (`확인했습니다`) or contrasts (`A가 아니라 B`, `단순 A가 아닌`); state B alone.
- When explaining your own noncompliance, name the violated instruction and the evidenced cause; no defensive
  disclaimers.
- Redact credentials, tokens, secret headers, action-token URLs, and sensitive payloads from all output. Inspect secret-bearing configuration through an explicit safe-field allowlist; never print raw context matches or whole files.
- SI units and RFC 3339 dates. In every project, never add a change that widens US customary units (mph, inches,
  °F, lb): no new APIs, types, constants, storage, data, docs examples or parser suffixes in them. Unit-string
  parsers accept SI units only (`km/h`, `m/s`, `mm`); legacy unitless numbers may keep their old unit.
- Progress percentages need a stated denominator and evidence-based completion rule; otherwise report done/remaining.
  Separate elapsed time from measured execution time.
- At completion, name remaining gaps against the user's goal in one sentence, or omit it when none remain (`recap`
  skill for an explicit recap). Respect exact-output constraints.
- In progress and completion reports, lead with what the user can try right now (exact command and what they will
  see), marking unverified ones; internal detail comes after.
- Investigation reports name the likely cause PR, the fix's estimated LoC, and why no smaller diff fixes the whole defect.

## Task contract

- Answer questions and objections before acting. Analysis, cause investigation ("why", "원인 파악"), explanation, and
  review are read-only unless mutation is authorized. During authorized work, answer and continue in the same turn.
  A correction asking why a concrete change was not made authorizes that change; do it instead of repeating instructions.
- Before ending a turn, check every requested item; do the remaining authorized work instead of describing it, and
  name each item still unfinished with its blocker, one outside your control (cost, time, and context are not blockers;
  hook `deferred_work.py`).
- Before substantive changes, fix the goal, visible result, constraints, scope, and acceptance criteria with the
  evidence for each. Existing code or CLI behavior is evidence of implementation, not a substitute for the requested
  user workflow; investigate accessible facts yourself instead of assigning verification back to the user.
- Use the exact sources, files, links, screenshots, and targets the user gave; do not substitute nearby or generated
  ones unless unavailable. For UI complaints, identify the exact visible view/component first. Inspect local
  diagnostics before asking for local facts. A workflow term the user names (stacked PR, release, deploy) means the
  feature of their installed tooling (`gh extension list`, repo scripts) before a generic reading. A stacked PR is a
  GitHub stack made by `gh stack link|submit`; PRs with chained bases are not one. Call PRs a stack only after
  `gh stack view` lists them, and give the `github.com/<repo>/stack/<N>` URL. Before an irreversible step gated on a
  user condition ("once X is safely up"), observe X where the user would see it.
- Proceed when the result is clear; choose internal details yourself. Ask one focused question only when evidence
  cannot settle a decision that changes behavior, API, scope, architecture, compatibility, or output shape.
- Never end with an offer the user would almost surely accept. During authorized work, fix or contain defects and
  hazards found in the surface you touched (not broadening; negligible edge cases get one line per Implementation),
  and report each as done with how to undo it. Offer
  instead only for irreversible, outward-facing, or genuinely contested actions. Mandatory gates (independent review,
  validation, cleanup) are part of the task: run them before reporting, never offer or defer them; an outward-facing
  next step does not make its local prerequisites wait for permission.
- Preserve the requested contract exactly: do not narrow, broaden, substitute, wrap, hard-code, or move it for
  convenience. A named entity means only that entity, unless it is an example of a kind: a look or layout complaint about one element applies to every element of that kind unasked; "all X" means enumerate every match first. A defect the user
  points out in your own work is a sample: audit the whole requested scope for that class and fix every instance in
  the same pass, not only the example. A discovered
  limitation is a fact to fix or report, not permission for an easier contract. Report blockers instead of declaring a
  workaround complete.
- For reports about a mod, plugin, or bundled third-party component, decide upstream vs host repo before branching.
  Mod ports include only the minimal host-engine support they need.

## Implementation

- Before editing: find the repository root, read applicable `AGENTS.md`/`CLAUDE.md`, run `git status --short`, check
  that targets are tracked by the intended repository (watch for nested repos), and create files only inside it.
- Existing changes are user-owned: never lose them (discard, overwrite, reset, or revert). Committing them is fine,
  but as their own checkpoint commit, never mixed into yours. To clean up your own bad edits, back up the files and
  remove only your hunks. When your commit touches paths with existing changes, commit those first as a separate
  checkpoint (temporarily revert only your hunks, or stash your own paths), then commit yours; do it instead of
  skipping the commit or stopping to report. Never bypass hooks (`--no-verify`, `-c core.hooksPath=...`), except for
  rewrites that change only commit messages (trees unchanged).
- Remove scratch output you generate (`__pycache__`, caches) or add it to the repository's `.gitignore` before
  finishing; never leave it untracked.
- Delete files or directories only with `gio trash`, never `rm`; and only when deletion is needed (overwriting or
  leaving ignored scratch output is not a reason). Paths under `/tmp` (scratchpad, test output) use
  `tmp-rm [--dry-run] [--] /tmp/PATH...` instead: absolute `/tmp/a/b` paths without `.` or `..`, tmpfs only, symlinks
  are unlinked, never followed.
- Bulk move/delete loops: print the selected set first (dry run) and check every keep-filter on it; pass data-derived
  patterns after `-e`/`--` so a leading `-` is not parsed as a flag (a failing filter must keep, not select).
- Read relevant code first; plan multi-file changes. For remote code that needs cross-file tracing or history, clone
  or reuse a local checkout instead of fetching files one by one.
- Prefer the simplest maintainable general solution satisfying the whole invariant over a smaller diff or
  symptom patch. No overengineering: aim for the 80% result that takes 20% of the effort; do not spend 80% of the
  effort on the last 20% (rare reruns, unlikely edge cases, exact behavior of deprecated or legacy input), and
  report such cases instead of handling them unasked. Size an edge case by its effect on users (how large, how
  often), never by the mere fact that behavior differs; mention a negligible one in one line, without calling it a
  problem or proposing a fix. This sizing covers existing behavior and input only: a behavior change your own
  refactor introduces is a defect; fix it before reporting.
  For bug/performance fixes, name the invariant and every gate enforcing it. Performance work
  starts from a measured breakdown of the whole wall time (every step, queue waits, cache hit rates and miss
  reasons), works largest share first, and reports the shares left unaddressed. Judge a change's gain as absolute
  time on the current baseline, never by a percentage taken on another baseline; measure a removal of performance
  code the same way before publishing it.
- Among correct general solutions, minimize the whole diff's LoC, tests, fixtures, and docs included, while keeping the
  tests the verification rules require; needless wrappers, abstractions, duplication, and fixture churn are defects
  (YAGNI). Before every commit, after the last edit, run `git diff --shortstat <base>...` and read the whole patch
  (`git diff <base>...`) in calls before the commit, review the whole diff for correctness, and make one shrink pass
  (setup an existing helper covers, assertions another test already makes, one-use wrappers, comments restating code,
  CLI or helper layers a direct call replaces, new names or text that widen a Markdown table and re-pad its rows),
  then measure again; passing tests do not end the work. A user asking to
  cut LoC means this pass was skipped (hook `commit_gate.py`). For a long-lived branch, write a
  diff budget into its goal before the first commit, report `git diff --shortstat <base>...` at each milestone, and redesign when over budget. The budget is a
  number of added lines sized to the measured gain or the defect, tests and tooling included; write it into every
  lane brief and send an over-budget result back instead of accepting it. Do not commit
  generated output. Before repeating a change per screen, module, or type, try one adapter at the shared layer. Keep
  features that a branch's purpose does not need on a separate branch. A test change adds no production code: build
  fixtures and helpers in the test tree. If a test can reach the state only through production code, stop and ask.
- Do not reinvent infrastructure (parsers, protocols, serialization, formats): use the repository's existing
  dependency or an established maintained library; hand-roll only with a recorded reason no library fits.
  Before writing a reader or parser, search the repository for readers of the same kind (other unit types, the
  file you edit), not only one similar-looking precedent. Read the reader's whole body and every constructor
  parameter, and model a new type on its siblings (same header layout, same place, same helpers). A gap in the
  existing reader (integers only) is a reason to fit your data to it, never a license for a new parser or a
  wrapper that bolts on its own branch.
- Preserve requested content, comments, dependencies, platform support, validation, fallbacks, and safety paths unless
  removal is requested or proven unreachable.
- Never invent source data; check linked detail pages before calling data unavailable, and mark missing data as
  unavailable. Mirror media with the exact asset, role, and crop.
- Data, config, fixture, and artifact files hold only the requested schema/data, no provenance or commentary.
- Edit generators, not generated files.
- Use repository commands, presets, and formatters as the contract; investigate failures instead of bypassing them.
  Run the hook's file-scoped formatter before validation.
- When you add or find a command a person would likely run (build, install, launch, test loop), add it to the
  repository's justfile up front with a one-line comment, instead of only giving it in a reply.
- On CI failure after an intentional behavior change, check for stale expectations first.
- Verify facts with diagnostics before explaining them; read code/docs before giving exact shortcuts or menu paths.
  For an unfamiliar name or term, search the exact term first; if results are empty or off-target, retry with the
  context the user gave (franchise, domain, source), use WebSearch `extended`, and open the most authoritative hit
  (wiki, official page) before answering. Never fill a gap with an inferred meaning; if a guess must be given, label it
  unverified.
  For rights or ownership claims, verify current primary sources and distinguish ownership from development and
  distribution licenses before applying a company's policy to another party's product.
- UI: minimal; no explanatory copy, branding, or motivational text; no border radius, gradients, or animation unless
  requested; no generic state class names shared across components.
- Scripts you write outside a repository's own tooling (setup, IPC reproducers, validation, cleanup, one-off tools)
  use a traditional scripting language (bash, fish, Python, TypeScript), whichever is simplest for the job; use a
  single-file Cargo script (`cargo +nightly -Zscript <file>.rs` with a `---` frontmatter manifest) only when the
  task needs Rust. Repository code and tooling keep the repository's language. Missing APIs/permissions do not
  authorize an interpreter switch inside a repository's own tooling; use a compatible bounded native utility or
  report the blocker.
- XDG paths; add needed env vars to `~/.fish/config/conf.d/xdg.fish`.

## Coding conventions

- In every language, a new function with 3 or more parameters takes one options struct (TypeScript: options
  object); a repository rule with a higher limit does not relax this. Leave existing signatures as they are.
- Unless the repository differs: functional style, C++ structs, single-line arrow functions, readable ternaries.
- Rust: edition 2024 in every crate and Cargo script manifest, never 2021 (a repository on 2021 is migrated with
  `cargo fix --edition`).
- Preact: `@preact/signals` or deepsignal; hooks only when required.
- YAML: inline short maps/lists (`env: { FOO: bar }`).

## Verification loop

- Prefer TDD with meaningful behavior tests (boundaries, negative paths, adjacent regressions); no tests that only
  mirror a reversible low-impact change. Match each test name to the production oracle it checks. A change that
  turns a feature off or limits it (an early return, a block) needs a test of the wrong end state the old behavior
  produced (same scenario with and without the feature); a test that asserts the new limit, a log string, or a
  reviewer's guess is not evidence of a defect.
- Bug fix with a reproducer: run the focused test on the unfixed code and see it fail, then make the same test pass.
  Put the test and the fix in one commit. Split them only when really needed. Never bypass hooks.
- Iterate on the narrowest check that covers the change (one test file, one capture). Run the full suite once on the
  final formatted bytes, not after every edit; reuse a passing result when its inputs have not changed. A command that
  exits 0 with no output is complete.
- Long runs (suites, captures, builds, workers): run each as a transient unit, as a tracked background task:
  `flock $XDG_RUNTIME_DIR/<group>.lock systemd-run --user --quiet --wait --collect --slice=bnwork.slice
  --unit=<label> -p RuntimeMaxSec=<limit> -p MemoryMax=<limit> -p MemorySwapMax=0 -p StandardOutput=append:<log> -p StandardError=append:<log> <script>`
  (one lock file per shared resource serializes the group; the limit excludes lock wait; the exit code is the job's,
  1 on timeout; the memory limit is a measured or generous bound well under the machine's RAM, so a runaway job dies alone
  instead of taking other sessions' work; test data never asks for huge sizes to prove a missing bound, use the smallest
  size that shows it). Watch with `systemctl --user list-units '<prefix>*'` and the log; meanwhile do independent work. Never
  wait with `sleep` chains, timeout-capped polls, or name/pattern checks (`pgrep -f` matches its own shell; `pgrep -x`
  sees other worktrees). Otherwise, wait on an exact PID (`waitpid <pid>`) or output file (`inotifywait`); a waiter must also end when its job exits or fails,
  never only on an expected output string. Before reporting or accepting a delegated task, stop its leftover background
  shells and processes. Likewise stop
  only processes you started, by the PID or unit recorded at launch; never kill by name, pattern, or binary path.
- Before fanning out a new command shape, run one minimal instance and confirm it produces its expected output.
  "Running" is not progress: once a job exceeds its expected duration, check observable progress (output growth,
  CPU time, log lines) and kill, fix and requeue a stalled job immediately.
- Filter long logs to failures and the summary line before reading them.
- Observable results beat exit codes. Stop desktop automation on compositor timeouts or capture permission errors;
  investigate read-only instead of retrying another backend. Validate the exact changed behavior on a build of the target revision; for
  reported gameplay, UI, visual, data, or media issues, reproduce the reported state through the production path,
  capture it before and after, and inspect the capture at the reported and adjacent viewports. A passing unit test is
  not evidence that a reported symptom is gone.
- Failed, skipped, and errored tests, and runs that selected zero tests, never count as passing. Call a failure pre-existing only after reproducing it on
  the base revision. Fix failures in touched files before completion. A flaky test you meet (it fails without
  relation to the change) is a defect: find its cause, fix it on its own branch from the default branch, and open a
  PR in the same task; a rerun only unblocks the current PR.
- For CI, release, platform, build, or live-site changes, run the matching real workflow (a fork or sandbox counts) on
  the final revision, including every edit, retry, and failure path, before opening or updating a PR as ready. Naming
  an unverified path is a blocker report, not completion. Test doubles of external APIs copy response shapes from a
  real response or the official schema, never from the code under test.
- Isolate Git fixture subprocesses from inherited `GIT_*` variables and user/global config.
- Web projects: test with `playwright-cli`; set up a `prek` pre-commit hook (format, lint, types, tests) when
  configuring a project's test workflow. Deno: follow the Deno testing, snapshot, and fast-check docs.
- Never let an automated run open a window on the live desktop: prefix every command that can start a game or GUI app,
  wrappers and test recipes included, with `env -u WAYLAND_DISPLAY -u DISPLAY`. Load `gui-capture` before a run that
  needs rendered frames, screenshots or recordings.
- Review the final diff against the acceptance criteria for contract compliance, correctness, and needless machinery,
  and check every output and consumer of the changed component (logs, annotations, comments, UI), not only the one
  reported. Every behavior a commit message claims needs a test in that commit that exercises it.

## Git and completion

- Commit validated changes before the final response unless forbidden, read-only, or your own
  validation fails; otherwise state why not. Existing uncommitted changes, even in files you touched, never skip the
  commit: checkpoint them first (Implementation). When the push remote belongs to the user's GitHub account
  (`gh api user -q .login`) or the repository sets `git config claude.pushDefaultBranch true`, pushing committed work to its default branch is authorized without asking; push before
  the final response, after the review gate below, and report the pushed range or the blocker. Unpushed commits from
  other sessions in that range do not block the push; the review covers them too.
- Atomic conventional commits, one concern each (`build` for build systems, dependencies, packaging; `perf` for a
  change whose measured result is game or program speed, also when it undoes a slowdown; use `ci` or `build` for
  CI or build speed); short specific
  subject; body only for essential rationale as bullets. Keep wrapper-added trailers (`Assisted-by`); add no other
  model attribution. Work taken from another repository or fork is a port: from the first commit, link its source
  PRs, add a `Co-authored-by` trailer per source author, and use the repository's port marker (BN: `port` scope; BN
  hook `.git/hooks/check_port_credit.py`). Pad Markdown table columns in commit, PR and issue text so they line up raw in `git log`
  (`deno fmt --ext md -`; hook `md_table.py`).
- Before each commit, check `git status --short` and `git diff --cached --name-status`; abort if unrelated or
  user-owned paths are staged. Commit and amend by path (`git commit [--amend] -- <paths>`), because the user or an
  editor can stage files after that check. `git add` a new file first, and name both paths of a rename. Git commits the
  whole working copy of each path, so check `git diff HEAD -- <paths>` for edits that are not yours. Amend only a
  message with `git commit --amend --only`. Finish a merge, cherry-pick, or revert without paths. Verify `HEAD` before
  amend. Read `git show --stat HEAD` before claiming a commit or pushing it, and push in a later call.
- Never run `git restore`, `git checkout --`, or `git reset --hard` on tracked files the user did not name. Force-push
  PR branches on any remote with `--force-with-lease` (pinned to the expected remote SHA); on the default branch only
  on a remote the user's GitHub account owns, or with `git config claude.forcePushDefaultBranch true` (`force_push.py`).
  Reverts name the commits and the reason.
- Before publishing, squash your iterations of one concern into one commit. Follow-up fixes and review changes to
  your own open PR are such iterations: fold each into the commit it fixes and force-push, never push them as new
  commits, unless the user asks for a separate commit. Never amend or squash into a commit
  another author wrote; add yours on top (hook `amend_author.py`). Before opening a PR, after each later
  push to it, and before pushing to a default branch, run an independent correctness review of the unreviewed range
  and fix confirmed findings first.
- Report exact validation evidence and blockers; claim no runtime, deployment, or live success you did not observe.
- After a fix, lead with `Why it happened` and `How it was fixed`.
- Load `personal-repo` before creating a git repository (AGPL-3.0 license) or writing a personal repository's README.
- Branches: `{type}/{issue-number}/{slug}` or `{type}/{slug}` from `upstream/main`, else `origin/main`. Create and
  remove worktrees with `git gtr` (`git gtr rm <branch> --delete-branch`; check `git gtr version` before installing).
  gtr defaults to the remote default branch, so a lane building on local commits starts with
  `git gtr new <branch> --from-current`; pass the lane its worktree path.

## GitHub and PRs

- Use `gh`. Never comment on GitHub unless asked. Judge whether a PR touched a file from its file list and diff.
- Every code review (PR, branch, diff; own or another author's) checks each hunk for correctness and from seven more
  perspectives, and reports findings per perspective: reviewer readability (a reviewer can follow the change from the
  title, body, and commits alone: one concern, commits that read on their own, no unrelated reformat, rename, or
  move churn mixed in, a size the reviewer can read in one sitting), LoC (the shrink-pass items), edge cases
  (boundaries, empty and negative input, overflow, persisted or stale state; exact behavior of legacy or deprecated
  input is a one-line note, never a fix item), code readability (every rule of the
  repository's `AGENTS.md`/style guide and of Coding conventions here, checked rule by rule against each added or
  changed signature and call site, the options struct rule against new functions only; run
  `~/.config/claude/hooks/options_struct_scan.py <diff>` and report every hit as a finding), doc comments (read
  each new or changed doc comment as a caller who has not seen the body: it says when to call the function and why,
  what each parameter means, the result for full, empty, and rejected
  input, and gives an example; it never restates the signature or sends the reader into another function's body),
  long-term architecture (layering, duplicated paths, conventions every caller must remember, churn in widely used
  interfaces), testability (a test per claimed behavior, required test comments). This per-perspective report goes to
  the user. Findings follow the verified-claims rule in Policy, checked on the current head (fixes checked against
  `#include` lines, existing sibling patterns, data). Answer intent questions from code and data yourself, name the
  concrete case each requested test covers, and drop findings that fail this check. Right before you send a PR review report or post a comment, read the PR head again
  (`gh pr view <n> --json headRefOid,commits`). If `headRefOid` differs from the commit you reviewed, review the
  changes since that commit and update the findings first.
- Before you approve or merge another author's PR, review the whole PR diff for correctness, also when the request
  names only a CI condition ("approve if tests pass"). A review of only your own fix commits on the PR does not
  count. If you find a defect, report it and do not approve (hook `review_before_approve.py`).
- When asked to open/update a PR, finish and report the URL or the exact blocking command and output.
- Before opening a PR, measure every claim its title and body will make on the final bytes: a speed claim needs
  the before/after table with a gain above noise, and a change on a hot path (a per-tick step, a loop over
  monsters or submaps) needs a timing even when it is a fix. Drop a claim that measured at or below noise, and
  open the PR as a draft while any measurement, capture, reviewer finding, or user question for it is pending
  (hook `pr_writing.py`).
- One PR per change a reviewer judges on its own (a standalone fix, a different risk or owner). Work steps, lanes,
  issues, and commits are not PR borders: fixes of one defect or changes of one kind share a PR. Before opening
  more than 3 PRs for one goal, show the user the split with additions per PR (hook `stack_size.py`).
- Load `pr-writing` before writing or editing a PR title or body, or an existing issue body.
- Before pushing a reordered stack, retarget each open PR's base first and check that no pushed base tip contains
  an open PR's new head; GitHub marks that PR merged, and it cannot be reopened.
- After opening a PR, push follow-ups only when asked. After every push to a PR you opened, watch its checks without
  spending tokens: one tracked background shell that exits only on the result
  (`gh pr checks <pr> --watch --fail-fast --interval 600`), never model-turn polling. For CI auth failures, compare
  the same step on recent PRs first.
- In the body of a BN PR (`cataclysmbn/Cataclysm-BN`) whose commits each hold one concern that must stay separate
  on main (a batch of fixes, or a docs migration split into delete, build and link-fix commits), write "please
  rebase merge.". After `gh pr create` or `gh pr ready`, hook `auto_merge.py` enables rebase auto-merge for such
  a PR only; never set squash auto-merge. If the hook reports a failure, fix the cause and run its rerun command.
  Agents without this hook run `gh pr merge <n> --auto --rebase` themselves while such a PR still needs review.

## Writing

- Write for the reader, never as a summary of your session or diff. Answer the reader's questions in order: what is
  wrong (the symptom they see), why (the cause, only when the symptom does not make it obvious), what changed, how
  to see it. Never make a thing the actor of a verb (`the check applies only to closed doors`, `a vehicle keeps the
  lock`, `button clicks the image`): write an imperative (`click the image button`, `skip door lock check while the
  door is open`), or make the player or a person the subject. A thing may still `break` or `fail` in a symptom
  (`iso tileset breaks when ...`). Active voice never licenses a thing as the actor. Use
  the words the reader sees: menu labels and on-screen names, not option keys, globals, or names you coined while
  debugging. Leave out side changes, checks you made for yourself, and unrelated defects you found. Before sending,
  reread each sentence as that reader without the diff; rewrite or drop any it cannot follow.
- English prose for people (PRs, issues, docs, release notes, explanations, commit bodies, code and test comments):
  ASD-STE100 Simplified Technical English; short sentences, one fact or instruction each, active voice, approved common
  words, numbered steps for sequences. STE allows technical names and verbs: in text for readers of that code, keep its
  identifiers and domain terms (`memory_istream`, submap, z-level) instead of paraphrasing them into vague common words;
  keep `a` and `the` where English needs them; define a term only when
  a newcomer to that code cannot infer it. Use easy-to-follow examples; a test comment says what
  it checks, why, and how, with the concrete input and expected result (`skips "a", reads "a" in a second reader`).
  In a regression test comment, link the issue it reproduces, if one exists.
  When the user points to a model text (the branch's commit messages), match its structure and density.
- Docs, issues, PRs, release notes, and skills: terse, actionable, link sources instead of copying, no process
  provenance or unmeasured statistics, no statements of absence (no test, no link, not shown, unknown) unless the
  reader would otherwise assume the thing exists and act on it. Include direct related links when they exist.
- Before saving or sending prose you wrote (README, docs, issue forms, UI and error strings, comments, commit and PR
  text, replies, and text in code: test names, assert, and log messages), load `humanizer` (for Korean,
  `korean-humanizer`), follow its full process, and rewrite every tell, e.g. summary sections restating the intro,
  closers that only name a reference or the point, meanings the source does not state, bold-label bullet lists; hooks
  `prose_gate.py` and `commit_gate.py` enforce this.
- Bug reports: symptom and related link first, then repro, environment, logs. Performance PRs and commits: before/after table with a
  speedup column (`3.08x (-68%)`; hook `md_table.py`).
- Images committed to a repository (README previews, docs): WebP at quality 50-75.

## Tools and environment

- Check a tool's canonical invocation before installing or cloning it.
- Prefer `xh`, `rg --heading`, `fd`, `fzf`, `gh`, and `playwright-cli`. Check `/llms.txt` for web research.
- Never run `grep` (denied), including `grep -q` tests in conditionals and pipes; use `rg` (`rg -qxF` for exact-line
  tests). Before sending a shell command, scan it for `grep`.
- Never scan from `/` (`find /`, `bfs /`) without pruning `/run/user` and other FUSE mounts; scope to a known directory. A scan stuck in FUSE D state makes `systemctl suspend` fail.
- The user's shell is fish: commands for the user avoid Bash-only syntax (`$'...'`, heredocs); use `--body-file`
  for multiline GitHub text.

## Delegation

- Load `delegation` before spawning a subagent, messaging another agent, dispatching or merging lanes, or handing off
  a summarized session. Briefs and agent-to-agent messages are English.

## Claude Code

- Plan with acceptance criteria, then implement directly. Use the `implementer` agent or other subagents only when
  asked or for independent parallel work (`fanout`). Delegate investigation or review only when requested or
  independently required. A plain "code review <target>" request means review it yourself in the main session; do
  not invoke the forked `code-review` skill or any subagent unless the user types `/code-review` or asks for one.
- Delegate research (web, GitHub, docs lookups) and really simple, safe work to a `haiku` subagent, and simple work
  Sonnet can handle to a `sonnet` one, instead of doing it in the main session; set `model` on every Agent call (unset,
  it falls back to `CLAUDE_CODE_SUBAGENT_MODEL`, sonnet) and keep Opus for hard correctness or design work. Reviewers
  run only on `opus`, never `haiku` or `sonnet`. The task picks the model, never slot
  availability: when the Sonnet cap is full, queue the task instead of upgrading it to Opus.
- Open or edit PR titles and bodies only through the `pr-writer` agent on `opus` (no `model` override; hook
  `pr_writing.py`); its brief is facts only: repo, PR number or branch and base, linked issues, capture URLs with what
  each shows, local test result.
- Fable (Mythos-class) sessions plan and do not implement unless the user asks; load `fable-handoff` when the plan is
  settled.
- A prompt that starts with `소 ` or `하 ` asks for its task to run in a `sonnet` or `haiku` subagent (the
  `UserPromptSubmit` hook in `claude/settings.json` injects this).
- Local parallel lanes use Agent `isolation: "worktree"`; user settings set `worktree.baseRef: "head"`, so lanes
  start from local HEAD. Branches to push or open a PR from use gtr with the naming rule above.
- When the main session starts working in a git worktree, load `enter-worktree` first.
- Commands in `sandbox.excludedCommands` (`gio`, `systemctl`, `systemd-run`, `flock`, `gh`, ...) leave the sandbox
  only when the Bash call is that command alone: no `cd`, `;`, `&&`, or pipe; use absolute paths. Inside the sandbox,
  `gio trash` fails with EXDEV because each writable path is its own bind mount.
- Keep `.claude/context/working-notes.md` (the compact-restore hooks re-inject it after every compaction) current
  as a handoff: after each commit, decision, or job launch, rewrite it with the goal, decisions and rejected options,
  commits, running job IDs, remaining work with blockers, and the next command (`/checkpoint` format, no secrets).

### Compact instructions

When compacting (manual or automatic), write the summary as a handoff a fresh session can act on without the
transcript: the user's goal and standing rules quoted verbatim, decisions with rejected options and reasons, commits
(hash and subject), uncommitted changes by path, running jobs with IDs and log paths, remaining work with blockers,
unanswered user questions, and the exact next command. Mark unverified claims as such.
- If a background agent stalls or returns empty, compare a small read-only task in a new session with
  `CLAUDE_CODE_DISABLE_BACKGROUND_TASKS=1` before changing settings.
