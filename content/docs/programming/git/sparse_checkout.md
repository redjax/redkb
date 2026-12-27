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

## Wrapper Script

Save this to `sparse-clone.sh` and use it to simplilfy the Git sparse clone flow. Run it with `-h` or `--help` to see a usage menu, or with no options (just `./sparse-clone.sh`) to be guided through the required inputs.

```shell
#!/usr/bin/env bash
set -euo pipefail

############################################################################################
# Guided sparse clones of git repositories.                                                #
#                                                                                          #
# Wraps the git partial-clone + sparse-checkout flow, prompting for any missing inputs.    #
#                                                                                          #
# Turns this series of commands...                                                         #
#   git clone --no-checkout --filter=blob:none --sparse -b BRANCH REPO DEST                #
#   git -C DEST sparse-checkout set path1 path2/path3 path2/path4/path5                    #
#   git -C DEST checkout BRANCH                                                            #
#                                                                                          #
# ...into a series of prompts, with automation around the steps in between.                #
#                                                                                          #
# Run this script with -h or --help to see usage instructions.                             #
############################################################################################

PROG="${0##*/}"
REPO=""
DESTINATION=""
BRANCH=""
SPARSE_PATHS=()
CREATED_DESTINATION=0

## Remove a partially created clone if the script fails after creating it
cleanup() {
  local status=$?
  if [[ $status -ne 0 && $CREATED_DESTINATION -eq 1 && -n "$DESTINATION" ]]; then
    echo "[ERROR] Failed; removing partial clone: $DESTINATION" >&2
    rm -rf -- "$DESTINATION"
  fi
}
trap cleanup EXIT

errexit() {
  echo "[ERROR] $*" >&2
  exit 1
}

usage() {
  cat << EOF
Usage:
  ${PROG} [OPTIONS]

Options:
  -r, --repo         URL     Git repository URL
  -d, --destination  DIR     Local clone destination (default: repository name)
  -b, --branch       BRANCH  Branch to check out (default: the remote's default branch)
  -p, --path         PATH    Sparse checkout directory (repeatable)
  -h, --help                 Display this help message

Examples:
  ${PROG} \\
    -r git@github.com:user/repo.git \\
    -d my-repo -b main \\
    -p path1 \\
    -p path2/path3

  ## Script will prompt for destination, branch, and path(s) to check out
  ${PROG} -r git@github.com:user/repo.git
EOF
}

## Require a value after an option
require_arg() {
  [[ $2 -ge 2 ]] || errexit "Missing value for $1."
}

## Prompt only when stdin is a terminal
prompt() {
  [[ -t 0 ]] || errexit "$2 not provided and input is not a terminal."
  local reply
  read -r -p "$1" reply
  printf '%s' "$reply"
}

## Strip leading ./ and trailing slashes
normalize_path() {
  local p="$1"
  while [[ "$p" == ./* ]]; do p="${p#./}"; done
  while [[ "$p" == */ ]]; do p="${p%/}"; done
  printf '%s' "$p"
}

## Parse command-line arguments
while [[ $# -gt 0 ]]; do
  case "$1" in
    -r | --repo)
      require_arg "$1" $#
      REPO="$2"
      shift 2
      ;;
    -d | --destination)
      require_arg "$1" $#
      DESTINATION="$2"
      shift 2
      ;;
    -b | --branch)
      require_arg "$1" $#
      BRANCH="$2"
      shift 2
      ;;
    -p | --path)
      require_arg "$1" $#
      SPARSE_PATHS+=("$2")
      shift 2
      ;;
    -h | --help)
      usage
      exit 0
      ;;
    *)
      echo "[ERROR] Unknown option: $1" >&2
      usage >&2
      exit 1
      ;;
  esac
done

## Verify Git is installed
command -v git > /dev/null 2>&1 || errexit "Git is not installed."

## Repository URL
if [[ -z "$REPO" ]]; then
  REPO="$(prompt "Repository URL: " "Repository URL")"
fi
[[ -n "$REPO" ]] || errexit "Repository URL is required."

## Destination (defaults to the repository name)
if [[ -z "$DESTINATION" ]]; then
  default_dest="$(basename "${REPO%/}" .git)"
  DESTINATION="$(prompt "Local clone destination [${default_dest}]: " "Destination")"
  DESTINATION="${DESTINATION:-$default_dest}"
fi
[[ -n "$DESTINATION" ]] || errexit "Destination is required."

## Fail early if the destination exists
[[ ! -e "$DESTINATION" ]] || errexit "Destination already exists: $DESTINATION"

## Branch (blank means the remote's default branch)
if [[ -z "$BRANCH" ]]; then
  BRANCH="$(prompt "Branch [remote default]: " "Branch")"
fi

## Sparse paths: one per line, so paths may contain spaces
if [[ ${#SPARSE_PATHS[@]} -eq 0 ]]; then
  echo
  echo "Enter sparse checkout directories, one per line."
  echo "Press ENTER on an empty line when finished."

  while true; do
    path_input="$(prompt "Path: " "Sparse checkout paths")"
    [[ -z "$path_input" ]] && break
    SPARSE_PATHS+=("$path_input")
  done
fi

## Normalize paths and drop empties
NORMALIZED_PATHS=()
for p in "${SPARSE_PATHS[@]}"; do
  p="$(normalize_path "$p")"
  [[ -n "$p" ]] && NORMALIZED_PATHS+=("$p")
done
SPARSE_PATHS=("${NORMALIZED_PATHS[@]}")

[[ ${#SPARSE_PATHS[@]} -gt 0 ]] || errexit "At least one sparse checkout path is required."

## Display configuration
echo
echo "=================================="
echo " Sparse Git Clone Configuration"
echo "=================================="
echo "Repository:  $REPO"
echo "Destination: $DESTINATION"
echo "Branch:      ${BRANCH:-<remote default>}"
echo "Paths:"
printf '  - %s\n' "${SPARSE_PATHS[@]}"
echo "=================================="
echo

## Clone (partial + sparse, no checkout yet)
echo "[1/3] Cloning repository"

clone_args=(--no-checkout --filter=blob:none --sparse)
[[ -n "$BRANCH" ]] && clone_args+=(-b "$BRANCH")

CREATED_DESTINATION=1
git clone "${clone_args[@]}" -- "$REPO" "$DESTINATION"

## Resolve the branch name if none was given
if [[ -z "$BRANCH" ]]; then
  BRANCH="$(git -C "$DESTINATION" symbolic-ref --short HEAD)"
fi

echo

## Configure sparse checkout paths (read from stdin to be safe with odd names)
echo "[2/3] Configuring sparse checkout paths"

printf '%s\n' "${SPARSE_PATHS[@]}" | git -C "$DESTINATION" sparse-checkout set --cone --stdin

echo

## Check out the branch
echo "[3/3] Checking out branch: $BRANCH"

git -C "$DESTINATION" checkout "$BRANCH"

CREATED_DESTINATION=0

## Print summary
echo
echo "=================================="
echo " Sparse clone completed"
echo "=================================="
echo "Local path: $(cd "$DESTINATION" && pwd)"
echo "Branch:     $BRANCH"
echo "Paths:"
printf '  - %s\n' "${SPARSE_PATHS[@]}"
echo

```
