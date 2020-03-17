# Introduction
APIs you need
## POST `/signup`
Sign up user
### Request body
```
base64 encoded JSON string 
{
  username: 'username',
  password: 'password',
  email: 'c0de@gmail.com'
}
```
### Response
#### Success
```
{
  status: 'success' 
}
```
#### Error
```
{
  error: {
    message: 'failed to sign up'
  }
}
```

## POST `/login`
Used to log user in.
### Request Body
```
base64 encoded JSON string
{
  username: 'username',
  password: 'password'
}
```
### Response
#### Success
```
{
  status: 'success'
}
```
#### Error
```
{
  error: {
    message: 'Username is too short'
  }
}
```

## POST `/validate`
### Request Body
```
base64 encoded JSON string
{
  username: 'username',
  password: 'password'
}
```
### Response
#### Success
```
{
  status: 'success'
}
```
#### Error
```
{
  error: {
    message: 'Username is too short'
  }
}
```

## GET `/logout`
Logout user
### Response
#### Success
```
{
  status: 'success' 
}
```
#### Error
```
{
  error: {
    message: 'failed to logout'
  }
}
```

## POST `/databases`
Create a database for the currently logged in user
### Request Body
```
base64 encoded JSON string
{
  databaseName: 'c0d3',
  databaseType: 'postgres',
}
```
### Response
#### Success
```
{
  status: 'success' 
}
```
#### Error
```
{
  error: {
    message: 'failed to create database'
  }
}
```

## DELETE `/databases/:id`
Delete database
### Request Body
```
base64 encoded JSON string
{
  databaseName: 'c0d3',
  databaseType: 'postgres',
}
```
### Response
#### Success
```
{
  status: 'success' 
}
```
#### Error
```
{
  error: {
    message: 'database failed to delete'
  }
}
```

## PATCH `/databases/:id`
Edit database info
### Request Body
```
base64 encoded JSON string
{
  databaseName: 'c0d3',
  databaseType: 'postgres',
}
```
### Response
#### Success
```
{
  status: 'success' 
}
```
#### Error
```
{
  error: {
    message: 'database failed to delete'
  }
}
```

## GET `/databases`
Get all databases for the currently logged in user.
### Response
#### Success
```
{
  data: [{postgres: {...}}, {mongoDB: {...}}] 
}
```
#### Error
```
{
  error: {
    message: 'failed to get databases'
  }
}
```

## POST `/databases/setup`
.
### Request body
```
{
  password: 'c0d3r'
}
```
### Response
#### Success
```
{
  status: 'success'
}
```
#### Error
```
{
  error: {
    message: 'database setup failed'
  }
}
```

## GET `/confirm`
Check if email has been confirmed
### Response
#### Success
```
{
  status: 'success'
}
```
#### Error
```
{
  error: {
    message: 'email was not confirmed'
  }
}
```

## POST `/confirm`
Resend if email has expired or not been sent
### Request body
```
  email: 'jacobjo@gmail.com'
```
### Response
#### Success
```
{
  status: 'success'
}
```
#### Error
```
{
  error: {
    message: 'email was not sent'
  }
}
```

