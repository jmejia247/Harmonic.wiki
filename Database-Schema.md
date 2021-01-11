# Database Schema

## Users table

| column name     | datatype | validation                    |
|-----------------|----------|-------------------------------|
| email           | string   | not null, unique: true, index |
| username        | string   | not null, unique: true, index |
| password_digest | string   | not null                      |
| session_token   | string   | not null, unique: true, index |
| for_sale_post_id| integer  | not null, index, foreign key  |
| shop_id         | integer  | not null, index, foreign key  |
| created_at      | datetime | not null                      |
| updated_at      | datetime | not null                      |

+ index on: email, username, session_token, for_sale_post_id, shop_id
+ uniqueness: email, username, session_token

+ has_many items for sale (for_sale_post_id, for sale item)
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

+ index on Name, offer_id, watcher_id, seller_id
+ uniqueness: Name

+ has_many offers (offer_id)
+ has_many watchers (watcher_id, user)
+ belongs_to an owner (seller_id, user)

## Shop table

| column name     | datatype | validation                    |
|-----------------|----------|-------------------------------|
| Name            | string   | not null, unique: true, index |
| for_sale_post_id| integer  | not null, index, foreign key  |
| review_id       | integer  | not null, index, foreign key  |
| message_id      | integer  | not null, index, foreign key  |
| created_at      | datetime | not null                      |
| updated_at      | datetime | not null                      |

+ index on Name, for_sale_post_id, reviewer_id, message_id
+ unqieness: Name

+ has_many for_sale_posts (for_sale_post_id, for sale post), through a seller (owner_id, user)
+ has_many reviews (review_id, review)
+ has_many messages (message_id, message)

## Offers table

| column name      | datatype | validation                   |
|------------------|----------|------------------------------|
| price            | integer  | not null                     |
| for_sale_post_id | integer  | not null, index, foreign key |
| created_at       | datetime | not null                     |
| updated_at       | datetime | not null                     |

+ index on for_sale_post_id

+ belongs to a ---- through a for sale item (for_sale_post_id)

## messages table

| column name      | datatype | validation                   |
|------------------|----------|------------------------------|
| title            | string   | not null, index              |
| message          | text     | not null                     |
| for_sale_post_id | integer  | not null, index, foreign key |
| buyer_id         | integer  | not null, index, foreign key |
| seller_id        | integer  | not null, index, foreign key |
| created_at       | datetime | not null                     |
| updated_at       | datetime | not null                     |

+ index on title

+ has_one buyer (buyer_id, user)
+ belongs_to a seller (seller_id, user), through a for sale item (for_sale_post_id)

## reviews table

| column name      | datatype | validation                   |
|------------------|----------|------------------------------|
| title            | string   | not null, index              |
| message          | text     | not null                     |
| for_sale_post_id | integer  | not null, index, foreign key |
| review_id        | integer  | not null, index, foreign key |
| shop_id          | integer  | not null, index, foreign key |
| created_at       | datetime | not null                     |
| updated_at       | datetime | not null                     |

+ index on title, for_sale_post_id, review_id, shop_id

+ belongs_to a seller through a sold item (for_sale_post_id, for sale post)

## cart table 

| column name      | datatype | validation                   |
|------------------|----------|------------------------------|
| item_id          | integer  | not null, index, foreign key |
| buyer_id         | integer  | not null, index, foreign key |
| created_at       | datetime | not null                     |
| updated_at       | datetime | not null                     |

+ index on item_id, buyer_id

+ has_many items (item_id, for sale posts)
+ belongs_to a buyer (buyer_id, user)