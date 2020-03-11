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