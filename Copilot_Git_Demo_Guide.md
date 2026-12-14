# Git basics: a practical PowerShell walkthrough

**Based on the informal Git demo and command history (11 December 2026)**  
**Audience:** New Git users working in Windows PowerShell  
**Goal:** Reproduce the demonstration, understand *why* each command matters, and safely manage files, branches and repositories.

> **Important distinction:** The demo used a **local bare repository** as its remote, not a hosted GitHub repository. The same Git concepts apply to GitHub, but GitHub requires a separately created hosted repository and its HTTPS or SSH URL. The examples below retain the demo's `master` branch name, folder names and file names. Newer repositories may use `main` instead.

## 1. The mental model: where your changes go

Think of four places:

1. **Working directory:** Files you edit in PowerShell, Notepad or VS Code.
2. **Staging area (index):** The exact changes selected for the next commit.
3. **Local repository:** Committed history stored in the hidden `.git` directory.
4. **Remote repository:** Another repository used to exchange commits, named `origin` in this demo.

The usual flow is **edit → inspect → stage → inspect staged changes → commit → push**. Incoming work flows **fetch → inspect → merge** (or `pull`, which normally combines fetching with integration).

A **commit** records a snapshot locally; **push** publishes commits to a remote. **Pull** brings remote changes into the current local branch. These are separate operations.

| Command | What it does | When to use it |
|---|---|---|
| `git status` | Shows current branch, untracked/modified/staged files and upstream status. | Before and after a change. |
| `git diff` | Shows unstaged changes to tracked files. | Before staging. |
| `git diff --cached` | Shows staged changes against `HEAD`; `--staged` is equivalent. | **Before committing.** |
| `git log --oneline --decorate -5` | Shows five recent commits and branch labels. | To check recent history. |

## 2. Prepare Git and PowerShell

Open **PowerShell**. The demo ran under `C:\Users\git_newbie`. Check that Git is installed and set your author identity (replace the illustrative identity with your own).

```powershell
git --version
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --global --get user.name
git config --global --get user.email
cd C:\Users\git_newbie
```

Git uses the configured name and email in commit metadata. These settings do **not** log you into GitHub. The demo's commit output showed `Git Newbie` and `g.newbie@git.com`; its dates were explicitly set to 2001, so they should not be treated as the real demo date.

| Command | Explanation |
|---|---|
| `git --version` | Confirms the Git executable is available. |
| `git config --global user.name "Your Name"` | Sets the default commit author name. |
| `git config --global user.email "you@example.com"` | Sets the default commit author email. |
| `pwd` | Prints your current PowerShell location. |
| `ls` | Lists files in the current directory (`Get-ChildItem` alias). |

## 3. Create and initialise the first working repository

The demo created `testgit` and initialised it:

```powershell
cd C:\Users\git_newbie
mkdir testgit
cd .\testgit\
git init
git status
```

`git init` creates a hidden `.git` directory containing Git's metadata and history. It does **not** create a remote, publish anything, or automatically track ordinary files. In the demo the initial branch was `master`; if your Git defaults to `main`, either adapt the later commands or explicitly use `git init -b master` when starting a fresh repository.

