This page contains the architecture used for building the Lumen( An blogging application).

Database Design:

## Models: Users, Posts, Comments.

### User Model
```
{
name: {type: String},
email: {type: String, unique: true},
password: {type: String},
username: {type: String, unique: true}
}
```

### Blogs Model
```
{
userId: {type: ObjectId, ref: userModel},
title: {type:String},
content: [
     {
     _id,
     type,
     content
   }
   ],
likes:[userArray],
private: boolean,
}
```

## Api Designs
### 1.Users APi: `/user/`

a. POST /signin : Login user
   ```
     Request: Content-type: application/json
   body:{
          email: string,
          password: string,
        }
    Response: Content-type: application/json
    body: {token: "tokenString"}
   ```
b.POST /signup : Create new user
```
Request: Content-type: application/json
 body:{
          email: string,
          password: string,
          name: string,
        }
Response: Content-type: application/json
    body: {token: "tokenString"}
```
### 2. Blogs API: /posts
a. PUT /
``````
Request: Content-type: application/json
          Header: Authentication: [token] 
 body:{
         title: String,
         content: String
        } 
Response: Content-type: application/json
    body: {status: boolean}
```
```
