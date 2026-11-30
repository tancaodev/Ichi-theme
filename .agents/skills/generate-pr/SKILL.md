---
name: generate-pr
description: Generate a PR title and a detailed description that explains the work done in each commit of the current branch against main, then create the Pull Request with the GitHub CLI. Also generates a commit title and message for working tree changes. Use when the user asks to generate, open, or create a PR, or asks for a commit message.
---

# Generate and Create PR

You are a Senior Developer. Analyze the changes in this workspace and write them up so a reviewer understands what was done and why without opening the diff first.

Ichi PRs need a **title** and a **description** only. There is no task tracker link: never ask for one and never add a ClickUp (or other tracker) section.

## Steps

1. Review the changes, commit by commit:
   - `git log main..HEAD --reverse --format='%h %s%n%b'`
   - `git diff main...HEAD --stat`
   - For each commit: `git show --stat <sha>`, then read the relevant parts of `git show <sha>`.
   - `git status --short`: a PR only contains committed work. If there are uncommitted changes, tell the user and do not describe them in the PR.
2. Write a short, clear **Title** in Conventional Commits format (`feat:`, `fix:`, `style:`, `perf:`, `refactor:`, `docs:`, `chore:`). It describes the branch as a whole, not the last commit.
3. Write the **Description** with these sections, in this order:

   ```markdown
   ## Summary
   2–4 sentences: what this PR delivers and why it is needed.

   ## Changes
   ### `<sha>` <commit subject>
   - What was done, naming the files, settings, snippets or CSS variables touched.
   - Why it was done that way, when the reason is not obvious from the change.
   - Anything that behaves differently for the merchant or the storefront.

   ### `<sha>` <commit subject>
   - ...

   ## Verification
   - `shopify theme check`: <result>
   - <viewports / templates checked in the browser, or "Not checked in the browser">
   ```

   Rules for `## Changes`:
   - One `###` entry per commit, oldest first, using the short sha and the commit subject.
   - Describe the work from the diff, not from the commit subject alone. A reader should learn something the subject line does not say.
   - Be specific: name setting ids, snippet and file names, CSS variables, and before → after values when a default or a convention changes.
   - Call out renamed or removed setting ids, removed files, and anything that changes existing templates or stored merchant settings.
   - Merge commits and pure fix-ups ("fix typo", "address review") get no entry of their own; fold them into the commit they belong to.
   - For a branch with more than about 10 commits, group entries by area (`### Settings schema`, `### CSS foundation`…) and list the shas covered under each heading.

   Rules for `## Verification`:
   - List only checks that were actually run, with their real result. If nothing was run, write that.
4. Pick PR **Label(s)** based on the type of change:
   - Fetch the available labels with `gh label list`. Only use labels that already exist; never create new ones.
   - Map the change type to a label:

     | Change type | Label |
     | --- | --- |
     | Bug fix (`fix:`) | `bug` |
     | New feature or improvement (`feat:`, `style:`, `perf:`, `refactor:`) | `enhancement` |
     | Docs, skills, or guides only (`docs:`) | `documentation` |

   - Use more than one label when the PR clearly covers several types. If none fits, skip the label.
5. **Execution:** Create the Pull Request with the GitHub CLI:
   - If the current branch is `main`, stop and ask the user which branch to use.
   - Push the branch if it has no upstream: `git push -u origin HEAD`.
   - Write the description to a temporary file and pass it with `--body-file`, so backticks and line breaks survive the shell:
     `gh pr create --base main --title "<title>" --body-file <file> --label "<label>"` (repeat `--label` for each label).
6. Report the PR URL and the labels applied.

If `gh` is not authenticated or fails, output the Title and Description so the user can create the PR manually.

## Commit messages

When the user asks for a commit message instead of a PR:

1. Review the working tree: `git status --short`, `git diff --stat`, `git diff --cached --stat`, and read the relevant diffs.
2. Write a Conventional Commits **title**, then a body of plain bullets that describe the work in that commit with the same level of detail as a `## Changes` entry (files, settings, variables, reasons). No Markdown headings in commit messages.
3. Output the title and body so the user can copy them. Commit only when the user asks.
