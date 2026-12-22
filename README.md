## Level 0 
This level requires you to use SSH to log in to the game. 
At first I tried to connect using the username and host ("ssh user@host") however that did not work. After some research, I found the "-p" flag to be useful when you have a port number associated. 
**"ssh -p [port] [user@host]"** and it worked. 

## Level 1
First i used the command "pwd" to check what directory I was in, seeing that I was in the home directory I used the command "ls" to list out the files in the home directory. The password is in a file called "readme" which was in the home directory. I used the "cat" command to display the contents of the "readme" file.

## Level 2 
I thought this was similar to the last one where you simply "cat" the file in the home directory, however the file name was a dashed line. After googling commands for "dashed filename" I learned adding a < to represent stdin will work. "cat < -" 

## Level 3 
This level teaches you how to handle spaces in Linux filenames, there are 4 ways:
- quotes 'cat "my document.txt"'
- backslashes cat my\ document.txt
- tab completion (start typing filename and press Tab) cat my (tab) 
- using the relative path (what worked for this level because of the dashes)

**"cat ./--spaces \ in\ this\ filename--" (using relative path and backslashes)**

## Level 4
The password is stored in a file called "inhere". When you list the directories using "ls" nothing shows however, the inhere file is a hidden file. To see hidden files in Linux use the flag "-a" which shows all directories including the hidden ones. 
I personally use "ls -la" which is a long listing and shows hidden files. 

## Level 5
I was stuck on this level for the longest, I tried different commands, filtering out the MIME-type and researching operations on human-readable files. First I tried:

- "find /dir/to/search -type f | xargs file | grep text"
However that did not let me cat the contents of the file. I knew the find command was needed for this to figure out which file the flag was in. After many stackoverflow pages and iterations of the find command this worked:
- find . -type f -readable -print0 \
  | xargs -0 -r grep -IlZ . \
  | xargs -0 -r head -n 200

## Level 6
Similar to the last level I used the find command and specified what I needed:
- find . -type f -size 1033c ! -executable -exec file {} + | grep ASCII



