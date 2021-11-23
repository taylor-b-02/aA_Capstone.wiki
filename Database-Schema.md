### [Schema on dbdiagram.io](https://dbdiagram.io/d/616eff896239e14647782a82)
#### Note: When I'm further along in this project and my schema is more set in stone I plan on including a markdown table version of the DB schema as well

## Users
| Column Name     | Data Type |
|-----------------|-----------|
| id              | int       |
| email           | varchar   |
| username        | varchar   |
| hashed_password | varbinary |
| created_at      | datetime  |
| updated_at      | datetime  |
## Servers
| Column Name  | Data Type   |
|--------------|-------------|
| id           | int         |
| owner_id     | int         |
| name         | varchar(50) |
| server_image | varchar     |
| created_at   | datetime    |
| updated_at   | datetime    |
## Channels
| Column Name  | Data Type   |
|--------------|-------------|
| id           | int         |
| owner_id     | int         |
| name         | varchar(50) |
| server_image | varchar     |
| created_at   | datetime    |
| updated_at   | datetime    |
## Messages
| Column Name | Data Type     |
|-------------|---------------|
| id          | int           |
| user_id     | int           |
| channel_id  | int           |
| message     | varchar(2000) |
| created_at  | datetime      |
| updated_at  | datetime      |
## Friends
| Column Name | Data Type |
|-------------|-----------|
| userId1     | int       |
| userId1     | int       |
| created_at  | datetime  |