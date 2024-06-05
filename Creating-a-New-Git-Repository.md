### Step 1: Initialize a New Repository

1. **Open Command Prompt or PowerShell**:
   - Press `Win + R`, type `cmd` or `powershell`, and press Enter.

2. **Navigate to your project directory**:
   - Use the `cd` command to change to the directory where you want to create your repository.
     ```sh
     cd path\to\your\project
     ```

3. **Initialize the repository**:
   - Run the following command to initialize a new Git repository:
     ```sh
     git init
     ```
   - This command creates a new `.git` directory in your project folder, which contains all the metadata and version history for your project.

### Step 2: Add Files to the Repository

1. **Add files to the staging area**:
   - Add the files you want to track to the staging area using the `git add` command. You can add individual files or use `.` to add all files.
     ```sh
     git add filename
     ```
     or
     ```sh
     git add .
     ```

2. **Commit the files**:
   - Commit the files to the repository with a descriptive commit message.
     ```sh
     git commit -m "Initial commit"
     ```

### Step 3: Connect to a Remote Repository (Optional)

1. **Add a remote repository**:
   - If you have a remote repository (e.g., on GitHub, GitLab, or Bitbucket), you can add it as a remote to your local repository.
     ```sh
     git remote add origin https://github.com/user/repository.git
     ```

2. **Push changes to the remote repository**:
   - Push your initial commit to the remote repository.
     ```sh
     git push -u origin master