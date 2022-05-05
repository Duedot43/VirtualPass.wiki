### API
The API can be used to gather all user info set user info and get those currently departed all formatted "nicely" in JSON<br>
You can access the API by using the set username and password in config.ini.<br>
<br>
EX:<br>
`curl -u admin:admin https://DOMAIN/api/index.php?who=all&item=user&what=departed&set=None`<br>
<br>
This command will retrieve all the registered users that are currently departed along with their id<br>
<br>
EX OUTPUT:<br>
`{"1725859770121447989323093195328087307147972184815432429212194384173429285041624383382626101069205628625515413926971037499476975375693":{"activity":"Departed"}}`<br>
<br>
<br>
<br>
# All in one API
This gets all users registered info formatted in JSON<br>
EX INPUT:<br>
`curl -u admin:admin https://DOMAIN/api/index.php?who=all&item=user&what=all&set=None`<br>
<br>
SAMPLE OUTPUT:<br>
`{"1725859770121447989323093195328087307147972184815432429212194384173429285041624383382626101069205628625515413926971037499476975375693":`<br>`
{"usrinfo":`<br>`{"first_name":"Duedot43",`<br>`"last_name":"Syntax",`<br>`"student_id":"5538624",`<br>`"student_email":"duedot43@sample.com",`<br>`"student_activity":"Departed"`<br>`},`<br>`"srvinfo":`<br>`{"dayofmonth_gon":"30",`<br>`"hour_gon":"3",`<br>`"minute_gon":"6",`<br>`"dayofmonth_arv":"",`<br>`"hour_arv":"",`<br>`"minute_arv":""`<br>`},`<br>`"room":`<br>`{"1141736473":"1141736473"}`<br>`}`<br>`}`<br>
<br>`{"1725859770121447989323093195328087307147972184815432429212194384173429285041624383382626101069205628625515413926971037499476975375693":`<br>`
{"usrinfo":`<br>`{"first_name":"Duedot43",`<br>`"last_name":"Syntax",`<br>`"student_id":"5538624",`<br>`"student_email":"duedot43@sample.com",`<br>`"student_activity":"Departed"`<br>`},`<br>`"srvinfo":`<br>`{"dayofmonth_gon":"30",`<br>`"hour_gon":"3",`<br>`"minute_gon":"6",`<br>`"dayofmonth_arv":"",`<br>`"hour_arv":"",`<br>`"minute_arv":""`<br>`},`<br>`"room":`<br>`{"1141736473":"1141736473"}`<br>`}`<br>`}`<br>
<br>

***

This gets all the users currently departed<br>
EX INPUT:<br>
`curl -u admin:admin https://DOMAIN/api/index.php?who=all&item=None&what=departed&set=None`<br>
<br>
SAMPLE OUTPUT:<br>
`{"1725859770121447989323093195328087307147972184815432429212194384173429285041624383382626101069205628625515413926971037499476975375693":`<br>`{`<br>`"activity":"Departed"`<br>`}`<br>`}`<br>
<br>

***

This gets all the users currently arrived<br>
EX INPUT:<br>
`curl -u admin:admin https://DOMAIN/api/index.php?who=all&item=None&what=arrived&set=None`<br>
<br>
SAMPLE OUTPUT:<br>
`{"1725859770121447989323093195328087307147972184815432429212194384173429285041624383382626101069205628625515413926971037499476975375693":`<br>`{`<br>`"activity":"Arrived"`<br>`}`<br>`}`<br>


***
This gets all the users time departed<br>
EX INPUT:<br>
`curl -u admin:admin https://DOMAIN/api/index.php?who=all&item=None&what=time_out&set=None`<br>
<br>
SAMPLE OUTPUT:<br>
`{"1725859770121447989323093195328087307147972184815432429212194384173429285041624383382626101069205628625515413926971037499476975375693":`<br>`{`<br>`"dayofmonth_gon":"30",`<br>`"hour_gon":"3",`<br>`"minute_gon":"6",`<br>`"dayofmonth_arv":"",`<br>`"hour_arv":"",`<br>`"minute_arv":""`<br>`}`<br>`}`<br>

***
This gets all the rooms id's registered<br>
EX INPUT:<br>
`curl -u admin:admin https://DOMAIN/api/index.php?who=all&item=room&what=all&set=None`<br>
<br>
SAMPLE OUTPUT:<br>
`{`<br>`"1141736473":false`<br>`}`<br>

