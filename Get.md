# Get room API
This API gets room info in a specified order.<br>
### Required options
**who**<br>
The **who** variable specifies what room ID  to get or all of the rooms<br>
Must be a user ID or the word `all` to get all users.<br>
**format**
The format variable specifies which order the json file will be in.<br>
It can be `room_id` to have the JSON KEY be the room number and the value of that key be the unique ID for the room.<br>
It can also be `id_room` to have the JSON KEY be the unique room ID and the value of that key be the room number.<br>
## Example requests
### Get all rooms with the room number as the KEY
`curl -u api:api "https://DOMAIN/api/get_room.php?who=all&format=room_id"`<br>
The program will output all room's regestered with the room number as the key along with the success variable set to 1.<br>
`{`<br>`success:1,`<br>`123:7352946,`<br>`321:8364927`<br>`}`<br>
### Get all rooms with the ID as the KEY
`curl -u api:api "https://DOMAIN/api/get_room.php?who=all&format=id_room"`<br>
The program will output all room's regestered with the ID as the key along with the success variable set to 1.<br>
`{`<br>`success:1,`<br>`7352946:123,`<br>`8364927:321`<br>`}`<br>
## Error codes
Error codes are formatted in JSON.
### Invalid format
If the **who** variable is not set or set to `all`<br>
if the **format** variable is not set or set too `room_id` or `id_room`<br>
`{`<br>`"success":0,`<br>`"reason":"invalid_format"`<br>`}`<br>
### No mass
If the `mass.json` file is non existant<br>
`{`<br>`"success":0,`<br>`"reason":"no_mass"`<br>`}`<br>
### No room
If the room does not exiest in `mass.json`<br>
`{`<br>`"success":0,`<br>`"reason":"no_room"`<br>`}`<br>
### Authentication failed
If user authentication is not supplied or is incorrect the program will return:<br>
`{`<br>`"success":0,`<br>`"reason":"auth_fail"`<br>`}`<br>
# Get user API
### Required options
**who**
The who variable sets what user to get<br>
Must be `all` or any user ID<br>
## Example requests
### Get all users info
`curl -u api:api "https://DOMAIN/api/get_user.php?who=all"`<br>
This will get all the users full info formatted in json<br>
It will output something like this.<br>
`{"success":1, `<br>`"1725859770121447989323093195328087307147972184815432429212194384173429285041624383382626101069205628625515413926971037499476975375693":`<br>`
{"usrinfo":`<br>`{"first_name":"Duedot43",`<br>`"last_name":"Syntax",`<br>`"student_id":"5538624",`<br>`"student_email":"duedot43@sample.com",`<br>`"student_activity":"Departed"`<br>`},`<br>`"srvinfo":`<br>`{"dayofmonth_gon":"30",`<br>`"hour_gon":"3",`<br>`"minute_gon":"6",`<br>`"dayofmonth_arv":"",`<br>`"hour_arv":"",`<br>`"minute_arv":""`<br>`},`<br>`"room":`<br>`{"1141736473":"1141736473"}`<br>`}`<br>`}`<br>
<br>`{"1725859770121447989323093195328087307147972184815432429212194384173429285041624383382626101069205628625515413926971037499476975375693":`<br>`
{"usrinfo":`<br>`{"first_name":"Duedot43",`<br>`"last_name":"Syntax",`<br>`"student_id":"5538624",`<br>`"student_email":"duedot43@sample.com",`<br>`"student_activity":"Departed"`<br>`},`<br>`"srvinfo":`<br>`{"dayofmonth_gon":"30",`<br>`"hour_gon":"3",`<br>`"minute_gon":"6",`<br>`"dayofmonth_arv":"",`<br>`"hour_arv":"",`<br>`"minute_arv":""`<br>`},`<br>`"room":`<br>`{"1141736473":"1141736473"}`<br>`}`<br>`}`<br>
<br>
## Get a single users info
This will get a users info.<br>
`curl -u api:api "https://DOMAIN/api/get_user.php?who=1725859770121447989323093195328087307147972184815432429212194384173429285041624383382626101069205628625515413926971037499476975375693"`<br>
The program will get the user info with the id defined by the **who** value<br>
`{"success":1, `<br>`"1725859770121447989323093195328087307147972184815432429212194384173429285041624383382626101069205628625515413926971037499476975375693":`<br>`
{"usrinfo":`<br>`{"first_name":"Duedot43",`<br>`"last_name":"Syntax",`<br>`"student_id":"5538624",`<br>`"student_email":"duedot43@sample.com",`<br>`"student_activity":"Departed"`<br>`},`<br>`"srvinfo":`<br>`{"dayofmonth_gon":"30",`<br>`"hour_gon":"3",`<br>`"minute_gon":"6",`<br>`"dayofmonth_arv":"",`<br>`"hour_arv":"",`<br>`"minute_arv":""`<br>`},`<br>`"room":`<br>`{"1141736473":"1141736473"}`<br>`}`<br>`}`<br>
<br>`
## Error codes
Error codes are formatted in JSON<br>
### No who
`{`<br>`"success":0,`<br>`"reason":"no_who"`<br>`}`<br>
If the who variable is not set or does not contain a user ID or the word `all`<br>
### No mass
If the `mass.json` file is non existant<br>
`{`<br>`"success":0,`<br>`"reason":"no_mass"`<br>`}`<br>
### No user
`{`<br>`"success":0,`<br>`"reason":"no_user"`<br>`}`<br>
If the user specified in the **who** value does not exiest in mass.json<br>
### Authentication failed
If user authentication is not supplied or is incorrect the program will return:<br>
`{`<br>`"success":0,`<br>`"reason":"auth_fail"`<br>`}`<br>
# Get departed API
Does all the same things as Get user API but only displays users that are departed error codes and inputs are the same<br>






