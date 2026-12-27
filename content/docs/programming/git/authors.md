---
title: "Authors"
date: 2026-12-27T12:53:25-05:00
draft: false
weight: 10
toc: true
keywords: []
tags:
  - programming
  - software-development
  - coding
  - git
  - version-control
---

Git tracks changes made by authors and committers. An author is the person who originally wrote the code or made the changes, while a committer is the person/entity that created the actual commit in the Git repository. They are often the same person/entity, but not always.

Below are some Git commands for viewing and interacting with authors in a Git repository's history.

## Commands

> [!WARNING] Rewriting History
> Amending commits or rewriting history changes commit hashes. If the commits were already pushed, you'll need to force push (`git push --force-with-lease`).
>
> Everyone else with a clone must then re-clone or sync their branch with `git fetch origin && git reset --hard origin/<branch>`, which discards any local changes on that branch.
>
> Avoid rewriting shared branches unless your team agrees, and back up the repository first.

| Description                                  | Command                                                                                                                                                        | Notes                                                                                                                                                        |
| -------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| List unique authors                          | `git log --format='%an <%ae>' \| sort -u`                                                                                                                      | `%an` is the author name and `%ae` is the author email.                                                                                                      |
| List unique committers                       | `git log --format='%cn <%ce>' \| sort -u`                                                                                                                      | `%cn` is the committer name and `%ce` is the committer email.                                                                                                |
| Show author and committer for each commit    | `git log --format='%h %an <%ae> \| %cn <%ce>'`                                                                                                                 | Use this to find commits where the author and committer differ.                                                                                              |
| Count commits by author                      | `git shortlog -sne`                                                                                                                                            | `-s` gives a summary, `-n` sorts by count, and `-e` shows emails. Groups by author.                                                                          |
| Count commits by committer                   | `git shortlog -sne --committer`                                                                                                                                | `--committer` groups by committer instead of author.                                                                                                         |
| Search history by author                     | `git log --author="Jane Doe"`                                                                                                                                  | The value is a regex. Use `--author="jane@example.com"` to match by email.                                                                                   |
| Search history by committer                  | `git log --committer="Jane Doe"`                                                                                                                               | Matches the committer's name or email. The value is a regex, so `--committer="jane@example.com"` also works. Matching is case-sensitive unless you add `-i`. |
| Amend the author of the last commit          | `git commit --amend --author="Jane Doe <jane@example.com>" --no-edit`                                                                                          | Rewrites the last commit. The committer becomes your configured identity.                                                                                    |
| Reset the author to your current identity    | `git commit --amend --reset-author --no-edit`                                                                                                                  | Resets both the author and the author date.                                                                                                                  |
| Rewrite the author of several recent commits | `git rebase -r <base> --exec 'git commit --amend --author="Jane Doe <jane@example.com>" --no-edit'`                                                            | Replace `<base>` with the commit before the first one to change.                                                                                             |
| Rewrite author across all history            | `git filter-repo --commit-callback 'if commit.author_email == b"old@example.com": commit.author_email = b"new@example.com"; commit.author_name = b"New Name"'` | Requires [`git-filter-repo`](https://github.com/newren/git-filter-repo). Callbacks work on bytes. Change the `committer_*` fields to rewrite the committer.  |
