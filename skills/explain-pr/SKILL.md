---
name: explain-pr
description: Writes the story of a pull request for its reviewer, shaped by the PR's size and kind (intent, a reading order as deep links into Files changed, risky areas and mechanical changes, the agent's unprompted choices to challenge, what was and was not checked, a Mermaid diagram when it earns its place; a fix gets symptom, cause and fix instead) plus an author's review of 2 to 8 comments on the key lines. Every link and every line is checked against the diff. Previewed inside GitHub as a review draft only the author can see; published only after explicit agreement. Run it at the end of a dev session, in the conversation that wrote the code.
argument-hint: "[preview|publish|auto] [base-branch]"
---

# explain-pr — explain a pull request to its reviewer

Goal: a human reviewer should understand in a few minutes **why** the code looks the
way it does, **in what order** to read it, and **where** to concentrate. The code was
often written by an agent, so the story has to make the choices the agent made on its
own visible, so they get reviewed as such.

Two rules override everything else:

1. **Everything is checkable.** Every claim about the code points at precise lines of
   the diff. A claim that cannot be tied to a line visible in the diff is either
   rephrased (as a claim about intent, without pretending to describe the code) or
   dropped.
2. **Nothing ships without agreement.** The default mode is preview, dropped into the
   PR as a review draft only the user can see. Dropping that draft, creating or
   editing a PR, submitting a review: each one waits for an explicit "yes" from the
   user in the chat, for that action.

Arguments: `preview` (default) stops at the review draft. `publish` carries on to
publication, still asking for confirmation before anything goes out. `auto` is sent by the
hooks: see "Auto mode" in § 6. `light` or `full` picks the mode (see below); without it,
the mode is `git config explain-pr.mode`, else `full`. Any other argument forces the base
branch.

**Light mode** keeps only what the diff cannot tell: the story in the description, no line
comments. It suits a repository where another reviewer (a CI agent) already comments on the
lines, or where published notes would open threads that block the merge. In light mode:

- the description has three sections only: **Intent** (or Symptom, Cause, Fix for a
  `fix`), **To challenge** and **Checked**. No reading order, no "Where to look", no
  diagram, no "Check it locally";
- § 4 is skipped: `review.json` has `"comments": []`, and `check.py` gets `--light`;
- the draft (§ 6) is the story alone, as the body of a pending review;
- publishing (§ 7) is the description only. The draft is then discarded, never submitted,
  so nothing opens a thread;
- once the description holds the story (between the `explain-pr` markers), there is no
  draft: it would only repeat the description, and the hooks stay quiet. A later update of
  the story is a publication, run by hand (`publish light`) and confirmed;
- when you write a PR description yourself (`gh pr create`), put the story between the
  markers: that is how the hooks know it is already there.

**PRs opened by a bot** (`gh pr view N --json author -q .author.is_bot` is `true`) are not
narrated in auto mode: their description was not written in a conversation you can read.
The hooks already skip them.

The hooks only act in a repository where the user opted in with
`git config --bool explain-pr.enabled true`. A manual run is never gated: if the user types
the skill themselves, do the work, whatever the flag says.

## Scripts

They live in this plugin's `scripts/` directory. **`CLAUDE_PLUGIN_ROOT` is not available
here** — it is exported to hook processes, not to a skill's Bash calls — so resolve the
directory **once**, as the first command of the run, and then use the absolute path
literally in every later command:

```bash
SCRIPTS=$(ls -d "$HOME"/.claude/plugins/cache/*/explain-pr/*/scripts 2>/dev/null | sort -V | tail -1)
[ -n "$SCRIPTS" ] || SCRIPTS=$(ls -d "$HOME"/.claude/skills/explain-pr/scripts 2>/dev/null)
echo "${SCRIPTS:-NOT_FOUND}"
```

The installed plugin lives at `~/.claude/plugins/cache/<marketplace>/explain-pr/<version>/`,
so the path moves on every version bump; `sort -V | tail -1` picks the newest. This
deliberately ignores `~/.claude/plugins/marketplaces/<marketplace>/`, which is a full clone
of the repository and holds a second copy of `scripts/` that the installed plugin does not
run.

In `auto` mode the hook passes the directory in its message. Use the path it gives and skip
the resolution entirely.

If the resolution lands on the `~/.claude/skills/` fallback, the plugin is not installed and
these are leftovers from a personal-skill install: **say so in one line** before carrying on,
so the user knows which copy is running. If it prints `NOT_FOUND`, stop and say the scripts
are missing.

