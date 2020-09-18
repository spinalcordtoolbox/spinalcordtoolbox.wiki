In order to run scripts with GUI you need to allow X11 redirection. First, save your Docker image:

1. Open another Terminal
2. List current docker images
```bash
docker ps -a
```
3. Save container as new image
```bash
docker commit <CONTAINER_ID> <YOUR_NAME>/<DISTROS>:<VERSION>
```
## For OSX and Linux users
Create an X11 server for handling display:

1. Install XQuartz X11 server.
2. Check ‘Allow connections from network clientsoption inXQuartz` settings.
3. Quit and restart XQuartz.
4. In XQuartz window xhost + 127.0.0.1
5. In your other Terminal window, run:
    - On OSX: `docker run -e DISPLAY=host.docker.internal:0 -it <CONTAINER_ID>`
    - On Linux: `docker run -ti --rm -e DISPLAY=$DISPLAY -v /tmp/.X11-unix:/tmp/.X11-unix <CONTAINER_ID>`

## For windows users

1.Install Xming  
2.Connect to it using Xming/SSH:     
Open a new CMD window and clone this repository:  
    `git clone https://github.com/neuropoly/sct_docker.git`  

If you are using Docker Desktop, run (double click) windows/sct-win.xlaunch. If you are using Docker Toolbox, run windows/sct-win_docker_toolbox.xlaunch  
If this is the first time you have done this procedure, the system will ask you if you want to add the remote PC (the docker container) as trust pc, type yes. Then type the password to enter the docker container (by default sct).

### Troublehsooting 
If there is no new open windows :  
- Double click on the 'windows/Erase_fingerprint_docker' program  
- Try again   
- if it is still not working :   
	- Open the file manager and go to C:/Users/Your_username
	- In the searchbar type '.ssh'
	- Open the found '.ssh' folder.
	- Open the 'known_hosts' file with a text editor
	- Remove line starting with `192.168.99.100` or `localhost`
	- try again 

   The graphic terminal emulator LXterminal should appear (if not check the task bar at the bottom of the screen), which
   allows copying and pasting commands, which makes it easier for
   users to use it.
   To check that X forwarding is working well write ``fsleyes &`` in
   LXterminal and FSLeyes should open, depending on how fast your
   computer is FSLeyes may take a few seconds to open.
   
   If fsleyes is not working in the LXterminal:
 
   	 - Check if it's working on the docker machine by running ``fsleyes &`` in the docker quickstart terminal

		- If it works, run all the commands in the docker terminal.
 
		- If it throws the error ``Unable to access the X Display, is $DISPLAY set properly?`` follow these next steps:

			- Run ``echo $DISPLAY`` in the LXterminal
			- Copy the output address
			- Run ``export DISPLAY=<previously obtained address>`` in the docker quickstart terminal
			- Run ``fsleyes &`` (in the docker quickstart terminal) to check if it is working. A new Xming window with fsleyes should appear.
