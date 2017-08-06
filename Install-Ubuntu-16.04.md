# Step 1

**Update your machine.**

```
sudo apt-get update
```

**Install dotcore.**

```
sudo apt-get install dotnet-dev-1.0.4
```
**This will take some time.  Go grab a beer.**

**For Ubuntu 14.04 do the below**
```
sudo sh -c 'echo "deb [arch=amd64] https://apt-mo.trafficmanager.net/repos/dotnet-release/ trusty main" > /etc/apt/sources.list.d/dotnetdev.list'
sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys 417A0893
sudo apt-get update
sudo apt-get install dotnet-dev-1.0.4
```
# Step 2

It's time to register your bot.  You can do this via https://discordapp.com/developers/applications/me

Name it whatever you want the bot to be named. Once the app is created click the Create Bot User button. This will give you the token for the config file.

# Step 3

Now that the bot is made you need to invite it to your server. Go back to your discord application page and look for the client/app id. Next head too https://discordapp.com/oauth2/authorize?&client_id=**INSERT_ID_HERE**&scope=bot and authorize it for your desired server.  **Keep the token key available from the bot page, we will need this later.**

# Step 4

We will be installing the bot via Git.  If you don't have it installed install by:
```
sudo apt-get install git -y
```
Now time to clone the bot
```
git clone https://github.com/Jimmy062006/Opux.git
```

# Step 5

Install MySql
```
apt-get install mysql-server
```
Fire up MySql
```
mysql -u root -p
```
This will prompt you for a password. Use the password you configured.  You should get something like below.
```
[...]
mysql>
```
Lets run the command to create the discord database:
```
create database discord;
```
The output should be similar to the below:
```
mysql> create database discord;
```
```
Query OK, 1 row affected (0.00 sec)
```
Next, we create the user that Opux itself will use to connect and use the discord database:
```
GRANT ALL ON discord.* to discord@localhost IDENTIFIED BY 'yourpasswordhere';
```
You need to replace "yourpasswordhere" with your own. Successfully running this should present you with output similar to the below:
```
Query OK, 0 rows affected (0.00 sec)
```
Now it is time to import the database schema.

Type

```mysql -u discord -p discord < schema.sql```

Enter the password you used in the previous step. It should output something like below.

```Query OK, 1 row affected (0.00 sec)```

**REMEMBER** the password for the discord database user as we will need it later to configure Opux.

# STEP 6

Time to get into the settings.json to set it up
```
cd Opux/src/Opux
```
Once in the folder run:
```
dotnet restore
```
This will build everything for us to edit.
```
nano settings.new.json
```
Key things in the settings.new.json.
```
token (this is the token of your bot from the discord webpage
Guildid (this is your discord server)
connstring (this is your mysql info)
```
If you decide to use the fleetup.  The UserId and APICode there is not EVE, it is from the Fleetup website.

Now lets get this party started!  While we are still in the Opux directory lets run:
```
dotnet build
```

Rename your settings.new.json to settings.json and copy it to:
```Opux/src/Opux/bin/Debug/netcoreapp1.1/```

It's time to really make the magic come and bring your bot alive!
```
dotnet run
```

There you have it, you should now have a fully functional bot on your discord.

# Other Options to run
Number 1:

To bring up your bot run screen and navigate to Opux/src/Opux and start it with:
```
dotnet run
```
Now detach the screen (Ctrl + A , D) and see your bot coming alive.

Number 2:

```
screen -dmS Opux bash -c 'while true ; do dotnet run ; done'
```

This will create a log file as well that you can read and means you can resume the screen using screen -r Opux
Also it will auto restart itself if it crashes 


