---
title: "Sparse checkout"
date: 2025-02-16T00:00:00-00:00
draft: false
weight: 30
keywords: []
tags:
  - source-control
  - git
---

When working with large repositories, it can be difficult or destructive to work on multiple branches. As you check out code to modify things in one part of the repository, you can (and will) affect other areas of the repository.

Instead, you can do a [git sparse checkout](https://git-scm.com/docs/git-sparse-checkout). Using this method, you can clone your git repository, but only a certain path or set of paths.

> [!TIP]
>
> Steps to do a sparse git clone:
>
> - `git clone --no-checkout --filter=blob:none --sparse -b <branch-name> git@github.com:user/repo-name.git <optional clone path on filesystem>`
> - `git -C <cloned-repository-path> sparse-checkout set path/to/code optional-other/path/to/code`
> - `git -C <cloned-repository-path> checkout <branch-name>`
>
> *read more in the [sparse checkout steps section](#git-sparse-checkout-steps)*

## Git sparse checkout steps

- Clone your repository as a partial, sparse clone with no checkout:
  - `git clone --no-checkout --filter=blob:none --sparse -b <branch-name> git@github.com:user/repo-name.git <optional clone path on filesystem>`
    - `--no-checkout` skips populating the working tree, so nothing is written until you've chosen your paths.
    - `--filter=blob:none` skips downloading file contents until they're needed, so you only fetch the files in your chosen paths.
    - `--sparse` sets up the sparse checkout during the clone.
    - `-b <branch-name>` clones the branch you want (i.e. `main`). If you leave it off, the remote's default branch is used.
    - If you do not provide a clone path on the filesystem, the repo will be cloned to `repo-name/` (or whatever your repository's name is).
- Using `sparse-checkout set`, tell the repository which path(s) from the parent repository you want in this sparse version of the repository:
  - `git -C <cloned-repository-path> sparse-checkout set path/to/checkout <optional other paths>`
    - You can check out a single path, or multiple code paths, by simply adding more paths from the remote repository after the `git sparse-checkout set` command.
    - Paths must be directories. Files directly in the repository root are always included.
- Finally, check out the branch:
  - `git -C <cloned-repository-path> checkout <branch-name>`
    - `git -C <path>` runs a command as if from inside that directory, so you don't need to `cd`. If you prefer, `cd` into the clone and drop the `-C <path>` part.

You now have a sparse clone. Only the path(s) you included with `git sparse-checkout set ...` will be present, and you can interact with this repository the same way you would a full clone. You can add new branches, commit code, do `git fetch`/`git pull`/`git push`, etc.

> [!NOTE]
>
> Older guides include a `git sparse-checkout init --cone` step. It is no longer needed. `init` is deprecated, and `set` now enables the required config itself. Cone mode is also the default now.

## Example scenario

As an example, say you are working in a monorepo that contains all of your Docker container templates. You are running containers from various places in this repository, and every time you switch branches to a branch that does not have the code for one of your running services, you cause data corruption.

You want to modify only a single container template, which lives at the following path in the repository: `templates/category/template1`. If you check out a new branch, containers `templates/category/template2` and `templates/category/template3` will be affected.

Instead of switching branches for the whole repository, you can do a "sparse checkout" for just the code in `templates/category/template1` in a new path on the filesystem, isolating this container from the rest of your repository:

```shell
git clone --no-checkout --filter=blob:none --sparse -b feat/update-template1 \
  git@github.com:user/repo-name.git repo-template1
git -C repo-template1 sparse-checkout set templates/category/template1
git -C repo-template1 checkout feat/update-template1
```
