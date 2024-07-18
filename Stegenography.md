**Day -04**

### Let see about stenography

Start with download any picture and save in folder as you want. 

Create the text file 

_Note:_ Both the image and text file are in same folder example- Desktop

Now open the CMD Command prompt and enter the command **dir** 
Check the folder name in the directories , if the given folder is shown then go to next step. 

Enter **cd** and the folder name ( I saved the image and text file in desktop) 
         **cd desktop**

To embed the text in image file we have to open the folder in cd 
          **cd folder_name**

Now the terminal in that folder... 
Then enter: 

    copy /b f1.png+f2.txt=output.png
(or) we may also use

    copy /b f1.png f2.txt output.png

_Note:_ If the image format is in .png, we have to give the output file also in png format as same as for .jpg and .jpeg

Open the image file in notepad and check whether the text file is inside it

We can see what we given as input in text file. It will shown in last line of image file. 

_Note:_ We may also use .zip file format 


      

 
