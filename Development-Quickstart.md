This page shows how to start developing the copilot-continue-checkpoints plugin based on Continue.
### Prerequisites

* [Visual Studio Code](https://code.visualstudio.com/)
* [Git](https://git-scm.com/)
* [Node.js (20.11 LTS or higher)](https://nodejs.org/en/download/package-manager)

### Steps

These steps are done on Windows 10. Let the team know if you need help doing this on a different operating system.
1. Go to the [repository](https://github.com/gutbash/copilot-continue-checkpoints), click on the green Code button, then hit the copy icon.

![image](https://github.com/user-attachments/assets/29200a4c-d840-449f-8ece-35dfac700351)

2. Choose a place to store this project, then navigate into it.

![image](https://github.com/user-attachments/assets/63c18e66-d8c1-43c6-ba09-debafb446f81)

3. Right-click on a space in the projects folder, hit `Show more options`, then `Git Bash Here`. In the window that appears, paste `git clone git@github.com:gutbash/copilot-continue-checkpoints.git`. This will clone the repository to your projects folder.

![image](https://github.com/user-attachments/assets/f5bdb47f-131d-4b20-9ef4-65ea4f5f054d)

Navigate into the copilot-checkpoints folder. Right-click on a space in the projects folder, hit `Show more options`, then `Open with Code`. This will open the project in VSCode.

![image](https://github.com/user-attachments/assets/c39a84f1-46a5-496d-aceb-a84fed9aa3b8)

4. Click Terminal in the top left, then `New Terminal`. You can also press **Ctrl+Shift+`**

![image](https://github.com/user-attachments/assets/d767a281-adfb-4d0c-bcbd-a526abeb3a44)

5. Ensure VSCode is set to use PowerShell by default

![image](https://github.com/user-attachments/assets/1b8f901a-0491-4673-82f4-510f138c993c)

6. Hit `Ctrl+Shift+P` to open the VSCode command palette, type `Tasks`, select `Tasks: Run Task` and select **install-all-dependencies**. This may take a while, be patient.

![image](https://github.com/user-attachments/assets/9a457c47-7df2-475c-acbf-39e2c5dedf17)

_If you run into an issue here, it's probably because you don't have PowerShell scripts enabled, see [Enable PowerShell Scripts](https://github.com/gutbash/copilot-continue-checkpoints/wiki/Enable-PowerShell-Scripts)_

7. Press F5 to start the development server (the F5 key is usually located on the top row of the keyboard). This will open a new VSCode window, and begin a local webpage to test development.

8. The original window is your (1) development environment where you can develop the plugin. The new window that opens is your (2) test environment where you can test the plugin, and you can access the webpage by accessing `localhost:5173` in your web browser.

![image](https://github.com/user-attachments/assets/682d4f1e-4668-4cc7-828f-f2f653795862)

9. Press Ctrl+Shift+P in your (1) development environment, then search for Developer: Toggle Developer Tools. This will open a new window.

![image](https://private-user-images.githubusercontent.com/44552816/383740543-ba607283-a837-4da4-bf8d-efa07d75a9db.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MzE1MzUzMzAsIm5iZiI6MTczMTUzNTAzMCwicGF0aCI6Ii80NDU1MjgxNi8zODM3NDA1NDMtYmE2MDcyODMtYTgzNy00ZGE0LWJmOGQtZWZhMDdkNzVhOWRiLnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDExMTMlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQxMTEzVDIxNTcxMFomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPWMzNWE1ODFjMDI4YjEzODAyYTY0ZjBkZWI0MDhhYzExNGNkNDI1MjgxY2M4MzNjZGVkNzhiMWRhMWRmM2RhYzYmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0In0.wwDI9WhouUjQRDejgcVeHntEJeEIuZ6m0HIV9wNTOBU)

10. This new window allows you to see development messages that occur in the (2) test environment.

![image](https://github.com/user-attachments/assets/6a3b6713-a1d9-4f1c-9dab-bdf9917f2d9b)

11. In the development environment, navigate to `./extensions/.continue-debug/config.json`.

![image](https://github.com/user-attachments/assets/58bf36d8-c3af-4b0f-976c-de7abf5bd989)

12. Under **tabAutocompleteModel** enter our api key under **apiKey** and append the following block of code under **customCommands**

![image](https://github.com/user-attachments/assets/42e85bf2-9d6b-40d8-96c6-4475adb9c389)

```
"tabAutocompleteOptions": {`
   `"useCopyBuffer": false,`
   `"maxPromptTokens": 400,`
   `"prefixPercentage": 0.5,`
   `"multilineCompletions": "always"`
 `}
```
Congratulations! You can start developing the plugin.