## UNIX

- `CMD` is fully text based
- `$` is called shell prompt
- `ls` looks for files and directories in which currently you are 

#### Filesystem

- computer files and directories are organized by **filesystem** in tree format 
- The first directory in filesystem is root directory or parent directory for all other child directory
- Parent directory can contain another child directories and each child directory can contain other child directory. 

#### pwd
- `pwd` (print working directory)
- It gives the directory path in which currently you are in 

*Example*
```bash
pwd
o/p: /home/ccuser/workspace/blog
ls
o/p: 2014 2015 harware.txt (Directories and files of blog directory)
```

#### cd
- `cd` (change directory)
- It changes the working directory

*Example*
```bash
ls
2014 2015 harware.txt
cd 2015
ls
feb jan m.txt (now it is in 2015)
cd feb
ls
a.txt b.txt (now it is in feb) 
```


*Example*
```bash
$ ls                                                                                                    
2014  2015  hardware.txt                                                                                
$ pwd                                                                                                   
/home/ccuser/workspace/blog                                                                             
$ cd 2015                                                                                               
$ ls                                                                                                    
feb  jan  motherboard.txt                                                                               
$ cd jan/memory/                                                                                        
$ pwd                                                                                                   
/home/ccuser/workspace/blog/2015/jan/memory( we have changed to 2015 directory to jan and jan to memory.By executing pwd it is showing the currect directory which is memory)   
```
#### cd ..
- It moves one directory back to current directory  

*Example*
```bash
$ ls                                                                                                    
2014  2015  hardware.txt                                                                                
$ cd 2015                                                                                               
$ ls                                                                                                    
feb  jan  motherboard.txt                                                                               
$ pwd                                                                                                   
/home/ccuser/workspace/blog/2015                                                                        
$ cd jan/memory/                                                                                        
$ pwd                                                                                                   
/home/ccuser/workspace/blog/2015/jan/memory                                                             
$ cd ..                                                                                                 
$ pwd                                                                                                   
/home/ccuser/workspace/blog/2015/jan 
Question :  cd jan/memory ??
```
#### mkdir
- `mkdir` (make directory)

*Example*
```bash
/home/ccuser/workspace/blog/2015/jan 
mkdir media
ls
media
pwd
/home/ccuser/workspace/blog/2015/jan/media
```
#### touch
- `touch` (touch filename.txt) 
- It is used to make the new file

*Example*
```bash
$ ls                                                                                                   
2014  2015  hardware.txt                                                                               
$ cd 2014                                                                                              
$ ls                                                                                                   
dec                                                                                                    
$ cd dec                                                                                               
$ ls                                                                                                   
monitor.txt  mouse.txt                                                                                 
$ pwd                                                                                                  
/home/ccuser/workspace/blog/2014/dec 
$ touch key.txt                                                                                        
$ ls                                                                                                   
key.txt  monitor.txt  mouse.txt    
```
#### Summary

   - pwd outputs the name of the current working directory.
   - ls lists all files and directories in the working directory.
   - cd switches you into the directory you specify.
   - mkdir creates a new directory in the working directory.
   - touch creates a new file inside the working directory.

#### ls-a(option)
- It list those files starting with . along with other files

*Example*
```bash
$ ls                                                                                       
action  comedy  drama  genres.txt                                                          
$ ls -a                                                                                    
.  ..  .preferences  action  comedy  drama  genres.txt   
```
- -a - lists all contents, including hidden files and directories
- -l - lists all contents of a directory in long format
- -t - order files and directories by the time they were last modified.

*Note*: can be used in group as ls -alt

####cp
- `cp` It copies file or directories 
$ ls                                                                                                      
action  comedy  drama  genres.txt                                                                         
$ cd drama/biopic/                                                                                        
$ ls                                                                                                      
cleopatra.txt  frida.txt  lincoln.txt  notorious.txt  ray.txt                                             
$ cp frida.txt lincoln.txt (Here we copy contents of f to l)

- to copy multiple files from one directory to the another
cp biopic/ray.txt biopic/notorious.txt historical/(file name ray and notorious will get copied from biopic directory to the notorious directory

```bash
Navigate sub directory of comedy to action
action  comedy  drama  genres.txt   
cd ../../action/
```

#### cp * satire/
- It copies all directories and files in satire directory

#### cp m*.txt scifi/
- It copies all directories starting with m and ending with txt in scifi 

#### Move
- mv is used in two ways:

**1)** to move file of from one directory to another 
mv superman.txt superhero/ 
**2)** to change/move the name of file to another name
mv wonderwoman.txt batman.txt superhero/

#### Remove
- rm delete files and directories
rm waterboy.txt
- The -r stands for "recursive," and it's used to delete a directory and all of its child directories.
rm -r comedy

####Summary
**Options modify the behavior of commands:**
- ls -a lists all contents of a directory, including hidden files and directories
- ls -l lists all contents in long format
- ls -t orders files and directories by the time they were last modified
- Multiple options can be used together, like ls -alt
**From the command line, you can also copy, move, and remove files and directories:**
- cp copies files
- mv moves and renames files
- rm removes files
- rm -r removes directories
**Wildcards are useful for selecting groups of files and directories**

#### echo and cat
```bash
$ echo "Hello" > hello.txt  ( > redirects standard output to the file name hello.txt)                                                                                    
$ cat hello.txt  (It output the contents of the terminal)                                                                                             
Hello                                                                                                                                                                                                                       
$ echo hello (it echoes the exact word)                                                                                                    
hello 
$ cat oceans.txt > continents.txt(it overwrites the contents of continents with oceans)
$ cat glaciers.txt >> rivers.txt(>> takes the standard output of the command on the left and appends (adds) it to the file on the right)

``` 

 