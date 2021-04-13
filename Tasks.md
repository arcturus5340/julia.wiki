# Tasks API
## List available tasks  
Get a list of available tasks in system.  
`GET /api/tasks`  
Parameters:  
|Attribute|Type|Required|Description|
|---------|----|--------|-----------|
|search|string|no|Search keyword|
  
Example request:  
```
curl "https://julia-api-server.codes/api/tasks/?search=example"
```
Example response:  
```
{
    "count": 1,
    "next": null,
    "previous": null,
    "results": [
        {
            "id": 1,
            "title": "task",
            "description": "Description for example",
            "tasks": [
                1,
                2,
                3
            ],
            "start_time": 994166100,
            "duration": 7200
        }
    ]
}
```  
  
## Get a single task  
Get a specific task identified by the task id.  
`GET /api/tasks/:id`  
Parameters:  
|Attribute|Type|Required|Description|
|---------|----|--------|-----------|
|id|int|yes|The task ID|
  
Example request:  
```
curl "https://julia-api-server.codes/api/tasks/2"
```  
Example response:  
```
{
    "id": 2,
    "title": "New task",
    "description": "Description for new task",
    "start_time": 994166100,
    "duration": 3600000
}
```  
  
## Create a task  
Create a new task by posting a JSON payload. Only for staff!  
`POST /api/tasks`  
Parameters:  
|Attribute|Type|Required|Description|
|---------|----|--------|-----------|
|title|string|yes|Title of the task being created, which size must be more than 3 characters but not exceed 64|
|description|string|yes|task description|
|start_time|int|no|Scheduled UNIX start time of the task. If empty, then the task starts with the creation time| 
|duration|int|no|Duration of the task in milliseconds (default value 7200000)| 
  
Example request:  
```
PAYLOAD=$(cat << 'JSON'
{
    "title": "New task",
    "description": "Description for new task",
    "duration": 3600000
}
curl --request POST --header "Authorization: JWT <access_token>" --header "Content-Type: application/json" --data "$PAYLOAD" "https://julia-api-server.codes/api/tasks/"
```  
Example response:  
```
{
    "id": 2,
    "title": "New task",
    "description": "Description for new task",
    "start_time": 994166100,
    "duration": 3600000
}
```  

## Partial update a task  
Partial update a task data. Only for staff!  
`PATCH /api/tasks/:id`  
Parameters:  
|Attribute|Type|Required|Description|
|---------|----|--------|-----------|
|id|int|yes|The task ID|
|title|string|no|Title of the task being created, which size must be more than 3 characters but not exceed 64|
|description|string|no|task description|
|start_time|int|no|Scheduled UNIX start time of the task. If empty, then the task starts with the creation time| 
|duration|int|no|Duration of the task in milliseconds (default value 7200000)| 
  
Example request:  
```
PAYLOAD=$(cat << 'JSON'
{
    "title": "New task (Edited)",
    "duration": 1800000
}
curl --request PATCH --header "Authorization: JWT <access_token>" --header "Content-Type: application/json" --data "$PAYLOAD" "https://julia-api-server.codes/api/tasks/"
```  
Example response:  
```
{
    "id": 2,
    "title": "New task (Edited)",
    "description": "Description for new task",
    "start_time": 994166100,
    "duration": 1800000
}
```  
  
## Update a task  
Update a task data. Only for staff!  
`PUT /api/tasks/:id`  
Parameters:  
|Attribute|Type|Required|Description|
|---------|----|--------|-----------|
|id|int|yes|The task ID|
|title|string|yes|Title of the task being created, which size must be more than 3 characters but not exceed 64|
|description|string|yes|task description|
|start_time|int|yes|Scheduled UNIX start time of the task. If empty, then the task starts with the creation time| 
|duration|int|yes|Duration of the task in milliseconds (default value 7200000)| 
  
Example request:  
```
PAYLOAD=$(cat << 'JSON'
{
    "title": "New Updated task",
    "description": "Updated description for new task",
    "start_time": 994166101,
    "duration": 1800000
}
curl --request PUT --header "Authorization: JWT <access_token>" --header "Content-Type: application/json" --data "$PAYLOAD" "https://julia-api-server.codes/api/tasks/"
```  
Example response:  
```
{}
```  
  
## Delete a task  
Delete a task. Only for staff!  
`DELETE /api/tasks/:id`  
Parameters:  
|Attribute|Type|Required|Description|
|---------|----|--------|-----------|
|id|int|yes|The task ID|
  
Example request:  
```
curl --request DELETE --header "Authorization: JWT <access_token>" --header "Content-Type: application/json" "https://julia-api-server.codes/api/tasks/2"
```  
Example response:  
```
{}
```  