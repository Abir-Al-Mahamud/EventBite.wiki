# Postgres Database Schema
## `users`
| column name  | data type  | details  |
|---|---|---|
| id  | integer  | not null, primary key  |
| email  | string  | not null, indexed, unique  |
| name  | string  | not null, indexed  |
| password_digest  | string  | not_null, indexed  |
| session_token  | string  | not null, indexed, unique  |
| interests  | string  | not_null  |
| address  | string  | not_null, indexed  |
| created_at  | datetime  | not null  |
| udpated_at  | datetime  | not null  |
* index on `email, unique: true` 
* index on `name`
* index on `session_token, unique: true`
* index on `address`

## `events`
| column name  | data type  | details  |
|---|---|---|
| id  | integer  | not null, primary key  |
| title | string | not null, limit: 50 |
| description  | text  | not null  |
| date | datetime | not null |
| location | string | not null |
| author_name | string | not null |
| author_id  | integer  | not null, indexed, foreign key |
| created_at  | datetime  | not null  |
| updated_at  | datetime  | not null  |
* index on `author_name`
* index on `author_id`

## `registration`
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

## `categories`
| column name  | data type  | details  |
|---|---|---|
| id  | integer  | not null, primary key  |
| title | string  | not null  |
| description  | text  |   |
| created_at  | datetime  | not null  |
| updated_at  | datetime  | not null  |
* index on `title`

## `bookmark_events`
| column name  | data type  | details  |
|---|---|---|
| id  | integer  | not null, primary key  |
| bookmarker_id  | integer  | not null, indexed, foreign key  |
| bookmarked_event_id | integer | not null, indexed, foreign key|
| created_at  | datetime  | not null  |
| updated_at  | datetime  | not null  |
* index on `[:bookmarker_id, :bookmarked_event_id]`
* index on `bookmarked_event_id`
* `bookmarker_id` references `users`
* `bookmarked_event_id` reference `events`

#Bonuses

## `search`
| column name  | data type  | details  |
|---|---|---|
| id  | integer  | not null  |
| search_text  | text  | not null, limit: 200  |
| event_suggestion_id  | integer  | not null, foreign key  |
| created_at  | datetime  | not null  |
| updated_at  | datetime  | not null  |
* `event_suggestion_id` references `events`
//Based on the letters typed by user, the database may present 
//events that are closely related to what they have typed into the search bar.