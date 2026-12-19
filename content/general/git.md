---
title: "Git"
draft: false
description: "Comprehensive Git notes covering commands, workflows, repository management, and advanced techniques for version control. Essential for developers and DevOps."
summary: "A detailed reference for Git users, from basic operations to advanced topics like SVN migration, cleaning repositories, and troubleshooting."
---

{{< toc >}}

## Configuration

Edit _.gitconfig_ and show current values:

```bash
git config --global --edit
git config --global user.name
git config --global user.email
```

Set author name and email:

```bash
git config --global user.name "author_name"
git config --global user.email email_address
```

Show all repository settings:

```bash
git config --list
```

Sort branches by date:

```bash
git config --global branch.sort -committerdate
```

## Commands

Remove all git tags locally and remotely:

```bash
git tag -d $(git tag -l)
git fetch
git push origin --delete $(git tag -l)
git tag -d $(git tag -l)
```

Interactively choose hunks of a patch between the index and the work tree:

```bash
git add --patch
```

Remove paths only from the index:

```bash
git rm --cached
```

Discard changes in a file:

```bash
git checkout <hash> -- file_name
```

Replace the tip of the current branch by creating a new commit:

```bash
git commit --amend
```

Revert existing commits:

```bash
git revert commit_hash
```

Create a new branch:

```bash
git checkout -b <branch_name>
git branch <branch_name>
git branch <branch_name> <upstream_name>/<remote_branch>
```

Add a remote repository:

```bash
git remote add <upstream_name> <url>
```

Push upstream and create a Merge Request:

```bash
git push -u <upstream_name> -o merge_request.create
```

Merge without checkout and push:

```bash
git fetch . <src_branch>:<dst_branch>
git push --all
```

Remove a file from all commits:

```bash
git filter-branch --index-filter 'git rm -rf --cached --ignore-unmatch <file>' --prune-empty -- --all
git filter-repo --path <file> --invert-paths
```

Delete a remote branch:

```bash
git push --delete origin <remote branch>
```

Add a file from another branch:

```bash
git checkout <from branch> <file or directory>
```

Pull a branch from another remote repository:

```bash
git remote add <remote label> <url>
git pull <remote label> <remote branch name>:<new local branch name>
```

Commit with a custom date:

```bash
git commit -am "message" --date "mm/dd/yyyy"
```

Show who last modified each line of a file:

```bash
git blame <file name>
```

Replace objects:

```bash
git replace
```

Restore removed commits:

```bash
git reflog
git log -g
git fsck --full
git branch <branch name> <hash of lost commit>
```

Run the garbage collector:

```bash
git gc --full
```

Show repository size:

```bash
git count-objects -v
```

Search across all commits:

```bash
git grep '<text>' $(git rev-list --all)
```

Show a file in another branch or commit:

```bash
git show <branch/commit>:<path to file>
```

Rename a branch:

```bash
git branch -m <current name> <target name>
```

Show deleted files:

```bash
git log --all --diff-filter=D --name-only --pretty=format:'%h %ad %s' --date=short
```

Force push safely (with lease and integrity check):

```bash
git push --force-with-lease --force-if-includes
git push --force-with-lease=<ref>:<hash> --force-if-includes
```

## Create a new repository

Create the folder and initialize it on the server:

```bash
mkdir example.git
cd example.git
git init --bare --share
useradd -s /usr/bin/git-shell -d /git git
```

Create a local repository and add a remote:

```bash
git init
git remote add origin ssh://username@example.com/var/git/example.git
touch changelog
git add changelog
git commit -a -m"Initial commit"
git push origin master
```

