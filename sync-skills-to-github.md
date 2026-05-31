Sync all skills from ~/.claude/commands/ to ~/personal/projects/skills/ and push to GitHub.

---

## STEP 1 — DIFF

Run via Bash:

```bash
SRC="$HOME/.claude/commands"
DEST="$HOME/personal/projects/skills"

added=(); updated=()

for src in "$SRC"/*.md; do
    fname=$(basename "$src")
    dest="$DEST/$fname"
    if [ ! -f "$dest" ]; then
        echo "NEW: $fname"
    elif ! diff -q "$src" "$dest" >/dev/null 2>&1; then
        echo "MODIFIED: $fname"
    fi
done
```

If there are no NEW or MODIFIED files, tell the user "Nothing to sync — repo is up to date." and **STOP**.

---

## STEP 2 — COPY

Copy every new and modified `.md` file from `~/.claude/commands/` to `~/personal/projects/skills/`. Do not delete any files in the destination.

---

## STEP 3 — SHOW PLAN AND WAIT FOR APPROVAL

Before running any git command, tell the user:

- Which files were **added** (list them)
- Which files were **updated** (list them)
- The exact **commit message** you plan to use, e.g.:
  `sync skills: added sync-skills-to-github.md, updated hn-digest.md`

Then **stop and wait for the user to confirm** before proceeding. Do not run git commands unless the user explicitly says to proceed.

---

## STEP 4 — COMMIT (after approval)

```bash
cd ~/personal/projects/skills
GIT_SSH_COMMAND='/usr/bin/ssh' git add -- *.md
GIT_SSH_COMMAND='/usr/bin/ssh' git commit -m "<commit message from step 3>"
```

---

## STEP 5 — PUSH (confirm before running)

Tell the user you are about to push to `origin main` and show the remote URL. Wait for a brief confirmation (a simple "yes" or "go ahead" is enough), then:

```bash
cd ~/personal/projects/skills
GIT_SSH_COMMAND='/usr/bin/ssh' git push origin main
```

---

## STEP 6 — CONFIRM

Show the output of the push and provide the link:
https://github.com/vijayhk94/skills
