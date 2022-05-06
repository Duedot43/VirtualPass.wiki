# Editing users API
This API edits existing users ini files.<br>
### Required options
**user**<br>
The **user** variable specifies the user ID to be edited **must be numerical** for example: `94678507246501482735401872530176304278`<br><br>
**section**<br>
The **section** variable specifies the ini section to be edited **must be usrinfo or srvinfo or room depending on the variable you want to edit** for example `usrinfo`<br><br>
**variable**<br>
The **variable** variable specifies the ini variable to be edited<br> if the  **section**  variable is `usrinfo` then the**variable**  variable must be `first_name` or `last_name` or `student_id` or `student_email` <br> if the  **section**  variable is `srvinfo` then the  **variable**  variable must be `dayofmonth_gon` or `hour_gon` or `minute_gon` or `dayofmonth_arv` or `hour_arv` or `minute_arv` <br>if the  **section**  variable is `room` then the **variable**  variable must be a numerical value.<br><br>
**value**<br>
The **value** variable specifies what the **variable** value represents<br>If the **section** variable is `usrinfo` and the **variable** variable is `first_name` or `last_name`  **value**  must be A Z a z.<br>If the  **section**  variable is `usrinfo` and the  **variable**  variable is `student_id`  **value**  must be a numerical value.<br>If the  **section**  variable is `usrinfo` and the  **variable**  variable is `student_email`  **value**  must be a valid email<br><br>if the  **section**  variable is `srvinfo` and the  **variable**  variable is `dayofmonth_gon` or `hour_gon` or `minute_gon` or `dayofmonth_arv` or `hour_arv` or `minute_arv` then the  **value**  variable must be a numerical value.<br><br>If the  **section**  variable is `room` then   **variable**  and  **value**  must be the same numerical value.<br>
## Example requests
### Edit the users first name
`curl -u api:api "https://DOMAIN/api/ed_user.php?user=94678507246501482735401872530176304278&section=usrinfo&variable=first_name&value=duedot"`<Br>
This will change the info for user `94678507246501482735401872530176304278`'s first name to duedot which will change the file to<br><br>
`[usrinfo]`<br>
**`first_name=Duedot`**<br>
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
Upon success the program will return<br>
`{`<br>`"success":1,`<br>`"reason":""`<br>`}`<br>
## Error codes
Error codes are formatted in JSON<br>
### Invalid option
If the **user** variable is not set/numerical<br> Or the **section** variable does not meet the requirements stated above.<br>Or the **variable** variable does not meet the requirements stated above.<br>Or the **value** variable does not meet the requirements stated above.<br>
`{`<br>`"success":0,`<br>`"reason":"invalid_room"`<br>`}`<br>
### No mass
If the `mass.json` file is non existant<br>
`{`<br>`"success":0,`<br>`"reason":"no_mass"`<br>`}`<br>
### No user
If the **user** is not defined in mass.json<br>
`{`<br>`"success":0,`<br>`"reason":"no_room"`<br>`}`<br>
### Authentication failed
If user authentication is not supplied or is incorrect the program will return:<br>
`{`<br>`"success":0,`<br>`"reason":"auth_fail"`<br>`}`<br>
