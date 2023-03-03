# Database Schema
## users

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | bigint    | not null, primary key     |
| firstname       | string    | not null                  |
| lastname        | string    | not null                  |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
* index on email, unique: true
* index on session_token, unique: true
* has_many reviews

## trails

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | bigint    | not null, primary key     |
| park_id     | bigint    | not null                  |
| name        | string    | not null, indexed, unique |
| difficulty  | string    | not null                  |
| description | string    | not null                  |
| length      | string    | not null                  |
| elevation   | integer   | not null                  |
| longitude   | string    | not null                  |
| latitude    | string    | not null                  |
| type        | string    | not null                  |
* index on name, unique: true
* belongs_to park
* has_many reviews

## parks

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | bigint    | not null, primary key     |
| name        | string    | not null, indexed, unique |
| description | string    | not null                  |
| longitude   | string    | not null                  |
| latitude    | string    | not null                  |
* index on name, unique: true
* has_many trails
* has_many reviews

## reviews

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | bigint    | not null, primary key     |
| rating      | integer   | not null                  |
| body        | text      | not null                  |
| type        | text      | not null                  |
| author_id   | bigint    | not null, indexed, unique |
| park_or_trail_id    | bigint    | not null, indexed, unique |
| created_at  | datetime  | not null                  |
* author_id references authors
* trail_id references trails
* index on [:author_id, :trail_id], unique: true
* belongs_to author
* belongs_to trail