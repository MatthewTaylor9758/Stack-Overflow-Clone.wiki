# Users

| Column Name | Data Type | Details |
| ----------- | --------- | ------- |
| id | integer |not null, primary key, unique, indexed |
| email | string | not null, unique |
| username | string | not null, unique |
| password | string | not null |
| token | string | not null, unique, indexed |
| createdAt | datetime | not null |
| updatedAt | datetime | not null |

# Questions

| Column Name | Data Type | Details |
| ----------- | --------- | ------- |
| id | integer | not null, unique, indexed, primary key |
| userId | string | not null |
| content | string | not null |
| score | integer | not null | 
| createdAt | datetime | not null |
| updatedAt | datetime | not null |

# Answers

| Column Name | Data Type | Details |
| ----------- | --------- | ------- |
| id | integer | not null, primary key, indexed, unique |
| userId | string | not null, unique |
| questionId | integer | not null |
| content | string | not null |
| score | integer | not null |
| createdAt | datetime | not null |
| updatedAt | datetime | not null |

# Votes

| Column Name | Data Type | Details |
| ----------- | --------- | ------- |
| id | integer | not null, unique, primary key, indexed |
| userId | string | not null, unique |
| type | string | not null |
| questionId | integer | n/a |
| answerId | integer | n/a |
| direction | integer | not null |
| createdAt | datetime | not null |
| updatedAt | datetime | not null | 
