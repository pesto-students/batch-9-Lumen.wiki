This page contains the architecture used for building the Lumen( An blogging application).

Database Design:

### Models: Users, Posts, Comments.

### User Model
```
{
name: {type: String},
email: {type: String, unique: true},
password: {type: String},
username: {type: String, unique: true}
}
```

### Posts Model
```
{
userId: {type: ObjectId, ref: userModel},
title: {type:String},
content: {type: String},
likes:[userArray],
private: boolean
}
```