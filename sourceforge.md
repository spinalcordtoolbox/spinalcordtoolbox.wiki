# SourceForge

## How to upload files using rsync

Example:
````
  rsync -e ssh SpinalCordToolbox_1.0.2.ova jcohenadad@frs.sourceforge.net:/home/frs/project/spinalcordtoolbox/1.0/
````

## Connect via ssh

Run these two commands:
~~~~
  ssh jcohenadad,spinalcordtoolbox@shell.sourceforge.net create
  ssh jcohenadad,spinalcordtoolbox@shell.sourceforge.net
~~~~
Then go to folder hosting project files:
~~~~
  /home/frs/project/spinalcordtoolbox
~~~~

