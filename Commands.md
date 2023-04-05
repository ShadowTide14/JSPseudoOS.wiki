### help
`help ?command`  
this prints all the commands that JSPOS has, optionally prints the help message for a specific command.

### clear
`clear`  
clears the terminal.

### root
`root`  
this prompts you to pick a folder to act as JSPOS's root folder, some commands don't work until you set the root folder. I will NOT be making it so that the program remembers your last root folder, that opens this project up to a lot of security risks!

### ls
`ls`  
lists all files and sub-directories within the current directory.

### cd
`cd ~|..|[sub-directory name]`  
changes your current directory to the specified directory. '~' moves you to the root folder, '..' moves you back to the parent directory (doesn't actually do anything if your at root).

### view (WIP)
`view [file name]`  
opens up the JSPOS text file viewer for [file name]