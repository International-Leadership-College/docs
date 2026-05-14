---
title: Contribution
lang: en
translationKey: setup
layout: layouts/doc.njk
---

## <img src="/assets/img/asterisk.svg" alt="" class="heading-icon" /> 1. Git Branching Strategy (Draft)

When working in this repository, direct commits to the main branch must be avoided. All changes should be made through separate branches and integrated via a controlled review process rather than committing directly to main.

### 1.1 Creating a New Branch

All work must be done in a dedicated branch created from the latest main. This ensures changes are isolated and can be reviewed before being merged.

Before creating a new branch, always make sure your local main is up to date:

```bash
git checkout main
git pull origin main
```

Your new branch **MUST** starts from the most recent stable commit of the project.

After making sure `main` is up to date, create and switch to a new branch:

\*check the below section on git branch name format.

```bash
git checkout -b <branch-name>
```

Then verify that you are on the correct branch, and the active branch is denoted with `*`:

```bash
git branch
```

#### Branching Naming Convention

All (created) branches must follow this format:

```
<maintainer-name>/<YYYY-MM-DD>-<batch|single>-<short-description>
```

For example:

```
mthclone/2026-05-01-batch-refine-seo
```

- `batch` - mulitple related changes ore tasks in one branch
- `single` - one isolated change or feature
- `short-description` - concise, lowercase, hyphen-separated summary of the work

### <img src="/assets/img/asterisk.svg" alt="" class="heading-icon" /> 1.2 Pushing Branches, Pull Requests, and Merge Rules

Once work on a branch is ready (or at an intermediate checkpoint), it must be pushed to the remote repository and go through a formal review process before merging into `main`.

1. After committing your changes locally, push the branch to the remote repository:

```bash
git push -u origin <branch-name>
```

After pushing,

- Open a Pull Request (PR) targetting `main`
- Provide a clear title and description explaining according to the PR template.

<div class="warning">
<img src="/assets/img/not.svg">
<ul>
  <li> Never merge your own Pull Request even if you can. </li>
  <li> Never approve your own code. </li>
  <li> All code must be reviewed by at least one other maintainer before merging. </li>
</div>

2. If automated tests or build checks fail,

- Do not merge the PR
- Fix the issue locally on the same branch
- Commit the fix and push again

Include a reference prefix `build_fix` in the subsequent re-commit's message in order to quickly identify that this is a commit against build failure:

```bash
git commit -m "build_fix: resolve build failure in SEO module"
```

ONLY after the build check passes, push the update commit:

```bash
git push -u origin <branch-name>
```

### <img src="/assets/img/asterisk.svg" alt="" class="heading-icon" /> 1.3 Merge Strategy

All changes into main must follow a consistent and controlled merge process to maintain a stable, production-ready codebase. The repository uses a Pull Request–based merge workflow, where all integrations are reviewed before being accepted.

The preferred merge strategy is Squash and Merge. This ensures that all commits within a feature or fix branch are consolidated into a single, clean commit on the main branch. This keeps the commit history linear, readable, and easy to trace, while still preserving full discussion and review history within the Pull Request.

Each merge must only occur after:

- The Pull Request has been fully reviewed and approved by at least one other maintainer
- All automated checks (builds, tests, linting, and CI pipelines) have passed successfully
- Any requested changes from reviewers have been addressed and pushed to the same branch

Direct merges without review or CI approval are not permitted under any circumstances.

Rebase-based workflows may be used locally during development to keep branches up to date with main, but rebasing is not used as the final merge strategy into main. This avoids rewriting shared history and reduces complexity during collaboration.

Merge commits (without squashing) should generally be avoided unless there is a specific need to preserve a multi-commit history for auditing or debugging purposes. In most cases, squashing provides the cleanest and most maintainable history.

---

Below are the scenarios that you may encounter during merging codes, and they deserve careful reading.

#### Scenario #1: Rewriting Shared History with Rebase

A common mistake in collaborative workflows is using `rebase` on a branch that has already been pushed and shared with other maintainers.

For example, a developer creates a branch, push it, and opens a Pull Request. After feedback, they decide to "clean up" their commits and run an interactive rebase:

