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

## `events`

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

## `registrations`

column name | data type | details
--- | --- | ---
`id` | integer | not null, primary key
`created_at` | datetime | not null
`updated_at` | datetime | not null

- user id
- event id
- seat
- no. bags

## `categories`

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