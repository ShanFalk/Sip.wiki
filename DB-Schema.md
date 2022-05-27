
![yelp-db-diagram](https://user-images.githubusercontent.com/99137811/170740486-8559b0e0-de9f-4cf4-8213-0c3a687f4219.jpeg)

##  `users`

| column name | data type | details |
| ------- | --- | --- |
| id | integer | not null, primary key |
| userName | string | not null, min 4 chars|
| email | string | not null, unique, is an email |
| hashedPassword | string | not null, BINARY, min 6 chars |
| created_at | date | not null |
| updated_at | date | not null |

* index on `email, unique: true`

