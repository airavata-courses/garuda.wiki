DB Middleware acts as a gateway to the database.
This service is solely responsible for each database operation performed in the system. 
The service exposes its endpoint to the following services:
1. API Gateway 
2. Queue Worker 

The service will be running on port - 3001 

Following are the endpoints exposed to 
* API Gateway 
NOTE: All the endpoints are POST requests

### /getAllStatus
Request:
<pre>

{
    "user_email":"rishabh.jain53@gmail.com"
}
</pre>

Response:
<pre>
{
    "status": "success",
    "message": "Information retrieved",
    "requests": [
        {
            "_id": "6201ae94a0aa8bcdb7ad97bf",
            "user_email": "rishabh.jain53@gmail.com",
            "request_id": "DAN1_02022022_000000_002959_Reflectivity",
            "status": "0",
            "time_stamp": "1644277396",
            "property": "Reflectivity",
            "__v": 0
        }
    ]
}
</pre>



### /postCheckRequest
Request:
<pre>
{
    "request_id":"DAN1_02022022_000000_002959_Reflectivity"
}
</pre>

Response:
<pre>
{
    "status": "success",
    "message": "Information retrieved",
    "requests": [
        {
            "_id": "6201ae94a0aa8bcdb7ad97bf",
            "user_email": "rishabh.jain53@gmail.com",
            "request_id": "DAN1_02022022_000000_002959_Reflectivity",
            "status": "0",
            "time_stamp": "1644277396",
            "property": "Reflectivity",
            "__v": 0
        }
    ],
    "data_status": "true/false"
}
</pre>
data_status 
### /postNewRequest
Request:
{
    "user_email": "Adasdasd",
    "request_id":"rishabh_request_id_123_12",
    "property":"reflectivity"
              
}
Response:
{

}

### /getDataOfRequestID
Request: {

}

Response: {
}

* Queue Worker
### /data_writer 
Request:
{
}

Response:
{

}