```bash
git rebase -i main
```

Then they force-push the rewritten history:

```bash
git push --force
```

At first, this may seem harmless, since the branch looks cleaner. However, this action rewrites commit history that other maintainers may already have pulled or reviewed.

However, this creates several problems:

- Review comments may become outdated or detached from the new commits
- CI results tied to previous commits may no longer match the current branch state
- Other maintainers working on or referencing the branch may experience broken or conflicting history
- The Pull Request timeline becomes harder to follow, as commits no longer reflect the actual review process

In some cases, it can even result in lost work if someone based their changes on the original commit history before the force push.

Because of this, rebasing and force-pushing are not allowed on shared branches or any branch that has already been pushed and reviewed. Once a branch is pushed and a Pull Request is created, history should remain stable.

If cleanup is necessary after review, the correct approach is to add new commits addressing feedback, and avoid rewriting existing history.

---

Suppose the commit timeline looks like this.

<img src="/assets/img/git_branch1.png" style="width: 100%;"/>

A - B - C is a stable `main` branch, and a developer creates `feature` branch from `C`.

Work has been on in subsequent commits, D - E - F.

The branch is pushed and under PR review.

After interactive Rebase, i.e, the developer runs:

```bash
git rebase -i main
git push --force
```

This resuling in this timeline where original commits, D - E - F, are locally destroyed. In their place, new rewritten commits, D' - E' - F', are created.

<img src="/assets/img/git_branch2.png" style="width: 100%; border: 2px solid red;"/>

Git history is no longer on the same object graph.

1. PR discussion on commit D is no longer valid as they point to nothing meaningful now.

2. When a branch is rebased and force-pushed, the commit history is rewritten. Even if the code content looks similar, the identity of the commits changes.

```
D ---- E ---- F   (old commit hashes)
```

After rebase:

```
D' --- E' --- F'  (new commit hashes)
```

Even if D' contains the same identical code as D, CI treats it as a completely new snapshot.

CI results will become misleading as it will rerun pipelines for D' - E' - F' as if they are brand new commits. Any cached result tied to D - E - F will become irrelevant.

Say, a "passed" build on ocmmit `F` is no longer vaild. The PR may show fresh checks even though reviewers already approved earlier logic.

This is why CI results and commit history must remain stable once a PR is under review.

3. When another developer pulls the branch before the rebase, they store the original commit history locally. However, since the remote branch is rewritten to D' - E' - F', Git sees these as **completely different histories**, not updates.

Their local branch is now "diverged" from the remote.

To fix it, they are often forced into one of the two unsafe choices.

- `git reset --hard origin/branch`, this discards their local work
- Manual conflict resolution across rewritten commits.

If they had any local work based on D - E - F, it becomes significantly harder to reconcile because those commits no longer exist on the remote.

<div class="emphasis">

**Do Not Rebase Shared Branches**

Once a branch has been pushed and a Pull Request has been opened, its commit history becomes part of a shared review and CI process. Rewriting that history using rebase (especially followed by force push) breaks the continuity of commits that reviewers, CI systems, and other developers rely on.

</div>

### 1.4 Using Rebase (When and How)

Rebase is a tool for maintaining a clean and up-to-date local branch history. It is primarily used during active development to align a feature branch with the latest changes from main.

Rebase is allowed only in the following situations:

- Before a branch is pushed to the remote repository
- While actively developing locally on a feature branch
- To incorporate the latest changes from main into your branc

**_It should not be used after a branch has been pushed and shared with others._**

Before Rebase:

<img src="/assets/img/git_branch3.png" style="border: 2px solid green;" />

- C is the point where you branch off, and develop E - F - G.
- The main branch move forwards D.

At this point, your branch is behind main.

After Rebase:

That is, when you run:

```
git rebase main
```

Git does NOT "move you branch". Instead it temporarily removes your commits, applies `main`, and **replays** your commits on top of main.

(Please remember this distinction before we take a look at `git merge` later.)

So, your commits are recreated, E - F - G becomes E' - F' - G'. Even if their codes are identical, their commit hashes are different, and history is practically rewritten.

Instead of, A - B - C - E - F - G.

