* Exit GitHub Desktop
* Perform browser steps at [Renaming a Branch](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-branches-in-your-repository/renaming-a-branch) (not including "updating a local clone...).
* Go back to the main page for the repo. Should prompt that the default branch has been renamed. Click "Got it".
* Go to command prompt of laptop and "cd" to the local (cloned) repo.
* Enter:
````
git branch -m master main
git fetch origin
git branch -u origin/main main
git remote set-head origin -a
````
* Restart GitHub Desktop.
* Check list of branches, right click "master" (if exists), delete.
