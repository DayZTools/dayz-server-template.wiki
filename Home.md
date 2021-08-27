## Install tools

The following tools will make editing the config as easy as possible:

- [VSCode](https://code.visualstudio.com/download) - File editor, allows easy editing of files.
- [Git](https://git-scm.com/) - Version control system, ensure that changes are tracked and enables syncing with GitHib.

### Git user configuration

Run the following commands from a terminal window in VSCode, or from your command prompt (cmd/PowerShell). These commands do not respond when successful.

```cmd
git config --global user.email "YOUREMAIL@DOMAIN.COM"
git config --global user.name "YOUR NAME"
```

##  Process to enable automatic deployment for a DayZ Nitrado server from your github repo.

1. Create your repo (or clone this template repo and replace the server files with your own).
1. Ensure the server files are uploaded to a subfolder in the repo, it's best if this subfolder matches the name of the folder on the server (dayzOffline.chernarusplus):  
![Folder structure](https://i.ibb.co/s2tXsbz/2021-04-11-13h21-04.png)
1. [Create Discord Webhook](Webhook)
1. [Create GitHub secrets](Secrets)
1. Create a new folder in the repo with the name ".github".
1. Create a new file in the .github folder called "dependabot.yml":  
![dependabot file location](https://i.ibb.co/rkjXzRh/2021-04-11-13h42-58.png)
1. Copy the following content into the dependabot.yml file: [dependabot.yml](https://gist.github.com/danstis/8de3d30383d32c562a5818b3eeebc1ad/raw/a8c72b9b9703960821d426274c1eff9599106337/dependabot.yml)
1. Create a new folder in the ".github" folder called "workflows".
1. Create a new file in the workflow folder called "deploy.yml":  
![deploy.yml file location](https://i.ibb.co/QCYW2wr/2021-04-11-13h43-57.png)
1. Copy the following content into the "deploy.yml" file: [deploy.yml](https://gist.github.com/danstis/8de3d30383d32c562a5818b3eeebc1ad/raw/a8c72b9b9703960821d426274c1eff9599106337/deploy.yml)
1. In the deploy.yml file, change the following items:  
![Variables to update](https://i.ibb.co/Sws9hW3/2021-04-11-13h45-04.png)
    1. SERVER_NAME should contain the name of your server, this is used for notifications so enter the human readable server name that you refer to your server as.  
    1. NITRADO_FTP_SERVER should contain the FTP server name from the Nitrado portal (#1).  
    1. NITRADO_FTP_USERNAME should contain the FTP username from the Nitrado portal (#2).  
![Nitrado FTP details](https://i.ibb.co/VvkkCd8/2021-04-11-13h45-56.png)
    1. Ensure in this section the local-dir is set to the path in your repo where the server files are located. If you have created the dayzOffline.chernarusplus folder as per the first steps in this guide, then the current local-dir is correct. If your files are in a folder with a different name then update it here:  
![local-dir](https://i.ibb.co/ncjBG6n/2021-04-11-13h46-38.png)
1. Create a new file in the root (top level folder) of the repo called "GitVersion.yml".
1. Copy the following content into the GitVersion.yml file: [GitVersion.yml](https://gist.github.com/danstis/8de3d30383d32c562a5818b3eeebc1ad/raw/a8c72b9b9703960821d426274c1eff9599106337/GitVersion.yml)
1. Once this is all complete, take a backup copy of all of the files on your server before starting a test sync.
1. Commit your changes to the repo, then you should see the action start on the Actions tab in GitHub. If you wish to manually run the workflow use the Run workflow button:  
![Actions](https://i.ibb.co/7C3jmkH/2021-04-11-13h47-20.png)