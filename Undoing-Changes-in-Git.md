## Undoing Uncommitted Changes

### Discard Changes in a Specific File

1. **Check the status**:
   - Use `git status` to see which files have been modified.

2. **Discard changes**:
   - To discard changes in a specific file, use:
     ```sh
     git checkout -- <file>
     ```

### Discard All Uncommitted Changes

1. **Reset changes**:
   - To discard all uncommitted changes (be cautious as this is irreversible), use:
     ```sh
     git reset --hard
     ```

## Undoing Committed Changes

### Undo the Last Commit

1. **Undo the commit**:
   - To undo the last commit and move the changes back to the staging area, use:
     ```sh
     git reset --soft HEAD^
     ```

### Revert a Commit

1. **Find the commit hash**:
   - Use `git log` to find the commit hash of the commit you want to revert.
     ```sh
     git log
     ```
     Example output:
     ```
     commit 39a3e4d1c8ed76c40eac502ca39dc76b4d7b0be5
     Author: John Doe <john@example.com>
     Date:   Tue Jun 1 12:00:00 2024 +0300
     
         Added new feature
     ```

2. **Revert the commit**:
   - To create a new commit that undoes the changes introduced by a specific commit, use:
     ```sh
     git revert <commit-hash>
     ```

## Undoing Changes Already Pushed to Remote

### Undo Local Changes and Force Push

1. **Undo local changes**:
   - Undo local changes as described above.

2. **Force push**:
   - Force push the changes to the remote repository:
     ```sh
     git push origin <branch-name> --force
     ```

### Revert Changes and Push

1. **Revert changes**:
   - Revert the commit as described above.

2. **Push changes**:
   - Push the revert commit to the remote repository:
     ```sh
     git push origin <branch-name>
     ```

## Undoing Changes in Specific Files

### Revert Changes in a Specific File

1. **Identify commit**:
   - Use `git log` to find the commit where the changes were introduced.
   
2. **Revert changes in the file**:
   - Revert changes in the specific file to a specific commit:
     ```sh
     git checkout <commit-hash> -- <file>
     ```


## Completely empty a remote Git repository

### 1. Create a New Repository Locally
Create a new directory and initialize a Git repository. Add your files and make the initial commit.
```sh
mkdir foo
cd foo
git init
```

### 2. Add your files and make the initial commit
```sh
git add .
git commit -m "Initial commit"
```

### 3. Set Up Remote
Add the URL of the remote repository as the origin and set the upstream branch for your local master branch to track the remote master branch.

```sh
git remote add origin <url-of-remote>
git branch --set-upstream-to=origin/master master
```

### 4. Push New History

Force-push your new commit history to the remote repository.

```sh
git push -f origin master
```

### 5. Delete Obsolete Remote Branches (Optional)

If needed, delete any obsolete remote branches.

```sh
git push origin :deprecated-branch
```
## Remove a .env File from git history

```
git filter-branch --index-filter "git rm -rf --cached --ignore-unmatch .env" HEAD
```
```
git push --force
```