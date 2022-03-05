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
|  title | string(50) | not null|
| imageUrl |text | not null|
| description |text | not null|
| createdAt | datetime | not null |
| updatedAt | datetime | not null |


<img width="736" alt="Screen Shot 2022-03-05 at 2 17 21 PM" src="https://user-images.githubusercontent.com/45487472/156899578-8b5c03c7-cc39-4f7b-942a-177aeddce8f7.png">




