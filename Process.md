###  Process to enable automatic deployment for a DayZ Nitrado server from your github repo.

1. Create your repo (or clone this template repo and replace the server files with your own).
1. Ensure the server files are uploaded to a subfolder in the repo, it's best if this subfolder matches the name of the folder on the server (dayzOffline.chernarusplus):
![Folder structure](https://i.ibb.co/s2tXsbz/2021-04-11-13h21-04.png)
1. [Create Discord Webhook](https://github.com/DayZTools/dayz-server-template/wiki/webhook)
1. [Create GitHub secrets](https://github.com/DayZTools/dayz-server-template/wiki/secrets)
1. Create a new folder in the repo with the name ".github"
1. Create a new file in the .github folder called "dependabot.yml"