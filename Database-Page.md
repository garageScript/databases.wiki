# Database

## Postgres
### User Table 
![database1](https://user-images.githubusercontent.com/29881336/76583314-1f3a2e00-6496-11ea-8f74-5ae853137617.PNG)

The user table will contain the `id`, `username`, `email`, `databaseId` and `emailToken` of the user. 

### Database Table
![database3](https://user-images.githubusercontent.com/29881336/76583322-22cdb500-6496-11ea-9cda-eda9d60e7628.PNG)

The database table will contain a `name`and the `password` to get access to that database. 

### Database Type Table
![database2](https://user-images.githubusercontent.com/29881336/76583317-2103f180-6496-11ea-9c09-8cf95e4b6ef6.PNG)

Database type will be linked with the user table and will help us prevent duplicates. The database type table will only require a `name` and unique id. 
