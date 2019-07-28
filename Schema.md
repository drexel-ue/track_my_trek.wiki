### Database Schema

#### **`users`**
| Column Name     | Data Type | Details                        |
|-----------------|:---------:|--------------------------------|
| id              |  integer  | not null, primary key, indexed |
| username        |   string  | not null, indexed              |
| email           |   string  | not null, indexed, unique      |
| password_digest |   string  | not null                       |
| session_token   |   string  | not null, indexed, unique      |
| created_at      |  datetime | not null                       |
| updated_at      |  datetime | not null                       |
* index on `id`
* index on `username`
* index on `email`
* index on `session_token`

#### **`treks`**
| Column Name     | Data Type | Details                        |
|-----------------|:---------:|--------------------------------|
| id              |  integer  | not null, primary key, indexed |
| map_name        |   string  | not null, indexed              |
| activity        |   string  | not null, indexed              |
| description     |    text   |                                |
| date            |  datetime | not null, indexed              |
| sent_to_phone   |  boolean  | not null                       |
| distance        |  integer  | not null                       |
| user_id         |  integer  | not null, indexed              |
| start_elevation |  integer  | not null                       |
| max_elevation   |  integer  | not null                       |
| created_at      |  datetime | not null                       |
| updated_at      |  datetime | not null                       |
* index on `id`
* index on `map_name`
* index on `activity`
* index on `date`
* index on `user_id` (references `user`)

#### **`workouts`**
| Column Name        | Data Type | Details                        |
|--------------------|:---------:|--------------------------------|
| id                 |  integer  | not null, primary key, indexed |
| name               |   string  |                                |
| date               |  datetime | not null, indexed              |
| description        |    text   |                                |
| activity           |   string  | not null                       |
| user_id            |  integer  | not null, indexed              |
| shared_to_twitter  |  boolean  | not null                       |
| shared_to_facebook |  boolean  | not null                       |
| created_at         |  datetime | not null                       |
| updated_at         |  datetime | not null                       |
* index on `id`
* index on `date`
* index on `user_id` (references `user`)

#### **`comments`**
| Column Name        | Data Type | Details                        |
|--------------------|:---------:|--------------------------------|
| id                 |  integer  | not null, primary key, indexed |
| name               |   string  |                                |
| date               |  datetime | not null, indexed              |
| description        |    text   |                                |
| activity           |   string  | not null                       |
| user_id            |  integer  | not null, indexed              |
| shared_to_twitter  |  boolean  | not null                       |
| shared_to_facebook |  boolean  | not null                       |
| created_at         |  datetime | not null                       |
| updated_at         |  datetime | not null                       |
* index on `id`
* index on `date`
* index on `user_id` (references `user`)

#### **`friendings`**
| Column Name | Data Type | Details                        |
|-------------|:---------:|--------------------------------|
| id          |  integer  | not null, primary key, indexed |
| user_a      |  integer  | not null, indexed              |
| user_b      |  integer  | not null, indexed              |
* index on `id`
* index on `user_a` (references `user`)
* index on `user_b` (references `user`)