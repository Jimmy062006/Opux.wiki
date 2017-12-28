# Settings.new.json

This is an attempt at explaining what all the settings do in the settings file.

## Config Section
## 

| Name        |Type | Definition           |  Example   |
| --------------- |:-------------|:----------------------|:---------------|
| name      |   string | Name for your bot in discord |  "name": "Opux" |
| game|string|Playing line on Discord|"game": "Status"|
|token|string|Discord Bot Token|"token": "mydiscordtoken"|
|Windows7Compatable |bool|Windows 7 Compatability mode|"Windows7Compatable": false|
|commandprefix|string|Bot's command prefix use only 1 character|"commandprefix": "!"|
|logchan      |int|Channel log messages are sent to|"logchan": 0|
|guildId          |int|Discord guilds ID|"guildId": 0|
|loglevel         |string|Unused currently|"loglevel": "Info"|
|charcorp       |bool|Enable/Disable !char and !corp|"charcorp": false|
|authCheck    |bool|Enable/Disable authCheck feature|"authCheck": false|
|authWeb   |bool|Enable/Disable authWeb Feature|"authWeb": false|
|killFeed    |bool|Enable/Disable killFeed|"killFeed": false|
|time    |bool|Enable/Disable !evetime|"time": false|
|fleetup    |bool|Enable/Disable fleetup intergration|"fleetup": false|
|jabber    |bool|Enable/Disable jabber intergration|"jabber": false|
|timeformat    |string|Time format for the bot|"timeformat": "yyyy/MM/dd/ HH:mm:ss"|
|MOTD    |bool|Enable/Disable MOTD Function|"MOTD": false|
|updatetopic    |bool|Enable/Disable Update topic Feature|"updatetopic": false|
|restricted    |int|Restricted channel id for Update Topic|"restricted": 0|
|notificationFeed    |bool|Enable/Disable notification feed|"notificationFeed": false|
|authInterval    |int|Amount of time in min's between auth interval|"authInterval": 30|
|adminRoles    |string array|Discord roles to allow use of Admin commands|"adminRoles": [ "Admin", "Role2" ]|

## mysqlConfig

| Name        |Type | Definition           |  Example   |
| --------------- |:-------------|:----------------------|:---------------|
| hostname |string|Mysql server hostname|    "hostname": "localhost"|
 | port |string|Mysql server port|   "port": "3306"|
 | username |string|Mysql username|   "username": "discord"|
 | password |string|Mysql password|   "password": "password"|
 | database |string|Mysql database name|   "database": "discord"|

## killFeed Section

| Name        |Type| Definition           |  Example   |
| -------------- |:---|:------------------------|:---------------|
| bigKill| int |ISK value for a global big kill |  "bigKill": 1000000000 |"|
| bigkillchannel | int | ChannelID in Discord | "bigkillchannel": 289530360696668163|"|
| losses | bool | Post loss mails | "losses": true |"|
| reDisqID | string | Used for multiple bots | "reDisqID": "PUB" |"|
| radius | int | Jumps to remote kills 0 = disabled | "radius": 5 |"|
| radiusChannel | int | ChannelID in Discord| "radiusChannel": 293129013357051904 |"|
| radiusSystem | string | System name for radius | "radiusSystem": "Jita" |"|


**Leave groupsConfig options as 0 to disable them.**

| groupsConfig | Type | Definition| Example|
| -------------- |:---|:------------------------|:---------------|
| name | string | Descriptive name | "name": "ALLIANCE" |"|
| channel| int | sdf | "channel": 393156031972245505 |"|
| corpID| int| CorpID from zKill | "corpID": 109299958 |"|
| allianceID | int | AllianceID from zKill | "allianceID": 117115316 |"|
| minimumValue | int | Minimum ISK Value to Post Kill | "minimumValue": 0 |"|
| minimumLossValue | int | Minimum ISK Value to Post Loss | "minimumLossValue": 0 |"|
| bigKill | int | Value to Post as Big Kill | "bigKill": 0|"|
| bigKillChannel | int | ChanneID to Post bigKill to | "bigKillChannel": 393156031972245505 |"|

Seperate groups like these example and only set either the corp or alliance for a single group.

        "groupsConfig": {
      "group1": {
        "name": "ANYTHING",
        "channel": 289530360696668163,
        "corpID": 0,
        "allianceID": 117115316,
        "minimumValue": 0,
        "minimumLossValue": 0,
        "bigKill": 0,
        "bigKillChannel": 289530360696668163
      },
      "group2": {
        "name": "ANYTHING",
        "channel": 289530360696668163,
        "corpID": 0,
        "allianceID": 117115316,
        "minimumValue": 0,
        "minimumLossValue": 0,
        "bigKill": 0,
        "bigKillChannel": 289530360696668163
      }
    }