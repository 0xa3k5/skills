---
name: open-pr
description: Open a pull request the way I write them. Short, the reason and the feature first, code details only when a reviewer needs them, screenshots for anything visual. Use when asked to open, write or update a PR, or to write a PR title or description.
---

# Open a PR

A PR description answers two questions: why does this exist, and what does a user get. Reviewers read the code in the diff. The description is for what the diff can't say.

## Hard rules

1. **Reason first.** Open with the problem as it was before this PR, in one or two plain sentences. Then what the PR does about it.
2. **Describe the feature, not the code.** Say what a user sees or can do now. No file lists, no component names, no walk through the diff.
3. **Code only when it matters.** A code detail goes in when a reviewer would be surprised without it, when it changes how something has to be used, or when it is a decision with a trade-off. Otherwise leave it out.
4. **Short.** A small fix is one sentence. A feature is a short paragraph and a few bullets. If a line repeats the title or the diff, cut it.
5. **Never ship the template.** Fill a section or delete it. A PR with "Please include a summary of the change" in it is not done.
6. **Screenshots for anything visual.** Before and after for a redesign. Light and dark when both changed.
7. **Say what is wrong with it.** Known limits, open questions and "don't merge as is" go in the description, where the reviewer sees them before the code.

## Before opening

1. Check that it should be a PR at all. A prototype never gets one, see `prototype-first`.
2. Read the full diff against the base. Drop what adds code without adding much.
3. Run the repo's checks and tests. Run the change in the real app when it has UI.
4. Pick the base. Unrelated work goes off `main`. One piece of work that needs more than one PR is a stack, see [Stacks](#stacks).
5. Check that every commit is signed if the repo requires it. `git commit` signs with `commit.gpgsign`. `git commit-tree` does not.
6. Read the repo's PR template, if it has one, and fit the body below into its sections.
7. Open as a draft when it can't merge yet, such as a preview dependency or an open stack.

## Title

Conventional commit, lowercase, written as what changes for the user. Always, even when the repo's other PRs use another style.

```
feat(ampdb-app): add namespace pages
fix(ampdb-app): keep chain logo fills when the filters pane is closed
```

## Body

Use only the parts the PR needs, in this order:

```markdown
<the problem before, and what this PR does about it. one or two sentences.>

<the stack, when the PR is in one. "fixes #208" / link to the Slack thread, when there is one.>

- **<Part>.** <what the user gets>
- **<Part>.** <what the user gets>

<what it costs or depends on, in one line. "No new requests: everything comes from data the page already loads.">

## Screenshots

<image, or a comment naming the screenshots to add>

## Notes

- <don't merge as is, known limits, open questions, follow-ups>

## Tested

- <checks that ran, and one line on how to try it>
```

How each part reads in my PRs:

- **The opening** names what was broken or missing. "namespaces on the breadcrumbs weren't links, so this adds a page for each namespace."
- **Bullets** are grouped by what the user sees, each with a bold name for the part. Cleanup gets one bullet at the end.
- **A decision** gets its reason. "Satori generates SVGs, which Slack, X and LinkedIn don't accept, so we'd need another library to turn them into PNGs."
- **The cost line** tells the reviewer what this adds to the system: requests, queries, dependencies, load. Say so when it adds none.
- **Notes** are honest and specific. Lead a blocking one with bold: "**Don't merge as is: this uses a preview build of EDS.**"
- **Ideas that aren't mine** are credited, including to an agent.

## Screenshots

- Put them under `## Screenshots`, each with a short caption line above it.
- Before and after: label them "previous:" and "now:".
- Light and dark: a two-column table.
- `gh` can't upload images. Leave an HTML comment that names each screenshot, `<!-- home page cards, a result by category -->`, and hand me the files so I can drop them in.

## Stacks

When one piece of work needs more than one PR, stack them so each one is small enough to review on its own.

1. The first PR targets `main`. Each next PR branches from the branch of the PR below it and targets that branch: `gh pr create --base <previous-branch>`. Its diff then shows only its own change.
2. Each PR in the stack lists the whole stack near the top of its body, with links, and marks itself:

   ```markdown
   Stack:
   1. #120 add the namespace route
   2. **#121 add namespace pages** (this PR)
   3. #122 link namespaces from the breadcrumbs
   ```

   Update the list on every PR in the stack when a PR is added or dropped.
3. When a lower PR changes, rebase each PR above it onto the new head of the one below, in order, and push with `--force-with-lease`.
4. When the bottom PR merges, retarget the next PR to `main` with `gh pr edit <number> --base main`. Then rebase it with `git rebase --onto main <merged-branch>`, so a squash merge doesn't bring the merged commits back into its diff.
5. Every PR above the bottom one stays a draft until the PR below it merges.

A stack is for one piece of work split up for review. Unrelated changes still get their own PRs off `main`, even when they come up during the same work.

## Updating a PR

When review changes the code, rewrite the description to match what the PR does now. Reviewers read the description before the diff, so a stale one sends them looking for code that is gone.

## Small fixes

One sentence is a complete description:

> there was a bug where when the filter pane is toggled off `Katana` and `Solana` chain icons were breaking.

## Writing

- Plain words, whole sentences, active voice. No em dashes.
- No praise, no summary at the end, no "this PR aims to".
- Backticks for anything a reviewer would search for: routes, props, env vars.
- Keep the agent attribution line the session asks for. Add nothing else.