| Command | Explanation |
|---|---|
| `mkdir testgit` | Creates the working folder. |
| `cd .\testgit\` | Moves into it. |
| `git init` | Makes this folder a local Git repository. |
| `git init -b master` | Creates a new repository with `master` as the initial branch. |
| `git status` | Confirms the repository and reports its state. |

## 4. Create files at the PowerShell prompt

The demo used Notepad to create `test.txt`, then later `test2.txt`, `test3.txt`, `wizzy.txt`, `.gitignore` and `secret.txt`.

```powershell
notepad test.txt
ls
git status
```

If Notepad prompts to create `test.txt`, accept, type some example text and save it. The file is initially **untracked**: Git can see it but has not selected it for a commit.

You can also create a file directly from PowerShell:

```powershell
Set-Content -Path .\test2.txt -Value "Second test file"
Get-Content .\test2.txt
Add-Content -Path .\test2.txt -Value "Another line"
```

These PowerShell commands are alternatives to Notepad, not necessarily the exact creation method used for every demo file. `touch secret.txt` also appeared in the history, but `touch` is not guaranteed to exist in a standard PowerShell installation; `New-Item secret.txt -ItemType File` is a more portable PowerShell choice.

| Command | Explanation |
|---|---|
| `notepad test.txt` | Opens or creates a text file through Notepad. |
| `New-Item secret.txt -ItemType File` | Creates an empty file in PowerShell. |
| `Set-Content .\test2.txt "Second test file"` | Creates/replaces file contents. |
| `Add-Content .\test2.txt "Another line"` | Appends text without replacing existing content. |
| `Get-Content .\test2.txt` | Prints the contents (`cat` is a PowerShell alias). |

## 5. Status, add, staged diff and commit

The demo's first commit was `Test commit`. Run the sequence in `testgit`:

```powershell
git status
git add test.txt
git status
git diff --cached
git commit -m "Test commit"
git log --oneline
git status
```

**What changes at each step?**

- `git status` initially shows `test.txt` as untracked.
- `git add test.txt` copies its current content into the **staging area**. It does not commit or upload anything.
- `git diff --cached` shows precisely what is staged for the next commit, including a new file's contents.
- `git commit -m ...` saves the staged snapshot into **local** history. It does not send it to `origin`.
- `git status` should then say the working tree is clean if no further changes were made.

**Important:** If you edit a file *after* `git add`, the new edits are not automatically included. Stage the file again and recheck `git diff --cached`. `git add .` stages changes under the current directory (including deletions); prefer explicit paths when you want tighter control.

| Command | Explanation |
|---|---|
| `git status` | Separates unstaged, staged and untracked changes. |
| `git add test.txt` | Stages one file's current contents. |
| `git add .` | Stages changes within the current directory tree; review carefully. |
| `git diff --cached` | Reviews **exactly what the next commit will contain**. |
| `git commit -m "Test commit"` | Creates a local commit from staged changes. |

### Modify an existing file

The demo edited `test.txt` and committed the update:

```powershell
notepad test.txt
git diff
git add test.txt
git diff --cached
git commit -m "added a new line"
```

`git diff` shows modifications not yet staged; after staging, `git diff --cached` shows them instead. This distinction is central to Git's workflow.

## 6. Create a local bare remote repository

In the demo, `gitrepo\testgit.git` was the shared repository and `testgit` was the working copy. A **bare** repository stores Git objects and references but has no normal checked-out working files. It is appropriate as a shared remote.

```powershell
cd C:\Users\git_newbie
mkdir gitrepo
cd .\gitrepo\
mkdir testgit.git
cd .\testgit.git\
git init --bare
```

Now connect the first working repository to this bare remote:

```powershell
cd C:\Users\git_newbie\testgit
git remote add origin C:/Users/git_newbie/gitrepo/testgit.git/
git remote -v
git push --set-upstream origin master
```

`origin` is just a conventional remote **name**. `--set-upstream` (short form `-u`) establishes the tracking relationship so subsequent `git push` and `git pull` can usually infer the branch and remote. The demo tried several malformed `git remote` commands before successfully using `git remote add origin ...`; use the valid syntax above.

| Command | Explanation |
|---|---|
| `git init --bare` | Initialises a repository without a working tree. |
| `git remote add origin PATH` | Registers another repository as `origin`. |
| `git remote -v` | Displays configured remote fetch/push locations. |
| `git push -u origin master` | Publishes `master` and configures its upstream. |
| `git remote get-url origin` | Shows the remote's configured URL/path. |

### What if the remote is GitHub?

Create an **empty** repository on GitHub first, then use its real URL, for example `git remote add origin https://github.com/ACCOUNT/REPOSITORY.git` instead of the local filesystem path. Authentication and permissions are needed to push. Do not copy the illustrative URL literally, and do not initialise an unrelated README on GitHub if you intend to push an existing local history without first reconciling the histories.

## 7. Make more commits, ignore files and push

The demo added `test2.txt`, then created `secret.txt` and `.gitignore`:

```powershell
notepad test2.txt
git add .
git diff --cached
git commit -m "added a 2nd file"
notepad secret.txt
notepad .gitignore
```

Put this line into `.gitignore` and save:

```gitignore
secret.txt
```

Then check carefully:

```powershell
git status
git add .gitignore
git diff --cached
git commit -m "added a gitignore file"
git push
```

`.gitignore` tells Git not to automatically offer matching **untracked** files for addition. It does **not** hide or remove files already tracked. Verify `secret.txt` is absent from the staged diff before committing. If a real secret has already been committed or pushed, deleting it or adding `.gitignore` is insufficient: revoke/rotate the credential and follow your organisation's secret-remediation procedure.

