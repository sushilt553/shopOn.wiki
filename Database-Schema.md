# Database Schema
## `users`
| column name     | data type| details               |
|-----------------|----------|-----------------------|
| `id`            | string   | not null, primary key |
| `username`      | string   | not null, unique      |
| `email`         | string   | not null              |
| `password`      | string   | not null              |
| `isAdmin`       | string   | not null              |
| `cartProducts`  | array    | default: []           |
| `orderProducts` | array    | default: []           |
| `rewards`       | integer  |                       |
| `date`          | datetime | not null              |
## `products`
| column name   | data type| details               |
|---------------|----------|-----------------------|
| `id`          | string   | not null, primary key |
| `name`        | string   | not null, indexed     |
| `price`       | integer  | not null              |
| `description` | string   | not null              |
| `category`    | string   | not null, foreign key |
| `image_urls`  | array    | not null              |
| `date`        | datetime | not null              |
* `category` references `categories`
## `categories`
| column name   | data type| details               |
|---------------|----------|-----------------------|
| `id`          | string   | not null, primary key |
| `name`        | string   | not null              |
| `date`        | datetime | not null              |