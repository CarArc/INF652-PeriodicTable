This course runs in a virtual Linux machine on your computer. To run the course, you first need to download each of the following if you don't already have them:

*   [Docker Engine](https://docs.docker.com/engine/) [Already Installed on this machine]
*   [VS Code](https://code.visualstudio.com/download) and the [Dev Containers](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers) extension [AntiGravity - based on VSCode]
*   [Git](https://git-scm.com/downloads)[Already Installed on this machine]

Then, ensure that the dev containers are running inside Docker. The files must be downloaded inside Docker for CodeRoad submission to work correctly. 

***I don't want you to start by building the files. I want you to get the environment working first. ***

Simply having the code on the local machine is not acceptable. The code must run withtin a Linux machine inside Docker. Once this is established, then connect to the dev container, and follow these instructions to start the course:


1.  Open a terminal and clone the RDB Alpha repo if you don't already have it with `git clone https://github.com/freeCodeCamp/rdb-alpha`
2.  Navigate to the `rdb-alpha` directory in the terminal with `cd rdb-alpha`, and open VS Code with `code .`

If you want to save your progress to your freeCodeCamp account, do the following:

1.  Generate a user token if you don't already have one:

Generate User Token

5.  Copy your user token:

Copy User Token

9.  In the VS Code that opened, find and open the file named `Dockerfile`. At the bottom of the file, paste your token in as the value for the `CODEROAD_WEBHOOK_TOKEN` variable. It should look like this: `ENV CODEROAD_WEBHOOK_TOKEN=your-token-here`

Caution

If you log out of freeCodeCamp before you complete the entire Build a Periodic Table Database course, your user token will be deleted and your progress will not be saved to your freeCodeCamp account.

7.  Open the command palette in VS Code by expanding the "View" menu and clicking "Command Palette..." and enter `Dev Containers: Rebuild and Reopen in Container` in the input.
8.  A new VS Code window will open and begin building the Docker image. It will take several minutes the first time.
9.  Once it is finished building, open the command palette again and enter `CodeRoad: Start` to open CodeRoad.
10.  In the CodeRoad window, click "Start New Tutorial" and then the "URL" tab at the top.
11.  Copy the course URL below, paste it in the URL input, and click "Load".

Copy Course URL

15.  Click "Start" to begin.
16.  Follow the instructions in CodeRoad to complete the course. Note: You may need to restart the terminal once for terminal settings to take effect and the tests to pass.

Ona Setup

This course runs in a virtual Linux machine using Ona. Follow these instructions to start the course:

1.  [Create an Ona account](https://app.ona.com/login?navigateTo=%2Fsettings%2Fsecrets) if you don't have one

If you want to save your progress to your freeCodeCamp account, do the following:

4.  Generate a user token if you don't already have one:

Generate User Token

8.  Copy your user token:

Copy User Token

12.  Navigate to your [Ona secrets page](https://app.ona.com/settings/secrets)
13.  Create a new secret named `CODEROAD_WEBHOOK_TOKEN`
14.  In the `Secret` field, paste your token

16.  Click the start button below this list
17.  In the modal that pops up, click the create button
18.  Once the virtual Linux machine is finished loading, start the CodeRoad extension by:
    *   Clicking the "hamburger" menu near the top left of the VSCode window,
    *   Going to the `View` menu,
    *   Clicking on the `Command Palette` option,
    *   and running the `CodeRoad: Start` command
    *   In the CodeRoad window, click "Start New Tutorial" and then the "URL" tab at the top.
    *   Copy the course URL below, paste it in the URL input, and click "Load".
    
    Copy Course URL
    
    *   Click "Start" to begin.
19.  Follow the instructions in CodeRoad to complete the course

Note

Clicking the button below will start a new project. If you have previously started the Build a Periodic Table Database course, go to [your Ona dashboard](https://app.ona.com/) to continue.

Learn more about [Ona workspaces.](https://forum.freecodecamp.org/t/relational-database-curriculum-in-ona/760889)

Caution

If you log out of freeCodeCamp before you complete the entire Build a Periodic Table Database course, your progress will not be saved to your freeCodeCamp account.

, Opens in new windowStart the project  

Complete both steps below to finish the challenge.

* * *

## Step 1: Complete the project

The project runs in a virtual machine, complete the user stories described in there and get all the tests to pass to finish step 1.

Important: After you pass all the project tests, save a dump of your database into a `periodic_table.sql` file, as well as your `element.sh` file, so you can complete step 2. There will be instructions on how to do that within the virtual machine.

* * *

## Step 2: Submit your code

When you have completed the project, save all the required files into a public repository and submit the URL to it below.

Required files: `periodic_table.sql`, `element.sh`