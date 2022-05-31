
![yelp-db-diagram](https://user-images.githubusercontent.com/99137811/170740486-8559b0e0-de9f-4cf4-8213-0c3a687f4219.jpeg)

##  `users`

| column name | data type | details |
| ------- | --- | --- |
| id | integer | not null, primary key |
| userName | string | not null, max 30 chars, unique, is not an email |
| email | string | not null, unique, is an email |
| hashedPassword | string | not null, BINARY |
| created_at | date | not null |
| updated_at | date | not null |

##  `reviews`

| column name | data type | details |
| ------- | --- | --- |
| id | integer | not null, primary key |
| userId | integer | not null, foreign key|
| businessId | integer | not null, foreign key |
| rating | integer | not null, min is 1, max is 5 |
| answer | text | not null |
| created_at | date | not null |
| updated_at | date | not null |

##  `businesses`

| column name | data type | details |
| ------- | --- | --- |
| id | integer | not null, primary key |
| ownerId | integer | not null, foreign key |
| title | string | not null,  max 256 chars |
| description | text | not null |
| address | string | not null,  max 256 chars |
| city | string | not null,  max 256 chars |
| state | string | not null,  max 256 chars |
| zipCode | string | not null,  max 50 chars |
| imageUrl | string | not null, max 256 chars |
| lat | decimal | not null |
| lng | decimal | not null |
| created_at | date | not null |
| updated_at | date | not null |

