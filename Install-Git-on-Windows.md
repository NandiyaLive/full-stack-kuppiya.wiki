# Install Git on Windows and Configure It for Terminal and PowerShell

## Step 1: Download Git

1. **Go to the Git website**:
   - Open your web browser and go to the [Git website](https://git-scm.com/).

2. **Download the installer**:
   - Click on the "Download" button to get the latest version of Git for Windows.

## Step 2: Install Git

1. **Run the installer**:
   - Locate the downloaded `.exe` file and double-click it to run the installer.

2. **Setup Wizard**:
   - Follow the instructions in the setup wizard. Most default options are suitable for standard use.
   
   - **Adjusting your PATH environment**:
     - When prompted to adjust the system PATH, choose "Git from the command line and also from 3rd-party software."
   
   - **Choosing the SSH executable**:
     - Use the bundled OpenSSH.
   
   - **Configuring the line ending conversions**:
     - Choose "Checkout Windows-style, commit Unix-style line endings."
   
   - **Choosing the terminal emulator**:
     - Select "Use MinTTY (the default terminal of MSYS2)."
   
   - **Configuring extra options**:
     - You can leave the default options selected.
   
   - **Configuring experimental options**:
     - You can leave these options unchecked unless you know you need them.

3. **Complete the installation**:
   - Click "Install" and wait for the installation to complete. Once done, click "Finish."

## Additional Step: If You Didn't Choose "Git from the command line and also from 3rd-party software"

If you didn't choose the option "Git from the command line and also from 3rd-party software" during installation, you need to add Git to your system PATH manually.

1. **Open Environment Variables**:
   - Press `Win + R`, type `sysdm.cpl`, and press Enter.
   - Go to the "Advanced" tab and click on "Environment Variables."

2. **Edit PATH variable**:
   - Under "System variables," find and select the `Path` variable, then click "Edit."
   - Click "New" and add the path to your Git `bin` and `cmd` folders. By default, these are:
     ```
     C:\Program Files\Git\bin
     C:\Program Files\Git\cmd
     ```
   - Click "OK" to close all dialogs.

## Step 3: Verify the Installation

1. **Open Command Prompt or PowerShell**:
   - Press `Win + R`, type `cmd` or `powershell`, and press Enter.

2. **Check Git version**:
   - Type `git --version` and press Enter.
   - You should see the Git version number, confirming that Git is installed.

## Step 4: Configure Git

1. **Set up your username and email**:
   - Open Command Prompt or PowerShell.

   - Set your global username:
     ```sh
     git config --global user.name "Your Name"
     ```

   - Set your global email:
     ```sh
     git config --global user.email "your.email@example.com"
     ```