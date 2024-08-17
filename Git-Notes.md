## Add and remove submodules

### Get all submodules of a repo

```bash
$ git submodule update --init --recursive
```

### Remove a submodule from a repo [source](https://gist.github.com/kyleturner/1563153)

To remove a submodule you need to:

- Delete the relevant line from the `.gitmodules` file.
- Delete the relevant section from `.git/config`.
- Run `git rm --cached path_to_submodule` (no trailing slash).
- Commit and delete the now untracked submodule files.

## Check diff between local and remote branches

Steps:

1. go to your repo and do `git fetch`
2. type `git diff <local_branch_name> <remote_branch_name>`
3. check your file changes
4. make `git merge`

Some options to try in step 2 are:

1. `git diff --sumary FETCH_HEAD` - gives an overview of the changes.
2. `git diff --stat FETCH_HEAD` - gives more information than `--summary`.
3. `git diff FETCH_HEAD -- <some_dir/some_file>` - show information only for a
   selected file.

[source 1](https://stackoverflow.com/a/1800787),
[source 2](https://stackoverflow.com/a/11935678),
[source 3](https://stackoverflow.com/a/33289679)

## Cloning a repo with HTTPS

cloning public repo

```
$ git clone https://github.com/atmantree/exercism.git
```

cloning using user and password (avoid this)

```bash
$ git clone https://[username]:[password]@github.com/atmantree/exercism.git
```

## Create an orphan branch

```bash
$ git checkout --orphan branch-name
$ git rm -rf .
$ rm .gitignore   # if is any other ignored file, remove it too
$ touch some_file
$ git commit -a -m "Initial commit"
$ git push -u origin branch-name
```

## Create remote branch

Configure git with `push.default = current` to make life easier:

```bash
$ git push -u
```

`-u` will track remote branch of same name. No with this configuration you will
auto-guess the remote reference to git push. From 
[git.config documentation](http://git-scm.com/docs/git-config):

> **push.default**
> 
> Defines the action git push should take if no refspec is explicitly given.
>
> `push.default = current` - push the current branch to update a branch with the same name on the receiving end. Works in both central and non-central workflows.

## Delete local branch

To delete a local branch type:

```bash
git branch -d <branch_name> 
git branch -D <branch_name> # shortcut for git branch --delete --force
```

## Delete remote branch

Type the following to delete a remote branch:

```bash
git push <remote> --delete <branch_name>
git push <remote> :<branch_name> # maybe this way is hard to remember.
```

## Rename local branch

If you want to rename a branch while pointed to any branch, do:

```bash
git branch -m <old_name> <new_name>
```

If you want to rename the current branch, you can do:

```bash
git branch -m <new_name>
```

[source](https://stackoverflow.com/a/6591218)

## Rename remote branch

If you want to rename (or move) a remote branch, type:

```bash
git push <remote> :<old_name> <new_name>
```

Remember to reset the upstream branch to the new name, switch to the branch and type:

```bash
git push <remote> -u  <new_name>
```

## Set git user

```bash
$ git config --global user.email ####
$ git config --global user.name "####"
```

## Track remote branch

```bash
$ git checkout --track [remote-name]/[branch-name]
```

## Get last N commits from log

```bash
$ git log --pretty=oneline | head -n [number-of-lines]
```

[source](https://stackoverflow.com/a/10346226)

or

```bash
$ git log -n [number-of-lines]

// or

$ git log -[number-of-lines]
```

[source](https://stackoverflow.com/a/10347287)

## Use of git stash

Use `git stash` to save the current state of the working directory of the repo,
while we checkout another branch without commiting.

The command to get back the changes we made is `git stash pop`.

## Pull all repos in a directory

Script or one-liner.

```bash
#!/usr/bin/env bash

find . -maxdepth 1 -not -name ".*" -type d -execdir bash -c 'echo {} && cd {} && git pull && cd ..' \;
```
