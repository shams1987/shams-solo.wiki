## users

| column | data type | details |
| -------|-----------|-------- |
|id |integer|not null, primary key|
| userName | string(20)| not null, unique|
|  email | string(50) | not null, unique|
|  hashedPassword | string(50) | not null|
| createdAt | datetime | not null |
| updatedAt | datetime | not null |

## answers

| column | data type | details |
| -------|-----------|-------- |
|id |integer|not null, primary key|
|  userId |integer | not null |
| questionId |integer | not null |
| answer |text | not null|
| createdAt | datetime | not null |
| updatedAt | datetime | not null |

## questions

| column | data type | details |
| -------|-----------|-------- |
|id | integer |not null, primary key|
|  userId |integer | not null |
|  title | string(50) | not null|
| imageUrl |text | not null|
| description |text | not null|
| createdAt | datetime | not null |
| updatedAt | datetime | not null |




<img width="758" alt="Screen Shot 2022-03-05 at 6 43 23 PM" src="https://user-images.githubusercontent.com/45487472/156904515-4c66826a-8d4c-454e-8955-e25b55cb1d1a.png">




