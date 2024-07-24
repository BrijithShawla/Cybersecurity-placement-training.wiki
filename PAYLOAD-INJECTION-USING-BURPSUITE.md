# DAY - 03

## PAYLOAD INJECTION USING BURPSUITE

First of all open the Burpsuite using Terminal or Applications
For GUI version please follow the steps:

        Open the Application from the top left corner.

        Pentesting > Web application analysis > Web application proxies > Burpsuite CE.

        Open the vulnerable website, for example: testfire.net

Open the browser and search xss payload github && open first website.

**Download the tool using git clone command using CLI.**

Enter the credentials and load the page (check whether the intercept is on )
Burpsuite will intercept the process and capture the details

Send the request to intruder
click on the payload option at the top
In the payload settings using load option and select payload from the files.

And upload the payload:

        Uploading payloadupload.png…


After uploading click the start attack on the top right corner

It started injecting the payload.

Thats it, we have learned inject a payload in a http website using Burpsuite.



