# Config File
This is a description of the main configuration file for VirtualPass located in [/config/config.ini](https://github.com/Duedot43/VirtualPass/blob/master/config/config.ini)
## Administrator Portal
### Admin Uname
This variable enscribes the username for the administrator portal
***
### Admin Passwd
This variable enscribes the password for the administrator portal
***
<br><br>
## Domain Overrides
This section sets the hostname that VirtualPass will use for setting browser cookies and making QR codes
***
### Override automatic domain name
Set this variable to `1` to tell VirtualPass to use the hostname specified below insted of trying to automaticly detect it.
***
### Domain Name
Set this variable to whatever domain name is being used to host VirtualPass
***
<br><br>
## Teacher Portal
### Teacher Uname
This variable enscribes the username for the teacher portal
***
### Teacher Passwd
This variable enscribes the password for the teacher portal
***
<br><br>
## API Options
### API Uname
This variable enscribes the username for the API
***
### API Passwd
This variable enscribes the password for the API
***
<br><br>
## Snapshot Options
### Snapshot Time Seconds
The variable enscribes the ammount of time in seconds to take a stat snapshot.<br>
Set it to `0` to take a snapshot whenever a student departs or arrives.<br>
Set it to `-1` to disable snapshots.<br>
This snapshot includes: <br><br>
Users currently departed,<br><br>
Users currently arrived,<br><br>
Users registered<br><br>
and Rooms registered.<br><br>
This data is used to display graphs on the VirtualPass home page.
