![GIT](https://wallpapercave.com/wp/wp3082300.png)
# GIT 

### [Go Footer](#footer)
- **[1.Change branch name](#1-change-branch-name)**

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

# Footer
### [Go Header](#git)