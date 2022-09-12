# Config File
This is a description of the main configuration file for VirtualPass located in [/config/config.ini](https://github.com/Duedot43/VirtualPass/blob/master/config/config.ini)

## Snapshot Options
### Snapshot Time
The variable enscribes the ammount of time in seconds to take a snapshot.<br>
Set it to `0` to take a snapshot whenever a student departs or arrives.<br>
Set it to `-1` to disable snapshots.<br>
This snapshot includes: <br><br>
Users currently departed,<br><br>
Users currently arrived,<br><br>
This data is used to display graphs on the VirtualPass home page.
***
## Sql Options

### Sql Username
This is the username for the sql database.
***
### Sql Password
This is the password for the sql database.
***
### Sql DB
This is the name of the sql database.