For many tasks, the computational power offered by our local computer may be insufficient to run a particular task, or to do so in a reasonable amount of time. Accordingly, we'll often want to log into a remote server that contains lots of available computing power. Doing so is quite simple, as long as you have the necessary login credentials. To log in, you'll simply run 
```ssh username@computer-name```

where "computer-name" will either be the name of a computer on your local network or an IP address corresponding to that machine. Once logged in, you should be able to work just as if you were working on your personal machine. However, this presents some issues for accessing files that you'd like to work with, like sequencing data or sampling metadata. Freely available programs like [filezilla](https://filezilla-project.org/) work well and have a graphical interface that makes getting started relatively intuitive. 

Alternatively, files can be uploaded via the command line using the ```scp``` command. For example, 
```
scp test.py username@computer-name:~/Project
```
which will copy the ```test.py``` file to the Project folder on the server. To send files from the remote server to your local machine, you can (from your local machine) run a command like:
```
scp username@computer-name:~/Project/test.py .
```
where the "." specifies that we want to download the file into the current/working directory, though any file path on the local machine can be used. 