- `anchor.sh <owner/repo> <pr> <path> <line> [R|L] [end_line]` → deep link URL. The
  anchor is `diff-<sha256 hex of the path>` (`shasum -a 256`), then `R<n>` (new file)
  or `L<n>` (old one). `anchor.sh --hash <path>` gives the hash alone.
- `check.py map --base B --head H [--files globs…]` → per file: hash, added lines,
  lines visible on the R side.
- `check.py check --base B --head H --repo o/r [--pr N] --body f.md --review f.json [--light]`
  → checks every link and every comment (none allowed with `--light`), and prints the line of code being targeted.
- `review.py find|draft|submit|discard --repo o/r --pr N …` → the GitHub review draft
  (PENDING): drop it, submit it as COMMENT, or delete it.
- `hook.sh` → the PostToolUse (Bash) hook, registered by this plugin's
  `hooks/hooks.json`. After `git push` / `gh pr create` on a branch with an open PR, it
  asks Claude to run this skill in `auto` mode. Nothing to wire up by hand.

## 1. Place the branch

In the current repository:

```bash
git branch --show-current
gh repo view --json nameWithOwner,defaultBranchRef -q '.nameWithOwner + " " + .defaultBranchRef.name'
gh pr view --json number,url,state,baseRefName,headRefOid,body,title 2>/dev/null
git status --short
```

- **Base**: the PR's `baseRefName` if it exists, else the argument, else the
  repository's default branch. Work against `origin/<base>` after
  `git fetch origin <base>` (that is the merge base GitHub displays).
- **Head**: `HEAD`. If a PR exists and `headRefOid` ≠ `git rev-parse HEAD`, GitHub's
  line numbers will not be the local ones: say so, and offer either to push first
  (with agreement) or to work on `headRefOid` (`--head <sha>` for the scripts,
  `git fetch` if needed).
- Uncommitted changes: they are neither in the diff nor on the PR. Mention them in one
  line, do not describe them.
- PR number: the existing PR's, else the literal marker `{{PR}}` in links until it is
  created.
- Never create a branch, commit, push or modify the repository in this skill without
  explicit agreement.

## 2. Gather the material

```bash
git log --reverse --format='%h %s%n%b' origin/<base>..HEAD
git diff --stat -M origin/<base>...HEAD
python3 <plugin-dir>/scripts/check.py map --base origin/<base> --head HEAD
```

Then read the diff file by file (`git diff -M origin/<base>...HEAD -- <path>`),
starting with application code, skimming lockfiles, stories, snapshots and generated
files. On a large diff, read the files carrying the logic in full and settle for the
hunk list on the rest.

**Where the intent comes from:**

- **The present conversation** (the normal case): re-read what was asked, the options
  considered and then dropped, the constraints the user set, the bugs hit along the
  way, what the agent decided without being told. This is the most valuable material:
  it exists nowhere in the code.
- **No conversation** (skill run cold, a test, another session): fall back on the diff,
  the commit messages and any existing PR description. Say so at the top of the preview
  ("Context reconstructed from the diff and the commits, without the dev conversation"),
  leave out the "To challenge" section, and limit "Checked" to what the commits or the PR
  attest. Never invent a dropped option or a test that was run.

## 3. Write the description

In English, direct tone, short sentences, no superlatives.

**Pick the shape first**, from the size and the kind of the PR, then write only the
sections that shape uses. A section with nothing real to say is dropped, never padded:
filler costs the reviewer more than a missing section. There are no minimum counts.

- **Size**: a PR is *small* when it touches about 3 files or 150 lines of logic or fewer
  (lockfiles, docs, stories, snapshots and generated files not counted).
- **Kind**: the Conventional Commits type of the PR title or of its commits; failing
  that, read it from the diff.

| PR | Sections |
|---|---|
| Small, any kind | Intent, Checked. No reading order, no diagram: the line comments carry the rest |
| `fix` | Symptom, Cause, Fix, Checked; Where to look and To challenge only if they have content |
| `feat`, `refactor`, `perf` | Intent, Reading order, Where to look, To challenge, Checked, Diagram if it earns it |
| `chore`, `ci`, `build`, tooling, dependencies | Intent (what changes for the developer), Where to look, Check it locally, To challenge |
| `docs` only | Intent, then the mechanical changes |

All the sections, in their order:

````markdown
<!-- explain-pr:start -->
## Intent

2-4 lines: the need, what the PR changes for the end user or the developer (the effect
first, the code after), and the limit of what it covers.

## Symptom
## Cause
## Fix

(`fix` shape, instead of Intent and Reading order.) Symptom: what the user saw, and when.
Cause: the actual mechanism, with a link to the faulty line. Fix: what changes, with a link.

## Reading order

