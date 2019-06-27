Schema


Users

| column name     | data type |           details             |
|-----------------|-----------|-------------------------------|
| id              | integer   | not null, primary key         |
| username        | string    | not null, indexed foreign key |
| email           | string    | not null indexed              |
| password_digest | string    | not null                      |
| session_token   | string    | not null                      |
| created_at      | datetime  | not null                      |
| updated_at      | datetime  | not null                      |

Index on username, unique: true
Index on email, unique: true
Index on session_token, unique: true

Posts (photos)

| column name    | data type    |   details                      |
|----------------|--------------|--------------------------------|
| id             | integer      | not null, primary key          |
| title          | string       | not null, indexed, foreign key |
| body(image)    | ???          | not null                       |
| category_id    | integer      | not null, indexed, foreign key |                 
| author_id      | integer      | not null, indexed, foreign key |                  
| camera_name    | text         | not null                       |
| lens           | text         | not null                       |
| f_stop         | text         | not null                       |
| shutter_speed  | text(float?) | not null                       |
| ISO            | integer      | not null                       |
| updated_at     | datetime     | not null                       |
| created_at     | datetime     | not null                       |

Indexes: category_id refereces categories.id, author_id references users table



comments
photo_id
author_id (commenter id)
commenter_id

Comments

| column name    | data type    |   details                      |
|----------------|--------------|--------------------------------|
| id             | integer      | not null, primary key          |
| photo_id       | string       | not null, indexed, foreign key |
| author_id      | integer      | not null, indexed, foreign key |
| body           | textarea     | not null                       |
| updated_at     | datetime     | not null                       |
| created_at     | datetime     | not null                       |

Indexes: photo_id references photos.id , author_id references users 

galleries
title
description
owner_id (who created the gallery)
photo_id 
author_id (photo's author_id)

Galleries

| column name    | data type    |   details                      |
|----------------|--------------|--------------------------------|
| id             | integer      | not null, primary key          |
| title          | string       | not null                       |
| description    | textarea     | not null                       |
| creator_id     | integer      | not null, indexed, foreign key |
| photo_id       | integer      | not null, indexed, foreign key |
| created_at     | datetime     | not null                       |

categories
title

Categories

| column name    | data type    |   details                      |
|----------------|--------------|--------------------------------|
| id             | integer      | not null, primary key          |
| title          | string       | not null                       |


taggings(join table)
tag_id
photo_id
user_id

Taggings

| column name    | data type    |   details                      |
|----------------|--------------|--------------------------------|
| id             | integer      | not null, primary key          |
| tag_id         | integer      | not null                       |
| photo_id       | integer      | not null                       |
| user_id        | integer      | not null, indexed, foreign key |

tags
name

Tags

| column name    | data type    |   details                      |
|----------------|--------------|--------------------------------|
| id             | integer      | not null, primary key          |
| name           | string       | not null                       |



