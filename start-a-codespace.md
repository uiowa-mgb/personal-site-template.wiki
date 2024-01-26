So you have copied a bunch a files, you naturally ask "how do I edit these?". The easiest way to edit the repository is to used github's "codespaces". This service hosts a browser based version of vscode for you to use. This guide will show you how to start a codespace and a few extensions that are worth enabling.

# Starting
1) Log into github
2) Navigate to your personal site repo
3) Click the "Code" button
   ![Alt text](img/codespace/image.png)
4) Click the "codespaces" tab
   ![Alt text](img/codespace/image-1.png)
5) Click the "create codespace on main" button
   ![Alt text](img/codespace/image-2.png)
6) this will open a new tab with vscode
   ![Alt text](img/codespace/image-3.png)
7) From here you can install extensions by clicking
  ![Alt text](img/codespace/image-4.png)
8) Suggested extensions
   1) [https://marketplace.visualstudio.com/items?itemName=redhat.vscode-yaml](https://marketplace.visualstudio.com/items?itemName=redhat.vscode-yaml)

# Editing the page

1) open the document you want to edit. In this case `config.yaml`
    ![Alt text](img/codespace/image-5.png)
2) Make a change and save
3) You'll see the "source control" tab have a number pop up
   ![Alt text](img/codespace/image-6.png)
4) Click onto the "source control" tab. You chould see a list of all files you changed
    ![Alt text](img/codespace/image-7.png)
5) Click the `+` button on every file you want to save changes to your repository
   ![Alt text](img/codespace/image-8.png)
6) Enter a "commit message" and click "commit"
   ![Alt text](img/codespace/image-9.png)
7) click "sync changes" to save the changes to your repo
   ![Alt text](img/codespace/image-10.png)
8) You'll get a popup, click "yes" or "don't show again"
   ![Alt text](img/codespace/image-11.png)
9) going back to the github repo you can see the new commit on the `config.yaml` file
    ![Alt text](img/codespace/image-12.png)