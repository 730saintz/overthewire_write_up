## Level 0
This level requires you to use SSH to log in to the game.
At first I tried to connect using the username and host ("ssh user@host") however that did not work. After some research, I found the "-p" flag to be useful when you have a port number associated.
```
ssh -p [port] [user@host]
```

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

```
cat ./--spaces \ in\ this\ filename--
```

## Level 4
The password is stored in a file called "inhere". When you list the directories using "ls" nothing shows however, the inhere file is a hidden file. To see hidden files in Linux use the flag "-a" which shows all directories including the hidden ones.
I personally use "ls -la" which is a long listing and shows hidden files.

## Level 5
I was stuck on this level for the longest, I tried different commands, filtering out the MIME-type and researching operations on human-readable files. First I tried:

- "find /dir/to/search -type f | xargs file | grep text"
However that did not let me cat the contents of the file. I knew the find command was needed for this to figure out which file the flag was in. After many stackoverflow pages and iterations of the find command this worked:
```find . -type f -readable -print0 \
  | xargs -0 -r grep -IlZ . \
  | xargs -0 -r head -n 200
```

## Level 6
Similar to the last level I used the find command and specified what I needed, this required me to do more research on the find command, understand flags and know how to specify the type of file I am looking for. I know I am looking for a file in the inhere directory so I first used "find /home/bandit5/inhere -type f". The level specifies it is a non-executable, I opened the man page for the find command and saw "-executable" is a flag I can use, I used the "!" operator to denote "not" executable. Another specification was the size of the file is 1033 bytes, using the "-size 1033c" flag, I found the flag. However I was not able to view the contents of the file, I did not have permission to "cat" the file. I tried using the "-exec cat {}" command which lets you cat the contents to another file, however I do not have permission to create new files. I found an alternative with "xargs cat".
```
 find /home/bandit5/inhere -type f ! -executable -size 1033c -print0 | xargs cat
 ```

## Level 7
I opened the man pages for the find command and looked for any parameters with user and group. I found "-user uname" "-group gname", and the file is stored somewhere on the server so instead of searing the home directory, I used a "/" to denote the root directory of the server
- find / -type f -size 33c -group bandit6 -user bandit7 2>/dev/null | xargs cat"
"2>/dev/null" outputs any error messages to the null file in the dev directory which automatically discards any data written to it, the 2 is standard error (stderr) and the ">" operator is for redirecting the output to a specified file.

## Level 8
this level introduces the "grep" command. The password was next to the word "millionth" so I did a - grep "millionth" data.txt

## Level 9

This level got me familiar with piping, the sort and uniq commands.
```
sort data.txt | uniq -u
```

## Level 10
I opened the man pages for grep and found -a, --text can process a binary file as if it were text
```
grep -a "===" data.txt
```

## Level 11
The string in the data.txt file was encoded. After a few google searches I found the "base64 --decode" command can be used on a string to decode the file.
```
echo {text} | base64 --decode
```

## Level 12
This string in the data.txt file was encoded using rot13. I found that the tr command can translate or delete characters and after some research the "tr 'A-Za-z' 'N-ZA-Mn-za-m'" command can decipher a rot13 encoded string. I saved this as an alias as well


## Level 13
I created a directory in the /tmp directory:
```
mkdir /tmp/randomdir123
```
```
cp -r data.txt /tmp/randomdir123
```
```
mv data.txt hexdump_data
```

Next I wanted to revert the hexdump and get the actual data, I found that the xxd command works with binary and hexdump. The "-r" flag can revert a hexdump file.
```
xxd -r hexdump_data compressed_data
```

Next we repeatedly decompress the "compressed_data" file.
```
mv compressed_data compressed_data.gz
```
```
gzip -d compressed_data.gz
```
However, the file is not fully decompressed yet. Looking at the first bytes again:
```
xxd compressed_data
```
BZ (= ‘425a’) is the file signature for bzip and the next two bytes h (= ‘68’) indicate the version

```
bzip2 -d compressed_data.bz2
ls
```

The file is still compressed `xxd` shows that is is `gzip` compressed so we repeat the process again.

```
mv compressed_data compressed_data.gz
gzip -d compressed_data.gz
cat compressed_data
```

using `xxd compressed_data | head` we can see "data5.bin" which is a file name which indicates we have a `tar` file.
```
mv compressed_data compressed_data.tar
tar -xf compressed_data.tar
ls
```
we see the `data5.bin` file. However, it is still compressed so we extract again.

```
tar -xf data5.bin
ls
```
We see a data6.bin file and `xxd data6.bin` tells us it is `bzip2` compressed.
```
bzip -d data6.bin.bz2
ls
```
Another `data8.bin` file so we extract.
```
tar -xf data8.bin
ls
```
`xxd data8.bin` shows us there is another `data9.bin` file, so we do another decompression.
```
mv data8.bin data8.gz
gzip -d data8.gz
ls
```
We finally see a `data8` file and with a `cat data8` we captured the flag!