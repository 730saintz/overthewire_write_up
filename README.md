## Level 0 
This level requires you to use SSH to log in to the game. 
At first I tried to connect using the username and host ("ssh user@host") however that did not work. After some research, I found the "-p" flag to be useful when you have a port number associated. 
**"ssh -p [port] [user@host]"** and it worked. 

## Level 1
First i used the command "pwd" to check what directory I was in, seeing that I was in the home directory I used the command "ls" to list out the files in the home directory. The password is in a file called "readme" which was in the home directory. I used the "cat" command to display the contents of the "readme" file.

## Level 2 
I thought this was similar to the last one where you simply "cat" the file in the home directory, however the file name was a dashed line. After googling commands for "dashed filename" I learned adding a < to represet stdin will work. "cat < -" 

## Level 3 
This level teaches you how to handle spaces in Linux filenames, there are 3 ways:
- quotes 'cat "my document.txt"'
- backslashes cat my\ document.txt
- tab completion (start typing filename and press Tab) cat my (tab) 


