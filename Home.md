| Command | Flags/Params |  Author |  Description/Notes                                         |                 
| ------- | ------------ | ------- |  --------------------------------------------------------- |
| [cat](https://github.com/jwranahan/-nix-terminal-wiki/wiki/#cat)| file| Prof. Diekhoff |  Concatenates a file(s) and displays results|
|  |-n \<number>  |  | Set the number of lines to read from the file   |   
|  |file1.txt file2.txt  |  |   |       
|[cd](https://github.com/jwranahan/-nix-terminal-wiki/wiki/#cd)| directory |Jacob Ranahan| Changes your active directory by specifying file paths in your drive   | 
|  |no input|  | Moves your directory back to the root directory |    
|  |~|  | Moves your directory back to the root directory but with a ~ |    
|  |..|  | Moves your directory back one file path |    
|[chmod](https://github.com/jwranahan/-nix-terminal-wiki/wiki/#chmod)| file/dir |Jacob Ranahan| Allows for file permission changes using different flags for read write and execute |  
|[cp](https://github.com/jwranahan/-nix-terminal-wiki/wiki/#cp)| file1 file2 |Jacob Ranahan| Copy a file and it's contents with a new name | 
|[grep](https://github.com/jwranahan/-nix-terminal-wiki/wiki/#grep)| keyword file |Jacob Ranahan| Search for a specified pattern of characters and display them | 
|  |-l  | Jacob Ranahan | Displays filenames only |    
|[head](https://github.com/jwranahan/-nix-terminal-wiki/wiki/#head)| file |Jacob Ranahan| Displays the first 10 lines of a file | 
|  |-n| Jacob Ranahan | Specify the amount of lines shown |   
|[help](https://github.com/jwranahan/-nix-terminal-wiki/wiki/#help)| command |Jacob Ranahan| Displays a help page for a specified command | 
|[history](https://github.com/jwranahan/-nix-terminal-wiki/wiki/#history)|  |Jacob Ranahan| Shows your command line history | 
|[less](https://github.com/jwranahan/-nix-terminal-wiki/wiki/#less)| file |Jacob Ranahan| Reads through text files one page at a time | 
|[ls](https://github.com/jwranahan/-nix-terminal-wiki/wiki/#ls)|  |Jacob Ranahan| List files inside your current directory | 
|  |-a| Jacob Ranahan | Print all hidden files in directory |   
|  |-l| Jacob Ranahan | Print more information about each file in the directory |   
|  |-h| Jacob Ranahan | Prints file sizes in a readable format (kb, mb, gb, etc) |   
|[mkdir](https://github.com/jwranahan/-nix-terminal-wiki/wiki/#mkdir)| directory |Jacob Ranahan| This command allows for the creation of new directories | 
|[mv](https://github.com/jwranahan/-nix-terminal-wiki/wiki/#mv)| file1 file2 |Jacob Ranahan| This command allows for the movement of files, similar to a cut and paste tool | 
|[pwd](https://github.com/jwranahan/-nix-terminal-wiki/wiki/#pwd)|  |Jacob Ranahan| This shows your current working directory | 
|[rm](https://github.com/jwranahan/-nix-terminal-wiki/wiki/#rm)| file |Jacob Ranahan| This command allows for removal of specified components | 
|  |-r| Jacob Ranahan | Deletes files recursively, as in anything specified with child nodes will also be removed |   
|  |fil*e| Jacob Ranahan | I could not find any documentation on this flag |   
|  |*file| Jacob Ranahan | I could not find any documentation on this flag |   
|  |file*| Jacob Ranahan | I could not find any documentation on this flag |   
|[split](https://github.com/jwranahan/-nix-terminal-wiki/wiki/#split)| file |Jacob Ranahan| Split a larger file into a set of smaller files | 
|  |-b| Jacob Ranahan | Splits file based on a specified size |   
|  |-l| Jacob Ranahan | Splits files on a per line basis |   
|[sort](https://github.com/jwranahan/-nix-terminal-wiki/wiki/#sort)| directory |Jacob Ranahan | Sorts a file on the command line based on contents of file | 
|[tail](https://github.com/jwranahan/-nix-terminal-wiki/wiki/#tail)| file |Jacob Ranahan| Shows the last 10 lines of a file | 
|  |-n| Jacob Ranahan | Specifies the number of lines to display |   
|[touch](https://github.com/jwranahan/-nix-terminal-wiki/wiki/#touch)| directory |Jacob Ranahan| Creates a new empty file | 
|  |-m| Jacob Ranahan | Changes the modification time on a file |   
|  |-a| Jacob Ranahan | Changes access time on a file |   
|[!](https://github.com/jwranahan/-nix-terminal-wiki/wiki/#!)|  |Jacob Ranahan| I could not find any documentation on this command | 
|[who](https://github.com/jwranahan/-nix-terminal-wiki/wiki/#who)|  |Jacob Ranahan| This command is one that shows the users in a system | 
|  |  |  |   |       
 
 
# Cat
The 'cat' command in the *nix terminal is used to concatenate and display the contents of one or more files. It can also be used to create new files or to append the contents of one file to another. The command can be used in the following way:  
`cat [options] [file_name(s)]`  
 
For example, to display the contents of a file named 'test2.txt', you would enter:  
`cat test2.txt`  
 
![image](https://user-images.githubusercontent.com/116583927/215142292-31a76dff-d220-45b6-b3f7-caaf6f058879.png)
 
## Flags and parameters  
### -n
The -n flag is an option for the 'cat' command that causes it to number each line of the output. This is useful when displaying the contents of a file, as it allows you to easily reference specific lines of the file. For example, if you wanted to display the contents of a file named 'test.txt' with line numbers, you would enter:  
`cat -n test.txt`
 
This would display the contents of the file with line numbers in front of each line, like this:
![image](https://user-images.githubusercontent.com/116583927/215142855-cb3466e4-f935-42e3-aa1e-6445aa248687.png)  
 
### multiple files
You can also use the command to concatenate multiple files and display the result, for example:  
`cat file1.txt file2.txt`  
![image](https://user-images.githubusercontent.com/116583927/215142733-98edf031-5a67-43a2-beee-fa6722af9a12.png)
 
# Cd
Allows users to change the command lines active directory, meaning you can access files located in any part of your computer. File in another spot from where you are? Cd will help you get there!

## Flags and Parameters  
### Directory  
By typing a specific directory after cd, you can navigate to that specified directory. Directory can infer current location if part is typed. 

![cd dir](https://user-images.githubusercontent.com/72990143/216158697-a2d7cb84-e141-4576-aa51-9797d52e8179.JPG)
 
### No Input 
Just typing cd while in any directory will bring you back to your root directory.

### ~ 
Same as no input, will take you home, but you look fancier with this ~.

### .. 
Moves your directory back one space in your current file path. Example:
C://AU/NetworkSecurity$ cd ..
C://AU$

# Chmod
This command allows for every in depth file permission setting, if you have user permission yourself, you can change the access permissions of specified files, folders, and directories. Using a Who, What, and Which system to specify the permissions, each category is defined as follows:

## Who
U - User/Owner of the file

G - Group/Members of the group who owns the file

O - Others/People not in the above groups

A - All

## What
+ - Add permissions

- - Remove permissions

= - Sets permission and removes others

## Which
r - Read permissions

w - Write permissions

x - Execute permissions

Each of these work together to assign permissions to files and directories

## Flags and Parameters  
### File/dir
The command in action with the flags mentioned above will look as follows:

![chmod](https://user-images.githubusercontent.com/72990143/216161616-2dea842a-bb4b-4639-a695-5eeb45b7efdf.JPG)

# Cp
Simply put, this command is a copy command. It takes a file and makes an exact copy of it under a different name. If the second file (The destination file) does not exist on execution, it will be created.

## Parameters  
### File 1 file 2  
The command will look and act as follows: 

ls

source_file

cp source_file new_file

ls

source_file, new_file

# Grep
The Grep command allows the user to search for specific patterns of characters throughout any files or text, allowing for quick location finding.

## Flags and Parameters  
### Keyword file  
By specifying a keyword or file, grep will search through your current directory paths to find any matches to what you've typed.  
 
### -l 
Narrows down your search so your results are just filenames 

![grep](https://user-images.githubusercontent.com/72990143/216176251-2f8d8617-f6f9-474f-9e59-ba8c5ec6d59b.JPG)

# Head
This command has an opposite, being tail, and will allow you to see the first ten lines by default of any file specified. This allows you to know the contents of a file without opening it.

## Flags and Parameters  
### file  
Will open and display on the command line the first 10 lines of any specified file.

![head](https://user-images.githubusercontent.com/72990143/216177275-4549700c-9e26-4658-9a36-8b30fb17a8a2.JPG)
 
### -n  
Allows for specification in the number of lines called.

![headn](https://user-images.githubusercontent.com/72990143/216177402-8d9bef34-47a7-4cdc-bb66-0c7b6298c426.JPG)

# Help
This command is one of the best ways to find information on a command you have never used before, giving similar results to a man page. A general description for the command is given as well as its flags.

## Parameters  
### command 
 Type help and the command you don't know to get information on it. Ex: $help chmod

# History
When you type the history command into the command line, it gives a very large and detailed list of every command executed in the command line.

# Less
This command is used to read through big text files in a more condensed manner, if you have a whole book stored in a text file like a monster, using less will help you to read that book without having to scroll through the whole file.

## Flags and Parameters  
### file 
Using the command less [filename] will get you a result that looks like this: 

![less](https://user-images.githubusercontent.com/72990143/218177338-0f1cc8bc-7792-44b7-9d02-647f88809d98.JPG)


# Ls
This is one of the most useful commands, as it tells you what is in your current directory. Think of this command as your eyes, and typing ls will tell you what you can see from where you are.

## Flags and Parameters  
### No input  
Typing ls will give you a direct reading of the files currently visible in you directory.

![ls](https://user-images.githubusercontent.com/72990143/218177915-474affab-4f6e-4b54-a833-b88afcd7cd36.JPG)

 
### -a
This flag will allow you to see ALL files inside your directory, including hidden files.

![lsa](https://user-images.githubusercontent.com/72990143/218178006-4b3313c9-399d-47c3-91f5-21d17ef90133.JPG)


### -l 
This flag allows you to see permissions on files inside of your current working directory

![lsl](https://user-images.githubusercontent.com/72990143/218178348-8b7288c4-77b1-4df2-9e07-a559a2c7cb0c.JPG)


### -h 
This allows you to see file sizes in a more readable format 


# Mkdir
This command allows for the creation of a new directory inside of wherever you are currently at.

## Flags and Parameters  
### filename
Simply type mkdir [filename] to create your directory

![mkdir](https://user-images.githubusercontent.com/72990143/218178943-b228103b-e633-4424-967a-06aab36d427c.JPG)


# Mv
This command allows for the movement of files similar to how the cut and paste command works in windows, this is useful for directly moving files from one place to another with all the contents of the file included.

## Flags and Parameters  
### directory 
The way this command works is by typing mv [filename] [directory]

This will move the file to that new directory
  
![mv](https://user-images.githubusercontent.com/72990143/218179421-7ba7fc55-fab0-4e1a-9940-4e3b47d27e61.JPG)


# Pwd
This is one of the most simple commands, as all it does is print out what directory you are currently in.

## Flags and Parameters  
### No input  
pwd is all you need to type, nothing special, nothing worthless either. Just a simple command. It is very hard to mess this one up. 

# Rm
This command is used to remove specified items from your computer, these items can range from small files to your entire OS, so be careful when using this and ensure you type it our properly.

## Flags and Parameters  
### file  
This allows for the removal of one specified file, deleting it and all of its contents.
 
### -r  
The -r flag will remove any files or directories that are child nodes (in a tree node structure) of the original specified file. This allows for a quick removal of several files.

### fil*e  
If you have any information or man pages on this file, I would like to see them so I can modify this page.

### *file  
If you have any information or man pages on this file, I would like to see them so I can modify this page.

### file*  
If you have any information or man pages on this file, I would like to see them so I can modify this page.

# Split
This command splits the file into smaller files in order to make them more manageable. These files by default will be split by 1000 lines per new file.

## Flags and Parameters  
### file 
Typing split [filename] with no other flags with divide the file by 1000 lines   
 
### -b 
Typing split -b [size] [filename] will split the file based on the size specified. This size can be in kb, mb, or gb.

### -l
Typing split -l [size] [filename] will split the file by the number of lines you typed. 

# Sort
This command will sort a specified file's content based on the content located inside the file. If the file is just text, it will be sorted alphabetically, if it is numbered, it is sorted numerically. Your original data is safe and not modified in any way.

## Flags and Parameters  
### file
Enter the sort command followed by the file you want to sort to receive output on the command line.

# Tail
This command is used for looking at the LAST 10 lines of a file, the opposite of the head command.

## Flags and Parameters  
### file 
Simply type out the command tail [filename] to print out into the command line the last 10 lines of that file   
 
### -n
Adding in the -n flag will allow you to specify the exact number of lines you would like to see, ranging from 0-infinity.

# Touch
Touch is a command that is similar to cat, but instead of creating a file with content, a whole new file without content is created instead. Touch can also be used to modify times accessed on files.

## Flags and Parameters  
### file
Typing touch [filename] will create an empty file with that name. 
 
### -m  
This flag allows for the modification of the files last modified time, this is useful for making it look like you modified this at an earlier time than when you actually modified it, perfect for turning in late assignments with the excuse that you submitted the wrong file.

### -a
This flag is similar to the -m flag, but instead modifies the time a file was accessed. Useful for making it look like you opened a file earlier that you actually did.

# !
I was unable to find any documentation about this command, if you have any resources about this please let me know as there were no man pages or guides to tell me what this was.

# Who
This command is rather simple, it lets you know who is a user on your current machine.

![who](https://user-images.githubusercontent.com/72990143/218142615-1b695f06-0556-4aca-8f0d-8881be777e41.JPG)
