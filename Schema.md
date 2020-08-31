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

<ul>
<li>Users have many questions.</li>
<li>Users have many answers.</li>
<li>Users have many votes.</li>
</ul>

# Questions

| Column Name | Data Type | Details |
| ----------- | --------- | ------- |
| id | integer | not null, unique, indexed, primary key |
| userId | string | not null |
| content | string | not null |
| score | integer | not null | 
| createdAt | datetime | not null |
| updatedAt | datetime | not null |

<ul>
<li>Questions have one User.</li>
<li>Questions have many answers.</li>
<li>Questions have many votes.</li>
</ul>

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

<ul>
<li>Answers have one user.</li>
<li>Answers have one question.</li>
<li>Answers have many votes.</li>
</ul>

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

<ul>
<li>Votes have one user.</li>
<li>Votes have one question.</li>
<li>Votes have one answer.</li>
</ul>