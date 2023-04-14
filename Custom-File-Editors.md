# Disclamer
All of this code hinges on being able to access your computers file system, please be careful about what programs your running! If you download and run a malicious piece of code, it has access to your file system easily (at least just your JSPOS pseudo root directory). I will not be responsible if you decide to run any such programs. Javascript FileSystem API security revolves around trust, I can't block everything...
# Intro
this page covers how you can make your very own JSPOS file editor!
# Making the editor
you can write a JSPOS file editor and save it to either .txt or .js file format. Either works and there are no drawbacks.  
To start off, in order for your editor to actually edit the file you need this to wrap your code:  
>(c, FILE, TEXT, WRITER) => {
>
>}
  
FILE contains the FileSystemFileHandle to the file being edited.  
TEXT contains any text data extrapolated from `FILE.getFile().text()`. It is essentially the UTF-8 interpretation of the data in the file.  
WRITER contains the FileSystemWritableFileStream attached to FILE.  
'c' contains the string of the command line that called the edit command.  
  
from this you should be able to make whatever you want!
# Note
This page is a work in progress, so if there is any information missing please comment on it (or open an issue) and I will attempt to fix it.