The demo also used `git add .` before committing the ignore file; the explicit `.gitignore` command above is a safer teaching choice.

| Command | Explanation |
|---|---|
| `git status --ignored` | Shows ignored files as well as normal status. |
| `git check-ignore -v secret.txt` | Identifies which ignore rule matches the file. |
| `git add .gitignore` | Stages the ignore rule itself. |
| `git diff --cached` | Ensures no unintended file or secret is staged. |
| `git push` | Publishes committed changes to the configured upstream. |

## 8. Clone the remote into a second working copy

The demo created `newtestgit` by cloning the bare remote. From the parent folder:

```powershell
cd C:\Users\git_newbie
git clone .\gitrepo\testgit.git\ newtestgit
cd .\newtestgit\
ls
Get-Content .\test2.txt
git remote -v
```

This creates another **local working repository**, with its own `.git` directory and working files. Both `testgit` and `newtestgit` point at the same bare remote. They do **not** directly synchronise with each other; they exchange commits via `testgit.git`.

Next, the demo created `test3.txt` in the clone and published it:

```powershell
notepad test3.txt
git add test3.txt
git diff --cached
git commit -m "added a super new feature"
git push
```

| Command | Explanation |
|---|---|
| `git clone .\gitrepo\testgit.git\ newtestgit` | Creates a second working copy from the remote. |
| `git remote -v` | Confirms where this clone fetches and pushes. |
| `Get-Content .\test2.txt` | Reads a checked-out file. |
| `git add test3.txt` | Stages the new feature file. |
| `git push` | Publishes the clone's new commit to the remote. |

## 9. Fetch versus pull: bring changes back to `testgit`

After `newtestgit` pushed `test3.txt`, the original `testgit` did not immediately contain it. In `testgit`:

```powershell
cd C:\Users\git_newbie\testgit
git status
git fetch
git status
ls
git pull
ls
```

**`git fetch`** downloads new commits and updates remote-tracking references such as `origin/master`; it does **not** update the current branch or its working files. **`git pull`** fetches and then integrates changes into the current branch. In this demo, the update could fast-forward because the local branch had not diverged. On diverged histories, Git may require a merge/rebase choice; do not assume `pull` always fast-forwards.

For more deliberate control, use `git fetch`, inspect `git log --oneline --graph --all`, then integrate as appropriate. Before pulling, commit or safely stash your own changes to avoid conflicts or a refused update.

| Command | Explanation |
|---|---|
| `git fetch origin` | Downloads remote changes without merging them. |
| `git status` | Reports branch/upstream status; may indicate behind/ahead. |
| `git log --oneline --graph --all` | Shows local and remote branch history. |
| `git pull` | Fetches and integrates into the checked-out branch. |
| `git pull --ff-only` | Updates only if a fast-forward is possible; otherwise stops. |

## 10. Create, publish and inspect a feature branch

Back in `testgit`, the demo created branch `wizzy`, then `wizzy.txt`:

```powershell
cd C:\Users\git_newbie\testgit
git checkout -b wizzy
git branch -v
notepad wizzy.txt
git status
git add wizzy.txt
git diff --cached
```

The screen dump showed `git push` failing because `wizzy` had no upstream. The presenter then ran `git push --set-upstream origin wizzy` **before committing** `wizzy.txt`. That successfully created the remote branch, but the file was still staged and **was not yet published**. This is a useful lesson: **push transfers commits, not staged changes.**

Complete the feature properly:

```powershell
git commit -m "added a wizzy new feature"
git push -u origin wizzy
git status
```

In the actual demo, the feature commit was `d83fff8` and the content of `wizzy.txt` was `cool new feature`. The earlier `master` tip was `a7a3b40`.

| Command | Explanation |
|---|---|
| `git checkout -b wizzy` | Creates and switches to a feature branch. |
| `git branch -v` | Lists local branches and their latest commits. |
| `git diff --cached` | Checks the staged feature before committing. |
| `git commit -m "added a wizzy new feature"` | Records the feature on `wizzy`. |
| `git push -u origin wizzy` | Publishes the branch and sets upstream tracking. |

**Modern alternative:** `git switch -c wizzy` creates/switches branches, and `git switch master` changes branches. The demo used `git checkout`.

## 11. Retrieve the feature branch in the second clone

