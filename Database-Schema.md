
![drawSQL-export-2022-05-10_13_30](https://user-images.githubusercontent.com/93681006/167688013-68271c2d-abad-49ac-b49f-4ea75447c924.png)


## Users Table
| Column          | DataType | Details     |
|-----------------|----------|-------------|
| SerialId        | Int      | Pk Not Null |
| username        | Varchar  | Not Null    |
| email           | Varchar  | Not Null    |
| hashed_password | Varchar  | Not Null    |
| full_name       | Varchar  | Not Null    |           
| description     | Text     |             |
| image-url       | Varchar  |             |


## Posts Table
| Column     | DataType  | Details     |
|------------|-----------|-------------|
| SerialId   | Int       | Pk Not Null |
| media_url  | Varchar   | Not Null    |
| summary    | Text      | Not Null    |
| created_at | TimeStamp | Not Null    |
| updated_at | Timestamp | Not Null    |
| user_id H  | Int       | Not Null Fk |


## Comments Table
| Column      | DataType | Details     |
|-------------|----------|-------------|
| SerialId    | Int      | Pk Not Null |
| description | Varchar  | Not Null    |
| user_id     | Int      | Not Null Fk |
| post_id     | Int      | Not Null Fk |


## Likes Table
| Column  | DataType | Details     |
|---------|----------|-------------|
| user_id | Int      | Not Null Fk |
| post_id | Int      | Not Null Fk |