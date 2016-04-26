# If you are a developer, please do the following:

## Install the toolbox (only do it once)
~~~
git clone git@github.com:neuropoly/spinalcordtoolbox.git
cd spinalcordtoolbox
./install_sct
~~~

## Create a hooks to keep track of commit version:
- go to your git folder (e.g., /Users/julien/spinalcordtoolbox) and type:
~~~
django:~/code/spinalcordtoolbox $ echo '#!/bin/sh' > .git/hooks/pre-commit
django:~/code/spinalcordtoolbox $ echo 'git rev-parse HEAD > commit.txt' >> .git/hooks/pre-commit
django:~/code/spinalcordtoolbox $ echo 'git add commit.txt' >> .git/hooks/pre-commit
~~~