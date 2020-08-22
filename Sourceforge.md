# SourceForge

## Generate documentation

add `-sf` after a function name. Example:
~~~
sct_label_utils -sf
~~~
Then copy/paste the Terminal output into sourceforge "list of tools" documentation.
 
## How to upload files using rsync

Example:
````
rsync -e ssh FILE_TO_UPLOAD jcohenadad@frs.sourceforge.net:/home/frs/project/spinalcordtoolbox/1.0/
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

