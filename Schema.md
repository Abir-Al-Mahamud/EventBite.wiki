# Postgres Database Schema
## `users`
| column name  | data type  | details  |
|---|---|---|
| id  | integer  | not null, primary key  |
| email  | string  | not null, indexed, unique  |
| first_name  | string  | not null, indexed  |
| last_name | string | not null, indexed |
| password_digest  | string  | not_null, indexed  |
| session_token  | string  | not null, indexed, unique  |
| created_at  | datetime  | not null  |
| udpated_at  | datetime  | not null  |
* index on `email, unique: true` 
* index on `first_name`
* index on `session_token, unique: true`

## `interests`
| column name  | data type  | details  |
|---|---|---|
| id  | integer  | not null  |
| genre | string | not null |
| user_id  | integer  | not null  |
| created_at  | datetime  | not null  |
| updated_at  | datetime  | not null  |

## `events`
| column name  | data type  | details  |
|---|---|---|
| id  | integer  | not null, primary key  |
| title | string | not null, limit: 50 |
| description  | text  | not null  |
| date | datetime | not null |
| author_name | string | not null |
| author_id  | integer  | not null, indexed, foreign key |
| start_time | datetime | not null |
| end_time  | datetime  | not null |
| category_id | integer | not null, indexed|
| created_at  | datetime  | not null  |
| updated_at  | datetime  | not null  |
* index on `author_name`
* index on `author_id`
* index on `category_id`

## `likes`
| column name  | data type  | details |
|---|---|---|
| id  | integer  | not null, primary key  |
| buyer_id  | integer  | not null, foreign key  |
| event_id  | integer  | not null, indexed, foreign key  |
| created_at  | datetime  | not null  |
| updated_at  | datetime  | not null  |
* index on `event_id`
* `buyer_id` references `users`
* `event_id` references `users`


#Bonuses

* Geolocated events

//Based on the letters typed by user, the database may present 
//events that are closely related to what they have typed into the search bar.