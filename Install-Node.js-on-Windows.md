## Step 1: Download Node.js

1. **Go to the Node.js website**:
   - Open your web browser and go to the [Node.js website](https://nodejs.org/).

2. **Download the installer**:
   - Click on the "Download" button for the LTS (Long Term Support) version, which is recommended for most users.

## Step 2: Install Node.js

1. **Run the installer**:
   - Locate the downloaded `.msi` file and double-click it to run the installer.

2. **Setup Wizard**:
   - Follow the instructions in the setup wizard.

   - **Destination Folder**:
     - Choose the installation location or leave the default location, then click "Next."

   - **Node.js runtime, npm package manager, and other tools**:
     - Ensure all components are selected for installation, then click "Next."

   - **Tools for Native Modules**:
     - The installer may suggest installing tools for native modules. These tools are useful if you need to compile native add-ons from npm. Check the box if you think you'll need them.

3. **Complete the installation**:
   - Click "Install" and wait for the installation to complete. Once done, click "Finish."

## Step 3: Verify the Installation

1. **Open Command Prompt or PowerShell**:
   - Press `Win + R`, type `cmd` or `powershell`, and press Enter.

2. **Check Node.js version**:
   - Type the following command and press Enter:
     ```sh
     node -v
     ```
   - You should see the Node.js version number, confirming that Node.js is installed.

3. **Check npm version**:
   - Type the following command and press Enter:
     ```sh
     npm -v
     ```
   - You should see the npm version number, confirming that npm (Node Package Manager) is installed.
