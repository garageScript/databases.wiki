# Introduction
APIs you need
## POST `/signup`
Sign up user
### Request body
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
  status: 'success' // Idea - maybe a JWT Token?
}
```
#### Error
```
{
  error: {
    message: 'Username is too shart'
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
    message: 'Username is too shart'
  }
}
```

## POST `/logout`
Logout user
### Request Body
```
base64 encoded JSON string
{
  userId: '1'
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
    message: 'failed to logout'
  }
}
```

## POST `/databases`
Create databases
### Request Body
```
base64 encoded JSON string
{
  databaseName: 'c0d3',
  databaseType: 'postgres',
  userId: '1',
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

## GET `/databases/directory`
Get all databases
### Request Body
```
base64 encoded JSON string
{
  userId: '1'
}
```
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


