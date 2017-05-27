# Step 1

Head over to https://www.microsoft.com/net/core#linuxubuntu to ensure the code below is correct.  **It is probably best to use their code.**

> sudo sh -c 'echo "deb [arch=amd64] https://apt-mo.trafficmanager.net/repos/dotnet-release/ xenial main" > /etc/apt/sources.list.d/dotnetdev.list'

> sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys 417A0893> 

> sudo apt-get update

Now that we've added the repository we can now install.

> sudo apt-get install dotnet-dev-1.0.4

This will take some time.  Go grab a beer.

# Step 2

We will be installing the bot via Git.  If you don't have it installed install by:
>sudo apt-get install git -y

Now time to clone the bot
>git clone https://github.com/Jimmy062006/Opux.git

~~will update more, ran out of time.
# Step 3

Install MySql
>apt-get install mysql-server expect -y

Fire up MySql
>mysql -uroot -p

This will prompt you for a password. Use the password you configured.  You should get something like below.
>[...]
mysql>

Lets run the command to create the discord database:
>create database discord;

The output should be similar to the below:
>mysql> create database discord;

>Query OK, 1 row affected (0.00 sec)

Next, we create the user that Opux itself will use to connect and use the discord database:
>GRANT ALL ON discord.* to discord@localhost IDENTIFIED BY 'yourpasswordhere';

You need to replace "yourpasswordhere" with your own. Successfully running this should present you with output similar to the below:

>Query OK, 0 rows affected (0.00 sec)

**REMEMBER** the password for the discord database user as we will need it later to configure Opux.