**[Git ignore templates](https://github.com/github/gitignore)**

## Clone

Clone a large SVN repository:

```bash
git svn clone -r1:HEAD http://my-project.googlecode.com/svn/ --authors-file=users.txt --no-metadata -s my_project
git svn fetch -r1:HEAD --authors-file=users.txt
```

Clone and auto checkout:

```bash
git clone --branch
```

Clone a specific branch:

```bash
git clone --branch --single-branch
```

Apply a range of commits:

```bash
git cherry-pick <start hash of commit - 1>..<end hash commit>
```

Create and apply a patch:

```bash
git diff --binary <> > <name>.patch
git format-patch <>
git apply <name>.patch
```

## Stash

Stash the changes:

```bash
git stash
git stash apply
git stash --save "message_text"
```

## Reset

Unstage:

```bash
git reset HEAD file_name
```

Reset the index and working tree:

```bash
git reset --hard commit_hash
```

Keep the index and working tree untouched:

```bash
git reset --soft commit_hash
```

Reset the index but not the working tree (default):

```bash
git reset --mixed commit_hash
```

Reset using a reflog index:

```bash
git reflog
git reset HEAD@{<index>}
```

Remove the HEAD link to reset a branch:

```bash
git update-ref -d HEAD
```

## Log

Show log with graph:

```bash
git log --decorate --graph --branches --oneline
git log --all --decorate --graph --oneline
```

## BFG Repo-Cleaner

Install (clone mirror):

```bash
git clone --mirror git://example.com/some-big-repo.git
```

Clean the repository:

```bash
java -jar bfg.jar --strip-blobs-bigger-than 100M some-big-repo.git
```

Replace passwords:

```bash
bfg --replace-text passwords.txt my-repo.git
```

Remove files and folders:

```bash
bfg --delete-folders .git --delete-files .git --no-blob-protection my-repo.git
```

## SVN to GIT

1. Create a commits authors file:

    ```bash
    svn log --xml | grep author | sort -u | perl -pe 's/.*>(.*?)<.*/$1 = /' > users.txt
    ```

2. Fill in the authors in the form:

    ```text
    krasnovov = Krasnov Oleg Viktorovich <krasnovov@example.com>
    ```

3. Clone the repository:

    * ```bash
      git svn clone http://my-project.googlecode.com/svn/ --authors-file=users.txt --no-metadata -s my_project
      ```

    * If the repository is very large and times out, use a host with a fast file system.
    * To continue, execute:

      ```bash
      git svn fetch --authors-file=../users.txt
      ```

    * To clone up to a specific revision, use the `-rXXX:HEAD` parameter:

      ```bash
      git svn clone -rXXX:HEAD http://my-project.googlecode.com/svn/ --authors-file=users.txt --no-metadata -s my_project
      git svn fetch -rXXX:HEAD --authors-file=../users.txt
      ```

4. Create a `.gitignore` file:

    ```bash
    git svn show-ignore > .gitignore
    ```

5. Create a backup.

6. Convert branches and tags:

    ```bash
    for t in $(git for-each-ref --format='%(refname:short)' refs/remotes/tags); do git tag ${t/tags\//} $t && git branch -D -r $t; done
    for b in $(git for-each-ref --format='%(refname:short)' refs/remotes); do git branch $b refs/remotes/$b && git branch -D -r $b; done
    ```

7. Remove tags and branches with an `@xxx` suffix:

    ```bash
    for p in $(git for-each-ref --format='%(refname:short)' | grep @); do git branch -D $p; done
    for p in $(git for-each-ref --format='%(refname:short)' | grep @); do git tag -d $p; done
    ```

8. Push the local repository to the remote:

    ```bash
    git branch -d trunk
    git remote add origin git@my-git-server:myrepository.git
    git push origin --all
    git push origin --tags
    ```

To synchronize changes made in SVN, restore the backup from step 5 and repeat the steps:

```bash
git svn fetch --authors-file=../users.txt
```

## GPG

### Copy a key to another machine

PC1:

```bash
gpg --list-keys
gpg --export <Key ID> > public.key
gpg --export-secret-key <Key ID> > private.key
```

PC2:

```bash
gpg --import public.key
gpg --import --allow-secret-key-import private.key
gpg --list-secret-keys --keyid-format=long
git config --global user.signingkey <Key ID>
git config --global commit.gpgsign true
```

## Credentials

Store credentials:

```bash
git config --global credential.helper store
```

Store credentials in memory:

```bash
git config --global credential.helper 'cache --timeout=<time>'
```

Use a script:

```bash
#!/bin/bash

echo username=<username>
echo password=<password>
```

```bash
git config --global credential.helper '<path to script>'
```

## Worktree

Create a worktree:

```bash
git worktree add <path> <branch>
git worktree add --track -b <branch> <path> <remote>/<branch>
```

List worktrees:

```bash
git worktree list
```

Remove a worktree:

```bash
git worktree remove <path>
```

## LFS

Install:

```bash
git lfs install
```

Track a file:

```bash
git lfs track "<template>"
```

Migrate a file:

```bash
git lfs migrate import --include="<template>" --everything
```

Show tracked files:

```bash
git lfs ls-files
```

## Troubleshooting

### Windows

Filename too long:

```bash
git config --global core.longpaths true
```

Illegal instruction:

```bash
git config --global core.fscache true
```