It becomes, `A - B - C - D` - E' - F' - G'.

So you can see that your branch is "rebased" on top of the `main` branch.

Hence, the simple mental model would be simply this:

- This is NOT moving branch pointer.
- This is NOT merging histories.
- This is rewriting commits as if you start from the newest branch.

---

Even though rebase must be used carefully, it is still an important tool in the workflow when applied in the right context.

The main reason to use rebase is to keep a feature branch aligned with the latest state of main without introducing unnecessary merge commits. This helps maintain a clean, linear project history, which makes it easier to read, review, and debug later.

By rebasing locally, you ensure your changes are always built on top of the most recent version of the codebase. This reduces the likelihood of large or complex merge conflicts when the branch is eventually merged through a Pull Request.

Rebase is also useful for maintaining a clear logical progression of work. Instead of a history filled with “merge main into feature” commits, rebase allows the feature branch to appear as a continuous stream of related changes, which improves review quality and reduces cognitive load for maintainers.

## 2. Crafting New Scripts

Last Updated on /5/09/2026{.date}

This section is related to **Post Processing**. Cross reference this section to better understand the rules.

[Post Processing](http://docs-one-lac.vercel.app/dep-dev/#7.-post-processing){.link-card}

When extending the pipeline, follow these principles to maintain performance and reliability:

- Each script should do one task only. Avoid combining unrelated logic.
- Avoid unnecessary computation: use file hashes (MD5 or similar) to
  detect changes, store cache in a dedicated folder (not root), skip
  processing when inputs are unchanged.
- Disk operations are expensive:
  do not read/write files unless necessary, compare content before
  writing, batch operations when possible.
- Always write files safely.
  Write to a temporary file, and replace the original file only after
  success. This prevents corruption in case of crashes or
  interruptions.
- Running a script multiple times should not change the result after the first successful run.
- Name scripts sequentially (`1_`, `2_`, `3_`, etc.), and add them to `0_startup.py`.
- Ensure failure stops the pipeline.

#### Supplementary Readings

[Single Responsibility Principle](https://en.wikipedia.org/wiki/Single-responsibility_principle){.link-special}
[Atomic file write concept](https://en.wikipedia.org/wiki/Atomic_commit#File_systems){.link-special}
[Idempotence in computing](https://en.wikipedia.org/wiki/Idempotence){.link-special}

## 3. Frontend

If you are contributing only to the frontend, please review the following sections in the **Development page** carefully:

1. Accessibility
2. CSS Styling Guidelines
3. UI Rules

You should also have a basic understanding of the Vue framework, as it is used for progressive enhancement across the site. For example, the navigation bar and footer are reusable Vue components that are rendered as static HTML during the build process.

<div class="caution">
<img src="/assets/img/frame_exclamation.svg" />

If you plan to introduce a new framework in the future, please evaluate its architecture and ecosystem carefully before making a decision. For instance, frameworks like Next.js are not well-suited for this type of project, since the website is primarily a large static site and does not require a full single-page application (SPA) architecture. Additionally, Next.js is closely tied to specific deployment workflows, which may introduce unnecessary complexity and external dependencies for hosting a site of this nature.

</div>

There are no strict rules for how to design or build a user interface. However, it is beneficial to be familiar with basic UX principles when crafting usable interfaces. It is easy to assume that a UI is “good enough” or “obvious” from the perspective of the developer. In practice, this can introduce bias, making it difficult to evaluate the interface from the perspective of a first-time or unfamiliar user.

To mitigate this, avoid relying on intuition alone when making design decisions. Instead, consider how a user with no prior context would interpret layout, navigation, and interaction patterns.

Some common pitfalls include unclear hierarchy, ambiguous button labels, and interactions that depend on prior knowledge of the system. These issues are often invisible to developers because they become familiar with the interface over time.

When in doubt, prefer clarity over cleverness. Interfaces should communicate intent without requiring explanation. Consistency across pages is also important, as repeated patterns reduce cognitive load and improve usability.

Where possible, review changes with a “fresh user” mindset, or ask someone unfamiliar with the system to test the flow. Small adjustments based on this perspective often significantly improve overall usability.
