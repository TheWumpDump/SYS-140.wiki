I learned the basics of command prompt in elementary school, so I think it's safe to say I know what I'm doing. just to prove it though:

* The most important commands in command prompt are the ones that let you navigate file directories:
  * `ls` lists all files and subdirectories in the current directory.
  * `cd` changes the command path to the directory specified in the command. 
    * If no directory is specified, it goes uses the previous directory in the file tree instead.
  * `rm` removes/deletes the specified file. 
    * `rm *` deletes every file in the current directory.
  * `copy`, `xcopy`, and `robocopy` all do what they say on the tin, with minor variations.
    * `copy` literally just copies a single file from point A to point B.
    * `xcopy` is similar, but can copy directories, complete with their subdirectories.
    * `robocopy` is even more advanced than `xcopy`, and can copy across networked devices.
  * `rd` is similar to `rm`, but removes directories instead of files.
* Some other useful commands include:
  * `type` adds text to the end of a plaintext file.
  * `attrib` sets various attributes/flags on files, such as "read-only" and "system".
  * `color` sets the background and text color of the command prompt to whatever you want (chosen from a specific list)
  * and of course, `/?`, when appended to any base command, will give some degree of help (i.e. showing how to use it, at least partially)
* All of these commands work on windows CMD and Powershell, and most have alternate aliases on Linux/Mac.