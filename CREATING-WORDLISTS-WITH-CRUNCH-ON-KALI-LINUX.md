# CREATING WORDLISTS WITH CRUNCH ON KALI LINUX

Open kali linux > Type sudo su and enter password

To install the "crunch" we have to type the command 
                   apt install crunch
                   crunch -h


The below command is used to see the wordlist that have been use.

          crunch 7 7 1234567890 -t ammu@@@ -o wordlist-output.txt
 for example: crunch 3 4 thap

         3 and 4 is length 

Command ls: to see the list and type cat filename.txt
                        example: wordlist-output.txt

Now we can see the output of this wordlist.

