Basic Windows Install
===================


This is a basic guide how to setup Opux to connect to your server.

----------


Requirements
-------------

 1. [Dotnet Core SDK](https://www.microsoft.com/net/download/windows) Make sure you download the SDK
 2. Windows 8 or Above
 3. Git software I use [GitHub Desktop](https://www.google.co.uk/url?sa=t&rct=j&q=&esrc=s&source=web&cd=2&cad=rja&uact=8&ved=0ahUKEwjJq7jhxf_XAhVjBcAKHTp_CksQjBAIRTAB&url=https://desktop.github.com/&usg=AOvVaw3Q4aArCExy0qKbKQYeMfD4)

Instructions
----------

***Things to check and get ready.***
 1. Install the Dotenet Core SDK for your Windows version x86 or x64
 2. Install GitHub Desktop
 3. Discord App with Token setup [Link HERE](https://discordapp.com/developers/applications/me/create)
![disbot1](https://user-images.githubusercontent.com/4639349/33805834-d2091f50-ddb6-11e7-8a8f-5c142d575880.PNG)
![token](https://user-images.githubusercontent.com/4639349/33805840-d2b112a0-ddb6-11e7-8311-e1ed1af0b388.PNG)
 
 Pull the latest version of Opux.

You can do this with GitHub Desktop

 **Step 1 (You do not need an account)**
 ![step1](https://user-images.githubusercontent.com/4639349/33805836-d23c0370-ddb6-11e7-8b47-38bc9459cac0.PNG)
 
**Step 2 **
Set up Git Desktop this is easy just fill out the details (Unless you contribute to Opux these will not be used anyway)

![step2](https://user-images.githubusercontent.com/4639349/33805837-d2563272-ddb6-11e7-9dc5-366e5a20a20a.PNG)

On the next screen choose if you want to submit anonymized usage data and then proceed to the next screen.

Choose Clone a repository as below
![step3](https://user-images.githubusercontent.com/4639349/33805838-d2839082-ddb6-11e7-9695-94c26ab97945.PNG)

![step4](https://user-images.githubusercontent.com/4639349/33805839-d29d23f8-ddb6-11e7-995e-0f9eb6ca6b43.PNG)

Open the folder you cloned in to in our case that is
`C:\Users\root\Documents\GitHUb\Opux`

Once here also open a command prompt you can normally do this by clicking the white area in the folder whilst holding down `Shift` and choose `Open a command prompt here` it may say `Open PowerShell window here` if it says this you will have to do it the long way `Windows key + R` then typing `cmd` in the Run dialog and then typing `cd FOLDER YOU USED IN THE CLONE PROCESS`

Example
`cd C:\Users\root\Documents\GitHUb\Opux`

At this point you need to restore the Pre-Reqs for Opux Type the following
`dotnet restore`

![restore](https://user-images.githubusercontent.com/4639349/33805835-d2238f70-ddb6-11e7-9075-b24a8a871dd4.PNG)

After a short period you should get a reply `Restore complete in 35.65 sec for C:\Users\root\Documents\GitHub\Opux\src\Opux\Opux.csproj`

Next type

`dotnet build`

This should output `Build succeeded` in green.


![build](https://user-images.githubusercontent.com/4639349/33805831-c61d37d0-ddb6-11e7-85c7-ebf489b3d3a4.PNG)

Now using the folder you opened earlier navigate in to `Opux/bin/Debug/netcoreapp2.0` and copy the file `settings.new.json` and rename it to `settings.json`

![buildcopy](https://user-images.githubusercontent.com/4639349/33805833-d1f085b2-ddb6-11e7-88e3-a3bacf437801.PNG)

Edit the config and change the   `token` `name` and `game` to your liking and save.

At this point you will need to `cd` in to the folder `src/Opux` folder in the command prompt and attempt to start the bot `dotnet run` after a small period it will either run or error if it errors Join us on discord and ask for help, If it runs you will need to invite the bot to your server.





