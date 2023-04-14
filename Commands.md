### help
`help ?[command]`  
This prints all the commands that JSPOS has, optionally prints the help message for a specific command.

### say
`say *[anything]`  
This pushes [anything] into the terminal (effectively 'printing' it)  
you can add colored text by using the following format:  
[normal text]\`[css color]\`[colored text]\`[normal text]  
for example, try using this command: **say the color \`crimson\`crimson\` is pretty cool, \`#FF0000\`but red is cooler\`!**

### clear
`clear`  
Clears the terminal.

### root
`root`  
this prompts you to pick a folder to act as JSPOS's root folder, some commands don't work until you set the root folder. I will NOT be making it so That the program remembers your last root folder, that opens this project up to a lot of security risks!

### ls
`ls`  
Lists all files and sub-directories within the current directory.

### cd
`cd ~|..|[sub-directory name]`  
changes your current directory to the specified directory. '~' moves you to the root folder, '..' moves you back to the parent directory (doesn't Actually do anything if your at root).

### view (WIP)
`view *[file name]`  
Opens up the JSPOS text file viewer for [file name]

### mkdir
`mkdir *[directory name]`  
Makes a new directory with the specified name

### mkfile
`mmkfile *[file name]`  
Makes a new file with the specified name

### del
`del yes|no *[file or directory name]`  
Deletes the specified file or directory. 'yes|no' specifies if the command should delete recursively.

### edit
`edit *[file name]`  
opens up your JSPOS file editor. This defaults to JSPOS_TXT, a .txt editor (it just assumes the file is .txt).  
see the page on Custom Editors to learn how to make your own JSPOS file editor!

### importEditor
`importEditor`  
opens a file picker for you to chose the wanted editor to import (.txt or .js formats only).

### changeEditor
`changeEditor ?*[editor name]`  
If [editor name] is specified, it will switch your current file editor to that editor, but only if it exists within the 'installed' editors (you can check what editors you have with the `sysInfo` command). If [editor name] isn't specified, it switches your current file editor to the system default (which is JSPOS_TXT)

### sysInfo
`sysInfo`
displays what version of JSPOS your running and what file editors you have available to your system.

## Debug commands (disabled by default)
### verbalize
`verbalize *[anything]`  
Pushes [anything] into the terminal as innerHTML.  
This is under dubug lock because running random HTML is dangerous!