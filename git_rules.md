
## git pull --rebase vs. git pull

To update your local repository, please use:
~~~
git pull --rebase
~~~
Instead of `git pull`, which is equivalent to `git fetch` + `git merge` commands, which will result with an extra commit and ugly merge bubbles in your commit log. More details [here](https://coderwall.com/p/7aymfa/please-oh-please-use-git-pull-rebase).
