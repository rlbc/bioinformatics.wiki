### Practical “recipe” for `git worktree`

> **Purpose**
> Keep one repository but open several *working folders* at once, each on a different branch (or detached HEAD) so you can run long tests, review PRs or hot‑fix bugs without constant stashing or recloning. ([LinkedIn](https://www.linkedin.com/pulse/how-work-multiple-git-branches-simultaneously-ryan-moscoe-b1z3c), [Git](https://git-scm.com/docs/git-worktree))

- You want to **work on two or more branches at the same time**
- You have a **long-running task (e.g. a build/test)** and still want to make quick changes elsewhere
- You’re reviewing a PR or hotfix while keeping your main branch clean
- You want to avoid juggling stashes or multiple clones of the same repo

------

#### 1  Check you have a new‑enough Git

```bash
git --version   # ≥ 2.5 recommended; 2.48 is current (2025‑01‑10)
```

------

#### 2  Create a safe directory layout (important!)

*Worktrees should live **next to**, not **inside**, the main project to avoid accidental recursion and duplicate files.*
 Example convention:

```text
my‑project/            # “main” worktree, clone root
└── .git
worktrees/             # sibling folder that will contain linked trees
# create a new branch and linked tree
git worktree add ../worktrees/feature‑login           # branch name = feature‑login
# or work on an existing branch
git worktree add ../worktrees/release‑1.3  origin/release‑1.3
```

Pitfall: putting the new folder inside `my‑project/` can confuse IDEs and duplicate build artefacts.  

---

#### 3  Basic day‑to‑day commands

| goal | command |
|------|---------|
| List all worktrees | `git worktree list` (add `‑‑verbose` for prunable/locked reasons) |
| Add new worktree | `git worktree add <path> [<commit‑ish>]` (use `‑b <name>` to force branch name) |
| Create throw‑away folder | `git worktree add -d <path>` (detached HEAD) |
| Remove when done | `git worktree remove <path>` – folder must be **clean**, else add `‑f` twice to override locks/untracked files. |
| Move a linked tree | `git worktree move <old> <new>` (cannot move the main tree or any tree with submodules) |
| Protect a portable/mounted tree | `git worktree lock <path> --reason "<why>"` / `unlock` later. |
| Garbage‑collect stale entries | `git worktree prune` (run occasionally) |

---

#### 4  Environment & tooling checklist

1. **Untracked assets** – only version‑controlled files appear; copy or symlink `.env`, large databases, virtual‑envs, `node_modules`, etc.
2. **Ports** – if you run two dev servers at once, give each a unique port in its `.env`.
3. **Branch source** – `worktree add` branches from *whatever you are on right now*; check out `main` first or use `‑b/‑B` to avoid surprise ancestry.

---

#### 5  Advanced knobs you’ll actually use

* `--no‑checkout` — create the folder but leave it empty so you can enable sparse‑checkout before first read.
* `--orphan <branch>` — start a brand‑new history in an isolated worktree (great for `gh-pages` outputs).
* `--force` (once or twice) — override safety checks when a branch/path is already in use. Use with caution.  
* `extensions.worktreeConfig=true` — opt‑in to **per‑worktree** Git config files (`config.worktree`) so local tweaks (e.g., different merge or GPG settings) don’t bleed into every tree.

---

#### 6  When NOT to use it (limitations & bugs)

| Issue                                  | Details                                                      |
| -------------------------------------- | ------------------------------------------------------------ |
| Multiple worktrees inside repo         | Avoid putting worktrees **inside the main project folder**. Keep them outside (e.g., `../worktrees/branch-name`) |
| Submodule conflicts                    | Submodules don’t behave well across multiple worktrees       |
| IDE confusion                          | Some IDEs or tools might not detect the secondary worktree (manually configure if needed) |
| Dirty worktrees can't be removed       | You must commit or discard changes before removing           |
| Don’t delete worktree folders manually | Always use `git worktree remove` to avoid broken references  |
| Long-unused worktrees leave clutter    | Run `git worktree prune` to clean up stale references        |

* Multiple checkouts are still _marked experimental_; submodule support is incomplete, and avoiding *super‑projects* with many nested repos is advised.
* GUI tools and some IDEs may not detect linked worktrees automatically; point them at the folder manually.
* `git worktree move`/`remove` refuse to touch **locked**, **dirty**, or **submodule‑containing** trees unless forced.
* If you manually delete or move a worktree folder outside Git, run `git worktree prune` or `repair` to clean up metadata.

---

### Quick cheat‑sheet (print and pin to your desk)

```bash
# make a new linked worktree from main
git checkout main
git worktree add ../worktrees/bugfix‑123          # new branch bugfix‑123

# jump in and hack
cd ../worktrees/bugfix‑123
# ... code, commit, push ...

# list what exists
git worktree list

# done? clean and delete safely
cd ../my‑project
git worktree remove ../worktrees/bugfix‑123
```