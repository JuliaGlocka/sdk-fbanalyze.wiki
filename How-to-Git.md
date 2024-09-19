! Use bash autocomplete

# Create a branch

## Naming

```
feat/1/featname
```

## Commands

```
git branch feat/1/featname
git checkout feat/1/featname
```

# Commit the changes

* Commit often
* Commit only working features

## Formatting

* Use action as the first word

```
git commit -m "add Dockerfile"
```

* DON'T use non-imperative style
```
git commit -m "added Dockerfile"
```

* State the fact that file been added, not what inside of it
```
git commit -m "add Dockerfile"
```
* When editing file - state which file is it and what's changed in it 
```
git commit -m "Dockerfile: expose port 5000"
```

* Committing single file change is usually good idea when this change acts as a separate feature. 
* 

* Push the branch to remote
* 