This gets a specific users full info<br>
EX INPUT:<br>
`curl -u admin:admin https://DOMAIN/api/index.php?who=USER_ID&item=user&what=all&set=None`<br>
<br>
SAMPLE OUTPUT:<br>
`{"1725859770121447989323093195328087307147972184815432429212194384173429285041624383382626101069205628625515413926971037499476975375693":`<br>`
{"usrinfo":`<br>`{"first_name":"Duedot43",`<br>`"last_name":"Syntax",`<br>`"student_id":"5538624",`<br>`"student_email":"duedot43@sample.com",`<br>`"student_activity":"Departed"`<br>`},`<br>`"srvinfo":`<br>`{"dayofmonth_gon":"30",`<br>`"hour_gon":"3",`<br>`"minute_gon":"6",`<br>`"dayofmonth_arv":"",`<br>`"hour_arv":"",`<br>`"minute_arv":""`<br>`},`<br>`"room":`<br>`{"1141736473":"1141736473"}`<br>`}`<br>`}`<br>
<br>

***
This sets any usrinfo variable in the user's info ini file<br>
EX INPUT:<br>
`curl -u admin:admin https://DOMAIN/api/index.php?who=USER_ID&item=VALUE&what=all&set=VAR_TO_SET`<br>
<br>
SAMPLE OUTPUT:<br>
`There is no output it just changes the file internally`<br>
# Authentication API
This validates authentication to the API<br>
To use it simply make an HTTP request to `/api/validate.php`.<br>
Example request:<br>
`curl -u api:api "https://DOMAIN/api/validate.php"`<br>
This returns either a `1` or a `0`.<br>
`0` meaning authentication failed and `1` meaning authentication succeeded.<br>
# URL API
This makes a valid URL with a unique room ID that can be used to create a QR code.<br>
### Required options
**format**<br>
The **format** variable can either be `JSON` to produce a JSON formatted output or it can be `raw` to produce a raw output with just the link.<br>
## Example requests
### JSON output
`curl -u api:api "https://DOMAIN/api/mk_url.php?format=json"`<br><br>
Will produce URL information formatted in JSON it will look something like this:<br><br>
`{`<br>`"raw_url":"https:\/\/localhost\/stupid.php?page=1169487527",`<br>`"room_id":1169487527,`<br>`"domain":"localhost"`<br>`"success":0`<br>`}`<br>

