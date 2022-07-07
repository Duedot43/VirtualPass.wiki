Key: Words in *italics* are variables that you need to fill in for example *DOMAIN* is the VirtualPass domain name.
# Student REST API
**URL**: https://*DOMAIN*/api/student/<br>
**Authentication**: Basic HTTP authentication<br>
**Acceptable request methods**: GET, PUT, DELETE<br>
**Additional data**: Sent with POST data<br>
**Return format**: JSON<br>
***
## GET requests
### Get one student by ID
***
**URL**: https://*DOMAIN*/api/student/*Student_ID*<br>
This gets the raw json from VirtualPass's file system and returns it in nicly formatted JSON data.<br>
#### **Request**
`curl -u api:api -X GET "https://DOMAIN/api/student/123"`<br>
### **Response**
``` json
{
    "success":1,
    "student":{
        STUDENT INFO
    }
}
```


