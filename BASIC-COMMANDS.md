# DAY - 02

### BASIC COMMANDS OF TERMINAL Head command in cli:

It is used to view what is inside the txt file in first 10 lines (default).

Create a file using cat > filename.txt
After creating a file with 50 lines.
now start using head command:
    
      for example: head filename.txt

It will basically list first 10 lines of the file (default).
if we want to list 10 or more lines with head command we use head -20 filename.txt

I need 20 lines so i had used -20 as a tag to mention 20 lines.

### Tail command in CLI:

As we have already created a file.
Use tail command using that file

      for example: tail filename.txt

If we want to list 10 or more lines with tail command we use tail -20 filename.txt

### Ps command :

ps command is used to list the running process.
ps aux:

       USER - The user who involved the process
       PID - The process id
       %CPU - The percent of CPU this process is using.
       %MEM - The percent of memory this processing.
       command - The name of the command that start the process.

### Find command:

       *find /etc -type f -name apache2

### whereis command:

       whereis filename - used to find the path of the file.

### file permissions commands:

       *chmod u+rwx,g+rwx,o+rwx filename.txt

chmod - The chmod command allows you to change the permissions on a file.

_u - The file owner._

_g - The users who are members of the group._

_o - All other users._

_r - The directory’s contents can be shown._

_w - The directory’s contents can be altered._

_x - executable file._
_u - The file owner._

_g - The users who are members of the group._

_o - All other users._

_r - The directory’s contents can be shown._

_w - The directory’s contents can be altered._

_x - executable file._

