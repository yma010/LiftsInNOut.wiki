# Database Schema
___
## User
| column name   | data type     | details  |
| ------------- |:-------------:| --------:|
| id             | integer  | not null, unique, indexed, primary key  |
| fname          | string   | not null   |
| lname          | string   | not null   |
| email          | string   | not null, unique |
| password_digest| string   | not null |
| session_token  | string   | not null, unique | 
| created_at     | datetime | not null |
| updated_at     | datetime | not null |

* Index on ```email, unique: true```
* Index on ```session_token, unique: true```
## Listings
| column name   | data type     | details  |
| ----------------- |:-------------:| --------:|
| id                | integer       | not null, primary key  |
| host_id           | integer       | not null, indexed, foreign key   |
| name              | string        | not null   |
| description       | string        | not null   |
| guests            | integer       | not null   |
| benches           | integer       | not null, default: 0   |
| power rack        | integer       | not null, default: 0   |
| deadlift platform | integer       | not null, default: 0   |
| price             | float         | not null   |
| location          | string        | not null, unique |
| longitude         | integer       | not null |
| latitude          | integer       | not null | 
| created_at        | datetime      | not null |
| updated_at        | datetime      | not null |

* ```host_id``` references ```users```
* Index on ```id, unique: true```
* Index on ```location, unique: true```

## Bookings
| column name   | data type     | details  |
| ------------- |:-------------:| --------:|
| id            | integer       | not null, primary key  |
| listing_id    | integer       | not null, indexed, foreign_key |
| guest_id      | integer       | not null, indexed, foreign_key |
| guests        | integer       | not null |
| start_date    | date          | not null |
| end_date      | date          | not null |
| created_at    | datetime      | not null |
| updated_at    | datetime      | not null |

* ```listing_id``` references ```listings```
* ```guest_id``` references ```users```
* Index on ```listing_id```
* Index on ```guest_id```

## Reviews
| column name   | data type     | details  |
| ------------- |:-------------:| --------:|
| id            | integer       | not null, primary key  |
| user_id       | integer       | not null, indexed, foreign_key|
| listing_id    | integer       | not null, indexed, foreign_key|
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

* ```user_id``` references ```users```
* ```listing_id``` references ```listings```
* Index on ```user_id```
* Index on ```listing_id```

## Messages
| column name   | data type     | details  |
| ------------- |:-------------:| --------:|
| id            | integer       | not null, primary_key|
| user_id       | integer       | not null, indexed, foreign_key|
| host_id       | integer       | not null, indexed, foreign_key|
| body          | text          | not null |
| created_at    | datetime      | not null |
| updated_at    | datetime      | not null |

* ```user_id``` references ```users```
* ```host_id``` references ```users```
* Index on ```user_id```
* Index on ```host_id```


