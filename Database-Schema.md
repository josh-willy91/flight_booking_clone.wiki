### Database Schema Setup

| Table           | Users     |                  |
|-----------------|-----------|------------------|
| Column Name     | Data Type | Details          |
| id              | int       | PK               |
| first_name      | varchar   | not null         |
| last_name       | varchar   | not null         |
| email           | varchar   | not null, unique |
| hashed_password | string    | not null         |
| createdAt       | timestamp |                  |
| updatedAt       | timestamp |                  |

- Ref: users has a one to many relationship with bookings
- Ref: users has a one to many relationship with watchlists

------------------------------------------------------------------------------------------------------------------------------------------------------

| Table        | Bookings  |          |
|--------------|-----------|----------|
| Column Name  | Data Type | Details  |
| id           | int       | PK       |
| city_from    | varchar   | not null |
| city_to      | varchar   | not null |
| price        | float     | not null |
| flight_num   | varchar   | not null |
| airline      | varchar   | not null |
| depart_date  | datetime  | not null |
| arrival_date | datetime  | not null |
| user_id      | int       | not null |
| createdAt    | timestamp |          |
| updatedAt    | timestamp |          |

- Ref: users.id < watchlists.user_id

------------------------------------------------------------------------------------------------------------------------------------------------------

| Table       | Watchlists |         |
|-------------|------------|---------|
| Column Name | Data Type  | Details |
| id          | int        | PK      |
| destination | varchar    |         |
| price       | float      |         |
| depart_date | datetime   |         |
| createdAt   | timestamp  |         |
| updatedAt   | timestamp  |         |

- Ref: users.id < watchlists.user_id
