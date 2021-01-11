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
+ has_one shop (shop_id, shop)

## For sale post table

| column name | datatype | validation                    |
|-------------|----------|-------------------------------|
| Name        | string   | not null, unique: true, index |
| price       | integer  | not null                      |
| description | text     |                               |
| offers      | boolean  | not null                      |
| offer_id    | integer  | not null, index, foreign key  |
| watcher_id  | integer  | not null, index, foreign key  |
| seller_id   | integer  | not null, index, foreign key  |
| created_at  | datetime | not null                      |
| updated_at  | datetime | not null                      |

+ will have photos (frontend)
+ accepting offers? (offers boolean)

+ index on Name
+ uniqueness: Name

+ has_many offers (offer_id)
+ has_many watchers (watcher_id, user)
+ has_one seller (seller_id, user)

## Shop table

| column name     | datatype | validation                    |
|-----------------|----------|-------------------------------|
| Name            | string   | not null, unique: true, index |
| for_sale_post_id| integer  | not null, index, foreign key  |
| review_id       | integer  | not null, index, foreign key  |
| message_id      | integer  | not null, index, foreign key  |
| created_at      | datetime | not null                      |
| updated_at      | datetime | not null                      |

+ index on Name
+ unqieness: Name

+ has_many for_sale_posts (for_sale_post_id, for sale post)
+ has_many reviews (review_id, review)
+ has_many messages (message_id, message)

## Offers table

| column name      | datatype | validation                   |
|------------------|----------|------------------------------|
| price            | integer  | not null                     |
| for_sale_post_id | integer  | not null, index, foreign key |
| created_at       | datetime | not null                     |
| updated_at       | datetime | not null                     |

+ 

## messages table

| column name      | datatype | validation                   |
|------------------|----------|------------------------------|
| title            | string   | not null, index              |
| message          | text     | not null                     |
| for_sale_post_id | integer  | not null, index, foreign key |
| created_at       | datetime | not null                     |
| updated_at       | datetime | not null                     |

+ 

## reviews table

| column name      | datatype | validation                   |
|------------------|----------|------------------------------|
| title            | string   | not null, index              |
| message          | text     | not null                     |
| for_sale_post_id | integer  | not null, index, foreign key |
| review_id        | integer  | not null, index, foreign key |
| created_at       | datetime | not null                     |
| updated_at       | datetime | not null                     |

## cart table 

| column name      | datatype | validation                   |
|------------------|----------|------------------------------|
| item_id          | integer  | not null, index, foreign key |
| buyer_id         | integer  | not null, index, foreign key |
| created_at       | datetime | not null                     |
| updated_at       | datetime | not null                     |

+ index on item_id, buyer_id

+ has_many items (item_id, for sale posts)
+ has_one buyer (buyer_id, user)