1. [`path/short.tsx` — what you find there](https://github.com/o/r/pull/N/files#diff-<hash>R42): why start here.
2. …

## Where to look

**Risky areas** — read these line by line:
- [Label](link): the concrete risk (edge case, side effect, performance, security, concurrency).

**Mechanical changes** — skim these:
- `glob/or/files`: the nature of the change (rename, move, stories, lockfile, docs).

## To challenge

- **X rather than Y** ([where](link)): why Y was dropped.

## Checked

- What was run or tried, and where (tests, device, simulator, browser, CI).
- **Not checked**: what was not tried (a platform, a path, a real device).

## Check it locally

```bash
command that shows the change working
```

## Diagram

```mermaid
sequenceDiagram
  …
```
<!-- explain-pr:end -->
````

Content rules:

- **Reading order**: 3 to 8 steps, from the core outwards (types and contracts → logic
  → wiring → UI → tests). Each step is a deep link, preferably to an **added** line
  (`+` in `check.py map`), on the line that gives the file its meaning (signature,
  entry point, key condition), not on the first line of the hunk.
- **Risky areas**: only what genuinely deserves attention, at most 5. Each one names the
  concrete risk, not "worth checking". None is a valid answer.
- **Mechanical changes**: globs or paths with no link. This is the only place a bullet
  may not point at a line.
- **To challenge**: the choices the agent made **without being asked**, for which an
  alternative was considered and dropped (or an obvious one exists that the reviewer will
  think of). Always the form "X rather than Y: why Y was dropped". 0 to 4 entries; with
  none, the section goes. Never here: what the user asked for (that is the Intent), a
  description of what the code does, a choice with no alternative. In no-conversation
  mode the dropped options are unknown: no such section, never invent one.
- **Checked**: from the conversation, what was actually run or tried and where: commands,
  test suites, devices, measurements. "Not checked" names what was not, plainly. In
  no-conversation mode, only what the commits or the PR description attest. If the
  existing PR description already has such a section, skip this one.
- **Check it locally**: one to three commands a reviewer can paste to see the change
  work. Only for tooling, CI and dependency PRs.
- **Mermaid diagram**: only if a flow crosses several files, or if the order of events
  matters (loading, navigation, state). Otherwise, no such section. No diagram that
  restates the file list.
- **One fact, one place.** A "why" that fits on one line goes in a line comment (§ 4), not
  in the description. The description keeps what spans several files or has no single
  line, and may link to the commented line instead of repeating it.
- Build every link with `anchor.sh`, never by hand.
- Do not restate the exhaustive list of changes: the PR already shows it.

If the PR already has a description written by someone: do not overwrite it. The
`<!-- explain-pr:start -->…<!-- explain-pr:end -->` block is **prepended** to the
existing description, or **replaced** if it is already there (skill re-run).

## 4. Write the author's review

2 to 8 comments on the key lines (2 or 3 for a small PR), each explaining the **why** (a
constraint, a bug avoided, an alternative dropped, an invariant to preserve), never the
what that the code already states. One or two sentences, in English. `review.json` format:

```json
{
  "commit_id": "<sha of the PR head>",
  "event": "COMMENT",
  "body": "Author's notes: why the key lines are the way they are. <!-- explain-pr -->",
  "comments": [
    { "path": "packages/x/src/a.ts", "line": 42, "side": "RIGHT", "body": "…" },
    { "path": "packages/x/src/b.ts", "start_line": 10, "line": 18, "side": "RIGHT", "start_side": "RIGHT", "body": "…" }
  ]
}
```

A comment and the description never say the same thing: a one-line "why" lives in the
comment only (§ 3, "One fact, one place").

## 5. Check

```bash
python3 <plugin-dir>/scripts/check.py check \
  --base origin/<base> --head HEAD --repo <owner/repo> [--pr N] \
  --body <dir>/body.md --review <dir>/review.json
```

- Every **ERROR** gets fixed (line outside a hunk, wrong hash, wrong repository) before
  going any further.
- Re-read every `ok` line: the code shown on the right must match what the text claims.
  Otherwise move the link to the right line, or rephrase.
- A **WARNING** about a "bullet with no link" in the risky areas or "To challenge": add
  the link, or rephrase it as intent, or drop it.
- Before dropping the draft, re-read the story once as the reviewer: cut any section or
  entry that only paraphrases the code, the intent or a line comment.
- Eyeball the Mermaid (simple syntax, short labels quoted when they contain
  punctuation).

## 6. Preview inside GitHub: a review draft

The preview is read **in the PR**, not in a file: a review draft (state `PENDING`) is
visible only to its author, notifies nobody, and can be deleted without a trace. The
story is its body, the comments sit on their lines in the Files changed tab, and the
Mermaid and the deep links render there exactly as the reviewer will see them.

The working files (`body.md`, `review.json`) go in
`~/.claude/explain-pr/<owner>-<repo>/<branch-slug>/`, outside the repository. `<branch-slug>`
is the branch name with `/` replaced by `-`. They are not deliverables: do not show them to
the user as the preview.

`review.py draft` writes the narrated head to `last-head` in that same directory, from the
`commit_id` of `review.json`. The SessionStart catch-up hook reads those files to decide
whether the draft is stale, so do not write `last-head` by hand and do not delete it.

1. Ask once: "Shall I drop a review draft on #N, visible only to you?" It is a write to
   the repository, even one invisible to others: it waits for a yes.
2. Then:
   ```bash
   python3 <plugin-dir>/scripts/review.py draft --repo <o/r> --pr N \
     --body <dir>/body.md --review <dir>/review.json
   ```
   GitHub allows only one draft per person per PR: if `draft` finds one, ask whether to
   delete it (`discard`) or to stop.
3. Give the user the link `https://github.com/<o/r>/pull/N/files`. The story shows up in
   the review-in-progress panel ("Finish your review" / "Review changes"), the comments
   on their lines marked *Pending*. Ask them to click one or two reading-order links to
   confirm the anchors actually scroll. Warn them in one line that while the draft exists,
   whatever they type in Files changed (a reply to a thread, a new comment, an `@bot`
   command) joins the draft and is posted to nobody until the draft is submitted or
   discarded.
4. Corrections: edit `body.md` / `review.json`, `discard`, then `draft` again (simpler
   than editing comment by comment).

**Auto mode** (argument `auto`, sent by one of this plugin's hooks): agreement for the
draft is given once and for all by enabling explain-pr on the repository. Three hooks send
it — the PostToolUse one after a push Claude made, the SessionStart one when the PR moved
outside Claude, and the pre-push one in headless mode. All three pass the scripts directory
in their message. So, without asking anything:

1. redo § 1 to 5 against the PR's new head (read the commits added since the last run,
   reuse the previous story from `~/.claude/explain-pr/…/body.md` as a starting point
   and correct it, rather than rewriting everything);
2. `review.py find`, `discard` the existing draft if there is one, then `draft`;
3. finish with one line: "explain-pr draft refreshed on #N (K comments, head
   <short sha>)", or "(story only, head <short sha>)" in light mode, and what changed in
   the story. When the PR has unresolved review threads, add that replies typed in Files
   changed join the draft and stay unsent until it is submitted or discarded.

