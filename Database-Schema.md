# Database Schema

## Users table

| column name     | datatype | validation                    |
|-----------------|----------|-------------------------------|
| email           | string   | not null, unique: true, index |
| username        | string   | not null, unique: true, index |
| password_digest | string   | not null                      |
| session_token   | string   | not null, unique: true, index |
| shop_id         | integer  | not null, index, foreign key  |
| created_at      | datetime | not null                      |
| updated_at      | datetime | not null                      |

+ index on: email, username, session_token
+ uniqueness: email, username, session_token

+ has_one main_feed
+ has_one watchlist_feed
+ has_one shop

## For sale post table

| column name | datatype | validation                    |
|-------------|----------|-------------------------------|
| Name        | string   | not null, unique: true, index |
| price       | integer  | not null                      |
| description | text     |                               |
| offer_id    | integer  | not null, index, foreign key  |
| watcher_id  | integer  | not null, index, foreign key  |
| messager_id | integer  | not null, index, foreign key  |
| seller_id   | integer  | not null, index, foreign key  |
| created_at  | datetime | not null                      |
| updated_at  | datetime | not null                      |

+ will have photos

+ index on Name
+ uniqueness: Name

+ has_many offers
+ has_many watchers
+ has_many messages
+ has_one seller

## Shop table

| column name     | datatype | validation                    |
|-----------------|----------|-------------------------------|
| Name            | string   | not null, unique: true, index |
| for_sale_post_id| integer  | not null, index, foreign key  |
| reviewer_id     | integer  | not null, index, foreign key  |
| created_at      | datetime | not null                      |
| updated_at      | datetime | not null                      |

+ index on Name
+ unqieness: Name

+ has_many for_sale_posts
+ has_many reviews

