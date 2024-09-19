! Use bash autocomplete

# Create a branch

## Naming

```
feat/1/featname
bug/1/bugname
test/1/tests
```

## Commands

```
git branch feat/1/featname
git checkout feat/1/featname
```

# Commit the changes

Recommendations for the remote repos:

* Commit often
* Commit only working features

Recommendations for the local repos:

* Use partial commits - if you had to edit single file for two separate features - use partial commits (Github Desktop)
* Committing single file change is usually good idea when this change acts as a separate feature
* Committing single file is great when merging branches, this leads to less merge conflicts
* Committing single file is fine when you have a separate entity in a feature, but don't push changes to remote with non-working feature.


## Formatting

* Use non-capitalized commits, PR's, branch names
* Use action as the first word

```
git commit -m "add Dockerfile"
```

* DON'T use non-imperative style
```
git commit -m "added Dockerfile"
```

* State the fact that file has been added and not what inside of it
```
git commit -m "add Dockerfile"
```
* When editing file - state which file is it and what changed 
```
git commit -m "Dockerfile: expose port 5000"
```

* For a full feature set

This is ok when you code is well structured, and you have multiple small edits through the files
```
git commit -m "fetch users from the fb group"
```


# Troubleshoot

## Started editing file in a wrong branch

Use `git stash` https://git-scm.com/docs/git-stash

## How to edit previous commit message 

```
git commit --amend
```

## How to include new changes in last commit

```
git add my_forgotten_file.py
git commit --amend
```

## How to go back to previous commit

```
git reset --hard HEAD
```

NEVER DO THIS IN MAIN BRANCH! This will spoil your git history tree, recommended to use only for your own branches. 

## How to go back to some specific commit

```
git reset --hard <commit_hash>
```

NEVER DO THIS IN MAIN BRANCH! This will spoil your git history tree, recommended to use only for your own branches. 




