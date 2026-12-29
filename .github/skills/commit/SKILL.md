---
name: commit
description: >-
  Audit repository files, development tools, required configuration, Git branch,
  origin remote, staged, unstaged and untracked files, then run the two-commit
  progression changelog workflow. Use when the user invokes /commit or asks to
  audit, commit staged changes, update CHANGELOG.md, and push to origin.
argument-hint: "[optional context]"
user-invocable: true
disable-model-invocation: false
---

# Commit Progression Changelog Builder

Portable project-template workflow for auditing the repository and running a two-commit Git progression workflow:
1. **Primary commit (`<new_commit>`)**: Commit the user's staged changes with their chosen commit message.
2. **Automatic changelog commit (`<new_changelog_commit>`)**: Prepend a 3–4 line Progression Summary and a 3–4 line Keylogger Report to `CHANGELOG.md` and commit it separately.
3. **Push to remote**: Push both commits to the configured Git remote (`origin`).

Commit chain across runs:
`<old_commit_a> --> <old_changelog_commit_a> --> <new_commit> --> <new_changelog_commit>`

---

## Safety Rules

- The audit is read-only. Never modify files, the Git index, branches, remotes, or Git configuration during the audit.
- Never automatically modify, stage, or commit files before explicit confirmation.
- Never run destructive Git commands.
- Never expose API keys, credentials, tokens, private keys, passwords, or other secrets.
- After the audit, ask exactly: `Commit these files?`
- Wait for explicit confirmation before committing.
- After confirmation, preserve the existing commit, changelog, and push logic.
- Never force-push.
- Never commit `android/local.properties` or secrets.

---

## Step 0: Read-Only Repository Audit

Run every audit check without changing files or Git state.

### 1. Print repository files

Print files inside `Source-Code/`, `apk/`, `assets/`, and `setup/`. Exclude:
- `.dart_tool/`
- `build/`
- `.idea/`
- `*.iml`
- `android/local.properties`

Use a read-only PowerShell command equivalent to:

```powershell
Get-ChildItem -Path Source-Code,apk,assets,setup -Recurse -File |
  Where-Object {
    $_.FullName -notmatch '(\\|/)(\.dart_tool|build|\.idea)(\\|/)' -and
    $_.FullName -notmatch '\.iml$' -and
    $_.FullName -notmatch 'android[/\\]local\.properties$'
  } |
  ForEach-Object { $_.FullName }
```

If a directory is missing, report `MISSING` for that directory and continue.

### 2. Check development tools and configuration

Check each item and show `PASS` or `MISSING`:
- Flutter: `flutter --version`
- Git: `git --version`
- Python: `python --version`
- ADB: `adb version`
- OpenCode installation: `opencode --version`
- OpenCode configuration: `opencode.json`, `setup/AGENTS.md`, `setup/COMMIT_COMMAND.md`, and the existing OpenCode skill path
- Copilot skill: `.github/skills/commit/SKILL.md` and `scripts/update_changelog.py`

For installation checks, report the command result without exposing environment variables or credential-related output.

### 3. Verify required repository files

Verify:
- `.github/skills/commit/SKILL.md`
- `.github/skills/commit/scripts/update_changelog.py`
- `setup/AGENTS.md`
- `setup/COMMIT_COMMAND.md`
- `opencode.json`
- `setup/keylogger/Windows/logs/.gitkeep`
- `CHANGELOG.md`

Show `PASS` or `MISSING` for each file.

### 4. Check Git state

Run read-only Git commands:
- Current branch: `git branch --show-current`
- Origin remote: `git remote -v`
- Staged files: `git diff --cached --name-only`
- Unstaged files: `git diff --name-only`
- Untracked files: `git ls-files --others --exclude-standard`
- Full status: `git status --short --branch`

Do not run `git add`, `git reset`, `git checkout`, `git clean`, `git commit`, `git push`, or any destructive command during this audit.

### 5. Display complete audit report

Display:
1. Repository structure and printed file list
2. Development tools status (`PASS` / `MISSING`)
3. Agent configuration status (`PASS` / `MISSING`)
4. Required-file verification (`PASS` / `MISSING`)
5. Git branch, origin remote, staged, unstaged, untracked, and full status
6. Issues requiring attention (missing files/directories, uncommitted changes, missing tools/configuration, secrets risk)

Then ask exactly:

`Commit these files?`

Wait for explicit user confirmation before proceeding. Never automatically stage or commit files during the audit.

---

## Step 1: Pre-Flight Gate Check (Staged Files)

After explicit confirmation, run:

```bash
git diff --cached --name-only
```

If nothing is staged, stop immediately and ask the user to stage files with `git add` first. Do not stage files automatically.

## Step 2: Resolve Previous Hashes and Analyze Changes

1. Resolve `<old_commit_a>` and `<old_changelog_commit_a>` from `HEAD` (and `HEAD~1` if `HEAD` is a `docs(changelog):` commit).
2. Inspect `git diff --cached --stat` and `git diff --cached`.
3. Inspect the newest `.log` file in `setup/keylogger/Windows/logs/` (reconstructing backspaces and line breaks) and compare it against the staged changes.

## Step 3: Prompt for Commit Message (Required)

List the staged files briefly and ask:

`What commit message would you like to use for this commit?`

Wait for the user's reply before committing.

## Step 4: Create Primary Commit (`<new_commit>`)

1. Ensure `CHANGELOG.md` is unstaged (`git reset HEAD CHANGELOG.md`) so it stays in its own commit.
2. Commit staged files: `git commit -m "<user_commit_message>"`
3. Capture `NEW_HASH` (`git rev-parse --short=7 HEAD`) and current IST timestamp (`YYYY-MM-DD HH:MM:SS IST`).

## Step 5: Prepend Progression Section to `CHANGELOG.md`

Prepend immediately below the `---` divider under `# Changelog`:

```markdown
## [<new_commit>] - <YYYY-MM-DD HH:MM:SS IST>

- **Progression**: `<old_commit_a>` --> `<new_commit>`
- **Old Commit Hash**: `<old_commit_a>`
- **New Commit Hash**: `<new_commit>`
- **Timestamp (IST)**: `<YYYY-MM-DD HH:MM:SS IST>`
- **Commit Message**: `<user_commit_message>`

### Progression Summary
<3 to 4 simple, plain-English lines summarizing what changed.>

### Keylogger Report
<3 to 4 simple, plain-English lines comparing the latest .log file in setup/keylogger/Windows/logs/ with the commit.>

---
```

If a prior changelog commit `<old_changelog_commit_a>` exists, format Progression as `` `<old_commit_a>` --> `<old_changelog_commit_a>` --> `<new_commit>` ``.

The bundled helper script remains available:

```bash
python .github/skills/commit/scripts/update_changelog.py \
  --changelog CHANGELOG.md \
  --from-git \
  --summary "<3-4 line summary>" \
  --keylog-comparison "<3-4 line keylogger report>" \
  --auto-commit \
  --auto-push
```

The helper's `--auto-commit` and `--auto-push` actions run only after explicit confirmation and the required commit-message prompt.

## Step 6: Create Separate Changelog Commit (`<new_changelog_commit>`)

```bash
git add CHANGELOG.md
git commit -m "docs(changelog): record progression for <new_commit>"
```

## Step 7: Push to Remote

```bash
git push -u origin HEAD
```

Report the new commit hash, changelog commit hash, push status, and added `CHANGELOG.md` section to the user.
