
![drawSQL-export-2022-05-10_12_09](https://user-images.githubusercontent.com/93681006/167674052-7c6a4a88-bb7b-4263-af97-d1d5d830b939.png)


## Users Table
| Column          | DataType | Details     |
|-----------------|----------|-------------|
| SerialId        | Int      | Pk Not Null |
| username        | Varchar  | Not Null    |
| email           | Varchar  | Not Null    |
| hashed_password | Varchar  | Not Null    |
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