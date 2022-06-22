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

