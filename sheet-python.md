
```python
import asyncio
import json
from contextlib import asynccontextmanager
from typing import Any

import asyncpg
import redis.asyncio as redis
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel
from pymongo import MongoClient


class TodoCreate(BaseModel):
    title: str


@asynccontextmanager
async def lifespan(app: FastAPI):
    app.state.redis = redis.from_url(
        "redis://localhost:6379",
        decode_responses=True,
    )
    app.state.postgres = await asyncpg.create_pool(
        "postgresql://postgres:postgres@localhost:5432/postgres"
    )
    app.state.mongo = MongoClient("mongodb://localhost:27017")

    yield

    await app.state.redis.aclose()
    await app.state.postgres.close()
    app.state.mongo.close()


app = FastAPI(lifespan=lifespan)


async def send_async_log(message: str) -> None:
    await asyncio.sleep(1)
    await asyncio.to_thread(
        app.state.mongo.app.audit_logs.insert_one,
        {"message": message},
    )


@app.get("/")
async def health_check() -> dict[str, str]:
    return {"status": "ok"}


@app.get("/todos/{todo_id}")
async def get_todo(todo_id: int) -> dict[str, Any]:
    cache_key = f"todo:{todo_id}"

    cached_todo = await app.state.redis.get(cache_key)
    if cached_todo:
        return {"source": "redis", "todo": json.loads(cached_todo)}

    row = await app.state.postgres.fetchrow(
        "SELECT id, title, completed FROM todos WHERE id = $1",
        todo_id,
    )

    if not row:
        raise HTTPException(status_code=404, detail="Todo not found")

    todo = dict(row)
    await app.state.redis.set(cache_key, json.dumps(todo), ex=60)

    return {"source": "postgresql", "todo": todo}


@app.post("/todos")
async def create_todo(payload: TodoCreate) -> dict[str, Any]:
    row = await app.state.postgres.fetchrow(
        """
        INSERT INTO todos (title, completed)
        VALUES ($1, false)
        RETURNING id, title, completed
        """,
        payload.title,
    )

    todo = dict(row)

    await asyncio.to_thread(
        app.state.mongo.app.app_logs.insert_one,
        {
            "action": "todo_created",
            "todo_id": todo["id"],
            "title": todo["title"],
        },
    )

    asyncio.create_task(send_async_log(f"Created todo: {todo['title']}"))

    return {"todo": todo}


@app.get("/search")
async def search_logs(action: str = "todo_created") -> dict[str, Any]:
    logs = []

    cursor = await asyncio.to_thread(
        lambda: list(app.state.mongo.app.app_logs.find({"action": action}).limit(10))
    )

    for log in cursor:
        log["_id"] = str(log["_id"])
        logs.append(log)

    return {"logs": logs}


@app.get("/parallel")
async def run_parallel_tasks() -> dict[str, Any]:
    redis_ping, postgres_time, mongo_names = await asyncio.gather(
        app.state.redis.ping(),
        app.state.postgres.fetchval("SELECT NOW()"),
        asyncio.to_thread(app.state.mongo.list_database_names),
    )

    return {
        "redis": redis_ping,
        "postgres_time": str(postgres_time),
        "mongo_databases": mongo_names,
    }
```

```bash
uvicorn main:app --reload
```


## Common calls

- Redis read: `await app.state.redis.get("key")`
- Redis write: `await app.state.redis.set("key", "value", ex=60)`
- PostgreSQL one row: `await app.state.postgres.fetchrow("SELECT ...")`
- PostgreSQL one value: `await app.state.postgres.fetchval("SELECT ...")`
- PostgreSQL insert: `await app.state.postgres.fetchrow("INSERT ... RETURNING ...")`
- PyMongo insert: `await asyncio.to_thread(app.state.mongo.db.collection.insert_one, {...})`
- PyMongo find: `await asyncio.to_thread(lambda: list(app.state.mongo.db.collection.find({...})))`
- Fire-and-forget async task: `asyncio.create_task(send_async_log("message"))`
- Parallel async work: `await asyncio.gather(task1, task2, task3)`
