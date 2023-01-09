# Index
[Get All Projects](#get-projects)

[Get A Given Project](#get-projectsproject-name)

[Get Available Labels from a given project](#get-projectproject-namelabels)

[Get Issues From Project](#get-projectsproject-nameissues)

[Get A Given Issue](#get-projectsproject-nameissuesissue-id)

[Get A Comments From Issue](#get-projectsproject-nameissuesissue-idcomments)

[Get Labels From Issue](#get-projectsproject-nameissuesissue-idlabels)

[Post a Project](#post-projects)

[Create an issue to a project](#post-projectsproject-nameissues)

[Add allowed labels to troject](#post-projectsproject-namelabels)

[Add a label to the issue](#post-projectsproject-nameissuesissue-idlabels)

[Add a comment to the issue](#post-projectsproject-nameissuesissue-idcomments)

[Change state of an issue](#post-projectsproject-nameissuesissue-idstate)

[Add a state transition to the project](#post-projectsproject-namestatestransitions)

[Add a collaborator to the project](#post-projectsproject-namecollaborators)

[Delete a comment](#delete-projectsproject-nameissuesissue-idcommentscomment-id)

[Delete an issue](#delete-projectsproject-nameissuesissue-id)

[Delete an allowed state from the project](#delete-projectsproject-namelabelslabel-name)

[Remove a colaborator](#delete-projectsproject-namecollaboratorsusername)

[Delete a project](#delete-projectsproject-name)

[Delete a state transition](#delete-projectsproject-namestatestransitions-to-finish)

# Endpoints

## GET /projects 

Lists all projects

### Parameters

| Name          | Type          |In         | Descriptions                      |
|:------------- |:------------- |:--------- |:--------------------------------- |
| page          | integer       |query      |Paging number (optional)           | 
| size          | integer       |query      |Page size (optional)          |

### Response example

Resource not found
```
Status: 404 Not Found
```

User not logged in or project doesn't belong to user

```
Status: 401 Unauthorized
```

Resource found
```
Status: 200 OK
```

```
{
    "class": [
        "project",
        "collection"
    ],
    "properties": {
        "currentPage": 0,
        "pageSize": 10,
        "collectionSize": 3
    },
    "entities": [
        {
            "rel": [
                "localhost:8080/rels/project"
            ],
            "class": [
                "project"
            ],
            "properties": {
                "name": "projeto1",
                "description": "description1",
                "initial_state_name": "state1",
                "owner_username": "user1"
            },
            "links": [
                {
                    "rel": [
                        "self"
                    ],
                    "href": "localhost:8080/projects/projeto1"
                }
            ]
        },
        {
            "rel": [
                "localhost:8080/rels/project"
            ],
            "class": [
                "project"
            ],
            "properties": {
                "name": "projeto2",
                "description": "description2",
                "initial_state_name": "state2",
                "owner_username": "user2"
            },
            "links": [
                {
                    "rel": [
                        "self"
                    ],
                    "href": "localhost:8080/projects/projeto2"
                }
            ]
        },
        {
            "rel": [
                "localhost:8080/rels/project"
            ],
            "class": [
                "project"
            ],
            "properties": {
                "name": "projeto3",
                "description": "description3",
                "initial_state_name": "state3",
                "owner_username": "user3"
            },
            "links": [
                {
                    "rel": [
                        "self"
                    ],
                    "href": "localhost:8080/projects/projeto3"
                }
            ]
        }
    ],
    "links": [
        {
            "rel": [
                "self"
            ],
            "href": "localhost:8080/projects?page=0"
        }
    ],
    "actions": [
        {
            "name": "create-project",
            "href": "localhost:8080/projects",
            "title": "Create Project",
            "method": "POST",
            "type": "application/x-www-form-urlencoded",
            "fields": [
                {
                    "name": "projectName",
                    "type": "text"
                },
                {
                    "name": "description",
                    "type": "text"
                },
                {
                    "name": "initialState",
                    "type": "text"
                }
            ]
        }
    ]
}
```

## GET /projects/{project-name} 

Shows the project details

### Parameters

| Name          | Type          |In         | Descriptions                      |
|:------------- |:------------- |:--------- |:--------------------------------- |
| project-name  | string        |path       |The project's name                 |  

### Response example

Resource not found
```
Status: 404 Not Found
```

Resource found
```
Status: 200 OK
```

```
{
    "class": [
        "Project"
    ],
    "properties": {
        "name": "projeto1",
        "description": "description1",
        "initial_state_name": "state1",
        "owner_username": "user1"
    },
    "entities": [
        {
            "rel": [
                "owner"
            ],
            "class": [
                "owner"
            ]
        }
    ],
    "links": [
        {
            "rel": [
                "self"
            ],
            "href": "localhost:8080/projects/projeto1"
        },
        {
            "rel": [
                "issues"
            ],
            "href": "localhost:8080/projects/projeto1/issues"
        },
        {
            "rel": [
                "labels"
            ],
            "href": "localhost:8080/projects/projeto1/labels"
        }
    ],
    "actions": [
        {
            "name": "create-issue",
            "href": "localhost:8080/projects/projeto1/issues",
            "title": "Create Issue",
            "method": "POST",
            "type": "application/x-www-form-urlencoded",
            "fields": [
                {
                    "name": "projectName",
                    "type": "hidden",
                    "value": "projeto1"
                },
                {
                    "name": "issueName",
                    "type": "text"
                },
                {
                    "name": "description",
                    "type": "text"
                },
                {
                    "name": "labels",
                    "type": "text"
                }
            ]
        },
        {
            "name": "create-label",
            "href": "localhost:8080/projects/projeto1/labels",
            "title": "Create Label",
            "method": "POST",
            "type": "application/x-www-form-urlencoded",
            "fields": [
                {
                    "name": "projectName",
                    "type": "hidden",
                    "value": "projeto1"
                },
                {
                    "name": "labelName",
                    "type": "text"
                }
            ]
        },
        {
            "name": "create-state",
            "href": "localhost:8080/projects/projeto1/states",
            "title": "Create State",
            "method": "POST",
            "type": "application/x-www-form-urlencoded",
            "fields": [
                {
                    "name": "projectName",
                    "type": "hidden",
                    "value": "projeto1"
                },
                {
                    "name": "stateName",
                    "type": "text"
                }
            ]
        },
        {
            "name": "create-state-transition",
            "href": "localhost:8080/projects/projeto1/state",
            "title": "Create State Transition",
            "method": "POST",
            "type": "application/x-www-form-urlencoded",
            "fields": [
                {
                    "name": "projectName",
                    "type": "hidden",
                    "value": "projeto1"
                },
                {
                    "name": "fromState",
                    "type": "text"
                },
                {
                    "name": "toState",
                    "type": "text"
                }
            ]
        }
    ]
}
```

## GET /project/{project-name}/labels

Shows the available labels for the given project

### Parameters
| Name          | Type          |In         | Descriptions                      |
|:------------- |:------------- |:--------- |:--------------------------------- |
| project-name  | string        |path       |The project's name                 |  
| page          | integer       |query      |Paging number (optional)           | 
| size          | integer       |query      |Page size (optional)               |
| name          | string        |path       |The project's name                 |


### Response example

Resource not found
```
Status: 404 Not Found
```
Resource found
```
Status: 200 OK
```
Payload:
```
{
    "class": [
        "label",
        "collection"
    ],
    "properties": {
        "currentPage": 0,
        "pageSize": 10,
        "collectionSize": 2
    },
    "entities": [
        {
            "rel": [
                "localhost:8080/rels/labels"
            ],
            "class": [
                "label"
            ],
            "properties": {
                "name": "label1",
                "project_name": "projeto1"
            },
            "links": [
                {
                    "rel": [
                        "self"
                    ],
                    "href": "localhost:8080/projects/projeto1/labels/label1"
                }
            ]
        },
        {
            "rel": [
                "localhost:8080/rels/labels"
            ],
            "class": [
                "label"
            ],
            "properties": {
                "name": "label12",
                "project_name": "projeto1"
            },
            "links": [
                {
                    "rel": [
                        "self"
                    ],
                    "href": "localhost:8080/projects/projeto1/labels/label12"
                }
            ]
        }
    ],
    "links": [
        {
            "rel": [
                "self"
            ],
            "href": "localhost:8080/projects/projeto1/labels?page=0"
        }
    ],
    "actions": [
        {
            "name": "add-label",
            "href": "localhost:8080/projects/projeto1/labels",
            "title": "Add Label",
            "method": "POST",
            "type": "application/x-www-form-urlencoded",
            "fields": [
                {
                    "name": "projectName",
                    "type": "hidden",
                    "value": "projeto1"
                },
                {
                    "name": "labelName",
                    "type": "text"
                }
            ]
        }
    ]
}
```

## GET /projects/{project-name}/issues

Shows the available issues for the given project

### Parameters
| Name          | Type          |In         | Descriptions                      |
|:------------- |:------------- |:--------- |:--------------------------------- |
| project-name  | string        |path       |The project's name                 |  
| page          | integer       |query      |Paging number (optional)           | 
| size          | integer       |query      |Page size (optional)               |
| name          | string        |path       |The project's name                 |


### Response example

Resource not found
```
Status: 404 Not Found
```
Resource found
```
Status: 200 OK
```
Payload:
```
{
    "class": [
        "Issue",
        "collection"
    ],
    "properties": {
        "currentPage": 0,
        "pageSize": 10,
        "collectionSize": 1
    },
    "entities": [
        {
            "rel": [
                "Issue"
            ],
            "class": [
                "Issue"
            ],
            "properties": {
                "id": 1,
                "name": "issue1",
                "description": "description1",
                "creation_date": 1619108961819,
                "state_name": "state12",
                "project_name": "projeto1",
                "from_username": "user1"
            },
            "links": [
                {
                    "rel": [
                        "self"
                    ],
                    "href": "localhost:8080/projects/projeto1/issues/issue1"
                }
            ]
        }
    ],
    "links": [
        {
            "rel": [
                "self"
            ],
            "href": "localhost:8080/projects/projeto1/issues?page=0"
        }
    ],
    "actions": [
        {
            "name": "add-issue",
            "href": "localhost:8080/projects/projeto1/issues",
            "title": "Add Issue",
            "method": "POST",
            "type": "application/x-www-form-urlencoded",
            "fields": [
                {
                    "name": "projectName",
                    "type": "hidden",
                    "value": "projeto1"
                },
                {
                    "name": "name",
                    "type": "text"
                },
                {
                    "name": "description",
                    "type": "text"
                }
            ]
        }
    ]
}
```

## GET /projects/{project-name}/issues/{issue-id} 

Shows the details for a given issue

### Parameters
| Name          | Type          |In         | Descriptions                      |
|:------------- |:------------- |:--------- |:--------------------------------- |
| project-name  | string        |path       |The project's name                 |  
| issue-id      | integer       |path       |The issue's id                     |


### Response example

Resource not found
```
Status: 404 Not Found
```
Resource found
```
Status: 200 OK
```
Payload:
```
{
    "class": [
        "Issue"
    ],
    "properties": {
        "id": 1,
        "name": "issue1",
        "description": "description1",
        "creation_date": 1619108961819,
        "state_name": "state12",
        "project_name": "projeto1",
        "from_username": "user1"
    },
    "links": [
        {
            "rel": [
                "self"
            ],
            "href": "localhost:8080/projects/issue1/issues/1"
        },
        {
            "rel": [
                "comments"
            ],
            "href": "localhost:8080/projects/issue1/issues/1/comments"
        }
    ],
    "actions": [
        {
            "name": "add-comment",
            "href": "localhost:8080/projects/issue1/issues/1/comments",
            "title": "Add Comment",
            "method": "POST",
            "type": "application/x-www-form-urlencoded",
            "fields": [
                {
                    "name": "issueID",
                    "type": "hidden",
                    "value": "1"
                },
                {
                    "name": "text",
                    "type": "text"
                }
            ]
        },
         {
            "name": "remove-issue",
            "href": "localhost:8080/projects/issue1/issues/{issue-id}",
            "title": "Remove Issue",
            "method": "DELETE",
            "type": "application/x-www-form-urlencoded"
        },
    ]
}
```

## GET /projects/{project-name}/issues/{issue-id}/comments

Shows the the comments for a given issue

### Parameters
| Name          | Type          |In         | Descriptions                      |
|:------------- |:------------- |:--------- |:--------------------------------- |
| page          | integer       |query      |Paging number (optional)           | 
| size          | integer       |query      |Page size (optional)               |
| project-name  | string        |path       |The project's name                 |  
| issue-id      | integer       |path       |The issue's id                     |


### Response example

Resource not found
```
Status: 404 Not Found
```
Resource found
```
Status: 200 OK
```
Payload:
```
{
    "class": [
        "comment",
        "collection"
    ],
    "properties": {
        "currentPage": 0,
        "pageSize": 10,
        "collectionSize": 2
    },
    "entities": [
        {
            "rel": [
                "localhost:8080/rels/comment"
            ],
            "class": [
                "comment"
            ],
            "properties": {
                "id": 3,
                "date": 1619114083080,
                "text": "comment1",
                "issue_id": 2
            },
            "links": [
                {
                    "rel": [
                        "self"
                    ],
                    "href": "localhost:8080/projects/projeto2/issues/2/comments/3"
                }
            ]
        },
        {
            "rel": [
                "localhost:8080/rels/comment"
            ],
            "class": [
                "comment"
            ],
            "properties": {
                "id": 7,
                "date": 1619115343302,
                "text": "test",
                "issue_id": 2
            },
            "links": [
                {
                    "rel": [
                        "self"
                    ],
                    "href": "localhost:8080/projects/projeto2/issues/2/comments/7"
                }
            ]
        }
    ],
    "links": [
        {
            "rel": [
                "self"
            ],
            "href": "localhost:8080/projects/projeto2/issues/2/comments?page=0"
        }
    ],
    "actions": [
        {
            "name": "add-comment",
            "href": "localhost:8080/projects/projeto2/issues/2/comments",
            "title": "Add Comment",
            "method": "POST",
            "type": "application/x-www-form-urlencoded",
            "fields": [
                {
                    "name": "projectName",
                    "type": "hidden",
                    "value": "projeto2"
                },
                {
                    "name": "issueId",
                    "type": "hidden",
                    "value": "2"
                },
                {
                    "name": "text", 
                    "type": "text"
                }
            ]
        },
        {
            "name": "remove-comment",
            "href": "localhost:8080/projects/projeto2/issues/2/comments/{commentId}",
            "title": "Remove Comment",
            "method": "DELETE",
            "type": "application/x-www-form-urlencoded",
            "fields": [
                {
                    "name": "projectName",
                    "type": "hidden",
                    "value": "projeto2"
                },
                {
                    "name": "issueId",
                    "type": "hidden",
                    "value": "2"
                },
                {
                    "name": "commentId",
                    "type": "text"
                }
            ]
        }
    ]
}
```



## GET /projects/{project-name}/issues/{issue-id}/labels 

Shows the the labels for a given issue

### Parameters
| Name          | Type          |In         | Descriptions                      |
|:------------- |:------------- |:--------- |:--------------------------------- |
| page          | integer       |query      |Paging number (optional)           | 
| size          | integer       |query      |Page size (optional)               |
| project-name  | string        |path       |The project's name                 |  
| issue-id      | integer       |path       |The issue's id                     |


### Response example

Resource not found
```
Status: 404 Not Found
```
Resource found
```
Status: 200 OK
```
Payload:
```
{
    "class": [
        "label",
        "collection"
    ],
    "properties": {
        "currentPage": 0,
        "pageSize": 10,
        "collectionSize": 2
    },
    "entities": [
        {
            "rel": [
                "label"
            ],
            "class": [
                "label"
            ],
            "properties": {
                "name": "label1",
                "project_name": "projeto1",
                "issue_id": 1
            }
        },
        {
            "rel": [
                "label"
            ],
            "class": [
                "label"
            ],
            "properties": {
                "name": "label12",
                "project_name": "projeto1",
                "issue_id": 1
            }
        }
    ],
    "links": [
        {
            "rel": [
                "self"
            ],
            "href": "localhost:8080/projects/projeto1/issues/1/labels?page=0"
        }
    ],
    "actions": [
        {
            "name": "add-label-to-issue",
            "href": "localhost:8080/projects/projeto1/issues/1/labels",
            "title": "Add Label To Issue",
            "method": "POST",
            "type": "application/x-www-form-urlencoded",
            "fields": [
                {
                    "name": "projectName",
                    "type": "hidden",
                    "value": "projeto1"
                },
                {
                    "name": "issueId",
                    "type": "hidden",
                    "value": "1"
                },
                {
                    "name": "label",
                    "type": "text"
                }
            ]
        },
        {
            "name": "remove-label-from-issue",
            "hrefTemplate": "localhost:8080/projects/projeto1/issues/1/labels/{labelId}",
            "title": "Remove Label From Issue",
            "method": "DELETE",
            "type": "application/x-www-form-urlencoded"
        }
    ]
}
```

## POST /projects 

Creates a new project

### Parameters

| Name          | Type          |In         | Descriptions                      |
|:------------- |:------------- |:--------- |:--------------------------------- |
| projectName   | string        |body       |The desired project name           | 
| description   | string        |body       |The project's description          | 
| initialState  | string        |body       |The project's initial state        | 

### Response example

User not logged in
```
Status: 401 Unauthorized
```

Resource created
```
Status: 200 OK
```

Wrong / missing parameters
```
Status: 400 Bad Request
```

## POST /projects/{project-name}/issues/

Creates a new issue

### Parameters

| Name          | Type          |In         | Descriptions                      |
|:------------- |:------------- |:--------- |:--------------------------------- |
| project-name  | string        |path       |The project's name                 |  
| name          | string        |body       |The issue's name                   | 
| description   | string        |body       |The issue's description            | 

### Response example

User not logged in or isn't a collaborator
```
Status: 401 Unauthorized
```

Resource created
```
Status: 200 OK
```

Wrong / missing parameters
```
Status: 400 Bad Request
```

## POST /projects/{project-name}/labels/

Adds a new allowed label to the project

### Parameters

| Name          | Type          |In         | Descriptions                      |
|:------------- |:------------- |:--------- |:--------------------------------- |
| project-name  | string        |path       |The project's name                 |  
| label         | array         |body       |The array of labels to add         | 

### Response example

User not logged in or isn't a collaborator
```
Status: 401 Unauthorized
```

Resource created
```
Status: 200 OK
```

Wrong / missing parameters
```
Status: 400 Bad Request
```

## POST /projects/{project-name}/issues/{issue-id}/labels

Add a label to the issue

### Parameters

| Name          | Type          |In         | Descriptions                      |
|:------------- |:------------- |:--------- |:--------------------------------- |
| project-name  | string        |path       |The project's name                 |  
| issue-id      | integer       |path       |The issue's id                     |
| label         | string        |body       |Label to add                       | 

### Response example

Label already exists / Isn't allowed on project
```
Status: 409 Conflict
```

User not logged in or isn't a collaborator
```
Status: 401 Unauthorized
```

Resource created
```
Status: 200 OK
```

Wrong / missing parameters
```
Status: 400 Bad Request
```

## POST /projects/{project-name}/issues/{issue-id}/comments

Add a new comment to the issue

### Parameters

| Name          | Type          |In         | Descriptions                      |
|:------------- |:------------- |:--------- |:--------------------------------- |
| project-name  | string        |path       |The project's name                 |  
| issue-id      | integer       |path       |The issue's id                     |
| text          | string        |body       |Text to post in the comment        | 

### Response example

User not logged in or isn't a collaborator
```
Status: 401 Unauthorized
```

Resource created
```
Status: 200 OK
```

Wrong / missing parameters
```
Status: 400 Bad Request
```

## POST /projects/{project-name}/issues/{issue-id}/state

Change an issue's state

### Parameters

| Name          | Type          |In         | Descriptions                      |
|:------------- |:------------- |:--------- |:--------------------------------- |
| project-name  | string        |path       |The project's name                 |  
| issue-id      | integer       |path       |The issue's id                     |
| newState      | string        |body       |State to change to                 | 

### Response example

User not logged in or isn't a collaborator
```
Status: 401 Unauthorized
```

Resource created
```
Status: 200 OK
```

Wrong / missing parameters / State transition not allowed 
```
Status: 400 Bad Request
```

## POST /projects/{project-name}/states/transitions

Add a state transition to the project

### Parameters

| Name          | Type          |In         | Descriptions                      |
|:------------- |:------------- |:--------- |:--------------------------------- |
| project-name  | string        |path       |The project's name                 |  
| previousState | string        |body       |State to change to                 | 
| nextState     | string        |body       |State to change from               | 

### Response example

User not logged in or isn't a collaborator
```
Status: 401 Unauthorized
```

Resource created
```
Status: 200 OK
```

Wrong or missing parameters / States not allowed in project
```
Status: 400 Bad Request
```

## POST /projects/{project-name}/collaborators

Adds a collaborator to the project

### Parameters

| Name          | Type          |In         | Descriptions                      |
|:------------- |:------------- |:--------- |:--------------------------------- |
| project-name  | string        |path       |The project's name                 |  
| username      | string        |body       |Collaborator's username            | 

### Response example

User not logged in or isn't the project owner
```
Status: 401 Unauthorized
```

Resource created
```
Status: 200 OK
```

Wrong or missing parameters 
```
Status: 400 Bad Request
```

## DELETE /projects/{project-name}/issues/{issue-id}/comments/{comment-id}

Deletes a comment

### Parameters

| Name          | Type          |In         | Descriptions                      |
|:------------- |:------------- |:--------- |:--------------------------------- |
| project-name  | string        |path       |The project's name                 |  
| issue-id      | integer       |path       |The issue's id                     |
| comment-id    | integer       |path       |The comment's id                   | 

### Response example

User not logged in or isn't the comment's owner
```
Status: 401 Unauthorized
```

Resource deleted
```
Status: 200 OK
```

## DELETE /projects/{project-name}/issues/{issue-id}

Deletes an issue

### Parameters

| Name          | Type          |In         | Descriptions                      |
|:------------- |:------------- |:--------- |:--------------------------------- |
| project-name  | string        |path       |The project's name                 |  
| issue-id      | integer       |path       |The issue's id                     |

### Response example

User not logged in or isn't the issue's owner
```
Status: 401 Unauthorized
```

Resource deleted
```
Status: 200 OK
```

## DELETE /projects/{project-name}/labels/{label-name}

Deletes an allowed label from project

### Parameters

| Name          | Type          |In         | Descriptions                      |
|:------------- |:------------- |:--------- |:--------------------------------- |
| project-name  | string        |path       |The project's name                 |  
| label-name    | string        |path       |The label's name                   |

### Response example

User not logged in or doesn't have permissions to project
```
Status: 401 Unauthorized
```

Resource deleted
```
Status: 200 OK
```

## DELETE /projects/{project-name}/issues/{issue-id}/labels/{label-name}

Deletes a label from an issue

### Parameters

| Name          | Type          |In         | Descriptions                      |
|:------------- |:------------- |:--------- |:--------------------------------- |
| project-name  | string        |path       |The project's name                 |  
| issue-id      | integer       |path       |The issue's id                     |  
| label-name    | string        |path       |The label's name                   |

### Response example

User not logged in or doesn't have permissions to issue
```
Status: 401 Unauthorized
```

Resource deleted
```
Status: 200 OK
```

## DELETE /projects/{project-name}/collaborators/{username}

Deletes a collaborator from a project

### Parameters

| Name          | Type          |In         | Descriptions                      |
|:------------- |:------------- |:--------- |:--------------------------------- |
| project-name  | string        |path       |The project's name                 |  
| username      | string        |path       |The user to delete                 |

### Response example

User not logged in or doesn't have permissions to the project
```
Status: 401 Unauthorized
```

Resource deleted
```
Status: 200 OK
```

## DELETE /projects/{project-name}

Deletes a project

### Parameters

| Name          | Type          |In         | Descriptions                      |
|:------------- |:------------- |:--------- |:--------------------------------- |
| project-name  | string        |path       |The project's name                 |  

### Response example

User not logged in or doesn't have permissions to the project
```
Status: 401 Unauthorized
```

Resource deleted
```
Status: 200 OK
```

## DELETE /projects/{project-name}/states/transitions

Deletes a state transition

### Parameters

| Name          | Type          |In         | Descriptions                      |
|:------------- |:------------- |:--------- |:--------------------------------- |
| project-name  | string        |path       |The project's name                 |  
| previousState | string        |query      |Previous state name                | 
| nextState     | string        |query      |Next state Name                    | 

### Response example

User not logged in or doesn't have permissions to the project
```
Status: 401 Unauthorized
```

Resource deleted
```
Status: 200 OK
```
