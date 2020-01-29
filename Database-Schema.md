# Schema

## `users`

column name | data type | details
--- | --- | ---
`id` | integer | not null, primary key
`email` | string | not null, indexed, unique
`password_digest` | string | not null
`session_token` | string | not null, indexed, unique
`created_at` | datetime | not null
`updated_at` | datetime | not null

- index on `email, unique: true`
- index on `session_token, unique: true`

## `flights`

*alias for Eventbrite's `events`*

column name | data type | details
--- | --- | ---
`id` | integer | not null, primary key
`created_at` | datetime | not null
`updated_at` | datetime | not null

- category_id / event type (category)
- title
- .
- location: venue, online, tbd
- .
- start datetime
- end datetime
- (recurring?)
- .
- event image
- tags
- event creator | organizer id
- description

## `bookings`

*alias for Eventbrite's `registrations/tickets`*

column name | data type | details
--- | --- | ---
`id` | integer | not null, primary key
`created_at` | datetime | not null
`updated_at` | datetime | not null

- user id
- event id
- seat
- no. bags

## `destinations`

*alias for Eventbrite's `categories`*

column name | data type | details
--- | --- | ---
`id` | integer | not null, primary key
`created_at` | datetime | not null
`updated_at` | datetime | not null

- name
- description

## `bookmarks`

column name | data type | details
--- | --- | ---
`id` | integer | not null, primary key
`created_at` | datetime | not null
`updated_at` | datetime | not null

- user id
- event id