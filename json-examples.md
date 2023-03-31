User 
```json
 {
    "firstName": "John",
    "lastName": "Doe",
    "email": "johndoe1@example.com",
    "phone": "12345262789",
    "role": "administrator",
    "blockedAt": null,
    "isBlocked": false,
    "password": "211232132"
  }
```

Post
```json
{
     "title": "Conference 4",
    "content": "Lorem ipsum dolor 1sit amet",
    "status": "approved",
    "event": "conference",
    "format": "offline",
    "created_by": 9,
    "approved_by": 9
    }

```

GradePost
```json
{   
    "id": {
        "postId": 4,
        "userId": 9
},
    "gradeValue": 4  
    }
```

Comment 
```json
{
    "message": "Comment 1 on post 1",
    "creationDate": null,
    "lastModifiedDate": null,
    "deletedDate": null,
    "parentComment": {
        "commentId" : 1
    },
    "createdBy": {
        "userId": 7
    },
    "post": {
        "postId": 2
    } 
}
```