If an explain-pr review has **already been published** on the PR, do not post comments
again: prepare the description-block update and offer it, because that is a publication
and it waits for a yes. Auto mode never publishes anything. If `check.py` leaves an
error, do not drop a draft: say so in one line.

**No PR** (branch never proposed): no draft is possible. Offer to create the PR as a
draft (`gh pr create --draft`, visible to the team, so explicit agreement), otherwise
fall back on a local preview summarised in the reply.

## 7. Publish (only after an explicit "yes")

Ask for a confirmation that states exactly what will go out: "Prepend the story to the
description of #N" and, in full mode, "Submit the review: K comments visible to everyone".
In light mode, step 2 below is replaced by `review.py discard` on the draft. Then:

1. **Description**: compose `<dir>/body-final.md` = explain-pr block + old description
   (previous block removed), then `gh pr edit N --body-file <dir>/body-final.md`.
2. **Review**: submit the draft with a short body, the story now living in the
   description:
   ```bash
   python3 <plugin-dir>/scripts/review.py submit --repo <o/r> --pr N --id <id> \
     --body "Author's notes: why the key lines are the way they are, see the description. <!-- explain-pr -->"
   ```

**No PR yet**: create the PR first (`gh pr create --base <base> --head <branch> --title
… --body-file …`, branch pushed with agreement), replace `{{PR}}` with its number in
`body.md`, re-check with `check.py --pr N`, then go through the draft (§ 6) before
publishing.

Finish by giving the PR URL and the number of visible comments.

## Known limits

- GitHub collapses large files ("Load diff"): a link into such a file opens the tab but
  does not scroll to the line. For the reading order, prefer lines in small or
  medium-sized files, or warn in the label.
- Anchors depend on the path: a later rename breaks the links. Re-run the skill after
  any push that moves files or shifts the cited lines.
- GitHub allows one pending review per person per PR, and Files changed adds every comment
  its author types to it. With the draft on the PR, a reply to someone else's thread is
  silently held: no notification, no webhook, so a bot command in it never runs. The user
  replies from the Conversation tab, or the draft is discarded first.
