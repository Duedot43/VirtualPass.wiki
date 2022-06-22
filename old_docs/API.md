### API
# Authentication API
This validates authentication to the API<br>
To use it simply make an HTTP request to `/api/validate.php`.<br>
Example request:<br>
`curl -u api:api "https://DOMAIN/api/validate.php"`<br>
This returns either a `1` or a `0`.<br>
`0` meaning authentication failed and `1` meaning authentication succeeded.<br>
