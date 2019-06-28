## Schema


### Users

| column name     | data type |           details             |
|-----------------|-----------|-------------------------------|
| id              | integer   | not null, primary key         |
| username        | string    | not null, indexed foreign key |
| email           | string    | not null indexed              |
| first_name      | string    | not null                      |
| last_name       | string    | not null                      |     
| password_digest | string    | not null                      |
| session_token   | string    | not null                      |
| created_at      | datetime  | not null                      |
| updated_at      | datetime  | not null                      |

* Index on: username, unique: true
* Index on: email, unique: true
* Index on: session_token, unique: true

### Posts (photos)

| column name    | data type    |   details                      |
|----------------|--------------|--------------------------------|
| id             | integer      | not null, primary key          |
| title          | string       | not null, indexed, foreign key |
| image_url      | string       | not null                       |
| category_id    | integer      | not null, indexed, foreign key |                 
| author_id      | integer      | not null, indexed, foreign key |                  
| camera_name    | text         | not null                       |
| lens           | text         | not null                       |
| f_stop         | text         | not null                       |
| shutter_speed  | text(float?) | not null                       |
| ISO            | integer      | not null                       |
| updated_at     | datetime     | not null                       |
| created_at     | datetime     | not null                       |

Indexes: 
* category_id: references  categories.id
* author_id:   references  users table


### Comments

| column name    | data type    |   details                      |
|----------------|--------------|--------------------------------|
| id             | integer      | not null, primary key          |
| photo_id       | string       | not null, indexed, foreign key |
| author_id      | integer      | not null, indexed, foreign key |
| body           | textarea     | not null                       |
| updated_at     | datetime     | not null                       |
| created_at     | datetime     | not null                       |

Indexes: 
* photo_id:  references photos.id 
* author_id: references users 


### Galleries

| column name    | data type    |   details                      |
|----------------|--------------|--------------------------------|
| id             | integer      | not null, primary key          |
| title          | string       | not null                       |
| description    | textarea     | not null                       |
| creator_id     | integer      | not null, indexed, foreign key |
| photo_id       | integer      | not null, indexed, foreign key |
| created_at     | datetime     | not null                       |

Indexes:
* creator_id: references users
* photo_id: references photos.id

### Categories

| column name    | data type    |   details                      |
|----------------|--------------|--------------------------------|
| id             | integer      | not null, primary key          |
| title          | string       | not null                       |


### Taggings

| column name    | data type    |   details                      |
|----------------|--------------|--------------------------------|
| id             | integer      | not null, primary key          |
| tag_id         | integer      | not null, indexed, foreign key |                    
| photo_id       | integer      | not null, indexed, foreign key |                    
| user_id        | integer      | not null, indexed, foreign key |

Indexes: 
* tag_id references tags.id
* photo_id references photos.id
* user_id references users.id

### Tags

| column name    | data type    |   details                      |
|----------------|--------------|--------------------------------|
| id             | integer      | not null, primary key          |
| name           | string       | not null                       |



