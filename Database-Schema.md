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


<img width="1049" alt="Screen Shot 2022-03-05 at 6 35 18 PM" src="https://user-images.githubusercontent.com/45487472/156904312-e2a30bba-d932-4636-ad3f-f6623198a6f7.png">





