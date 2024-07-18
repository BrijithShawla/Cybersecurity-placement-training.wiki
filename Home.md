 ## Welcome to the Cybersecurity-placement-training wiki!
**Day-1**
###  Wireshark HTTP Packet Capturing:

Open the Wireshark using Terminal or Application:

Open Application the left top corner

**_Pentesting > Sniffing & Spoofing > Wireshark._**

Open the vulnerable website for example : **testfire.net**

Start capture the packets using wireshark by clicking on the interface:

Now enter the id and password in the login page:

After entering the password and look at the captured packets by wireshark:
    Now enter the code on the search bar to get the "POST" packets

        http.request.method=="POST"

Look at the http protocol line and select it:
    By the right bottom corner we might see a big box with many details in it
    Scroll down and get the uid & passwd names.