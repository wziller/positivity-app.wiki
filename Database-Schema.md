# Overview

[[https://github.com/wziller/positivity-app/blob/main/Positivity_App%20Schema.png]]

## Database Schema

 ## `users`

| column name        | data type | details                   |
|--------------------|-----------|---------------------------|
| id                 | integer   | primary key, increment    |
| firstName          | varchar   | not null                  |
| lastName           | varchar   | not null                  |
| username           | varchar   | not null, unique          |
| email              | varchar   | not null, unique          |
| hashedPassword     | varchar   | not null                  |
| avatar             | varchar   |                           |


 ## `affirmations`

| column name        | data type | details                   |
|--------------------|-----------|---------------------------|
| id                 | integer   | primary key, increment    |
| body               | varchar   | not null                  |
| imageUrl           | varchar   |                           |
| viewed             | boolean   | not null                  |
| userId             | integer   | not null                  |
| createdAt          | timestamp |                           |
| updatedAt          | timestamp |                           |
* `userId` references `users` table


