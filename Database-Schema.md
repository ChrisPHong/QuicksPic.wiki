Application using Flask
![image](https://user-images.githubusercontent.com/98856057/177420300-964b69cd-5f2b-4b70-9d73-4e8ba6c92fc3.png)


### `users`

| column name | data type | details |
| ------- | --- | --- |
| id | integer | not null, primary key |
| username| string | not null |
| email | string | not null, unique |
| hashed_password | string | not null, BINARY |

### `followers_join`
| column name | data type | details |
| ------- | --- | --- |
| follower_Id | integer | not null, fk |
| followed_id | integer | not null, fk |

* `follower_id` references `users` table
* `followed_id` references `users` table

### `Photos`
| column name | data type | details |
| ------- | --- | --- |
| id | integer | not null, primary key |
| userId | integer | not null, fk |
| caption | varchar | not null |
| createdAt | DateTime | not null |
| updatedAt | DateTime | not null |

* `userId` references `users` table

### `photo_likes_join`
| column name | data type | details |
| ------- | --- | --- |
| photo_Id | integer | not null, fk |
| user_id | integer | not null, fk |

* `photo_id` references `Photos` table
* `user_id` references `users` table

### `comment_likes_join`
| column name | data type | details |
| ------- | --- | --- |
| comment_Id | integer | not null, fk |
| user_id | integer | not null, fk |

* `comment_id` references `Comments` table
* `user_id` references `users` table
### `Comments`

| column name | data type | details |
| ------- | --- | --- |
| id | integer | not null, primary key |
| user_id | integer | not null, fk |
| photo_id | integer | not null, fk |
| comments | string | not null |
| createdAt | DateTime | not null |
| updatedAt | DateTime | not null |

* `user_id` references `users` table
* `photo_id` references `Photos` table