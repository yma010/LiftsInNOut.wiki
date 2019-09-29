# Database Schema
___
## User
| column name   | data type     | details  |
| ------------- |:-------------:| --------:|
| id             | integer  | not null, unique , primary key  |
| fname          | string   | not null   |
| lname          | string   | not null   |
| email          | string   | not null, unique |
| password_digest| string   | not null, unique |
| session_token  | string   | not null, unique | 
| created_at     | datetime | not null |
| updated_at     | datetime | not null |

## Listings
| column name   | data type     | details  |
| ----------------- |:-------------:| --------:|
| id                | integer       | not null, unique , primary key  |
| host_id           | integer       | not null, unique ,foreign key   |
| name              | string        | not null   |
| description       | string        | not null   |
| guests            | integer       | not null   |
| benches           | integer       | null       |
| power rack        | integer       | null       |
| deadlift platform | integer       | null       |
| price             | float         | not null   |
| location          | string        | not null, unique |
| longitude         | integer       | not null |
| latitude          | integer       | not null | 
| created_at        | datetime      | not null |
| updated_at        | datetime      | not null |

## Bookings
| column name   | data type     | details  |
| ------------- |:-------------:| --------:|
| listing_id    | integer       | not null, foreign_key |
| start_date    | date          | not null |
| end_date      | date          | not null |
| guests        | integer       | not null |
| created_at    | datetime      | not null |
| updated_at    | datetime      | not null |

## Reviews
| column name   | data type     | details  |
| ------------- |:-------------:| --------:|
| user_id       | integer       | not null, foreign_key|
| listing_id    | integer       | not null, foreign_key|
| title         | string        | not null |
| body          | text          | not null |
| cleanliness   | integer       | not null |
| location      | integer       | not null |
| communication | integer       | not null |
| accuracy      | integer       | not null |
| value         | integer       | not null |
| safety        | integer       | not null |
| created_at    | datetime      | not null |
| updated_at    | datetime      | not null |

## Comment


## Messages
| column name   | data type     | details  |
| ------------- |:-------------:| --------:|
| id            | integer       | not null, primary_key|
| user_id       | integer       | not null, foreign_key|
| host_id       | integer       | not null, foreign_key|
| body          | text          | not null |
| created_at    | datetime      | not null |
| updated_at    | datetime      | not null |


