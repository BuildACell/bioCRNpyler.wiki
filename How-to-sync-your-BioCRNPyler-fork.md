If you want to keep up with the developments on the main repo, you need to configure your git accordingly.

## Step 1: Add the upstream repository ([detailed Tutorial](https://help.github.com/en/github/collaborating-with-issues-and-pull-requests/configuring-a-remote-for-a-fork)).
In your terminal:
```terminal
$ git remote add upstream https://github.com/BuildACell/BioCRNPyler.git
```
You can check that you have added upstream correctly:
```terminal
$ git remote -v
```
Same steps in [Pycharm](https://www.jetbrains.com/help/pycharm/set-up-a-git-repository.html#add-remote)

Same steps in [VScode](https://stackoverflow.com/questions/43364233/vs-code-connect-to-remote-git-repository-and-push-local-files-to-new-remote-re)

**You need to do this step only once!**
 
## Step 2: Fetch updates from the main repo ([detailed Tutorial](https://help.github.com/en/github/collaborating-with-issues-and-pull-requests/syncing-a-fork)).
 * Get the updates to your computer
```terminal
$ git fetch upstream
```
 * If you work on a different branch, switch back to the master branch
```terminal
$ git checkout master
> Switched to branch 'master' 
```
 * Merge the latest changes with your repo
```terminal
$ git merge upstream/master
> Updating a422352..5fdff0f
> Fast-forward
```
Git will apply 'Fast-forward' merge if you haven't touched the files on your master branch. Otherwise, you will have a merge conflict, which you have to resolve on your own.

**You need to do this step every time there's a bugfix or you want to contribute to BioCRNPyler**

