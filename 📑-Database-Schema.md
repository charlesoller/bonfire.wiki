![](https://i.imgur.com/dRqUynN.png)

# Users

| Column Name | Data Type | Details |
| -------- | ------- | ------- |
| id | integer	| PK |
| username | varchar(40) | unique, not null |
| email | varchar(255)| unique, not null |
| password | varchar(255)| not null |
| role | varchar(225)| not null |

# ProfileImage

| Column Name | Data Type | Details |
| -------- | ------- | ------- |
| id | integer	| PK |
| url | varchar(40) | not null |
| user_id | integer | FK, not null |

# Server

| Column Name | Data Type | Details |
| -------- | ------- | ------- |
| id | integer	| PK |
| name | varchar(52) | not null |
| description | varchar(240) |  |
| owner_id | integer |  |

# ServerUser

| Column Name | Data Type | Details |
| -------- | ------- | ------- |
| id | integer | PK |
| user_id | integer | FK, not null |
| server_id | integer | FK, not null |

# Channel

| Column Name | Data Type | Details |
| -------- | ------- | ------- |
| id | integer | PK |
| name | varchar(52) | not null |
| server_id | integer | FK, not null |
| owner_id | integer | FK, not null |

# ChannelMessage

| Column Name | Data Type | Details |
| -------- | ------- | ------- |
| id | integer | PK |
| user_id | integer | FK, not null |
| channel_id | integer | FK, not null |
| text_field | varchar(240) |  |

# ChatRoomMessage

| Column Name | Data Type | Details |
| -------- | ------- | ------- |
| id | integer | PK |
| user_id | integer | FK, not null |
| chat_room_id | integer | FK, not null |
| text_field | varchar(240) |  |

# MessageImage

| Column Name | Data Type | Details |
| -------- | ------- | ------- |
| id | integer | PK |
| url | varchar(2048) | not null |
| resource_type | varchar | not null |
| channel_message_id | integer | FK |
| chat_room_message_id | integer | FK |

# Reaction

| Column Name | Data Type | Details |
| -------- | ------- | ------- |
| id | integer | PK |
| channel_message_id | integer | FK |
| chat_room_message_id | integer | FK |
| resource_type | varchar | not null |
| emoji | varchar(1) | not null |
| count | integer | not null |


# UserReaction

| Column Name | Data Type | Details |
| -------- | ------- | ------- |
| id | integer | PK |
| user_id | integer | FK |
| reaction_id | integer | FK |

# ChatRoom

| Column Name | Data Type | Details |
| -------- | ------- | ------- |
| id | integer | PK |
| name | varchar |  |

# ChatRoomUser

| Column Name | Data Type | Details |
| -------- | ------- | ------- |
| id | integer | PK |
| user_id | integer | FK, not null |
| chat_room_id | integer | FK, not null |
