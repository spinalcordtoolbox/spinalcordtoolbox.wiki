# Developer installation

## Install the toolbox (only do it once)
~~~
git clone git@github.com:neuropoly/spinalcordtoolbox.git
cd spinalcordtoolbox
./install_sct
~~~

## Create a pre-commit hook (only do it once)
Go to your git folder (e.g., /Users/julien/spinalcordtoolbox) and type:
~~~
mkdir .git/hooks
echo '#!/bin/sh' > .git/hooks/pre-commit
echo 'git rev-parse HEAD > commit.txt' >> .git/hooks/pre-commit
echo 'git add commit.txt' >> .git/hooks/pre-commit
~~~
Every time you will commit, the file commit.txt will be updated with the commit number.