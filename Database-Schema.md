Schema of PostgresQL database

## `users`

| column name | data type | details |
| - | - | - |
| id | integer | not null, primary key|
| userName | string(50) | not null|
| email | string(100) | not null, unique|
| hashedPassword | string.binary | not null|
| createdAt | timestamp | not null |
| updatedAt | timestamp | not null |

## `images` 

| column name | data type | details |
| - | - | - |
| id | integer | not null, primary key| 
| userId | integer | not null, foreign key|
| albumId | integer | not null, foreign key| 
| imageUrl | string | not null |
| content | text | |
| createdAt | timestamp | not null|
| updatedAt | timestamp | not null| 

* `userId` references `users` table
* `albumId` references `albums` table

## `comments`

| column name | data type | details |
| - | - | - |
| id | integer | not null, primary key|
| userId | integer | not null, foreign key|
| imageId | integer | not null, foreign key| 
| comment | text | not null |
| createdAt | timestamp | not null |
| updatedAt | timestamp | not null | 

* `userId` references `users` table
* `imageId` references `images` table

## `albums`

| column name | data type | details |
| - | - | - |
| id | integer | not null, primary key| 
| userId | integer | not null |
| title | string(50) | not null |
| createdAt | timestamp | not null |
| updatedAt | timestamp | not null |

* `userId` references `users` table

## `Database schema according to dbdiagrams.io`

[[https://github.com/TastySatang/AuthMe/blob/main/frontend/public/schema.png]]