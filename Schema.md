# Database Schema
## users

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | bigint    | not null, primary key     |
| username        | string    | not null, indexed, unique |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true
* has_many reviews

## trails

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | bigint    | not null, primary key     |
| name        | string    | not null, indexed, unique |
| length      | integer   | not null                  |
| elevation   | integer   | not null                  |
| type        | string    | not null                  |
* index on name, unique: true
* has_many reviews
* has_many tags

## reviews

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | bigint    | not null, primary key     |
| rating      | integer   | not null                  |
| body        | text      | not null                  |
| author_id   | bigint    | not null, indexed, unique |
| trail_id    | bigint    | not null, indexed, unique |
| created_at  | datetime  | not null                  |
* author_id references authors
* trail_id references trails
* index on [:author_id, :trail_id], unique: true
* belongs_to author
* belongs_to trail

## tags

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | bigint    | not null, primary key |
| body        | string    | not null              |
* has_many trails