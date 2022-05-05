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