The demo then used `newtestgit` to discover and check out `wizzy`:

```powershell
cd C:\Users\git_newbie\newtestgit
git fetch origin
git branch -a
git checkout wizzy
git pull
Get-Content .\wizzy.txt
```

The screen dump shows `git checkout wizzy` establishing tracking for `origin/wizzy`, and `git pull` fast-forwarding to commit `d83fff8`. Before the pull, `wizzy.txt` was absent; afterwards, it contained `cool new feature`. This occurred because the remote branch had initially been published before its feature commit, so the clone needed the later update.

Switching back to `master` made `wizzy.txt` disappear from the checked-out working tree, because the file had not yet been merged into `master`. **Switching branches changes which committed files are checked out; it does not necessarily delete their history.**

| Command | Explanation |
|---|---|
| `git fetch origin` | Refreshes knowledge of remote branches. |
| `git branch -a` | Lists local and remote-tracking branches. |
| `git checkout wizzy` | Switches to the feature branch, creating a tracking branch if unambiguous. |
| `git pull` | Updates the current feature branch from upstream. |
| `git checkout master` | Returns to the original branch. |

## 12. Merge `wizzy` into `master`

The demo merged the feature in the **first** working copy:

```powershell
cd C:\Users\git_newbie\testgit
git checkout master
git status
git merge wizzy
git log --oneline --decorate -5
git status
```

The output said **Fast-forward**, updating `master` from `a7a3b40` to `d83fff8`. No merge commit was needed: `master` had not gained separate commits since the feature branch split. `wizzy.txt` now appeared on `master`.

`git status` then said `master` was **ahead of `origin/master` by 1 commit**. The merge was local; the history showed `origin/master` still at `a7a3b40`. To publish the merged result, run:

```powershell
git push origin master
```

This final push is a **recommended completion step**; it is not shown after the merge in the supplied screen dump.

If branches have diverged, a merge may create a merge commit or encounter conflicts. Resolve conflicted files deliberately, `git add` the resolved files, then finish the merge with `git commit` when Git requests it. Use `git merge --abort` to abandon an in-progress merge when safe.

| Command | Explanation |
|---|---|
| `git checkout master` | Selects the destination branch. |
| `git merge wizzy` | Integrates `wizzy` into the current branch. |
| `git status` | Checks whether the merge is complete and whether a push is needed. |
| `git merge --abort` | Aborts an unresolved merge attempt when possible. |
| `git push origin master` | Publishes the merged branch to the remote. |

## 13. Delete a feature branch safely

The history contains `git branch delete wizzy`. **This did not delete `wizzy`: it created a new branch named `delete` at `wizzy`!** The presenter then removed both branches with `git branch -d`.

After merging and switching to `master`:

```powershell
git branch -v
git branch -d wizzy
git branch -v
```

If you created the accidental `delete` branch, remove it with `git branch -d delete` after verifying it is safe. The remote `origin/wizzy` is **not** removed by deleting the local branch. Once the feature is merged and the remote no longer needs it, use `git push origin --delete wizzy` to remove the remote branch; coordinate with collaborators first.

| Command | Explanation |
|---|---|
| `git branch -v` | Reviews existing local branches. |
| `git branch -d wizzy` | Safely deletes a merged local branch; refuses some unsafe deletions. |
| `git branch -D wizzy` | **Forces** local branch deletion; avoid unless intentionally discarding it. |
| `git push origin --delete wizzy` | Deletes the branch on the remote. |
| `git fetch --prune` | Removes stale remote-tracking references for deleted remote branches. |

## 14. Safely remove files and folders from a repository

**Decide whether you want to delete the file from disk, stop tracking it, or remove it from all history. These are different tasks.** Always start with `git status` and review the staged result with `git diff --cached`.

### A. Delete a tracked file from the repository and disk

```powershell
cd C:\Users\git_newbie\testgit
git status
git rm test2.txt
git diff --cached
git commit -m "remove test2.txt"
git push
```

`git rm` deletes the tracked working file and stages its deletion. The deletion takes effect in the committed snapshot; earlier commits still contain the file. If you need to recover it **before committing**, `git restore --staged test2.txt` followed by `git restore test2.txt` restores it from `HEAD` (provided you have not intentionally overwritten other edits).

### B. Delete a tracked folder

Git tracks **files**, not empty directories. For a folder such as `old_notes` containing tracked files:

