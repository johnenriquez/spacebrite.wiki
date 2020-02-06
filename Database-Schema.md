# Schema

## `users`

column name | data type | details
--- | --- | ---
`id` | integer | not null, primary key
`email` | string | not null, indexed, unique
`password_digest` | string | not null
`session_token` | string | not null, indexed, unique
`admin` | boolean | not null, default: false
`created_at` | datetime | not null
`updated_at` | datetime | not null

- index on `email, unique: true`
- index on `session_token, unique: true`

## `spaceports`

*alias for Eventbrite's `categories`*

column name | data type | details
--- | --- | ---
`id` | integer | not null, primary key
`identifier` | string | not null, indexed, unique
`locality` | string | not null
`planet` | string | not null
`created_at` | datetime | not null
`updated_at` | datetime | not null

- index on `identifier, unique: true`

## `flights`

*alias for Eventbrite's `events`*

column name | data type | details
--- | --- | ---
`id` | integer | not null, primary key
`number` | string | not null, indexed, unique
`spaceline` | string | not null
`spacecraft` | string | not null
`origin_id` | integer | not null
`departure_time` | datetime | not null
`destination_id` | integer | not null
`arrival_time` | datetime | not null
`created_at` | datetime | not null
`updated_at` | datetime | not null

- `origin_id` references `spaceports`
- `destination_id` references `spaceports`
- index on `number, unique: true`

## `trips`

*alias for Eventbrite's `registrations/tickets`*

column name | data type | details
--- | --- | ---
`id` | integer | not null, primary key
`user_id` | integer | not null
`round_trip` | boolean | not null, default: false
`outbound_flight_id` | integer | not null
`return_flight_id` | integer | optional
`created_at` | datetime | not null
`updated_at` | datetime | not null

- `outbound_flight_id` references `flights`
- `return_flight_id` references `flights`

## `checkins`

column name | data type | details
--- | --- | ---
`id` | integer | not null, primary key
`user_id` | integer | not null
`flight_id` | integer | not null
`created_at` | datetime | not null
`updated_at` | datetime | not null

## `bookmarks`

column name | data type | details
--- | --- | ---
`id` | integer | not null, primary key
`user_id` | integer | not null
`flight_id` | integer | not null
`created_at` | datetime | not null
`updated_at` | datetime | not null