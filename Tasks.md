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
    "count": 3,
    "next": null,
    "previous": null,
    "results": [
        {
            "id": 1,
            "title": "Task 1",
            "content": "Add two numbers",
            "contest": 1,
            "tl": 3,
            "ml": 268435456,
            "samples": [
                [
                    "2 3",
                    "5"
                ],
                [
                    "4 5",
                    "9"
                ]
            ]
        },
        {
            "id": 2,
            "title": "Task 2",
            "content": "Multiply two numbers",
            "contest": 1,
            "tl": 3,
            "ml": 134217728,
            "samples": [
                [
                    "4 5",
                    "20"
                ]
            ]
        },
        {
            "id": 3,
            "title": "Task 3",
            "content": "Print 'Hello, world!'",
            "contest": 1,
            "tl": 1,
            "ml": 268435456,
            "samples": [
                [
                    "some input",
                    "Hello, world!"
                ],
                [
                    "blah-blah",
                    "Hello, world!"
                ]
            ]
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
    "title": "Task 2",
    "content": "Multiply two numbers",
    "contest": 1,
    "tl": 3,
    "ml": 134217728,
    "samples": [
        [
            "4 5",
            "20"
        ]
    ]
}
```  
  
## Create a task  
Create a new task by posting a JSON payload. Only for staff!  
`POST /api/tasks`  
Parameters:  
|Attribute|Type|Required|Description|
|---------|----|--------|-----------|
|title|string|yes|Title of the task being created, which size must be more than 3 characters but not exceed 64|
|content|string|yes|Problem description|
|contest|int|yes|ID of the contest, which includes this task| 
|tl|int|no|Time limit for task execution (default 2 seconds)| 
|ml|int|no|Memory limit for task execution (default 256MB)|
|test_cases|list of TestCase objects|no|Test cases of the problem|
|_order|int|yes|Problem order in the contest|
  
Example request:  
```
PAYLOAD=$(cat << 'JSON'
{
    "title": "New task",
    "content": "Description for new task",
    "contest": 1,
    "test_cases": [
        {
            "input": "test input",
            "output": "test output",
        },
        {
            "input": "123 456 789",
            "output": "0",
        }
    ]
    "tl": 3,
    "_order": 3,
}
JSON
)
curl --request POST --header "Authorization: JWT <access_token>" --header "Content-Type: application/json" --data "$PAYLOAD" "https://julia-api-server.codes/api/tasks/"
```  
Example response:  
```
{
    "id": 4,
    "title": "New task",
    "content": "Description for new task",
    "contest": 1,
    "tl": 3,
    "ml": 268435456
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
|content|string|no|Problem description|
|contest|int|no|ID of the contest, which includes this task| 
|tl|int|no|Time limit for task execution (default 2 seconds)| 
|ml|int|no|Memory limit for task execution (default 256MB)|
|_order|int|no|Problem order in the contest| 
  
Example request:  
```
PAYLOAD=$(cat << 'JSON'
{
    "title": "New task (Edited)",
    "tl": 1
}
JSON
)
curl --request PATCH --header "Authorization: JWT <access_token>" --header "Content-Type: application/json" --data "$PAYLOAD" "https://julia-api-server.codes/api/tasks/4"
```  
Example response:  
```
{
    "id": 4,
    "title": "New task (Edited)",
    "content": "Description for new task",
    "contest": 1,
    "tl": 1,
    "ml": 268435456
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
|content|string|yes|Problem description|
|contest|int|yes|ID of the contest, which includes this task| 
|tl|int|yes|Time limit for task execution (default 2 seconds)| 
|ml|int|yes|Memory limit for task execution (default 256MB)|
|_order|int|yes|Problem order in the contest| 
  
Example request:  
```
PAYLOAD=$(cat << 'JSON'
{
    "id": 4,
    "title": "New task (Edited)",
    "content": "Edited description for new task",
    "contest": 1,
    "tl": 1,
    "ml": 134217728
}
JSON
)
curl --request PUT --header "Authorization: JWT <access_token>" --header "Content-Type: application/json" --data "$PAYLOAD" "https://julia-api-server.codes/api/tasks/4"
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
curl --request DELETE --header "Authorization: JWT <access_token>" --header "Content-Type: application/json" "https://julia-api-server.codes/api/tasks/4"
```  
Example response:  
```
{}
```  