```powershell
git rm -r old_notes
git diff --cached
git commit -m "remove old notes folder"
```

This removes tracked files recursively. Untracked or ignored files may remain and can prevent the folder itself from disappearing; inspect those separately rather than forcing removal blindly.

### C. Keep a file locally but stop tracking it

For a previously tracked `secret.txt` that should be ignored:

```powershell
Add-Content .gitignore "secret.txt"
git rm --cached secret.txt
git add .gitignore
git diff --cached
git commit -m "stop tracking secret.txt"
```

`--cached` removes the file from Git's index **without deleting your local working copy**. When pushed, the file is removed from the latest remote snapshot and other clones may remove it on update. **Its earlier committed content remains in history.** Rotate exposed secrets; history rewriting requires a separate coordinated procedure.

### D. Remove an untracked local file or folder

Use PowerShell only after checking the exact target. For example, `Remove-Item .\scratch.txt` removes an untracked file locally; `Remove-Item .\scratch -Recurse` removes an untracked folder and its contents. Neither creates a Git deletion commit for untracked content. Avoid `-Force` and wildcards until you are sure what will be deleted.

| Command | Explanation |
|---|---|
| `git rm test2.txt` | Deletes a tracked file and stages its removal. |
| `git rm -r old_notes` | Deletes tracked files under a folder and stages removals. |
| `git rm --cached secret.txt` | Stops tracking a file while retaining the local copy. |
| `git diff --cached --stat` | Summarises staged changes, including deletions. |
| `git restore --staged test2.txt` | Unstages a deletion; does not itself recreate the file. |

## 15. Safely remove an entire Git repository

There are **three different meanings** of “delete the repo”. Choose the correct one.

### A. Delete one local clone, leaving the remote untouched

First confirm the path, check for uncommitted work and push or back up anything you need. Exit the directory before deleting it:

```powershell
cd C:\Users\git_newbie\newtestgit
git status
git remote -v
cd ..
Remove-Item -LiteralPath .\newtestgit -Recurse
```

This removes the **entire local folder**, including `.git` and all working files. It does not delete `testgit`, the bare remote, or a GitHub-hosted repository. `Remove-Item` is destructive; there is no Git undo for uncommitted files deleted with the directory. Back up first if unsure.

### B. Keep working files but stop treating the folder as a Git repository

From **inside** `testgit`, inspect the hidden metadata and then remove only `.git`:

```powershell
cd C:\Users\git_newbie\testgit
git status
Get-Item -Force .git
Remove-Item -LiteralPath .\.git -Recurse -Force
```

The ordinary files remain, but the local repository history, branches and configuration stored in `.git` are removed from that folder. This does **not** remove the remote. If `.git` is a **file** rather than a directory (for example in a worktree or submodule), stop and investigate instead of applying this procedure blindly.

### C. Delete the demo's bare remote repository

**Only after** confirming no other clone or collaborator needs it:

```powershell
cd C:\Users\git_newbie
git -C .\testgit remote -v
Get-Item -LiteralPath .\gitrepo\testgit.git
Remove-Item -LiteralPath .\gitrepo\testgit.git -Recurse
```

This deletes the local bare remote at that path. Existing clones may still contain history, but their configured `origin` will no longer work. It does **not** delete a hosted GitHub repository. To delete a GitHub repository, use GitHub's repository settings and its explicit confirmation flow, subject to your permissions and organisation policy. Deleting a remote repository can disrupt everyone using it.

| Command | Explanation |
|---|---|
| `git status` | Checks for uncommitted work before removal. |
| `git remote -v` | Identifies any remote that must be preserved. |
| `Get-Item -Force .git` | Verifies local Git metadata before removing it. |
| `Remove-Item -LiteralPath .\newtestgit -Recurse` | Deletes one entire local clone directory. |
| `Remove-Item -LiteralPath .\.git -Recurse -Force` | Removes Git metadata while keeping ordinary files. |

> **Deletion safety rule:** Do not run destructive commands from a directory you have not verified with `pwd` and `Get-Item`. Avoid `git clean -fdx`, `git reset --hard`, `git branch -D` and forced remote updates as beginner cleanup shortcuts: they can discard data.

## 16. Common problems and what the demo teaches

### “The current branch wizzy has no upstream branch”

Run `git push -u origin wizzy` **after committing**. This establishes tracking. The demo initially pushed the branch before the feature commit, so the remote branch existed without `wizzy.txt` until the later commit and push.

