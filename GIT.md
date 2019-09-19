![GIT](https://wallpapercave.com/wp/wp3082300.png)
# GIT 

### [Go Footer](#footer)
- **[1.Change branch name](#1-change-branch-name)**
- **[2.Config CLI color for git](#2-config-cli-color-for-git)**
- **[3.Save username password into git](#3-save-username-password-into-git)**
*****
## 1. Change branch name
### [Go Header](#git)
```bash
Start by switching to the local branch which you want to rename:

1. git checkout <old_name>
Rename the local branch by typing:

2. git branch -m <new_name>
If you’ve already pushed the <old_name> branch to the remote repository delete the <old_name> remote branch:

3. git push origin --delete <old_name>
Finally, push the <new_name> local branch and reset the upstream branch

4. git push origin -u <new_name>
That’s it. At this point, you have successfully renamed your local and remote Git branch.

```

## 2. Config CLI color for git
### [Go Header](#git)
```bash
cd ~
git clone https://github.com/magicmonty/bash-git-prompt.git .bash-git-prompt --depth=1
```
```bash
vim ~/.bashrc 

# ADD in endline
GIT_PROMPT_ONLY_IN_REPO=1
source ~/.bash-git-prompt/gitprompt.sh

[[ -s ~/.bashrc ]] && source ~/.bashrc
```
## 3. Save username password into git
```php
git config --global credential.helper store
```
# Footer
### [Go Header](#git)