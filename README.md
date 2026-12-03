# Vladislav Velikanov

Senior Python Backend Engineer

I build APIs and background workers with Python, Django, FastAPI and PostgreSQL. My work covers commerce integrations, usage accounting and recovery from failed or repeated operations.

## Selected work

- **LeadHunter.** Moved revision details to a separate endpoint, reducing one production project's uncompressed API response from 14.3 MB to 359 kB while keeping all 87 history entries accessible.
- **EchoNote.** Rolled out credit balances to 415 existing accounts. A retried job keeps its original reservation. A terminal failure releases the credit.
- **Client payment integration.** Built a Django support tool to reconcile payments when a webhook is missing. It checks the buyer, amount and currency against the provider's invoice before recording payment.

## Runnable examples

### PostgreSQL job reservations and retries

A FastAPI example with concurrent pytest tests against real PostgreSQL. It covers account-scoped request keys, advisory locks, saved-result replays and the provider-side failure window. Docker quick start and captured output are included.

[README and run instructions](https://github.com/RibasomR/python-job-retries) · [Worker and transactions](https://github.com/RibasomR/python-job-retries/blob/main/src/job_retries/store.py) · [Tests](https://github.com/RibasomR/python-job-retries/blob/main/tests/test_jobs.py) · [CI](https://github.com/RibasomR/python-job-retries/actions/workflows/test.yml)

### Multi-currency reporting

A SQLAlchemy exercise using Finance Bot's real reporting query and synthetic transactions. It checks per-user isolation, separate currency totals and inclusive date filters. Run it independently with an in-memory SQLite database. Includes regression tests and captured output.

[Task and run instructions](https://github.com/RibasomR/finance-bot/tree/main/examples/reporting-exercise) · [Reporting query](https://github.com/RibasomR/finance-bot/blob/main/bot/services/database.py#L614-L669) · [Tests](https://github.com/RibasomR/finance-bot/blob/main/tests/test_user_statistics.py) · [CI](https://github.com/RibasomR/finance-bot/actions/workflows/test-database.yml)

### Prefect retries after a lost response

[A runnable workflow](https://github.com/RibasomR/python-job-retries/tree/main/examples/prefect-retries) forces a timeout after a simulated provider commits. A retry and a second flow run recover the same receipt using one durable operation key.

## Engineering notes

[Retrying a Python job without charging twice](articles/retrying-a-python-job-without-charging-twice.md)

Credit reservations, PostgreSQL advisory locks and recovery after a lost response, including the crash window before the local commit and when a provider idempotency key is needed.

## Open-source contributions

In the UCP booking discussion, I proposed compatibility test scenarios for [arrival windows](https://github.com/Universal-Commerce-Protocol/ucp/discussions/1022#discussioncomment-20033253) (an 08:00-10:00 arrival window for a 90-minute visit) and [address validation before a booking hold](https://github.com/Universal-Commerce-Protocol/ucp/discussions/1022#discussioncomment-20086531) (a provisional ZIP lookup versus an exact address).

## Stack

- Python, Django, FastAPI, asyncio, Pydantic, HTTPX
- PostgreSQL, SQLAlchemy, psycopg, Alembic, Redis, arq
- pytest, pytest-asyncio, GitHub Actions, Docker, Linux

## Professional development

- [AWS Knowledge: Serverless training badge](https://www.credly.com/badges/6cff9241-f060-4861-9aea-1ac4b6c9a3d7/public_url)
- [CS50’s Introduction to Databases with SQL](https://cs50.harvard.edu/certificates/f23c31cb-7f09-4313-9943-038db7acfdc0)

## Contact

[velikanov.dev.work@gmail.com](mailto:velikanov.dev.work@gmail.com) · [LinkedIn](https://www.linkedin.com/in/vladislav-velikanov/)