### Raw output
`curl -u api:api "https://DOMAIN/api/mk_url.php?format=raw"`<br><br>
Will produce URL information formatted in JSON it will look something like this:<br><br>
`https://localhost/stupid.php?page=1169487527`<br>
## Error codes
If the required format is not met, for example, the authentication is incorrect or missing the API will return an error formatted in JSON.<br>
### Authentication failed
If user authentication is not supplied or is incorrect the program will return:<br>
`{`<br>`"success":0,`<br>`"reason":"auth_fail"`<br>`}`<br>
### Format missing
If the format tag is missing then the program will return:<br>
`{`<br>`"success":0,`<br>`"reason":"format_missing"`<br>`}`<br>
# Add room API
This API sets room values<br>
### Required options
**id**<br>
The **id** variable specifies the unique room ID in which the room is bound to **it must be a numerical value** this variable is supposed to be retrieved from URL API's `room_id` variable for example: `8972658907`<br>
**number**<br>
The **number** variable specifies the physical room number that is used in the logs and to the search function in the teacher portal **this must be a numerical value** for example: `241`<br>
**override**<br> 
The **override** variable specifies whether to override specific errors more will be explained below **must be a 1 or a 0**<br>
## Example requests
### Make a room while checking for mass.json and checking if the ID already exists
`curl -u api:api "https://DOMAIN/mk_room.php?id=8972658907&number=241&override=0"`<br>
Upon success, the program will create a file in `/registerd_qrids/` named after the **id** variable with the contents of the **number** variable<br><br>
If succeded the program will return:<br>
`{`<br>`"success":1,`<br>`"reason":""`<br>`}`<br>
### Make a room without checking for mass.json and checking if the ID already exists
`curl -u api:api "https://DOMAIN/mk_room.php?id=8972658907&number=241&override=1"`<br>
Note the **override** variable is now set to `1`<br>
This does the same thing as described above but exempt from error codes specified below.<br>
## Error codes
Error codes are formmated in JSON<br>
### Invalid options
If the **id** variable is missing or not numerical or the **number** variable is missing or not numerical or the **override** variable is missing.<br>
`{`<br>`"success":0,`<br>`"reason":"invalid_options"`<br>`}`<br>
### No mass
If the `mass.json` file is non existant this can be overridden by the **override** variable.<br>
`{`<br>`"success":0,`<br>`"reason":"no_mass"`<br>`}`<br>
### Room exists
If the room ID specified in the **id** variable already exists in mass.json this can be overridden by the **override** variable.<br>
`{`<br>`"success":0,`<br>`"reason":"room_exists"`<br>`}`<br>
### Authentication failed
If user authentication is not supplied or is incorrect the program will return:<br>
`{`<br>`"success":0,`<br>`"reason":"auth_fail"`<br>`}`<br>
# Add user API
This API makes user's files.<br>
### Required options
**fname**<br>
The **fname** variable sets the user's first name **must be A-Z a-z** for example: `Duedot`<br>
**lname**<br>
The **lname** variable sets the user's last name **must be A-Z a-z** for example: `Syntax`<br>
**id**<br>
The **id** variable sets the user's ID **must be numeric** for example: `267143`<br>
**email**<br>
The **email** variable sets the user's email **must be in email format** for example: `Duedot43@syntax.com`<br>
## Example requests
### Make a user
`curl -u api:api "https://DOMAIN/api/mk_user.php?fname=Duedot&lname=Syntax&id=267143&email=Duedot43@syntax.com"`<br>
Upon success, the program will make a file with a randomly generated ID in `/registered_phid/`<br>
It will output a success code along with the unique user ID it generated<br>
`{`<br>`"user_id":"20938246711790521504197692483318503506801729846915188773483876962989692966780929118506416100897401824340948501375388151940854879303571",`<br>`"success":1`<br>`}`<br><br>
The contents of this file will be, accounting the link provided above:<br>
`[usrinfo]`<br>
`first_name=Duedot`<br>
`last_name=Syntax`<br>
`student_id=267143`<br>
`student_email=Duedot43@syntax.com`<br>
`student_activity=Arrived`<br>
`[srvinfo]`<br>
`dayofmonth_gon=`<br>
`hour_gon=`<br>
`minute_gon=`<br>
`dayofmonth_arv=`<br>
`hour_arv=`<br>
`minute_arv=`<br>
`[room]`<br>
<br>
## Error codes
Error codes are formatted in JSON<br>
### Info invalid
If the **fname** value is not set/alphibatical or the **lname** variable is not set/alphibatical or the **id** variable is not set/numerical or the **email** variable is not set/a valid email<br>
`{`<br>`"success":0,`<br>`"reason":"info_invalid"`<br>`}`<br>
### Authentication failed
If user authentication is not supplied or is incorrect the program will return:<br>
`{`<br>`"success":0,`<br>`"reason":"auth_fail"`<br>`}`<br>
# Remove user API
This API removes users from the system<br>
### Required options
**user**<br>
The **user** variable specifies the users unique ID to remove **must be a numerical value** for example `20938246711790521504197692483318503506801729846915188773483876962989692966780929118506416100897401824340948501375388151940854879303571`<br>
## Example requests
### Remove a user
`curl -u api:api "https://DOMAIN/api/rm_user.php?user=20938246711790521504197692483318503506801729846915188773483876962989692966780929118506416100897401824340948501375388151940854879303571"`<br>
This moves the usees ini file to `/human_info/`**user**/`archived_ini`<br>
Then it moved the user from mass.json['user'] to mass.json['removed'] so it can be marked as a deleted user for other parts of the API to remove.<br>
Upon success the program will return<br>
`{`<br>`"success":1,`<br>`"reason":""`<br>`}`<br>
## Error codes
Error codes are formatted in JSON<br>
### Invalid user
If the **user** variable is not set/numerical<br>
`{`<br>`"success":0,`<br>`"reason":"invalid_user"`<br>`}`<br>
### No mass
If the `mass.json` file is non existant<br>
`{`<br>`"success":0,`<br>`"reason":"no_mass"`<br>`}`<br>
### No user
If the **user** is not defined in mass.json<br>
`{`<br>`"success":0,`<br>`"reason":"no_user"`<br>`}`<br>
### Authentication failed
If user authentication is not supplied or is incorrect the program will return:<br>
`{`<br>`"success":0,`<br>`"reason":"auth_fail"`<br>`}`<br>
# Remove room API
This API removes room's.<br>
### Required options
**room**<br>
The **room** variable specifies what room ID ro remove **must be numerical** for example `73765503`<br>
## Example requests
`curl -u api:api "https://DOAMIN/api/rm_room.php?room=73765503"`<br>
This will remove the room with the id `73765503` and also remove the variable in mass.json<br>
Note user ini files with this **room** ID will not be removed<br>
Upon success the program will return<br>
`{`<br>`"success":1,`<br>`"reason":""`<br>`}`<br>
## Error codes
Error codes are formatted in JSON<br>
### Invalid room
If the **room** variable is not set/numerical<br>
`{`<br>`"success":0,`<br>`"reason":"invalid_room"`<br>`}`<br>
### No mass
If the `mass.json` file is non existant<br>
`{`<br>`"success":0,`<br>`"reason":"no_mass"`<br>`}`<br>
### No room
If the **room** is not defined in mass.json<br>
`{`<br>`"success":0,`<br>`"reason":"no_room"`<br>`}`<br>
### Authentication failed
If user authentication is not supplied or is incorrect the program will return:<br>
`{`<br>`"success":0,`<br>`"reason":"auth_fail"`<br>`}`<br>

