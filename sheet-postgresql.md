
## Create table

```sql
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    email TEXT NOT NULL UNIQUE,
    name TEXT NOT NULL,
    active BOOLEAN NOT NULL DEFAULT true,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE todos (
    id SERIAL PRIMARY KEY,
    user_id INTEGER NOT NULL REFERENCES users(id),
    title TEXT NOT NULL,
    completed BOOLEAN NOT NULL DEFAULT false,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

## Insert

```sql
INSERT INTO users (email, name)
VALUES ('alex@example.com', 'Alex')
RETURNING id, email, name;
```

```sql
INSERT INTO todos (user_id, title)
VALUES (1, 'Learn PostgreSQL')
RETURNING *;
```

## Select

```sql
SELECT id, email, name
FROM users
WHERE active = true
ORDER BY created_at DESC
LIMIT 20;
```

## Update

```sql
UPDATE todos
SET completed = true
WHERE id = 1
RETURNING *;
```

## Delete

```sql
DELETE FROM todos
WHERE id = 1
RETURNING *;
```

## Join

```sql
SELECT
    todos.id,
    todos.title,
    users.email
FROM todos
JOIN users ON users.id = todos.user_id
WHERE users.id = 1;
```

## Count and group

```sql
SELECT
    user_id,
    COUNT(*) AS total_todos,
    COUNT(*) FILTER (WHERE completed = true) AS completed_todos
FROM todos
GROUP BY user_id;
```

## Search text

```sql
SELECT *
FROM todos
WHERE title ILIKE '%postgres%';
```

## Pagination

```sql
SELECT *
FROM todos
ORDER BY id
LIMIT 20 OFFSET 40;
```

## Upsert

```sql
INSERT INTO users (email, name)
VALUES ('alex@example.com', 'Alex New Name')
ON CONFLICT (email)
DO UPDATE SET name = EXCLUDED.name
RETURNING *;
```

## Transaction

```sql
BEGIN;

INSERT INTO users (email, name)
VALUES ('sam@example.com', 'Sam');

INSERT INTO todos (user_id, title)
VALUES (currval('users_id_seq'), 'First todo');

COMMIT;
```

Rollback if something goes wrong:

```sql
ROLLBACK;
```

## Index

```sql
CREATE INDEX idx_todos_user_id ON todos(user_id);
CREATE INDEX idx_todos_completed ON todos(completed);
CREATE INDEX idx_users_created_at ON users(created_at);
```

Use index for frequent:

- `WHERE`
- `JOIN`
- `ORDER BY`

## JSONB

```sql
CREATE TABLE events (
    id SERIAL PRIMARY KEY,
    type TEXT NOT NULL,
    data JSONB NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

Insert JSON:

```sql
INSERT INTO events (type, data)
VALUES (
    'user_login',
    '{"user_id": 1, "ip": "127.0.0.1"}'
);
```

Query JSON:

```sql
SELECT *
FROM events
WHERE data->>'user_id' = '1';
```

JSON index:

```sql
CREATE INDEX idx_events_data ON events USING GIN (data);
```

## Common date queries

```sql
SELECT *
FROM todos
WHERE created_at >= NOW() - INTERVAL '7 days';
```

```sql
SELECT DATE(created_at) AS day, COUNT(*) AS total
FROM todos
GROUP BY DATE(created_at)
ORDER BY day;
```

## Add or change column

```sql
ALTER TABLE users ADD COLUMN last_login_at TIMESTAMPTZ;
ALTER TABLE users ALTER COLUMN name SET NOT NULL;
ALTER TABLE users DROP COLUMN last_login_at;
```

## Useful commands

```sql
\dt
\d users
\x
EXPLAIN ANALYZE SELECT * FROM todos WHERE user_id = 1;
```

Meaning:

- `\dt` lists tables.
- `\d users` describes one table.
- `\x` toggles expanded output.
- `EXPLAIN ANALYZE` shows query performance.