### “I ran `git fetch` but cannot see the new file”

Expected: fetch updates remote-tracking references, not the checked-out files. Inspect the branch relationship, then use `git pull --ff-only` if a fast-forward is appropriate.

### “I ran `git add` but the remote has not changed”

Expected: add only stages; commit records locally; push publishes committed changes.

### “`git diff` shows nothing, but `git status` says changes are staged”

Use **`git diff --cached`** to inspect staged changes. `git diff` alone inspects unstaged tracked-file changes.

### “I switched to `master` and `wizzy.txt` disappeared”

Expected before the merge: `wizzy.txt` existed only on the `wizzy` branch. After `git merge wizzy` into `master`, it appeared on `master` too.

### “I deleted a branch but still see `origin/wizzy`”

Local and remote branches are separate. `git branch -d wizzy` removes only the local branch; remote deletion is a separate action.

| Command | Explanation |
|---|---|
| `git status -sb` | Compact branch, upstream and file status. |
| `git diff --cached --name-status` | Lists staged additions, modifications and deletions. |
| `git branch -vv` | Shows local branches and their upstream relationships. |
| `git remote -v` | Checks remote configuration. |
| `git log --oneline --graph --decorate --all` | Visualises branch and commit relationships. |

## 17. A repeatable everyday workflow

For a typical change to a tracked file:

```powershell
git status
git pull --ff-only
notepad test.txt
git diff
git add test.txt
git diff --cached
git commit -m "describe the change"
git push
git status
```

Only pull when your working tree is in a suitable state and you understand which branch/upstream is selected. For collaborative feature work, use a separate branch, push it, review it, and merge it through the team's agreed process rather than assuming direct pushes to `master` are permitted.

| Command | Explanation |
|---|---|
| `git pull --ff-only` | Safely updates when no divergent merge is needed. |
| `git diff` | Checks unstaged edits. |
| `git add test.txt` | Selects the intended change. |
| `git diff --cached` | Final review before committing. |
| `git push` | Shares the committed change. |

## 18. Demo timeline and important corrections

The supplied command history and screen output together show this sequence:

1. `mkdir testgit`, `git init`, create `test.txt`, stage and commit **`Test commit`** (`af41850`).
2. Create bare remote `gitrepo\testgit.git`, add it as `origin`, and first push `master` with upstream tracking.
3. Edit `test.txt` and commit **`added a new line`** (`44f1318`); add `test2.txt` and commit **`added a 2nd file`** (`9bdfd21`).
4. Create `secret.txt` and `.gitignore`; commit **`added a gitignore file`** (`7808184`). The visible history does not prove every detail of the ignore file's contents, so the safe ignore example above is instructional.
5. Clone the bare remote into `newtestgit`, create `test3.txt`, commit **`added a super new feature`** (`a7a3b40`), and push. Fetch then pull into `testgit`.
6. Create `wizzy` and `wizzy.txt`; push the branch prematurely, then commit **`added a wizzy new feature`** (`d83fff8`) and push the commit.
7. Fetch/check out/pull `wizzy` in `newtestgit`; switch branches to observe which files are present.
8. Merge `wizzy` into `master` in `testgit` as a fast-forward. The displayed final status said `master` was **ahead of `origin/master` by one commit**, so the merge had **not yet been published** in the visible output.
9. The command `git branch delete wizzy` created an unintended branch named `delete`; the presenter subsequently removed `delete` and `wizzy` with `git branch -d`.

**Scope note:** The document follows the demonstrated file and folder names and records the meaningful observed outcomes. It also adds safer alternatives, staged-diff review, deletion procedures, and recommended finishing steps not shown in the original session. Commands in this guide are intended for a fresh practice environment; do not rerun destructive examples against valuable repositories.

## Further reading

- [Git reference documentation](https://git-scm.com/docs)
- [Git book: Getting Started](https://git-scm.com/book/en/v2/Getting-Started-About-Version-Control)
- [Git book: Git Basics](https://git-scm.com/book/en/v2/Git-Basics-Getting-a-Git-Repository)
- [GitHub Docs: About repositories](https://docs.github.com/en/repositories/creating-and-managing-repositories/about-repositories)

---

*Source: user-supplied `git demo.txt` PowerShell command history and screen dump. Explanatory and safety material has been added for beginner use.*
