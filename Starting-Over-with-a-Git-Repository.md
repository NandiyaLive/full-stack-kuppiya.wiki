If you need to start over with a Git repository, you don't necessarily have to revert it to its original state. Instead, you can create a new repository with the desired initial commit locally and then force-push it to the remote repository.

#### 1. Create a New Repository Locally

- Create a new directory.
    ```sh
    mkdir foo
    cd foo
    ```
- Initialize a Git repository with the initial commit that you want.
    ```sh
    git init
    ```
    
- Add your files and make the initial commit
    ```sh
    git commit -m "Initial commit"
    ```

### 3. Set Up Remote
- Add the URL of the remote repository as the origin and set the upstream branch for your local master branch to track the remote master branch.
    ```sh
    git branch -M main
    git remote add origin <url-of-remote>
    git branch --set-upstream-to=origin/main main
    ```

### 4. Push New History
- Force-push your new commit history to the remote repository.
    ```sh
    git push -f origin main
    ```

### 5. Delete Obsolete Remote Branches (Optional)
- If there are any obsolete remote branches left, you can delete them.
    ```sh
    git push origin :deprecated-branch
    ```