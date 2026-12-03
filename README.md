# Vladislav Velikanov

Senior Python Backend Engineer

I build APIs and background workers with Python, Django, FastAPI and PostgreSQL. My work includes commerce integrations, refunds and usage accounting. I work on the failure paths too, including concurrent jobs, replayed webhooks and recovery after a timeout.

## Engineering notes

[Retrying a Python job without charging twice](articles/retrying-a-python-job-without-charging-twice.md)

How a worker reserves credits once, prevents overlapping execution with PostgreSQL advisory locks and returns a saved result on replay. The article also covers the crash window before the local commit and when a provider idempotency key is needed.

## Code

[Multi-currency transaction totals](https://github.com/RibasomR/finance-bot/blob/main/bot/services/database.py#L614-L669)

A small async SQLAlchemy example from Finance Bot. It filters transactions by user and date, then calculates totals in SQL grouped by transaction type and currency. Income and expenses in different currencies stay separate.

## Stack

- Python, Django, FastAPI, asyncio, Pydantic, HTTPX
- PostgreSQL, SQLAlchemy, Alembic, Redis, arq
- pytest, pytest-asyncio, GitHub Actions, Docker, Linux

## Contact

[velikanov.dev.work@gmail.com](mailto:velikanov.dev.work@gmail.com) · [LinkedIn](https://www.linkedin.com/in/vladislav-velikanov/)
